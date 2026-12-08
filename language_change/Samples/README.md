# Language switching samples

Sample EPUB used in focus groups about how assistive technologies (screen readers and read-aloud) handle a change of language.

Each version is provided in two forms (later versions follow the same pattern):

- `language_switching_questions_version_2026-12-07.epub`: the packaged book, ready to open in a reading system.
- `language_switching_questions_version_2026-12-07/`: the same book unpacked, so you can browse and read the markup directly on GitHub.

The two must stay in step. After editing the unpacked folder, rebuild the `.epub` from inside it, with `mimetype` first and uncompressed:

```sh
cd language_switching_questions_version_2026-12-07
rm -f ../language_switching_questions_version_2026-12-07.epub
zip -X -0 ../language_switching_questions_version_2026-12-07.epub mimetype
zip -X -r -9 ../language_switching_questions_version_2026-12-07.epub META-INF EPUB
```
