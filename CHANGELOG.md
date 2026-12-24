# Changelog

All notable changes to Form2SDCTemplate will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
aligned with SDC Generation 4.

## Version Scheme

- **Major (4.x.x)**: SDC Generation 4 compatibility
- **Minor (4.X.x)**: New template patterns, features, or LLM improvements
- **Patch (4.x.X)**: Bug fixes, documentation updates, minor enhancements

---

## [Unreleased]

## [4.6.3] - 2026-12-24

The last release. Form2SDCTemplate is retired.

### Deprecated
- Use [sdcmodeler](https://github.com/Axius-SDC/sdcmodeler) with your AI assistant instead: the assistant reads the
  form, and sdcmodeler builds the data model in SDCStudio with no template in between. The README and the Colab
  notebook say so. The package is marked Inactive on PyPI. No change to the code.

## [4.6.2] - 2026-10-25

### Security
- Rebuilt with pip 26.2.2 pinned by hash in CI and the release job (the eMudhra/emSign CA compromise: pip before 26.2.2 trusts the compromised root through its vendored certifi). No change to the package.

---

## [4.6.1] - 2026-10-17

### Fixed

- **The packaged LLM prompt was the pre-4.5.0 syntax.** `form2sdc/Form2SDCTemplate.md`, the
  copy `prompt_loader.load_system_prompt` tries first and the copy the 4.6.0 wheel ships, still
  taught `## Root Cluster:` and `### Column:` (141 of them, no `## Data:`), while the repository
  root held the 4.5.0 md2pd-aligned rewrite. An installed form2sdc's Gemini path therefore wrote
  templates md2pd rejects with "No Data section found", and the package's own validator rejected
  them (E-SEC-001). The packaged copy is now identical to the root, and
  `tests/test_prompt_loader.py` fails if the two diverge or if the loaded prompt stops teaching
  `## Data:`. Templates written by the deterministic builder were never affected.

---

## [4.6.0] - 2026-08-24

### Added

- **Automatic component reuse from the public SDCStudio catalog** (`form2sdc.catalog`).
  Every column is matched against the 6,700+ published, public components and,
  where a type-correct component with the same label exists, the template emits
  `**ReuseComponent**: @Project:Label` instead of defining the component again.
  Reuse is the mechanism by which design-time modeling cost amortizes, so a
  generator that mints every component fresh incurs the expensive path at exactly
  the moment a newcomer forms an impression of what SDC costs.

  - `apply_catalog_reuse(analysis)` sets `ColumnDefinition.reuse_component` in
    place and returns a `ReuseReport` naming what matched, what did not, and any
    lookup failure.
  - Matching is **deterministic**, not LLM-mediated. The previous design fed
    candidates back to the LLM and asked it to emit the reference; assigning the
    field directly removes an entire analysis round trip and the possibility of
    the model declining to comply.
  - Matching requires an **exact normalized label and an exact type match**.
    Partial matching was implemented and then removed: it bound a column named
    "Weight" to a component named "Body Weight", which could as easily have been
    shipping weight. A wrong reuse is silent, is emitted as a real reference, and
    survives into published data, so it costs more than minting a duplicate.
  - `reuse_ref` is used **verbatim** as returned by the API. md2pd resolves it
    with an exact `label=` lookup, so reconstructing it from `project_name` and
    `label` locally is how the two drift apart.

### Changed

- **Component reuse no longer requires an SDCStudio account or API key.** The
  catalog endpoint is public. The key is now optional and does one thing: raises
  the rate limit from 200 to 2,000 requests per hour. Requiring a login to
  discover reuse inverted the funnel, since reuse is what makes a first template
  cheap.
- The notebook no longer re-prompts the LLM with catalog context (former Cell 5
  and Cell 6). Reuse references are assigned before the build and emitted by
  `TemplateBuilder` directly.
- Catalog lookups report failures instead of swallowing them. The previous
  handler was `except Exception: pass`, which is why a server-side catalog bug
  went unnoticed for weeks: an endpoint returning zero results was
  indistinguishable from an empty database.

### Fixed

- `resolve_sdc4_type` was being called with `str(column.column_type)`, which
  yields `"ColumnType.DATE"` rather than `"date"` because `ColumnType` is a
  mixin `Enum` whose `__str__` comes from `Enum`, not `str`. Every type
  comparison silently failed. Now uses `.value`, matching `TemplateBuilder`.
- Pagination stops on the `count` reported by the response rather than on an
  assumed page size. Comparing a short page against a size the server never
  agreed to is what truncated results to the first 50 labels, and the same trap
  reopens whenever either side changes its paging.
- Label comparison unescapes HTML entities first. Some catalog labels carry them
  literally (for example `% &lt;poverty line Neighborhood PhenX`), so without
  this the two sides normalize differently and never match.

---

## [4.5.1] - 2026-05-08

### Changed

- Validator: `S-COL-003` ("column has no `**Examples**:`") no longer fires for enumerated columns. The enumeration already documents the complete allowed value set; adding `**Examples**:` would be a redundant subset. Boolean columns were already exempt for the same reason. Fixes 16 spurious suggestions when validating governance-style templates whose categorical columns are typically enumerated.

---

## [4.5.0] - 2026-05-08 — md2pd-aligned rewrite

This release reconciles Form2SDCTemplate end-to-end with the production SDCStudio md2pd parser. Three sources of template-format truth (the LLM instruction document, the Python builder, and the validator) had drifted independently and produced subtly different markdown, none of which md2pd parsed correctly. They now all agree with the parser.

> **Compatibility note:** templates produced by 4.3 / 4.4 will not parse cleanly under md2pd. The contract has changed; see the migration guide at the bottom of this entry.

### Changed (BREAKING)

- **Form2SDCTemplate.md (LLM instruction document)** rewritten to match md2pd:
  - Column heading is `### name` (not `### Column: name`).
  - The primary cluster section is `## Data: <Name>` (not `## Cluster:` or `## Root Cluster:`).
  - Exactly one `## Data:` section per template; md2pd discards all but the last.
  - All "Multiple Clusters" / "Cluster-Level Reuse" guidance removed — md2pd has no concept of cluster-level component reuse.
  - PART 8 (Constraints) now teaches only `required`, `range`, and `precision` sub-keys — the only ones md2pd reads. `unique` and `format` removed.
  - Migration banner added at the top of the document.

- **`form2sdc.template_builder.TemplateBuilder`** rewritten:
  - Emits a real `# Dataset Overview` H1 with `**Purpose**:` and `**Business Context**:` keywords (the old HTML-comment form was silently dropped by md2pd).
  - Emits `enrichment.enable_llm` in the YAML front matter.
  - Emits the `## Data:` cluster description as the first prose paragraph (md2pd reads it from there) rather than as a `**Description**:` keyword.
  - Removes `**Type**: Cluster`, `**Description**:`, and `**Cardinality**:` lines at the section level (md2pd does not parse them at that level).
  - Constraints render only `required`, `range`, and `precision`. `min_value` + `max_value` fold into a single `range: [min, max]` line, with `null` for unbounded ends.
  - `**Semantic Links**:` renders as a bulleted list (one URI per line) rather than a comma-joined single line.
  - `**Committer**:` removed from Attestation rendering (md2pd does not parse it).
  - `source_language` YAML key removed.

- **`form2sdc.types`** — Pydantic models slimmed down:
  - `Constraint` keeps only `required`, `min_value`, `max_value`, `precision`. Removed: `unique`, `format`, `min_length`, `max_length`, `pattern`, `temporal_type`, `min_date`, `max_date`, `default_value`, `cardinality`, `media_types`, `max_size`, `fraction_digits`.
  - `ClusterDefinition.constraints` removed; added `rules: list[str]` for cross-field validation rules.
  - `AttestationDefinition.committer` removed.
  - `FormAnalysis.source_language` removed.

- **`form2sdc.validator.Form2SDCValidator`** rewritten:
  - New rule code scheme rooted in md2pd's actual rules (E-DOC-*, E-SEC-*, E-COL-*, W-YAML-*, W-SEC-*, W-DEP-*, S-*).
  - All pre-existing rule codes from the previous validator are gone — they checked flat-keyword constraints md2pd never honored.
  - Adds structural rules: `## Data:` required (E-SEC-002), at most one `## Data:` (E-SEC-003), only the eight named-tree section types accepted (E-SEC-001).
  - Adds keyword-allowlist enforcement at the column level (E-COL-004 for legacy flat-keyword constraints) and inside `**Constraints**:` blocks (E-COL-007).
  - Round-trip guarantee: any `FormAnalysis` → `TemplateBuilder.build()` → `Form2SDCValidator.validate()` produces no errors.

- **`VALIDATOR_SPECIFICATION.md`** replaced with a concise spec matching the new rule codes. The 90 KB pre-rewrite spec described rules that no longer exist.

- **Test suite** rewritten end-to-end (`tests/conftest.py`, `tests/test_types.py`, `tests/test_template_builder.py`, `tests/test_validator.py`). 80 tests pass.

### Migration guide

If you have pre-4.2 templates, the highest-leverage fixes:

1. Replace every `### Column: name` heading with `### name`.
2. Replace `## Root Cluster: …` and `## Cluster: …` headings with a single `## Data: …` section per template; merge any sub-clusters' columns into that single section.
3. Replace flat-keyword constraints (`**Pattern**:`, `**Min Length**:`, `**Min Magnitude**:`, etc.) with a `**Constraints**:` block using only `required`, `range: [min, max]`, and `precision` sub-keys.
4. Replace HTML-comment dataset overviews with a `# Dataset Overview` H1 plus `**Purpose**:` and `**Business Context**:` keywords.
5. Bump `template_version` to `"4.0.0"` (or any 4.x.x).
6. Remove any `source_language`, `## Cluster: ...` cluster-level reuse blocks, and `**Committer**:` lines.

Run `Form2SDCValidator().validate(template)` on the result; any remaining errors will name a specific rule code documented in `VALIDATOR_SPECIFICATION.md`.

---

## [4.4.0] - 2026-02-20

### Changed
- **BREAKING**: YAML front matter now requires nested `dataset.name` and `dataset.description` instead of flat `project_name` and `description`
- Validator only accepts `dataset.name` format — removed backward-compatibility for `project_name`
- Updated VALIDATOR_SPECIFICATION.md: all examples, pseudocode, JSON schema, and language-specific implementation guides

### Removed
- `_normalize_front_matter()` method from validator
- `project_name` and flat `description`/`author` support in front matter

---

## [4.3.0] - 2026-02-19

### Changed
- **BREAKING**: Template section `## Root Cluster:` renamed to `## Data:` to match SDC4 data model
- **BREAKING**: Sub-clusters removed entirely — all sections are flat columns only
- **BREAKING**: `FormAnalysis.root_cluster` renamed to `FormAnalysis.data`
- Template sections now match the 8 SDC4 data model trees

### Added
- Workflow section support (`## Workflow: Name`)
- Attestation section support (`## Attestation: Name`) with fixed fields (View, Proof, Reason, Committer)
- Audit section support (`## Audit: Name`) with fixed fields (System ID, System User, Location)
- Links section support (`## Links:`) with URI list
- `AttestationDefinition` and `AuditDefinition` Pydantic models
- Validator accepts all 8 SDC4 section types as structural headings

### Removed
- `ClusterDefinition.sub_clusters` field
- `ClusterDefinition.parent` field
- Sub-cluster rendering in template builder

---

## [4.2.10] - 2026-02-19

### Fixed
- Validator no longer flags Subject/Provider/Participation party sections as missing **Type** (E-CMP-001)
- Root Cluster validation now correctly handles templates with party sections before the Cluster

### Added
- Party section tests (Subject, Provider, Participation) in test suite

---

## [4.2.9] - 2026-02-19

### Fixed
- Map XdIdentifier → XdString in template builder (XdIdentifier is not a valid SDC4 output type)
- Always emit **Type** before **ReuseComponent** (builder was skipping Type on reuse components)
- Map "identifier" friendly type to XdString instead of XdIdentifier

---

## [4.2.8] - 2026-02-19

### Fixed
- Increase Gemini REST API timeout from 300s to 600s for large requests with catalog reuse context

---

## [4.2.7] - 2026-02-19

### Changed
- Replace google-genai SDK with direct Gemini REST API calls (urllib)
- Completely eliminates SDK's process_schema RecursionError on self-referential models
- google-genai is no longer a runtime dependency (kept as optional extra)
- Install cell now prints installed version and clears module cache

---

## [4.2.6] - 2026-02-19

### Fixed
- Remove response_mime_type="application/json" which also triggers SDK RecursionError
- Extract JSON from plain-text response with markdown fence stripping
- Completely avoids google-genai SDK's process_schema on self-referential models

---

## [4.2.5] - 2026-02-19

### Fixed
- Add --upgrade flag to Colab notebook pip install to prevent stale package caching
- Colab was caching older versions that still had the RecursionError-triggering response_schema

---

## [4.2.4] - 2026-02-19

### Fixed
- Fix RecursionError: drop response_schema entirely, pass JSON Schema in prompt instead
- The google-genai SDK's process_schema recurses too deeply even on flattened schemas

### Removed
- Remove _resolve_refs/_flatten_schema (no longer needed without response_schema)

---

## [4.2.3] - 2026-02-19

### Fixed
- Fix RecursionError in google-genai SDK caused by self-referential ClusterDefinition schema
- Flatten Pydantic JSON Schema ($ref inlining) before passing to Gemini response_schema

---

## [4.2.2] - 2026-02-19

### Changed
- Update default model to gemini-3-flash-preview
- Restructure Colab notebook: analyze form first, then search catalog with extracted field names
- SDCStudio catalog search now uses extracted field/cluster names instead of filename

### Added
- API key setup instructions for Gemini and SDCStudio in Colab notebook
- SDCStudio catalog integration for component reuse in generated templates
- Dev branch workflow documentation in CLAUDE.md

### Fixed
- Fix SDCStudio URL to sdcstudio.axius-sdc.com
- Fix notebook duplicate cells from successive edits

---

## [4.2.1] - 2026-02-19

### Fixed
- Bundle Form2SDCTemplate.md inside the package for offline pip installs
- Fix prompt_loader.py importlib.resources path for installed packages

### Added
- GitHub Actions: CI test matrix (Python 3.10–3.13, ubuntu/macos/windows)
- GitHub Actions: package build verification with twine check

---

## [4.2.0] - 2026-02-18

### Added
- **`form2sdc` Python package** — pip-installable library for programmatic template generation
  - `form2sdc.types` — Pydantic models for structured data exchange (FormAnalysis, ColumnDefinition, ClusterDefinition, etc.)
  - `form2sdc.validator` — Full validator implementing all 51 rules from VALIDATOR_SPECIFICATION.md (24 CRITICAL, 15 WARNING, 12 SUGGESTION)
  - `form2sdc.template_builder` — Pure Python template builder converting FormAnalysis to SDC4 markdown
  - `form2sdc.analyzer` — FormAnalyzer protocol with GeminiAnalyzer implementation (structured output via google-genai SDK)
  - `form2sdc.prompt_loader` — Intelligent Form2SDCTemplate.md loader (package data, repo root, GitHub fallback)
  - `form2sdc.core` — FormToTemplatePipeline orchestrating analyze → build → validate
- **Google Colab notebook** (`notebooks/form_to_template.ipynb`) — Primary user-facing product
  - Upload PDF, DOCX, or image forms
  - Gemini-powered analysis with structured output
  - Validation with colored results display
  - Markdown preview and raw view
  - One-click download of generated templates
- **Comprehensive test suite** (50+ tests)
  - All 12 test cases from VALIDATOR_SPECIFICATION.md section 7
  - Additional coverage for E-CMP-003/004/005, E-BIZ-002-007, E-SYN-002/003
  - Round-trip tests (build → validate → passes)
  - Pydantic model validation tests
  - Template builder output tests
- **pyproject.toml** for pip-installable package with optional extras (`gemini`, `dev`)
- **YAML front matter compatibility** — Validator accepts both `project_name` (spec format) and `dataset.name` (Form2SDCTemplate.md format)
- Open in Colab badge in README

### Changed
- README updated with Colab quick start section, Python usage examples, and validator usage
- CLAUDE.md updated with Python development guidance

---

## [4.1.0] - Unreleased

### Added
- **Subject/Provider/Participation sections** for SDC4 participation model support
  - `## Subject:` section for defining who the record is about (patient, citizen, vessel)
  - `## Provider:` section for defining who provided the data (hospital, registry office)
  - `## Participation:` sections for other involved parties (registrar, physician)
  - Participation-specific keywords: `**Function**:`, `**Function Description**:`, `**Mode**:`, `**Mode Description**:`
  - Complete civil registry example (Example 6) demonstrating all three section types
  - Updated LLM generation guidelines with participant identification step
  - Updated quality checklist with participation section validation
- Brazilian Portuguese (pt-BR) example templates
  - Healthcare: SUS Patient Registration with CNS, CPF, Brazilian states
  - Government: CPF Application form with Receita Federal requirements
  - E-commerce: Customer registration with LGPD compliance and loyalty program
  - Complete Brazilian-specific enumerations (UF states, document types)
  - Brazilian address format (CEP, logradouro, bairro)
  - Healthcare specific fields (tipo sanguíneo, identidade de gênero, raça/cor IBGE)
- Usage examples section in README
  - Example prompts in English, French, Brazilian Portuguese, and Spanish
  - Basic usage prompts for PDF form conversion
  - Advanced usage examples (domain-specific, multiple forms, language-specific)
  - Clear guidance on keyword vs. content language requirements

### Planned
- Usage tutorials and video guides
- Integration examples with sdcvalidator
- Additional language-specific examples (Spanish, German, Japanese)
- Template validation tools

---

## [4.0.0] - 2025-11-05

### Added
- **Form2SDCTemplate.md** - Complete LLM instruction guide for template generation
  - Comprehensive keyword glossary (Type, Description, Enumeration, Constraints, etc.)
  - Complete type reference (user-friendly types and SDC4 types)
  - Multi-language support guidance (keywords in English, content in source language)
  - Step-by-step generation process for LLMs
  - Enumeration syntax (list and table formats)
  - Constraints syntax and examples
  - Sub-cluster organization guidance
  - Component reuse instructions (NIEM, FHIR, HL7v3)
  - Quality checklist for template validation
  - Complete example templates in English and French
- Initial repository structure
- Comprehensive README.md with badges, sections, and professional formatting
- CLAUDE.md with detailed AI-assisted development guidance
- CONTRIBUTING.md with contribution workflow and guidelines
- SECURITY.md with security policy and vulnerability reporting process
- CODE_OF_CONDUCT.md based on Contributor Covenant 2.1
- CHANGELOG.md (this file) for version tracking
- Apache 2.0 LICENSE
- GitHub templates for issues and pull requests
- GitHub workflows for documentation validation
- .gitignore with comprehensive exclusions
- Configuration files (.markdownlint.json, .markdown-link-check.json, .spellcheck.yml)

### Project Structure
- Documentation-focused repository design
- LLM-compatible template approach
- SDC4 ecosystem integration
- Professional open source standards

### Standards Compliance
- Aligned with SDC Generation 4 specifications
- W3C XML Schema (XSD) compliance
- ISO 11179 metadata standards support
- ISO 20022 data component compatibility
- HL7 healthcare data standards

### Documentation
- Quick start guide for users
- Comprehensive feature descriptions
- Use case documentation
- Related projects and ecosystem links
- Version information and compatibility notes
- Support channels and contact information

### Community
- Contribution guidelines with 8-step workflow
- Code of Conduct with SDC-specific values
- Security policy with coordinated disclosure process
- Issue and pull request templates
- Discussion guidelines

### Security
- Vulnerability reporting process established
- Best practices for LLM interaction documented
- Template validation guidance provided
- Privacy considerations outlined

---

## Version History Summary

| Version | Release Date | Major Changes |
|---------|-------------|---------------|
| 4.3.0   | 2026-02-19  | SDC4 named trees, remove sub-clusters, add Workflow/Attestation/Audit/Links |
| 4.2.4   | 2026-02-19  | Fix RecursionError — prompt-based schema instead of response_schema |
| 4.2.3   | 2026-02-19  | Fix RecursionError in Gemini schema processing |
| 4.2.2   | 2026-02-19  | Notebook restructure, SDCStudio catalog integration |
| 4.2.1   | 2026-02-19  | PyPI packaging fix, CI test workflow |
| 4.2.0   | 2026-02-18  | Python package + Colab notebook, full validator |
| 4.0.0   | 2025-11-05  | Initial release with full documentation suite |

---

## Migration Guide

### From No Version to 4.0.0

This is the initial release. No migration needed.

**New Users**: Start with the [README.md](README.md) for an overview and quick start guide.

**Contributors**: Review [CONTRIBUTING.md](CONTRIBUTING.md) and [CLAUDE.md](CLAUDE.md) before contributing.

---

## Future Roadmap

### Version 4.1.0 (Planned)
- LLM template markdown file
- Common form pattern examples
- Tutorial documentation
- Video guides

### Version 4.2.0 (Planned)
- Advanced template patterns
- Conditional logic support
- Calculated field examples
- Integration guides

### Version 4.3.0 (Planned)
- Multi-language support
- Internationalization guidance
- Localized examples
- Translation workflows

### Version 5.0.0 (Future)
- Alignment with SDC Generation 5 (when released)
- Breaking changes as needed for SDC5 compatibility

---

## Versioning Policy

### When We Increment Versions

**Major Version (4.x.x → 5.x.x)**
- SDC Generation changes
- Breaking changes to template format
- Major architectural shifts

**Minor Version (4.1.x → 4.2.x)**
- New template patterns or features
- LLM instruction enhancements
- New documentation sections
- Backward-compatible additions

**Patch Version (4.1.1 → 4.1.2)**
- Bug fixes in documentation
- Typo corrections
- Link updates
- Clarifications without functional changes
- Security fixes

### Deprecation Policy

When features are deprecated:
1. Announced in CHANGELOG.md
2. Marked with deprecation notices in documentation
3. Supported for at least 2 minor versions
4. Removed in next major version

---

## Release Notes Format

Each release includes:

### Added
New features, files, or capabilities

### Changed
Changes to existing functionality

### Deprecated
Features marked for future removal

### Removed
Features removed in this version

### Fixed
Bug fixes and corrections

### Security
Security-related changes or fixes

---

## Links

- [Repository](https://github.com/SemanticDataCharter/Form2SDCTemplate)
- [Issue Tracker](https://github.com/SemanticDataCharter/Form2SDCTemplate/issues)
- [Discussions](https://github.com/SemanticDataCharter/Form2SDCTemplate/discussions)
- [SDCRM](https://github.com/SemanticDataCharter/SDCRM) - Parent specification
- [SDC Ecosystem](https://github.com/SemanticDataCharter)

---

## Contributors

Thank you to all contributors who have helped improve Form2SDCTemplate!

See [GitHub Contributors](https://github.com/SemanticDataCharter/Form2SDCTemplate/graphs/contributors) for a full list.

---

*For security-related changes, see [SECURITY.md](SECURITY.md)*

*For contribution guidelines, see [CONTRIBUTING.md](CONTRIBUTING.md)*

[Unreleased]: https://github.com/SemanticDataCharter/Form2SDCTemplate/compare/v4.3.0...HEAD
[4.3.0]: https://github.com/SemanticDataCharter/Form2SDCTemplate/compare/v4.2.10...v4.3.0
[4.2.4]: https://github.com/SemanticDataCharter/Form2SDCTemplate/compare/v4.2.3...v4.2.4
[4.2.3]: https://github.com/SemanticDataCharter/Form2SDCTemplate/compare/v4.2.2...v4.2.3
[4.2.2]: https://github.com/SemanticDataCharter/Form2SDCTemplate/compare/v4.2.1...v4.2.2
[4.2.1]: https://github.com/SemanticDataCharter/Form2SDCTemplate/compare/v4.2.0...v4.2.1
[4.2.0]: https://github.com/SemanticDataCharter/Form2SDCTemplate/compare/v4.0.0...v4.2.0
[4.0.0]: https://github.com/SemanticDataCharter/Form2SDCTemplate/releases/tag/v4.0.0
