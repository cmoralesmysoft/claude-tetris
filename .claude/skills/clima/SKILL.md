---
name: clima
description: Obtiene el clima actual y el pronóstico local (o de una ciudad indicada) usando wttr.in. Úsalo cuando el usuario pida el clima, la temperatura, si lloverá, o el pronóstico.
---

# Clima local

Obtiene el clima sin API key usando `wttr.in`.

## Uso

Argumento opcional: ciudad (ej. `Madrid`, `Lima`). Si no se indica, la ciudad por defecto es **Ancud, Chiloé (Chile)**.

## Pasos

1. Ubicación: usa el argumento si existe; si no, usa `Ancud,Chile`.
2. Clima actual (una línea compacta):
   - PowerShell/Bash: `curl -s "https://wttr.in/<CIUDAD>?format=3"`
   - Sin ciudad (por defecto): `curl -s "https://wttr.in/Ancud,Chile?format=3"`
   - Codifica espacios en la ciudad como `+` (ej. `Buenos+Aires`).
3. Pronóstico de 3 días (solo si lo piden):
   `curl -s "https://wttr.in/<CIUDAD>?T"` (por defecto `Ancud,Chile`)
4. Si wttr.in no responde o devuelve error, dilo y no inventes datos.

## Formato de respuesta

Muy conciso, en español, sin rodeos:

```
📍 Ciudad — Temp °C (sensación X °C) · Condición · Humedad X% · Viento X km/h
```

Si pidieron pronóstico, una línea por día: `Día: min/max °C, condición, prob. lluvia X%`.

## Notas

- No guardes la ubicación del usuario en archivos del proyecto.
- Nunca incluyas credenciales en la URL.
