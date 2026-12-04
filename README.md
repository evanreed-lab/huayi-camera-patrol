# Huayi Camera Patrol

An Agent Skill for authorized Huayi Xinqiao store inspections in 慧眼智巡. The operating reference is the Chinese inspection guide. Follow the current project guide and any explicit rules for the batch.

## Install and run

Copy the entire `huayi-camera-patrol` folder to `.agents/skills/` in your Codex project, so the entry point is `.agents/skills/huayi-camera-patrol/SKILL.md`. In a compatible host, install the directory as an Agent Skill. Attach the current store table and specify which stores to check.

> `$huayi-camera-patrol` 请按附件检查序号 291–294，输出一份合并巡查报告，在同一批次目录保存有效截图和巡查进度。

The host must be able to control an authorized browser session, read historical footage, and save image files. Use your own authorized 慧眼智巡 session. For hosts without Skill support, send the [operating reference](references/patrol-workflow.txt) with the current store table and scope.

## Files

- [`SKILL.md`](SKILL.md) is the skill entry point.
- [`references/patrol-workflow.txt`](references/patrol-workflow.txt) defines the fixed UI path, observable criteria, sampling intervals, evidence capture, and delivery format.
- [`references/uniform/`](references/uniform/) contains front and back images of the two current approved uniform tops.

Capture the playback player in the browser so the footage, platform date and time, timeline, and store or device identifier are visible together. Keep the report, 「巡查进度.md」, and the 「检查图片」 subdirectory together in one new local batch directory under the project's `outputs/`. Archive accepted captures and the daily unavailability screenshots required by Check 8.
