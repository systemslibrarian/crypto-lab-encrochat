# Encrochat

**Endpoint Compromise · eprint 2026/1319**

A browser lab that reconstructs how the Encrochat encrypted messenger was defeated
in 2020 — not by breaking its cryptography, but by compromising the endpoint. It
runs a **real (in-order) Signal-protocol Double Ratchet** exchange, shows that the
wire is genuinely opaque, then deploys a modelled endpoint implant that reads the
plaintext the cryptography just protected perfectly. The primitive held. It did not
matter.

> **This is a teaching demo, not production cryptography.** It runs real crypto and
> passes spec known-answer tests, but do not use it to protect real secrets.

## What It Is

The exact primitives running in your browser:

- **X25519** Diffie–Hellman (RFC 7748) — the ratchet's asymmetric step.
- **HKDF-SHA256** (RFC 5869) — the root-key KDF.
- **HMAC-SHA256** (RFC 4231) — the symmetric-chain KDF.
- **AES-256-GCM** — authenticated message encryption, header bound as associated data.
- The **Double Ratchet** itself (Perrin & Marlinspike, 2016) — hand-rolled and
  inspectable in `src/crypto/double-ratchet.ts`, because the ratchet is the subject.

The security model on display is the one the lab exists to teach: **end-to-end
encryption secures the channel between two endpoints, not the endpoints themselves.**
When code runs on the device, plaintext is readable before it is ever encrypted and
after it is decrypted — and no amount of sound cryptography changes that. Security is
a property of the whole system, not of one algorithm. Based on the public account in
Albrecht, Park, Specter & Stebila, *"A Real-World Law-Enforcement Hack: The Case of
Encrochat"* (eprint 2026/1319). **Not production crypto.**

## Exhibits

1. **A real Double Ratchet, and what the network sees** — send a scripted exchange or
   compose your own. The left pane is the plaintext conversation on the devices; the
   right pane is the exact AES-256-GCM bytes an on-path eavesdropper captures. A
   ratchet strip shows a fresh key per message and marks each DH step (`⟳`) versus a
   symmetric-only advance (`chain +1`).
2. **Break it yourself** — attempt a keyless wiretap of the captured packet (fails), or
   run an isolated real exchange, flip one ciphertext bit, and watch the recipient
   reject the forgery **while the authentic packet still decrypts**. Rejection commits
   no ratchet state: the wire has integrity, not just secrecy.
3. **The endpoint pivot** — deploy an implant on the devices and send a message. It
   never sees a key and never touches a ciphertext; it reads the plaintext the app
   already holds. The wire and the cipher are unchanged — the plaintext leaks anyway.
4. **Two verdicts, one that decides** — *Message encryption* and *Endpoint integrity*
   are independent axes, each derived from observed evidence (tag verifications and
   whether an implant is deployed), starting neutral rather than green. The system
   banner tracks the weakest link, so sound encryption on a compromised device reads
   as an alarm, not a success.
5. **When does one compromise reach every device?** — choose compromised vendor, update, identity, or routing authorities; compare shared administration, renamed operators, and independently pinned update approvals. Real P-256 signatures gate a modelled installation; AES-GCM probes and the existing passive implant show plaintext capture despite successful authentication tags. An existing implant on Alice survives operator separation. This is an illustrative counterfactual, not a historical update-protocol reconstruction. See [architecture details](docs/architecture-probe.md).

## When to Use It

- **Use it** to teach the difference between channel security and endpoint security;
  to show that "we use end-to-end encryption" is not the same claim as "your messages
  are safe"; and to see a correct Double Ratchet run and the wire it produces.
- **Do NOT** treat it as evidence that the Signal protocol or the Double Ratchet is
  weak — the entire point is that it was **not** broken. And do **not** use this code
  to secure anything real: it is a lab, not a messenger.

## Live Demo

**https://systemslibrarian.github.io/crypto-lab-encrochat/**

Send messages and watch the wire stay opaque; try to tap or tamper with the wire and
watch it fail; then deploy the endpoint implant and watch the plaintext appear at the
device while the encryption verdict stays green and the system verdict flips to alarm.

## What Can Go Wrong

The lab is a catalogue of the failure it teaches:

- **Compromised endpoint → total loss of confidentiality.** Plaintext is read before
  encryption and after decryption; forward secrecy and a perfect cipher are irrelevant.
- **Concentrated trust → compromise scales.** Shared administrative access can give one compromise every signing authority. Separate operator names do not contain that compromise unless independently enforced permissions change. The exhibit requires both vendor and update-approval signatures; routing-server control alone cannot authorize installation in independent mode.
- **Misreading the guarantee.** "End-to-end encrypted" describes the channel. It says
  nothing about who controls the ends.

## Real-World Usage

The Double Ratchet shown here is the real thing — the same construction secures
Signal, WhatsApp, and Messenger's secret conversations. The lesson generalises well
past Encrochat: endpoint security (device integrity, supply chain, what runs on the
phone) bounds what any messaging cryptography can deliver. Threat-modelling that stops
at "is the crypto strong?" misses where real systems actually fail.

## How to Run Locally

```bash
npm install
npm run dev       # http://localhost:5173/crypto-lab-encrochat/
npm test            # unit tests + spec KATs
npm run build       # typecheck + production build
npm run test:e2e    # browser gate: functional claims + WCAG 2.1 AA, both themes
npm run test:a11y   # just the accessibility half
npm run test:claims # just the functional half
```

## Build & Verify

- **Unit tests** (Vitest), colocated as `src/**/*.test.ts`, run in CI before deploy.
- **8 spec known-answer tests** pin the primitives to their standards:
  - `src/crypto/primitives.test.ts` — HMAC-SHA256 (RFC 4231 ×2), HKDF-SHA256
    (RFC 5869 ×2), AES-256-GCM (NIST CAVP vector).
  - `src/crypto/x25519.test.ts` — X25519 (RFC 7748 §5.2 ×2) and the published
    Alice/Bob key agreement (RFC 7748 §6.1), plus malformed/low-order peer rejection.
- `src/crypto/double-ratchet.test.ts` covers round-trips across DH ratchet steps,
  on-wire opacity, forward secrecy, the canonical wire codec, and the **transactional
  receive** property: a forged packet is rejected and leaves the ratchet byte-for-byte
  unchanged, so the next authentic packet still decrypts.
- `src/session.test.ts` proves **fresh key material every session** — 500 sessions
  encrypt identical plaintext to 500 distinct packets (no repeated key/IV) — and that
  verdicts follow observed evidence (untested → sound → alarm).
- `src/endpoint/implant.test.ts` proves the thesis: encryption sound **and** endpoint
  compromised leaks plaintext, and the system verdict tracks integrity.
- **Functional browser gate:** `e2e/claims.spec.ts` drives the production build in
  Chromium and asserts the page's own output — the packet's byte segments summing to
  the total it announces (and the ciphertext length matching the UTF-8 plaintext), the
  ratchet strip's `⟳ DH step` / `chain +1` labels matching the DH key in the header
  that message actually carried, the encryption verdict's `N of M` counter equalling
  the messages on screen, both failure paths (keyless wiretap, forged packet) reaching
  their failure state *and* stating why, and the implant harvesting plaintext at both
  ends while the wire's byte counts are unchanged.
- **Accessibility gate:** `@axe-core/playwright` scans the production build for zero
  WCAG 2.1 A/AA violations in **both** themes; the GitHub Pages deploy is blocked on
  both browser gates.

## Performance

Everything runs client-side with no backend and ships as a small static bundle
(~13 kB gzipped JS). Each message is a handful of WebCrypto operations plus one
`@noble/curves` X25519 agreement, and all UI commands are serialized so the page
never blocks or races. Cold-load and per-message timings are not yet benchmarked in
CI, so no specific latency figure is claimed here.

---

*Part of the [Crypto Lab](https://crypto-lab.systemslibrarian.dev/) suite.*

*"So whether you eat or drink or whatever you do, do it all for the glory of God." — 1 Corinthians 10:31*


## Further reading

<!-- BEGIN GENERATED FURTHER READING -->

The research papers and specifications behind this lab: where each construction comes from, the attacks and analyses that test it, and the standards it follows. Each note says what that source adds to this lab.

- **The Encrochat case study.** Martin R. Albrecht, Sunoo Park, Michael A. Specter, Douglas Stebila. A Real-World Law-Enforcement Hack: The Case of Encrochat. Advances in Cryptology – CRYPTO 2026, Lecture Notes in Computer Science, 2026. [doi:10.1007/978-3-032-35428-0_8](https://doi.org/10.1007/978-3-032-35428-0_8). The study this lab is based on, of how law enforcement hacked the Encrochat network; Exhibits A to C model the case as an implant that reads plaintext on the phones while the encrypted channel holds.
- **Double Ratchet specification.** Trevor Perrin (ed.), Moxie Marlinspike, Rolfe Schmidt (revision 3+). The Double Ratchet Algorithm. Revision 4, 2025-11-04. [Official specification](https://signal.org/docs/specifications/doubleratchet/). The protocol this lab runs, from its designers: sections 2 and 3 define the symmetric-key and Diffie-Hellman ratchets that Exhibit A shows turning as chain +1 and DH step.
- **Formal analysis and attacks on the Double Ratchet.** Vincent Cheval, Charlie Jacomme, Jessica Richards. Automated Formal Analysis of Signal's Double Ratchet: Attacks, Fixes and Security Proofs. 2026 IEEE Symposium on Security and Privacy (SP), 2026. [doi:10.1109/sp63933.2026.00120](https://doi.org/10.1109/sp63933.2026.00120). The first formal analysis of the whole Double Ratchet proves its post-compromise security and reports three forward-secrecy attacks, since fixed, which shows what attacking the ratchet itself takes, unlike the implant in Exhibit B.
- **Clone attack on deployed Double Ratchet apps.** Cas Cremers, Jaiden Fairoze, Benjamin Kiesl, Aurora Naska. Clone Detection in Secure Messaging: Improving Post-Compromise Security in Practice. Proceedings of the 2020 ACM SIGSAC Conference on Computer and Communications Security (CCS), 2020. [doi:10.1145/3372297.3423354](https://doi.org/10.1145/3372297.3423354). An attacker who copies a phone's full state, the kind of device compromise Exhibit B starts from, can later impersonate its owner in most deployed messaging apps, even those built on the Double Ratchet, whose post-compromise security should stop it; the paper also gives a ratchet that detects the clone.
- **X25519 component.** A. Langley, M. Hamburg, S. Turner. Elliptic Curves for Security. RFC 7748, RFC Editor, 2016. [doi:10.17487/RFC7748](https://doi.org/10.17487/RFC7748). The curve and function specification for the X25519 key-agreement component.
- **HKDF component.** Hugo Krawczyk, Pasi Eronen. HMAC-based Extract-and-Expand Key Derivation Function (HKDF). RFC 5869, 2010. [doi:10.17487/RFC5869](https://doi.org/10.17487/RFC5869). The extract-and-expand key-derivation specification.
- **AES component.** National Institute of Standards and Technology (US). Advanced Encryption Standard (AES). FIPS 197, updated 2023. [doi:10.6028/NIST.FIPS.197-upd1](https://doi.org/10.6028/NIST.FIPS.197-upd1). The defining AES construction specification for the component named in the lab.

<!-- END GENERATED FURTHER READING -->

The page and these lists share `src/reading.json` and `src/related.json`. Run `npm run reading:write` in the application directory after editing either; the build runs `npm run reading:check`. [The verification record](docs/doi-verification.json) records bibliographic metadata and editions. Existing cryptographic code and dated research claims are unchanged.

## Related demos

<!-- BEGIN GENERATED RELATED DEMOS -->

- [Ratchet Wire](https://systemslibrarian.github.io/crypto-lab-ratchet-wire/)
- [X3DH Wire](https://systemslibrarian.github.io/crypto-lab-x3dh-wire/)
- [Key Mirror](https://systemslibrarian.github.io/crypto-lab-key-mirror/)
- [Attestation Gate](https://systemslibrarian.github.io/crypto-lab-attestation-gate/)
- [PQXDH Wire](https://systemslibrarian.github.io/crypto-lab-pqxdh-wire/)

<!-- END GENERATED RELATED DEMOS -->

Also see [cipher-museum](https://systemslibrarian.github.io/cipher-museum/) — real-world case studies of ciphers and how they fell.
