# Stable Audio Prompt Library

A comprehensive collection of structured prompts, recipes, and workflows for generating high-quality music and sound effects using Stable Audio. This repository serves as a knowledge base for prompt engineering within the Stable Audio ecosystem.

## Directory Overview

The project is organized primarily by prompt categories (currently genres) and agent definitions:

- **`prompts/`**: The main container for the library.
  - **`genres/`**: Categorized by musical genre.
    - **`[genre-name]/`** (e.g., `deep-spy-trance/`): Contains specific prompt recipes for that genre.
      - **`README.md`**: Detailed overview of the genre, characteristics, prompt variants table, and production notes.
      - **`[variant-name].md`**: Individual prompt files for specific moods or use cases (e.g., `atmospheric.md`, `cinematic-action.md`).
- **`agents/`**: Contains role definitions and system prompts for AI agents.
  - **`stable-audio-prompt-engineer.md`**: Defines an expert agent workflow for generating optimized Stable Audio prompts, including a 5-phase generation process and extensive reference guides.

## Key Files & Format

### Genre READMEs (`prompts/genres/[genre]/README.md`)

These files define the "recipe" for a specific genre, including:

- **Genre Characteristics:** BPM range, key/mode, core elements, production style.
- **Prompt Variants:** A table linking to specific prompt files with their intended mood/use case.
- **Guidelines:** Best practices for usage in different media (Film, Gaming, etc.).

### Prompt Files (`prompts/genres/[genre]/[variant].md`)

Individual prompt files follow a strict Markdown format with YAML frontmatter:

```markdown
---
genre: [genre-name]
tags: [tag1, tag2, tag3]
bpm: [number]
quality-score: [rating]
duration: [range]
---

# [Variant Title]

[Brief Description]

## Primary Prompt
[The actual text string to copy into Stable Audio, usually hyphenated-lowercase keywords]

## Negative Prompt
[Keywords to exclude]

## Parameters
[Settings like Duration, Variations, Seed]

## Use Cases
[Intended application]
```

## Usage Guidelines

1. **Exploration:** Start by navigating to a genre folder (e.g., `prompts/genres/deep-spy-trance/`) and reading its `README.md` to understand the available styles.
2. **Selection:** Choose a specific prompt file (e.g., `atmospheric.md`) that matches your desired mood.
3. **Generation:** Copy the content under the **Primary Prompt** section into Stable Audio. Use the **Negative Prompt** if the model supports it.
4. **Refinement:** Adjust specific tags (e.g., BPM, instruments) based on the definitions in the genre's README.

## Conventions

- **Prompt Style:** Keywords are typically hyphenated and lowercase (e.g., `deep-spy-trance | ethereal-pads`) to ensure compatibility and consistency.
- **Documentation:** New prompts should always include metadata (frontmatter) and be documented in the parent genre's `README.md`.
