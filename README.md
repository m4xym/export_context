# Agent Context

A lightweight CLI utility for exporting repositories into structured Markdown snapshots for AI-assisted and agentic software development.

Designed to provide coding agents with repository context without requiring direct filesystem or GitHub access.

## Features

- Full and selective repository exports.
- File, directory and glob-based selection.
- Automatic inclusion of applicable `AGENTS.md` files.
- Git metadata and `.gitignore` support.
- SHA-256 checksums and file metadata.
- Dynamic Markdown code fences.
- Binary file and common sensitive file exclusion.
- Support for Git and non-Git projects.

## Installation

Requires Python 3.9+.

Using `uv`:

```bash
uv sync
```

Alternatively:

```bash
python -m venv .venv
source .venv/bin/activate
pip install "pathspec>=0.12.1"
```

## Configuration

Create a `context.txt` file. The first non-comment line specifies the project directory. Subsequent lines optionally specify which files to export.

### Full snapshot

Specify only the project directory to export all eligible files:

```text
~/Projects/my-project
```

### Partial snapshot

Specify individual files, directories or glob patterns:

```text
~/Projects/my-project

# Configuration
pyproject.toml
compose.yaml

# Source code
src/**/*.py

# Documentation
docs/

# Tests
tests/test_main.py
```

All selectors are relative to the project directory. Empty lines and comments are ignored.

## Usage

Generate a snapshot:

```bash
uv run export_context.py
```

By default, the script reads `context.txt` and generates `snapshot.md`.

Specify custom input and output paths:

```bash
uv run export_context.py \
    -i context.txt \
    -o snapshot.md
```

Display available arguments:

```bash
uv run export_context.py --help
```

## Snapshot Structure

```text
snapshot.md
├── Repository Snapshot
├── Metadata
├── Snapshot Instructions
├── File Selection
├── Project Structure
├── Skipped Files
└── Selected Files
    ├── AGENTS.md
    ├── README.md
    ├── pyproject.toml
    └── ...
```

Each exported file includes its repository-relative path, byte size, SHA-256 checksum, final newline status and syntax-highlighted contents.

## Agentic Development Workflow

1. Configure the desired repository context.
2. Generate `snapshot.md`.
3. Upload the snapshot to an AI assistant or coding agent.
4. Provide a task specification.
5. Review and integrate the resulting changes.
6. Regenerate the snapshot when necessary.

## Limitations

- Snapshots represent repository state at export time.
- Binary files, symbolic links and non-UTF-8 files are excluded.
- Sensitive filename filtering does not guarantee secret detection.
- Partial snapshots may omit files required for execution and testing.

Always review snapshots before uploading them to external services.
