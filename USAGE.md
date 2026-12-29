# Commons Taskfiles

Common Task definitions for Java Gradle projects in this organization. These Taskfiles provide reusable build tasks that can be imported into remote projects.

## Overview

This repository contains three main Taskfiles:

### 1. Taskfile.gradle.yml

**Core Gradle tasks** - Standard operations for Gradle projects

| Task | Description |
|------|-------------|
| `gradle:stop-daemon` | Stop all running Gradle daemons |
| `gradle:clean` | Run Gradle clean in the project |
| `gradle:build` | Clean and build the project (no daemon) |
| `gradle:build-daemon` | Build the project with Gradle daemon enabled |
| `gradle:test` | Run all tests in the project |
| `gradle:check` | Run all checks (tests, linting, style verification) |
| `gradle:assemble` | Assemble the project (compile without running tests) |
| `gradle:publish` | Publish artifacts to configured repositories |
| `gradle:run` | Run the application (if applicable) |
| `gradle:refresh-deps` | Force refresh Gradle dependencies without running full build |
| `gradle:clear-build-cache` | Delete Gradle local build-cache |
| `gradle:clear-transforms` | Delete Gradle transform caches |
| `gradle:clear-all-caches` | Nuclear option - delete entire Gradle caches directory |

### 2. Taskfile.datapack.yml

**Minecraft datapack management** - Operations for datapack projects

| Task | Description |
|------|-------------|
| `datapack:pack-datapacks` | Zip each datapack folder under ./packs for distribution |
| `datapack:unpack-datapacks` | Extract all datapack zips from ./dist/packs to ./packs |
| `datapack:validate-datapacks` | Validate datapack structure (checks for pack.mcmeta) |
| `datapack:clean-packs` | Remove all packed datapacks from dist/packs |

### 3. Taskfile.mod.yml

**Mod versioning and publishing** - Version control and release management for Forge/NeoForge mods

| Task | Description |
|------|-------------|
| `mod:bump-version` | Bump the mod_version in gradle.properties (TYPE: patch, minor, or major) |
| `mod:release` | Create a git tag for the current mod version |
| `mod:publish:tag` | Push git tag to remote repository |
| `mod:build` | Build the mod jar for the configured loader (default: neoforge) |
| `mod:publish:build` | Publish build artifacts to Maven local repository |
| `mod:update-dep` | Update a dependency from local Maven (PROPERTY_NAME and ARTIFACT_ID required) |
| `mod:sync-latest-beta` | Update to the latest beta release version available in local Maven (SLML) |

## Usage

### Importing into your project

Add an `includes` section to your project's `Taskfile.yml`:

**For Gradle projects:**
```yaml
version: "3"
includes:
  gradle: https://github.com/syren-dev-tech/commons.git//Taskfile.gradle.yml?ref=main

tasks:
  my-task:
    deps:
      - gradle:build
    cmds:
      - echo "Building..."
```

**For Mod projects (includes Gradle automatically):**
```yaml
version: "3"
includes:
  mod: https://github.com/syren-dev-tech/commons.git//Taskfile.mod.yml?ref=main

tasks:
  release:
    deps:
      - mod:build
      - mod:publish:build
```

**For Datapack projects:**
```yaml
version: "3"
includes:
  datapack: https://github.com/syren-dev-tech/commons.git//Taskfile.datapack.yml?ref=main

tasks:
  distribute:
    deps:
      - datapack:validate-datapacks
      - datapack:pack-datapacks
```

### Calling included tasks

Tasks from included Taskfiles use the namespace prefix. For example:

```sh
# Gradle tasks
task gradle:build
task gradle:test
task gradle:check

# Datapack tasks
task datapack:pack-datapacks
task datapack:validate-datapacks

# Mod tasks
task mod:bump-version TYPE=minor
task mod:release
task mod:build
```

### Task Arguments

Many tasks accept arguments via variables. Examples:

**Gradle tasks:**
- `gradle:build ARGS="--info"` - Pass additional Gradle arguments
- `gradle:test ARGS="--tests MyTest"` - Run specific tests

**Mod tasks:**
- `mod:bump-version TYPE=patch` - Bump patch version (default)
- `mod:bump-version TYPE=minor` - Bump minor version
- `mod:bump-version TYPE=major` - Bump major version
- `mod:update-dep PROPERTY_NAME=slml_version ARTIFACT_ID=slml_neoforge` - Update dependency

## Requirements

- **Task** (https://taskfile.dev/) - Version 3+
- **Gradle** - For Gradle and Mod tasks
- **Git** - For versioning and release tasks
- **zip/unzip** - For datapack packing tasks (macOS/Linux)
- **sed** - For gradle.properties manipulation

### Environment Setup

For Mod tasks to work properly, your project should have:

- `gradle.properties` file with:
  - `mod_id=your_mod_id`
  - `mod_group_id=your.group.id`
  - `mod_version=1.0.0`

## Remote Reference

Always use the `main` branch reference for stability:

```yaml
includes:
  gradle: https://github.com/syren-dev-tech/commons.git//Taskfile.gradle.yml?ref=main
```

Or pin to a specific tag/commit for maximum stability:

```yaml
includes:
  gradle: https://github.com/syren-dev-tech/commons.git//Taskfile.gradle.yml?ref=v1.0.0
```

## Contributing

When adding or modifying tasks:

1. Ensure all tasks have clear descriptions
2. Test YAML syntax: `python3 -c "import yaml; yaml.safe_load(open('Taskfile.yml'))"`
3. Use consistent naming conventions for new namespaces
4. Document any new variables or prerequisites
5. Keep tasks focused and composable

## License

These Taskfiles are part of the organization's commons and are available to all projects.
