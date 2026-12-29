# Commons

Common resources for projects in this organization, including reusable Task definitions for Gradle-based Java projects.

## Contents

- **Taskfile.gradle.yml** - Reusable Gradle build tasks
- **Taskfile.datapack.yml** - Minecraft datapack management tasks
- **Taskfile.mod.yml** - Mod versioning and release management tasks

## Usage

Add to your project's `Taskfile.yml`:

```yaml
version: "3"

includes:
  gradle: https://github.com/syren-dev-tech/commons.git//Taskfile.gradle.yml?ref=main
```

Then use tasks like:

```sh
task gradle:build
task gradle:test
task gradle:clean
```

> See [USAGE.md](./USAGE.md) for complete documentation and examples.
