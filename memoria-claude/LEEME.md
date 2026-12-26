# Memoria de Claude Code

Copia de la memoria que Claude Code guarda fuera del repo
(`%USERPROFILE%\.claude\projects$clave\memory\ y los caracteres raros cambiados por `-`):

```powershell
$destino = "$env:USERPROFILE\.claude\projects$clave\memory"
New-Item -ItemType Directory -Force $destino | Out-Null
Copy-Item .\memoria-claude\*.md $destino -Exclude LEEME.md
```
