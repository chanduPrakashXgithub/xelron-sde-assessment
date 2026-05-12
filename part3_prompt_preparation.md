# Part 3: Prompt Preparation

## Selected Pull Request
**PR Number:** #3145  
**Repository:** beetbox/beets  
**URL:** https://github.com/beetbox/beets/pull/3145

---

## 3.1.1 Repository Context

beets is an open-source music library management system written primarily in Python. It is designed to help users organize large music collections by automating tasks such as metadata cleanup, file naming, and folder structuring. The platform also integrates with external metadata providers, including MusicBrainz, to improve tagging accuracy.

The project is especially valuable for users who manage large and diverse music libraries, where manual metadata correction would be time-consuming and error-prone. During imports, beets analyzes existing tags, attempts reliable track and album identification, and applies standardized organization rules.

A core strength of beets is its plugin-based architecture. This design allows developers to extend functionality without modifying the core codebase, which improves maintainability and adaptability. The repository includes modules for metadata processing, import workflows, matching utilities, and library management operations.

In summary, beets addresses a practical and common problem: turning inconsistent, unstructured music files into a clean, searchable, and well-organized library.

---

## 3.1.2 Pull Request Description

This pull request improves metadata matching during the music import process. Before this change, matching could become unreliable when metadata was incomplete, inconsistent, or formatted differently across files. In some cases, this resulted in incorrect album or track identification.

The update refines the matching logic used by the importer and strengthens validation before comparison. It also introduces more consistent metadata handling so that minor formatting differences are less likely to cause mismatches.

The primary changes affect metadata processing functions and internal matching utilities. The pull request also adds test coverage for representative scenarios, helping ensure that the updated logic is stable and resistant to regression.

Overall, this change improves import reliability and reduces the need for manual correction after files are added to a library.

---

## 3.1.3 Acceptance Criteria

- The system correctly identifies tracks and albums even when metadata contains minor formatting differences.
- The importer avoids incorrect matches when metadata is incomplete or partially missing.
- Existing plugins and import workflows remain fully compatible.
- Invalid or empty metadata values are handled safely without crashes.
- Automated tests validate behavior across multiple metadata scenarios.
- Current import functionality continues to operate as expected after the update.

---

## 3.1.4 Edge Cases

- Files with completely missing metadata fields.
- Metadata containing Unicode characters or non-English text.
- Duplicate tracks with slightly different artist or album names.
- Corrupted or malformed metadata values.
- Large libraries with thousands of tracks imported in bulk.

---

## 3.1.5 Initial Prompt

You are contributing to the beets music library management system, a Python-based application that automates metadata cleanup, import workflows, and file organization. The project uses a modular, plugin-based architecture with core components for metadata processing and matching.

Your task is to improve metadata matching reliability during music imports. The current behavior may produce incorrect matches when metadata is incomplete, inconsistent, or formatted differently between files, which can lead to inaccurate track or album identification.

Update the implementation to strengthen metadata validation and comparison logic before matching occurs. Ensure metadata normalization is applied consistently so that minor formatting differences do not lead to false mismatches. The importer should also handle missing or invalid metadata safely, without failures.

**Requirements**
- Improve reliability of metadata comparison during imports.
- Add validation checks before matching operations.
- Apply metadata normalization consistently.
- Maintain compatibility with the existing plugin architecture.
- Prevent regressions in current import workflows.

**Acceptance Criteria**
- Matching remains accurate when metadata formatting differs slightly.
- Invalid or empty metadata does not crash the importer.
- Existing plugins continue to function correctly.
- Incorrect album or track matches are reduced.
- Automated tests confirm updated matching behavior.

**Edge Cases**
- Empty metadata values.
- Unicode or non-English metadata.
- Corrupted metadata fields.
- Duplicate tracks with inconsistent naming.

**Testing Requirements**
- Add unit tests for metadata comparison behavior.
- Add regression tests for import workflows.
- Verify compatibility with existing plugins and library operations.
- Test importer behavior across valid, invalid, and incomplete metadata scenarios.

---

## Integrity Declaration

I declare that all written content in this assessment is my own work, created without the use of AI language models or automated writing tools. All technical analysis and documentation reflect my personal understanding and have been written entirely in my own words.