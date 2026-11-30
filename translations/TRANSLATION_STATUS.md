# Translation status and page-level release matrix

**Source edition:** Arabic manuscript on `editorial/closure-audit-2026-11` (translation source; editorial changes remain subject to the project's approval workflow).  
**Last audited:** 2026-11-30  
**Rule:** A green structural check is not evidence that a translation is complete or publishable.

## Edition-level status

| Edition | Code | Files prepared | Translation | Terminology QA | Native-language edit | Bilingual review | PDF QA | Indexing |
|---|---|---:|---|---|---|---|---|---|
| Spanish | es | README only | Not started | Not started | Not started | Not started | Not started | Blocked |
| French | fr | README only | Not started | Not started | Not started | Not started | Not started | Blocked |
| English | en | README only | Not started | Not started | Not started | Not started | Not started | Blocked |
| Russian | ru | README only | Not started | Not started | Not started | Not started | Not started | Blocked |

**Important:** The language folders currently contain preparation/readme files, not translated chapters. No Spanish, French, English, or Russian content page is currently eligible for indexing.

## Page-level inventory

The following 24 units are required in every target language. All are currently untranslated; none may be represented as complete based on directory creation or a passing workflow.

| Required unit | es | fr | en | ru |
|---|---|---|---|---|
| Introduction | Not started | Not started | Not started | Not started |
| Chapter 01 | Not started | Not started | Not started | Not started |
| Chapter 02 | Not started | Not started | Not started | Not started |
| Chapter 03 | Not started | Not started | Not started | Not started |
| Chapter 04 | Not started | Not started | Not started | Not started |
| Chapter 05 | Not started | Not started | Not started | Not started |
| Chapter 06 | Not started | Not started | Not started | Not started |
| Chapter 07 | Not started | Not started | Not started | Not started |
| Chapter 08 | Not started | Not started | Not started | Not started |
| Chapter 09 | Not started | Not started | Not started | Not started |
| Chapter 10 | Not started | Not started | Not started | Not started |
| Chapter 11 | Not started | Not started | Not started | Not started |
| Chapter 12 | Not started | Not started | Not started | Not started |
| Chapter 13 | Not started | Not started | Not started | Not started |
| Chapter 14 | Not started | Not started | Not started | Not started |
| Chapter 15 | Not started | Not started | Not started | Not started |
| Chapter 16 | Not started | Not started | Not started | Not started |
| Chapter 17 | Not started | Not started | Not started | Not started |
| Chapter 18 | Not started | Not started | Not started | Not started |
| Chapter 19 | Not started | Not started | Not started | Not started |
| Chapter 20 | Not started | Not started | Not started | Not started |
| Chapter 21 | Not started | Not started | Not started | Not started |
| Chapter 22 | Not started | Not started | Not started | Not started |
| Conclusion | Not started | Not started | Not started | Not started |

References, notes, edition metadata, and colophon are also required for each language; they are release requirements, not substitutes for any of the 24 text units.

## Allowed page states

- **Not started:** no translated page exists.
- **Draft:** translation exists but is incomplete or not yet edited; never index.
- **Needs completion:** content is partial, shortened, missing sections, references, notes, tables, or examples; never index.
- **Translated — review pending:** full translation exists but terminology, native-language editing, or bilingual review remains; never index.
- **Approved — indexable:** all required text is present, checks are documented, native-language editing and independent bilingual review are complete, and the edition build has passed visual QA.

A page must move through these states explicitly. Do not infer a state from file presence, a green CI badge, or a successful PDF build.
