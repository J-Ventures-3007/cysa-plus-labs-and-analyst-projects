# Identifying a Network Scan in Packet Capture

**Lab ID:** CYSA-C03-A01  
**Status:** Completed and evidence verified  
**Performed:** October 1, 2026 (about 69 minutes)

## Objective

Generate normal web traffic and a small authorized port scan on an isolated network, capture both, and explain which packet patterns distinguish routine use from reconnaissance.

## Scope and Safety

Traffic ran only between two virtual machines on an isolated lab network with no route to the internet or my home network. The Windows VM was powered off during the exercise. The scan was limited to four ports on one intentionally vulnerable target.

## Environment and Tools

- Ubuntu host running QEMU/KVM and libvirt with an isolated virtual network
- Kali Linux analyst VM: Nmap, Wireshark, `curl`
- Metasploitable 2 target VM

## Procedure

1. Verified both VMs were on the isolated network and confirmed their addresses.
2. Started a Wireshark capture on the Kali interface.
3. Generated a baseline: one HTTP `HEAD` request with `curl -I`.
4. Ran a bounded SYN scan: `nmap -sS -p 22,80,443,8080 --reason <target>`.
5. Filtered the capture for SYN, SYN/ACK and RST/ACK packets and matched them to Nmap's output.
6. Shut the VMs down cleanly.

## Results

The baseline request returned `200 OK` from an Apache 2.2.8 server.

| Port | Nmap state | Packet evidence |
|---|---|---|
| 22/tcp | open | SYN → SYN/ACK |
| 80/tcp | open | SYN → SYN/ACK |
| 443/tcp | closed | SYN → RST/ACK |
| 8080/tcp | closed | SYN → RST/ACK |

The scanner sent each probe from one high-numbered ephemeral source port to a different destination port in quick succession. Replies came back from the service ports to that ephemeral port. A single client making a normal connection does not produce that fan-out across several destination ports.

## Analysis

A multi-port SYN pattern from one source in a short time is a strong sign of scanning. It is not, by itself, a sign of malicious intent: authorized scanners and inventory tools produce the same pattern. Deciding what it means needs context such as who owns the source, whether the scan was authorized, its timing and what happened next.

## Skills Demonstrated

- Packet capture and display filtering in Wireshark
- TCP handshake and port-state analysis
- Correlating scanner output with packet evidence
- Distinguishing ephemeral client ports from service ports
- Contextual interpretation of reconnaissance activity

## CySA+ / Analyst Competency Mapping

- Security operations: analyzing indicators of potentially malicious network activity

## Lessons Learned

- Port-state conclusions are strongest when Nmap and the packet capture agree.
- Reply direction matters: misreading which side used the ephemeral port reverses the story.
- A scan is a behaviour, not a verdict.

## Sanitization

This write-up omits lab IP addresses, MAC addresses, interface names, screenshots, capture files and copyrighted book questions.
