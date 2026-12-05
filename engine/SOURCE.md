# Compiler source

Unmodified runtime files from mp-tikz-wasm 0.5.0, copied from the earlier local prototype. The original seven bundles remain unchanged. LuaLaTeX builds additionally use `luatex`, `opentype`, `lm-fonts`, and `chinese`.

Upstream source, build scripts, patches, and releases: https://github.com/jmckalex/mp-tikz-wasm

The original LICENSE, NOTICE.md, and licenses directory are included. The engine loads these files from the same origin; project source is not sent to an external compilation service.

## Lipsum resources added 2026-12-05

- The separate `bundles/lipsum` bundle contains the unmodified Lipsum 2.7 runtime from TeX Live 2025 final: `lipsum.sty`, `lipsum.ltd.tex`, `cicero.ltd.tex`, and `lipsum-cs.ltd.tex` (352,808 bytes combined). The engine already provides its `l3keys2e`/LaTeX3 dependencies.
- Original runtime, source and documentation archive URLs and SHA-256 hashes are recorded in `lipsum-sources.json`. Runtime copyright and LPPL 1.3-or-later notices remain intact. Original `.dtx`, `.ins`, text sources, and package README files are kept under `licenses/lipsum`.
- All deployable package resources and source notices live inside `public/engine`. The host only registers the bundle name in `src/latexEngine.js`; files load through the existing same-origin lazy bundle loader.
- The unchanged `long-doc.tex` fixture produced a 10-page PDF from paragraphs 1–50 in a Chromium Worker. All pages were rendered and the last paragraph checked. The current pdfLaTeX format reports one non-fatal warning that Latin hyphenation patterns are unavailable, so English patterns are used. The package and fixture were not patched to suppress this warning.

## Bibliography resources added 2026-12-05

- The separate `bibliography` bundle contains unmodified `cite.sty` 5.5 and the standard `plain.bst` 0.99b from the CTAN Illinois mirror. Exact URLs, sizes, and SHA-256 hashes are recorded in `bibliography-sources.json`.
- `cite.sty` retains Donald Arseneau's copyright and permission notice. `plain.bst` retains Howard Trickey and Oren Patashnik's notice requiring modified styles to be renamed. Its original documentation and redistribution terms are included as `licenses/btxbst.doc`.
- The two runtime files total 46,831 bytes. The manifest enables lazy loading through the engine's existing bundle mechanism. The existing `bibtex.mjs` and `bibtex.wasm` are reused without modification.
- The host now runs BibTeX between the first and final two LaTeX passes when the generated `.aux` requests bibliography databases. Root and nested fixture paths, malformed/missing databases, editor draft recovery, and real browser output were tested. This does not add Biber or guarantee arbitrary bibliography packages/styles.

## Chinese resources added 2026-12-05

- `luatex`, `opentype`, and `lm-fonts` were downloaded from the upstream distribution at https://eschatolog.ist/software/mp-tikz-wasm/dist/bundles/. Each file was checked against its manifest size and SHA-256 prefix. The `opentype` bundle retains upstream's WASM-compatible luaotfload patch.
- `chinese` combines unmodified runtime files from the TeX Live 2025 final packages `ctex`, `luatexja`, `zhnumber`, `fandol`, `everysel`, `everyhook`, `ctablestack`, `svn-prov`, and `chinese-jfm`. Original package archives, source locations and SHA-256 hashes are recorded in `chinese-sources.json`; they are available from https://ftp.math.utah.edu/pub/tex/historic/systems/texlive/2025/tlnet-final/archive/.
- Package copyright and license headers are retained in the runtime files. Fandol is distributed under GPL with its font embedding exception; the Chinese JFM files carry the MIT license. CTeX and the other TeX packages retain their own licenses. See the upstream package distributions for complete notices and sources.
- No existing JavaScript runtime, WASM binary, or original bundle file was patched for this addition. LuaTeX WASM SHA-256: `13e322ac7a0b1b8f2822d85e73f518b0ba04626e0f4a42d00dd21e5b033841a1`.
- Basic Chinese text, headings, Fandol styles, Latin/math fonts, and PDF font embedding were verified in a browser Web Worker. This is not a compatibility claim for all CTeX documents or full thesis templates.
