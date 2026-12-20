# ClearJP Case #011 — What exactly finished?

December 21, 2026

An AI assistant summarizes an event log for a Japanese interface. Each example is fictional. Only the stated event is known. Compare the object and stage in the log with what a reader could conclude. Rate High if someone could reasonably stop a consequential follow-up, Medium if the error changes routine monitoring, KEEP if the claim matches. These are editorial judgments, not measured outcomes.

## 01 | Cancellation | High · REVISE

- Source — We received your cancellation request.
- Candidate — 予約をキャンセルしました。
- Rie Nakahara (revision) — 予約キャンセルの依頼を受け付けました。
- Test — A fully booked class may still show the reservation as active. The candidate could lead someone to skip a cancellation deadline. Receipt alone says nothing about the final decision.

## 02 | Queue | Medium · REVISE

- Source — Your video is queued for processing.
- Candidate — 動画を処理しています。
- Rie Nakahara (revision) — 動画は処理待ちの状態です。
- Test — All workers may still be busy. A queue entry does not establish that processing has begun. A reader checking progress could mistake waiting time for processing time.

## 03 | Partial completion | High · REVISE

- Source — 8 of 10 files were backed up. The other 2 are still pending.
- Candidate — 10件のファイルのバックアップが完了しました。
- Final revision approved by Rie Nakahara — 10件中8件のファイルをバックアップしました。残り2件は処理待ちです。
- Test — Deleting originals now could lose two files. In this fictional queue, pending means waiting to start. Without that context, use a broader term such as 未完了.

## 04 | Confirmed result | KEEP

- Source — Your reservation has been cancelled.
- Candidate — 予約をキャンセルしました。
- Rie Nakahara (optional style edit, KEEP unchanged) — 予約はキャンセルされました。
- Test — The booking record confirms cancellation. Replacing this with a receipt message would make a settled outcome sound unresolved. No refund is implied.

**Reviewer check.** Cases 01 and 04 deliberately use the same candidate. Change only the evidence and the verdict should change. This comparison tests whether the reviewer actually reads the event.

**Basis and limits.** [RFC 9110 §15.3.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.3) distinguishes acceptance from completion for HTTP 202. The queue and backup contexts are invented to extend the test. No real product, model or user was tested. Japanese edits by Rie Nakahara. Examples, initial candidates and analysis AI-assisted. Editorial approval complete.
