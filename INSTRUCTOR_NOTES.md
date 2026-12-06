# Instructor notes

Design decisions made while converting the SEED Labs PKI Lab PDF into this CyberRangeCZ training, for whoever maintains this sandbox next.

## 1. Only 2 hosts + 1 router, by design

The earlier SEED Labs conversions in this family of sandboxes (TCP/IP Attack Lab, DNS Infrastructure Lab) both had to be reduced in VM count after hitting OpenStack project quota limits on real deployments. This lab was designed minimally from the start: the PDF itself only ever uses **one VM** (for the CA + Firefox browsing) and **one container** (Apache). The natural 1:1 mapping is exactly 2 hosts, so there was never a reason to start larger and consolidate afterwards.

## 2. No shared folder between `client` and `server`

In the original PDF, the VM and the Apache container share a Docker bind-mount (`./volumes:/volumes`), so a certificate generated on the VM is instantly visible inside the container - no file transfer step exists in the PDF at all. This sandbox has two genuinely separate machines with no such mechanism, so the student must `scp` the certificate and key across themselves. This is treated as a feature, not a gap: it's a more realistic exercise (in the real world, a CA and a web server are essentially never the same machine with a shared filesystem), and the extra step costs nothing pedagogically - "get the file from your workstation onto the server you're actually deploying it on" is itself a skill worth exercising.

## 3. Why `target_domain_label` is a fictional, sandbox-internal domain, not a real external site

The PDF's Task 5/6 explicitly ask students to pick a **real** popular website - "a banking site and social network site" - and, in Task 5's narrative framing (though the lab stops short of actually doing this against a real site), to demonstrate that a victim could be tricked into typing real credentials into a fake login page.

This was deliberately not carried over, for three independent reasons:
1. **No real-site dependency.** A sandbox that depends on a specific external site being reachable, unchanged, and not detecting/blocking the "attack" traffic is fragile and will break over time.
2. **Ethics/safety.** Actually building a convincing fake login page for a real bank or social network, even inside a closed sandbox, crosses a line this project avoids throughout (the same principle that excluded any real packet-capture/sniffing-based attack from the other labs in this series). Nothing in this version asks students to design a credential-phishing page at all - the entire lesson is demonstrated purely at the TLS/certificate layer (`openssl s_client -verify_hostname`), which is both sufficient to teach the PKI concept and inherently safer.
3. **Gradability.** A fixed, discoverable OpenSSL verification return code (`62` then `0`) is a clean, deterministic flag. "Did the fake login page look convincing enough" is not something this platform's flag-matching can grade at all.

If you want to restore the PDF's original flavor (a believable-looking fake site) as an optional, ungraded bonus exercise, the two VirtualHost blocks in `roles/server/files/apache_vhost_example.conf` are exactly where a student could add real HTML content - nothing in the graded flags depends on what the impersonation site's DocumentRoot contains.

## 4. Why no packet sniffing anywhere

Consistent with the other labs in this series, this training avoids any task that requires capturing or inspecting network traffic (Wireshark/tcpdump), even though the *other* SEED Labs TLS Lab PDF (a closely related, not-yet-converted lab) explicitly asks for this. Every task in the PKI Lab PDF itself is naturally sniffing-free already - it is entirely about certificate generation, OpenSSL/Apache configuration, and browser trust - so no adaptation was needed on this front for this specific lab.

## 5. Why a GUI-capable `seed` image is required here (unlike the DNS lab)

The DNS Infrastructure Lab conversion used headless `debian-12-x86_64` images throughout, because nothing in that lab needs a graphical browser. This lab's Tasks 4-6 explicitly require importing a certificate into Firefox's trust store via its preferences GUI (`about:preferences#privacy`) - there is no headless/CLI equivalent to "click Import, then tick Trust this CA to identify web sites" that would teach the same lesson (a browser's actual, real-world certificate-trust UI is the point). This reuses the same `seed` image convention established for the TCP/IP Attack Lab, which already assumes GUI access via the platform's "Open GUI" action.

## 6. Reusing the root CA's key across levels is intentional, not a shortcut

Some might expect the "compromised CA" scenario (Task 6 / Level 7) to involve a *different* CA, stolen specifically for that scenario. The PDF is explicit that this is not the intent: "we assume that the root CA created in Task 1 is compromised by an attacker, and its private key is stolen." The whole point is that the student already possesses `ca.key` from Level 1 onward, and the "compromise" is simply a narrative reframing of a capability the student (as the lab's own CA operator) has had the entire time - which is itself the lesson: whoever controls a trusted root CA's private key can silently forge a valid certificate for any domain, no actual network attack needed.

## 7. Suggested fallback if this still needs to shrink further

If, despite being only 2 hosts + 1 router, this sandbox still hits an OpenStack quota ceiling in your environment, the only remaining consolidation would be merging `client` and `server` onto a single VM (running Apache locally and using `127.0.0.1`/a loopback alias instead of a second machine for the `scp` step). This was not done by default because it would remove the one explicitly-called-out realistic step (transferring files to a separate server) described in section 2 above - only do this as a last resort, and update Level 4's content to drop the `scp` instructions accordingly.
