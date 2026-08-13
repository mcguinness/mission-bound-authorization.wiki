# FAQ: Intent, Authority, and Enforcement

Common questions about how a Mission's intent becomes enforceable authority, answered against the current drafts. See the [Editor's Copies](https://mcguinness.github.io/mission-bound-authorization/) for the normative text.

## Is the Shaper's proposed intent structured along AS-provided guiding metadata?

Yes. Think of it as two parts. The intent is the plain-language ask: what the task is, which resources, how long. The concrete permissions ride next to it as a standard RFC 9396 `authorization_details` request, using whatever types the server advertises in its metadata, so a Shaper learns the vocabulary the same way any RAR client does. The important nuance: everything the client sends is a proposal, not a grant. The server derives what is actually allowed from its own policy, and records both what was asked and what was granted, each under its own hash. (Runtime obligations, in the XACML sense, live on the enforcement side, not in the intent.)

## How does a proposed intent become the Mission's authority? What components process it?

One approval event does all of it. The server checks the proposal against schema and policy, derives the actual authority (a deterministic policy artifact, no model in the loop), shows the approver the task, the ask, and the derived result together, and on consent creates the Mission as active. Three hashes are committed at that moment: what the work is, what was asked for, and what was granted, plus a record of whose authority the approval rests on. The moving parts: the Mission Issuer (your AS, or a standalone server if you cannot change the AS), the derivation policy, an agent registry as input, an approver channel (a human, or policy inside a ceiling a human already consented to), and optionally signed consent evidence. One rule caps it all: an approval can never grant more than the approver could grant.

## Is there anything organizations can use today that comes close?

Pieces, but nothing that joins them. IGA tools own the approval workflow, but they produce standing entitlements, not a task with a lifecycle. RAR gives a fine-grained request language, but per token, with no durable record. Transaction Tokens carry context for minutes, not for a whole undertaking. AuthZEN PDPs decide at the point of use, but have no approved-task object to consult. Gateways and MCP allowlists bound routes, not authority. AAuth is the closest thing to the whole shape; it grew its own mission layer, and I treat it as a sibling, not a competitor. GNAP's grant negotiation is the nearest protocol analog. What is missing everywhere is the durable record tying approval to issuance, enforcement, and audit. That record is the layer.

## What is the intent/authority in the P\*P model? A form of PIP?

On the wire, yes: the Mission Issuer acts as a PIP, and the PDP stays yours. But the Authority Set is more than an attribute. It is a standing decision made at approval that the PDP must never exceed, combined at runtime with live resource policy. It reaches the PDP either inside the token or as a projection of the record. The intent text itself is provenance, what the approver read, not a PDP input. The permit that comes back is a lease: short-lived, parameter-bound, with its duties (expiry, use limit, evidence) spelled out as obligations the PEP must fulfill.

## Do clients request fine-grained RAR types evaluated against the Mission, leaving the RS model unchanged, with enforcement achieved by AS refusal?

Yes, that is literally how the wire works: clients send standard RAR, the server narrows it. Two refinements. Requests are checked against the derived Authority Set, not the intent text: the text is what the human approved, the Authority Set is what gets enforced. And "the AS refuses to issue" is the whole story only at the Baseline level, where the resource server is deliberately untouched and worst-case exposure is one token lifetime. The stronger level adds a second checkpoint: a PEP asks a PDP before each consequential action, and that check sees the live Mission. The two are independent, and strictly stronger together.
