# Pretendard GOV Variable 1.3.9

Source: https://github.com/orioncactus/pretendard/tree/v1.3.9/packages/pretendard-gov
License: SIL Open Font License 1.1; see LICENSE.txt.

Self-hosted official variable dynamic subsets for the rebrand screens (`/rebrand`).
Font binaries and unicode ranges are unchanged. The stylesheet is not here: it lives in
`apps/web/src/features/rebrand/fonts.css` (font URLs rewritten to `/fonts/pretendard-gov/woff2/`)
so it ships only with the rebrand chunk — the old screens never load it.
Browsers download only the subsets needed by the page text.
