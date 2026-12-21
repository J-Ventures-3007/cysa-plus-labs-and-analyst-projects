# Security Operations Foundations: Host Firewalls, Test Planning and Tool Recognition

**Lab IDs:** CYSA-C01-L01, CYSA-C01-L03, CYSA-C01-L04, CYSA-C13-X-COMP (Linux companion)  
**Status:** Completed. Evidence verified for the Linux companion; two Windows items carry stated evidence limits (see Evidence and Limitations)  
**Performed:** September 26–27, 2026

## Objective

Verify and configure host firewall profiles on Windows and Linux, prove an inbound rule works by testing it rather than reading it, draft a penetration testing plan that defines scope and authorization before any testing, and match common security tools to their functions.

## Scope and Safety

All work used systems I own. The Windows activity ran on a physical Windows 11 workstation instead of the Windows Server 2022 system the book assumes, and that difference is noted where it matters. The Linux test used a network namespace on the same host, so no other device was touched. The test plan is a planning document only: no test was run against anything.

## Environment and Tools

- Windows 11 workstation: Windows Defender Firewall, Control Panel network profiles
- Ubuntu Linux host: UFW, `ip netns`, `ss`, `apt`, Python 3 for a temporary listener
- Planning and reference: book activities for Chapter 1

## Lab 1 — Windows Firewall Profile and File and Printer Sharing (CYSA-C01-L01)

The Private firewall profile was confirmed On. The active home network had been classified as Public, so it was changed to Private, which is the correct profile for a trusted home network and the one the sharing rule should apply to. File and Printer Sharing was then allowed for the Private profile only and left unchecked for Public, so the service is not exposed on untrusted networks.

## Lab 2 — Linux Firewall Companion (CYSA-C13-X-COMP)

**Baseline.** UFW was installed but inactive. It was enabled with default deny incoming, allow outgoing, routed disabled and low logging.

**Attack surface review.** Two BitTorrent client packages and five remote desktop client packages were purged after an `apt` simulation confirmed nothing else depended on them; `apt autoremove` was deliberately not run. A targeted search found no remote-server or peer-to-peer packages left, and the GNOME remote desktop services were confirmed disabled and inactive. The local network discovery service was kept on purpose for printer discovery, and that decision is recorded rather than hidden.

**Functional test.** A network namespace and virtual Ethernet pair stood in for a second machine, with a temporary TCP listener on the host:

| Step | Rule state | Connection result |
|---|---|---|
| 1 | No allow rule | Refused (exit 11) |
| 2 | Narrow allow rule for one port from the namespace address only | Connected (exit 0) |
| 3 | Rule deleted | Refused (exit 11) |

The test proved the rule controlled the host's inbound path through the virtual interface. It did not test a physical Wi-Fi peer, and the write-up says so. The listener, namespace, virtual interface and test directory were removed afterwards, and a final check showed UFW active with no user-added rules.

## Lab 3 — Penetration Testing Plan (CYSA-C01-L03)

A plan was written for testing my own home systems before any test takes place. It sets a proposed testing window of 4:00 to 6:00 a.m. Central time, defines the owned-systems scope, lists prohibited actions and exclusions, and sets stop conditions and rules for when testing may later begin. Exact targets, network identifiers, the test date, contacts and the authorization signature were left blank on purpose: they are filled in only when a real test is scheduled.

## Lab 4 — Security Tool Recognition (CYSA-C01-L04)

Eight tools were matched to their functions: firewall, decompiler, antivirus, network access control, Group Policy Object, hash, honeypot and web application firewall.

## Evidence and Limitations

- Linux companion: 47 numbered screenshots (E01–E47), a command reference and a plain-language report. Evidence verified.
- Windows profile change: verified from reviewed screenshots. The final File and Printer Sharing state (Private on, Public off) was set and reported, but no final-state screenshot was saved, so that one setting is reported as completed and not independently verified.
- Tool recognition: completion rests on the contemporaneous lab record; the original marked matching sheet was not retained.
- Lab review: 19 of 26 selected-response questions correct (73.1%).

## Findings

- The active home network was classified as Public, which would have applied the stricter profile to a trusted network and left the sharing rule pointed at the wrong profile.
- UFW was inactive on the Linux host until this lab; it is now active with a default-deny inbound policy.
- Seven unneeded client packages were removed, reducing the software that could be abused.

## Recommendations

- Save a final-state screenshot for every configuration change, not just the starting state.
- Keep network discovery services only where a stated need exists, and record the reason.
- Prove firewall rules with a before, during and after connection test.

## Skills Demonstrated

- Host firewall configuration on Windows and Linux
- Network profile management
- Attack surface reduction and package review
- Functional rule testing with network namespaces
- Clean-up and verification after testing
- Scope, authorization and rules-of-engagement planning
- Honest reporting of evidence gaps

## CySA+ / Analyst Competency Mapping

- Security operations: host-based controls and configuration review
- Vulnerability management: attack surface reduction
- Reporting and communication: scope and limitation statements

## Lessons Learned

- An allow rule does not create a service. A blocked port and a stopped listener look different, and the test should tell them apart.
- A rule is only proven when traffic is shown to pass with it and fail without it.
- Planning documents should leave real targets blank until a test is actually authorized.

## Sanitization

This write-up omits IP addresses, interface and host names, account names, screenshots, copyrighted book questions and keyed answers. Detailed evidence remains in the private course record.
