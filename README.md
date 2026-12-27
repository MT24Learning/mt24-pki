<p align="center">
  <img src="assets/banner.jpg" width="100%" alt="MT24 PKI: one root, three signatures. A globe whose ridges are a fingerprint, written with the SHA-256 fingerprint of the MT24 Root CA">
</p>

# MT24 PKI — Digital Signature Verification

This repository lets anyone check that a PDF signed by **Mohammed Tahri**, **MT24Learning** or **MT24 Elenkosmos** is authentic and has not been changed since it was signed.

All three signatures are issued by one root certificate, the **MT24 Root CA**. Each signed PDF carries its signer's certificate; you only need to trust the root once.

## Certificates

| Certificate | Used for | Key | Valid | File |
|---|---|---|---|---|
| **MT24 Root CA** | Issues the three certificates below. Never signs documents. | RSA 4096 | 2026-11-23 → 2046-11-18 | [`MT24-Root-CA.crt`](MT24-Root-CA.crt) |
| **Mohammed Tahri** | Personal and research documents | RSA 3072 | 2026-11-23 → 2031-11-22 | [`Mohammed-Tahri-2026.crt`](Mohammed-Tahri-2026.crt) |
| **MT24Learning** | Certificates and documents issued by MT24Learning | RSA 3072 | 2026-11-23 → 2031-11-22 | [`MT24Learning-2026.crt`](MT24Learning-2026.crt) |
| **MT24 Elenkosmos** | Documents issued in the name of MT24 as a whole | RSA 3072 | 2026-12-26 → 2031-12-25 | [`MT24-Elenkosmos-2026.crt`](MT24-Elenkosmos-2026.crt) |

## SHA-256 fingerprints

The fingerprint is the identity of a certificate. If it does not match exactly, the certificate is not ours.

```
MT24 Root CA
57:52:89:AC:A5:59:12:95:D6:3B:AB:E7:52:94:F2:F4:1B:47:9C:C3:BA:E6:90:21:98:2C:D8:85:42:D5:FD:98

Mohammed Tahri
6B:D8:E1:E7:FE:FD:13:02:7C:08:B7:5D:0D:68:50:F6:56:39:74:5D:57:FD:12:55:98:90:4D:3F:35:4D:0C:65

MT24Learning
E5:A2:EC:07:98:DF:5C:7F:9A:7B:12:D7:AB:A8:AA:E1:FD:2D:26:74:5E:EA:0F:8E:0B:ED:1B:4E:87:40:E9:11

MT24 Elenkosmos
0F:5D:83:C4:2A:3A:4C:3D:29:E1:3A:81:D6:9C:50:AD:5B:3C:02:EB:52:A1:3F:48:DB:58:BA:AC:CB:01:73:16
```

The same values are in [`FINGERPRINTS.txt`](FINGERPRINTS.txt). The root fingerprint is also published on the signer's [ORCID record](https://orcid.org/0009-0000-9113-1687) and X account, so it can be cross-checked outside GitHub.

## How to verify a signed PDF

**1. Check the root certificate.** Download [`MT24-Root-CA.crt`](MT24-Root-CA.crt) and compute its SHA-256 fingerprint:

- Windows (Command Prompt or PowerShell):
  ```
  certutil -dump MT24-Root-CA.crt
  ```
  Near the end of the output, compare the line `Cert Hash(sha256)` with the root fingerprint above (not the `Key Id Hash` lines just before it).
- macOS / Linux:
  ```
  openssl x509 -in MT24-Root-CA.crt -noout -fingerprint -sha256
  ```

Colons, spaces and letter case do not matter; every character must match.

**2. Trust it in Adobe Acrobat Reader** (once per computer):
1. Open the signed PDF and click **Signature Panel**.
2. Right-click the signature → **Show Signature Properties** → **Show Signer's Certificate**.
3. In the chain on the left, select **MT24 Root CA** (the top entry).
4. **Trust** tab → **Add to Trusted Certificates** → tick **Use this certificate as a trusted root** → **OK**.
5. Right-click the signature → **Validate Signature**.

**3. Read the result.** A valid signature shows:

- **Signature is VALID, signed by Mohammed Tahri** — reason *I am the author of this document*
- **Signature is VALID, signed by MT24Learning** — reason *Issued and certified by MT24Learning*
- **Signature is VALID, signed by MT24 Elenkosmos** — reason *Issued and certified by MT24 Elenkosmos*

together with *The document has not been modified since this signature was applied.* Signatures also carry an RFC 3161 timestamp.

If Adobe says the document was modified after signing, or the root fingerprint does not match, **do not trust the document** and contact the signer below.

## Revocation

There is no online revocation service (CRL/OCSP), so Adobe may report that revocation checking was not performed; this is expected. If a certificate is ever compromised or replaced, the notice will be published here first.

**Revocation notices:** none.

## Scope

This is a self-managed certificate authority. Its signatures prove who signed a document and that it is unchanged; they are not qualified electronic signatures from an accredited trust service provider.

## Contact

Mohammed Tahri — Independent Researcher · Philosophy of Science & Metascience

- ORCID: [0009-0000-9113-1687](https://orcid.org/0009-0000-9113-1687)
- Email (signing): medtahri24@outlook.com
- MT24Learning: mt24learning.support@gmail.com · [github.com/MT24Learning](https://github.com/MT24Learning)
- MT24 Elenkosmos: mt24learning.support@gmail.com · [mt24elenkosmos.github.io](https://mt24elenkosmos.github.io/)
- X: [@MohammedTahri24](https://x.com/MohammedTahri24) · LinkedIn: [mohammed-tahri24](https://www.linkedin.com/in/mohammed-tahri24)

*Last updated: 2026-12-26*
