# `folderflow classify`

Main command to execute the organizing workflow.

## Arguments
| Flag | Description |
|------|-------------|
| `--source` | Source directory to process |
| `--dest` | Destination mapping (type=directory) |
| `--regroup` | Create a central folder with symlinks/hard links to all moved files |
| `--dry-run` | Preview without moving files |

### Examples

```bash
folderflow classify --source ./Photos --dest images=./Images
