---
name: verify-before-claiming
description: Use before you say anything is done, fixed, captured, verified or complete. Open the real artifacts and run the proof first; an exit code of 0 or an existing file is not the outcome.
---

# Verify before claiming

"Captured 24 posts" is a hope. "Verified by opening posts.json, sampled posts 3, 11 and 20, all match the page" is a claim. Agents report hopes in the voice of claims, and the human only finds out later. This skill closes that gap.

## Rules

1. **Name the verification step.** Never say done, fixed, verified or complete without saying what you opened or ran, and what you saw.
2. **Open the artifact.** A tool exit of 0, a finished scrape, an existing file or a passing test is not the outcome. Open the file, sample several items, and compare them with the source.
3. **Config is not behaviour.** "The flag is on" or "the key is set" does not prove the feature works. Find the code that reads that setting: grep its callers and count the production call sites (not tests, not the definition). Then test the path end to end.
4. **Check every party.** A live end-to-end test checks every place the feature should reach (the database row, the message the user gets, the log), not only the one you expected.
5. **Negative claims need their search.** "No caller", "not found" and "nothing else uses it" each come with the search command, the paths it covered and its exit code.
6. **Exit codes are explicit.** Run each check as `<command>; echo EXIT=$?`. Compressed or summarised output can show a crash as green; verify on the raw output.

## Report shape

```text
DONE: <what>
Verified by: <command or file opened> -> <what you saw>
Sampled: <items checked> / <total>
Not checked: <what you skipped, and why>
```

If any line is empty, the work is not done yet.
