# Evaluación: Braulio César Nava Zamora
**Rama:** `feature/braulio-nava` | **PR(s):** #1 (feature/braulio-nava → main, merged por el alumno), #4 (feature/braulio-nava → develop, merged por el instructor) | **Archivo:** `participantes/braulio_nava.md` | **Evidencia:** `evidencia/examen_braulio_cesar.txt`

## Calificación
| Criterio | Pts máx | Obtenidos | Evidencia (sha / PR / línea de terminal) |
|---|---|---|---|
| 1. Rama desde develop reciente y nomenclatura | 10 | 9 | El primer commit (`497b4da`) tiene como padre a `615b5ba`, que era la punta de develop, y el nombre es correcto. La creación de la rama y el `fetch` previo no aparecen porque la evidencia empieza a la mitad (−1, no verificable). El upstream quedó en `origin/develop` (L3), pero no se penaliza (decisión del instructor). Además creó y borró una rama con error de dedo, `feature/braulip-nava` (L118). |
| 2. Archivo, formato y código del día | 15 | 15 | Ruta y nombre correctos (5/5). Tiene título, las 5 secciones y 5 aprendizajes (5/5). El código del día está presente en la versión final (5/5). Los marcadores de conflicto que conserva el archivo venían en el commit `Cambio` del instructor (`0f2d58b`). Por **decisión del instructor** no se penalizan, porque el alumno sí bajó e integró ese cambio. |
| 3. ≥5 commits con mensaje claro | 15 | 15 | Hay 5 commits de sección con mensajes que se entienden: `497b4da`, `9c67fa3`, `35d8a3f`, `3222955` y `b8d09ae`, más `0bf3ef3` "Fase 3" (adicional, poco descriptivo). **Decisión del instructor:** la convención `feat:`/`docs:` del README no se toma en cuenta. |
| 4. `borrador.txt` fuera del PR | 10 | 5 | `497b4da` agregó `participantes/borrador.txt` y `a3590ff` lo borró desde la web ("jeje, esto no tenía que ir aquí"). Aplica la decisión 4: crédito parcial. Después se conservó localmente como *untracked* (L233, L472, L512, L568). |
| 5. Rama subida (7) + PR a develop (8) | 15 | 10 | Rama subida (7/7) y PR #4 hacia develop abierto por BN505982 (8/8). Restas: PR #1 hacia **main** con merge propio en 12 s (−3) y commit directo en `main` `f42f663` "Delete participantes/braulio_nava.md", hecho desde la web (−2). |
| 6. Integración del cambio del instructor | 10 | 10 | L543 `git pull origin` → `b8d09ae..0f2d58b feature/braulio-nava` Fast-forward. Después hizo el commit `0bf3ef3` y el push sin `--force` (L628 `0f2d58b..0bf3ef3`). El PR #4 se creó a las 13:45, después de integrar el cambio. |
| 7. Limpieza de rama local | 5 | 0 | No limpió la rama después del PR. El `git branch -D feature/braulio-nava` (L326) fue a mitad de la práctica para salir de una divergencia, no como limpieza final, y descartó el commit local `308fdf7`. |
| 8. Respuestas de razonamiento | 15 | 9 | Cuerpo del PR #4: Q1 2, Q2 3, Q3 1, Q4 3, Q5 0 (detalle abajo). |
| 9. Historial gráfico | 5 | 5 | L655 `git log --graph --oneline --all` muestra `0f2d58b Cambio` integrado y `0bf3ef3` encima. El PR #4 incluye 2 imágenes. |
| + Conflicto en `CONTRIBUTORS.md` | +10 | 0 | No hay commits que toquen `CONTRIBUTORS.md`. |
| **Total** | 100 (+10) | **78** | |

## Hallazgos
- **Commits analizados**

  | sha | autor | mensaje | ¿Prefijo? (no se evalúa) |
  |---|---|---|---|
  | `497b4da` | Braulio Nava | "Title & General Data" | No. Además incluyó `borrador.txt`. |
  | `a3590ff` | Braulio (web) | "Delete participantes/borrador.txt" | — (corrección) |
  | `9c67fa3` | Braulio Nava | "experiencia" | No |
  | `35d8a3f` | Braulio Nava | "Herramientas que utilizo" | No |
  | `3222955` | Braulio Nava | "aprendizajes del curso" | No |
  | `b8d09ae` | Braulio Nava | "Objetivos con Github" | No |
  | `0f2d58b` | instructor | "Cambio" | Se ignora |
  | `0bf3ef3` | Braulio Nava | "Fase 3" | No, y el mensaje no es claro |
  | `2831a3e` / `f42f663` | Braulio (web) | merge del PR #1 y borrado de su archivo | Hechos directamente en `main` |

- **PRs analizados**
  - #1 → `main`: merge propio. Archivo neto: `braulio_nava.md`. Sus commits incluyen el alta y la baja de `borrador.txt`.
  - #4 → `develop`: archivo `braulio_nava.md`, incluye respuestas y 2 imágenes.
- **Respuestas (PR #4)**
  1. "git pull origin = git fetch + git merge, o git fetch": el comando es correcto. La justificación ("jalar cambios del remoto") es incompleta porque no explica que las referencias remotas solo se actualizan con fetch. **2/3**
  2. `git status` y luego `git add <archivo deseado>`: **3/3**
  3. "fetch → push → merge": el orden es incorrecto, porque publica antes de integrar. **1/3**
  4. `git branch` (el asterisco marca la rama actual) y `git switch <rama>`: **3/3**
  5. "No sé, quizás que ya lo borraste…": incorrecta. **0/3**
- **Hechos clave de la terminal**
  - Varios push rechazados (non-fast-forward) porque había borrado `borrador.txt` desde la web.
  - Lo resolvió borrando la rama local con `-D` y recreándola desde `origin/feature/braulio-nava` (L357).
  - Usó `git add .` en L401 y L425; después pasó a `git add participantes/braulio_nava.md`, que es la práctica correcta.
- **Discrepancias**
  - La terminal no muestra la resolución de los marcadores de conflicto. El commit del instructor `0f2d58b` ya traía los marcadores y "Fase 3" los dejó (incluso agregó líneas `>>>>`).
  - La versión final en `develop` contiene esos marcadores. No se penaliza (decisión del instructor), pero hay que limpiarlos.
- **Violaciones a reglas:** PR a `main` con merge propio, commit directo en `main` (`f42f663`) y `borrador.txt` commiteado (corregido).

## Retroalimentación
- **Fortalezas**
  - Integró correctamente el cambio del instructor con `git pull` antes del último commit y del PR.
  - Abrió el PR hacia develop con respuestas y capturas.
  - Corrigió el uso de `git add .` y pasó a agregar archivos por ruta.
- **Áreas de mejora**
  - Resolver los conflictos eliminando todos los marcadores antes de hacer commit. Revisar con `git diff --check` y `git grep -n "<<<<<<<\|>>>>>>>"`.
  - No abrir PRs ni hacer commits en `main`. El flujo es `feature/* → develop`, y las correcciones se hacen en la rama feature: `git rm --cached participantes/borrador.txt` → `git commit` → `git push origin feature/braulio-nava`.
  - Usar mensajes descriptivos en todos los commits (evitar "Fase 3") y repasar el orden `git fetch --all` → `git merge origin/develop` → `git push origin <rama>`.
