# 0010. Kessai serializer: pin the CPB revision and state equality with CPB `jcs`

- Status: Accepted
- Date: 2026-12-06
- Scope: wording of the Kessai serializer's citation. No code or digest changes.
- Source: Maura, 2026-12-06, after a check of the Canonical Payload Binding (CPB) draft.

## Context

Credence names its serializer "Kessai serializer: JCS (RFC 8785) with NFC normalization, bound using the SCITT Canonical Payload Binding `jcs` construction" (decisions 0001 and 0002). CPB is an individual Internet-Draft that changes between revisions. In `draft-mih-sokolov-scitt-payload-binding-06`:

- `jcs` is active: plain RFC 8785 JCS, SHA-256, lowercase hex, with no NFC pass and no integer restriction;
- `jcs-n` (JCS plus removal of null and empty members) was withdrawn on 2026-08-18 and is unavailable for new use.

A reader could confuse the two, and could read "JCS with NFC normalization" as a construction CPB does not define.

## Decisions

1. **Pin the revision.** The CPB reference is `draft-mih-sokolov-scitt-payload-binding-06`. Credence uses `jcs`, never `jcs-n`. Its canonicalizer (custody `impl/canon.py` at `5dc15ff6fb097dc5f4a47e72969fae4a296620a5`) removes no null or empty members.
2. **State the equality.** Credence admits only NFC text, integers within ±(2**53 − 1), and no top-level `address` member. NFC folding therefore changes no admitted object, and for every Credence canonical object the digest equals the CPB `jcs` digest.
3. **No rebinding.** The serializer keeps its name and implementation. It is not renamed to `uor-jcs-nfc` (build plan, "Name it exactly").

Decisions 0001 and 0002 are kept as written.
