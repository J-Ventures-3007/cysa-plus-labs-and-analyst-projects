# Lab Host Baseline and CIS Benchmark Hardening Review

**Lab IDs:** CYSA-C02-L01, CYSA-C02-L04  
**Status:** Completed and evidence verified  
**Performed:** September 27 and 29, 2026

## Objective

Confirm that the Linux lab host was ready to run isolated virtual machines, then compare a Windows 11 workstation with the CIS Microsoft Windows 11 Stand-alone Benchmark: check three recommendations, apply one low-risk change, and verify the result.

## Scope and Safety

Both systems are owned by me. The benchmark review is a targeted check of selected controls, not a full CIS compliance assessment. Only one change was made, chosen because it was low risk and easy to reverse.

## Environment and Tools

- Ubuntu Linux host: `lscpu`, `/dev/kvm`, QEMU/KVM, libvirt, virt-manager, `virsh`, UFW
- Windows 11 Pro workstation (not domain-joined): `auditpol`, `gpupdate`, `reg query`, Local Group Policy Editor
- CIS Microsoft Windows 11 Stand-alone Benchmark v5.0.0 (dated March 25, 2026), accessed September 29, 2026

## Lab 1 — Lab Host Baseline (CYSA-C02-L01)

This supplemental step was not one of the book's activities. It documented that the host could support the lab before any virtual machine was built:

- Hardware virtualization was present (VT-x in `lscpu`) and `/dev/kvm` was available.
- Memory and free storage were sufficient for several concurrent virtual machines.
- QEMU, libvirt and virt-manager were installed; group membership and a working `qemu:///system` connection were verified after a session refresh.
- UFW was active from the Chapter 1 lab.

## Lab 2 — CIS Benchmark Review (CYSA-C02-L04)

| Recommendation | Expected | Found | Action |
|---|---|---|---|
| 17.2.2 Audit Security Group Management | Success | Success (`auditpol`) | None, already compliant |
| 17.5.4 Audit Logon | Success and Failure | Success and Failure | None, already compliant |
| 18.6.23.2.1 Automatic connection to suggested open hotspots, networks shared by contacts and paid hotspots | Disabled | Not Configured (registry value missing) | Set to Disabled |

For 18.6.23.2.1, the policy was set to Disabled, `gpupdate /target:computer` completed, and `reg query` then showed the `AutoConnectAllowedOEM` value as `0x0`, which confirmed the change reached the registry. Microsoft Defender Tamper Protection was also observed On.

The book refers to this setting by a printed page number that no longer matches the current benchmark edition. The setting was traced by its heading and recommendation ID instead, which is the reliable way to follow benchmark guidance across releases.

## Evidence

Private evidence includes host-readiness screenshots up to the last readiness checkpoint, pasted `auditpol`, `gpupdate` and `reg query` output, a short screen recording of the policy selection, and a worksheet covering each selected control's rationale, impact, remediation and rollout concerns.

## Findings

- Two of the three selected controls already matched the benchmark.
- The hotspot auto-connect policy was unset. On a laptop this would allow automatic joining of networks the user never chose.

## Analysis: Organization-Wide Rollout

Disabling hotspot auto-connect has little cost for managed devices but may surprise users who rely on it while travelling; it should be announced and deployed through Group Policy or device management rather than set by hand. Audit settings add log volume, so collection and retention capacity should be checked before enabling them widely.

## Skills Demonstrated

- Virtualization host readiness checks
- Reading and applying CIS Benchmark recommendations
- Windows audit policy review
- Group Policy change and registry verification
- Distinguishing "not configured" from an explicit setting
- Change scoping and rollout analysis

## CySA+ / Analyst Competency Mapping

- Security operations: system hardening and configuration baselines
- Vulnerability management: configuration review against a standard

## Lessons Learned

- Follow benchmark items by ID and heading, not page number.
- A missing registry value is not the same as an explicit Disabled setting.
- Run `gpupdate` and `reg query` as separate steps, then compare the actual value with the recommendation.

## Sanitization

This write-up omits host names, account names, hardware serials, screenshots, recordings and copyrighted benchmark text beyond recommendation IDs and titles.
