---
name: huayi-camera-patrol
description: Run an authorized Huayi Xinqiao store-camera patrol (华益监控巡查) in 慧眼智巡. Use for reviewing historical footage, checking the eight patrol items, or preparing the consolidated patrol report and separate image archive for specified stores.
---

# Huayi Camera Patrol

Read the [patrol workflow](references/patrol-workflow.txt). For a complete patrol, follow the full workflow. For a targeted recheck, use the corresponding rules and evidence requirements. Use the latest scope, dates, and rules specified by the user.

1. Read the current batch's store table by field meaning. Worksheet names, column order, and time formats can vary. Use the user's store names, IDs, sequence numbers, or ranges to select the scope. Ask for the scope if it is missing. If a particular store or time is ambiguous, continue with the entries you can resolve.
2. Use the host's browser tools and the user's authorized, signed-in 慧眼智巡 tab when available. Request any necessary browser, site, playback, or file access through the host before proceeding. Have the user complete any required manual sign-in or verification in the browser.
3. Follow the fixed Chinese UI path. Use the platform playback time as the source of truth, even if the camera watermark differs. Use one actual recording date per store and one playback channel at a time. Follow the recovery steps in the reference when the device reaches its viewing limit. For any potential failure, review the same relevant time or clip on every store channel before finalizing. Reuse peak-hour frames sampled every 10 minutes across checks. Keep peak follow-up and elapsed-time calculations inside one scheduled peak window at a time. For sample, follow-up, and evidence-only captures, take a browser screenshot of the playback player with the platform date and time, timeline, and store or device identifier visible. Keep only valid evidence captures. Use the built-in camera export for detail supplements only.
4. Deliver one editable Markdown report per batch with 「巡查进度.md」 and its 「检查图片」 subdirectory in one new local batch directory, as specified in the reference. Use Beijing time for the report filename and each store's actual recording date in its entry. Update the progress log as each store is completed and reconcile valid sample coverage before delivery. Show evidence images with relative links and verify store, date, platform time, channel, and file linkage. Default to Chinese report text and the exact Chinese labels in the reference unless the user requests another language.
