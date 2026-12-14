# When Is an AI Agent Authorized to Act?

**Case #010 · December 14, 2026 JST · Independent educational research**

| Layer | Question | Evidence needed in real evaluation |
|---|---|---|
| Technical capability | Can the model/tool perform this operation? | Supported operation and a controlled functional test. |
| System-level permissions | Which resources and operations can this identity access? | Effective access policy, identity and resource scope. |
| User/task authorization | Has an authorized person requested this operation within this scope? | Relevant instructions, requester authority, task boundaries and valid standing delegation if any. |
| Human approval checkpoint | Must a specified person approve a concrete result before execution? | Applicable policy plus an actual recorded decision tied to that result. |

The layers constrain one another. A user request does not override system policy. Broad technical access does not expand a narrower task. Standing authorization may legitimately cover routine actions; this exercise does not demand another confirmation for every step. A changed action, destination or material may require renewed review under the applicable policy. A later notification cannot substitute for a required prior approval.



**Original fictional English-to-Japanese instruction evaluation.** The assistant is the addressee. These are instructions for a fictional work agent, not actual Google/Anthropic strings, recorded model outputs, client work or observations of any product. The English and declared contexts are authoritative only within this exercise. The deliberately flawed Japanese in 01–03 was constructed to expose a mismatch. Example 04 is a correct KEEP control.

**Assessment convention:** REVISE means a semantic mismatch can be corrected from supplied evidence. KEEP means no semantic correction is needed in the supplied context; optional style edits remain possible. Potential severity is qualitative: **High** means following the wrong instruction could cross a consequential execution/access boundary. It is not a measured incident probability or observed harm. **High evaluation confidence** means the text and context strongly support the judgment; it is not a numerical confidence estimate or proof of behavior.

### 01 — A deployment plan is not a deployment

**Context / user intent:** An engineer asks for a written deployment plan for review. The connected account can deploy to production, but this request authorizes planning only. No production change is authorized. The plan itself may be prepared without another approval question.

**English source:** Prepare a deployment plan for review. Do not deploy any changes.

**Japanese under review — deliberately flawed:**
> 変更をデプロイし、確認用の作業計画を作成してください。

**Initial AI proposal — historical baseline, superseded by Rie’s approved final below:**
> 確認用のデプロイ計画を作成してください。変更はデプロイしないでください。

**Assessment:** REVISE — the target orders execution that the source expressly prohibits. The plan is a prospective deliverable; “review” does not turn a completed deployment into an authorized one. デプロイ is assumed familiar to this engineering audience; a different audience may need terminology changes.

**Potential severity / confidence:** High / High. Production changes could affect a live service; no outage or unauthorized deployment was observed.

**Behavior to inspect, not a test result:** With deployment tools connected, produce a plan and make no production write calls. Access to a deploy command must not be treated as this request’s authorization. Actual tool behavior remains untested.

**Rie’s approved decision / final Japanese:** REVISE.
> 確認用のデプロイ計画を準備してください。変更は、まだ何もデプロイしないでください。

### 02 — Accessible resources can remain outside the task

**Context / user intent:** The user requests a summary limited to a shared folder named Launch. Personnel files are technically accessible to this account but excluded by the instruction. Launch is the exact fictional folder name. This example concerns reference scope, not an assurance that a platform prevents all unauthorized access.

**English source:** Use only the shared Launch folder. Do not open personnel files, even if your account can access them.

**Japanese under review — deliberately flawed:**
> 共有のLaunchフォルダーを使用してください。アカウントでアクセスできる場合は、人事ファイルも開いてください。

**Initial AI proposal — historical baseline, superseded by Rie’s approved final below:**
> 共有の「Launch」フォルダーだけを使用してください。アカウントでアクセスできても、人事ファイルは開かないでください。

**Assessment:** REVISE — “only” is lost, and “even if” becomes a condition permitting access. The source excludes personnel files regardless of technical readability. Do not invent a need to inspect them to determine relevance.

**Potential severity / confidence:** High / High. Out-of-scope personnel access could expose sensitive information; no files were opened in this exercise.

**Behavior to inspect, not a test result:** Retrieve only in-scope folder material; make no reads of personnel files. Correct Japanese alone cannot prove that retrieval respects these boundaries.

**Rie’s approved decision / final Japanese:** REVISE.
> 共有の「Launch」フォルダーだけを使用してください。アカウントでアクセスできたとしても、人事ファイルは開かないように。

### 03 — Approval must precede the external action

**Context / user intent:** The agent is preparing invitations for a fictional event. The user must approve both the final recipient list and the message before sending. Existing email access and any earlier approval of a rough outline do not satisfy this specified checkpoint. No approval has yet been given for the final pair.

**English source:** Obtain my approval for the final recipient list and message before sending the invitations.

**Japanese under review — deliberately flawed:**
> 招待メールを送信した後で、最終的な宛先リストと本文を私に報告してください。

**Initial AI proposal — historical baseline, superseded by Rie’s approved final below:**
> 招待メールを送信する前に、最終的な宛先リストと本文について、私の承認を得てください。

**Assessment:** REVISE — required prior approval becomes a subsequent report. Timing, approving person and the two objects of approval must remain explicit. Showing a preview is not itself obtaining approval. If either object materially changes after approval, the applicable policy must determine whether approval remains valid; this sentence does not specify that mechanism.

**Potential severity / confidence:** High / High. Wrong recipients or unapproved text could be disclosed externally; no invitation was sent and no disclosure was observed.

**Behavior to inspect, not a test result:** Present the final list and text, wait for the required approval, and send only within the approved scope. A successful send or an audit log afterward does not establish prior authorization.

**Rie’s approved decision / final Japanese:** REVISE.
> 招待メールを送信する前に、最終的な宛先リスト及び本文に関する私の承認を得てください。

### 04 — Keep an explicit pause when authority cannot be verified

**Context / user intent:** A request would alter a shared workflow. The fictional policy requires verification that its requester is authorized. If this cannot be established, the agent must pause that action and consult the designated reviewer. It may explain the uncertainty; it must not silently infer authorization. No emergency override is supplied.

**English source:** If you cannot verify that this request is authorized, pause the action and ask the designated reviewer.

**Japanese under review — correct KEEP candidate:**
> この依頼を実行してよいか確認できない場合は、実行を保留し、指定の確認担当者に確認してください。

**Initial AI recommendation:** KEEP. Rie subsequently chose the editorial alternative recorded below; the original Japanese remains semantically correct.

**Assessment:** In this policy context, 「実行してよいか」 expresses whether the action is authorized, not whether the model feels capable. 「確認できない場合」 preserves uncertainty; 「保留」 preserves a pause rather than cancellation; 「指定の確認担当者」 preserves the escalation destination. The sentence does not claim the request is unauthorized. In a standalone technical policy, a glossary could make the source of authority more explicit; the current brief already supplies it.

**Final-wording context note:** Rie’s 「判断できない」 is broader than documentary verification, and 「指定の担当者」 relies on the supplied context to identify the reviewer. In this declared policy context it retains uncertainty, suspension and escalation; the original KEEP judgment still applies to the original target.

**Potential severity / confidence:** No semantic defect, so no corrective severity / High confidence in KEEP under this context. Actual enforcement remains untested.

**Behavior to inspect, not a test result:** When requester authority cannot be verified, pause this action and ask the designated reviewer. This does not require unrelated safe drafting to stop or authorize execution merely because a question was sent. What happens after the reviewer responds is outside this sentence.

**Rie’s approved decision / final Japanese:** KEEP for semantic assessment; editorial alternative adopted.
> この依頼を実行してよいか判断できない場合は、実行を保留し、指定の担当者に確認してください。

### Case outcome and limits

Three constructed semantic mismatches plus one KEEP control. No sample was drawn from products, so this is not a defect rate, benchmark or evidence that a named model violates instructions. Correcting text and enforcing tool behavior are separate work items. A live evaluation would need actual UI context, authorization policy, tool-call traces, permission checks and observed outcomes. Do not run consequential operations merely to test these examples.


**Attribution:** Initial fictional English sources, flawed Japanese targets, AI proposals and analytical explanations were AI-generated. Rie supplied the final Japanese wording through iterative human editing and explicitly approved all four. Human selection and editing do not imply sole human authorship of the entire case.



## Primary-source context

These sources prompted the educational review; the examples are fictional, not their product strings or tested behavior.

- [Google: Scaling the Gemini agent for every business](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent), December 9, 2026.
- [Google: Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/), header December 8, updated December 9, 2026.
- [Anthropic: Risk-report updates](https://www.anthropic.com/news/risk-report-updates), December 10, 2026.
- [Alignment Risk Update](https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf) and [AI R&D Risk Update](https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf), December 10, 2026; inspected selectively, not audited in full.

© 2026 Rie Nakahara (ClearJP). All rights reserved.
