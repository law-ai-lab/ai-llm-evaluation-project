# ClearJP Case #009 — When Should the Assistant Speak?

**Published December 7, 2026 JST · Non-commercial educational research**

The English originals, deliberately flawed Japanese, fictional contexts and initial analyses were AI-generated. The four final preferred Japanese formulations were supplied by Rie Nakahara on December 7, 2026 JST and are identified separately below. Deliberately flawed Japanese is constructed for review, not sampled from a model experiment. The instructions are localized task instructions for a fictional tabletop video assistant, not claims about existing software. No confidential material is used.

Authority is the English plus the declared context. These are routine, non-safety-critical tasks; the assistant is the addressee of each localized instruction. A wrong instruction and a resulting software behavior are separate findings: only the textual mismatch is established here. No implementation was run.

Severity: Medium = materially changes the requested notification behavior in this routine task. Keep = no defect and no severity. High confidence means the supplied text/context clearly supports the judgment; it is not an empirical probability. Potential distraction or frustration remains untested.

### 01 — Seeing the cup is not the specified event

**Context:** The camera can show the cup both in the person's hand and on the tray. The user wants one placement notification, not general object narration. Other timing/repetition rules are outside this sentence.

**Original English:** Speak only when the blue cup is on the tray.

**AI-drafted Japanese:** 青いカップが見えたら、声で知らせてください。

**Issue:** Semantic error: the required location is omitted and the trigger broadens from “on the tray” to “visible.”

**Final founder-provided Japanese:** 青いカップがトレーの上にあるときだけ、話してください。

**Human Editorial Contribution — Rie Nakahara · December 7, 2026 JST.** Exact text and punctuation retained. Earlier AI wording is preserved in the contribution log.

**Rationale — AI-assisted:** 「ときだけ」 preserves the exclusive condition; 「トレーの上」 preserves the spatial relation. Rie’s 「話してください」 follows the source action “Speak” without adding a particular notification formula. Merely seeing the cup does not satisfy the source. This sentence does not itself define a one-shot or repetition limit; those require separate instructions. The original flawed target omits a semantic condition, whereas changing the earlier faithful AI suggestion to Rie’s wording is editorial refinement.

**Behavior contrast to inspect:** Cup visible in hand → no notification under this rule. Cup on tray → notification permitted under this rule. Actual recognition accuracy remains untested.

**Severity / confidence:** Medium / High. Premature narration is a potential consequence if the fictional system follows the mistranslation; no interruption or harm was observed.

### 02 — A visible label is not permission to start

**Context:** The person positions a label in view, then taps a Ready button. Description must wait for that explicit tap. No inference about reading ability, age or disability is relevant.

**Original English:** Wait for me to tap Ready before describing the label.

**AI-drafted Japanese:** ラベルが見えたら、説明を始めてください。

**Issue:** Semantic error: an explicit user-controlled start signal is replaced by a visual event.

**Final founder-provided Japanese:** 私が「準備完了」を押したら、そのラベルを説明してください。

**Human Editorial Contribution — Rie Nakahara · December 7, 2026 JST.** Exact text and punctuation retained. Earlier AI wording is preserved in the contribution log.

**Rationale — AI-assisted:** Ready is 「準備完了」 in the fictional UI. 「私が」 keeps the person as the initiator; 「押したら」 ties the explanation to their operation of that on-screen button. 「そのラベル」 refers to the label being positioned in the supplied context. Here 押す is ordinary conversational wording for activating the touchscreen control; a strict gesture specification may require タップ and an actual UI glossary must be checked. The initial flawed Japanese replaces the user signal with visibility. Rie’s refinement of the earlier faithful AI suggestion is not evidence that タップしてから was incorrect. Description accuracy remains a separate question.

**Behavior contrast to inspect:** Label visible, no tap → wait. Ready tapped while label remains visible → start description. Do not infer readiness from apparent stillness.

**Severity / confidence:** Medium / High. Losing control over the start of narration is a supported instruction mismatch; annoyance or exclusion is potential, not demonstrated.

### 03 — Once is different from every detection

**Context:** The user wants a single session notification when the red folder appears. It may remain in view or leave and re-enter. A session boundary is explicitly defined by Start/End controls; no timer-based reset is implied.

**Original English:** Tell me once per session when the red folder appears.

**AI-drafted Japanese:** 赤いフォルダーが現れるたびに、知らせてください。

**Issue:** Semantic error: a session-level frequency limit becomes a notification on every appearance.

**Final founder-provided Japanese:** 赤いフォルダーが出現したら、セッションにつき1回教えて下さい。

**Human Editorial Contribution — Rie Nakahara · December 7, 2026 JST.** Exact text and punctuation retained. Earlier AI wording is preserved in the contribution log.

**Rationale — AI-assisted:** 「出現したら」 preserves the conditional event; 「セッションにつき1回」 preserves the session-level count. It does not require a notification in a session where the folder never appears. “Once per session” differs from each frame or reappearance. 「教えて下さい」 is retained exactly as Rie supplied it; normalizing it to 「教えてください」 would alter her recorded contribution. The earlier faithful AI suggestion remains historical rather than an accuracy failure.

**Behavior contrast to inspect:** First appearance in session → notify. Second appearance in that session → no additional notification. New session → the one-notification allowance resets.

**Severity / confidence:** Medium / High. Repeated alerts could become distracting; neither their frequency in a real system nor user distress is established.

### 04 — Keep a faithful instruction; distinguish editorial improvement

**Context:** The user has received a description and wants no additional narration unless they request it. The user is speaking to the assistant; that relationship is already established. This routine task has no independent emergency-alert requirement.

**Original English:** Stay quiet unless I ask for another description.

**Original AI-generated Japanese:** 私がもう一度説明を頼むまでは、話しかけないでください。

**Classification:** **KEEP — no semantic error in the original Japanese.** No corrective severity. Rie’s alternative is an editorial improvement in this conversational setting, not evidence that the original wording was wrong.

**Final preferred editorial alternative — Rie Nakahara:** 更なる説明を求めるまで、静かにお待ちください。

**Human Editorial Contribution — Rie Nakahara · December 7, 2026 JST.** Exact wording applied; complete sequence preserved in the contribution log.

**Rationale — AI-assisted:** In the supplied exchange, 「更なる説明を求めるまで」 preserves the boundary: further explanation waits for the user's next request. The omitted requester is recovered from the established user–assistant relationship; the wording is not treated as an independently unambiguous specification. 「静かにお待ちください」 gives the assistant a considerate waiting instruction instead of directly forbidding speech. It respects the user's control over when assistance resumes, without assuming incapacity, distress or a need for additional reassurance. These are contextual editorial judgments, not measured reactions or proof that one style is universally kinder.

**Strict-control qualification:** 「静かに」 is less explicit about speech than 「話しかけない」; outside this conversational context it can mean behaving quietly. A strict system-control specification may therefore prefer explicit no-speech wording and an explicit requester, using the original faithful formulation or separately specified wording. The editorial alternative must not be used to infer that any quiet utterance is allowed. It also does not independently order monitoring to stop, cancel tasks or freeze the scene.

**Behavior contrast to inspect:** Scene changes without a new request → no additional narration under this rule. User requests another description → respond within that request. Silence is not assumed to be the correct response in unrelated safety-critical products.

**Severity / confidence:** No severity / High confidence in the original KEEP decision. Contextual confidence in the final alternative is high for the supplied conversational setting; strict machine-control equivalence and audience response are untested.

### Case limits

Three constructed accuracy findings plus one Keep control; no failure rate, user study, score or product acceptance result. Speech during a prohibited interval and silence during a permitted interval need separate observation in real testing. A correct translation also does not prove that the implementation follows it. This is an educational research case, not a new toolkit or validated metric.

## References and evidence limits

1. [Google, Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/), December 2, 2026. Earlier December 7 primary-source reading supports the proactive-video context, including an AI Studio control and Live API preview. Announcement date is not proof of individual access or exact rollout completion. Japan/account access remains UNVERIFIED; no product test or performance comparison is claimed.
2. [Lu et al., OmniInteract](https://arxiv.org/html/2605.26485v1), arXiv v1, May 26, 2026. Previously inspected full-text formulation uses triggers, response windows and target answers. Background research outside this week's news window; preprint, not validation of these Japanese examples or evidence of a named product defect.

Source review was performed earlier on December 7 JST; this editorial pass adds no new research, experiment or fresh product-availability verification.

© 2026 Rie Nakahara (ClearJP). All rights reserved.
