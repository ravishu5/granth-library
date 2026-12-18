# Granth library

A growing library of Indian texts for the Granth Android reader. The [catalog](catalog.json) lists 355 planned volumes. Downloads become available individually as processing finishes.

## Finding a book

Look up its key and release in the catalog. Open [books-v1](https://github.com/ravishu5/granth-library/releases/tag/books-v1) or [books-v2](https://github.com/ravishu5/granth-library/releases/tag/books-v2). Only a volume with a published JSON descriptor is ready.

- `KEY.json` records title, byte count, page count, part lengths and SHA-256 checksums.
- `KEY.pdf.0` is the original PDF or its first part. Concatenate parts in numeric order for larger volumes.
- `KEY.gz` contains gzip-compressed UTF-8 JSON lines. Each line stores a one-based PDF page number, its text and the extraction method.

Granth verifies the files and installs them together for offline reading. Text may come from embedded PDF fonts or automated OCR. Scans, Sanskrit verses, accents, some scripts and complex page layouts can contain recognition errors. Compare quotations against the printed page. Editions retain their original attribution.
