# indonesia-ocr-queue

Private queue of official scanned documents (Peraturan Daerah of Indonesian provinces, kabupaten and kota, as published as PDFs on each JDIH website) that have no usable text layer. They are kept here, unchanged, for bulk OCR later; nothing here is law text yet.

- `files/<sha256>.pdf`: each document once, by its SHA-256.
- `manifest.jsonl`: one line per document: source URL and host, unit and unit_code, document type, number, year, title, fetch time, the corpus it belongs to once OCR'd (`target_corpus`), and why it is queued (`why_scan`).

Append-only. The texts are official acts (UU 28/2014 Pasal 42: no copyright in peraturan perundang-undangan).
