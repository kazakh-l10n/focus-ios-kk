# Focus for iOS Kazakh translation review

## Compare and translate

- Edit Kazakh resources in `translation/` in place. Read the embedded English `<source>` and `<note>` for each entry. Use the matching relative path and `<file original="...">` and `<trans-unit id="...">` keys to compare against the previous Git version.
- Review all entries across the requested scope, including entries untouched by the latest sync. Parse XLIFF files with Python's `xml.etree.ElementTree`. When checking for keys absent from the Pontoon export, fetch the upstream English reference with `python download.py --source-only --refresh` and compare the same paths and keys. The reference in `source/` is a local, ignored download.
- Translate source-only or untranslated entries (missing or empty `<target>`) into Kazakh. Keep the XLIFF structure, attributes, `<note>` elements, and English source order intact. If the entire Kazakh file is absent, check whether the path belongs to the Pontoon catalog and whether the download succeeded before creating the localized file. Flag any catalog mismatch or obsolete resource for review.
- For an existing `<trans-unit>`, review changes in English `<source>` meaning before updating `<target>`. When a sync reverts a reviewed translation, compare the previous wording with the current English entry before restoring it. Leave unrelated translations intact.
- Work in batches of 50 entries, ordered by file `original` path and then English source order. Count each `<trans-unit>` once.

## Style and verification

- Follow `../translate/data/locales/kk/rules.md` and `../translate/data/locales/kk/glossary.po`. Use «Интернет» for “Internet”, «веб» for the Web, «мәселелерді шешу» for general troubleshooting, «адрес» for “address”, «курсор» for “cursor”, and «қол жеткізу» for the verb “access”. Use «өшіру» for “remove” and «сөндіру» for “disable”.
- Preserve IDs, XML namespaces and escaping, iOS/Swift placeholders (such as `%@`, `%d`, `%1$@`), and significant line breaks. Keep UTF-8 and LF line endings.
- Parse the edited XLIFF files with `xml.etree.ElementTree` to verify well-formed XML. Check for duplicate `(file original, trans-unit id)` keys, verify `<source>` and `<target>` placeholders match, and run `git diff --check -- translation/`. Report any remaining missing entries and the last entry reviewed when work is incomplete.
