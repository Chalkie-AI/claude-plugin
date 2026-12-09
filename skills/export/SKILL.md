---
name: export
description: "Download saved Chalkie lessons, quizzes, worksheets and booklets as PowerPoint, Word or PDF. PowerPoint and Word downloads can be imported manually into Google Slides and Docs, respectively."
---

# Export a saved teaching resource

Use the saved resource from the conversation, or resolve its name with `search_resources`. Ask which resource only when the target is ambiguous. Do not recreate content to export it. This workflow is for teaching materials, not Live student answers, scores or participant data.

## Choose the file format

| Resource | Requested destination | `export_resource` format |
| --- | --- | --- |
| Lesson or quiz (`resource_type: lesson`) | PowerPoint / PPTX | `powerpoint` |
| Lesson or quiz | Google Slides (manual import) | `powerpoint` |
| Worksheet or booklet (`resource_type: document`) | Word / DOCX | `word` |
| Worksheet or booklet | Google Docs (manual import) | `word` |
| Either resource type | PDF | `pdf` |

Generation and media must finish first. Teacher-notes-only and whole-series exports are not supported. For an incompatible resource/destination pair, explain the supported options instead of silently changing the resource or format.

## Start and follow the export

1. Call `export_resource` with the saved `resource_type`, `resource_id` and format. Keep the returned `export_id`.
2. While status is `processing`, wait at least `retry_after_seconds` before calling `get_export`. Never start another export merely to check progress. Stop checking on completion, failure, any error, or after five minutes. If still processing, retain the ID for a later check. Status entries expire after 24 hours; an expired entry needs a new export.
3. Show a Markdown link using the exact completed `download_url`, labelled with the file format. Wait for a completed result before sharing the link. The tool returns a URL and metadata. If the teacher asks for the file itself, use the host's download capability.

## Manual import into Google Slides or Google Docs

When the teacher asks for Google Slides or Google Docs, follow the export flow above and return the PPTX or DOCX download link. Tell the teacher to download the file, upload it to Google Drive, and open it in Slides or Docs. Share [Google’s Office file guide](https://support.google.com/drive/answer/9406611) if they want to convert it to a native Google file.
