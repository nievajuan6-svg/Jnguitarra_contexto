---
name: reference-hooks-bash-python3-path
description: "Errores rojos \"hook failed\" en Claude Code de Juan: el plugin de Mercado Pago llama bash y python3; cómo quedó arreglado en el PATH de usuario"
metadata:
  node_type: memory
  type: reference
  originSessionId: 5e4bca24-876b-4485-a048-481aecae4397
  modified: 2026-12-15T21:47:38.733Z
---

El plugin Mercado Pago (sincronizado desde claude.ai, `~/.claude/plugins/synced/...`) corre en cada mensaje `bash check-version.sh` (UserPromptSubmit) y `python3 validate_mp_credentials.py` (PreToolUse). En esta PC `bash` y `python3` caían en los accesos falsos de `WindowsApps` (WSL y Tienda) y daban «hook failed».

**Arreglo (15/12/2026, PATH de usuario, sin admin):** `C:\Users\dell\.claude\py3\Scripts` (venv con `python3.exe`) y `C:\Program Files\Git\usr\bin` antes de `WindowsApps`. Solo lo ven los procesos nuevos: hay que cerrar y reabrir Claude Code. No tocar `C:\Python314` (pide admin).

**Why:** Juan vio «UserPromptSubmit hook failed» y «PreToolUse:Read hook failed» y pidió arreglarlo sin preguntar.
**How to apply:** si el error vuelve, probar `Get-Command bash, python3` con el PATH reconstruido desde el registro; no editar el plugin (se re-sincroniza).
