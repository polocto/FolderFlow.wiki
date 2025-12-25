FolderFlow is primarily configured and executed using a **YAML configuration file**.  
The configuration file fully defines where files come from, how they are filtered, where they go, and how they are processed.

# Basic Workflow

1. Create a configuration file (for example: `config.yaml`)
2. Define source directories
3. Define destination directories, filters, and strategies
4. (Optional) Define a regroup directory
5. Run FolderFlow using the configuration file

# Typical Execution

From the project root:

```bash
folderflow run --config config.yaml
```
FolderFlow will:
* Scan the configured source directories
* Match files using filters
* Move files to the appropriate destinations
* Preserve directory structure according to the selected strategy
* Optionally regroup processed files

# Configuration-Driven Design

All processing logic lives in the configuration file:
* No hardcoded paths
* No manual sorting
* Safe and repeatable execution

Re-running FolderFlow with the same configuration is idempotent and will not duplicate work.

