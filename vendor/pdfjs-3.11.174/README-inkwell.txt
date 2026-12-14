PDF.js 3.11.174 (Mozilla, Apache-2.0 — see LICENSE), from the official npm package pdfjs-dist@3.11.174
(tarball verified against the npm registry's sha512 integrity hash).

Why version 3: newer versions only load as ES modules, which browsers block on pages opened as a local file.

One local change, in pdf.min.js: shading PDF.js can't decode is drawn as transparent instead of
"hotpink" (its debug placeholder), so an unusual page background shows as plain paper.

Inkwell loads it with isEvalSupported:false, which closes CVE-2024-4367 in this version.
