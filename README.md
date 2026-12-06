# PKI Lab

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-orange.svg)](https://creativecommons.org/licenses/by/4.0/)

Linear training for [CyberRangeCZ Platform](https://docs.platform.cyberrange.cz/), built from the `library-junior-hacker` scenario template and adapted to cover the **SEED Labs Public-Key Infrastructure (PKI) Lab** (becoming a CA, issuing and deploying a server certificate, Man-In-The-Middle attacks with and without a compromised CA).

## Game Levels Summary
- become a root Certificate Authority (self-signed `ca.crt`/`ca.key`), identify the Basic Constraints field that marks it as a CA
- discover a personalized domain label (different per sandbox)
- generate a CSR with two Subject Alternative Names, sign it with the student's own CA (`copy_extensions = copy`)
- copy the certificate/key to a second machine (`server`, real `scp`, no shared Docker volume) and deploy it in an Apache VirtualHost, then trust the CA in Firefox and browse to a flag page over HTTPS
- discover a second personalized "MITM target" domain label
- Man-In-The-Middle attack using a certificate that doesn't cover the target name (`/etc/hosts` poisoning + `openssl s_client -verify_hostname`) - observe the hostname-mismatch failure
- Man-In-The-Middle attack with a **compromised CA**: forge a matching certificate with the same root CA's private key and observe the attack now succeeding completely transparently

Scored **20/20 points**, hint penalties between **0.5 and 2 points** per hint. See `game_design.md` for the full point breakdown.

## Topology summary
|Host|Image|Flavor|
|-|-|-|
|client|seed|m1.medium|
|server|seed|m1.medium|
|router|debian-12-x86_64|m1.medium|

Only **2 hosts + 1 router = 3 VMs total**. `client` plays every role the SEED Labs PKI Lab PDF gives to the single VM (CA operator, Firefox browser, MITM victim); `server` plays the role of the Docker container that hosts Apache in the PDF. No packet sniffing is needed anywhere in this lab.

## Before you deploy this sandbox

1. **`seed` base image, with a desktop/Firefox.** Like the previously converted TCP/IP Attack Lab, this topology assumes an image literally named `seed` that includes a desktop environment and Firefox (accessed through the platform's "Open GUI" action), since Tasks 4-6 require manually importing a CA certificate into Firefox and browsing to test it - this cannot be done headlessly. If your catalog uses a different image name/flavor, update `topology.yml` accordingly.
2. **`m1.medium` flavor.** Same note - make sure this flavor name exists in your OpenStack/cloud backend; swap it in `topology.yml` otherwise.
3. **Attach the PDF.** The SEED Labs `Crypto_PKI.pdf` handout is referenced throughout the level text (section numbers) but is not embedded in `training.json`. Upload it as an attachment on the `Introduction` level (or on each relevant training level) through the CyberRangeCZ admin UI after import.
4. **No shared volume between `client` and `server`, on purpose.** The original PDF relies on a Docker bind-mount to move certificate/key files between the VM and the container automatically. Here the student must genuinely `scp` files across, which is arguably a more realistic exercise (and does not depend on any CyberRangeCZ feature equivalent to Docker volumes).
5. **Both MITM "target" and "own" domains are entirely fictional and internal to this sandbox.** The original PDF's Task 5/6 ask students to pick/impersonate a real external website (even a real bank or social network, to "steal" its login page). This version keeps the lesson (hostname mismatch vs. fully successful transparent MITM, demonstrated through `openssl s_client -verify_hostname` return codes) with no dependency on the public internet and no ethical concerns about impersonating a real brand or stealing real credentials. See `INSTRUCTOR_NOTES.md` for the reasoning.
6. This has **not been deployed/tested on an actual CyberRangeCZ Platform instance** - it was authored from the `library-junior-hacker` template and the attached PDF only. Please dry-run the Ansible provisioning and walk through every level yourself before assigning it to students.

## License

This repository uses a dual licensing approach:

* The code (Ansible and custom code) is licensed under the terms of the MIT License (https://opensource.org/license/mit).
* The game design is licensed under a Creative Commons Attribution 4.0 International License (CC BY 4.0).

**Attribution:**

Topology/role structure based on `library-junior-hacker` (CyberRangeCZ), itself based on junior-hacker (https://gitlab.ics.muni.cz/muni-kypo-trainings/games/junior-hacker), Cybersecurity Laboratory, Faculty of Informatics, Masaryk University.

Tasks adapted from the **SEED Labs Public-Key Infrastructure (PKI) Lab**, Copyright (c) 2018 Wenliang Du, free to use for non-commercial educational purposes.
