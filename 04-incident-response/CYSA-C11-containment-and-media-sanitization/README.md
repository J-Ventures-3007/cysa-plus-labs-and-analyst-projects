# Chapter 11 — Containment Options and Media Sanitization Decisions

**Lab IDs:** CYSA-C11-L01, CYSA-C11-L02  
**Status:** Completed and evidence verified (worksheet exercises)  
**Performed:** October 5, 2026

## Portfolio summary

Two tabletop exercises: identifying containment methods from network diagrams, and tracing a storage-media disposal decision through NIST SP 800-88 logic. No live containment action, firewall change or physical sanitization was performed, and none is claimed.

## Labs completed

| Lab | Focus | Result |
|---|---|---|
| CYSA-C11-L01 | Containment from visual clues | Correctly identified segmentation, isolation and removal from three diagrams, and justified each from what the diagram actually shows. |
| CYSA-C11-L02 | Media sanitization and disposal | Traced six decision points and eight routes, choosing Clear, Purge or Destroy from confidentiality, reuse, organizational control and media type. |

## Approach

**Containment (L01).** For each diagram I named the method, then separated what the topology shows from what it does not: a diagram can show that a host sits on its own segment, but it cannot show that the firewall rules work. One explanation of a responder access path was corrected during review because it described a connection the diagram didn't show. For each method I noted the operational cost, who must approve it, how to monitor it and how to reverse it.

**Sanitization (L02).** I worked every branch of the flowchart. For high-confidentiality media that will be reused but is leaving the organization's control, my first answer was Purge; the completed record corrects this to Destroy, which is what the decision logic requires. The correction is kept in the record rather than erased.

## Results and lessons

- A diagram supports classifying a topology, not proving a control works.
- A failed ping alone doesn't prove isolation; intended and prohibited paths both need testing, along with policy evidence and monitoring.
- Deleting files or quick-formatting a drive is not sanitization.
- Clear, Purge and Destroy depend on confidentiality, reuse, organizational control and the storage technology.

## Evidence and limitations

Evidence is the completed worksheets, the lab report and the completion review. The textbook diagrams and flowchart are not reproduced here. Any real sanitization must follow the current NIST SP 800-88 revision and a media-specific procedure.

## Skills demonstrated

- Containment strategy selection (segmentation, isolation, removal)
- Evidence-bounded reasoning from diagrams
- NIST SP 800-88 sanitization decisions
- Recording and correcting analytical errors transparently

## Sanitization

This write-up omits copyrighted book images, questions and keyed answers.
