# Evaluación: Alexis Uriel Pompa Tejeda
**Rama:** `feature/alexis-pompa` | **PR(s):** #2 (feature/alexis-pompa → main, merged por el alumno), #3 (revert-2 → main, merged por el alumno), #6 (develop → main, abierto) | **Archivo:** `participantes/alexis-pompa.md` | **Evidencia:** `evidencia/examen_alexis_uriel.txt`

## Calificación
| Criterio | Pts máx | Obtenidos | Evidencia (sha / PR / línea de terminal) |
|---|---|---|---|
| 1. Rama desde develop reciente y nomenclatura | 10 | 5 | L66 `git switch -c feature/alexis-pompa origin/develop` desde `615b5ba` (punta de develop) y nombre correcto. No hubo `fetch` explícito antes (clon recién hecho, L58 `git branch -a`). El upstream quedó en `origin/develop` (L67), y eso provocó el push directo a develop (decisión 3). |
| 2. Archivo, formato y código del día | 15 | 15 | Ruta y nombre correctos (5/5). Tiene las 5 secciones; el contenido escrito no se evalúa (decisión del instructor) (5/5). El código del día está completo en la versión final de `origin/feature/alexis-pompa`, gracias a los commits del instructor `4975ada`, `8d48688` y `6d05bbd` (5/5). **Decisión del instructor:** se califica igual que José, porque el cambio sí está en su rama. El push directo a develop (`b479ce2`, sin el código del día) ya se penaliza en C1 y C5, así que no se descuenta aquí. En `main` el archivo fue eliminado por el revert (#3). |
| 3. ≥5 commits con mensaje claro | 15 | 15 | Hay 5 commits, uno por sección: `c8ffe8d`, `955b049`, `ca950b0`, `d6453d2`, `0323c5f`. Los mensajes son breves pero identifican la sección. **Decisión del instructor:** la convención `feat:`/`docs:` del README no se toma en cuenta. |
| 4. `borrador.txt` fuera del PR | 10 | 10 | `borrador.txt` aparece como *untracked* en todos los `git status` (L13, L75, L122…). No existe en ningún commit ni PR. |
| 5. Rama subida (7) + PR a develop (8) | 15 | 2 | Subió la rama con `git push origin HEAD` (L146). Restas: push directo a `develop` con `git push origin HEAD:develop` (L334, `615b5ba..b479ce2`) −3; PR #2 a **main** que él mismo hizo merge y luego revirtió con #3 −2. No abrió PR hacia develop (0/8). |
| 6. Integración del cambio del instructor | 10 | 1 | En L244 el `git fetch --all` mostró `0323c5f..6d05bbd feature/alexis-pompa` (el cambio del instructor). No lo integró: intentó `git pull origin/develop` (error, L265) y `git pull origin` (trajo develop, L271). Hizo el commit `Codigo` encima de `0323c5f`, el push fue rechazado (non-fast-forward) y terminó publicando en develop. Recibe 1 pt solo por haber detectado el cambio. |
| 7. Limpieza de rama local | 5 | 0 | No hay `git branch -d` en la evidencia. |
| 8. Respuestas de razonamiento | 15 | 0 | Ningún PR tiene cuerpo (#2, #3 y #6 en `null`). No hay respuestas en la terminal ni en el archivo. |
| 9. Historial gráfico | 5 | 0 | No hay `git log --graph` en la terminal ni imagen en PR. |
| + Conflicto en `CONTRIBUTORS.md` | +10 | 0 | Hizo el commit local `b5a78e9 "Contibutors"` en `main` (L368), pero el push fue rechazado y nunca llegó al remoto. No hubo resolución de conflicto. |
| **Total** | 100 (+10) | **48** | |

## Hallazgos
- **Commits analizados**

  | sha | autor | mensaje | ¿Prefijo? (no se evalúa) |
  |---|---|---|---|
  | `c8ffe8d` | AP505980 | "Datos generales" | No (sin prefijo) |
  | `955b049` | AP505980 | "Experiencia" | No |
  | `ca950b0` | AP505980 | "Herramienta" | No |
  | `d6453d2` | AP505980 | "Aprendizajes" | No |
  | `0323c5f` | AP505980 | "Objetivos" | No |
  | `b479ce2` | AP505980 | "Codigo" | No. Solo agrega `## El código del día` sin contenido y quedó directamente en `develop`. |
  | `4975ada`, `8d48688`, `6d05bbd` | instructor | "Cambio" | Se ignoran (decisión 2) |

- **PRs analizados**
  - #2: `feature/alexis-pompa → main`. Lo abrió y le hizo merge el alumno en 40 s. Archivo: `alexis-pompa.md`.
  - #3: revert de #2 hacia `main`. También lo abrió y le hizo merge el alumno. Eliminó `alexis-pompa.md` de main.
  - #6: `develop → main`, sigue abierto e incluye los 5 archivos de participantes.
  - Ninguno de los tres tiene respuestas.
- **Hechos clave de la terminal**
  - Intentos fallidos de push con sintaxis incorrecta (`git push feature/alexis-pompa`, `git push origin/feature/alexis-pompa`). Los resolvió con `git push origin HEAD`.
  - Usó `git add alexis-pompa.md` de forma selectiva y revisó `git status` antes de casi todos los commits.
  - `git pull origin HEAD:develop` (L344) movió la rama local `develop` a la punta de `origin/main`. Fue un uso incorrecto del refspec.
- **Discrepancias:** las notas iniciales (L1–L49) muestran "Your branch is up to date with 'origin/develop'" (L9). Esto confirma el upstream mal configurado.
- **Verificación del cambio del instructor (2026-12-07)**

  | Ubicación | ¿Tiene el texto del instructor? | Motivo |
  |---|---|---|
  | `origin/feature/alexis-pompa` | **Sí, completo** | Commits `4975ada`, `8d48688` y `6d05bbd` del instructor (2026-12-04, 12:54–12:57). |
  | `origin/develop` | No: solo el encabezado vacío `## El código del día` | Alexis publicó `b479ce2` con `git push origin HEAD:develop` (L334) desde su rama local. Su padre es `0323c5f`, que no tiene el cambio. |
  | `origin/main` | No: el archivo no existe | El PR #2 sí llevó el cambio a main (`966474e`), pero el revert #3 eliminó el archivo. |

  En L244–L251 su `git fetch --all` mostró `0323c5f..6d05bbd feature/alexis-pompa`, pero nunca ejecutó `git pull`/`git merge` de su rama remota: intentó `git pull origin/develop` (L265, error) y `git pull origin` (L271 y L283, "Already up to date" contra su upstream `origin/develop`). Su copia local nunca tuvo el cambio.
- **Violaciones a reglas**
  - Push directo a `develop` (`b479ce2`).
  - PR hacia `main` con merge propio, seguido de un revert.
  - PR #6 abierto de `develop → main`, fuera del flujo de la práctica.

## Retroalimentación
- **Fortalezas**
  - Creó la rama desde `origin/develop` con un nombre correcto.
  - Mantuvo `borrador.txt` fuera de todos los commits.
  - Hizo un commit por sección.
- **Áreas de mejora**
  - Crear la rama sin heredar el upstream de develop y publicarla con su propio upstream: `git switch -c feature/alexis-pompa origin/develop --no-track` y luego `git push -u origin feature/alexis-pompa`.
  - Cuando el push sea rechazado (non-fast-forward), integrar la rama remota propia en lugar de publicar en otra rama: `git fetch origin` → `git merge origin/feature/alexis-pompa` → `git push origin feature/alexis-pompa`. Nunca usar `HEAD:develop`.
  - Abrir el PR con base `develop` (no `main`).
