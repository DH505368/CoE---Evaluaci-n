# Evaluación: Rosa Isela Sánchez Buendía
**Rama:** `feature/rosa-sanchez` | **PR(s):** #8 (feature/rosa-sanchez → develop, **abierto y con merge por el instructor**) | **Archivo:** `participantes/rosa_sanchez.md` | **Evidencia:** `evidencia/examen_rosa_isela.txt` | **GitHub:** `RS505035`

## Calificación
| Criterio | Pts máx | Obtenidos | Evidencia (sha / PR / línea de terminal) |
|---|---|---|---|
| 1. Rama desde develop reciente y nomenclatura | 10 | 9 | En L20, `git checkout -b feature/rosa-sanchez origin/develop` desde `615b5ba` (punta de develop), con nombre correcto. Revisó `git branch -r`, pero no hizo `fetch` antes (−1). El upstream `origin/develop` no se penaliza (decisión del instructor). |
| 2. Archivo, formato y código del día | 15 | 15 | Ruta y nombre correctos, con las 5 secciones de la plantilla. El código del día está presente en la versión final (rama y develop). **Decisión del instructor:** el contenido escrito no se evalúa, solo el uso de comandos, así que las secciones vacías no restan. |
| 3. ≥5 commits con mensaje claro | 15 | 15 | Hay 5 commits propios sobre su archivo: `6777ae9`, `04700d2`, `bdd35d9`, `a8c777d`, `09aa6dc`. Los mensajes tienen errores de dedo (`fese_2_…`), pero se entienden. **Decisión del instructor:** la convención `feat:`/`docs:` del README no se toma en cuenta. |
| 4. `borrador.txt` fuera del PR | 10 | 10 | `borrador.txt` aparece como *untracked* en la raíz en todos los `git status`. No está en ningún commit. |
| 5. Rama subida (7) + PR a develop (8) | 15 | 7 | Rama subida en L336 (`* [new branch] feature/rosa-sanchez`). El PR #8 lo abrió el instructor (decisión 5), así que no suma los 8 pts del PR. |
| 6. Integración del cambio del instructor | 10 | 2 | Usó el comando correcto, `git pull origin feature/rosa-sanchez` (L363 y L395), y detectó `09aa6dc..ae8307e`. El pull falló por cambios locales sin commit y ella no lo resolvió. El cambio nunca se integró localmente y no volvió a publicar. El `git pull --rebase` (L548) y lo que pasó después fue apoyo del instructor para limpiar su árbol, así que no se considera. |
| 7. Limpieza de rama local | 5 | 0 | No hay `git branch -d`. |
| 8. Respuestas de razonamiento | 15 | 0 | El PR #8 no tiene cuerpo y no hay respuestas en la terminal ni en el archivo. |
| 9. Historial gráfico | 5 | 0 | Solo ejecutó `git log` lineal; no hay `--graph` ni captura. |
| + Conflicto en `CONTRIBUTORS.md` | +10 | 0 | No hay commits que toquen `CONTRIBUTORS.md`. |
| **Total** | 100 (+10) | **58** | |

## Hallazgos
- **Commits analizados**

  | sha | autor | mensaje | contenido real | ¿Prefijo? (no se evalúa) |
  |---|---|---|---|---|
  | `6777ae9` | Rosa | "fese_2_agreguenota experiencia" | crea el archivo con Datos generales **vacíos** | No |
  | `04700d2` | Rosa | "fese_2_agregue herramiento que utilizo" | agrega Experiencia vacía | No |
  | `bdd35d9` | Rosa | "fese_2_agregue_aprendizaje" | agrega Herramientas vacías | No |
  | `a8c777d` | Rosa | "fese_2_agregue_objetivos" | agrega Aprendizajes vacíos | No |
  | `09aa6dc` | Rosa | "fese_2_me_falto_agregar_mi_infor_perosnal_perdon_ya_la_agregue" | agrega Objetivos (con contenido) | No |
  | `ae8307e` | instructor | "Cambio" | — | Se ignora |
  | `3582f16` → `c74ae3d` | Rosa | "12313" | completa sus datos personales | Solo local, nunca se publicó |

- **PRs analizados:** #8 → develop, abierto por DH505368, sin cuerpo. Archivo: `rosa_sanchez.md`.
- **Hechos clave de la terminal**
  - Intentó hacer commit sin `git add` ("estoy_estresada_porfavor_ayuda", "fase_2_agreue_experiencia"); Git respondió "nothing added to commit".
  - Hubo un desfase constante: hacía `git add` y luego seguía editando, así que cada commit guardaba el estado anterior. Esto explica que los mensajes no coincidan con el contenido y que el archivo final quede vacío.
  - Al hacer push en L336 dejó cambios en *staged* sin commit (sus datos personales). Por eso el remoto no los tiene.
  - Hubo errores de bloqueo de OneDrive (`.git/index.lock`, `.git/rebase-merge`) durante el `pull --rebase` con el que la apoyó el instructor. No se considera para la calificación.
- **Discrepancias:** el mensaje del commit `09aa6dc` dice "ya la agregué" (la información personal), pero el contenido del commit no la incluye. La información solo existe en el commit local `c74ae3d`, que no se publicó.
- **Violaciones a reglas:** ninguna (no hubo push a develop/main ni PR a main).

## Retroalimentación
- **Fortalezas**
  - Creó la rama desde `origin/develop` con el nombre correcto.
  - Mantuvo `borrador.txt` fuera de todos los commits.
  - Identificó el comando correcto para traer el cambio de su rama remota (`git pull origin feature/rosa-sanchez`).
- **Áreas de mejora**
  - Guardar el archivo y luego ejecutar `git add` y `git commit` sin editar en medio. Antes de cada commit, revisar con `git status` y `git diff --staged` que el contenido corresponda al mensaje.
  - Si un `pull` falla por cambios locales, primero hacer commit de esos cambios (`git commit -m "agrega datos generales"`), o usar `git stash` → `git pull origin feature/rosa-sanchez` → `git stash pop`. Después, `git push origin feature/rosa-sanchez`.
  - Usar mensajes descriptivos y sin errores (`agrega sección Experiencia`), abrir el PR hacia `develop` ella misma con las respuestas, y revisar el historial con `git log --oneline --graph --all`.
