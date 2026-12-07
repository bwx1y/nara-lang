> [← 5. Tata Bahasa & Sintaks](README.md) · Spesifikasi Nara v0.1.0

# A. Impor Modul (Gaya TypeScript)

Simbol yang diimpor dapat langsung digunakan tanpa prefiks nama file/package. Mendukung alias (`as`) dan *wildcard* folder (`/*`).

```text
import { User } from "models/user"
import { User as ModelUser } from "models/user"     # Alias untuk mencegah bentrok nama
import { User, Admin } from "models/*"              # Transpiler memindai folder src/models/ & mengimpor simbol terkait
```
