---
# VAULT BLUEPRINT — read by sync automation tools
# Edit the hierarchy section to match where this project sits in your Obsidian vault.
# The script will build the full destination path by joining base_folder + hierarchy.
# If any folder in the path does not exist in the vault, the script will create it.

vault:
  base_folder: "01 - Projects"
  hierarchy:
    - "EcoTwin"
    - "Prototype Phase"
    - "Field Node Firmware"
    - "AgroNode-FW"

sync:
  - source_folder: "Report"
    vault_folder: "Report"
    include: "*.md"
    exclude_patterns:
      - "*.local.md"

  - source_folder: "lessonsLearned"
    vault_folder: "Lessons Learned"
    include: "*.md"
    exclude_patterns:
      - "*.local.md"
---

# Vault Blueprint — AgroNode-FW

This file tells automation scripts where to copy project documents into the Obsidian vault.
It is machine-readable (YAML frontmatter) and human-readable (this section).

---

## Resolved Vault Path

With the hierarchy above, the sync script will copy documents to:

```
{vault_root}/
  01 - Projects/
    EcoTwin/
      Prototype Phase/
        Field Node Firmware/
          AgroNode-FW/
            Report/
              ← files from this project's Report/ folder land here
            Lessons Learned/
              ← files from this project's lessonsLearned/ folder land here
```

---

## How It Works

A sync script reads the YAML frontmatter above and:

1. Builds the destination path in the vault:
   ```
   {vault_root} / {base_folder} / {hierarchy[0]} / {hierarchy[1]} / ... / {source_folder}
   ```

2. Creates any missing folders along the path.

3. Copies all `.md` files from each `source_folder` into the corresponding `vault_folder`,
   skipping files that match `exclude_patterns`.

---

## Sync Folders

| Source (project folder) | Destination (vault subfolder) | What goes here |
|------------------------|------------------------------|----------------|
| `Report/`              | `Report/`                    | Technical reports, test results, architecture summaries |
| `lessonsLearned/`      | `Lessons Learned/`           | Post-mortems, retrospectives, bug analyses |

---

## Machine-Readable Fields Reference

| Field | Type | Description |
|-------|------|-------------|
| `vault.base_folder` | string | Top-level folder in the Obsidian vault where all projects live |
| `vault.hierarchy` | list of strings | Ordered folder names from root to this project |
| `sync[].source_folder` | string | Folder in this project repo to copy from |
| `sync[].vault_folder` | string | Subfolder name to create under the project path in the vault |
| `sync[].include` | glob string | File pattern to copy (typically `*.md`) |
| `sync[].exclude_patterns` | list of globs | Files to skip (machine-specific or secret files) |
