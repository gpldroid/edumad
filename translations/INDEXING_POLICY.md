# Multilingual indexing and completion policy

**Applies to:** Spanish (`es`), French (`fr`), English (`en`), and Russian (`ru`) editions of EDUMAD.  
**Audited:** 2026-11-30.

## 1. Separate translation work from indexing

Translation completeness and search-engine indexability are separate statuses. The build may report technical success while a language edition remains incomplete. A passing test must never automatically promote a page to indexable.

The current language directories contain preparation/readme files only. The 24 required text units (introduction, chapters 01–22, conclusion) have not yet been translated in any target language. Therefore:

- No target-language content URL is currently eligible for indexing.
- Do not generate target-language sitemap entries, hreflang alternates, or canonical links for placeholder, draft, missing, or incomplete pages.
- Do not create empty translated pages merely to make language routes appear complete.
- The Arabic source edition remains the source of truth; its own publication readiness is governed by the Arabic editorial and release checks, not by target-language status.

## 2. Page-level publication gate

A translated page may be published and indexed only when its own status is **Approved — indexable** in `TRANSLATION_STATUS.md`. Approval requires:

1. Complete translation of the entire corresponding Arabic unit, with no summary, silent shortening, or omitted subsection.
2. Preserved headings, hierarchy, examples, tables, notes, citations, and bibliography entries.
3. Terminology review against `GLOSSARY.md`, including legally significant distinctions.
4. Native-language copy-editing.
5. Independent bilingual comparison against the Arabic source.
6. Successful page/build validation and visual inspection of the rendered edition.

A green workflow is necessary where configured, but never sufficient for editorial approval.

## 3. Search-engine directives

For any future draft or incomplete language page that must be accessible for editorial review, emit:

```html
<meta name="robots" content="noindex,follow">
```

Do not block such URLs in `robots.txt`; crawlers must be able to see the noindex directive. Prefer keeping unpublished drafts out of the public Pages output entirely.

For an approved page only:

- Remove the draft `noindex` directive.
- Use a self-referencing canonical URL.
- Add reciprocal `hreflang` links only to equivalent, approved translations (including the Arabic `ar` page where applicable).
- Include the URL in the XML sitemap only after it is published and approved.
- Ensure the sitemap lastmod reflects a real content update, not a routine build.
- Do not point a missing translation's alternate URL to the language homepage or to the Arabic page.

## 4. Sitemap and hreflang integrity

The sitemap must contain only canonical, publicly available, indexable pages. An alternate-language cluster must be complete and reciprocal: each page lists only real equivalent pages that return the same set of alternates. Never advertise a translation route that is a placeholder, 404, partial, or noindexed.

## 5. What the validator must report

Report separate counts, not one aggregate green result:

- Arabic source pages: present / missing / editorially approved.
- Per target language: translated complete / draft or incomplete / not started.
- Per target language: terminology reviewed / native-edited / bilingual-reviewed / PDF-QA passed.
- Indexable URLs / intentionally noindexed URLs / excluded unpublished URLs.
- Sitemap URLs and hreflang targets that fail to resolve or are not approved.

A technical validator may verify files, links, metadata, and sitemap consistency. It must not mark translation, editorial review, or scholarly quality as complete.

## 6. Completion sequence

1. Confirm the Arabic source text and approved titles.
2. Translate the introduction and chapters in order, then the conclusion, without omitting references or notes.
3. Update the page-level status after each unit; keep it non-indexable until all review gates pass.
4. Run terminology and native-language editing.
5. Complete independent bilingual review.
6. Build and visually inspect the language PDF and web edition.
7. Only then add canonical, reciprocal hreflang, and sitemap entries for approved pages.

See `TRANSLATION_STATUS.md` for the live page-level inventory and `README.md` for translation requirements.
