# PKI Lab

Training based on the **SEED Labs Public-Key Infrastructure (PKI) Lab** (Wenliang Du, Syracuse University), adapted for the CyberRangeCZ Platform with a minimal 2-host topology (`client` + `server`) instead of the PDF's VM + Docker container, and personalized domain labels so students cannot copy/paste answers.

## Disclaimer

This game is for educational purposes only, performed inside an isolated, authorized sandbox. Unauthorized use of the tools and techniques covered here against systems you do not own or have explicit permission to test is illegal. The two "websites" impersonated in the MITM levels are entirely fictional and exist only inside this sandbox.

## Scoring

Total: **20 points**, spread across 7 training levels. Each hint opened costs between **0.5 and 2 points**, deducted from that level's own score.

| # | Level | Max score |
|---|-------|-----------|
| 2 | Becoming a Certificate Authority | 2.5 |
| 3 | Find Your Personalized Domain | 2 |
| 4 | Generate and Sign Your Server Certificate | 3.5 |
| 5 | Deploy Your HTTPS Site | 4 |
| 6 | Discover Your MITM Target | 2 |
| 7 | MITM Attack Without a Matching Certificate | 3 |
| 8 | MITM Attack With a Compromised CA | 3 |
| | **Total** | **20** |

## Topology summary

| Host | Image | Flavor |
|------|-------|--------|
| client | seed | m1.medium |
| server | seed | m1.medium |
| router | debian-12-x86_64 | m1.medium |

`client` and `server` share a single LAN (`10.10.0.0/24`). Only 3 VMs total.

## Environment facts (deliberately different from the PDF handout)

* `custom_domain_label` (APG variable): the student's own domain, `www.<label>.com`, already mapped in `client`'s `/etc/hosts`.
* `target_domain_label` (APG variable): the "popular website" impersonated in the MITM levels, `www.<label>.net` - entirely fictional, not mapped in `/etc/hosts` until the student adds it (that mapping IS the DNS-poisoning-emulation step).
* `flag_deploy` (APG variable): text embedded in the student's own site's `index.html`, only retrievable once the certificate chain actually works end to end.
* Diagnostic/work account on both hosts: `seed` / `dees` (same convention as the previously converted TCP/IP Attack Lab).
* No shared folder between `client` and `server` - certificate/key files must be `scp`'d across for real.

All three APG values above are generated fresh for each sandbox, so no two students (and no public copy of this repo) share the same domain labels or flag text.

## Levels

### Level 1: Becoming a Certificate Authority
**Learning outcomes:** generating a self-signed root CA certificate with OpenSSL; identifying the Basic Constraints extension that marks a CA certificate; understanding why root CA certificates are self-signed.
**Flag:** the literal value `CA:TRUE` from the decoded certificate's Basic Constraints extension.

### Level 2: Find Your Personalized Domain
**Learning outcomes:** none beyond reading the sandbox's own per-instance configuration (mirrors the DNS Infrastructure Lab's "Find Your Personalized Domain" level).
**Flag:** the personalized domain label (`custom_domain_label`).

### Level 3: Generate and Sign Your Server Certificate
**Learning outcomes:** generating a CSR with Subject Alternative Names (`-addext`); understanding the `copy_extensions` OpenSSL CA option and why it's off by default; signing a certificate with a self-made CA using the `policy_anything` policy.
**Flag:** the exact `copy_extensions = copy` configuration line.

### Level 4: Deploy Your HTTPS Site
**Learning outcomes:** deploying a certificate/key pair in an Apache VirtualHost; troubleshooting a passphrase-protected private key blocking Apache's automatic startup; importing a custom root CA into Firefox's trust store; recognizing that trusting the issuing CA is what makes the connection succeed with no browser warning.
**Flag:** per-sandbox text (`flag_deploy`) shown on the deployed page, retrievable only once the whole chain (cert generation -> signing -> transfer -> Apache config -> Firefox trust) actually works.

### Level 5: Discover Your MITM Target
**Learning outcomes:** none beyond reading the sandbox's own per-instance configuration.
**Flag:** the personalized MITM-target domain label (`target_domain_label`).

### Level 6: MITM Attack Without a Matching Certificate
**Learning outcomes:** performing the PDF's Task 5 (DNS-poisoning emulation via `/etc/hosts`, name-based virtual hosting with a mismatched certificate); reading OpenSSL's hostname-verification failure directly (`openssl s_client -verify_hostname`, error code 62).
**Flag:** the fixed OpenSSL verification error code `62` (`X509_V_ERR_HOSTNAME_MISMATCH`).

### Level 7: MITM Attack With a Compromised CA
**Learning outcomes:** performing the PDF's Task 6; understanding that a compromised root CA's private key lets an attacker forge a certificate for *any* domain name, defeating PKI's hostname check entirely; observing a fully successful, browser-silent MITM attack.
**Flag:** the fixed OpenSSL verification return code `0` (`ok`).

## License

This work is licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0

## Attribution

Game design and topology style based on `library-junior-hacker` (CyberRangeCZ), itself based on:
junior-hacker (https://gitlab.ics.muni.cz/muni-kypo-trainings/games/junior-hacker), Cybersecurity Laboratory, Faculty of Informatics, Masaryk University.

Tasks adapted from the **SEED Labs Public-Key Infrastructure (PKI) Lab**, Wenliang Du, Copyright (c) 2018, free to use for non-commercial educational purposes (see the attached PDF for the original license statement). This derivative training is likewise for non-commercial educational use only.
