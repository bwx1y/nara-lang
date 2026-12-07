> [← 5. Grammar & Syntax](README.md) · Nara Specification v0.1.0

# A. Module Imports (TypeScript style)

Imported symbols are usable directly, without a file/package name prefix. Aliases (`as`) and folder *wildcards* (`/*`) are supported.

```text
import { User } from "models/user"
import { User as ModelUser } from "models/user"     # Alias to prevent name clashes
import { User, Admin } from "models/*"              # Transpiler scans src/models/ & imports the matching symbols
```
