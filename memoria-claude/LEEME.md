# Memoria de Claude Code

Copia de la memoria que Claude Code guarda fuera del repo
(`%USERPROFILE%\.claude\projects\D--Projects-GestionaMeV2\memory\`), guardada el
26/12/2026 antes de formatear el equipo. Sin secretos: como mucho dice dónde
están, nunca su valor.

Para restaurarla en el equipo nuevo, con el repo en la misma ruta:

```powershell
$destino = "$env:USERPROFILE\.claude\projects\D--Projects-GestionaMeV2\memory"
New-Item -ItemType Directory -Force $destino | Out-Null
Copy-Item .\memoria-claude\*.md $destino -Exclude LEEME.md
```

Si el repo va a otra ruta, la carpeta se llama como esa ruta con `:`, `\`,
los espacios y los caracteres no ASCII cambiados por `-`.
