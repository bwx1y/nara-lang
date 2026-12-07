> [← Table of Contents](README.md) · Nara Specification v0.1.0

# 2. Project Structure, Configuration & CLI Workflow

## Standard Folder Structure

When a project is initialized (`nara init my_app`), the base skeleton contains `config.yaml` and `src/`. The `command/` folder is created dynamically when a sub-command is added.

```text
my_app/
├── config.yaml            # Project metadata (module name, version, Go target)
├── src/                   # Main application source code
│   ├── main.nara          # Main entry point (must contain pub class Main { pub func run(args: []str) })
│   └── models/            # One folder = one Go package (files may reference each other freely)
│       ├── user.nara      # Standalone module (imported from "models/user" or "models/*")
│       └── admin.nara     # Standalone module
├── command/               # (Created automatically by `nara add command`)
│   └── migrate.nara       # Project sub-command (lowercase filename, PascalCase class required)
└── build/                 # Single binary output
    └── my_app
```

## Configuration Schema (`config.yaml`)

```yaml
name: my_app
version: 0.1.0
go_version: "1.27.4"
entry: src/main.nara
dependencies: {}
```

## Standard CLI Commands

| Command | Function |
| :--- | :--- |
| `nara init <name>` | Creates a new project skeleton (`config.yaml` and `src/main.nara`). |
| `nara run` | Compiles the project into a temporary folder and executes it immediately. |
| `nara build` | Compiles `src/` and `command/` into a **single binary file** in `build/`. |
| `nara add command <name>` | Creates the `command/` folder (if absent) and generates a `command/<name>.nara` template containing `pub class <PascalCaseName>`. |

## Main Entry Point Contract (`src/main.nara`)

The main entry point is standardized to accept CLI arguments (`args: []str`), consistent with the sub-command contract:

```text
pub class Main {
    pub func run(args: []str) {
        printLn("Application is running")
    }
}
```

## Sub-Command Contract & Execution Mechanism (`command/`)

* Filenames inside `command/` are lowercase, matching the sub-command name (e.g. `command/migrate.nara`).
* The `class` name inside must be **PascalCase**, following the class naming rule (e.g. `pub class Migrate`).
* Example output of `nara add command migrate`:

  ```text
  pub class Migrate {
      pub func run(args: []str) {
          # Migrate command logic goes here
      }
  }
  ```

* When the binary runs with a sub-command argument (`./my_app migrate`), the CLI *router* automatically instantiates `Migrate` and calls `run(os.Args[2:])`. With no sub-command, the program calls `Main.run(os.Args[1:])`.
