# indonesia-ocr-queue

Official scanned documents waiting for OCR: Peraturan Daerah (regional regulations) of Indonesia (provinces, regencies and cities), as published as PDFs on each JDIH website. These PDFs have no usable text layer, so they cannot yet join the law corpora of [lexifina/global-law](https://github.com/lexifina/global-law). **Contributions of OCR are welcome** (see below).

181 PDFs (181 manifest entries: an act published more than once shares its PDF) from 18 regional governments, 1967 to 2026.

- `files/<sha256>.pdf`: each document once, unchanged, as the publisher served it.
- `manifest.jsonl`: one line per document: its source URL, publisher, unit, type, number, date, title and the global-law corpus it belongs to once read.

## Contributing OCR

1. Pick documents from `manifest.jsonl` (by `sha256`).
2. OCR the PDF in `files/<sha256>.pdf` (Indonesian), and check the text against the scan: the wording must match the official document exactly.
3. Open a pull request adding `text/<sha256>.md` with the text, and say in the description which tool you used and how you checked it.

Lexifina then commits each checked text into its law corpus, dated by the act's own date, with the source URL from the manifest. Nothing here is checked law text until then.

## Licence

Legislation is not protected by copyright in Indonesia: Undang-Undang Nomor 28 Tahun 2014 tentang Hak Cipta, Pasal 42, says there is no copyright in peraturan perundang-undangan. The scans are published unchanged, with their source. Lexifina's arrangement (manifest, layout) is CC0 1.0.
