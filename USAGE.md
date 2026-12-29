# Commons Taskfiles

Common Task definitions for Gradle-based Java projects in this organization. These Taskfiles provide reusable build tasks that can be imported into remote projects.

## Overview

This repository contains three main Taskfiles designed to be **generic, reusable, and project-agnostic**:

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

**Mod versioning and publishing** - Version control and release management for mods

| Task | Description |
|------|-------------|
| `mod:bump-version` | Bump the mod_version in gradle.properties (TYPE: patch, minor, or major) |
| `mod:release` | Create a git tag for the current mod version |
| `mod:publish:tag` | Push git tag to remote repository |
| `mod:build` | Build the mod jar for the configured loader (default: neoforge) |
| `mod:publish:build` | Publish build artifacts to Maven local repository |
| `mod:update-dep` | Update a dependency from local Maven repository |
| `mod:sync-library` | Sync a library to its latest version from local Maven |

## Architecture: Generic Commons + Project-Specific Wrappers

This commons repository provides **generic, parameter-driven tasks** that work across all projects. Projects define their own **convenience wrapper tasks** for the specific libraries they use.

```
┌─────────────────────────────────────┐
│   Your Project's Taskfile.yml       │
│                                     │
│  tasks:                             │
│    sync-slml:                       │  ← Your convenience wrapper
│      cmds:                          │
│        - task: mod:sync-library     │
│          vars:                      │
│            LIBRARY_NAME: SLML       │
│            LOADER: neoforge         │
│            ...                      │
└─────────────────────────────────────┘
              ↑ includes
              │
┌─────────────────────────────────────┐
│   Commons Taskfile.mod.yml          │
│                                     │
│  tasks:                             │
│    sync-library:                    │  ← Generic task
│      desc: Sync any library         │
│      Takes parameters:              │
│        - LIBRARY_NAME               │
│        - LOADER                     │
│        - ARTIFACT_ID                │
│        - PROPERTY_NAME              │
│        - ARTIFACT_GROUP_ID (opt.)   │
│        - VERSION_FILTER (opt.)      │
└─────────────────────────────────────┘
```

**Why this design?**
- Commons stays lean and generic
- Each project documents its dependencies
- Easy to add new libraries (define one wrapper task)
- No maintenance burden on commons when you add a new library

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

**For Mod projects:**
```yaml
version: "3"
includes:
  mod: https://github.com/syren-dev-tech/commons.git//Taskfile.mod.yml?ref=main

tasks:
  my-release:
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

Tasks from included Taskfiles use the namespace prefix:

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

Many tasks accept arguments via variables:

**Gradle tasks:**
- `gradle:build ARGS="--info"` - Pass additional Gradle arguments
- `gradle:test ARGS="--tests MyTest"` - Run specific tests

**Mod version tasks:**
- `mod:bump-version TYPE=patch` - Bump patch version (default)
- `mod:bump-version TYPE=minor` - Bump minor version
- `mod:bump-version TYPE=major` - Bump major version

**Mod dependency tasks:**
- `mod:update-dep PROPERTY_NAME=lib_version ARTIFACT_ID=my_lib` - Update dependency (uses default group: tech.syren-dev)
- `mod:update-dep PROPERTY_NAME=lib_version ARTIFACT_ID=my_lib ARTIFACT_GROUP_ID=com.example` - Update dependency with custom group

## Library Synchronization

### Understanding mod:sync-library

The commons provides `mod:sync-library` - a generic task to sync **any library by name and loader**. It's designed to work with:
- Any library name (SLML, MixinExtras, Architectury, etc.)
- Any mod loader (neoforge, fabric, forge, quilt, custom)
- Any Maven group (tech.syren-dev.lib, com.github.*, custom organizations)

**Parameters:**

| Parameter | Required | Example | Purpose |
|-----------|----------|---------|---------|
| `LIBRARY_NAME` | Yes | SLML | Display name for messages |
| `LOADER` | Yes | neoforge | Mod loader identifier |
| `ARTIFACT_ID` | Yes | slml_neoforge | Maven artifact ID |
| `PROPERTY_NAME` | Yes | slml_neoforge_version | Property name in gradle.properties |
| `ARTIFACT_GROUP_ID` | No | tech.syren-dev.lib | Maven group (default: tech.syren-dev) |
| `VERSION_FILTER` | No | -beta | Optional version filter pattern |

### Define Project-Specific Library Wrapper Tasks

In your project's `Taskfile.yml`, define simple wrapper tasks for each library your project uses:

```yaml
version: "3"
includes:
  mod: https://github.com/syren-dev-tech/commons.git//Taskfile.mod.yml?ref=main

tasks:
  # SLML Library Sync
  sync-slml:
    desc: Sync SLML library for neoforge
    cmds:
      - task: mod:sync-library
        vars:
          LIBRARY_NAME: SLML
          LOADER: neoforge
          ARTIFACT_ID: slml_neoforge
          PROPERTY_NAME: slml_neoforge_version
          ARTIFACT_GROUP_ID: tech.syren-dev.lib

  # Optional: SLML Beta Versions
  sync-slml-beta:
    desc: Sync SLML library for neoforge (beta versions only)
    cmds:
      - task: mod:sync-library
        vars:
          LIBRARY_NAME: SLML
          LOADER: neoforge
          ARTIFACT_ID: slml_neoforge
          PROPERTY_NAME: slml_neoforge_version
          ARTIFACT_GROUP_ID: tech.syren-dev.lib
          VERSION_FILTER: "-beta"

  # Orchestrate all library updates
  update-dependencies:
    desc: Update all project libraries
    deps:
      - sync-slml
    cmds:
      - git add gradle.properties
      - git commit -m "chore: update dependencies"
```

Then use in your project:

```bash
task sync-slml              # Update SLML to latest
task sync-slml-beta         # Update SLML to latest beta
task update-dependencies    # Update all libraries
```

### Complete Project Example

Here's a complete `Taskfile.yml` with multiple libraries:

```yaml
version: "3"

includes:
  mod: https://github.com/syren-dev-tech/commons.git//Taskfile.mod.yml?ref=main

# Project-specific library sync tasks
tasks:
  # Library 1: SLML (organization library)
  sync-slml:
    desc: Sync SLML library for neoforge
    cmds:
      - task: mod:sync-library
        vars:
          LIBRARY_NAME: SLML
          LOADER: neoforge
          ARTIFACT_ID: slml_neoforge
          PROPERTY_NAME: slml_neoforge_version
          ARTIFACT_GROUP_ID: tech.syren-dev.lib

  # Library 2: MixinExtras (external library)
  sync-mixinextras:
    desc: Sync MixinExtras library
    cmds:
      - task: mod:sync-library
        vars:
          LIBRARY_NAME: MixinExtras
          LOADER: neoforge
          ARTIFACT_ID: mixinextras
          PROPERTY_NAME: mixinextras_version
          ARTIFACT_GROUP_ID: com.github.llamalad7

  # Library 3: Another org library for Fabric
  sync-mylib-fabric:
    desc: Sync MyLib for fabric loader
    cmds:
      - task: mod:sync-library
        vars:
          LIBRARY_NAME: MyLib
          LOADER: fabric
          ARTIFACT_ID: mylib_fabric
          PROPERTY_NAME: mylib_fabric_version
          ARTIFACT_GROUP_ID: tech.syren-dev.lib

  # Convenience: Update all libraries at once
  update-libraries:
    desc: Update all project libraries to latest versions
    deps:
      - sync-slml
      - sync-mixinextras
      - sync-mylib-fabric
    cmds:
      - git add gradle.properties
      - git commit -m "chore: update dependencies"

  # Build and release workflow
  release:
    desc: Build, publish, and tag a release
    deps:
      - mod:build
      - mod:publish:build
      - mod:bump-version TYPE=patch
      - mod:release
      - mod:publish:tag
    cmds:
      - echo "Release complete!"
```

### Manual mod:sync-library Usage

You can also call `mod:sync-library` directly if you don't want to create a wrapper task:

```bash
# Sync SLML for neoforge
task mod:sync-library \
  LIBRARY_NAME=SLML \
  LOADER=neoforge \
  ARTIFACT_ID=slml_neoforge \
  PROPERTY_NAME=slml_neoforge_version \
  ARTIFACT_GROUP_ID=tech.syren-dev.lib

# Sync to beta versions only
task mod:sync-library \
  LIBRARY_NAME=SLML \
  LOADER=neoforge \
  ARTIFACT_ID=slml_neoforge \
  PROPERTY_NAME=slml_neoforge_version \
  ARTIFACT_GROUP_ID=tech.syren-dev.lib \
  VERSION_FILTER='-beta'

# Sync with custom organization
task mod:sync-library \
  LIBRARY_NAME=MixinExtras \
  LOADER=neoforge \
  ARTIFACT_ID=mixinextras \
  PROPERTY_NAME=mixinextras_version \
  ARTIFACT_GROUP_ID=com.github.llamalad7
```

### Version Filtering

Use `VERSION_FILTER` to find only versions matching a pattern:

```bash
# Beta versions only
task mod:sync-library ... VERSION_FILTER='-beta'

# Release candidates
task mod:sync-library ... VERSION_FILTER='-rc'

# Alpha versions
task mod:sync-library ... VERSION_FILTER='alpha'
```

### What Gets Updated

When you run a library sync task, it:

1. Queries the local Maven repository at `~/.m2/repository/`
2. Finds the latest matching version (optionally filtered)
3. Updates `gradle.properties` with the new version
4. Reports the before/after versions

**Example output:**
```
$ task sync-slml
Found SLML (neoforge): 1.2.3
Updated SLML (neoforge) from 1.0.0 to 1.2.3
```

Then use in `build.gradle` or `build.gradle.kts`:

```gradle
// build.gradle
libs.slml = "tech.syren-dev.lib:slml_neoforge:$slml_neoforge_version"

// build.gradle.kts
val slmlVersion: String by properties
libs.slml = "tech.syren-dev.lib:slml_neoforge:$slmlVersion"
```

## Troubleshooting

### "Library not found" error

**Problem:** `Error: Repository path not found: ...`

**Cause:** The library/version isn't in your local Maven repository.

**Solution:** Build and publish the library first:
```bash
cd path/to/library
task mod:build
task mod:publish:build
```

Then try syncing again.

### Version filter returns nothing

**Problem:** `Error: No versions found` even though you know versions exist.

**Cause:** No versions matching your filter exist, or the filter pattern doesn't match your version naming.

**Solution:** 
1. Check what versions exist:
   ```bash
   ls ~/.m2/repository/tech/syren-dev/lib/slml_neoforge/
   ```

2. Adjust your filter or omit it to get the latest of any version:
   ```bash
   # Get latest regardless of naming
   task sync-slml
   
   # Instead of this (if no -beta versions exist)
   task sync-slml-beta
   ```

### Property already exists

**Problem:** `gradle.properties` already has the property.

**Solution:** This is expected! The task will update it to the new version. It's not an error.

## Requirements

- **Task** (https://taskfile.dev/) - Version 3+
- **Gradle** - For Gradle and Mod tasks
- **Git** - For versioning and release tasks
- **zip/unzip** - For datapack packing tasks (macOS/Linux)
- **sed** - For gradle.properties manipulation

### Environment Setup

For Mod tasks to work properly, your project should have:

- `gradle.properties` file with:

```properties
mod_id=your_mod_id
mod_group_id=your.group.id
mod_version=1.0.0
```

## Remote Reference

Always use the `main` branch reference for stability:

```yaml
includes:
  mod: https://github.com/syren-dev-tech/commons.git//Taskfile.mod.yml?ref=main
```

Or pin to a specific tag/commit for maximum stability:

```yaml
includes:
  mod: https://github.com/syren-dev-tech/commons.git//Taskfile.mod.yml?ref=v1.0.0
```
