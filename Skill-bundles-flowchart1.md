# Skill Bundles: When to Use the Tool

This page helps Curriculum team members decide when they should use the Skill Bundles hierarchy and which workflow to follow.

> Each workflow node in the chart links to detailed instructions.

## Flowchart

```mermaid
flowchart TD
    %% Entry
    A([Start]) --> B{Are you adding new content or updating alignments?}

    %% Top-level branches
    B -->|Adding new content| C[Adding New Content]
    B -->|Updating standards or tests| D[Updating Standards / Tests]
    B -->|Neither| E[No Skill Bundles action needed]
    B -->|Maintenance| F[Retire or Correct a Bundle]

    %% Adding New Content branch
    C --> G{Are you adding to an existing premade set or creating a new set?}
    G -->|Adding to existing set| H[[Workflow A: Add to Existing Premade Set]]
    G -->|Creating a new set| I[[Workflow B: Create New Premade Set]]

    C --> J{Are you adding a new module?}
    J -->|Yes| K[[Workflow C: Add New Module (Add skill prompt only)]]

    C --> L{Are you adding a new pathway?}
    L -->|Yes| M[[Workflow D: Add New Pathway]]

    C --> N{Are you adding lessons or tutorials?}
    N -->|Yes| O[No Skill Bundles action needed<br/>(Do not add to bundles)]

    %% Updating Standards / Tests branch
    D --> P{Which situation applies?}
    P -->|New or revised standards| Q[[Workflow E: Map New / Revised Standards]]
    P -->|New or revised tests| R[[Workflow F: Update Test Alignments]]
    P -->|Align recently released content| S[[Workflow G: Align New Content to Standards]]
    P -->|Broaden coverage across states/grades| T[[Workflow H: Add New Grade-Level Mappings]]

    D --> U[Note: No Skill Bundles action for<br/>Benchmarks, Planning Diagnostics, or Mastery Filters]

    %% Maintenance branch
    F --> V[[Workflow I: Retire or Correct a Bundle<br/>Use only for accidental/incorrect bundles]]
