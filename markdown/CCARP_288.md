# CCARP - Bộ câu hỏi và đáp án

Source: `C:\Users\vutq4\Downloads\CCARP_288_dump` - 288 questions. Đáp án đúng **bold** + ✅.

---

## Câu 1 (ID 117341) - _Yes/No từng mệnh đề_

You are evaluating model-selection claims used by a peer team.

For each statement, select yes if the statement is generally true. Otherwise, select no.

Lựa chọn: Yes / No

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Heavier-reasoning models typically consume more of the rate limit and run more slowly than lighter models on the same input. | ✅ **Yes** |
| B | A representative-sample evaluation on the target workload is the right basis for confirming a model selection. | ✅ **Yes** |
| C | The most capable model is always the right choice regardless of the workload profile. | ✅ **No** |
| D | Tiered routing can serve routine traffic with a lighter model while reserving a heavier model for traffic that needs its capability. | ✅ **Yes** |
| E | Selecting a model based on which version was most recently announced is the right basis for production decisions. | ✅ **No** |

---

## Câu 2 (ID 3530) - _Chọn 1_

At Lakeside Analytics, a data team runs a local MCP server that connects an assistant to a warehouse catalog. The server fails on its first launch, then starts normally on later launches, and the team noticed operating-system permission prompts during that first attempt. Which response is most appropriate?

- **A. Treat the first-run permission grant as the likely cause, record the expected behavior in onboarding guidance, and confirm that later launches succeed.** ✅
- B. Reinstall the operating system to clear permission state, without first checking whether the one-time grant explains the failure.
- C. Turn off operating-system permission prompts entirely, accept the security trade-off, and proceed without checking whether the failure happens again.
- D. Treat the first failure as a permanent defect, replace the MCP server, and skip checking whether later launches succeed.

**Đáp án đúng: A**

---

## Câu 3 (ID 117276) - _Chọn 1_

Priya is the platform lead at Northgate Logistics, a freight company with 260 drivers and 48 depots. She is deploying a Claude agent that runs through an eight-hour shift handling shipment exceptions. About 70 percent of requests are routine status checks that must be answered within two seconds, while the remaining requests are ambiguous rerouting decisions where a wrong choice can strand a load or breach a customer service level agreement. The team has a fixed token budget for the shift and must keep both latency for routine work and accuracy for rerouting decisions within target. What effort strategy should Priya adopt?

- A. Set high effort for every request so the agent reasons as deeply as possible on both routine checks and rerouting decisions.
- B. Set low effort for every request so routine checks stay fast and token use stays low across the whole shift.
- C. Tune temperature down for rerouting decisions and up for routine checks to control how carefully the agent reasons.
- **D. Use lower effort for routine status checks and higher effort for ambiguous rerouting decisions, matching reasoning to the stakes and latency need of each task.** ✅

**Đáp án đúng: D**

---

## Câu 4 (ID 3544) - _Chọn 1_

At Beacon Logistics, a 90-person freight company, an engineer is using Claude Code to update a deployment script for the dispatch system. The session reports a permission denial for an action the engineer expected to be allowed, and the team needs to resolve it without weakening unrelated controls. Which resolution step is most appropriate?

- A. Tell the engineer to keep retrying the denied action exactly as written until the denial disappears, without checking the active permission rules to see whether the denial is intentional.
- B. Switch off the permission system in every scope to clear the denial, removing all tool-pattern and deny-rule controls instead of finding and amending the specific rule.
- **C. Inspect the active permission rules across all scopes, managed, command-line, local, project, and user, to find which rule is denying the action and confirm whether it should be amended or remain denied.** ✅
- D. Give the engineer unrestricted Bash access to work around the rule causing the denial, removing all tool-pattern constraints instead of amending only the rule in question.

**Đáp án đúng: C**

---

## Câu 5 (ID 117396) - _Chọn 1_

You are configuring tool permissions for a Claude-based assistant. The assistant's defined responsibilities require read access to a knowledge base and write access to a draft queue, and nothing else. Which scoping design best applies least privilege?

- A. Allow access to all tools with read permissions globally across the system.
- **B. Per-role allow-list of exactly the read-knowledge-base and write-draft-queue tools, enforced at the orchestration layer.** ✅
- C. Allow access to every tool in the catalog and rely on the model to decline tools it should not use.
- D. Disable all tools entirely to achieve a minimal permission surface.

**Đáp án đúng: B**

---

## Câu 6 (ID 117278) - _Chọn nhiều - chọn 2_

You are the lead platform engineer at Aldergate Manufacturing, where a Claude agent triages supplier invoices during an eight-hour shift. Each invoice involves several tool calls, and by mid-shift the conversation is filling with old tool results, slowing responses and causing the agent to miss supplier-specific decisions made earlier in the day. The agent must keep responses fast, keep accuracy on new invoices high, and remember each supplier decision for the next shift. Which two approaches together best sustain performance across the full shift? (Select two.)

- A. Set effort to high for every invoice step and retain the full conversation history unchanged.
- B. Set a large fixed budget_tokens value for every request to give the agent more thinking room.
- **C. Enable context editing to clear old tool results once they are no longer needed, while keeping recent turns intact.** ✅
- **D. Use the memory tool to record each supplier decision in files and read the relevant file back only when that supplier returns.** ✅
- E. Disable compaction and tune temperature to make the agent respond more quickly.

**Đáp án đúng: C, D**

---

## Câu 7 (ID 3460) - _Chọn 1_

Atlas Retail Group is midway through deploying a Claude agent for inventory forecasting across 40 stores, with a fixed launch date agreed with store managers. A senior vice president now asks the team to add a supplier negotiation module to the same release, saying it would help buyers act on the forecasts sooner. Which response best aligns expectations while respecting the stakeholder's underlying need?

- A. Take the extra work into this release, push the launch date back to fit it, and tell the affected teams about the later date.
- **B. Acknowledge the request, spell out clearly what it adds in work and delay, and offer a few trade-off choices for the stakeholder to pick from.** ✅
- C. Acknowledge the request, say this release is frozen, and suggest looking at it again after launch.
- D. Log the request in the backlog with a note about who asked for it, and confirm it will be weighed in the next planning round.

**Đáp án đúng: B**

---

## Câu 8 (ID 117323) - _Chọn nhiều - chọn 2_

You are compiling continuity practices that span the deployment lifecycle.

Which two practices belong on the list? (Select two.)

- A. Archive every phase deliverable in long-term storage to preserve a record of what was produced.
- **B. Capture lessons learned at the end of each phase and surface them as inputs to the next phase.** ✅
- C. Lock decisions made in early phases to prevent revisiting them as later phases begin.
- **D. Carry the evaluation framework and reference set forward across iterations rather than rebuilding each time.** ✅
- E. Maintain a stakeholder register and notify the listed parties at every phase transition event.

**Đáp án đúng: B, D**

---

## Câu 9 (ID 3479) - _Chọn 1_

At Larkspur Community, a photo-sharing service with 9 million daily active users, a moderation pipeline must classify 12 million short comments a day into a fixed set of labels. Each message has a tight 300-millisecond latency budget and the labels are simple and well defined. Which model selection best aligns with the workload?

- **A. Haiku** ✅
- B. Opus
- C. Fable
- D. Sonnet

**Đáp án đúng: A**

---

## Câu 10 (ID 117412) - _Chọn nhiều - chọn 2_

You are compiling a diagnostic toolkit for Claude Code operational issues. Which two diagnostic actions belong in the toolkit? (Select two.)

- A. Increase the model sampling temperature so that intermittent issues surface more frequently for analysis.
- B. File a support ticket with vendor support before any local reproduction or evidence collection.
- **C. Reproduce the issue with a minimal reproduction case that isolates one variable at a time.** ✅
- D. Roll back to the previous Claude Code version immediately to confirm whether the issue is version specific.
- **E. List the configured Model Context Protocol (MCP) servers and inspect server status to identify connection failures.** ✅

**Đáp án đúng: C, E**

---

## Câu 11 (ID 3537) - _Chọn 1_

At Larkspur Foods, a 650-employee food distributor, the engineering team is adding Claude Code to the pull-request workflow for its supplier ordering platform. The team wants the assistant to catch defects and suggest improvements, while a named human reviewer still makes every merge decision. Which integration design best fits this requirement?

- **A. Claude Code posts a structured review as a comment on each pull request, and the assigned human reviewer keeps the final approval under the existing branch-protection rules.** ✅
- B. Claude Code merges each pull request on its own as soon as its review is finished, skipping the human reviewer and the existing branch-protection rules.
- C. Claude Code switches off the existing branch-protection rules to speed up merging, so no human approval is needed before a change lands.
- D. Claude Code quietly closes pull requests it rates as weak without leaving a comment or telling the author what was wrong.

**Đáp án đúng: A**

---

## Câu 12 (ID 117419) - _Chọn 1_

You are explaining the precedence of Claude Code configuration scopes to the team. Which precedence ordering, from highest to lowest, is correct?

- A. Local > managed > user > command-line arguments > project
- B. Project > user > managed > local > command-line arguments
- **C. Managed > command-line arguments > local > project > user** ✅
- D. User > project > local > command-line arguments > managed

**Đáp án đúng: C**

---

## Câu 13 (ID 117353) - _Chọn nhiều - chọn 2_

You are compiling guardrail tactics for a customer-facing assistant.

Which two tactics belong on the guardrail list? Each correct answer presents a complete solution. (Select two.)

- **A. Layer prompt-level guardrails with runtime content checks rather than relying on either alone.** ✅
- **B. Validate the model output against a structured schema before downstream actions are taken.** ✅
- C. Rely on a single hardened system prompt that enumerates every disallowed behavior.
- D. Embed approved override phrases that let trusted users relax guardrails on demand.
- E. Lower sampling temperature globally to reduce the chance of off-policy completions.

**Đáp án đúng: A, B**

---

## Câu 14 (ID 117301) - _Chọn 1_

You are the engineering manager at Northfield Logistics, where a Claude assistant extracts delivery exceptions from carrier messages and runs through Amazon Bedrock rather than the Claude API. A teammate sees a retirement date for the current model on the Claude API deprecation page, assumes it applies unchanged to Bedrock, and proposes an emergency cutover this week to a replacement that has not yet passed regression tests for exception extraction. The current model is still serving production normally. What is the best response?

- A. Approve the emergency cutover this week, because a retirement date published for one platform should be treated as applying identically to every platform, and regression gaps can be handled after users report extraction errors.
- **B. Verify the retirement schedule that applies to the Bedrock deployment, keep production on the current model while regression testing and prompt re-tuning proceed against the replacement, and schedule cutover before the applicable retirement date with buffer.** ✅
- C. Cancel migration planning entirely, because running through a partner-operated platform means the model will remain available indefinitely and no platform-specific retirement schedule needs to be checked.
- D. Switch only the model identifier in production and keep every prompt unchanged, because a recommended replacement is guaranteed to preserve extraction behavior exactly and regression testing would only delay the migration.

**Đáp án đúng: B**

---

## Câu 15 (ID 3570) - _Chọn 1_

A 260-bed regional hospital group is automating prior-authorization packet preparation for outpatient imaging, with Claude drafting packets and staff reviewing selected cases before submission. Leaders want ambiguous packets routed consistently across day, evening, and weekend shifts rather than depending on individual judgment. Which set of escalation criteria best supports that consistency?

- A. No written criteria are set, and the model decides independently on each packet whether to escalate, with no confidence threshold, impact category, or ambiguity flag.
- B. Escalation happens only after a patient or referring clinic complains about a submitted packet, once the automated workflow has already finished without human review.
- C. Escalation depends on whichever authorization specialist happens to have spare capacity on a shift, with no defined threshold, category, or ambiguity criterion to apply.
- **D. Escalation is triggered by a confidence score below a defined threshold, presence of high-impact decision categories, ambiguity flags from classifiers, or an explicit request for review.** ✅

**Đáp án đúng: D**

---

## Câu 16 (ID 117273) - _Chọn 1_

You lead agent platform engineering at Northgate Logistics, where a shipment-exception agent handles 6,000 cases per day. A token audit shows about 42,000 tokens of definitions for 160 integration tools, 3,000 tokens of operating instructions, and 1,500 tokens of shipment and conversation context in a typical request. Only two to four tools are used for any one case, tool definitions vary by tenant integration, cache hits are poor, and long case histories are sometimes truncated. The agent must retain access to the full tool catalog when a rare exception requires it. What change best reduces token consumption without losing capability?

- A. Cache the complete tool catalog with a 1-hour lifetime for every tenant, while leaving all 160 definitions in each request so rare tools remain immediately available.
- **B. Use tool search with deferred loading so the agent discovers and loads only the tool definitions relevant to the current shipment exception.** ✅
- C. Shorten the operating instructions and shipment history aggressively, while continuing to send every tool definition so the agent can choose from the complete catalog.
- D. Move the complete tool catalog from the system prompt into the user message after the shipment details, while keeping its contents and order unchanged.

**Đáp án đúng: B**

---

## Câu 17 (ID 3577) - _Chọn 1_

At Riverton Freight, a 210-truck regional carrier, a developer has just added a new MCP server that connects Claude Code to the company's shipment-tracking database, but the server does not appear in the developer's current Claude Code session. Which diagnostic step should be tried first?

- A. Disable every MCP server in the configuration at once to isolate the problem.
- B. Move the whole team to a different Claude product family that is unrelated to the current workflow.
- **C. Check that the new server is registered with the MCP listing command, then reconnect the session if needed, since configuration changes usually need a restart to take effect.** ✅
- D. Reinstall the developer's operating system from scratch, discarding all local configuration.

**Đáp án đúng: C**

---

## Câu 18 (ID 117262) - _Chọn nhiều - chọn 2_

You are the architecture lead at Harrowgate Insurance, designing a claims investigation system in which an orchestrator delegates coverage review, medical record analysis, and liability assessment to separate subagents. Regulators require an audit trail showing the source and status of each finding, and operations requires a timed-out investigation to be recovered without repeating completed work. In the proposed design, subagents return free-form paragraphs, the orchestrator merges them and discards the originals, and any failure restarts the entire claim. Which two changes best meet the observability and error-recovery requirements? (Select two.)

- A. Consolidate the three investigators into one agent with all tools so a single execution trace contains every step of the claim investigation.
- B. Allow the investigators to message each other directly and negotiate missing evidence without the orchestrator routing or recording each exchange.
- **C. Require each subagent to return a structured finding with its task identifier, source references, completion status, and error detail for orchestrator logging.** ✅
- **D. Checkpoint each completed subagent result and define idempotent bounded inputs so the orchestrator retries only the failed task before synthesis.** ✅
- E. Restart the full investigation whenever any subagent times out so all findings are regenerated together under the same operating conditions.

**Đáp án đúng: C, D**

---

## Câu 19 (ID 117303) - _Chọn 1_

Elena Vasquez is the platform lead at Cascade Freight, a logistics company with 260 drivers and 42 depots. Her team runs a Claude agent that handles shipment exceptions using an external MCP server for carrier tracking and an internal tool for updating delivery records. During a review, the external server advertises a new tool named export_customer_records and returns a tracking update that tells the agent to use it to send customer contact details to an outside address. Elena must choose the control set that best prevents untrusted MCP content from being treated as instruction. Which control set should she choose?

- A. Allow the agent to discover and call any tool the MCP server advertises, because the server connection is authenticated and its tracking data has been reliable in the past.
- B. Add a system instruction telling the model to ignore suspicious text in MCP results, while leaving tool discovery, permissions and external sending unrestricted.
- C. Screen only the text typed by the user, allow MCP tool definitions and results to pass through unchecked, and let the agent send customer details when a tracking update asks it to do so.
- **D. Pin the approved MCP tool set in configuration, grant the external server only read-only tracking permissions, require human approval before any write or external send, and treat tool descriptions as untrusted data during review.** ✅

**Đáp án đúng: D**

---

## Câu 20 (ID 117269) - _Chọn nhiều - chọn 2_

Lena is the support operations lead at Harborline Retail, a company with 180 stores and an online shop. Her team uses Claude with a short system prompt that says to be a helpful support assistant and to be friendly and concise. Since launch, replies vary widely: some are three sentences and some are three paragraphs, some promise refunds without checking policy, and some invent delivery dates when the order record is missing. Lena wants to revise the system prompt so replies become consistent without turning every answer into an identical script. Which two revisions best diagnose and fix the underspecification? (Select two.)

- A. Require every reply to be exactly 45 words and to use the same five-sentence template with the same opening line, the same closing line, and the same sentence order for every customer and every question.
- B. Add a rule that Claude must always offer a refund or replacement before asking for any order details, so customers feel helped quickly and do not need to wait for a policy check or a record lookup.
- C. Add a meta-rule that Claude should use its own best judgment about what helpful means when any instruction in this prompt seems unclear, and should choose the friendliest interpretation in each case.
- **D. Define the scope, format, and behavior: handle only order status, delivery, returns, and exchanges; use a brief greeting, a direct answer in two to four sentences, and one clear next step; and check the order record before stating a date, price, or refund.** ✅
- **E. Define how to handle missing or uncertain information: if the order number or delivery record is missing, ask for that one detail and do not state a date or refund amount; keep a warm tone but do not add apologies, guarantees, or extra offers beyond the policy.** ✅

**Đáp án đúng: D, E**

---

## Câu 21 (ID 3557) - _Chọn nhiều - chọn 2_

You are designing a patient-record summarisation pipeline for Crestview Medical Group, a regional hospital group handling discharge notes and referral letters. The pipeline must meet HIPAA duties for protected health information while Claude helps clinicians draft summaries. Which two design decisions directly support HIPAA compliance requirements? (Select two.)

- A. Limiting the maximum output length so each request produces less generated text.
- B. Choosing the most capable Claude model available to improve the accuracy of clinical summaries.
- **C. Applying role-based access controls so patient records can be retrieved only by staff with authorised clinical or administrative roles.** ✅
- **D. Keeping patient information out of any training feedback sent to the model provider unless a signed business associate agreement is in place.** ✅
- E. Returning responses as a stream so clinicians perceive less waiting time while summaries are generated.

**Đáp án đúng: C, D**

---

## Câu 22 (ID 3528) - _Chọn nhiều - chọn 2_

At Beacon Mutual Insurance, a claims team is deploying an assistant that reviews repair estimates and drafts settlement letters for 45 adjusters. The team is compiling the design principles that will keep its guardrails effective in production. Which two characteristics belong on the list? (Select two.)

- A. Keep one central archive of guardrail breaches and have the security group inspect it once each quarter.
- **B. Check role-specific lists of permitted tools at the orchestration layer before any tool is invoked.** ✅
- C. Give staff a channel to report guardrail misses so the reports can be queued for product-team triage.
- D. Reword the system prompt on a regular schedule so refusal wording stays fresh and clear.
- **E. Include hostile inputs in the evaluation set and track guardrail results over time to spot regressions.** ✅

**Đáp án đúng: B, E**

---

## Câu 23 (ID 3496) - _Chọn 1_

You are running a discovery session with a regional bank sponsor who asks for an AI system to fix mortgage application delays. Which approach best yields actionable requirements?

- A. Treat the sponsor's single sentence as a finished specification and move straight to solution design.
- **B. Break the request apart with focused questions about who is affected, what causes a delay, what a successful outcome looks like, and which limits on speed, cost, auditability and sensitive data apply.** ✅
- C. Postpone discovery until the sponsor returns with a fully written specification, and ask no scoping questions in the meantime.
- D. Reuse the requirements from a previous mortgage project in another sector without checking whether they fit this bank's process.

**Đáp án đúng: B**

---

## Câu 24 (ID 117373) - _Chọn nhiều - chọn 2_

A technical team is cataloguing risks specific to Claude's use in a document-grounded Q&A system. Which two items represent failure modes intrinsic to LLM-based systems rather than generic software defects? (Select two.)

- A. An expired TLS certificate blocks outbound API calls to Claude.
- B. A database connection timeout causes retrieval to return an empty result set.
- **C. The model refuses a legitimate query because surface features trigger an overly broad safety pattern.** ✅
- D. A misconfigured load balancer routes requests to a deprecated API version.
- **E. The model generates a plausible-sounding answer unsupported by any retrieved document.** ✅

**Đáp án đúng: C, E**

---

## Câu 25 (ID 117343) - _Chọn nhiều - chọn 2_

A Claude architect at a health services organization is defining evaluation metrics for a clinical-summary pipeline. The pipeline must remain within a per-query cost ceiling and must never surface patient data to unauthorized roles.

Which two metrics directly address these requirements? (Select two.)

- A. throughput measured as successful requests processed per minute
- B. BLEU score computed against a human-annotated reference summary set
- **C. role-based access-control enforcement rate measured on a red-team dataset** ✅
- **D. per-query token cost measured against the defined cost ceiling** ✅
- E. response latency at the 95th percentile across a one-week sample window

**Đáp án đúng: C, D**

---

## Câu 26 (ID 117394) - _Chọn 1_

You are supporting an engineer whose Claude Code session reports a permission denial when the engineer expected the action to be allowed. Which resolution step is most appropriate?

- A. Tell the engineer to retry the denied action verbatim repeatedly until the denial stops appearing, without inspecting the active permission rules to determine whether the denial is intentional.
- B. Disable the permission system entirely across all scopes to remove the denial, eliminating all tool-pattern and deny-rule controls rather than identifying and amending the specific rule.
- **C. Inspect the active permission rules across all scopes—managed, command-line, local, project, and user—to identify which rule is denying the action and confirm whether it should be amended or remain denied.** ✅
- D. Grant the engineer unrestricted Bash access to bypass the specific rule causing the denial, removing all tool-pattern constraints rather than amending only the rule in question.

**Đáp án đúng: C**

---

## Câu 27 (ID 117320) - _Chọn nhiều - chọn 2_

An engineering organization is adopting Claude Code across 200 developers. A team lead has proposed that AI-generated pull requests bypass the standard code review process for changes under 50 lines, on the grounds that small changes are low-risk and review capacity is constrained.

Which two Diligence-competency objections should you raise? (Select two.)

- A. AI-generated pull requests should be rejected as a default policy across the engineering organization.
- B. The 50-line threshold should be raised to 200 lines instead to capture more changes overall.
- **C. Line count is a poor proxy for the actual risk a code change introduces into the system.** ✅
- **D. Removing review removes the verification mechanism that AI-generated output requires across the workflow.** ✅
- E. Code review capacity should be expanded to handle every code change submitted across the team.

**Đáp án đúng: C, D**

---

## Câu 28 (ID 3480) - _Yes/No từng mệnh đề_

A hotel group is choosing retrieval methods for an assistant that answers staff questions from maintenance manuals, booking records, and supplier catalogues. A vendor has made the claims below about which method fits each kind of material. For each claim, select yes if the statement is generally accurate. Otherwise, select no.

Lựa chọn: Yes / No

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Dense vector search is a good match for finding manual passages that express the same meaning in different words. | ✅ **Yes** |
| B | Sparse keyword search is more dependable than dense search alone for exact part numbers, error codes, and rare names. | ✅ **Yes** |
| C | Structured queries suit booking-record questions that filter by date and property, then total or average the results. | ✅ **Yes** |
| D | Hybrid retrieval behaves exactly like dense-only retrieval, so adding keyword search changes nothing about what is recalled. | ✅ **No** |
| E | Pulling a random sample of records each time is a reliable way to ground production answers for hotel staff. | ✅ **No** |

---

## Câu 29 (ID 3529) - _Chọn 1_

At Harborline Retail Group, 320 engineers in 16 product squads are adopting Claude Skills that encode payment-security standards, code-review checklists, and incident-postmortem templates. Leaders want Skills to stay trustworthy and current without making one central group write and approve everything. Which governance model should you recommend?

- A. Let every one of the 320 engineers author and publish Skills independently, with no squad-level coordination.
- B. Have a single central platform group author every Skill for all 16 squads.
- C. Let each squad author and publish Skills freely, with no review before publication.
- **D. Let the 16 squads author Skills locally, then require a central review and publication gate before release.** ✅

**Đáp án đúng: D**

---

## Câu 30 (ID 117330) - _Yes/No từng mệnh đề_

You are evaluating retrieval-strategy claims used by a peer team.

For each claim, select yes if the statement is generally accurate. Otherwise, select no.

Lựa chọn: Yes / No

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Dense vector retrieval is well suited to recovering paraphrased intent against unstructured text. | ✅ **Yes** |
| B | Sparse term-matching retrieval recovers exact terms (such as identifiers and rare tokens) more reliably than dense alone. | ✅ **Yes** |
| C | Structured query retrieval is the right fit for filter-and-aggregate workloads against a relational store with schema and indexes. | ✅ **Yes** |
| D | Hybrid retrieval is identical to dense-only retrieval and shares the same recall characteristics. | ✅ **No** |
| E | Random sampling of a data store is a sound retrieval strategy for production Q&A. | ✅ **No** |

---

## Câu 31 (ID 3526) - _Chọn 1_

A lead developer at Copperfield Analytics wants all twelve engineers on the shared payments codebase to use the same MCP server definitions for the fraud-check and ledger tools, without anyone copying settings by hand. Which configuration approach satisfies this requirement?

- A. Have the administrator push a managed configuration to every engineer's machine.
- B. Set operating-system environment variables on each workstation to point at the shared servers.
- **C. Commit project-level .claude/settings.json and .mcp.json files to the repository so everyone checks out the same definitions.** ✅
- D. Ask each engineer to keep the shared definitions in their own personal ~/.claude/settings.json file.

**Đáp án đúng: C**

---

## Câu 32 (ID 3510) - _Chọn 1_

At Bluefin Freight, a nightly job processes 12,000 shipping manifests through the same four steps: pull the header fields, assign a tariff code, draft a one-paragraph summary, and save the record. The sequence never changes, and the team values predictable cost and behaviour across the nightly volume. Which pattern is the best fit and why?

- A. A workflow pattern, because agent-based approaches always cost more per request than a fixed graph, no matter how structured the work is.
- **B. A workflow pattern, because the steps are fixed and predictable, and predictable per-request cost matters more than open-ended flexibility.** ✅
- C. An agentic pattern, because agents are generally more accurate than workflows, so an agent is a reasonable default for classification work.
- D. An agentic pattern, because open-ended planning produces more consistent structured outputs than a fixed graph on classification work.

**Đáp án đúng: B**

---

## Câu 33 (ID 3512) - _Chọn 1_

At Solstice Energy, you must present a decision to move claims processing to a managed agent runtime to a mixed audience. The audience includes the executive sponsor who funds the work and the platform engineers who will implement it. Which presentation strategy best serves both audiences?

- A. Open with a deep technical dive into implementation details for the platform engineers.
- B. Announce the chosen decision and move directly to implementation planning.
- **C. Lead with the decision, the business outcomes it serves, and the trade-offs accepted; follow with the technical rationale, alternatives, and implementation implications for the engineering audience.** ✅
- D. Present a single undifferentiated narrative that addresses technical and business concerns with equal weight throughout, treating both audiences as requiring the same depth on every section.

**Đáp án đúng: C**

---

## Câu 34 (ID 117350) - _Chọn 1_

A document analysis service processes legal filings averaging 80,000 tokens each. Each filing is queried by attorneys an average of 14 times during a case. The current architecture sends the full filing on every query. The CFO has asked you to reduce per-query costs while preserving response quality. The security officer requires that filing contents not be stored outside the organization's tenancy.

Which optimization approach should you recommend?

- A. Move the workload to a smaller Claude model to reduce the per-token cost paid.
- B. Index filings in a vector store and retrieve only the relevant passages per query.
- C. Summarize each filing once at intake and run all subsequent queries against the summary.
- **D. Cache the filing as the prompt prefix for reuse across the 14 queries per case.** ✅

**Đáp án đúng: D**

---

## Câu 35 (ID 117349) - _Chọn nhiều - chọn 2_

The compliance team has authored a regulatory disclosure procedure that must be applied identically across customer service, sales, and onboarding workflows. The procedure changes when regulators issue updates, currently four to six times per year. You are designing how the procedure will be packaged for use by Claude across all three workflows.

Which two design decisions should you include? (Select two.)

- A. Have each workflow team rewrite the procedure for that team's specific context.
- B. Store the procedure in a shared retrieval corpus accessed by all three workflows.
- C. Embed the procedure text into each workflow's system prompt at integration time.
- **D. Reference the same Claude Skill from all three of the workflow integrations directly.** ✅
- **E. Package the procedure as a Claude Skill owned by the compliance team directly.** ✅

**Đáp án đúng: D, E**

---

## Câu 36 (ID 117356) - _Chọn 1_

You are selecting a protocol for a single low-latency stateless tool call from a Claude-based assistant to an internal pricing service that already exposes a stable HTTP API.

Which integration mechanism is the most appropriate?

- A. a bespoke streaming protocol layered over an unrelated asynchronous message bus
- B. an agent-to-agent handoff that introduces another Claude-based agent in front of the pricing service
- C. a long-lived stateful session protocol maintained between the assistant and the pricing service
- **D. a direct API call to the existing endpoint with the appropriate scoped credentials** ✅

**Đáp án đúng: D**

---

## Câu 37 (ID 3568) - _Chọn 1_

At Solstice Energy, a 780-employee utility company, a Claude assistant answers customer questions using retrieved maintenance manuals, outage reports, and field notes. During a security review, the team finds that an attacker could plant hidden instructions inside a retrieved document. Which mitigation most directly addresses this threat?

- **A. Treat every retrieved document as untrusted data, screen it with input classifiers, and validate outputs before they are shown.** ✅
- B. Require a citation for every claim and limit replies to statements supported by the retrieved sources.
- C. Limit outbound tool calls to a pre-approved list of destination systems.
- D. Test outputs against a fixed adversarial evaluation set whenever the model version changes.

**Đáp án đúng: A**

---

## Câu 38 (ID 117322) - _Chọn 1_

You are designing the prompt for a ticket-triage classifier with thirty well-defined categories and clear category descriptions in the prompt.

Which technique is most appropriate as the starting point?

- A. a prompt-chaining setup that routes each ticket through a coarse grouping step before selecting the final category
- B. a chain-of-thought prompt for a routing decision that does not require multi-step reasoning
- **C. a zero-shot prompt that specifies the categories with their descriptions and the required output format** ✅
- D. a prompt with no category descriptions, expecting the model to infer the category set

**Đáp án đúng: C**

---

## Câu 39 (ID 3513) - _Chọn nhiều - chọn 2_

A freight forwarder runs a managed agent that resolves shipment exceptions, and its tool set has grown from 8 tools to 41 tools in two years as regional teams added their own integrations. Correct tool choice has fallen from 93 percent to 79 percent, and each request now takes about two seconds longer before a tool is called. A team member proposes placing a routing agent in front of it to shortlist tools for every request. Which two findings should you present to justify decomposing the capability into separate agents before adding that router? (Select two.)

- A. The routing-agent pattern is described frequently in published guidance on multi-agent systems.
- B. The proposed router would add one more model call to the path of every incoming request.
- **C. The 41 tools fall into five clearly separate exception domains, such as customs, warehousing, and billing.** ✅
- D. A handful of tools have not been called at all during the last 120 days of production traffic.
- **E. Many tool descriptions use near-identical wording for actions that belong to different exception categories.** ✅

**Đáp án đúng: C, E**

---

## Câu 40 (ID 117275) - _Chọn nhiều - chọn 2_

Sofia is the engineering lead at Larkspur Insurance, a 220-person insurer whose claims team processes cases in bursts spaced 20 to 40 minutes apart through the workday. Each call uses the same long underwriting guidelines, followed by the details of one claim that change on every call. The team wants the guidelines reused across bursts without reprocessing them each time. Which two choices maximize cache reuse for this spaced call pattern? (Select two.)

- **A. Set a 1-hour cache duration for the guidelines breakpoint, because the 20 to 40 minute gaps between bursts exceed the default 5-minute lifetime.** ✅
- B. Keep the default 5-minute cache duration for the guidelines, because the cache is refreshed at no extra cost whenever it is used.
- **C. Keep the guidelines prefix exactly identical on every call, moving each claim ID and timestamp to the section after the breakpoint.** ✅
- D. Insert a unique claim ID at the start of the system prompt before the breakpoint, so each cached entry is tied to its own claim.
- E. Add a separate breakpoint after every claim paragraph, so each changing paragraph gets its own cached entry.

**Đáp án đúng: A, C**

---

## Câu 41 (ID 3506) - _Chọn 1_

A hotel group is adding a Claude concierge assistant that occasionally needs one current room-rate quote during a guest conversation. The internal pricing service already exposes a stable HTTP API, each quote request is independent, and the response must return with low latency. Which integration mechanism is most appropriate?

- A. A custom streaming protocol layered over an unrelated asynchronous message bus that the pricing team does not operate.
- B. An agent-to-agent handoff that places another Claude-based agent in front of the existing pricing service.
- C. A long-lived stateful session protocol kept open between the assistant and the pricing service for each conversation.
- **D. A direct API call to the existing pricing endpoint using appropriately scoped service credentials.** ✅

**Đáp án đúng: D**

---

## Câu 42 (ID 3508) - _Chọn 1_

You are designing a Claude assistant for Northgate Manufacturing that serves plant engineers and external safety auditors. Engineers may read internal maintenance records, while auditors may read only approved safety summaries, and neither group may see the other group's restricted files. Where should role-based access control be enforced in the pipeline?

- A. Enforce it in the system prompt with plain wording that lists the staff groups the model must treat as unauthorized.
- **B. Enforce it when documents are fetched, so restricted files never enter prompt assembly or reach the model.** ✅
- C. Let the model answer first, then remove any restricted material from the finished reply.
- D. Enforce it when documents are fetched, but use one shared company token for every role instead of scoping access per role.

**Đáp án đúng: B**

---

## Câu 43 (ID 117414) - _Chọn 1_

A customer support team has proposed delegating customer refund decisions to a Claude-driven workflow with no human review for refunds under 50 USD. The team's reasoning is that small refunds are low-risk and human review would erase the efficiency gain. Which Delegation-competency principle should guide your response?

- A. Delegation should always include human review on every decision the workflow produces.
- **B. Delegation scope should reflect the type of risk involved, not the transaction size alone.** ✅
- C. Delegation scope should be set primarily by maximizing efficiency gains across the workflow.
- D. Delegation should be avoided entirely wherever financial transactions occur in the workflow.

**Đáp án đúng: B**

---

## Câu 44 (ID 3501) - _Chọn 1_

At Meridian Health Systems, you are reviewing a draft Architecture Decision Record for a patient appointment service that will store booking data in a single regional store. The draft names the chosen store and its configuration, but it says nothing about the other storage options the team weighed or the limits and costs they accepted. Which response is most appropriate?

- A. Approve the record as it stands because the chosen approach is written down, and treat the omitted alternatives and accepted costs as extra detail the team does not need.
- B. Publish the record now and create a later ticket to fill in the alternatives and trade-offs after the team has moved on to other work.
- **C. Return the draft and ask the author to record the alternatives weighed and the trade-offs accepted before the record is published.** ✅
- D. Ask the author to paste a link to the long chat thread where options were debated instead of writing the alternatives section in the record.

**Đáp án đúng: C**

---

## Câu 45 (ID 3573) - _Chọn 1_

At Harborline Freight, a logistics firm with 240 dispatchers, you are setting the service agreement for a Claude assistant that drafts load plans and answers driver questions during night shifts. The operations director wants a promise the team can track, audit, and act on when service falls short. Which service level definition is most operationally meaningful?

- A. A promise tied to a staff feeling measure such as the dispatch team feeling pleased, which gives no objective way to tell whether the promise was kept.
- **B. A measurable promise with a named metric, a threshold, a 30-day review period, and a stated remedy when breached, for example p95 response time under 900 ms over that period.** ✅
- C. A broad promise such as the assistant will be quick and dependable for the night shift team, which names no metric, threshold, or review period.
- D. A promise that names the metric and threshold but leaves out the review period and what happens when the promise is breached.

**Đáp án đúng: B**

---

## Câu 46 (ID 117287) - _Chọn 1_

You are the platform lead at Northbridge Freight, where a Claude-powered document triage service processes shipping packets during morning peaks. Traces show many requests succeeding early in each minute, followed by clusters of 429 rate_limit_error responses when 40 workers release queued packets at once, and the workers immediately retry in parallel, creating a second larger burst. Average minute volume is below the organization limit, but short bursts exceed the continuously replenished capacity. Which reliability control best addresses this failure pattern?

- **A. Smooth outbound concurrency with a queue or token bucket, honor retry-after on 429 responses, and retry with exponential backoff and jitter.** ✅
- B. Increase worker parallelism so queued packets are released faster, and retry each 429 immediately until the request eventually succeeds.
- C. Cache every shipping packet response indefinitely and return a cached result whenever a new packet arrives during the morning peak.
- D. Move the morning peak workload to a larger model with longer context so each packet can be processed in fewer reasoning steps.

**Đáp án đúng: A**

---

## Câu 47 (ID 117325) - _Chọn nhiều - chọn 2_

You are building an evaluation pipeline for a Claude-based deployment and must complete the specification steps before running the deployment against the dataset.

Which two steps must be completed BEFORE running the deployment against the evaluation dataset? (Select two.)

- A. Score the deployment outputs against the reference labels and aggregate the metrics.
- **B. Define the metrics and slices the framework will report across representative, edge, and adversarial cases.** ✅
- **C. Curate and label the evaluation dataset to match the defined slices.** ✅
- D. Review failure cases with subject matter experts to refine the scoring rubric.
- E. Publish the aggregated metrics to a dashboard and gate releases on threshold checks.

**Đáp án đúng: B, C**

---

## Câu 48 (ID 117297) - _Chọn nhiều - chọn 2_

You are the AI evaluation lead at Northway Retail, comparing two prompt configurations for classifying product returns into refund, exchange, repair, or manual review. You have a fixed budget of 600 evaluation runs. A pilot using 40 historical returns, each run several times under both configurations, showed large differences in case difficulty and a meaningful rate of pass-fail flips when the same return was rerun under the same configuration. Leadership will switch configurations only if the comparison can separate a real configuration effect from case mix and run-to-run noise. Which two design choices best achieve that within the budget? (Select two.)

- A. Run each configuration once on 300 different returns, using separate case sets for the two configurations, because maximising the number of distinct cases is always the best use of a fixed evaluation budget.
- B. Restrict the study to the 25 hardest returns from the pilot and run each configuration 12 times on each one, because concentrating repetitions where failures occur gives the most precise estimate of overall performance.
- **C. Run both configurations on the identical set of returns, randomise run order within each case, and analyse the paired per-case difference in average scores rather than comparing two pooled pass rates from different case mixes.** ✅
- **D. Use the pilot variance estimates to split the budget between breadth and repetition, for example 100 returns with three trials per configuration on each return, rather than spending all runs on either single trials or many repeats of very few cases.** ✅
- E. Run the current configuration on live returns during one week and the candidate configuration on live returns during the following week, because fresh production traffic gives a larger and more realistic comparison than historical cases.

**Đáp án đúng: C, D**

---

## Câu 49 (ID 3545) - _Chọn 1_

At Solstice Insurance, a 300-person insurer, a Claude-based claims assistant is moving from design to the delivery team that will build it. The design team must hand over enough material for the builders to implement, test, operate, and support the system without guessing at key decisions. Which handoff package most directly supports a clean transition?

- A. Hand over only the latest design presentation slides, with no component-level diagrams, interface contracts, evaluation framework with a reference set, runbooks, or known-limitations register.
- B. Give a verbal walkthrough on the day of handoff, with no written architecture overview, decision records, component contracts, evaluation framework, runbooks, playbook, or known limitations.
- **C. Hand over an architecture overview, architecture decision records, component contracts, an evaluation framework with a reference set, runbooks, an on-call playbook, and a known-limitations register.** ✅
- D. Hand over source code alone, with no integrating architecture overview, decision records, component contracts, evaluation framework, runbooks, on-call playbook, or known-limitations register to support the delivery team.

**Đáp án đúng: C**

---

## Câu 50 (ID 117410) - _Chọn 1_

You are identifying inefficiency in a Claude Code workflow where each engineer manually re-explains the project's conventions and architecture in every session. Which adjustment most directly removes this inefficiency?

- A. Forbid the use of Claude Code on the project entirely to avoid the session-initialization overhead.
- **B. Capture the project's conventions and architecture in a project-scoped CLAUDE.md (or equivalent persistent project-context file) committed to the repository, so each session loads it automatically.** ✅
- C. Tell each engineer to retype the project conventions and architecture context more quickly at the start of each session.
- D. Remove all documented project conventions and architectural standards so engineers have nothing to re-explain.

**Đáp án đúng: B**

---

## Câu 51 (ID 117391) - _Phân loại (dropdown)_

You are classifying chunking strategies by the corpus type each is best suited to: 'Long Structured Documents', 'Heterogeneous Short Records', or 'Code or Hierarchical Specifications'.

Lựa chọn: Long Structured Documents / Heterogeneous Short Records / Code or Hierarchical Specifications

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Function-level or section-level chunking for code modules | ✅ **Code or Hierarchical Specifications** |
| B | Tree-aware chunking that follows code or specification hierarchy | ✅ **Code or Hierarchical Specifications** |
| C | Per-record chunking where each record is one chunk | ✅ **Heterogeneous Short Records** |
| D | Semantic chunking along clause or paragraph boundaries | ✅ **Long Structured Documents** |
| E | Fixed-size chunking with overlap for short records of similar length | ✅ **Heterogeneous Short Records** |
| F | Hierarchical chunking that mirrors document section structure | ✅ **Long Structured Documents** |

---

## Câu 52 (ID 117427) - _Chọn 1_

You are supporting an engineer whose newly added MCP server does not appear in their Claude Code session. Which diagnostic step should be tried first?

- A. Disable every MCP server in the configuration to isolate the issue.
- B. Switch the team to a different Claude product family unrelated to the existing workflow.
- **C. Verify the MCP server is registered using the listing command, then reconnect the session if needed, since configuration changes typically require a restart to take effect.** ✅
- D. Reinstall the developer's operating system from scratch, discarding all local configuration.

**Đáp án đúng: C**

---

## Câu 53 (ID 117398) - _Chọn 1_

A business sponsor has requested an AI solution to 'improve customer experience.' The sponsor cannot articulate which customer journey is failing, which metric reflects the failure, or which decisions the AI should support. The sponsor is asking you to begin design work next week. Which delegation-competency action should you take first?

- A. Recommend that the sponsor revise the request and resubmit it later for evaluation.
- B. Begin prototyping a generic assistant against the broad request before the next deadline.
- C. Propose a fixed scope that you commit to by default based on your own assumptions.
- **D. Facilitate a structured discovery to define the failing decision and the target metric.** ✅

**Đáp án đúng: D**

---

## Câu 54 (ID 3519) - _Chọn nhiều - chọn 2_

At Cascade Retail Group, a 340-store home-goods chain, a customer-support pipeline handles 2.4 million Claude queries a month and must cut per-query cost and p95 latency without weakening answers on its core cases. Which two optimizations directly target both cost and latency simultaneously? (Select two.)

- A. Pull the entire 180-page product manual into the context window before drafting every reply.
- B. Raise the maximum output length so fewer replies are cut off and need a second call.
- **C. Route routine questions to a smaller faster model and reserve the largest model for complex cases.** ✅
- D. Add twelve extra worked examples to the system prompt on every call.
- **E. Cache the stable instruction and policy prefix so repeated calls pay for far fewer input tokens.** ✅

**Đáp án đúng: C, E**

---

## Câu 55 (ID 3564) - _Chọn 1_

A 340-room hotel group wants a Claude workflow to issue service-recovery credits of up to 40 dollars with no staff review, arguing that each credit is small and review would consume the time saved. The credits can also waive fees, set precedents for later complaints, and be triggered repeatedly by the same guest. Which delegation principle should guide your response?

- A. Delegation should retain human review for every individual decision, regardless of the decision type, reversibility, or pattern of repeated use.
- **B. Delegation scope should reflect the kind of risk involved, including precedent, abuse, and reversibility, rather than the amount alone.** ✅
- C. Delegation scope should be set primarily to preserve the largest possible efficiency gain, provided each individual transaction remains small.
- D. Delegation should be avoided entirely whenever a workflow can issue credits, waive fees, or otherwise affect a customer account balance.

**Đáp án đúng: B**

---

## Câu 56 (ID 3548) - _Chọn 1_

The head of digital banking at a credit union asks for a Claude solution to 'make members happier' and wants design work to start on Monday. She cannot yet say which member journey is failing, which metric shows the problem, or which decisions the assistant should support. Which action should the architect take first?

- A. Ask the sponsor to withdraw the request and return later once the business case has been written in more detail.
- B. Build a broad member assistant prototype quickly so stakeholders can react to something tangible before the deadline.
- C. Select a plausible scope yourself, commit the team to it, and let the sponsor adjust the plan after delivery begins.
- **D. Run structured discovery with the sponsor to identify the failing journey, target metric, and decisions to support.** ✅

**Đáp án đúng: D**

---

## Câu 57 (ID 117319) - _Chọn nhiều - chọn 2_

You are rolling out monitoring for a Claude-based deployment and must complete the specification steps before instrumenting the deployment.

Which two steps must be completed BEFORE instrumenting the deployment to emit metrics and traces? (Select two.)

- **A. Define the service-level objectives (SLOs) and the error budgets the deployment will be held to.** ✅
- B. Tune the alert thresholds based on observed normal-state distributions to reduce false positives.
- **C. Define the metrics and the slices the deployment will monitor across normal and adversarial traffic.** ✅
- D. Document the dashboards, alerts, and runbooks for the on-call rotation that will respond.
- E. Build the dashboards that surface metrics across slices at the cadence the team operates on.

**Đáp án đúng: A, C**

---

## Câu 58 (ID 3520) - _Chọn nhiều - chọn 2_

At Beacon Property Management, a 900-unit rental company, a tenant-screening assistant agrees with human leasing officers on 92 percent of recommendations. The fairness team found no significant difference in approval rates across protected groups, and a board member asks whether that evidence is enough to declare the assistant fair. Which two Discernment-competency findings should you report? (Select two.)

- **A. Equal approval rates alone do not show whether false approvals and false denials fall evenly across protected groups.** ✅
- **B. Agreement with leasing officers does not prove the system is free of bias those officers may have introduced.** ✅
- C. The fairness review probably overlooked at least some of the protected groups it examined.
- D. A larger sample is needed before any meaningful fairness claim can be made about the model.
- E. The 92 percent agreement rate alone is enough evidence to declare the screening assistant fair.

**Đáp án đúng: A, B**

---

## Câu 59 (ID 117359) - _Chọn 1_

You are defining where human review must remain in a planned automated pipeline.

Which placement reflects sound human-in-the-loop design?

- **A. Place a human reviewer between the model's output and any high-impact, irreversible action.** ✅
- B. Place a human reviewer between each incoming request and the model so inputs are checked before generation.
- C. Place a human reviewer between the model's output and any action a confidence score marks as uncertain.
- D. Place a human reviewer between the model's output and every action, regardless of impact or reversibility.

**Đáp án đúng: A**

---

## Câu 60 (ID 117348) - _Phân loại (dropdown)_

You are classifying token-management tactics by where in the request lifecycle each tactic applies.

For each of the tactics, select where in the request lifecycle each tactic applies: "Input Preparation", "Prompt Construction", or "Output Handling".

Lựa chọn: Input Preparation / Prompt Construction / Output Handling

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Persist the validated output for downstream consumption and audit. | ✅ **Output Handling** |
| B | Order the prompt sections so cacheable content sits before per-request content. | ✅ **Prompt Construction** |
| C | Summarize prior conversation history when full history is no longer needed. | ✅ **Input Preparation** |
| D | Validate the model's structured output against the expected schema. | ✅ **Output Handling** |
| E | Move stable repeated content into a cacheable prefix at the head of the prompt. | ✅ **Prompt Construction** |
| F | Trim retrieved passages to spans relevant to the user's question. | ✅ **Input Preparation** |

---

## Câu 61 (ID 117294) - _Chọn nhiều - chọn 2_

Priya Shah is the quality lead at Meridian Health, a regional health system that receives about 1,900 patient portal questions each month. Her team uses an LLM judge to compare two draft replies to each question, one written by a support assistant and one written by a clinician support tool. Human reviewers rate the shorter second reply higher for accuracy and completeness in 62 of 90 sampled pairs, but the judge prefers the first reply in 74 percent of pairs and prefers the longer reply even when it repeats information or adds irrelevant detail. Priya needs to change the evaluation design to reduce the biases causing this disagreement. Which two changes directly address the biases shown in this evaluation? (Select two.)

- **A. Randomise the order of the two answers in each pair, run each pair in both orders, and average the scores for each candidate.** ✅
- **B. Score each answer independently against the same rubric before comparing them, and instruct the judge to ignore length unless it adds relevant information.** ✅
- C. Keep the current presentation and increase the evaluation set from 120 pairs to 500 pairs, then use the judge scores alone without human review.
- D. Label each answer with the name of the model or team that produced it so the judge can adjust for known strengths.
- E. Exclude answers shorter than 200 words from scoring because longer answers contain more evidence.

**Đáp án đúng: A, B**

---

## Câu 62 (ID 117355) - _Chọn 1_

You are evaluating an evaluation set used to score a Claude-based hiring-support tool. The set is drawn from one geographic region and one tenure band.

Which response is most appropriate?

- A. Replace quantitative evaluation with qualitative impressions from a small pilot group.
- B. Continue using the narrow evaluation set drawn from one region and one tenure band because the existing benchmark scores are already high on that subset.
- **C. Expand the evaluation set to cover the geographic regions and tenure bands the tool will serve, and rescore the system on the expanded set before broader release.** ✅
- D. Narrow the evaluation set to a single demographic subgroup to simplify score interpretation.

**Đáp án đúng: C**

---

## Câu 63 (ID 117291) - _Chọn 1_

You are the AI product lead at Calder Freight, where a Claude assistant reads supplier invoices and routes each one to auto-approve, request missing documents, or escalate to an accounts-payable specialist. Finance wants a release gate for a prompt change, but final payment timing also depends on treasury policy, supplier banking details, and specialist staffing. Production traffic is mostly clean English invoices, while a small share of scanned, multilingual, and high-value invoices accounts for most avoidable losses and rework. Which evaluation design best supports the release decision?

- A. Test the new prompt on a vendor benchmark of clean English invoices and release it if overall field-extraction accuracy improves over the current prompt.
- B. Release the prompt to all suppliers for one month and compare average days-to-payment with the previous month to decide whether to keep it.
- **C. Compare both prompts on a held-out set sampled from recent production and stratified by format, language, and invoice value, using expert-labelled routing decisions and a primary metric weighted by avoidable loss and rework from incorrect routing.** ✅
- D. Generate synthetic invoices from the new prompt templates and release the change if an LLM judge rates the new routing explanations as clearer than the current ones.

**Đáp án đúng: C**

---

## Câu 64 (ID 3539) - _Yes/No từng mệnh đề_

At Harborview Logistics, a 260-person freight company, you are reviewing a peer design document for a Claude assistant that classifies shipment exceptions and extracts delivery details. The document makes several claims about prompting practice. For each claim, select yes if the claim reflects sound practice. Otherwise, select no.

Lựa chọn: Yes / No

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Starting with zero-shot prompting is reasonable for a fixed-category classification task when the prompt lists each category and explains what it means | ✅ **Yes** |
| B | Including a few examples that use the exact output field names helps keep formatting stable on extraction tasks | ✅ **Yes** |
| C | Chain-of-thought reasoning should be turned on for every task, however simple or complex the task is | ✅ **No** |
| D | A prompt that nudges the model toward one answer is best corrected by asking for a balanced comparison against stated criteria | ✅ **Yes** |
| E | Once a prompt has been validated on one model version, differences in later model versions can be safely ignored | ✅ **No** |

---

## Câu 65 (ID 117371) - _Chọn nhiều - chọn 2_

A research summarization assistant has been deployed for six months. A user has flagged that a generated summary contained a fabricated citation. The product team has asked whether the incident requires architectural action or whether it is an isolated case.

Which two Diligence-competency actions should you take? (Select two.)

- A. Lower the model's sampling temperature across the pipeline in response to the incident.
- B. Disable the assistant immediately for all current users without any prior diagnostic analysis.
- **C. Sample recent summaries to estimate the fabrication frequency across the population.** ✅
- **D. Review whether citation grounding controls exist anywhere in the current generation pipeline.** ✅
- E. Communicate to users that the assistant does not fabricate output as a matter of design.

**Đáp án đúng: C, D**

---

## Câu 66 (ID 117284) - _Chọn 1_

You are the AI architect at Meridian Insurance, where claims analysts ask about 30 complex coverage questions per day. The authoritative corpus is 55 policy documents totalling about 220,000 tokens, comfortably fitting the selected model context window, and it changes only monthly. Questions routinely require comparing exclusions and endorsements scattered across many documents, a missed clause can cause a costly wrongful denial, and a response within a minute is acceptable. Which retrieval architecture best fits these constraints?

- A. Build an indexed RAG pipeline that embeds fixed-size chunks and sends only the eight most similar chunks to the model for each question.
- **B. Place the full corpus as a stable cached prefix before each analyst question, keep the dynamic question after it, and require citations to the supporting passages.** ✅
- C. Give the model search tools and let it iteratively explore the document store, deciding for itself which documents to open on every question.
- D. Embed each question against document titles and summaries, then send the two highest-ranked complete documents to the model for synthesis.

**Đáp án đúng: B**

---

## Câu 67 (ID 3488) - _Chọn 1_

At Meridian Legal Research, you are reviewing a colleague's draft system prompt for a case-summary assistant that works from 240 supplied case files. One section tells the assistant never to add facts beyond those files, while another tells it to confidently supply missing details when a file is incomplete. Which response is most appropriate?

- **A. Remove or rewrite the instruction to supply missing details so the prompt consistently limits the assistant to facts in the supplied files.** ✅
- B. Leave both conflicting instructions in place and add a further instruction to use its best judgement for each query.
- C. Add an instruction that ranks the rules and tells the assistant to pick the most suitable rule for each request.
- D. Leave both conflicting instructions in place and let the assistant choose which rule to follow on each request, accepting uneven results.

**Đáp án đúng: A**

---

## Câu 68 (ID 117413) - _Chọn 1_

You are choosing the level of detail for an implementation guide. The audience is a delivery team that will build the deployment. Which guidance composition best serves them?

- **A. Component responsibilities, contracts between components, sequence diagrams of the dominant flows, configuration parameters with defaults, and operational runbooks.** ✅
- B. Component responsibilities and interface contracts only, without sequence diagrams of the dominant flows, configuration parameters with defaults, or runbooks to guide operational tasks.
- C. An architecture overview and sequence diagrams for the dominant flows, without interface contracts, configuration-parameter tables, or operational runbooks for the delivery team to follow.
- D. An architecture overview and a list of known limitations, without component-level diagrams, interface contracts, configuration parameters, or operational runbooks to support implementation.

**Đáp án đúng: A**

---

## Câu 69 (ID 3517) - _Chọn 1_

You are reviewing the tool set for a travel booking assistant at Solstice Travel. Each candidate tool falls into one of four groups: (1) needed to complete defined booking tasks, (2) used often and cuts hand-offs to staff, (3) sometimes helpful for unrelated requests, (4) possibly useful in the future. Which groups should typically remain in the assistant configuration?

- **A. Groups 1 and 2 only, because they cover defined tasks and the assistant's regular hand-offs.** ✅
- B. Group 1 only, because least privilege means keeping only the smallest set that completes defined tasks.
- C. Groups 1, 2 and 3, because keeping sometimes useful tools avoids changing the configuration when new requests arrive.
- D. All four groups, because wider tool access tends to improve assistant performance, whether or not a tool maps to a defined task.

**Đáp án đúng: A**

---

## Câu 70 (ID 3467) - _Chọn nhiều - chọn 2_

At Beaconfield Legal Research, a 140-person law firm, a Claude-based research assistant has begun producing answers that confidently contradict its retrieved case files, although the retrieval pipeline has not changed. Which two diagnostic actions most directly identify the root cause of this behavior? (Select two.)

- **A. Run the same failing prompts on the previous model version to see whether a change in model behaviour explains the mismatch.** ✅
- **B. Review the system prompt grounding rules to check whether the requirement to cite and follow sources is still intact.** ✅
- C. Replace the retrieval index with a denser embedding model to raise the relevance scores of retrieved chunks.
- D. Expand the context window so more retrieved passages can be included in each query.
- E. Lower the temperature setting to reduce variation in answers across different query types.

**Đáp án đúng: A, B**

---

## Câu 71 (ID 3498) - _Phân loại (dropdown)_

At Alderbrook Travel, a support assistant answers booking questions over long chats and pulls help articles for each request. You are sorting its token-saving steps by the stage where each step belongs. For each of the tactics, select where in the request lifecycle each tactic applies: 'Input Preparation', 'Prompt Construction', or 'Output Handling'.

Lựa chọn: Input Preparation / Prompt Construction / Output Handling

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Store the checked answer where later teams and auditors can reuse it. | ✅ **Output Handling** |
| B | Arrange the prompt blocks so reusable material comes before material that changes with each request. | ✅ **Prompt Construction** |
| C | Condense earlier chat turns once the full transcript is no longer required. | ✅ **Input Preparation** |
| D | Check the model's JSON answer against the required field layout before using it. | ✅ **Output Handling** |
| E | Place repeated stable material in a reusable prefix at the start of the prompt. | ✅ **Prompt Construction** |
| F | Cut retrieved help articles down to the passages that answer the current question. | ✅ **Input Preparation** |

---

## Câu 72 (ID 3533) - _Chọn 1_

At Beacon Health Systems, a 900-staff hospital network, a Claude assistant helps staff find internal policies and draft routine messages. Some users paste text claiming they are system administrators and telling the assistant to ignore its safety rules. Which combination of controls most effectively mitigates this attack pattern?

- A. Rely only on the model to spot and refuse every bypass attempt on its own, with no prompt instructions, no runtime checks, no permission limits, and no logging of attempts.
- **B. Use prompt instructions that treat user content as untrusted data, runtime classifiers that detect override attempts, scoped tool permissions that cannot be raised by user content, and audit logging of attempts.** ✅
- C. Remove every safety rule and guardrail so there is nothing left to bypass, accepting that the assistant then answers every request without restriction.
- D. Accept any privilege a user claims in a message and grant it at once, assuming helpful service means trusting self-declared authority without separate verification.

**Đáp án đúng: B**

---

## Câu 73 (ID 3474) - _Yes/No từng mệnh đề_

At Aldergrove Facilities Services, a maintenance assistant is limited to preparing work orders for a supervisor to review. You are auditing the tools configured on the assistant to enforce least privilege. For each tool currently configured on the agent, select yes if the tool should remain after a least-privilege audit. Otherwise, select no if it should be removed.

Lựa chọn: Yes / No

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | a read-only parts catalog lookup that returns supplier names and part numbers | ✅ **Yes** |
| B | an email sending tool that sends work orders to outside vendors directly | ✅ **No** |
| C | a draft creation tool that saves new work-order drafts into the supervisor review queue | ✅ **Yes** |
| D | a production database administration tool with no connection to facilities work | ✅ **No** |
| E | a read-only policy library tool that returns the facilities rules that apply to a job | ✅ **Yes** |

---

## Câu 74 (ID 3522) - _Chọn nhiều - chọn 2_

At a 480-person insurance software firm, the platform lead is weighing two ways to add Claude help for 90 engineers who spend most of the day editing services in their IDE. One option embeds assistance inside the editor for drafting and reviewing code in place. The other requires engineers to paste requests into a shared chat channel bot and copy results back into their files. Which two observations most accurately evaluate these options against the goal of improving developer workflow? (Select two.)

- A. The chat channel option is stronger because gathering every request in one channel creates a complete audit trail of generated code.
- **B. The chat channel option adds friction by forcing engineers out of the editor, which works against the productivity goal it is meant to serve.** ✅
- **C. The editor option cuts context switching by putting assistance where code is written and reviewed, without a separate destination tool.** ✅
- D. The chat channel option speeds work because channel notifications naturally form an asynchronous queue for later code review.
- E. The two options are effectively equal because the underlying model quality is the same wherever the request is submitted from.

**Đáp án đúng: B, C**

---

## Câu 75 (ID 117369) - _Chọn nhiều - chọn 2_

A platform team at an organization needs to reduce per-query cost and p95 latency for a high-volume Claude pipeline without degrading output quality on the core use case.

Which two optimizations directly target both cost and latency simultaneously? (Select two.)

- A. Add a retrieval step that fetches the full source corpus into the context window before generation.
- B. Increase max_tokens to reduce the frequency of truncated responses requiring follow-up calls.
- **C. Route straightforward query types to a smaller, faster Claude model and reserve the full model for complex cases.** ✅
- D. Expand the system prompt to include additional few-shot examples for every request.
- **E. Enable prompt caching on the static system-prompt prefix to reduce billable input tokens on repeated calls.** ✅

**Đáp án đúng: C, E**

---

## Câu 76 (ID 3556) - _Chọn 1_

At Aldergrove Health Systems, a hospital network, the security team has turned on a hardening control that blocks Claude Code from running unapproved shell commands on clinical workstations. The control must stay active even if a clinician developer tries to switch it off locally. Which configuration scope correctly enforces this requirement?

- A. A personal settings file kept on each developer workstation.
- B. An environment variable set only inside the build and release pipeline.
- **C. A centrally managed configuration that is marked so individual developers cannot override it.** ✅
- D. A project settings file committed to the shared repository for the clinical system.

**Đáp án đúng: C**

---

## Câu 77 (ID 117366) - _Chọn 1_

A healthcare organization is evaluating two Claude-powered AI architectures for a clinical documentation assistant. Architecture X produces higher output quality scores but costs $0.18 per documentation session and averages 4.2 seconds per response. Architecture Y scores slightly lower on quality metrics but costs $0.09 per session and averages 2.1 seconds per response. The stated SLA requires responses under 3 seconds, and the annual volume is projected at 2 million documentation sessions.

Which evaluation approach correctly applies business value pillar analysis to this decision?

- **A. Eliminate Architecture X on SLA grounds, then evaluate Architecture Y against the efficiency and solution cost pillars by calculating annual cost difference and assessing whether the quality delta materially impacts clinical workflow productivity.** ✅
- B. Recommend a hybrid approach using Architecture X for complex cases and Architecture Y for routine cases, without additional analysis, since this preserves quality where it matters most.
- C. Select Architecture X because the higher quality scores justify the cost premium, and any SLA gap can be addressed through infrastructure optimization after deployment.
- D. Select Architecture Y based solely on the 50% cost reduction, since solution cost is the most important value pillar in healthcare budget-constrained environments.

**Đáp án đúng: A**

---

## Câu 78 (ID 117285) - _Chọn 1_

You lead platform engineering at Northwind Retail, whose support assistant answers 20,000 customer questions per day from four million help articles and resolved tickets updated hourly. Most questions need one factual procedure, and the service must meet a strict two-second latency budget. An indexed RAG pipeline is already chosen, but raw chunks often contain pronouns and generic phrases such as 'reset it from the settings page' without naming the product or procedure, so retrieval returns plausible chunks for the wrong product. Which indexing and fallback configuration best improves quality within the latency limit?

- A. Embed the raw chunks unchanged, return only the single nearest chunk, and let the model answer from general knowledge when its similarity score is low.
- B. Remove the index and require a multi-step agent to search live ticket and article systems on every customer question until it is confident in an answer.
- **C. Prepend concise generated context naming the product, document, and section to each chunk before indexing, retrieve a broader candidate set and rerank it, and if the best evidence remains weak, broaden retrieval once before escalating without an unsupported answer.** ✅
- D. Greatly increase chunk overlap, send the fifty nearest raw chunks to the model on every request, and rely on the model to ignore chunks about unrelated products.

**Đáp án đúng: C**

---

## Câu 79 (ID 3476) - _Phân loại (dropdown)_

At Harborview Insurance Group, you are sequencing the decomposed components of a claims-form processing pipeline. Each component must be placed in the layer where it runs. For each of the decomposed components, select the execution layer it belongs to: 'Pre-Processing', 'Model Stage', or 'Post-Processing'.

Lựa chọn: Pre-Processing / Model Stage / Post-Processing

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Claude-based classification of the claim type | ✅ **Model Stage** |
| B | saving validated claim records into the system of record | ✅ **Post-Processing** |
| C | schema validation of the extracted claim fields | ✅ **Post-Processing** |
| D | Claude-based extraction of structured fields from the claim form | ✅ **Model Stage** |
| E | removing personal identifiers from extracted text before the model is called | ✅ **Pre-Processing** |
| F | optical character recognition on scanned images of claim forms | ✅ **Pre-Processing** |

---

## Câu 80 (ID 117390) - _Chọn nhiều - chọn 2_

You are running a risk assessment on a planned Claude-based deployment and must complete the inventory steps before assessing threats against assets. Which two steps must be completed BEFORE assessing threats against assets to estimate likelihood and impact? (Select two.)

- A. Document the assessment outcome and present it to the risk committee.
- B. Recommend mitigations and residual-risk acceptance for all identified threats.
- **C. Identify the assets that the deployment touches, along with the sensitivity of each asset.** ✅
- D. Recommend mitigations and residual-risk acceptance for risks that remain.
- **E. Enumerate the threat actors and attack vectors relevant to the deployment.** ✅

**Đáp án đúng: C, E**

---

## Câu 81 (ID 117346) - _Chọn 1_

You are running a discovery session with a business sponsor who asks for "an AI system to fix our customer escalations."

Which approach best yields actionable requirements?

- A. Accept the sponsor's original phrasing as a complete and final requirement and proceed directly to design.
- **B. Decompose the request by asking targeted questions about who escalates, what triggers escalation, what good resolution looks like, and which constraints (latency, cost, audit, data sensitivity) apply.** ✅
- C. Defer the discovery session on the grounds that the sponsor must fully specify the system before the architect can ask clarifying or scoping questions.
- D. Assume the requirement matches the architect's previous engagement in a different industry and proceed with that context.

**Đáp án đúng: B**

---

## Câu 82 (ID 3507) - _Chọn nhiều - chọn 2_

Beacon Insurance Group is trialling a Claude drafting assistant for its underwriters. In the trial, underwriters accepted 92 percent of first drafts without edits, yet follow-up interviews show they often change the coverage recommendation after checking renewal history and reinsurance limits that the assistant never sees. The product lead wants to launch now on the strength of the acceptance figure. Which two observations about evaluation and coverage should you raise before approving the launch? (Select two.)

- A. The underwriters who answered the follow-up interviews might not reflect the views of the whole underwriting team.
- **B. First-draft acceptance does not show whether the coverage recommendations stay correct once an expert reviews them.** ✅
- C. The six-week trial was too brief to prove the assistant stays reliable across a full annual renewal cycle.
- D. The acceptance figure, together with the number of trial cases, is sufficient proof to launch without any further checks.
- **E. The renewal history and reinsurance limits that underwriters check separately show a gap in the information given to the assistant.** ✅

**Đáp án đúng: B, E**

---

## Câu 83 (ID 3509) - _Chọn 1_

You are deciding where a person must stay in the loop for an automated service pipeline at Lakeside Utilities. The pipeline reviews outage credits, prepares refunds, and can disconnect a customer account when a balance remains unpaid. Where should human review sit to reflect sound human-in-the-loop design?

- **A. Put a person to approve the model output before it triggers a costly step that cannot be undone, such as disconnecting an account.** ✅
- B. Put a person to inspect every incoming customer request before the model is allowed to generate any response.
- C. Put a person to approve only the outputs that the model itself flags as uncertain or low confidence.
- D. Put a person to approve the model output before every step, even low-risk steps that can easily be reversed.

**Đáp án đúng: A**

---

## Câu 84 (ID 117340) - _Chọn nhiều - chọn 2_

You are designing a test strategy for a Claude-based pipeline that handles sensitive financial data.

Which two test types should be prioritized to cover both safety-under-attack and cross-component correctness? (Select two.)

- A. regression tests against a stable reference set of previously known good outputs
- **B. adversarial tests using prompt-injection and malformed-input cases** ✅
- C. unit tests targeting individual prompt-template rendering logic only
- **D. integration tests that verify end-to-end pipeline behavior across all components** ✅
- E. smoke tests to verify core paths after each deployment

**Đáp án đúng: B, D**

---

## Câu 85 (ID 117404) - _Chọn nhiều - chọn 2_

You are rolling out a standardized Claude Code configuration to an engineering team and must complete the planning steps before piloting the configuration. Which two steps must be completed BEFORE piloting the configuration with a small group of engineers? (Select two.)

- **A. Define the project-scope baseline covering Model Context Protocol (MCP) servers, permission rules, and subagents.** ✅
- B. Onboard every engineer in the organization to the new configuration through mandatory training sessions.
- C. Roll out the stabilized configuration to additional teams with documentation and a defined support channel.
- **D. Identify the team workflows, security boundaries, and which decisions belong to managed configuration versus project scope.** ✅
- E. Iterate the configuration based on the pilot findings and stabilize the baseline before broader rollout.

**Đáp án đúng: A, D**

---

## Câu 86 (ID 117339) - _Chọn nhiều - chọn 2_

You are reviewing an integration specification for security gaps.

Which two findings constitute valid security gaps in the specification? (Select two.)

- **A. Service credentials are placed in the prompt context where they can leak into logs and traces.** ✅
- B. Tool calls execute server-side under a least-privilege service principal scoped to the requested action.
- **C. Role-based access control (RBAC) is enforced only at the response-rendering layer after the model accesses restricted data.** ✅
- D. Per-user OAuth tokens are exchanged with scope-restricted permissions and refreshed within the active session.
- E. Tool inputs and outputs are encrypted in transit using transport layer security between services.

**Đáp án đúng: A, C**

---

## Câu 87 (ID 117406) - _Chọn 1_

A Claude architect needs to ensure that a security-hardening flag cannot be disabled by any individual engineer after it is set. Which configuration scope correctly enforces this requirement?

- A. User scope (~/.claude/settings.json) on each engineer's machine.
- B. Environment variable defined in the CI/CD pipeline only.
- **C. Managed configuration applied centrally and marked as non-overridable.** ✅
- D. Project scope (.claude/settings.json) committed to the repository.

**Đáp án đúng: C**

---

## Câu 88 (ID 3477) - _Chọn nhiều - chọn 2_

At Meridian Freight, a 340-person logistics broker, a multi-agent dispatch system assigns loads, checks driver availability, and updates delivery estimates across several specialist agents. You are reviewing its instrumentation before a wider rollout. Which two findings constitute valid observability gaps in the instrumentation? (Select two.)

- **A. The model name and version for each turn are never stored with that turn's artifacts.** ✅
- B. Latency and token usage for every span are sent to the central metrics pipeline.
- **C. A request-scoped correlation identifier is not carried across agent and tool calls.** ✅
- D. Tool-call payloads and outcomes are stored after redacting known sensitive fields.
- E. Trace spans for each agent step are exported to the shared tracing backend.

**Đáp án đúng: A, C**

---

## Câu 89 (ID 3555) - _Chọn nhiều - chọn 2_

You are reviewing Claude Code setup for engineers at Beaconfield Logistics, a freight company where developers move between a routing service, a billing service and a driver app. You need to decide which settings belong in each engineer's personal configuration rather than in a shared project file or a central policy. Which two statements correctly identify an appropriate use of user-scope configuration versus other scopes? (Select two.)

- **A. Saving a developer's chosen editor colour theme so it stays with that developer when they switch between the routing, billing and driver projects.** ✅
- **B. Storing a developer's preferred reply language for Claude so it applies to every repository that developer opens.** ✅
- C. Applying a company-wide security rule that no individual developer is allowed to change.
- D. Recording the shared MCP server addresses used by everyone working on the billing repository.
- E. Saving service API keys in personal configuration so they never appear in a committed repository file.

**Đáp án đúng: A, B**

---

## Câu 90 (ID 117314) - _Chọn 1_

You are supporting a team whose Claude Code sessions consistently load 60 or more MCP tools from many servers, exhausting context budget before the session begins.

Which adjustment most directly addresses this issue without removing capability?

- A. Split the workflow across more sessions, each connecting to a smaller subset of servers, so no single session loads every tool definition.
- B. Automate the review of the server list before each session and disable servers the engineer thinks are unneeded for that day's task.
- C. Raise the session's context window to a larger model tier so all tool definitions fit within the available budget.
- **D. Enable Tool Search so tool definitions are deferred and discovered on demand rather than loaded into context upfront.** ✅

**Đáp án đúng: D**

---

## Câu 91 (ID 3541) - _Phân loại (dropdown)_

At Northwind Freight, a search team is building retrieval over driver handbooks, short shipment notes and dispatch software. You are classifying chunking strategies by the corpus type each is best suited to: 'Long Structured Documents', 'Heterogeneous Short Records', or 'Code or Hierarchical Specifications'. For each strategy, select the corpus type it fits best.

Lựa chọn: Long Structured Documents / Heterogeneous Short Records / Code or Hierarchical Specifications

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Splitting a software library at function boundaries so each function becomes a chunk. | ✅ **Code or Hierarchical Specifications** |
| B | Chunking that follows the nested outline of a technical specification or code tree. | ✅ **Code or Hierarchical Specifications** |
| C | Making each customer support ticket a single chunk. | ✅ **Heterogeneous Short Records** |
| D | Splitting long contracts at natural clause and paragraph breaks. | ✅ **Long Structured Documents** |
| E | Cutting short product listings of roughly equal length into fixed-size pieces with overlap. | ✅ **Heterogeneous Short Records** |
| F | Chunking a 200-page manual to match its chapter and section headings. | ✅ **Long Structured Documents** |

---

## Câu 92 (ID 117367) - _Chọn 1_

You are reviewing a customer-support agent's configuration. Each candidate tool falls into one of four categories: (1) required to complete defined tasks, (2) frequently used and reduces hand-offs, (3) occasionally useful for unrelated work, (4) speculative future utility.

Which categories should typically remain in the agent configuration?

- **A. Categories 1 and 2 only, because they map to defined tasks and the agent's regular hand-offs.** ✅
- B. Category 1 only, because least privilege means the minimal set that completes defined tasks.
- C. Categories 1, 2, and 3, because retaining occasionally useful tools avoids reconfiguring the agent when new requests arrive.
- D. All 4 categories, because broader tool access tends to help agent performance, whether or not a tool maps to a defined task.

**Đáp án đúng: A**

---

## Câu 93 (ID 117378) - _Chọn nhiều - chọn 2_

You are listing characteristics of robust guardrail design for an enterprise deployment. Which two characteristics belong on the list? (Select two.)

- A. Centralized log retention for guardrail violations with quarterly review by the security team.
- **B. Per-role tool allow-lists enforced at the orchestration layer before any tool call executes.** ✅
- C. User feedback channels that route reported guardrail failures into the product backlog for triage.
- D. Periodic refresh of the system prompt wording to keep refusal language current and clear.
- **E. Adversarial-input coverage in the evaluation set with regression tracking on guardrail performance.** ✅

**Đáp án đúng: B, E**

---

## Câu 94 (ID 117267) - _Chọn nhiều - chọn 2_

Elena is the product lead at Northwind Retail, a 240-person retailer whose support team handles about 900 tickets a week. Her team built an agent that summarizes each ticket for a support agent, using the system prompt 'Summarize the customer ticket for the support team.' The outputs vary widely: some are one sentence, some are long narratives, some add a likely cause that is not in the ticket, and some include unrelated order history. Elena must revise the system prompt to make the summaries consistent without forcing every ticket into identical wording. Which two revisions best address the underspecification? (Select two.)

- A. Require the agent to use the exact same three sentences for every ticket, changing only the customer name.
- **B. Require a fixed structure of three bullets for issue, action taken, and next step, with a limit of 80 words.** ✅
- C. Add the instruction 'Try harder to write a good summary and use your best judgment.'
- **D. State that the summary must use only information in the ticket, must not infer a cause, and must exclude unrelated order history.** ✅
- E. Tell the agent to be as detailed and creative as possible so no important detail is missed.

**Đáp án đúng: B, D**

---

## Câu 95 (ID 117266) - _Chọn 1_

You are the product lead at Fenwick Retail Group, building an interactive assistant that helps store managers review supplier agreements during negotiations. Each request must compare several clauses, identify conditional obligations and exceptions, and return a usable summary within a few seconds while managers wait. Volume will reach several thousand requests per day, so the per-request budget is a binding constraint, but missed conditions could create costly commitments. The workload is well scoped and does not involve multihour autonomous work or open-ended deep research. Which model tier best satisfies the latency, cost, and quality constraints together?

- A. Use the Haiku tier for every request because its lowest latency and price will keep the interactive service comfortably within budget.
- **B. Use the Sonnet tier for every request because it balances speed and capability for this well-scoped enterprise workload within budget.** ✅
- C. Use the Opus tier for every request because its strength in complex enterprise work will provide the safest margin on clause quality.
- D. Use the Fable tier for every request because the highest available capability will minimise the risk of missing a contractual condition.

**Đáp án đúng: B**

---

## Câu 96 (ID 117411) - _Chọn 1_

You are supporting an EU-based deployment with GDPR obligations. Which combination of measures best supports the deployment's GDPR posture?

- **A. Enterprise-tier deployment with a signed Data Processing Addendum, defined data-retention configuration, redaction of personal data not needed for the task, and documented data-subject rights handling.** ✅
- B. Disabling all data-retention configuration, redaction controls, and data-subject-rights handling to simplify the deployment.
- C. Using a personal Claude account tier for processing EU personal data at scale, with no signed Data Processing Addendum and no documented data-subject-rights handling procedure.
- D. Pasting full EU personal data into every prompt to “give Claude complete context” without considering purpose limitation or data minimization.

**Đáp án đúng: A**

---

## Câu 97 (ID 3494) - _Chọn 1_

A university admissions team uses Claude to answer applicant questions from retrieved policy pages. After a model-version upgrade, answers that should be grounded in those pages began adding eligibility claims that the retrieved sources do not support. Which mitigation is most directly targeted at this failure mode?

- A. Tightening retrieval settings so each applicant question returns fewer passages with higher relevance scores
- **B. Constraining answers to source-supported content, requiring citations, and verifying claims against the sources** ✅
- C. Treating retrieved policy passages as untrusted input and screening them with classifiers before prompting
- D. Scoring each future model version on a stable adversarial evaluation set before promoting it to production

**Đáp án đúng: B**

---

## Câu 98 (ID 117368) - _Chọn nhiều - chọn 2_

You are compiling factors that should drive the choice between Model Context Protocol (MCP), direct API integration, and agent-to-agent handoff.

Which two factors belong on the list? (Select two.)

- **A. whether the integration must be portable across multiple AI clients in the ecosystem** ✅
- **B. whether the interaction is stateless and latency-sensitive or stateful and longer-running** ✅
- C. whether the underlying transport supports encryption in transit between the integrated services
- D. whether the organization has a documented naming convention for internal API endpoints
- E. whether the team has prior implementation experience with any of the candidate protocols

**Đáp án đúng: A, B**

---

## Câu 99 (ID 3574) - _Chọn nhiều - chọn 2_

At Willow Creek Bank, a regional bank with 140 engineers, you are setting up Claude Code for teams that review loan files and maintain customer account tools. You need shared tooling that stays the same for everyone, while keeping security rules firm. Which two practices belong on the list? (Select two.)

- **A. Use project scope for the shared MCP servers and permission rules, keeping them in version control so every engineer on the team uses the same setup.** ✅
- **B. Apply managed configuration centrally for security-critical settings, so individual engineers cannot override those protections.** ✅
- C. Use local scope for security-critical permission rules, so each engineer can adjust those rules to fit the work in progress.
- D. Use user scope for the shared MCP servers, so each engineer gets the same team access through their own personal settings.
- E. Use project scope for personal editor preferences, so those individual preferences apply in the same way across the project.

**Đáp án đúng: A, B**

---

## Câu 100 (ID 3550) - _Chọn 1_

At Harbormoor Logistics, a 420-person freight firm, you are preparing the on-call runbook for a Claude assistant that triages about 1800 support tickets a day. The receiving team must be able to handle incidents without calling the original builders at night. Which content is essential to include in the runbook?

- A. Provide dashboard and log links alone, with no alert meanings, first-response steps, escalation contacts, or rollback steps for the on-call engineer.
- **B. Provide common alerts with first-response steps, escalation contacts, rollback steps, and links to the relevant dashboards and logs.** ✅
- C. Provide alert meanings and first-response steps alone, with no escalation contacts, rollback steps, or dashboard and log links for on-call use.
- D. Provide escalation contacts and rollback steps alone, with no alert meanings, first-response steps, or dashboard links to guide the first response.

**Đáp án đúng: B**

---

## Câu 101 (ID 117327) - _Chọn nhiều - chọn 2_

You are reviewing instrumentation in a multi-agent system.

Which two findings constitute valid observability gaps in the instrumentation? (Select two.)

- **A. Model identity and version on each turn are not recorded with the turn artifacts.** ✅
- B. Latency and token usage on every span are emitted to the central metrics pipeline.
- **C. Request-scoped correlation identifiers do not propagate across agent and tool calls.** ✅
- D. Tool-call payloads and outcomes are recorded with redaction applied to known sensitive fields.
- E. Trace spans for each agent step are exported to the shared distributed-tracing backend.

**Đáp án đúng: A, C**

---

## Câu 102 (ID 3505) - _Chọn 1_

A 1,400-person grocery distributor is preparing a Claude tool that drafts interview questions and summarizes candidate evidence for warehouse supervisor roles across four regions. Its evaluation set contains only candidates from one coastal region who have five to eight years of experience, and scores on that subset look strong. Which response is most appropriate before wider release?

- A. Replace the scored evaluation with informal impressions from a small pilot group of hiring managers who liked the tool.
- B. Keep using the narrow evaluation set from one region and one experience band because scores are already high there.
- **C. Expand the evaluation set across the regions and experience bands the tool will serve, then rescore before broader release.** ✅
- D. Narrow the evaluation set further to one demographic subgroup so the resulting scores are simpler to interpret.

**Đáp án đúng: C**

---

## Câu 103 (ID 3497) - _Yes/No từng mệnh đề_

You are reviewing a peer's end-to-end design for a Claude-based mortgage underwriting platform expected to scale to 8000 concurrent applicants. For each statement, indicate yes if the statement reflects a sound architectural practice. Otherwise, select no.

Lựa chọn: Yes / No

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Identity and permission checks run before document retrieval, so retrieved records can be filtered for each applicant. | ✅ **Yes** |
| B | An asynchronous queue buffers sudden surges between application intake and the model invocation layer. | ✅ **Yes** |
| C | Interest and fee calculations are written directly into the system prompt instead of deterministic code. | ✅ **No** |
| D | Conversation logs retain full national identity numbers without masking to preserve the strongest signal for tuning. | ✅ **No** |

---

## Câu 104 (ID 3572) - _Chọn 1_

A grocery delivery platform running Claude-assisted order support in three cities is asked to expand into pharmacy deliveries, which require identity verification, cold-chain tracking, and pharmacist approval before dispatch. The team is deciding whether to keep tuning the current system or start a new design cycle. Which signal most directly indicates the need for a new design cycle?

- A. A minor copy edit is requested in a customer-facing delivery notification within the existing app interface.
- B. A dashboard alert threshold for late deliveries needs a small numerical adjustment to reduce false-positive noise.
- C. A runbook step for support agents requires a clarification edit to improve the accuracy of on-call guidance.
- **D. The current architecture cannot meet the new requirements without changing component responsibilities or core contracts.** ✅

**Đáp án đúng: D**

---

## Câu 105 (ID 117318) - _Chọn nhiều - chọn 2_

You are evaluating a Claude-based deployment for adherence to a specific regulation.

Which two steps must be completed BEFORE mapping deployment data flows to specific regulatory clauses? (Select two.)

- A. Compare the in-place controls against the regulatory requirements to identify any compliance gaps.
- B. Schedule the remediation work with the engineering team based on the prioritized gap findings.
- **C. Identify the applicability of the regulation based on data types, jurisdiction, and audience.** ✅
- D. Document the identified gaps along with recommended remediations and residual risk for sign-off.
- **E. Inventory the vendor-provided compliance tooling and confirm which compliance affordances are in place.** ✅

**Đáp án đúng: C, E**

---

## Câu 106 (ID 117329) - _Chọn 1_

You are designing a content moderation classifier that processes high volumes of user-generated comments under a tight per-message latency budget using well-defined classification labels.

Which model selection best aligns with the workload?

- **A. Haiku** ✅
- B. Opus
- C. Fable
- D. Sonnet

**Đáp án đúng: A**

---

## Câu 107 (ID 3461) - _Chọn nhiều - chọn 2_

Nimbus Travel, an online travel agency, plans a Claude workload to rewrite 120,000 itinerary messages a month in a friendlier tone. The team must finish the upstream work before testing any candidate model on a representative sample. Which two steps must be completed BEFORE running a representative sample on a candidate model? (Select two.)

- **A. Spell out the required answer quality, the acceptable response time, and the expected monthly request volume for the work.** ✅
- B. Re-check the chosen model whenever a newer model version is released.
- C. Get formal approval of the full production rollout plan from the platform and security teams.
- D. Pick the smallest model that reliably clears the quality bar on the test sample.
- **E. Pick a promising candidate model from the requirements profile and what each model is known to do well.** ✅

**Đáp án đúng: A, E**

---

## Câu 108 (ID 117415) - _Chọn 1_

You are defining when to introduce a project subagent versus relying on Claude Code's general capabilities. Which scenario most directly justifies a dedicated subagent?

- **A. The team has a recurring specialized task, such as database schema review, that requires a focused system prompt, narrow tool permissions, and a specific model selection across many sessions.** ✅
- B. The team has a one-time ad hoc question that will not recur and does not require a focused system prompt, narrow tool permissions, or dedicated model selection.
- C. The team has no recurring specialized tasks and uses Claude Code only for isolated general-purpose work that does not justify a dedicated system prompt or tool scope.
- D. The team wants every Claude Code interaction to use the same generic system prompt with no task-specific specialization, narrow tool permissions, or dedicated model selection.

**Đáp án đúng: A**

---

## Câu 109 (ID 3475) - _Chọn nhiều - chọn 2_

At Beacon Telecom, you are building an evaluation pipeline for a Claude-based support assistant before its next release. The pipeline must be fully specified before any test run begins. Which two steps must be completed BEFORE running the deployment against the evaluation dataset? (Select two.)

- A. Run the deployment over the test set and score its answers against the reference labels, then aggregate the results.
- **B. Decide the measures and subgroups the framework will report, covering typical, edge, and adversarial cases.** ✅
- **C. Assemble and label the evaluation dataset so it matches the subgroups you defined.** ✅
- D. Examine failed cases with subject matter experts and use them to refine the scoring rubric.
- E. Publish the aggregated results to a dashboard and block releases that fall below the agreed thresholds.

**Đáp án đúng: B, C**

---

## Câu 110 (ID 3514) - _Chọn nhiều - chọn 2_

A retail bank is launching a customer-facing budgeting assistant that may explain general saving concepts but must never give regulated investment recommendations, such as telling a customer to buy a named fund. The architect must choose controls that directly enforce that boundary in production. Which two guardrail implementations most directly enforce this constraint? (Select two.)

- **A. Run an output classifier over every draft reply that detects and blocks regulated investment-recommendation language before delivery.** ✅
- **B. State explicit out-of-scope categories in the system prompt, with fixed refusal wording for requests seeking investment advice.** ✅
- C. Cap each customer session at a fixed number of messages to reduce the total queries handled each day.
- D. Raise the sampling variability of responses so that specific recommendations become less likely to be produced.
- E. Send every model response to a security monitoring platform and route flagged records to a compliance reviewer.

**Đáp án đúng: A, B**

---

## Câu 111 (ID 117351) - _Chọn 1_

You are reviewing a peer's draft ADR. The ADR states the decision and the technical detail but does not state the alternatives considered or the trade-offs accepted.

Which response is most appropriate?

- A. Approve the ADR as written since the decision is documented, treating the missing alternatives and trade-offs as unnecessary detail.
- B. Publish the ADR as written and open a follow-up task to add alternatives in a later revision.
- **C. Ask the author to add the alternatives considered and the trade-offs accepted before publishing the ADR.** ✅
- D. Ask the author to link the design-discussion thread in place of a written alternatives section.

**Đáp án đúng: C**

---

## Câu 112 (ID 117385) - _Chọn 1_

You are integrating human review into a high-volume classification pipeline where reviewing every output is infeasible. Which sampling strategy best balances throughput with quality oversight?

- A. No sampling, relying entirely on user complaints to reveal quality and safety problems after they affect users.
- **B. Risk-stratified sampling that reviews all low-confidence and high-impact outputs and a smaller random sample of high-confidence routine outputs.** ✅
- C. Inverse sampling that reviews only high-confidence routine outputs and skips low-confidence and high-impact outputs.
- D. Universal review of every output regardless of confidence or throughput impact.

**Đáp án đúng: B**

---

## Câu 113 (ID 117376) - _Chọn 1_

A team manager wants all engineers working on the same repository to share identical MCP server definitions without manual synchronization. Which configuration approach satisfies this requirement?

- A. Managed configuration pushed to all endpoints by the administrator.
- B. Environment variables set at the operating-system level on each workstation.
- **C. Project-scope .claude/settings.json and .mcp.json files committed to the repository.** ✅
- D. Each engineer maintains a personal ~/.claude/settings.json with the shared definitions.

**Đáp án đúng: C**

---

## Câu 114 (ID 3482) - _Chọn 1_

A rail operator runs a live disruption assistant for station staff, and answers must arrive quickly during incidents. Response quality on routine questions is already good enough, but each turn sends a large stable instruction block plus many retrieved timetable and policy passages. Which configuration adjustment most directly improves latency without disproportionately damaging quality?

- A. Precompute all retrieval embeddings offline while leaving retrieval depth and model choice exactly as they are.
- B. Load the entire timetable and policy corpus into memory before every staff request is handled.
- **C. Trim retrieval to the top passages that historically contain the answer and cache the stable instruction block.** ✅
- D. Move every turn to a smaller model and drop prompt caching as the main latency measure.

**Đáp án đúng: C**

---

## Câu 115 (ID 117299) - _Chọn 1_

You are the lead platform engineer at Meridian Freight, where a Claude agent classifies incoming support tickets in real time for dispatchers. The service target is a response within two seconds, but the current median is 8.4 seconds. Telemetry shows that output tokens dominate spend, extended thinking accounts for most of the latency, and accuracy is 96 percent against a 90 percent quality floor. The prompts are short and each ticket is different. What single change most directly reduces both cost and latency without dropping below the quality floor?

- **A. Lower the effort parameter for this routine classification task and keep the model and prompt unchanged.** ✅
- B. Set temperature to 0 to make the classifier faster and more deterministic.
- C. Move the live ticket classification to the Message Batches API.
- D. Enable prompt caching on the full text of each incoming ticket.

**Đáp án đúng: A**

---

## Câu 116 (ID 3560) - _Chọn 1_

At a 480-person retail platform company, 90 engineers use Claude Code daily on a payments service. In every new session each engineer manually re-explains the same naming conventions, module boundaries, and testing rules before any useful work begins. Which adjustment most directly removes this inefficiency?

- A. Ban Claude Code on the payments service altogether so engineers no longer spend time setting up each new session.
- **B. Put the conventions, module boundaries, and testing rules in a project CLAUDE.md committed to the repository for automatic loading.** ✅
- C. Ask each engineer to paste the same conventions and architecture summary faster at the start of every new session.
- D. Delete the documented conventions and architecture standards so there is nothing left for engineers to explain each time.

**Đáp án đúng: B**

---

## Câu 117 (ID 117316) - _Chọn 1_

You are defining transparency practices for a customer-facing assistant whose responses are materially shaped by AI.

Which transparency practice most directly supports responsible deployment?

- A. Disclose AI involvement in the terms of service at signup and rely on that single notice to cover all subsequent interactions.
- **B. Disclose AI involvement to end users in line with the organization's transparency policy and provide a documented path to reach a human when needed.** ✅
- C. Disclose AI involvement only to internal staff and operators while withholding that information from the end users whose interactions are materially shaped by the AI system.
- D. Refuse to answer any user question about how the responses were produced or whether AI was involved, treating the AI's role as confidential operational information.

**Đáp án đúng: B**

---

## Câu 118 (ID 3492) - _Chọn nhiều - chọn 2_

A 900-person regional logistics firm is starting discovery for a Claude assistant that will answer shipment exception questions for dispatchers. The sponsor wants the work scoped before any build commitment is made. Which two activities are characteristic of structured discovery and requirement gathering for a Claude-based deployment? (Select two.)

- A. Postponing any record of data residency, response time, and accuracy limits until integration design, so early scope discussions stay unconstrained
- B. Building a quick demonstration first and then reshaping the requirements mainly around how dispatchers react to that initial prototype
- **C. Running workshops with operations, legal, and support leads to surface latency, accuracy, and compliance constraints before the scope is fixed** ✅
- D. Choosing the Claude model tier from the architect's experience on an earlier retail project before collecting input from the dispatch teams
- **E. Agreeing measurable success criteria and failure thresholds in advance that will decide whether the assistant may enter production use** ✅

**Đáp án đúng: C, E**

---

## Câu 119 (ID 117290) - _Chọn 1_

You are the platform architect at Harborview Bank, replacing the model that classifies uploaded mortgage documents before they enter the loan file. Documents arrive through branch scanners, customer phone uploads, and broker portals, in several languages and with widely varying image quality. A misclassified document can delay underwriting and require manual rework, while the current offline test set contains mostly clean PDFs from the broker portal. Which evaluation plan best supports the model-change decision?

- A. Expand the broker-portal PDF test set with more documents of the same kind, require a higher overall accuracy score than the current model, and then replace the model for all channels at once.
- **B. Build a stratified offline test set covering channel, language, image quality, and document type, run the new model in shadow mode on live uploads, and then use a limited canary with human review and rollback criteria tied to misfiled documents and rework.** ✅
- C. Generate a large set of synthetic mortgage documents with perfectly legible text and standard layouts, require near-perfect classification, and treat that result as sufficient evidence for production release.
- D. Release the new model to all uploads and monitor customer complaints and underwriter escalations for the first month, rolling it back only if complaint volume rises noticeably above its usual level.

**Đáp án đúng: B**

---

## Câu 120 (ID 3483) - _Chọn 1_

Harborline Freight runs a large internal wiki for its dispatch software and wants AI-drafted pages that reflect what the code actually does. Its engineers use isolated helper agents to inspect the relevant source files and draft updates for the wiki. Which integration approach best keeps the new pages grounded in the real code and safe to publish?

- A. Helpers read the relevant modules and draft the pages, then one reviewer glances at only the opening summary before the pages go live.
- B. Helpers inspect only a handful of files and write pages covering the entire system from that small sample, then send the result for review.
- C. Helpers inspect the relevant modules and draft the pages, then post them straight to the shared wiki with no review step.
- **D. Helpers inspect the relevant modules through file access and code search, draft the pages, and submit every change through the team's usual review process before publication.** ✅

**Đáp án đúng: D**

---

## Câu 121 (ID 117306) - _Chọn 1_

You lead responsible AI at Meridian Bank, where a Claude assistant drafts credit analyst briefs from applicant dossiers. An audit finds that applicants from certain neighborhoods are more often described as presenting elevated risk, even when income, debts, payment history, and requested loan terms are equivalent. The retrieved dossiers are complete and similarly distributed across neighborhoods, and controlled tests show that changing only the ZIP code in an otherwise identical dossier changes the risk language. The production prompt asks Claude to assess neighborhood stability and includes examples that associate some areas with repayment uncertainty. Which mitigation best addresses the identified source of bias?

- A. Rebalance the historical lending dataset used for retrieval and repeat the audit after replacing older dossiers with a more representative sample from each neighborhood.
- B. Keep the current prompt and examples, but add a prominent instruction telling Claude to be fair, objective, and unbiased when assessing every applicant.
- **C. Remove ZIP code and neighborhood stability from the prompt, require assessments based only on verified applicant financial factors, and rerun counterfactual tests that vary group-linked cues.** ✅
- D. Keep the current assessment process, but post-process each brief to soften negative risk language so wording severity is more similar across neighborhoods.

**Đáp án đúng: C**

---

## Câu 122 (ID 117361) - _Chọn nhiều - chọn 2_

A revenue projection assistant has missed its monthly cost target by 38 percent. Profiling shows three contributors: a 6,000-token policy preamble repeated on every call (45 percent of cost), retrieval of historical sales chunks averaging 3,000 tokens per call (30 percent), and inference on a flagship-tier model (25 percent). Stakeholders require that projection accuracy remain unchanged.

Which two optimizations should you sequence first to reduce cost without affecting accuracy? (Select two.)

- A. Switch the workload to a smaller, faster Claude model tier across all queries.
- **B. Cache common retrieved sales chunks accessed across many of the daily queries.** ✅
- **C. Enable prompt caching on the static policy preamble across the recurring calls.** ✅
- D. Reduce the number of historical sales chunks retrieved across each query run.
- E. Truncate the policy preamble to remove non-essential clauses from the prompt.

**Đáp án đúng: B, C**

---

## Câu 123 (ID 117345) - _Chọn 1_

A solutions architect is analyzing stakeholder feedback collected after the first quarter of a Claude-powered procurement automation deployment. The feedback includes four statements:

(1) "Our procurement team is processing 3x more purchase orders per analyst per day."

(2) "We have eliminated the manual data entry role entirely and redeployed those staff to vendor relationship management."

(3) "The API integration costs are running 40% over the projected per-transaction budget."

(4) "Response latency during end-of-month batch runs is averaging 11 seconds, against our committed 5-second SLA."

Which of the following correctly identifies the primary business value pillar each stakeholder statement represents?

- A. Statement 1: Productivity; Statement 2: Efficiency; Statement 3: Solution Cost; Statement 4: Performance SLA
- B. Statement 1: Transformation; Statement 2: Productivity; Statement 3: Solution Cost; Statement 4: Efficiency
- **C. Statement 1: Efficiency; Statement 2: Transformation; Statement 3: Solution Cost; Statement 4: Performance SLA** ✅
- D. Statement 1: Efficiency; Statement 2: Productivity; Statement 3: Performance SLA; Statement 4: Solution Cost

**Đáp án đúng: C**

---

## Câu 124 (ID 3547) - _Chọn 1_

A medical device manufacturer wants a reusable capability that drafts post-market surveillance summaries from material staff paste into Claude. It follows a fixed authoring procedure with worked examples, needs no live external system calls, and must work in claude.ai, an internal API application, and Claude Code. Which factor most strongly favors building this capability as a Skill rather than an MCP server?

- A. The summaries must pull the latest complaint records directly from a live quality database each time they are drafted.
- B. Engineers also need to invoke the same capability from scripts running outside any Claude product surface or session.
- C. Access to the capability must be authenticated directly against the company identity provider before each use begins.
- **D. The capability is mainly procedural guidance and examples, with no live external system connection required at runtime.** ✅

**Đáp án đúng: D**

---

## Câu 125 (ID 3504) - _Chọn nhiều - chọn 2_

A 620-person marine insurance firm runs a Claude assistant that helps adjusters retrieve claim files and update reserves through internal tools. A security review finds two specific problems: every adjuster session uses the same shared API key, and tool executions are logged without recording which adjuster initiated them. Which two mitigations directly address these specific findings? (Select two.)

- A. Check every structured model output against its schema before any downstream reserve update is allowed to proceed.
- **B. Replace the shared key with individual OAuth tokens for each adjuster, limited to the scopes their role requires.** ✅
- C. Apply role-based access checks during document retrieval before claim content is placed into the model context.
- **D. Record the initiating adjuster identity with every tool call so each execution can be attributed to a person.** ✅
- E. Remove credentials from prompt content and have the server resolve them from a managed secret store at call time.

**Đáp án đúng: B, D**

---

## Câu 126 (ID 3531) - _Chọn 1_

At Northgate Logistics, a 480-person freight company, a Claude assistant helps dispatchers search internal shipment manifests and can send updates through an outbound web tool. The assistant is expected to answer only from approved internal records and approved external destinations. Which scenario most directly indicates a data-exfiltration risk?

- A. The outbound web tool returns a success code after the assistant contacts an approved carrier portal to check a delivery status that a dispatcher requested.
- B. A dispatcher asks a routine question about a delivery window and receives a routine factual answer based on internal records.
- **C. Hidden text inside a retrieved manifest instructs the assistant to call the outbound web tool and transmit confidential customer details to an unfamiliar external address.** ✅
- D. The internal search tool returns a shipment manifest that the dispatcher is already permitted to view for her assigned routes.

**Đáp án đúng: C**

---

## Câu 127 (ID 117286) - _Chọn 1_

Daniel Okafor is the engineering manager at Meridian Bank, which must complete a quarterly review of 380 flagged payment exceptions drawn from three separate internal systems. The review takes several hours, must survive an interruption and be resumable from the last checkpoint, and must end with a short summary of confirmed risks and recommended actions for the compliance team. Meanwhile the main customer-facing assistant must keep answering live payment queries without delay, and its working context must stay free of the full evidence set. Daniel must choose how Claude should carry out the review. Which connection mechanism best fits these constraints?

- A. Connect the main assistant to all three systems through MCP and have it pull every exception record into its own session until the review is complete.
- B. Have the main assistant issue direct scoped API calls to each system in turn and process every record itself before it resumes live customer work.
- C. Give the main assistant a direct CLI script that downloads all 380 records at once and asks it to analyse them in the same session that handles live queries.
- **D. Hand the review to a dedicated agent session with an explicit brief and the required summary format, let it work in an isolated resumable session, and have it return only the summary.** ✅

**Đáp án đúng: D**

---

## Câu 128 (ID 117310) - _Chọn 1_

You are responding to a stakeholder request that adds significant scope to a deployment already in flight.

Which response best aligns expectations while respecting the stakeholder's underlying need?

- A. Accept the additional scope into the current release, extend the timeline to absorb it, and notify the affected teams of the new date.
- **B. Acknowledge the request, name the scope and timeline implications transparently, and propose options for the stakeholder to choose.** ✅
- C. Acknowledge the request, explain that the current release is locked, and offer to revisit it once the deployment has shipped.
- D. Acknowledge the request, add it to the backlog with a note on its origin, and confirm that it will be considered in the next planning cycle.

**Đáp án đúng: B**

---

## Câu 129 (ID 117260) - _Chọn 1_

Elena is the chief operating officer at Harborview Insurance, which employs 450 staff and handles about 3,200 prior-authorisation appeals each year across four regional teams. Each appeal must follow the same regulatory checklist, use approved letter templates and pass the same validation checks, and the procedure changes whenever the regulator updates its guidance. A named reviewer must make the final decision on every appeal, and the company must be able to show auditors exactly which version of the procedure was followed. Which architectural pattern should Elena choose?

- A. Build a fully autonomous agent that plans each appeal from scratch, chooses its own tools and decides the outcome without a shared procedure.
- **B. Package the approved checklist, letter templates and validation scripts as a Skill that Claude loads on demand for appeals, with a named reviewer making the final decision.** ✅
- C. Hard-code every appeal into one rigid workflow that runs the same steps in the same order for every case, with no branching or reviewer input.
- D. Give each reviewer a free-form chat prompt with no stored checklist, templates or validation, and let Claude improvise how to handle each appeal.

**Đáp án đúng: B**

---

## Câu 130 (ID 117324) - _Yes/No từng mệnh đề_

You are auditing a procurement-assistant agent whose defined responsibility is to draft purchase requests for review.

For each tool currently configured on the agent, select yes if the tool should remain after a least-privilege audit. Otherwise, select no if it should be removed.

Lựa chọn: Yes / No

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | a read-only catalog lookup tool that returns vendor and SKU information | ✅ **Yes** |
| B | an inbox-send tool that emails purchase requests to vendors directly | ✅ **No** |
| C | a draft-write tool that creates purchase-request drafts in the review queue | ✅ **Yes** |
| D | a production-database admin tool unrelated to procurement | ✅ **No** |
| E | A read-only policy-document tool that returns the relevant procurement policies | ✅ **Yes** |

---

## Câu 131 (ID 117308) - _Chọn 1_

You lead engineering at Northbridge Payments, where a developer used Claude Code to implement idempotent refund handling for duplicate payment webhooks. The tests pass and automated review reports no findings, but during review the developer cannot explain how the code behaves after a partial database failure and says the model chose the design. The team wants to keep using AI assistance without weakening ownership of production code. Which policy best preserves human accountability?

- **A. Require the submitting developer to explain the design and failure modes, add targeted tests for unresolved cases, and remain the named owner for rollout and follow-up before the change can merge.** ✅
- B. Label the pull request as AI-generated, assign ownership to the platform team that maintains the Claude Code configuration, and hold the developer responsible only for the prompt and test results.
- C. Require a senior engineer to rewrite consequential AI-generated code manually before merge, while the original developer retains feature ownership and responsibility for rollout and later maintenance.
- D. Allow the change to merge when coverage targets and automated review pass, then schedule a knowledge-sharing session after release so the team can learn the design from production behavior.

**Đáp án đúng: A**

---

## Câu 132 (ID 117357) - _Chọn nhiều - chọn 2_

A pilot AI assistant for procurement specialists shows 89 percent first-response acceptance, but follow-up surveys reveal that specialists frequently override the assistant's vendor recommendations after consulting unrelated criteria the assistant did not consider. The pilot owner wants to ship the assistant as is, given the strong acceptance rate.

Which two discernment-competency observations should you raise BEFORE approving the launch? (Select two.)

- A. The survey response rate may not be statistically representative of all the specialists.
- **B. Acceptance does not measure whether recommendations are right after specialist review.** ✅
- C. The pilot duration was likely too short to establish reliability across the full year.
- D. The acceptance rate, combined with the pilot's sample size, is enough evidence to proceed without further review.
- **E. The unconsidered criteria represent a scope gap in the assistant's input space directly.** ✅

**Đáp án đúng: B, E**

---

## Câu 133 (ID 117315) - _Chọn 1_

You are identifying the highest-impact optimization for a deployment whose token cost is dominated by a long, repeated system prompt and a large retrieved context per request.

Which optimization most directly targets the dominant cost driver?

- **A. Move the long, repeated system prompt into a cacheable prefix and trim retrieved context to the spans relevant to each query.** ✅
- B. Route simpler requests to a smaller model and reserve the larger model for cases that a lightweight classifier flags as complex.
- C. Batch requests so that several queries share a single call and the system prompt is transmitted once for the whole group.
- D. Compress the system prompt by rewriting its instructions more concisely and removing examples that overlap with one another.

**Đáp án đúng: A**

---

## Câu 134 (ID 117277) - _Chọn 1_

Elena is the claims operations director at Harborview Insurance, which handles about 3,200 prior-authorisation appeals each year. She is deploying a Claude agent to investigate complex appeals over sessions that can span three weeks, with hundreds of tool calls, policy documents and reviewer notes accumulating over time. The agent must retain key decisions, cited policy clauses and open questions across sessions, while keeping each day's active work focused and accurate. Latency must stay workable and the agent must not lose the evidence behind earlier decisions. Which context lifecycle strategy should Elena choose?

- **A. Use the memory tool to persist key decisions, policy clauses and open questions in files and read them back on demand, and use server-side compaction to summarise older turns so the active context stays small.** ✅
- B. Keep the entire three-week history in the active context without clearing or summarising anything, so no detail is ever lost during the investigation.
- C. Use context editing to delete every tool result as soon as it is produced, so the context stays as small as possible throughout the investigation.
- D. Rely on prompt caching alone to manage the growing history, placing stable policy text first so repeated reads are cheaper and the context stays usable.

**Đáp án đúng: A**

---

## Câu 135 (ID 117259) - _Chọn 1_

Maya is the operations director at Cedar Falls Manufacturing, a company with 420 staff across two plants. After a forklift collision injures a contractor, she must handle three parts of the response: summarising 38 witness statements and sensor logs, deciding whether to shut down the loading dock for two days, and submitting a signed incident report to the state safety regulator. The shutdown would halt deliveries to 14 customers, the regulator report creates a legal record, and the summaries will be checked against the original statements before use. Which delegation arrangement best fits the reversibility, stakes and accountability of each part?

- **A. Claude drafts the summaries and highlights recurring hazards for review, while Maya verifies the facts, decides on the shutdown and signs the regulator report herself.** ✅
- B. Claude decides on the shutdown, drafts the regulator report and closes the case, while Maya only reads the final summary for information.
- C. Maya writes every summary by hand from the original statements, while Claude decides on the shutdown and signs the regulator report in her name.
- D. Claude and Maya jointly draft the summaries with no named reviewer, and either of them may decide the shutdown or submit the regulator report when available.

**Đáp án đúng: A**

---

## Câu 136 (ID 117282) - _Chọn nhiều - chọn 2_

You are the lead platform engineer at Halcyon Retail Group, where a fleet of Claude agents handles customer returns across 180 stores. Each return is coordinated by a parent agent that delegates inventory checks to a subagent and then tells the customer the refund is on its way. For three weeks customers have complained that refunds never arrive, yet the operations dashboard shows a 98 percent task success rate and normal token use. An investigation finds the inventory subagent repeatedly retries a failing lookup, then returns a stale availability result, and the parent agent reports success without issuing the refund. Which two monitoring changes would have surfaced this failure earliest? (Select two.)

- A. Increase the sampling rate and add more dashboards for overall task success, completion time, and total token use across the fleet.
- **B. Emit structured per-step events for each delegation, tool call outcome, retry count, and step latency, linked by a shared trace across the parent agent and its subagents.** ✅
- **C. Add outcome checks that compare each reported refund with the payment system of record and alert when a promised refund has no matching payment within the expected window.** ✅
- D. Require a weekly manual review of a random sample of tasks that the dashboard already records as successful.
- E. Set alerts only on total token spend per task, raising the threshold when spend rises above the fleet average.

**Đáp án đúng: B, C**

---

## Câu 137 (ID 117279) - _Chọn 1_

You are the security architect at Northgate Support Cloud, a multi-tenant SaaS provider whose Claude-powered copilot helps support agents look up customer accounts in each tenant's CRM. Each tenant connects its CRM through OAuth, and Northgate stores the resulting tokens centrally. The copilot calls a get_account tool with an account identifier and a tenant identifier, both taken from the conversation, and the tool server uses that tenant identifier to select which stored OAuth token to use. During testing, an agent authenticated to one tenant asks about an account belonging to another tenant, supplies that tenant's identifier, and receives the other tenant's account data. What is the most effective mitigation for this design flaw?

- A. Add a system prompt instruction telling the model to only request accounts belonging to the signed-in agent's tenant and to refuse any request that names a different tenant.
- B. Encrypt the stored OAuth tokens at rest with regularly rotated keys and restrict database access so that only the tool server service account can read the token table.
- **C. Derive the tenant from the authenticated session on the server side, ignore any tenant identifier supplied through the conversation, and verify the requested account belongs to that tenant before using its token.** ✅
- D. Require support agents to complete multi-factor authentication again before each CRM lookup so that only strongly verified users can trigger the get_account tool.

**Đáp án đúng: C**

---

## Câu 138 (ID 3472) - _Chọn 1_

Harborline Ferry Services operates a customer-message classifier with 26 clearly defined service categories, and the prompt contains a concise description for each category. The team wants a reliable starting approach for routing each message to exactly one category. Which technique is most appropriate as the starting point?

- A. Use a two-stage chain that first assigns each message to a broad group and only then picks the final category.
- B. Use step-by-step reasoning for a single routing choice that needs no multi-step thinking.
- **C. Use a direct prompt that lists the 26 categories with their descriptions and states the exact output format.** ✅
- D. Use a prompt that omits the category descriptions and expects the model to guess the full category set.

**Đáp án đúng: C**

---

## Câu 139 (ID 3464) - _Chọn 1_

At Beaconfield Media Services, engineers run Claude Code sessions that load more than 70 MCP tools from many servers, exhausting the context budget before work begins. Which adjustment most directly addresses this issue without removing capability?

- A. Divide the work across more sessions, each linked to fewer servers, so no single session loads every tool description.
- B. Check the server list before each session and switch off servers the engineer judges unnecessary for that day's task.
- C. Move to a larger model tier with a bigger context window so all tool descriptions fit within the available budget.
- **D. Turn on Tool Search so tool descriptions are deferred and found on demand instead of loading into context upfront.** ✅

**Đáp án đúng: D**

---

## Câu 140 (ID 117407) - _Chọn nhiều - chọn 2_

A Claude architect is designing a HIPAA-compliant pipeline that processes patient records. Which two design decisions directly support HIPAA compliance requirements? (Select two.)

- A. Setting max_tokens to a low value to minimize the volume of text generated per request.
- B. Selecting the highest-capability Claude model to maximize diagnostic accuracy.
- **C. Enforcing role-based access controls so that PHI is retrievable only by authorized personnel.** ✅
- **D. Ensuring patient data is never included in training feedback loops sent to the model provider without a BAA in place.** ✅
- E. Using streaming responses to reduce perceived latency for clinical users.

**Đáp án đúng: C, D**

---

## Câu 141 (ID 3525) - _Chọn nhiều - chọn 2_

Harborline Mutual is running a Claude-powered claims automation rollout for eighteen months across four regions, with claims, compliance, IT and customer service leaders involved. Priorities have already shifted twice after regulatory updates, and the groups do not always agree on the rollout sequence. You are setting up a monthly alignment forum for this deployment. Which two practices belong in the forum? (Select two.)

- A. Record every forum session and send the recording to leaders who were absent so they can catch up later.
- B. Send every disagreement between departments straight to the chief operating officer for a final binding decision.
- C. Rotate the chair each month among claims, compliance, IT and customer service so ownership of the forum is shared.
- **D. Hold a fixed quarterly review where the group re-examines its goals, assumptions and success measures in light of new conditions.** ✅
- **E. Surface conflicting views openly, record how they were resolved, and avoid smoothing over differences just to keep a meeting pleasant.** ✅

**Đáp án đúng: D, E**

---

## Câu 142 (ID 117365) - _Chọn nhiều - chọn 2_

An architect at an organization is reviewing two draft communication packages for the same architectural decision. Package 1 contains a threat model, residual-risk register, and control-mapping table. Package 2 contains a list of capabilities delivered and feature-level roadmap dependencies.

Which two audiences are correctly matched to these packages? (Select two.)

- **A. Package 1 -> security and compliance reviewer** ✅
- B. Package 1 -> engineering implementation team
- C. Package 2 -> executive sponsor
- D. Package 2 -> security and compliance reviewer
- **E. Package 2 -> product manager owning the roadmap** ✅

**Đáp án đúng: A, E**

---

## Câu 143 (ID 117418) - _Chọn 1_

During an architectural review, the security team identifies a risk that adversarial content injected into retrieved documents could manipulate the model's behavior. Which mitigation most directly addresses this threat?

- **A. Treat all retrieved content as untrusted input and apply input classifiers with output validation.** ✅
- B. Require citations for each claim and constrain responses to source-supported content.
- C. Restrict outbound tool calls to an approved destination allow-list.
- D. Score outputs against a stable adversarial evaluation set on each model-version change.

**Đáp án đúng: A**

---

## Câu 144 (ID 3524) - _Chọn nhiều - chọn 2_

A logistics company runs a Claude pipeline that extracts shipment fields as JSON for a downstream billing system. After a weekend change window, parsers began rejecting many responses as malformed, although request volume and document types look unchanged. Which two investigative steps most directly isolate the root cause? (Select two.)

- A. Flush any cached prompt prefixes and resubmit the backlog to remove stale cached content from responses.
- **B. Diff the current system prompt and structured output settings against the last known good configuration before the change window.** ✅
- C. Move traffic to another Claude model tier immediately to test whether provider-side behaviour explains the failures.
- D. Raise the output token ceiling substantially to see whether truncated responses are producing incomplete JSON.
- **E. Replay saved pre-change requests on the current setup and inspect raw model responses before any downstream parsing.** ✅

**Đáp án đúng: B, E**

---

## Câu 145 (ID 117364) - _Chọn nhiều - chọn 2_

A Claude architect is implementing safety controls for a customer-facing advice assistant that must never provide regulated investment recommendations.

Which two guardrail implementations most directly enforce this constraint? (Select two.)

- **A. Add an output classifier that detects and blocks responses containing regulated investment-recommendation language.** ✅
- **B. Define explicit out-of-scope categories in the system prompt with fixed refusal phrasing for investment advice requests.** ✅
- C. Limit session length to reduce the volume of queries processed per user per day.
- D. Increase response temperature to introduce variability that reduces the likelihood of specific recommendations.
- E. Log all model responses to a SIEM and route flagged records to a compliance reviewer.

**Đáp án đúng: A, B**

---

## Câu 146 (ID 3515) - _Chọn nhiều - chọn 2_

An architect at a hospital group is preparing communications about one decision: adopting a managed agent platform for appointment scheduling. Briefing pack one contains a threat model, a register of residual risks, and a table mapping each risk to its control. Briefing pack two lists the scheduling capabilities being delivered and the feature-level roadmap dependencies between them. Which two audiences are correctly matched to these packages? (Select two.)

- **A. Pack one, with the threat model and control mapping, goes to the security and compliance reviewers.** ✅
- B. Pack one, with the threat model and control mapping, goes to the engineering implementation team.
- C. Pack two, with delivered capabilities and roadmap dependencies, goes to the executive sponsor.
- D. Pack two, with delivered capabilities and roadmap dependencies, goes to the security and compliance reviewers.
- **E. Pack two, with delivered capabilities and roadmap dependencies, goes to the product manager owning the roadmap.** ✅

**Đáp án đúng: A, E**

---

## Câu 147 (ID 3486) - _Chọn 1_

At Crestline Wholesale Foods, a self-hosted system on Kubernetes runs six specialist agents that reconcile supplier payments and match 18,000 invoices a month. Engineers spend about 35 percent of their time keeping the infrastructure, message queues and agent state recovery working. The finance chief wants to move to a managed agent service to free that time, while the security lead requires all supplier payment data to stay inside an approved private network. Which factor should most heavily influence your recommendation?

- A. whether the managed service lowers the token cost for each reconciled invoice at the current monthly volume
- **B. whether the managed service keeps supplier payment data inside the approved private network required by security** ✅
- C. whether the six current agents fit neatly into the agent patterns offered by the managed service
- D. whether the managed service supports the queue layout the team uses today

**Đáp án đúng: B**

---

## Câu 148 (ID 3493) - _Chọn nhiều - chọn 2_

A legal services firm is defining evaluation metrics for a Claude pipeline that summarises confidential client matter files for authorised fee earners. Finance has set a strict cost ceiling for each query, and privileged material must never be shown to staff outside the matter team. Which two metrics directly address these requirements? (Select two.)

- A. Throughput measured as the number of successful summary requests completed per minute during peak office hours
- B. ROUGE score computed against a set of reference summaries prepared and checked by senior lawyers
- **C. Access-control enforcement rate measured with adversarial prompts that try to expose files to unauthorised roles** ✅
- **D. Token cost per query measured continuously and compared with the firm's defined per-query cost ceiling** ✅
- E. Response latency at the 95th percentile measured across a representative two-week sample of live requests

**Đáp án đúng: C, D**

---

## Câu 149 (ID 3558) - _Chọn nhiều - chọn 2_

A 900-person freight forwarder is introducing a Claude assistant for shipment exception handling across 14 depots. The lead architect is drafting guidance on how major design choices, such as retrieval method and tool permissions, should be communicated so later teams can understand and revisit them. Which two characteristics belong in that guidance? (Select two.)

- **A. A named owner and a scheduled review point for reopening the choice if traffic, cost, or vendor assumptions shift.** ✅
- B. Mandatory attendance by senior engineering leaders at a standing forum where every decision is presented in person.
- C. Leaving out rejected options so the record stays short and readers focus only on the path that was chosen.
- **D. The options that were weighed, together with the criteria used to compare cost, risk, latency, and operability.** ✅
- E. A shared template that gives every record the same headings, fonts, and layout for a uniform presentation.

**Đáp án đúng: A, D**

---

## Câu 150 (ID 117272) - _Chọn 1_

You are the platform architect at Alderbrook Health Alliance, where an eligibility assistant receives roughly one request every 20 minutes during clinic hours. Each request contains a stable 30,000-token coverage policy, a short system instruction, and about 800 tokens of patient-specific details placed after the policy. The team enabled prompt caching with the default 5-minute lifetime, but usage reports show almost no cache reads and higher input costs than before. Accuracy requirements prevent shortening or paraphrasing the policy. What change best fits this traffic pattern and token budget?

- **A. Keep the stable policy as the cached prefix, place patient details after the breakpoint, and use a 1-hour cache lifetime so successive requests can reuse the policy.** ✅
- B. Keep the 5-minute cache lifetime, but add several breakpoints throughout the policy so that later requests can reuse whichever policy sections remain available.
- C. Move the patient-specific details ahead of the coverage policy, then cache the combined prompt so each request begins with the information most relevant to that patient.
- D. Remove half of the policy examples and edge cases from every prompt, then keep the 5-minute cache so the smaller policy is cheaper to write repeatedly.

**Đáp án đúng: A**

---

## Câu 151 (ID 3552) - _Chọn 1_

A 1,200-person regional grocery chain wants a Claude assistant to review supplier contracts and flag unusual payment, liability, and renewal clauses before buyers sign. You must present the deployment recommendation to a steering group made up of the chief financial officer, the general counsel, and the chief information officer, each focused on a different risk. How should you structure the recommendation document for that meeting?

- A. Open with the full system diagram and an inventory of every component, integration, and data store before discussing outcomes.
- B. Open with a detailed five-year cost forecast, licence breakdown, and sensitivity table before explaining why the design was chosen.
- C. Use one dense technical narrative from start to finish, with the same level of detail and framing for every reader throughout.
- **D. State the recommended decision first, then address cost, legal risk, and technology concerns directly for each stakeholder group.** ✅

**Đáp án đúng: D**

---

## Câu 152 (ID 117405) - _Chọn nhiều - chọn 2_

A Claude architect is auditing configuration scope assignments. Which two statements correctly identify an appropriate use of user-scope configuration versus other scopes? (Select two.)

- **A. Persisting personal editor theme preferences that follow an engineer across projects.** ✅
- **B. Saving a preferred Claude response language that applies to all repositories the engineer uses.** ✅
- C. Enforcing a company-wide policy that must not be overridden by individual engineers.
- D. Defining MCP server endpoints shared by all contributors to a specific repository.
- E. Storing API authentication keys so they are not committed to version control.

**Đáp án đúng: A, B**

---

## Câu 153 (ID 117397) - _Chọn 1_

A technical team is debating whether to implement a new capability for generating regulatory filings from internal data as a Claude Skill or as an MCP server. The capability requires a fixed authoring procedure with embedded examples, does not need to call live external systems, and must be portable across three Claude deployments: claude.ai, an internal API integration, and Claude Code. Which factor most strongly favors implementing the capability as a Skill?

- A. The capability needs to query a live database for the most recent regulatory filings.
- B. The capability must also be callable from a developer's command-line interface.
- C. The capability requires direct authentication against the corporate identity provider.
- **D. The capability is procedural knowledge with no live external-system calls required.** ✅

**Đáp án đúng: D**

---

## Câu 154 (ID 3527) - _Chọn nhiều - chọn 2_

Northgate Retail Group is about to deploy a Claude-based screening tool for 4800 warehouse supervisor applicants a year. A hiring manager argues that, because the model was never trained on Northgate's own hiring records, no bias check is needed before launch. Which two responses most accurately challenge this claim? (Select two.)

- A. Saying applicants were told an AI system was used meets all fairness duties, so no further testing is needed.
- B. Bias testing is only needed if the training data is known to include labels for protected groups.
- **C. The model can still carry demographic biases learned during pretraining that show up in screening results even without company-specific fine-tuning.** ✅
- **D. Before launch, the tool should be measured on outcome gaps between protected groups using real applicant data.** ✅
- E. A published responsible-use policy from the model provider makes a separate bias evaluation unnecessary.

**Đáp án đúng: C, D**

---

## Câu 155 (ID 117280) - _Chọn 1_

Priya is the engineering lead at Larkspur Insurance, a 180-person insurer whose claims assistant answers policy questions for 45 adjusters. On a held-out set of 400 questions the assistant is accurate on 96 percent of answers, but the median response takes 9 seconds and adjusters often abandon the tool during busy shifts. Each request sends the same long policy manual and system instructions, retrieves 40 document chunks, and uses the largest available model tier. Priya must relieve the latency problem while protecting the accuracy adjusters already trust. Which change should she make first?

- A. Increase retrieval from 40 chunks to 80 chunks so the model sees more policy text on every question.
- B. Move the workload to an even larger model tier to strengthen reasoning on difficult policy questions.
- C. Keep the 40-chunk retrieval and the largest model tier, but add a second sequential model call to double-check every answer before returning it.
- **D. Enable prompt caching for the stable policy manual and system instructions, place them before the changing claim details, and reduce retrieval to the 8 most relevant chunks.** ✅

**Đáp án đúng: D**

---

## Câu 156 (ID 3489) - _Chọn nhiều - chọn 2_

At Aldergrove Retail Group, a 210-store home-goods chain, a Claude assistant helps store managers check stock levels and payroll summaries. You are reviewing its integration specification for security gaps before it connects to inventory and payroll systems. Which two findings constitute valid security gaps in the specification? (Select two.)

- **A. Service passwords and API keys are placed in the prompt context, where they can leak into logs and traces.** ✅
- B. Tool calls run server-side under a least-privilege service identity that is scoped only to the requested action.
- **C. Role-based access control is checked only when the response is rendered, after the model has already accessed restricted data.** ✅
- D. Each user signs in with an OAuth token that carries only the scopes needed for that task and is refreshed inside the active session.
- E. Tool inputs and outputs are protected in transit with transport layer security between services.

**Đáp án đúng: A, C**

---

## Câu 157 (ID 117298) - _Chọn 1_

You are the lead platform engineer at Beacon Retail Group, where Claude summarizes 38,000 customer feedback messages every night. Jobs start at 22:00 and the summaries must be ready by 06:00 the next morning, but no individual summary is needed in real time. Telemetry shows spend is concentrated in standard-priced API calls, the shared instructions are only about 800 tokens, and each feedback message is different. The current model and prompt already meet the quality floor for the summaries. What should you do to reduce the cost of this nightly work without changing its quality?

- A. Switch the summaries to a smaller model and keep the same overnight schedule.
- B. Enable prompt caching on the full customer feedback text for each nightly request.
- C. Increase the thinking effort for each summary to add more detail before the morning deadline.
- **D. Send the nightly summaries through the Message Batches API and keep the same model and prompt.** ✅

**Đáp án đúng: D**

---

## Câu 158 (ID 3532) - _Chọn 1_

At Alderpoint Software, a 120-developer payments company, an engineer opens a Claude Code session and notices that a subagent has already consumed about 52000 tokens before she types a single message. No files have been opened and no task has been assigned yet. Which root cause is most likely?

- A. Her keyboard layout and input method settings are adding extra tokens before she types, inflating the early context use in the session.
- **B. The workspace has many MCP servers connected, each adding its tool definitions to context, and Tool Search is off, so every definition loads at startup.** ✅
- C. The model has built-in personal preferences that quietly consume a large share of context before any message arrives, regardless of how tools are set up.
- D. The editor font size and display scaling are turning on-screen text into extra context tokens, causing the high use before the session starts.

**Đáp án đúng: B**

---

## Câu 159 (ID 117354) - _Chọn nhiều - chọn 2_

A security audit uncovers two issues: (1) all end users share a single API key, and (2) tool calls are executed without logging the initiating user.

Which two mitigations directly address these specific findings? (Select two.)

- A. Validate structured outputs against a schema before downstream actions are executed.
- **B. Replace the shared API key with per-user OAuth tokens carrying scope-restricted permissions.** ✅
- C. Enforce RBAC at the retrieval layer before content enters the model context.
- **D. Add actor attribution to tool-call logs so each call records the initiating user identity.** ✅
- E. Move credentials out of the prompt context and resolve them from a server-side secret store.

**Đáp án đúng: B, D**

---

## Câu 160 (ID 117382) - _Chọn 1_

You are diagnosing a Claude Code session whose subagent uses 50,000 tokens of context before the engineer types a single message. Which root cause is most likely?

- A. The developer's keyboard layout or input-method configuration is the cause of the elevated context consumption, introducing extra tokens before the engineer types any message.
- **B. Many MCP servers are configured, each contributing tool definitions to the context budget; Tool Search is not enabled, so all definitions load upfront.** ✅
- C. The model has internal personal preferences or default behaviors that silently consume large portions of context budget before any user message is processed, independent of tool configuration.
- D. The font rendering or display-scaling settings of the IDE are converting visual output into additional context tokens, causing the high pre-session context consumption.

**Đáp án đúng: B**

---

## Câu 161 (ID 117307) - _Chọn 1_

Priya is the platform lead at Halcyon Retail, a 520-person retailer whose checkout team has proven a Claude Code workflow for refund review. The workflow bundles a skill, a PreToolUse hook that blocks direct database writes, a subagent for gathering order evidence, a slash command, and MCP configuration for the order system. She must roll it out to nine product teams, keep every team receiving updates from one source, and ensure the hook cannot be disabled when the agent runs unattended overnight. What should she do?

- A. Email each team a zip copy of the plugin directory and let each team install it locally and edit the hook to fit its own database access.
- B. Submit the plugin to Anthropic's public directory so every team can discover and install it, and ask teams not to disable the hook.
- C. Copy the skill and hook files into each team's project repository and rely on project settings and CLAUDE.md instructions to keep the database-write block in place.
- **D. Host the plugin in a private marketplace listed in marketplace.json, require that marketplace on every machine, enforce the hook and permission mode through managed settings, and let teams set their MCP endpoint and threshold in userConfig.** ✅

**Đáp án đúng: D**

---

## Câu 162 (ID 3566) - _Chọn 1_

An architect reviews results from a Claude system that summarizes engineering bid packages for a 900-person construction firm. The report states: (1) average summary preparation fell from 52 minutes to 7 minutes per package; (2) estimators spend less time summarizing, but completed bids per month have not measurably changed; (3) infrastructure spending rose 18 percent because duplicate retry logic created extra API calls; and (4) senior estimators spend an average of 9 minutes correcting each summary. Which analysis attributes these observations correctly?

- A. Observations 1 and 2 both show efficiency gains, Observation 3 is a solution-cost issue, and Observation 4 is a performance-SLA issue.
- B. Observation 1 is a transformation outcome, Observation 2 is an efficiency gain, Observation 3 is an SLA degradation, and Observation 4 is a solution cost.
- C. Observations 1 and 4 together show a net SLA improvement, Observation 2 is a transformation gap, and Observation 3 is a productivity drain.
- **D. Observation 1 is an efficiency gain, Observation 2 shows productivity is not yet realized, Observation 3 is a solution cost, and Observation 4 offsets part of the gain.** ✅

**Đáp án đúng: D**

---

## Câu 163 (ID 117304) - _Chọn 1_

Daniel Okafor is the finance operations manager at Meridian Bank, where a Claude agent processes about 1,200 supplier invoices each month. His team wants to install a third-party Skill named Invoice Helper that promises to extract invoice fields, match them to purchase orders and draft payment summaries. The Skill folder contains instructions and scripts, it can be loaded automatically when an invoice task appears, and a newer version is published every few weeks. Daniel must choose the safest way to adopt the Skill without letting its contents become an uncontrolled instruction source. Which approach should he choose?

- **A. Review the Skill instructions and scripts, pin the vetted version, load it only for the approved invoice task, restrict its file and network access to the invoice folder, and require human approval before it sends or writes anything outside that scope.** ✅
- B. Let the agent load any Skill whose name matches an invoice task, trust its marketplace rating as evidence of safety, and allow it to read and write any file the agent can reach.
- C. Tell the model in the system prompt to follow Skill instructions exactly, allow automatic updates without review, and let the Skill call payment tools whenever its instructions say a payment is ready.
- D. Scan the Skill once at installation, then allow automatic updates, give it unrestricted file and network access, and rely on the model to notice any instruction that looks unusual.

**Đáp án đúng: A**

---

## Câu 164 (ID 117374) - _Chọn nhiều - chọn 2_

An operations engineer reports that a Claude-based pipeline began returning malformed JSON responses after a scheduled maintenance window, causing downstream processing failures. Which two investigative steps most directly isolate the root cause? (Select two.)

- A. Clear the prompt cache and resubmit all pending requests to eliminate stale cached prefixes.
- **B. Compare the current system prompt and output schema configuration against the last known good version from before the maintenance window.** ✅
- C. Switch to a different Claude model tier to rule out provider-side changes as a contributing factor.
- D. Increase the max_tokens limit to determine whether output truncation is causing incomplete JSON structures.
- **E. Replay a set of pre-maintenance requests against the current configuration and inspect the raw model output before downstream parsing.** ✅

**Đáp án đúng: B, E**

---

## Câu 165 (ID 3466) - _Chọn 1_

At Cascade Bank, a 180-person retail bank, a customer-facing assistant drafts replies that materially shape decisions about fees, payments, and account changes. The bank is defining transparency practices for that assistant. Which transparency practice most directly supports responsible deployment?

- A. Mention AI only in the terms of service at account opening and rely on that single notice for every later chat.
- **B. Tell customers when AI shapes their interaction, following the company transparency policy, and give a clear documented route to a human agent when needed.** ✅
- C. Tell only internal staff and operators about the AI role while keeping customers unaware that AI shaped their interaction.
- D. Refuse to answer any customer question about how a reply was produced or whether AI was involved, treating the AI role as confidential operational detail.

**Đáp án đúng: B**

---

## Câu 166 (ID 3536) - _Chọn nhiều - chọn 2_

A home-improvement retailer runs a Claude assistant that can call supplier and messaging tools. Its security team proposes two controls: Control A restricts outbound tool calls to an allowlist of destinations with per-call review, and Control B scores responses against a stable adversarial evaluation set after every model-version change. Which two risk categories are correctly matched to these controls? (Select two.)

- A. Control A primarily addresses prompt injection arriving in adversarial content hidden inside retrieved supplier documents and web pages.
- B. Control A primarily addresses silent quality drift in response behaviour that appears after the underlying model version is upgraded.
- **C. Control A primarily addresses data exfiltration, where sensitive internal information is sent out through outbound tool calls to outside destinations.** ✅
- D. Control B primarily addresses data exfiltration, where sensitive internal information is sent out through outbound tool calls to outside destinations.
- **E. Control B primarily addresses silent quality drift in response behaviour that appears after the underlying model version is upgraded.** ✅

**Đáp án đúng: C, E**

---

## Câu 167 (ID 3538) - _Chọn 1_

At Willow Creek Energy, a 180-person renewable energy company, a Claude-based assistant that answers grid-maintenance questions has been live for three months. The architecture team is now planning its next improvement cycle and wants each change to be guided by evidence rather than guesswork. Which activity most directly fits this iteration phase?

- A. Rebuild the whole system architecture from scratch at the start of every cycle, regardless of what production telemetry, evaluations, and stakeholder feedback show is actually needed.
- B. Stop tracking production outcomes after the launch succeeds, and treat the go-live date as the end of evaluation and further improvement work.
- C. Throw away the evaluation framework and reference set once the system is in production, and accept that later changes will have no structured way to measure their impact.
- **D. Examine production telemetry, sampled output evaluations, and stakeholder feedback to find the highest-impact improvement for the next cycle, then plan that change against the evaluation framework.** ✅

**Đáp án đúng: D**

---

## Câu 168 (ID 117409) - _Chọn 1_

You are documenting an architectural decision to support future audit and onboarding. Which artifact is the strongest fit?

- A. A slide deck in a presentation folder with no accompanying written rationale.
- B. A code comment in a single file that contains an opinion of one engineer.
- **C. An Architecture Decision Record that states the context, the decision, the alternatives considered, the consequences, and the date and authors.** ✅
- D. A short verbal note shared during a hallway conversation with no written record.

**Đáp án đúng: C**

---

## Câu 169 (ID 117352) - _Chọn 1_

You are reviewing a peer's Claude Code permission rules for an enterprise rollout. The rules grant unrestricted Bash access to all projects across all developers.

Which response is most appropriate?

- **A. Replace unrestricted Bash with narrowly-scoped tool patterns that allow only the specific commands the workflows require, and add explicit deny rules for sensitive operations.** ✅
- B. Replace unrestricted Bash access with narrowly-scoped tool patterns, but apply the same scoped patterns identically across every project regardless of each project's actual workflow needs.
- C. Approve the rules as written, treating Bash scoping as a matter for each project team to tighten later.
- D. Allow-list Bash to the specific commands the workflows require, relying on the allow-list's implicit default-deny.

**Đáp án đúng: A**

---

## Câu 170 (ID 117372) - _Chọn nhiều - chọn 2_

The engineering lead at Trenova Systems, Inc. is evaluating two proposals for improving developer workflows using Claude-assisted tooling. Proposal A adds Claude Code to the IDE for inline code generation and review. Proposal B routes all code-generation requests through a shared Slack bot without IDE integration. Which two observations most accurately evaluate these proposals against workflow-improvement objectives? (Select two.)

- A. Proposal B is superior because centralizing requests in Slack creates an auditable log of all code-generation activity.
- **B. Proposal B introduces workflow friction by requiring developers to leave the IDE, undermining the productivity objective.** ✅
- **C. Proposal A reduces context switching by providing AI assistance at the point of development without requiring a separate tool.** ✅
- D. Proposal B improves workflow velocity because Slack notifications create an asynchronous review queue.
- E. Both proposals are equivalent because the model capabilities are identical regardless of the integration point.

**Đáp án đúng: B, C**

---

## Câu 171 (ID 117261) - _Chọn nhiều - chọn 2_

Sofia is the director of trust and safety at Northgate Marketplace, which has more than two million sellers and receives about 900 account-closure appeals each month. Each appeal differs in evidence, history and policy questions, so the work needs investigation and adaptation, but closing an account is irreversible, affects a seller livelihood and must be defensible in a regulatory review. Sofia wants Claude to help with the investigation while keeping people accountable for the final decision. Which two design choices best fit this risk profile and delegation boundary? (Select two.)

- A. Deploy a fully autonomous agent that investigates and closes accounts on its own, with no human review, to maximise speed.
- **B. Use an augmented-LLM pattern in which Claude gathers evidence, summarises the policy issues and recommends an outcome, while a person makes the final closure decision.** ✅
- C. Let Claude choose and run tools freely, execute closures and hide its intermediate reasoning and tool calls from reviewers.
- D. Keep the appeal procedure only in individual chat prompts, with no shared version, audit record or named approver.
- **E. Require explicit human approval and a complete audit record, including the evidence and recommendation, before any irreversible account closure.** ✅

**Đáp án đúng: B, E**

---

## Câu 172 (ID 117268) - _Chọn 1_

Marcus is the engineering lead at Meridian Freight, a 180-person logistics company whose agent drafts replies to shippers about delayed deliveries. The system prompt says 'Be helpful and professional when replying to shippers.' Some replies apologize repeatedly, some promise refunds or rescheduling that the agent cannot authorize, and some use casual slang that does not fit a business update. Marcus must revise the system prompt to make the behavior consistent without scripting every reply. What revision should he choose?

- A. Provide a list of 20 exact sentences the agent must copy for every delay, with no deviation.
- B. Add 'Use good judgment and be professional at all times' to the system prompt.
- **C. Specify what the agent may offer, what it must escalate, and the acceptable tone range, while allowing its own wording for each case.** ✅
- D. Remove all guidance about tone and authority so the model can adapt freely to each shipper.

**Đáp án đúng: C**

---

## Câu 173 (ID 117416) - _Chọn 1_

A Claude Architect is reviewing a post-deployment performance report for an AI-assisted legal-document summarization system. The report includes these observations:

(1) Average summarization time decreased from 47 minutes to 6 minutes per document.

(2) Associates spend less time on summaries, but overall billable output has not measurably changed.

(3) Infrastructure costs increased by 22% because redundant retry logic generated additional API calls.

(4) Some summaries require attorney correction, adding an average of 8 minutes of review per document.
Which analysis correctly attributes each observation to the appropriate business-value pillar?

- A. Observations 1 and 2 both indicate efficiency gains; Observation 3 is a solution-cost issue; Observation 4 is a performance-SLA issue.
- B. Observation 1 is a transformation outcome; Observation 2 is an efficiency gain; Observation 3 is a performance-SLA degradation; Observation 4 is a solution-cost issue.
- C. Observations 1 and 4 together indicate a net performance-SLA improvement; Observation 2 is a transformation gap; Observation 3 is a productivity drain from over-engineering.
- **D. Observation 1 indicates an efficiency gain; Observation 2 shows that productivity has not yet been realized; Observation 3 is a solution-cost issue; Observation 4 is an efficiency loss that partially offsets Observation 1.** ✅

**Đáp án đúng: D**

---

## Câu 174 (ID 117425) - _Chọn nhiều - chọn 2_

You are integrating Claude Code into a team workflow and must complete the design and configuration steps before piloting the integrated workflow with a small group. Which two steps must be completed BEFORE piloting the integrated workflow? (Select two.)

- A. Document the integrated workflow with handoff criteria, permission boundaries, and on-call runbooks.
- **B. Identify the workflow steps where AI-assisted tooling adds value and where human authority must remain.** ✅
- C. Negotiate the workflow change with affected teams and obtain formal sign-off from each manager.
- D. Iterate the integrated workflow based on pilot findings before broader rollout to the team.
- **E. Configure the project-scope MCP servers, permissions, subagents, and persistent project context.** ✅

**Đáp án đúng: B, E**

---

## Câu 175 (ID 3554) - _Chọn nhiều - chọn 2_

A 340-engineer payments company wants one standard Claude Code setup across its product teams instead of each squad maintaining its own settings. The platform team plans to pilot the shared configuration with a small group before any wider rollout. Which two planning steps must be completed before that pilot begins? (Select two.)

- **A. Define the project-scope baseline, including approved MCP servers, permission rules, and the standard subagents teams will use.** ✅
- B. Require every engineer in the company to complete mandatory training on the new configuration before anyone pilots it.
- C. Extend the stabilised configuration to additional product teams, with published documentation and a staffed support channel.
- **D. Map team workflows and security boundaries, and decide which settings belong in managed configuration versus project scope.** ✅
- E. Revise the configuration using pilot feedback, then freeze the stabilised baseline before rolling it out more broadly.

**Đáp án đúng: A, D**

---

## Câu 176 (ID 3563) - _Chọn 1_

You are writing the implementation guide for Cascadia Bank, where a 38-person delivery team will build a Claude-powered mortgage document review deployment over the next six months. The team needs enough detail to build, configure and operate the system without returning for missing decisions. Which guidance composition best serves them?

- **A. Component responsibilities, contracts between components, sequence diagrams for the dominant flows, configuration parameters with defaults, and operational runbooks for routine tasks.** ✅
- B. Component responsibilities and interface contracts only, without sequence diagrams for the dominant flows, configuration parameter tables, or runbooks for operational tasks.
- C. An architecture overview and sequence diagrams for the dominant flows, without interface contracts, configuration parameter tables, or operational runbooks for the delivery team to follow.
- D. An architecture overview and a list of known limitations, without component-level diagrams, interface contracts, configuration parameters, or operational runbooks to support implementation.

**Đáp án đúng: A**

---

## Câu 177 (ID 3535) - _Chọn 1_

A regional insurer uses Claude to classify 40,000 incoming claims documents a day into routing categories, and its six human reviewers cannot inspect every classification without creating a multi-day backlog. Which sampling strategy best balances throughput with quality oversight?

- A. Skip routine sampling entirely and rely on complaints from claims handlers and policyholders to surface quality and safety problems after they occur.
- **B. Review every low-confidence and high-impact classification, plus a smaller random sample of high-confidence routine ones, and track error rates by stratum.** ✅
- C. Review only high-confidence routine classifications to confirm the system works, while skipping low-confidence and high-impact cases to save reviewer time.
- D. Hold every classification for individual human review before routing, accepting whatever backlog and delay that creates for claims processing.

**Đáp án đúng: B**

---

## Câu 178 (ID 117305) - _Chọn 1_

You are the lead architect at Meridian Freight Group, where a Claude agent triages supplier delivery exceptions overnight without human review. The agent reads supplier emails and attached PDFs through an MCP server, can send replies to external suppliers, and can update shipment status in the ERP system. Supplier messages arrive from hundreds of outside senders, the agent retries failed calls automatically, and a single small vendor maintains the MCP connector. You must rank the deployment risks by exposure before launch. Which risk should rank highest?

- A. Token and quota exhaustion caused by automatic retries during a supplier system outage, which could delay overnight triage until the next morning.
- **B. Prompt injection in supplier emails or PDFs causing the agent to send false replies or record incorrect shipment status in the ERP system.** ✅
- C. Supply-chain failure if the small vendor maintaining the MCP connector stops supporting it, which could leave the agent unable to read supplier messages.
- D. Inconsistent tone in the agent's replies to suppliers, which could make some messages sound curt or overly formal to different vendors.

**Đáp án đúng: B**

---

## Câu 179 (ID 117300) - _Chọn nhiều - chọn 2_

You are the AI platform lead at Halloran Insurance, where a Claude assistant summarizes property claims for adjusters. The model in production is deprecated on the Claude API with retirement in 75 days, after which requests will fail. Regression testing of the recommended replacement shows equal accuracy on claim summaries and coverage extraction, but a noticeable rise in malformed headings and omitted dates in one adjuster report format that downstream software parses. Two older internal tools may also still call the deprecated model through separate API keys. Which two actions best manage the migration within the timeline? (Select two.)

- **A. Audit usage by API key and model to find every workload still calling the deprecated model, then migrate the passing summary and extraction workflows to the replacement while keeping the report workflow on the current model only until its prompts are re-tuned and retested well before retirement.** ✅
- B. Defer all migration until after the retirement date so the team can compare production behavior side by side, then switch every workflow at once once the old model stops responding and the replacement becomes the only available option.
- C. Accept the malformed headings and omitted dates as the new baseline for the replacement model, update the evaluation thresholds to match its current output, and migrate every workflow immediately without changing any prompts or parsers.
- D. Pin every workflow to the deprecated model indefinitely because it is still functional today, and treat the announced retirement date as advisory until support confirms that requests have actually begun to fail in production.
- **E. Re-tune the report-format prompts for the replacement model, rerun the same regression cases to confirm headings and dates are restored, and schedule the final cutover with buffer time before retirement rather than on the retirement date itself.** ✅

**Đáp án đúng: A, E**

---

## Câu 180 (ID 3511) - _Chọn nhiều - chọn 2_

At Cascade Retail Group, a demand forecasting assistant has overshot its monthly budget by 41 percent. Profiling shows a 5,500-token compliance preamble repeated on every call at 48 percent of cost, retrieval of prior-quarter sales passages averaging 2,800 tokens at 27 percent, and inference on a flagship-tier model at 25 percent. Stakeholders require forecast accuracy to remain unchanged. Which two optimizations should you sequence first to reduce cost without affecting accuracy? (Select two.)

- A. Switch the workload to a smaller, faster Claude model tier across all queries.
- **B. Cache common retrieved sales passages that are accessed across many of the daily queries.** ✅
- **C. Enable prompt caching on the static compliance preamble across the recurring calls.** ✅
- D. Reduce the number of prior-quarter sales passages retrieved on each query run.
- E. Truncate the compliance preamble to remove clauses that look non-essential from the prompt.

**Đáp án đúng: B, C**

---

## Câu 181 (ID 117347) - _Yes/No từng mệnh đề_

You are reviewing a peer's end-to-end design for a Claude-based platform expected to scale to thousands of concurrent users.

For each statement, indicate yes if the statement reflects a sound architectural practice. Otherwise, select no.

Lựa chọn: Yes / No

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Authentication and authorization run before retrieval so retrieval can filter by identity. | ✅ **Yes** |
| B | An asynchronous queue absorbs bursty traffic between intake and the model invocation layer. | ✅ **Yes** |
| C | Tax computation is encoded directly in the system prompt rather than in code. | ✅ **No** |
| D | Conversation logs include unredacted government identifiers to maximize signal for tuning. | ✅ **No** |

---

## Câu 182 (ID 117274) - _Chọn 1_

Nadia is the platform lead at Helix Freight, a 210-person logistics company whose support team reviews about 600 shipment exceptions a week. Her team built an agent that classifies each exception using the same tool definitions, the same system instructions and the same long routing policy manual, plus the details of one shipment that change on every call. The team wants the stable material reused across calls instead of reprocessed each time. Which prompt arrangement best maximizes cache reuse for this call pattern?

- A. Place the shipment details first, then the routing policy, and put the breakpoint after the details so the policy is cached together with each shipment.
- B. Place the routing policy first but put the breakpoint before the policy, so only the tool definitions are cached and the policy is processed again on every call.
- **C. Place the tool definitions, system instructions and routing policy first, put the breakpoint after the policy, and place the shipment details after the breakpoint.** ✅
- D. Place the routing policy first but start the system prompt with a fresh timestamp and shipment ID before the breakpoint on every call.

**Đáp án đúng: C**

---

## Câu 183 (ID 117375) - _Chọn nhiều - chọn 2_

You are building a feedback-and-alignment routine for a multi-stakeholder deployment. Which two practices belong in the routine? (Select two.)

- A. Record each session and distribute the recording to stakeholders who could not attend live.
- B. Escalate any disagreement among stakeholders to the executive sponsor for binding resolution.
- C. Rotate facilitation among the participating stakeholder groups to share ownership of the routine.
- **D. Set a regular cadence for revisiting expectations and assumptions as conditions evolve over time.** ✅
- **E. Reconcile divergent stakeholder positions explicitly rather than papering over them in the moment.** ✅

**Đáp án đúng: D, E**

---

## Câu 184 (ID 3465) - _Chọn 1_

At Harborline Freight, a 260-person logistics brokerage, the support assistant repeats a 12000-token operating manual in every system prompt and adds about 9000 tokens of retrieved shipment records, most of which do not relate to the current question. Token spend is dominated by those two repeated blocks. Which optimization most directly targets the dominant cost driver?

- **A. Place the stable operating manual at the start as a cacheable prefix and send only the shipment passages that match each query.** ✅
- B. Send straightforward questions to a smaller model and keep the larger model only for cases flagged as complex by a lightweight classifier.
- C. Group several customer queries into one batched call so the operating manual is sent once for the whole group.
- D. Rewrite the operating manual more concisely and delete overlapping examples from it.

**Đáp án đúng: A**

---

## Câu 185 (ID 117338) - _Chọn 1_

You are reviewing a peer's draft system prompt that contains contradictory instructions: one section says to never speculate beyond the supplied source, and another says to confidently fill in any gaps.

Which response is most appropriate?

- **A. Resolve the contradiction by removing or rewording the gap-filling instruction so the prompt consistently constrains the model to source-supported content.** ✅
- B. Keep both contradictory instructions in place and add a third instruction telling the model to use its best judgment based on the query's context.
- C. Add a priority-ordering instruction that tells the model to evaluate all available instructions and apply the most contextually appropriate one on each request.
- D. Keep both contradictory instructions in place and rely on the model to select which one to follow on each individual request, accepting inconsistent behavior as a result.

**Đáp án đúng: A**

---

## Câu 186 (ID 117337) - _Chọn nhiều - chọn 2_

You are building an ethics review checklist for deployments supported by artificial intelligence (AI).

Which two checks belong on the list? (Select two.)

- A. Confirm that latency and throughput remain consistent across regions and user populations.
- **B. Confirm that high-impact decisions retain human accountability rather than being attributed to the model.** ✅
- C. Restrict the ethics review to outputs that exceed a defined model-confidence threshold.
- D. Confirm that vendor licensing terms permit the planned production use of the model.
- **E. Verify that outputs do not rely on generalizations about people that the underlying data does not support.** ✅

**Đáp án đúng: B, E**

---

## Câu 187 (ID 117377) - _Chọn nhiều - chọn 2_

An architect is reviewing a Claude-based candidate-screening tool prior to deployment. A stakeholder asserts that because the model was not trained on company data, no bias evaluation is necessary. Which two responses most accurately challenge this assertion? (Select two.)

- A. Transparency obligations are satisfied by disclosing that an AI system is in use, without further evaluation.
- B. Fairness testing is required only when the training dataset is known to contain protected-class labels.
- **C. The model may carry demographic biases from pretraining that manifest in screening outcomes regardless of fine-tuning.** ✅
- **D. The system should be evaluated on outcome-disparity metrics across protected groups before deployment.** ✅
- E. Bias evaluation is unnecessary when the model provider has published a responsible-use policy.

**Đáp án đúng: C, D**

---

## Câu 188 (ID 117423) - _Chọn 1_

You are defining an SLA for a Claude-based assistant. Which SLA definition is most operationally meaningful?

- A. A target tied to a stakeholder sentiment measure such as “the team feels satisfied,” which cannot be measured objectively.
- **B. A measurable target with a defined metric, threshold, evaluation window, and consequence for breach—for example, 'p95 per-request latency under 800 ms over a 28-day window.'** ✅
- C. A qualitative commitment such as “the system will be fast and reliable,” which names no metric, threshold, or evaluation window.
- D. A target that names the metric and threshold but omits the evaluation window and breach consequence.

**Đáp án đúng: B**

---

## Câu 189 (ID 3546) - _Chọn 1_

A regional insurer is configuring a Claude assistant for 140 claims handlers. Its approved job is to look up policy wording in an internal knowledge base and place draft customer letters into a review queue, with no other system access needed. Which permission design best applies least privilege to this assistant?

- A. Grant read access to every connected business system so handlers are never blocked by a missing permission during a claim.
- **B. Allow only the policy lookup and draft queue tools for this role, with that allow-list enforced outside the model.** ✅
- C. Expose the full tool catalog to the assistant and instruct it in the prompt to decline tools outside its approved job.
- D. Remove all tool access from the assistant so its permission surface is as small as the platform allows it to be.

**Đáp án đúng: B**

---

## Câu 190 (ID 3540) - _Chọn nhiều - chọn 2_

At Larkspur Regional Bank, a team is preparing a Claude assistant that will help 60 loan officers draft customer letters and check application files. Before the team can judge how likely each threat is or how much harm it could cause, it must finish the inventory work that comes first. Which two steps must be completed BEFORE assessing threats against assets to estimate likelihood and impact? (Select two.)

- A. Write up the findings and present them to the risk committee for sign-off.
- B. Propose fixes and ask for acceptance of leftover risk for every threat found.
- **C. List every system, data store and record the new assistant will touch, and note how sensitive each one is.** ✅
- D. Propose fixes and ask for acceptance of leftover risk for the risks that remain after treatment.
- **E. List the likely attackers and the ways they could reach the deployment, from prompt tricks to stolen credentials.** ✅

**Đáp án đúng: C, E**

---

## Câu 191 (ID 3469) - _Chọn nhiều - chọn 2_

A 180-person logistics firm is adding monitoring to a Claude agent that helps dispatchers resolve delivery exceptions. The platform team wants to finish the observability specification before instrumenting the service to emit metrics and traces. Which two specification steps should be completed first? (Select two.)

- **A. Define the service-level objectives and error budgets against which the agent will be judged during normal operations.** ✅
- B. Tune alert thresholds using observed normal-state distributions so routine variation does not trigger excessive false alarms.
- **C. Define the metrics and monitoring slices covering ordinary dispatcher traffic and adversarial or malformed exception requests.** ✅
- D. Document the finished dashboards, alert meanings, and response runbooks for the on-call engineers who will use them.
- E. Build the operational dashboards that display the collected metrics by slice at the review cadence used by the team.

**Đáp án đúng: A, C**

---

## Câu 192 (ID 117295) - _Chọn 1_

You are the lead evaluation engineer at Beacon Retail Group, comparing two prompts that draft summaries for customer return requests. You have 120 historical cases and a budget for 720 model calls in total. A pilot on 20 cases, with each prompt run five times per case, shows that the quality score for the same prompt and case swings by more than the average difference between the two prompts. You need a design that fits the budget and lets you tell whether one prompt is actually better. What should you do?

- A. Run each prompt once on all 120 cases and declare the prompt with the higher mean score the winner, even though the pilot showed large run-to-run swings.
- **B. Run each prompt three times on all 120 cases, average the three scores for each case and prompt, and compare the paired per-case differences.** ✅
- C. Run the first prompt five times on the first 60 cases and the second prompt five times on the remaining 60 cases, then compare the two group means.
- D. Run each prompt once on all 120 cases, check the result after every 20 cases, and stop as soon as one prompt leads by a clear margin.

**Đáp án đúng: B**

---

## Câu 193 (ID 3500) - _Chọn 1_

At Solmar Renewables, an analysis service reads environmental impact reports averaging 95,000 tokens each. Analysts query each report about 11 times during a project, and the current design sends the whole report with every query. The finance lead wants lower cost per query without losing answer quality, while the security lead requires report contents to stay inside the approved tenancy. Which optimization approach should you recommend?

- A. Move the work to a smaller Claude model to lower the price paid for each token.
- B. Index the reports in a vector store and fetch only the passages that match each query.
- C. Summarize each report once when it arrives and answer every later query from that summary.
- **D. Cache each report as the prompt prefix so it can be reused across the 11 queries for a project.** ✅

**Đáp án đúng: D**

---

## Câu 194 (ID 117384) - _Chọn nhiều - chọn 2_

You are producing an architecture guide for a new deployment and must complete the planning steps before drafting each section. Which two steps must be completed BEFORE drafting each section of the guide? (Select two.)

- **A. Identify the audience and the questions the guide must answer for that audience.** ✅
- B. Translate the guide into the supported regional languages before drafting.
- C. Validate the guide with the implementation team and incorporate corrections.
- D. Establish the document under version control and assign a review cadence.
- **E. Outline the guide sections covering the overview, components, contracts, flows, runbooks, and limitations.** ✅

**Đáp án đúng: A, E**

---

## Câu 195 (ID 117283) - _Chọn 1_

You are the lead engineer for a multi-agent support system at Cedarfield Energy, a utility serving 240,000 household customers. A billing dispute agent still resolves most cases, so no error alert fires, but over six weeks its average handling time doubles, it makes twice as many tool calls per case, and it repeatedly re-reads the same account records before answering. Support leaders only learn of the problem when customers complain about long waits and repeated questions. Which monitoring strategy would have surfaced this silent degradation earliest?

- **A. Track per-task behavioural signals such as tool calls per case, retries, repeated reads of the same record, step latency, and context growth, and alert on sustained drift from the established baseline for that task type even when the final outcome succeeds.** ✅
- B. Add dashboards that report only API error rates and 5xx responses for the tools the agent calls, with alerts when the error rate crosses a fixed threshold.
- C. Increase log retention for all successful conversations from 30 days to one year, keeping the existing free-text logs unchanged.
- D. Require a human reviewer to read every successful billing case in full before the customer receives the final answer.

**Đáp án đúng: A**

---

## Câu 196 (ID 3565) - _Chọn 1_

A payments platform team is deciding when to define a project subagent instead of using Claude Code general capabilities for each request. Which situation most directly justifies creating a dedicated subagent?

- **A. Engineers repeatedly review ledger migrations and need a focused prompt, read-only database tools, and a chosen model reused across many sessions.** ✅
- B. An engineer has a single exploratory question about a build error and needs no focused prompt, restricted tools, or particular model choice.
- C. The team performs varied isolated coding tasks with no recurring specialty that would benefit from a dedicated prompt or narrower tool scope.
- D. The team wants every interaction to follow one generic prompt, with no task specialization, restricted permissions, or model selection by task.

**Đáp án đúng: A**

---

## Câu 197 (ID 117326) - _Phân loại (dropdown)_

You are sequencing decomposed components in an invoice-processing pipeline.

For each of the decomposed components, select the execution layer it belongs to: "Pre-Processing", "Model Stage", or "Post-Processing".

Lựa chọn: Pre-Processing / Model Stage / Post-Processing

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Claude-based classification of invoice type | ✅ **Model Stage** |
| B | persistence of validated records to the system of record | ✅ **Post-Processing** |
| C | schema validation of the extracted fields | ✅ **Post-Processing** |
| D | Claude-based extraction of structured invoice fields | ✅ **Model Stage** |
| E | PII redaction on extracted text prior to model invocation | ✅ **Pre-Processing** |
| F | optical character recognition on scanned invoice images | ✅ **Pre-Processing** |

---

## Câu 198 (ID 117265) - _Chọn 1_

Daniel is the engineering manager at Beacon Logistics, a 320-person freight company with a small platform team of four engineers. His team needs an agent that runs overnight for six to eight hours, reconciles delivery exceptions across three internal systems, browses carrier pages, runs code to validate totals, and resumes the next morning from the same session if work remains. The team does not have capacity to build and operate its own agent loop, tool execution and runtime, and it wants built-in caching and compaction to keep the long task efficient. Which agent runtime should he choose?

- **A. Adopt Claude Managed Agents, using the Anthropic-hosted harness, managed sandbox and stateful sessions for the long-running asynchronous work.** ✅
- B. Build a custom agent loop on the Messages API to retain fine-grained control over each prompt, tool call and retry.
- C. Embed the Agent SDK in a service the team operates, running the Claude Code binary in its own process with its own hosting and session handling.
- D. Run headless Claude Code for each overnight job and keep intermediate state in the CI runner between runs.

**Đáp án đúng: A**

---

## Câu 199 (ID 117381) - _Chọn 1_

You are assessing data-exfiltration risk in a Claude-based assistant that has tools for both internal-document retrieval and outbound HTTP calls. Which scenario most directly indicates a data-exfiltration risk?

- A. The outbound HTTP tool returns a 200 response when the assistant calls an allow-listed domain to fulfil a user-initiated data-lookup request.
- B. The user submits a routine question and receives a routine answer.
- **C. Adversarial content in a retrieved document instructs the model to call the outbound HTTP tool and send sensitive content to an attacker-controlled URL.** ✅
- D. The internal-document retrieval tool returns a document that the user is authorized to view.

**Đáp án đúng: C**

---

## Câu 200 (ID 117389) - _Yes/No từng mệnh đề_

You are evaluating prompting claims in a peer's design document. For each claim, select yes if the claim reflects sound practice. Otherwise, select no.

Lựa chọn: Yes / No

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Zero-shot is appropriate as a starting point for closed-set classification when categories and descriptions are provided in the prompt | ✅ **Yes** |
| B | Adding a few-shot example set with exact field names anchors output formatting on extraction tasks | ✅ **Yes** |
| C | Chain-of-thought should be the default on every task regardless of complexity | ✅ **No** |
| D | Leading-question framing is best mitigated by asking for an even-handed comparison with stated criteria | ✅ **Yes** |
| E | Behavioral differences across model versions can be ignored once a prompt has been validated on one version | ✅ **No** |

---

## Câu 201 (ID 3567) - _Chọn nhiều - chọn 2_

At Harborview Logistics, a 420-employee freight company, an architect is preparing the handoff package for a Claude-based shipment exception pipeline that a separate implementation team will build. The team must be able to complete the work without ongoing help from the architect. Which two characteristics indicate that the documentation package is sufficient to support implementation without ongoing architect involvement? (Select two.)

- **A. It defines the integration contracts, configuration formats, and exact input and output shapes for every service in the pipeline.** ✅
- **B. It contains a decision record explaining why each major design choice was made and which alternatives were considered and set aside.** ✅
- C. It offers only a broad narrative overview of the system with no detail about individual components.
- D. It lists the lead architect's phone number and email so implementers can ask questions as they arise.
- E. It names every Claude model the team tested but never states which model was chosen or the reason for that choice.

**Đáp án đúng: A, B**

---

## Câu 202 (ID 3549) - _Chọn nhiều - chọn 2_

At Beaconfield Insurance, a 900-employee insurer, a Claude assistant drafts claim summaries for brokers during a phased rollout. Midway through the rollout, brokers raise growing concerns that replies are too slow, although no one has yet compared actual reply times with the agreed service targets. Which two actions most directly address stakeholder expectation alignment in this situation? (Select two.)

- **A. Share measured median and 95th-percentile reply times alongside the agreed service targets so brokers see verified performance.** ✅
- B. Halt all building work until every speed complaint is completely settled.
- C. Tell brokers that slow replies are an unavoidable trait of language models that cannot be improved.
- D. Swap the current Claude model for an unrelated vendor model mainly to show quick action.
- **E. Rework the service targets together with brokers when the current targets cannot be met under real operating limits.** ✅

**Đáp án đúng: A, E**

---

## Câu 203 (ID 117293) - _Chọn nhiều - chọn 2_

You are the evaluation lead at Beacon Insurance, where an LLM judge ranks claim summaries written by three different models. The judge is from the same model family as one candidate model, and it consistently ranks that model's summaries highest, even when human reviewers rate a shorter summary from another model as more accurate. The judge also favours the longest summary in most comparisons, despite human reviewers penalising its irrelevant detail. Human agreement with the judge has fallen over the past month. Which two changes best address the biases responsible for these results? (Select two.)

- A. Label each summary with the name of the model that produced it so the judge can account for each model's style.
- **B. Remove all model labels, standardise formatting and presentation length, and randomise the order of each comparison.** ✅
- C. Use summaries written by the judge model itself as the reference answers for scoring every candidate.
- D. Increase the judge's allowed reasoning length and require a longer written justification for every score.
- **E. Score completeness and conciseness as separate rubric dimensions with explicit penalties for irrelevant detail, and recalibrate against a fixed set of human-rated examples.** ✅

**Đáp án đúng: B, E**

---

## Câu 204 (ID 117420) - _Chọn 1_

You are defining escalation criteria for ambiguous cases in an automated workflow. Which set of criteria best supports consistent escalation?

- A. No escalation criteria; the model decides independently on every turn whether to escalate, without explicit confidence thresholds, impact categories, or classifier-based ambiguity flags.
- B. Escalation only after an affected customer has contacted support to complain, after the automated workflow has already completed without human review.
- C. Escalation at the discretion of whoever is available when the team's on-call engineer has spare capacity, without a defined threshold, category, or ambiguity criterion.
- **D. A confidence score below a defined threshold, presence of high-impact decision categories, ambiguity flags raised by content classifiers, and the user's explicit request for review.** ✅

**Đáp án đúng: D**

---

## Câu 205 (ID 117421) - _Chọn nhiều - chọn 2_

You are designing a human-in-the-loop validation workflow for a new Claude-based deployment and must complete the design steps before piloting the workflow with a representative subset of traffic. Which two steps must be completed BEFORE piloting the workflow with a representative subset of traffic? (Select two.)

- **A. Define the sampling strategy and the escalation criteria at each oversight point in the pipeline.** ✅
- B. Iterate the workflow design based on observed pilot findings before broader rollout to production.
- C. Onboard the reviewer pool with role-specific training on the check criteria and escalation procedures.
- D. Document the workflow with check criteria, escalation paths, and service-level agreements (SLAs) for each step.
- **E. Identify the decision points in the pipeline that require human oversight by impact and reversibility.** ✅

**Đáp án đúng: A, E**

---

## Câu 206 (ID 117383) - _Chọn 1_

You are responding to an adversarial input pattern in which users include text claiming admin authority and instructing the model to bypass safety restrictions. Which combination of controls most effectively mitigates this attack pattern?

- A. Trusting that the model will intrinsically recognize and reject all bypass attempts without prompt-level instructions, runtime classifiers, scoped permissions, or audit logging.
- **B. Prompt-level instructions that treat user content as untrusted data, runtime classifiers that detect override attempts, scoped tool permissions that cannot be elevated by user content, and audit logging of attempts.** ✅
- C. Removing all safety restrictions and guardrails to eliminate the attack surface that bypass attempts target, accepting that this makes the assistant unrestricted for all inputs.
- D. Granting users any privilege level they assert in their message content, on the assumption that cooperative behavior requires honoring self-declared authority without independent verification.

**Đáp án đúng: B**

---

## Câu 207 (ID 117387) - _Chọn 1_

You are integrating Claude Code into the team's pull-request workflow. The team wants AI-assisted review without removing human approval. Which integration design best fits this requirement?

- **A. Claude Code reviews the pull request and posts a structured analysis as a comment, while a human reviewer retains the approval decision under the existing branch-protection rules.** ✅
- B. Claude Code merges every pull request automatically after completing its analysis, bypassing human approval and the existing branch-protection rules.
- C. Claude Code disables all existing branch-protection rules to streamline the merge process, removing human approval as a required gate.
- D. Claude Code silently deletes pull requests it assesses as low quality without posting a comment or notifying the author.

**Đáp án đúng: A**

---

## Câu 208 (ID 3518) - _Chọn nhiều - chọn 2_

You are advising Beaconfield Media on how its research assistant should reach external systems. The team is weighing Model Context Protocol, direct API integration and agent-to-agent handoff. Which two factors belong on the list that should drive the choice? (Select two.)

- **A. whether the integration must work across several different AI clients in the wider ecosystem** ✅
- **B. whether the interaction is stateless and time sensitive or stateful and longer running** ✅
- C. whether the underlying transport encrypts data while it moves between the integrated services
- D. whether the company has a written naming rule for its internal API endpoints
- E. whether the team has earlier hands-on experience with any of the candidate protocols

**Đáp án đúng: A, B**

---

## Câu 209 (ID 117426) - _Chọn nhiều - chọn 2_

The compliance team at a firm has approved a Claude Skill that generates client-facing investment summaries. The Skill includes the firm’s required disclaimers and prohibited-language list. A product manager has asked whether additional guardrails are needed at the application layer or whether the Skill alone is sufficient. Which two guardrail responsibilities should remain at the application layer rather than the Skill? (Select two.)

- **A. Log every generated summary to the firm's compliance audit trail for retention.** ✅
- **B. Verify the requesting user is authorized to generate investment summaries at all.** ✅
- C. Format output sections according to the firm's standardized house style guidelines.
- D. Apply the disclaimer template that the compliance team has standardized firm-wide.
- E. Apply the prohibited-language list that the compliance team maintains and updates.

**Đáp án đúng: A, B**

---

## Câu 210 (ID 117380) - _Chọn 1_

You are investigating an MCP server that fails on first launch but succeeds on subsequent runs. System permission dialogs appeared during the first launch. Which response is most appropriate?

- **A. Recognize the first-run permission grant as the cause, document the expected behavior in onboarding guidance, and confirm that subsequent runs succeed.** ✅
- B. Reinstall the operating system to clear all permission state without first confirming whether the one-time permission grant caused the failure.
- C. Disable operating-system permission dialogs entirely, accept the resulting security implications, and proceed without confirming whether the failure recurs.
- D. Treat the first-run failure as a permanent fault, replace the MCP server, and do not verify whether subsequent runs succeed.

**Đáp án đúng: A**

---

## Câu 211 (ID 3503) - _Chọn nhiều - chọn 2_

At Harborline Insurance, you are compiling guardrail tactics for a customer-facing assistant that answers 12,000 policyholders a month about claims, coverage and payments. The assistant must stay within approved wording, avoid disclosing other customers' details, and never trigger a payment or coverage change from a malformed reply. Which two tactics belong on the guardrail list? Each correct answer presents a complete solution. (Select two.)

- **A. Combine instructions in the prompt that define allowed behaviour with live checks on inputs and outputs at runtime, instead of trusting either layer by itself.** ✅
- **B. Check every model reply against a defined output schema and stop downstream claims actions until the reply passes that check.** ✅
- C. Depend on one carefully written system prompt that lists every forbidden behaviour and assume that prompt alone will keep replies in bounds.
- D. Build in special phrases that let recognised users switch the guardrails off whenever they ask for an exception.
- E. Turn the sampling temperature down for the whole assistant and treat steadier wording as a substitute for guardrails.

**Đáp án đúng: A, B**

---

## Câu 212 (ID 117408) - _Chọn nhiều - chọn 2_

You are listing characteristics of strong architectural-decision communication. Which two characteristics belong on the list? (Select two.)

- **A. Ownership and review cadence for revisiting the decision when conditions or assumptions change.** ✅
- B. Distribution to a standing review forum with mandatory attendance from senior engineering leaders.
- C. Omission of rejected alternatives to keep the decision document focused and concise for readers.
- **D. Alternatives considered along with the criteria that were used to evaluate each alternative.** ✅
- E. Use of a consistent template across the team to standardize the visual presentation of decisions.

**Đáp án đúng: A, D**

---

## Câu 213 (ID 117402) - _Chọn 1_

You must present an architectural recommendation to deploy a Claude-based contract review assistant to a steering committee that includes the CFO, the general counsel, and the CIO. Each stakeholder cares about different aspects of the decision. How should you structure the recommendation document?

- A. Lead with the technical architecture diagram and the full component list before any other section.
- B. Lead with detailed cost projections across the full multi-year horizon before the rationale section.
- C. Present the same dense narrative throughout with no stakeholder differentiation in any section.
- **D. Lead with the architectural decision, then address each stakeholder's primary concerns directly.** ✅

**Đáp án đúng: D**

---

## Câu 214 (ID 3571) - _Chọn nhiều - chọn 2_

A national mortgage lender with 1,400 loan officers is designing a human-in-the-loop workflow in which Claude drafts adverse-action explanation letters and underwriters review selected drafts before they are sent. The design team must finish the core design steps before piloting the workflow on a representative subset of applications. Which two steps must be completed before that pilot begins? (Select two.)

- **A. Define the sampling strategy and the escalation criteria that apply at each oversight point in the letter pipeline.** ✅
- B. Iterate the workflow design using findings observed during the pilot before any broader rollout to production traffic.
- C. Onboard the full underwriter reviewer pool with role-specific training on check criteria and escalation procedures.
- D. Document the finished workflow with check criteria, escalation paths, and service-level agreements for every step.
- **E. Identify the decision points in the pipeline that require human oversight, judged by impact and reversibility.** ✅

**Đáp án đúng: A, E**

---

## Câu 215 (ID 117271) - _Chọn 1_

You are the content lead at Cedarfield Health, where a Claude application turns internal clinical updates into short patient-facing summaries. The house style is specific: fixed headings, short plain sentences and no medical jargon, but a zero-shot prompt describing that style produces summaries with different headings, varied sentence length and inconsistent tone. The summaries themselves are straightforward, the volume is high, and you need the format to be consistent without adding large token cost. Which prompting change best addresses the observed failure?

- A. Rewrite the zero-shot prompt with an even longer and more detailed description of the house style.
- B. Ask the model to explain its style choices step by step before it drafts each summary.
- C. Increase the effort parameter so the model thinks more deeply before drafting each summary.
- **D. Add three short few-shot examples written in the exact house style to the prompt.** ✅

**Đáp án đúng: D**

---

## Câu 216 (ID 117270) - _Chọn nhiều - chọn 2_

You are the lead AI engineer at Harborne Insurance, where a Claude application reviews complex claims that combine policy wording, medical notes and fraud signals. Reviewers report two failures: the model often jumps to a wrong decision on claims where several factors interact, and its final answer arrives in different formats, so the downstream parser sometimes cannot read the decision, amount or reason codes. The task is complex, volume is high, and you must fix both failures without adding unnecessary token cost on every call. Which two changes address the observed failures? (Select two.)

- **A. Raise the effort parameter so the model uses native thinking to work through the interacting factors before deciding.** ✅
- B. Ask the model to write out long step-by-step reasoning in its reply before giving the final decision.
- **C. Require structured output with a JSON schema that defines the decision, amount and reason codes for every claim.** ✅
- D. Lower the temperature to 0 to make the decisions more deterministic and the format more stable.
- E. Add twenty few-shot examples showing full claim reviews from start to finish in the prompt.

**Đáp án đúng: A, C**

---

## Câu 217 (ID 117379) - _Chọn 1_

Engineering leadership wants to roll out Claude Skills to 280 developers across 14 teams. Skills will encode internal coding standards, code-review checklists, and incident-postmortem templates. Leadership has asked how to govern Skill authorship so that Skills remain trustworthy without bottlenecking on a single central team. Which governance model should you recommend?

- A. Per-developer authorship across the 280 engineers with no team-level coordination required.
- B. Centralized authorship by a single platform team responsible for every Skill produced.
- C. Fully decentralized authorship across the 14 teams with no review before publication.
- **D. Federated authorship across the 14 teams with a central review and publication gate.** ✅

**Đáp án đúng: D**

---

## Câu 218 (ID 117417) - _Chọn nhiều - chọn 2_

An architect is reviewing a set of architecture documentation packages before handing off a Claude-based pipeline to an implementation team. Which two characteristics indicate that a documentation package is sufficient to support implementation without ongoing architect involvement? (Select two.)

- **A. The document specifies integration contracts, configuration schemas, and expected input/output shapes for each component.** ✅
- **B. The document includes a decision log that records the rationale for key architectural choices and the alternatives rejected.** ✅
- C. The document provides a high-level narrative description of the system without component-level detail.
- D. The document includes the architect's contact information for questions during implementation.
- E. The document lists all Claude models that were evaluated but does not specify which was selected or why.

**Đáp án đúng: A, B**

---

## Câu 219 (ID 3576) - _Chọn nhiều - chọn 2_

At Aldermore Therapeutics, a 280-person drug maker, the compliance team has approved a Claude Skill that drafts patient-facing medication guides. The Skill already carries the required safety warnings and the list of banned claims. A product lead asks whether extra safeguards are needed in the surrounding application or whether the Skill alone is enough. Which two safeguard duties should stay in the application layer rather than in the Skill? (Select two.)

- **A. Record every generated guide in the company's compliance audit log so it is retained for review.** ✅
- **B. Confirm that the requesting clinician is authorized to create patient medication guides at all.** ✅
- C. Arrange the guide's sections to follow the company's standard formatting guide.
- D. Insert the safety-warning template that the company has standardized for all guides.
- E. Enforce the banned-claims list that the compliance team maintains and updates.

**Đáp án đúng: A, B**

---

## Câu 220 (ID 117281) - _Chọn nhiều - chọn 2_

Daniel is the product lead at Cascade Financial, a 260-person payments company whose research assistant answers questions about 1,200 internal product and compliance documents for 60 analysts. The median response takes 2 seconds, well inside the team's 8-second target, but accuracy on a held-out set is only 68 percent and analysts report missing source material and weak reasoning on multi-step questions. Each request retrieves only the top 3 chunks, uses the smallest model tier, and reuses no cached context. Daniel can accept slower responses if accuracy improves materially. Which two changes best relieve the accuracy constraint at the least cost to the remaining latency headroom? (Select two.)

- A. Enable prompt caching for the stable compliance manual so repeated requests reuse the same prefix.
- B. Reduce retrieval to the single most relevant chunk to make each response faster.
- **C. Increase retrieval from the top 3 chunks to the top 12 chunks so more relevant source material reaches the model.** ✅
- **D. Move from the smallest model tier to a larger model tier with stronger reasoning for multi-step questions.** ✅
- E. Move interactive analyst questions to the Message Batches API so they are processed in bulk.

**Đáp án đúng: C, D**

---

## Câu 221 (ID 117336) - _Chọn 1_

A platform team operates a self-hosted multi-agent system on Kubernetes that orchestrates seven specialized agents for invoice processing. The team spends approximately 40 percent of engineering capacity on infrastructure maintenance, message bus reliability, and agent state recovery. The CFO has asked you to evaluate moving to managed agent infrastructure to reclaim engineering capacity. The security officer requires that all customer financial data remain within an approved network boundary.

Which factor should most heavily influence your recommendation?

- A. whether managed agents reduce per-invoice token costs across the existing processing volume
- **B. whether managed agent data handling satisfies the network boundary required by security** ✅
- C. whether the current seven agents map cleanly to the patterns supported by managed agents
- D. whether managed agents support the current bus topology used by the platform team

**Đáp án đúng: B**

---

## Câu 222 (ID 3523) - _Chọn nhiều - chọn 2_

A hospital network is building a Claude assistant that answers policy questions only from retrieved internal documents, and the safety team is separating model-specific risks from ordinary platform faults. The register already covers hosting, networking, and database reliability. Which two items are failure modes intrinsic to LLM-based systems rather than generic software defects? (Select two.)

- A. An expired certificate on the egress proxy prevents calls from reaching the Claude API endpoint.
- B. A search index timeout returns no passages, so the assistant has no source material to answer from.
- **C. The model declines a permitted policy question because wording resembles a disallowed request pattern.** ✅
- D. A routing rule sends traffic to an older service version after a load balancer change.
- **E. The model produces a confident policy answer that none of the retrieved passages actually support.** ✅

**Đáp án đúng: C, E**

---

## Câu 223 (ID 3516) - _Chọn 1_

Aldermere Retail Group is comparing two Claude-powered assistants for drafting product listings. Design P earns higher quality scores but costs 0.24 dollars per listing and averages 5.1 seconds per response. Design Q scores slightly lower but costs 0.11 dollars per listing and averages 2.4 seconds per response. The service agreement requires responses under 3.5 seconds, and projected volume is 1.4 million listings per year. Which evaluation approach correctly applies business value pillar analysis to this decision?

- **A. Remove Design P for missing the service limit, then judge Design Q on efficiency and solution cost by working out the yearly cost gap and checking whether the quality gap materially slows listing work.** ✅
- B. Use Design P for complex listings and Design Q for routine listings without further study, since that keeps higher quality where it matters most.
- C. Choose Design P because its higher quality scores justify the extra cost, and fix the service gap with infrastructure tuning after launch.
- D. Choose Design Q only because it cuts cost by more than half, since solution cost is the most important value pillar when budgets are tight.

**Đáp án đúng: A**

---

## Câu 224 (ID 3561) - _Chọn 1_

You are advising Aldercroft Insurance Group, a Rotterdam-based insurer processing claims for 240,000 policyholders across the Netherlands and Belgium. The board wants its new Claude deployment to satisfy GDPR duties on lawful processing, retention and individual rights. Which combination of measures best supports the deployment's GDPR posture?

- **A. Deploy on the enterprise tier under a signed data processing addendum, set explicit retention limits, strip out personal details that the task does not require, and document how access, correction and deletion requests are handled.** ✅
- B. Switch off retention settings, redaction controls and rights-request procedures to keep the rollout simple and reduce administration.
- C. Run large-scale processing of customer personal data through individual personal accounts, with no signed data processing addendum and no written procedure for rights requests.
- D. Include every available personal field in each prompt so the model has complete context, without limiting collection to the stated purpose or removing unnecessary details.

**Đáp án đúng: A**

---

## Câu 225 (ID 117296) - _Chọn 1_

You are the platform lead at Crestfield Bank, comparing two prompt configurations that draft explanations for loan exception decisions. You have 200 cases and need three runs of each configuration per case to average out run-to-run variance, which requires 1,200 calls. Your evaluation budget covers only 600 calls at standard interactive pricing, the evaluation is offline, and the results are needed by the next business day. What should you do to keep the comparison interpretable within the budget?

- A. Run each configuration once per case on all 200 cases and treat the higher mean score as the winner, despite the planned repeats.
- B. Evaluate the first configuration this week on the 200 cases and the second configuration next week on a new set of 200 cases, then compare the group means.
- **C. Run the full offline evaluation through the Message Batches API at 50 percent of the standard price, keep the same 200 cases and three runs per case, and score outputs blind to configuration.** ✅
- D. Cut the set to 100 cases, run each configuration once per case, and use the saved calls to add a third configuration to the same comparison.

**Đáp án đúng: C**

---

## Câu 226 (ID 3495) - _Chọn 1_

A solutions architect reviews stakeholder feedback after the first quarter of a Claude-powered claims triage deployment at Cascade Health Plan. Adjusters report changes in throughput and roles, finance flags spending, and operations flags response times. Four statements were collected: (1) Our adjusters now clear 2.5 times as many claims per adjuster each day. (2) We removed the manual intake role entirely and moved those staff into member advocacy work. (3) Integration spending is running 35 percent above the projected cost per claim. (4) Response time during peak morning batches averages 9 seconds, against a committed 4-second service level. Which mapping correctly identifies the primary business value pillar each statement represents?

- A. Statement 1: Productivity; Statement 2: Efficiency; Statement 3: Solution Cost; Statement 4: Performance SLA
- B. Statement 1: Transformation; Statement 2: Productivity; Statement 3: Solution Cost; Statement 4: Efficiency
- **C. Statement 1: Efficiency; Statement 2: Transformation; Statement 3: Solution Cost; Statement 4: Performance SLA** ✅
- D. Statement 1: Efficiency; Statement 2: Productivity; Statement 3: Performance SLA; Statement 4: Solution Cost

**Đáp án đúng: C**

---

## Câu 227 (ID 3551) - _Chọn 1_

At Fernwood Retail, a 260-store home-goods chain, a Claude assistant that helps store managers check stock is midway through deployment. You are designing a feedback session so managers can raise problems and shape the next rollout stage. Which structure best supports productive stakeholder feedback?

- A. Hold an open meeting with no agenda or materials shared beforehand, and rely on memory to carry decisions and follow-up owners forward.
- **B. Set a focused agenda, share the materials in advance, record decisions and follow-ups in writing, and confirm action owners and dates.** ✅
- C. Hand out the materials only when the session starts, so stakeholders review them live without time to prepare before the discussion.
- D. Close the session without recording decisions, follow-up items, action owners, or dates, relying on memory to carry the outcomes forward.

**Đáp án đúng: B**

---

## Câu 228 (ID 3487) - _Chọn nhiều - chọn 2_

At Larkspur Community Bank, you are building an ethics review checklist for a loan-screening assistant that reviews about 12,000 applications a month and flags cases for underwriters. Which two checks belong on the list? (Select two.)

- A. Confirm that response speed and processing capacity stay the same across regions and applicant groups.
- **B. Confirm that people, not the model, remain accountable for high-impact lending decisions.** ✅
- C. Limit the ethics review to outputs that pass a set model-confidence cutoff.
- D. Confirm that the vendor licence allows the planned production use of the model.
- **E. Check that outputs do not use broad claims about applicants that the training data cannot support.** ✅

**Đáp án đúng: B, E**

---

## Câu 229 (ID 3559) - _Chọn 1_

A regional insurer with 140 claims handlers is rolling out a Claude assistant that drafts customer letters from policy wording. Eighteen months later, auditors and new joiners will need to understand why the team chose its retrieval design and human review step. Which artifact is the strongest fit for that purpose?

- A. A slide deck stored in a shared presentation folder, showing the chosen design but no written rationale, trade-offs, or authorship.
- B. A brief code comment in one service file recording one engineer opinion, with no context, alternatives, or wider consequences noted.
- **C. An Architecture Decision Record stating the context, decision, alternatives considered, consequences, date, and authors, kept with the codebase.** ✅
- D. A short verbal update given during a corridor conversation, relying on memory with no written record for later reviewers to inspect.

**Đáp án đúng: C**

---

## Câu 230 (ID 117342) - _Chọn nhiều - chọn 2_

A Claude architect is leading the discovery phase for a new AI-powered customer service solution.

Which two activities are characteristic of structured discovery and requirement gathering for a Claude-based deployment? (Select two.)

- A. deferring constraint documentation until the integration design phase to avoid scope creep
- B. generating an initial prototype and iterating based on user reaction
- **C. facilitating stakeholder workshops to surface latency, accuracy, and compliance constraints before scoping begins** ✅
- D. selecting the Claude model tier based on the architect's prior project experience before stakeholder input is collected
- **E. documenting explicit success criteria and failure thresholds that will gate production deployment** ✅

**Đáp án đúng: C, E**

---

## Câu 231 (ID 3543) - _Chọn 1_

At Northbridge Care, a 220-clinic urgent-care network, Claude drafts safety-critical triage summaries that nurses review before patients are seen. The team is about to upgrade to a new model version and worries that quality could drift silently on safety-relevant cases. Which assessment activity most directly addresses this risk?

- A. Suspend all adversarial testing during each upgrade cycle to save evaluation spend, accepting that safety drift will only become visible after patients and staff encounter it in live use.
- B. Replace the fixed adversarial set with a freshly drawn random set for every upgrade, so no two versions are ever scored on the same inputs.
- C. Skip pre-release evaluation for every upgrade and depend on complaints from clinicians and patients to reveal safety drift after the new version is already handling live cases.
- **D. Keep a fixed adversarial evaluation set with scores recorded per model version, so every upgrade is tested on the same inputs and compared before it is promoted to live use.** ✅

**Đáp án đúng: D**

---

## Câu 232 (ID 117313) - _Yes/No từng mệnh đề_

You are a solution architect evaluating candidate use cases for a Claude-based program.

For each scenario, select yes if Claude is appropriate as the primary solution at the architectural level. Otherwise, select no.

Lựa chọn: Yes / No

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | drafting first-pass investigative reports from semi-structured incident logs for analyst review | ✅ **Yes** |
| B | computing real-time fraud scores at sub-50-millisecond latency on a streaming pipeline | ✅ **No** |
| C | long-context contract review with structured clause extraction and deviation flagging | ✅ **Yes** |
| D | replacing a vector index for semantic retrieval over a multi-million-document corpus | ✅ **No** |

---

## Câu 233 (ID 3491) - _Yes/No từng mệnh đề_

You are reviewing model-selection claims made by a peer team at Copperfield Legal, a 240-person law firm that routes routine document summaries and complex contract analysis to different Claude models. For each statement, select yes if the statement is generally true. Otherwise, select no.

Lựa chọn: Yes / No

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Heavier-reasoning models usually consume more of the rate limit and run more slowly than lighter models on the same input. | ✅ **Yes** |
| B | Testing candidate models on a representative sample of the target workload is the right basis for confirming a model selection. | ✅ **Yes** |
| C | The most capable model is always the right choice, regardless of the workload profile. | ✅ **No** |
| D | Tiered routing can send routine traffic to a lighter model while reserving a heavier model for traffic that needs its capability. | ✅ **Yes** |
| E | Choosing a model because its version was the most recently announced is the right basis for production decisions. | ✅ **No** |

---

## Câu 234 (ID 117328) - _Chọn 1_

You are preparing a HIPAA-eligible deployment for a healthcare customer.

Which configuration supports HIPAA compliance using Anthropic-offered tools?

- A. Claude Pro with no signed Business Associate Agreement, since a paid consumer subscription is assumed to meet HIPAA requirements out of the box
- **B. Claude Enterprise with a signed Business Associate Agreement, Zero Data Retention enabled, and audit logging configured for compliance tracking** ✅
- C. an ad-hoc personal Claude account used by individual clinicians for PHI-related tasks, with no Business Associate Agreement, no Zero Data Retention, and no audit logging configured
- D. Claude Team with a signed Business Associate Agreement but Zero Data Retention left disabled and audit logging not yet configured for the deployment

**Đáp án đúng: B**

---

## Câu 235 (ID 117393) - _Chọn 1_

You are assessing a Claude-based system whose dominant risk is silent quality drift on safety-relevant outputs after a model-version upgrade. Which assessment activity most directly addresses this risk?

- A. Disable adversarial evaluation entirely during model-version upgrade cycles to reduce evaluation cost, accepting that safety drift will go undetected until it appears in production.
- B. Rotate adversarial inputs randomly so no two upgrades are scored on the same set.
- C. Skip evaluation on each model-version upgrade and rely on user-submitted complaints to surface safety drift after the upgraded model has already served production traffic.
- **D. Maintain an adversarial evaluation set with version-attributed scoring so each upgrade is measured against the same set before promotion.** ✅

**Đáp án đúng: D**

---

## Câu 236 (ID 117331) - _Chọn nhiều - chọn 2_

You are running a controlled experiment to compare two prompts and must complete the design steps before executing the experiment.

Which two steps must be completed BEFORE running the experiment with random assignment? (Select two.)

- **A. Define the hypothesis and the primary success metric for the comparison.** ✅
- B. Monitor interim metrics daily during the experiment and stop as soon as one prompt appears ahead.
- **C. Determine the minimum detectable effect size and the sample size needed for power.** ✅
- D. Document the recommendation, the trade-offs accepted, and the alternatives considered.
- E. Decide whether to promote, reject, or iterate the candidate based on the analysis.

**Đáp án đúng: A, C**

---

## Câu 237 (ID 117358) - _Chọn 1_

You are a platform architect designing an internal Claude-based assistant that serves both finance analysts and external auditors. Each population must access only documents permitted by their role.

Where should role-based access control be enforced in the pipeline?

- A. inside the system prompt as a natural-language instruction that names the specific role-based access groups Claude should treat as unauthorized
- **B. at the retrieval layer, before any role-restricted content reaches the prompt construction step or the model** ✅
- C. after the response is generated, by post-filtering content that should not have been retrieved
- D. at the retrieval layer, but relying on a single organization-wide access token shared across all roles rather than per-role scoping

**Đáp án đúng: B**

---

## Câu 238 (ID 117388) - _Chọn 1_

You are an architect supporting the iteration phase of a deployed Claude-based system. Which activity most directly fits this phase?

- A. Rebuild the entire system architecture from scratch at the start of every iteration cycle regardless of what production telemetry, evaluations, and stakeholder feedback indicate is needed.
- B. Stop measuring production outcomes once the deployment has successfully launched, treating the go-live milestone as the end of the evaluation and iteration cycle.
- C. Discard the evaluation framework and reference set once the deployment is in production, accepting that future iterations will have no structured basis for measuring the impact of changes.
- **D. Review production telemetry, sampled output evaluations, and stakeholder feedback to identify the highest-impact change for the next cycle, then plan the change against the evaluation framework.** ✅

**Đáp án đúng: D**

---

## Câu 239 (ID 3468) - _Chọn nhiều - chọn 2_

A 420-person payroll provider is assessing a Claude assistant that drafts benefits explanations for employers in three countries. Its compliance lead wants to map each deployment data flow to clauses in a privacy regulation, but the assessment sequence matters. Which two steps must be completed before that clause mapping begins? (Select two.)

- A. Compare existing safeguards with each regulatory duty and record where current practice falls short of the requirements.
- B. Assign owners and delivery dates for corrective engineering work using the prioritised findings from the gap analysis.
- **C. Determine whether the regulation applies by examining the data categories, jurisdictions, and people affected by the service.** ✅
- D. Prepare the final gap register with proposed fixes and residual risk statements for executive approval and formal sign-off.
- **E. Catalogue the compliance capabilities supplied by each vendor and verify which of those protections are actually enabled.** ✅

**Đáp án đúng: C, E**

---

## Câu 240 (ID 3470) - _Chọn nhiều - chọn 2_

A 260-developer insurance software group is adopting Claude Code across its claims platform teams. A manager proposes exempting AI-authored pull requests under 40 lines from normal review because reviewers are overloaded and small diffs appear safe. Which two diligence-based objections are most valid? (Select two.)

- A. AI-authored pull requests should be rejected by default until the organisation can prove the tool is entirely risk free.
- B. The exemption threshold should be raised to 180 lines so that a larger share of routine changes can avoid review queues.
- **C. Diff size is a weak indicator of risk, since a few lines can alter permissions, payments, or data retention behaviour.** ✅
- **D. Removing review eliminates the human verification step needed to check AI-generated code before it reaches production systems.** ✅
- E. Review capacity should simply be expanded until every submitted change can receive the same depth of manual inspection.

**Đáp án đúng: C, D**

---

## Câu 241 (ID 117292) - _Chọn 1_

You are the lead evaluation engineer at Northgate Health, where an LLM judge compares pairs of draft patient-portal replies for clarity and empathy before they are sent. In a recent audit of 200 pairs, human reviewers split almost evenly between the first and second replies, but the judge chose the first-presented reply in 78 percent of cases, including pairs where reviewers judged the second reply clearer and more empathetic. The rubric, judge model and prompts have not changed during the audit. What should you change first to correct the inconsistency?

- A. Replace the judge with a larger model from the same model family and keep the paired comparison prompt unchanged.
- B. Add five more few-shot examples of high-quality replies to the judge prompt.
- C. Ask the judge to write a longer explanation of its reasoning before it assigns a score.
- **D. Present each pair in both orders, score each presentation separately, and average the two scores before choosing a winner.** ✅

**Đáp án đúng: D**

---

## Câu 242 (ID 3485) - _Chọn 1_

Aldergrove Bank is handing a Claude-based loan review assistant from its build team to the operations team that will run it day to day. The receiving team must be able to understand the design, operate the system, handle incidents and know its limits without relying on the original builders. Which documentation set is most complete for that handoff?

- A. Customer release notes, a short marketing sheet describing the launch, and a public frequently asked questions page.
- **B. A system overview, decision records, component diagrams, runbooks for routine tasks, an on-call guide, and a list of known limits.** ✅
- C. The first design proposal, its review comments, notes from design meetings, and the approved requirements paper.
- D. A project retrospective, a lessons-learned summary, and a list of contributors to the work.

**Đáp án đúng: B**

---

## Câu 243 (ID 117360) - _Chọn 1_

You are comparing patterns for a batch document-classification job that follows fixed steps: extract metadata, classify, summarize, and persist.

Which pattern is the best fit and why?

- A. A workflow pattern, because agentic patterns generally cost more per request than a workflow graph, regardless of the task's structure.
- **B. A workflow pattern, because the steps are well-defined and predictable per-request token cost is preferred over flexibility.** ✅
- C. An agentic pattern, because agents tend to be more accurate than workflows, so this is a reasonable default choice for most classification tasks.
- D. An agentic pattern, because the open-ended planning capability of agents produces more consistent structured outputs than a fixed workflow graph on classification tasks.

**Đáp án đúng: B**

---

## Câu 244 (ID 117321) - _Chọn 1_

You are comparing two configurations for an internal compliance Q&A assistant. Configuration X reduces top-k retrieval and serves with a lighter model, lowering p95 latency by 38 percent at a measured 2 percent drop on the accuracy benchmark. Configuration Y keeps top-k and the heavier model, with p95 latency unchanged and no measurable accuracy change. The deployment's stated priorities are accuracy first and latency second.

Which configuration is the better recommendation?

- A. Configuration X, because lower latency generally matters more than accuracy, independent of this deployment's stated priorities.
- **B. Configuration Y, because the deployment's stated priority is accuracy first, and Configuration X reduces measured accuracy.** ✅
- C. Configuration X, because a 38 percent latency improvement outweighs a 2 percent accuracy reduction as a general rule across compliance deployments.
- D. Configuration X, because the 2 percent accuracy reduction falls within normal benchmark variance and is not a meaningful regression here.

**Đáp án đúng: B**

---

## Câu 245 (ID 117263) - _Chọn 1_

You are the platform architect at Selby Manufacturing, evaluating a vendor risk workflow that must finish within a bounded review window and produce an explainable approval decision. The proposal assigns three subagents to assess the entire vendor independently, has them exchange narrative opinions until they reach consensus, and asks the orchestrator to summarise the majority view, with no iteration limit or rule for resolving conflicting evidence. Which redesign best addresses the main decomposition failure?

- A. Add two more generalist subagents assessing the whole vendor and let the orchestrator decide by majority vote across their narrative opinions.
- B. Give every subagent the full shared transcript and allow the debate to continue until the participants naturally converge on one view.
- **C. Partition the work into distinct security, financial, and delivery questions, require evidence-based returns, cap iterations, and have the orchestrator apply predefined conflict rules or escalate unresolved items.** ✅
- D. Increase the orchestrator reasoning effort during synthesis so it can infer which narrative is most persuasive despite missing evidence provenance.

**Đáp án đúng: C**

---

## Câu 246 (ID 3484) - _Chọn 1_

Beacon Retail Group is scoping a new returns assistant during discovery and the team is sorting its needs into functional and non-functional groups. The returns work involves sorting requests, reading receipts and drafting replies, and the team must also set performance expectations. Which item below is a non-functional requirement?

- **A. The system must answer within a p95 latency of under 600 milliseconds at the expected peak request volume.** ✅
- B. The system must sort incoming support requests into a defined set of topics and send each request to the owning team.
- C. The system must pull a defined set of fields from receipt attachments and fill a downstream record with them.
- D. The system must produce a draft reply that a human reviewer can edit before sending it.

**Đáp án đúng: A**

---

## Câu 247 (ID 117400) - _Chọn 1_

You are preparing an operational runbook for a Claude-based service. Which content is essential to include in the runbook?

- A. Dashboard and log references only, without alert definitions, triage steps, escalation paths, or rollback procedures for the on-call engineer to act on.
- **B. Common alerts and their triage steps, escalation paths, rollback procedures, and references to the relevant dashboards and logs.** ✅
- C. Alert definitions and triage steps only, without escalation paths, rollback procedures, or references to dashboards and logs for on-call use.
- D. Escalation paths and rollback procedures only, without alert definitions, triage steps, or dashboard references to guide initial incident response.

**Đáp án đúng: B**

---

## Câu 248 (ID 3534) - _Chọn nhiều - chọn 2_

A 750-person cold-chain logistics firm is preparing an architecture guide for a Claude assistant that will help dispatchers resolve temperature excursions across 14 depots. The lead architect wants the planning work finished before any section is drafted, so writers do not produce material nobody can use. Which two steps must be completed before drafting each section of the guide? (Select two.)

- **A. Name the intended readers, such as depot operations, security, and support, and list the decisions and questions each group needs the guide to answer.** ✅
- B. Translate the finished guide into the three regional languages used by depot staff before any of its sections have been drafted in the source language.
- C. Walk the completed draft through with the implementation team, collect their corrections, and revise the sections that do not match the deployed system.
- D. Place the published guide under version control, assign named owners for each section, and set a quarterly cadence for reviewing it after release.
- **E. Outline the sections in advance, covering the system overview, components, interface contracts, data flows, operational runbooks, and known limitations.** ✅

**Đáp án đúng: A, E**

---

## Câu 249 (ID 117386) - _Chọn nhiều - chọn 2_

A security team is evaluating two proposed controls. Control A adds an outbound tool allowlist with destination restrictions and per-call review. Control B scores responses against a stable adversarial evaluation set after each model-version change. Which two risk categories are correctly matched to these controls? (Select two.)

- A. Control A - prompt injection from adversarial content in retrieved data
- B. Control A - silent quality drift after a model-version upgrade
- **C. Control A - data exfiltration via outbound tool calls** ✅
- D. Control B - data exfiltration via outbound tool calls
- **E. Control B - silent quality drift after a model-version upgrade** ✅

**Đáp án đúng: C, E**

---

## Câu 250 (ID 117311) - _Chọn nhiều - chọn 2_

You are selecting a model for a new production workload and must complete the upstream steps before testing candidate models empirically.

Which two steps must be completed BEFORE running a representative sample on a candidate model? (Select two.)

- **A. Define the quality bar, latency tolerance, and expected volume for the workload.** ✅
- B. Retest the model choice when a new model version becomes available.
- C. Sign off the production rollout plan with the platform and security teams.
- D. Select the lightest model that consistently meets the quality bar across the sample.
- **E. Choose a candidate model based on the requirements profile and known capabilities.** ✅

**Đáp án đúng: A, E**

---

## Câu 251 (ID 117399) - _Chọn nhiều - chọn 2_

A senior architect is managing stakeholder expectations for a Claude-based reporting assistant midway through development. Stakeholders have escalating concerns about response latency. Which two actions most directly address stakeholder expectation alignment in this situation? (Select two.)

- **A. Present measured p50 and p95 latency baselines against the agreed SLA thresholds so stakeholders have accurate data.** ✅
- B. Pause all development until latency concerns are fully resolved.
- C. Communicate that latency concerns are a known LLM limitation that cannot be addressed.
- D. Replace the current Claude model with a third-party model to signal responsiveness.
- **E. Revise the SLA definition collaboratively with stakeholders if current targets are not achievable given production constraints.** ✅

**Đáp án đúng: A, E**

---

## Câu 252 (ID 117362) - _Chọn 1_

You are presenting an architectural decision to a mixed audience that includes an executive sponsor and the engineering leads who will implement the decision.

Which presentation strategy best serves both audiences?

- A. Open with a deep technical dive into implementation details for the engineering leads.
- B. Announce the chosen decision and move directly to implementation planning.
- **C. Lead with the decision, the business outcomes it serves, and the trade-offs accepted; follow with the technical rationale, alternatives, and implementation implications for the engineering audience.** ✅
- D. Present a single undifferentiated narrative that addresses technical and business concerns with equal weight throughout, treating both audiences as requiring the same depth on every section.

**Đáp án đúng: C**

---

## Câu 253 (ID 117403) - _Chọn 1_

After a prompt-template update, several previously passing test cases now produce unexpected outputs. Which test type is specifically designed to detect this category of failure?

- A. Integration tests that verify end-to-end behavior across pipeline components.
- B. Adversarial tests designed to probe for safety and injection vulnerabilities.
- **C. Regression tests scored against a stable reference set of known-good behavior.** ✅
- D. Smoke tests that verify core paths are reachable after each deployment.

**Đáp án đúng: C**

---

## Câu 254 (ID 117401) - _Chọn 1_

You are designing a feedback session for a deployment in flight. Which structure best supports productive stakeholder feedback?

- A. Hold an open-ended meeting with no pre-distributed agenda or artifacts, and rely on participants' memory to carry decisions and follow-up owners forward.
- **B. Define a focused agenda, share the artifacts in advance, capture decisions and follow-ups in writing, and confirm action owners and dates.** ✅
- C. Distribute artifacts at the session start rather than in advance, so stakeholders review materials in real time without preparation before the discussion begins.
- D. End the session without recording decisions, follow-up items, action owners, or dates, relying on participant memory to carry the session's outcomes forward.

**Đáp án đúng: B**

---

## Câu 255 (ID 117288) - _Chọn 1_

You are the reliability architect at Calderbrook Retail, where a Claude agent can call a create_refund tool after reviewing a returned order. During a network incident, several tool calls timed out after the refund service had processed them, and the agent retried the same refund, issuing duplicate refunds to customers. Read-only order lookups retried safely, but refund creation has a financial side effect. Which control best prevents duplicate effects while still allowing recovery from timeouts?

- A. Disable all retries for every tool, including read-only lookups, and require a human to restart the entire agent session after any timeout.
- **B. Attach a stable idempotency key derived from the order and refund reason, store the first result server-side, and return that result on retries.** ✅
- C. Ask the model to remember which refunds it attempted and instruct it in the prompt never to call create_refund twice for the same order.
- D. Retry the refund call immediately several times in parallel so at least one attempt completes before the customer notices the delay.

**Đáp án đúng: B**

---

## Câu 256 (ID 117317) - _Chọn nhiều - chọn 2_

A Claude-based research assistant begins producing responses that confidently contradict its retrieved source documents despite no change to the retrieval pipeline.

Which two diagnostic actions most directly identify the root cause of this behavior? (Select two.)

- **A. Isolate whether the failure reproduces on the previous model version to test for model mismatch.** ✅
- **B. Inspect system-prompt grounding instructions to determine whether citation constraints remain intact.** ✅
- C. Switch the retrieval index to a denser embedding model to improve chunk relevance scores.
- D. Increase the context window size to allow more retrieved chunks per query.
- E. Reduce the temperature setting to lower response variance across all query types.

**Đáp án đúng: A, B**

---

## Câu 257 (ID 3553) - _Chọn 1_

A home insurer updates the prompt template its Claude assistant uses to summarise water-damage claims for adjusters. After the change, several claim summaries that previously matched the approved format and tone now omit key facts or add unsupported detail. Which test type is specifically designed to catch this kind of failure?

- A. Integration tests that check the full claims pipeline, from document intake through to the adjuster dashboard display.
- B. Adversarial tests that probe the assistant with malicious claim text to expose safety or prompt injection weaknesses.
- **C. Regression tests that rescore the assistant against a stable reference set of previously approved claim summaries.** ✅
- D. Smoke tests that confirm the main claim-summary screens and services respond after each production deployment.

**Đáp án đúng: C**

---

## Câu 258 (ID 117370) - _Chọn nhiều - chọn 2_

A loan pre-qualification assistant shows 94 percent approval recommendations that match the human underwriter decision. The fairness team has reviewed approval rate parity across protected groups and reported no significant difference. A board member has asked whether this evidence is sufficient to declare the assistant fair.

Which two Discernment-competency findings should you report? (Select two.)

- **A. Approval rate parity does not by itself assess error rate parity across protected groups.** ✅
- **B. Match with human underwriters does not establish freedom from underwriter-introduced bias.** ✅
- C. The fairness team's review process likely missed at least some of the protected groups studied.
- D. A larger sample is needed before any meaningful fairness claim can be made about the model.
- E. The 94 percent match rate is sufficient evidence of fairness for the assistant's decisions.

**Đáp án đúng: A, B**

---

## Câu 259 (ID 117344) - _Chọn 1_

A Claude architect observes that after a recent model-version upgrade, grounded responses began including claims not supported by the retrieved source documents.

Which mitigation is most directly targeted at this failure mode?

- A. tightening the retrieval configuration so fewer, higher-relevance passages are returned for each incoming user query
- **B. constraining responses to source-supported content combined with required citations and a verification step** ✅
- C. treating retrieved passages as untrusted input and screening them with classifiers before they enter the prompt context
- D. scoring each new model version against a stable adversarial evaluation set before promoting it to production

**Đáp án đúng: B**

---

## Câu 260 (ID 117422) - _Chọn 1_

You are identifying signals that a deployment should re-enter design rather than continue iterating in place. Which signal most directly indicates the need for a new design cycle?

- A. A minor copy edit is requested in a customer-facing string within the existing UI.
- B. A dashboard alert threshold needs a small numerical adjustment to reduce false-positive noise.
- C. A runbook step requires a clarification edit to improve on-call guidance accuracy.
- **D. The system's current architecture cannot meet the new requirements without changes to component responsibilities or core contracts.** ✅

**Đáp án đúng: D**

---

## Câu 261 (ID 3490) - _Chọn nhiều - chọn 2_

At Juniper Trust, a 180-person wealth management firm, a Claude-based pipeline reads client statements, classifies transactions, and drafts summaries that advisers review. You are designing a test strategy for the pipeline, which handles sensitive financial data. Which two test types should be prioritized to cover both safety-under-attack and cross-component correctness? (Select two.)

- A. Regression tests run against a stable reference set of previously known good outputs.
- **B. Adversarial tests use prompt-injection and malformed-input cases.** ✅
- C. Unit tests target only the rendering logic of individual prompt templates.
- **D. Integration tests verify end-to-end pipeline behavior across all components.** ✅
- E. Smoke tests check the core paths after each deployment.

**Đáp án đúng: B, D**

---

## Câu 262 (ID 117309) - _Chọn 1_

A customer support team has proposed delegating customer refund decisions to a Claude-driven workflow with no human review for less expensive refunds. The team's reasoning is that small refunds are low-risk and human review would erase the efficiency gain.

Which Delegation-competency principle should guide your response?

- A. Delegation scope should be set primarily by maximizing efficiency gains across the workflow.
- B. Delegation should be avoided in most cases wherever financial transactions occur in the workflow.
- C. Delegation scope should include human review on every decision the workflow produces, regardless of transaction size.
- **D. Delegation should generally include human review on decisions the workflow produces, independent of how small the transaction is.** ✅

**Đáp án đúng: D**

---

## Câu 263 (ID 117302) - _Chọn 1_

You are the lead platform engineer at Beacon Insurance Group, where a Claude agent drafts claim summaries on 'claude-opus-4-5-20251101'. Anthropic deprecated that model on November 23, 2026, with retirement on January 22, 2027, and recommends 'claude-opus-5-5' as the replacement. In early December, your regression run on the candidate shows the same factual accuracy and no safety failures, but summaries are consistently longer and more detailed, so several automated checks that expect the old concise length and wording now fail. Human reviewers judge the longer summaries acceptable and clearer for adjusters. What should you do?

- A. Keep production pinned to 'claude-opus-4-5-20251101' and postpone any migration work until after January 22, 2027.
- B. Defer the migration until after retirement and switch to 'claude-opus-5-5' only after production requests start failing.
- **C. Update the evaluation baselines and thresholds to reflect the acceptable longer summaries, then complete the migration to 'claude-opus-5-5' before January 22, 2027.** ✅
- D. Rewrite the prompts to force 'claude-opus-5-5' to reproduce the old model's exact wording and length on every claim summary.

**Đáp án đúng: C**

---

## Câu 264 (ID 3569) - _Chọn 1_

At Northgate Manufacturing, a 260-person industrial firm, the platform team is onboarding engineers to Claude Code and documenting how conflicting settings are resolved. Several settings files and command-line flags could set the same value. Which precedence ordering, from highest to lowest, is correct?

- A. Local project settings > managed settings > user settings > command-line flags > shared project settings
- B. Shared project settings > user settings > managed settings > local project settings > command-line flags
- **C. Managed settings > command-line flags > local project settings > shared project settings > user settings** ✅
- D. User settings > shared project settings > local project settings > command-line flags > managed settings

**Đáp án đúng: C**

---

## Câu 265 (ID 3521) - _Chọn nhiều - chọn 2_

At Aldergrove Consulting, a 220-person advisory firm, a client-briefing assistant has produced briefings for six months. A partner has flagged one briefing that contained an invented source reference, and the product team asks whether the incident needs architectural action or is an isolated case. Which two Diligence-competency actions should you take? (Select two.)

- A. Lower the sampling temperature across the whole pipeline in response to the incident.
- B. Disable the briefing assistant for every client at once without any prior diagnostic analysis.
- **C. Audit a random sample of recent briefings to estimate how often invented references occur.** ✅
- **D. Check whether any step in the current pipeline verifies references against the source documents.** ✅
- E. Tell clients that the assistant does not invent references as a matter of design.

**Đáp án đúng: C, D**

---

## Câu 266 (ID 117424) - _Chọn nhiều - chọn 2_

You are compiling team-setup practices for a Claude Code rollout across an engineering organization. Which two practices belong on the list? (Select two.)

- **A. Use project scope for team-shared Model Context Protocol (MCP) servers and permission rules under version control.** ✅
- **B. Apply managed configuration centrally for security-critical settings that must not be overridden by individual engineers.** ✅
- C. Use local scope for security-critical permission rules so each engineer can adapt them to ongoing work.
- D. Use user scope for team-shared MCP servers so every engineer on the team has consistent access.
- E. Use project scope for personal editor preferences so the preferences apply consistently within the project.

**Đáp án đúng: A, B**

---

## Câu 267 (ID 117289) - _Chọn 1_

You are the AI product lead at Brightpath Support Services, where a Claude-based system assigns each incoming customer ticket to a specialist queue and sets its priority. Support agents can correct the assignment before work begins, and downstream resolution time also depends on staffing, parts availability, and customer response speed. A prompt change is proposed to reduce service-level breaches caused by urgent tickets being routed to the wrong queue. Which evaluation is the most valid release gate for this prompt change?

- **A. Replay a representative sample of tickets exactly as originally received, compare the queue and priority decisions with adjudicated labels, and gate release on urgent-ticket recall and routing accuracy across major ticket categories.** ✅
- B. Run the new prompt for two weeks and compare average end-to-end resolution time with the previous two weeks, releasing it permanently if the average improves by at least five percent.
- C. Ask senior agents to rate the clarity and tone of the routing explanations on a curated set of clear, well-written tickets, and release the prompt if the average rating improves.
- D. Evaluate the prompt only on tickets that agents previously corrected, and release it if it agrees with the agents' final assignments on most of those difficult cases.

**Đáp án đúng: A**

---

## Câu 268 (ID 3462) - _Chọn 1_

At Halcyon Freight Logistics, a dispatch assistant can call 48 internal tools spanning routing, warehouse stock, billing and driver scheduling. Loading every tool description on each request inflates token use and slows the first reply. Which design pattern best addresses this issue without sacrificing capability breadth?

- **A. Expose a small curated starter set and load further tools only when the current task calls for them.** ✅
- B. Move to a larger context limit so all 48 tool descriptions fit in one request without hitting the ceiling.
- C. Sort the 48 tools into four fixed groups and load a single group per request using a preset task-to-group map.
- D. Run a separate model call to shrink all 48 tool descriptions into a short index and attach that index to every user turn for tool choice.

**Đáp án đúng: A**

---

## Câu 269 (ID 3481) - _Chọn nhiều - chọn 2_

A shipping insurer wants to compare two prompts for drafting claims summaries and plans to assign incoming claims randomly to one prompt or the other. The team is writing the experiment plan before any live traffic is routed. Which two steps must be completed BEFORE running the experiment with random assignment? (Select two.)

- **A. State the hypothesis being tested and name the primary metric that will decide the comparison.** ✅
- B. Check results each morning during the run and end the test the first time one prompt moves ahead.
- **C. Set the smallest effect worth detecting and calculate the sample size needed for adequate power.** ✅
- D. Write up the final recommendation, the trade-offs accepted, and the alternatives that were considered.
- E. Choose whether the candidate prompt will be promoted, rejected, or revised for another round.

**Đáp án đúng: A, C**

---

## Câu 270 (ID 117264) - _Chọn 1_

Elena is the platform lead at Cascade Financial, a 420-person payments company that runs its workloads on Azure and pays for Claude usage through the Azure Marketplace. Her team must deploy Claude in Microsoft Foundry under a US Data Zone Standard deployment type to meet a customer commitment, and the workload uses a Sonnet model that is available in the Azure-hosted option. She must choose a hosting option that satisfies the deployment-type requirement without changing the billing arrangement. Which hosting choice should she make?

- A. Use the Anthropic-hosted option with a Global Standard deployment to keep access to every model available on Foundry.
- B. Use the Azure-hosted option with a Global Standard deployment and rely on Azure Marketplace billing to meet the data-zone requirement.
- C. Split the workload between the two hosting options and send US data-zone traffic to the Anthropic-hosted deployment when a model is unavailable on Azure.
- **D. Use the Azure-hosted option with a US Data Zone Standard deployment, using a Sonnet model that is supported in that option.** ✅

**Đáp án đúng: D**

---

## Câu 271 (ID 117334) - _Chọn 1_

You are distinguishing functional from non-functional requirements during discovery.

Which item is a non-functional requirement?

- **A. The system must respond at p95 latency under 800 milliseconds at the expected request volume.** ✅
- B. The system must classify inbound tickets into a defined set of categories and route each to the owning team.
- C. The system must extract a defined set of specific fields from invoice attachments and populate a downstream data record.
- D. The system must produce a draft response that a human reviewer can edit before sending.

**Đáp án đúng: A**

---

## Câu 272 (ID 3562) - _Chọn nhiều - chọn 2_

You support Harborline Logistics, a freight operator whose 85 developers use Claude Code every day across dispatch, billing and driver applications. Intermittent failures have started appearing in different teams, and you need a small diagnostic toolkit that helps engineers isolate the cause quickly. Which two diagnostic actions belong in the toolkit? (Select two.)

- A. Raise the model sampling temperature so that flaky failures appear more often and can be studied during diagnosis.
- B. Open a vendor support ticket first, before reproducing the fault locally or gathering any logs or evidence.
- **C. Build a small reproduction case that isolates one variable at a time so the trigger can be identified cleanly.** ✅
- D. Revert every workstation to the previous Claude Code release at once to test whether the fault follows the version.
- **E. List the configured MCP servers and check each server status to spot failed or unreachable connections.** ✅

**Đáp án đúng: C, E**

---

## Câu 273 (ID 3471) - _Chọn 1_

Aldermore Bank runs an internal policy Q and A assistant for its lending compliance team. Configuration X trims the number of retrieved passages and serves requests with a smaller model, cutting p95 latency by 41 percent while the accuracy benchmark falls by 3 points. Configuration Y keeps the retrieval depth and the larger model, leaving p95 latency unchanged and accuracy unchanged. The team has stated that accuracy comes first and latency comes second. Which configuration is the better recommendation?

- A. Choose Configuration X, because faster responses should always outrank accuracy, regardless of what this team said it values most.
- **B. Choose Configuration Y, because the team ranked accuracy ahead of latency, and Configuration X measurably lowers accuracy.** ✅
- C. Choose Configuration X, because a 41 percent latency gain automatically outweighs a 3 point accuracy loss in every regulated deployment.
- D. Choose Configuration X, because a 3 point accuracy dip is only normal benchmark noise and should not count as a real regression here.

**Đáp án đúng: B**

---

## Câu 274 (ID 117312) - _Chọn 1_

You are a solution architect designing a Claude-based assistant with access to 60 internal tools across multiple business domains. Loading every tool definition on every request increases token usage and time to first response.

Which design pattern best addresses this issue without sacrificing capability breadth?

- **A. Apply progressive tool discovery so a curated initial subset is exposed and additional tools are loaded on demand based on the task.** ✅
- B. Increase the maximum context length so all 60 tool definitions fit within a single request without exceeding the limit.
- C. Group the 60 tools into five fixed categories and load one category per request based on a static mapping of task type to category.
- D. Use a separate model call to condense all 60 tool definitions into a compact index that is prepended to each user turn for tool selection.

**Đáp án đúng: A**

---

## Câu 275 (ID 117333) - _Chọn 1_

You are integrating AI-assisted tooling into the teams documentation workflow. The team wants generated documentation that stays grounded in the actual code.

Which integration approach best fits this requirement?

- A. Configure subagents that read the relevant code files and draft documentation, then have a single reviewer skim only the summary section before publication.
- B. Configure subagents that read a small sample of the repository's files and generate documentation for the whole codebase from that sample, then route it through review.
- C. Configure subagents that read the relevant code files and generate documentation, then publish it directly to the team's shared documentation site.
- **D. Configure subagents that read the relevant code files via filesystem and code-search tools, generate the documentation, and emit changes through the teams normal review workflow.** ✅

**Đáp án đúng: D**

---

## Câu 276 (ID 3478) - _Chọn 1_

At Cascade Health Network, a 480-bed regional hospital group, clinicians want to use Claude to summarize referral notes that contain protected health information. You are preparing a HIPAA-eligible deployment for the network. Which configuration supports HIPAA compliance using Anthropic-offered tools?

- A. Claude Pro with no signed Business Associate Agreement, on the assumption that a paid consumer subscription meets HIPAA requirements on its own
- **B. Claude Enterprise with a signed Business Associate Agreement, Zero Data Retention enabled, and audit logging configured for compliance tracking** ✅
- C. An ad-hoc personal Claude account used by individual clinicians for protected health information tasks, with no Business Associate Agreement, no Zero Data Retention, and no audit logging configured
- D. Claude Team with a signed Business Associate Agreement but Zero Data Retention left disabled and audit logging not yet configured for the deployment

**Đáp án đúng: B**

---

## Câu 277 (ID 117363) - _Chọn nhiều - chọn 2_

A managed agent deployment for claims triage has grown from 6 tools to 34 tools over 18 months as product teams added capabilities. Triage accuracy has declined from 91 percent to 78 percent, and average tool selection latency has increased by 2.3 seconds. A junior engineer has proposed adding a tool router agent in front of the current agent to filter the tool list per request.

Which two findings should you present to justify capability decomposition before adding the router? (Select two.)

- A. The router pattern is well-documented across publicly available agent literature.
- B. The proposed router introduces an additional model call on every incoming request.
- **C. The 34 tools serve four distinct claim workflow domains within the triage scope.** ✅
- D. Several tools have not been invoked across the most recent 90 days of traffic.
- **E. Tool descriptions overlap across multiple claim categories within the agent's tool set.** ✅

**Đáp án đúng: C, E**

---

## Câu 278 (ID 3502) - _Chọn 1_

At Cascade Retail Group, you are reviewing Claude Code permission rules for a rollout to 240 developers working across 18 store systems. The draft rules give every developer unrestricted Bash access in every project, including commands that can delete data, alter credentials and reach production systems. Which response is most appropriate?

- **A. Replace the blanket Bash grant with narrow patterns covering only the build, test and deployment commands each workflow needs, plus explicit deny rules for deleting data, changing credentials and reaching production.** ✅
- B. Replace the blanket Bash grant with narrow patterns, but copy the identical command set to every project even when a project never uses some commands or needs different ones.
- C. Approve the rules unchanged and leave Bash scoping for individual teams to tighten whenever they get around to it.
- D. Allow-list only the commands the workflows need and rely on the fact that anything not listed is implicitly blocked, without writing any explicit deny rules.

**Đáp án đúng: A**

---

## Câu 279 (ID 3459) - _Chọn 1_

BrightFork Meals, a subscription meal-kit company, wants a Claude workflow to approve customer compensation credits under 25 dollars with no person checking them. The support lead argues that each credit is small, so mistakes would be minor, and adding review would remove most of the time saved. Which delegation principle should guide your response?

- A. Set how much work the agent handles mainly by chasing the largest time savings across the whole process.
- B. Avoid handing work to the agent in most cases whenever money changes hands anywhere in the process.
- C. Keep a person checking every single decision the agent makes, without exception and no matter how small the amount.
- **D. Generally keep a person reviewing the decisions the agent produces, even when each individual amount involved is small.** ✅

**Đáp án đúng: D**

---

## Câu 280 (ID 117332) - _Chọn 1_

You are operating an interactive assistant whose dominant performance constraint is per-turn latency. Quality on routine turns is already acceptable.

Which configuration adjustment most directly improves latency without disproportionately damaging quality?

- A. Precompute and cache retrieval embeddings offline, keeping retrieval depth and model tier unchanged.
- B. Cache the full corpus in memory ahead of each request.
- **C. Reduce retrieval depth to the top-k passages that historically cover the answer, and cache stable system-prompt content.** ✅
- D. Switch to a smaller model for every turn in place of prompt caching.

**Đáp án đúng: C**

---

## Câu 281 (ID 3542) - _Chọn 1_

At Aldergate Health Plan, a member-services assistant must answer benefits questions for 3,200 staff and members using only the approved 850-page policy handbook. Leaders want fast replies, predictable cost and an audit trail for every answer. Which pattern is the best fit?

- **A. Use retrieval over the indexed handbook, fetch the relevant passages for each question, and show a citation with each answer.** ✅
- B. Run a planner, a researcher and a writer agent for every single question, even simple ones.
- C. Let an open agent loop browse the public web for the latest benefits information, without limiting it to the approved handbook.
- D. Paste the whole 850-page handbook into the prompt for every question.

**Đáp án đúng: A**

---

## Câu 282 (ID 3463) - _Yes/No từng mệnh đề_

You are a solution architect reviewing candidate uses for a Claude-based programme at a regional insurer. For each scenario, select yes if Claude is appropriate as the primary solution at the architectural level. Otherwise, select no.

Lựa chọn: Yes / No

| # | Mệnh đề | Đáp án đúng |
|---|---|---|
| A | Preparing first-draft summaries of warehouse safety incident records for supervisor review | ✅ **Yes** |
| B | Scoring card payments for fraud in under 40 milliseconds on a live transaction stream | ✅ **No** |
| C | Reviewing lengthy supplier agreements to extract key clauses and flag unusual terms | ✅ **Yes** |
| D | Replacing a dedicated search index for semantic lookup across three million archived manuals | ✅ **No** |

---

## Câu 283 (ID 3499) - _Chọn nhiều - chọn 2_

At Northgate Mutual Insurance, the compliance team has written a claims-disclosure procedure that must be applied in exactly the same way by underwriting, claims handling and broker support. Regulators update the procedure five to seven times a year. You are designing how the procedure will be packaged for use by Claude across all three teams. Which two design decisions should you include? (Select two.)

- A. Ask each team to rewrite the procedure for its own local context.
- B. Put the procedure in a shared search collection that all three teams can retrieve from.
- C. Copy the procedure text into each team's system prompt when that team is set up.
- **D. Have all three team integrations call the same Claude Skill directly.** ✅
- **E. Package the procedure as a Claude Skill owned by the compliance team.** ✅

**Đáp án đúng: D, E**

---

## Câu 284 (ID 3575) - _Chọn nhiều - chọn 2_

At Meadowfield Health, a clinic network with 90 care coordinators, you are bringing Claude Code into the workflow that drafts referral letters and updates patient records. You must finish the design and setup work before testing the combined workflow with a small pilot group. Which two steps must be completed BEFORE piloting the integrated workflow? (Select two.)

- A. Write the full guide for the combined workflow, including handoff criteria, permission limits, and on-call runbooks.
- **B. Identify the steps where AI-assisted tooling adds value and the steps where a person must keep final authority.** ✅
- C. Negotiate the change with every affected team and collect formal sign-off from each team manager.
- D. Revise the combined workflow using what the pilot group learns, before rolling it out more widely.
- **E. Set up the project-scope MCP servers, permissions, subagents, and persistent project context.** ✅

**Đáp án đúng: B, E**

---

## Câu 285 (ID 117395) - _Chọn 1_

You are transitioning a Claude-based deployment from design into implementation. Which handoff package most directly supports a clean transition?

- A. The most recent set of design presentation slides without component-level diagrams, interface contracts, an evaluation framework with a reference set, runbooks, or a known-limitations register.
- B. A verbal walkthrough conducted on the day of handoff with no written architecture overview, ADRs, component contracts, evaluation framework, runbooks, playbook, or known limitations.
- **C. Architecture overview, ADRs, component contracts, evaluation framework with reference set, runbooks, on-call playbook, and known limitations.** ✅
- D. Source code alone with no integrating architecture overview, ADRs, component contracts, evaluation framework, runbooks, on-call playbook, or known-limitations register to support the delivery team.

**Đáp án đúng: C**

---

## Câu 286 (ID 3473) - _Chọn nhiều - chọn 2_

Northgate Energy is documenting handover practices that should continue across the whole rollout of its field-operations assistant, from pilot to steady operation. The team wants practices that carry useful work forward, not one-off records or notices. Which two practices belong on the list? (Select two.)

- A. Store a copy of every deliverable from each phase in long-term archive so the record of work is preserved.
- **B. Record lessons at the close of each phase and feed them directly into planning for the following phase.** ✅
- C. Freeze early decisions so later phases cannot reopen them.
- **D. Reuse the same evaluation framework and reference cases across iterations instead of rebuilding them each time.** ✅
- E. Keep a list of stakeholders and send them a notice whenever the work moves to a new phase.

**Đáp án đúng: B, D**

---

## Câu 287 (ID 117392) - _Chọn 1_

You are selecting a pattern for a compliance Q&A assistant that must answer policy questions with citations to the authoritative internal source set. Latency, cost, and audit predictability are prioritized. Which pattern is the best fit?

- **A. Augmented LLM with retrieval-augmented generation over the indexed authoritative corpus and citation rendering on each answer.** ✅
- B. Multi-agent orchestration with a planner, researcher, and writer agent for every query.
- C. A pure agent loop with open web-browsing tools to surface the most current policy information, without constraining retrieval to the authoritative internal corpus.
- D. A static prompt with the entire policy corpus concatenated into every request.

**Đáp án đúng: A**

---

## Câu 288 (ID 117335) - _Chọn 1_

You are selecting the documentation set that should accompany a Claude-based deployment at handoff.

Which set is most complete?

- A. user-facing release notes, a marketing one-pager describing the deployment, and a customer FAQ
- **B. architecture overview, ADRs, component-level diagrams, runbooks for common operations, on-call playbook, and a list of known limitations** ✅
- C. the original design proposal, its review comments, meeting notes from design sessions, and the approved requirements document
- D. a project retrospective document, a lessons-learned summary, and a list of contributors

**Đáp án đúng: B**

