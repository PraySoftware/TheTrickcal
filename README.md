[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/PraySoftware/TheTrickcal/blob/Korean/LICENSE)

# The Trickcal — Digitization & Translation Project

An unofficial, fan-led project by [PraySoftware](https://github.com/PraySoftware) dedicated to the digitization, proofreading, and translation of the Korean novel *The Trickcal*.

Our goal is to preserve the original text accurately and make it accessible to readers across different languages, while retaining the author's style, humor, and the atmosphere of the original work.

## Project Status

This project is currently a work in progress. Our primary focus is establishing a reliable Korean source text before preparing multilingual translations and publication-ready editions.

| Stage | Status |
| --- | --- |
| Source Document Digitization | Completed — 334 pages |
| Multi-engine OCR | Initial recognition completed |
| Korean Text Proofreading | In Progress |
| Terminology Management | Planned |
| Chinese Translation | Planned |
| Japanese Translation | Planned |
| English Translation | Planned |
| PDF Edition | Planned |
| EPUB Edition | Planned |

## Repository Structure

This repository contains structured editorial data rather than a standalone application.

| Path | Description |
| --- | --- |
| `project.json` | Project metadata, source document reference, page count, and SHA-256 checksum |
| `ocr/` | Page-level OCR results, including recognized text and spatial coordinates |
| `sentences/` | Individual text records, source corrections, review states, and translation fields |
| `layout/` | Text segmentation, merging, and layout reconstruction records |
| `chats/` | AI-assisted proofreading and translation discussion records |

The `Korean` branch is currently the primary working branch.

Page filenames use one-based numbering, while internal page indices are zero-based.

## Editorial Workflow

1. **Digitization** — Digitize the source document and record its checksum to ensure source consistency.
2. **OCR** — Extract text using multiple OCR engines, including PaddleOCR and Surya.
3. **Cross-validation** — Compare recognition results against the scanned pages and manually resolve discrepancies.
4. **Text Reconstruction** — Reconstruct sentence boundaries and reading order while preserving references to the original pages.
5. **Proofreading** — Establish a reliable Korean source text and maintain consistent terminology.
6. **Translation** — Translate and independently review each target-language edition.
7. **Publication** — Prepare typeset PDF and reflowable EPUB editions, subject to applicable permissions.

## Translation Principles

Translation is not merely a mechanical conversion between languages. This project aims to balance fidelity to the original work with natural and expressive writing in each target language.

Our editorial principles include:

- Respecting the author's intentions and narrative style.
- Preserving characterization, humor, and cultural context.
- Maintaining consistent terminology and character names.
- Prioritizing natural expression over unnecessarily rigid literal translation.
- Preserving traceability between translations and their original source text.
- Respecting the translator's linguistic and editorial judgment.

## Use of Artificial Intelligence

AI tools are used to assist with:

- OCR result comparison and error detection.
- Linguistic and grammatical analysis.
- Terminology identification.
- Translation suggestions.
- Editorial consistency checks.

AI-generated content is not considered authoritative. Final editorial decisions should be verified against the original material through human review.

The records stored in `chats/` represent working discussions rather than approved editorial decisions.

## Contributing

Corrections, linguistic feedback, and suggestions are welcome through [GitHub Issues](https://github.com/PraySoftware/TheTrickcal/issues) and pull requests.

When reporting an issue, please include:

- The relevant page number or sentence ID.
- A description of the problem.
- Your proposed correction, if applicable.
- Supporting linguistic or contextual reasoning.

For pull requests, please:

- Keep changes focused and reasonably scoped.
- Preserve existing identifiers and source references.
- Avoid unrelated modifications to project data.
- Discuss significant structural changes before implementation.
- Avoid committing credentials, private information, or unnecessary copies of copyrighted material.

## Copyright & Disclaimer

This is an independent, unofficial fan project. It is not affiliated with, endorsed by, or sponsored by EPID Games.

All rights in the original novel, illustrations, characters, and game belong to their respective copyright holders, including EPID Games where applicable.

This repository does not grant a license to use or redistribute the original work or its derivative translations. Any publication or distribution must respect applicable copyright law and the permissions required from the relevant rights holders.

If you are a rights holder or have any concerns regarding this project, please contact us through [GitHub Issues](https://github.com/PraySoftware/TheTrickcal/issues) or our [official website](https://praysoftware.moe/).

## Maintainers

Maintained by **[PraySoftware](https://github.com/PraySoftware)（祈愈工造）**.

- Website: https://praysoftware.moe/
- Issues: https://github.com/PraySoftware/TheTrickcal/issues

---

*Dedicated to the preservation and appreciation of the original work.*


## 许可证

本仓库原创内容采用 [MITNC-1.0](https://github.com/PraySoftware/TheTrickcal/blob/Korean/LICENSE)。

本许可证仅适用于本仓库权利人有权授权的原创内容。第三方代码、依赖、主题、游戏素材、原作及其衍生翻译的权利和原有许可不受本许可证变更影响。
