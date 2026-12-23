# Focus for iOS Kazakh translation review

`translation/` holds the Kazakh resources exported by Pontoon for Focus for iOS (`kk/focus-for-ios`). Each XLIFF export includes English `<source>` text and translator `<note>` elements alongside the Kazakh translations.

## Sync from Pontoon

Run from this directory with Python 3.10 or later. Downloads are public. Install the dependencies for uploads with `python -m pip install -r requirements.txt`.

```powershell
git status --short -- translation/
python download.py --sync
git diff --stat -- translation/
```

Preserve local work before syncing because changed downloads replace local copies. `--sync` fetches every resource listed for Kazakh Focus for iOS. It leaves byte-identical files untouched and reports obsolete files without deleting them. Check for failed downloads before committing the sync as the baseline for the next review.

Pass a resource path to sync just that file. Running `python download.py` without a mode fills in missing Kazakh files.

To check whether Mozilla’s English repository has entries absent from the Pontoon export, run `python download.py --source-only --refresh`. It downloads the current `en-US/` resources into the Git-ignored `source/` directory and leaves local translations in place.

## Review new and changed messages

1. Read the embedded English `<source>` and `<note>` in every `<trans-unit>` under review. Compare the same relative resource path, `<file original="...">` and `<trans-unit id="...">` against the previous Git version. For an optional upstream coverage check, compare those same keys against a fresh English download.
2. Translate each entry whose Kazakh `<target>` is absent or empty. Keep translator notes and source order. Review changes in English meaning and use Git history to check any reviewed wording that the sync replaced. Flag upstream entries absent from the Pontoon export and confirm they belong to the current resource before adding them.
3. Follow the Kazakh style guide, glossary, and batch workflow in [AGENTS.md](AGENTS.md). Check the edited files for valid XML, matching keys, and preserved placeholders. Run `git diff --check -- translation/`.
4. Commit the reviewed Kazakh changes separately from the sync. Use that review commit or the affected resource paths when uploading.

`python download.py --list` shows counts of pending suggestions in Pontoon. Use the Unreviewed filter to review them in the editor. [Pontoon’s Kazakh Focus for iOS editor](https://pontoon.mozilla.org/kk/focus-for-ios/)

## Upload reviewed translations

Run in the terminal where `PONTOON_PAT` is set. Pass one or more resource paths to upload the current working-tree copies. To select files added or modified anywhere under `translation/` since the sync, use `--base` with the sync commit. Add new files to Git so the comparison can see them.

```cmd
python upload.py focus-ios.xliff --dry-run
python upload.py focus-ios.xliff
python upload.py --base BASE_REV --dry-run
python upload.py --base BASE_REV
```

Use `--commit REV` to select translation files added or modified by one commit and upload the versions stored in that commit. Merge commits are compared with their first parent. Include resource paths to upload only those files from the selected commit.

```cmd
python upload.py --commit REV --dry-run
python upload.py --commit REV
```

The script uploads the complete contents of each selected file. Pontoon requires translator rights and either replaces the current approved translation or approves a matching suggestion. This includes entries that changed in Pontoon after the local export. Each response reports updated entries, unchanged entries, and unknown keys. If Pontoon reports an unknown key, check the resource path and key against the current Pontoon resource before retrying.

The script appends one JSON record per upload attempt to `pontoon-upload.jsonl`, including the resource, UTC timestamp, HTTP status, and Pontoon's JSON response when available. For failed uploads or unexpected responses, it also shows and logs up to 4,096 characters of the response body, the content type, and any request IDs it receives. Git ignores the log, and dry runs leave it alone.

If an upload stops, find the failed resource in the terminal output or the log. Reuse the same selection with `--resume-from` to retry that file and continue through the remaining files.

```cmd
python upload.py --base BASE_REV --resume-from focus-ios.xliff
```

[REST API and authentication](https://pontoon.mozilla.org/docs/dev/api/) · [Downloading translations](https://pontoon.mozilla.org/docs/localizer/translate/) · [Mozilla’s Focus for iOS English reference](https://github.com/mozilla-l10n/focusios-l10n)
