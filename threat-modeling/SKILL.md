---
name: threat-modeling
description: Builds a threat model for a software system from a written description, architecture notes or a data flow diagram. Uses STRIDE per element and attack trees for the highest-risk goals, then ends in a ranked list of mitigations with owners. Use when a user asks for a threat model, a STRIDE analysis, an attack tree, a security design review, trust boundaries, abuse cases, or "what could go wrong" with a new feature, API, service or architecture diagram.
---

# Threat Modeling

Turns a system description into a written threat model: a data flow view, threats found with STRIDE, attack trees for the worst outcomes, and ranked mitigations.

## When to use

- A new service, feature, integration or major change needs a design-time security review.
- The user has a diagram (image, Mermaid, draw.io export) or prose and asks "what are the threats?"
- An existing threat model needs updating after an architecture change.

## When not to use

- Testing a live system (scanning, exploitation). That is penetration testing and needs written authorization from the system owner.
- Compliance gap checks against a named framework. Point the user to that framework's control list instead.

## Before you start

Ask for, or confirm:

1. Scope: which system, which version or change, what is out of scope.
2. The assets that matter: data types (credentials, payment data, personal data, secrets), money flows, availability needs.
3. Actors: anonymous users, signed-in users, admins, partner systems, internal staff, CI/CD.
4. Deployment facts: cloud or on-prem, identity provider, network zones, third-party services, where secrets live.
5. Existing controls already in place (auth method, encryption, WAF, logging).

If the user gives real hostnames, keys or customer data, keep them in the local file only and replace them with placeholders in anything shared.

## Workflow

1. **Model the system.** Write a data flow diagram as Mermaid so it can be reviewed and versioned. Use four element types: external entity, process, data store, data flow. Draw each trust boundary as a subgraph.

   ```mermaid
   flowchart LR
     user([Browser user]) -->|HTTPS login| api[API service]
     subgraph VPC [Trust boundary: VPC]
       api -->|SQL over TLS| db[(Orders DB)]
       api -->|enqueue job| q[(Queue)]
       q --> worker[Worker]
     end
     worker -->|HTTPS webhook| psp([Payment provider])
   ```

2. **List elements in a table** with ID, type, trust zone, data handled.

3. **Apply STRIDE per element.** Use the standard mapping as a starting point:

   | Element | S | T | R | I | D | E |
   |---|---|---|---|---|---|---|
   | External entity | x |   | x |   |   |   |
   | Process | x | x | x | x | x | x |
   | Data store |   | x | x* | x | x |   |
   | Data flow |   | x |   | x | x |   |

   (*Repudiation applies to stores that hold logs.) S = Spoofing, T = Tampering, R = Repudiation, I = Information disclosure, D = Denial of service, E = Elevation of privilege. Focus extra effort on flows that cross a trust boundary.

4. **Write each threat as one row:** ID, element, STRIDE category, threat statement ("An attacker who X can Y, resulting in Z"), preconditions, existing controls, likelihood, impact.

5. **Build attack trees** for the two or three worst outcomes (for example "read another tenant's orders"). Root is the attacker goal; children are OR or AND sub-goals; leaves are concrete actions. Write them as nested lists or Mermaid:

   ```
   Goal: Read another tenant's orders (OR)
   - Abuse API authorization (OR)
     - Change tenant_id in request (IDOR)
     - Replay a token from another tenant
   - Access DB directly (AND)
     - Obtain DB credentials (leaked in logs, CI variables)
     - Reach DB network (exposed port, compromised worker)
   ```

   Mark the cheapest leaf path; that is where mitigations pay off first.

6. **Rate risk.** Use a simple likelihood x impact scale (1 to 3 each) unless the user's org uses a named method such as DREAD, OWASP Risk Rating or CVSS for findings. State the method used.

7. **Map mitigations.** For each threat give a specific control, not a category: "enforce tenant_id from the token claim on the server, ignore client value" rather than "add access control". Reference OWASP ASVS or the OWASP Cheat Sheet Series where a standard control exists.

8. **Rank the mitigation list** by risk reduced per unit of effort. Group into: fix before launch, fix next, accept with rationale.

## Checks / Common mistakes

- Every trust boundary crossing has at least one threat row. Boundaries are where most real bugs live.
- Do not stop at the happy path: include admin tools, background jobs, CI/CD, backups, logging pipelines and third-party webhooks.
- Threats must be specific to this system. Generic lists ("SQL injection") without an element and path are noise.
- Separate existing controls from proposed ones so nobody assumes a gap is covered.
- Note assumptions explicitly (for example "TLS terminates at the load balancer"). Wrong assumptions are the top cause of missed threats.
- Accepted risks need a named owner and a reason.
- State that the model is a design aid. High-impact systems (payments, health data, safety) need review by a qualified security professional before decisions are final.

## Output

A single Markdown document with:

1. Scope, assumptions and assets.
2. Mermaid data flow diagram with trust boundaries.
3. Element table.
4. Threat table (STRIDE, likelihood, impact, risk).
5. Attack trees for the top goals.
6. Ranked mitigation list with suggested owner and priority bucket.
7. Open questions for the system owner.
