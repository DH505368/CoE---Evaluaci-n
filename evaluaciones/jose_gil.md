# Evaluación: José Arturo Gil
**Rama:** `feature/jose-gil` | **PR(s):** #5 (feature/jose-gil → develop, merged por el instructor), #7 (feature/jose-gil → main, merged por el instructor) | **Archivo:** `participantes/jose-gil.md` | **Evidencia:** `evidencia/examen_jose_arturo.txt`

## Calificación
| Criterio | Pts máx | Obtenidos | Evidencia (sha / PR / línea de terminal) |
|---|---|---|---|
| 1. Rama desde develop reciente y nomenclatura | 10 | 9 | El primer commit (`45a26b3`) tiene como padre a `615b5ba`, que era la punta de develop (L23 lo confirma: `origin/develop` en `615b5ba`), y el nombre es correcto. La creación de la rama no aparece porque la evidencia empieza a la mitad (−1, no verificable). El upstream quedó en `origin/develop` (L4), pero no se penaliza (decisión del instructor). |
| 2. Archivo, formato y código del día | 15 | 15 | Ruta y nombre correctos. Tiene título personalizado, las 5 secciones completas y 5 aprendizajes. El código del día está presente en la versión final, en la rama y en develop. |
| 3. ≥5 commits con mensaje claro | 15 | 15 | Hay 5 commits, uno por sección: `45a26b3`, `b32240f`, `888d5e7`, `02172a5`, `a3be436`, todos publicados antes del cambio del instructor. **Decisión del instructor:** se toman como válidos completos, porque el trabajo sí se hizo y los mensajes son descriptivos (no se descuenta la falta de prefijo). |
| 4. `borrador.txt` fuera del PR | 10 | 10 | `../borrador.txt` aparece como *untracked* en todos los `git status` (L13, L36, L97…). No está en ningún commit. |
| 5. Rama subida (7) + PR a develop (8) | 15 | 12 | Rama subida (L66–L79) y PR #5 hacia develop abierto por JG506230 (15). Resta: PR #7 abierto hacia **main** (−3). |
| 6. Integración del cambio del instructor | 10 | 4 | **Trabajo parcial (decisión del instructor).** Detectó el cambio con `fetch` (L80–L89, `a3be436..ecb5446`), lo inspeccionó con `git log --graph`, lo trajo a su copia de trabajo con `git checkout ecb5446` (L117, L248) y construyó encima el commit `fdbfac4` (L292–L293). Pero lo hizo en HEAD separado, no en su rama: abandonó `fdbfac4`/`1beb687` al volver a la rama (L472–L473) y nunca logró publicar (push rechazados hasta L1002). Los `git pull --rebase` (L452, L918) fueron apoyo del instructor y no se consideran. |
| 7. Limpieza de rama local | 5 | 0 | No hay `git branch -d`. |
| 8. Respuestas de razonamiento | 15 | 0 | Las respuestas están **solo en el PR #7 (hacia main)**; el PR #5 (hacia develop) dice únicamente "Modificación de jose-gil.md". **Decisión del instructor:** no se aceptan, porque según el README debió trabajar solo con su rama hacia `develop`. Como referencia, habrían valido 9/15 (Q1 1, Q2 3, Q3 2, Q4 2, Q5 1). |
| 9. Historial gráfico | 5 | 5 | Ejecutó `git log --graph --oneline --all` muchas veces (L18, L56, L100, L181…). La salida de L302–L309 muestra en línea su commit `fdbfac4` sobre el `Cambio` del instructor (`ecb5446`) y sus 5 commits debajo. **Decisión del instructor:** se acepta como evidencia. |
| + Conflicto en `CONTRIBUTORS.md` | +10 | 0 | No hay commits que toquen `CONTRIBUTORS.md`. |
| **Total** | 100 (+10) | **70** | |

## Hallazgos
- **Commits analizados**

  | sha | autor | mensaje | ¿Cumple convención? |
  |---|---|---|---|
  | `45a26b3` | JG506230 | "Se crea participantes/jose-gil.md y se llena Título y Datos Generales" | Válido (decisión del instructor) |
  | `b32240f` | JG506230 | "Se llena secciónn de experiencia en articipantes/jose-gil.md" | Válido (decisión del instructor) |
  | `888d5e7` | JG506230 | "Se llena sección Herramientas…" | Válido (decisión del instructor) |
  | `02172a5` | JG506230 | "Se llena sección Aprendizajes…" | Válido (decisión del instructor) |
  | `a3be436` | JG506230 | "Se llena sección Objetivos…" | Válido (decisión del instructor) |
  | `ecb5446` | instructor | "Cambio" | Se ignora |
  | `fdbfac4` | JG506230 (local) | "Se agrega contenido agregado de Cambio" (L293, 1+/1−) | En HEAD separado, nunca publicado |
  | `1beb687` | JG506230 (local) | "Modificación" (L435) | En HEAD separado, nunca publicado |

- **PRs analizados**
  - #5 → develop: archivo `jose-gil.md`, sin respuestas.
  - #7 → main: mismo archivo, con respuestas.
  - Sin comentarios.
- **Respuestas del PR #7 (hacia main), copiadas tal cual desde GitHub.** Solo como referencia: no puntúan por estar en un PR hacia main. PR #7 creado el 2026-12-04 19:54 UTC, 7 minutos después del PR #5 (19:47 UTC), y sin comentarios.

  | # | Pregunta | Respuesta de José (textual) | Análisis | Ref. |
  |---|---|---|---|---|
  | 1 | Rama nueva de un compañero que no ves | "git fetch -all" | El comando es el correcto, pero con un solo guion (`-all`) Git lo rechazaría; debe ser `--all`. No explica por qué la rama no aparece sola (las referencias remotas solo se actualizan al hacer fetch). | 1/3 |
  | 2 | Archivo que no quieres compartir antes de `git add .` | "git status / Si no quiero compartir el archivo, elijo sólo los que quiero compartir" | Correcta y completa: detecta con `git status` y agrega solo lo deseado. | 3/3 |
  | 3 | Orden de `fetch`, `merge origin/develop`, `push` | "git fetch --all / git merge origin/develop / git push origin" | El orden es correcto, pero no lo justifica (traer → integrar y resolver localmente → publicar) y omite el nombre de la rama en el `push`. | 2/3 |
  | 4 | Rama equivocada sin commit | "uso git branch / uso git switch / Luego reviso cambios con git status / Y luego git add y git commit" | Comandos correctos. No dice cómo lo detecta (el asterisco en `git branch`) ni que los cambios sin commit viajan con el `switch` (o `git stash` si hay conflicto). | 2/3 |
  | 5 | `git branch -d` se niega | "Significa que tengo ramas referenciadas a la mía, entonces usaría git log y separaría las dependencias de otras ramas antes de borrar" | La interpretación es incorrecta: la negativa indica que la rama no está integrada en la rama actual o local (por ejemplo, develop local desactualizado). Solo `git log` es pertinente; faltan `git switch develop`, `git pull` y `git branch --merged`. | 1/3 |

  **Total de referencia: 9/15.** Contraste con su práctica: en la pregunta 3 describió bien el orden "traer → integrar → publicar", pero en la sesión no lo aplicó a su propia rama. Usó `git checkout <sha>` en lugar de `git merge origin/feature/jose-gil`.
- **Hechos clave de la terminal**
  - Buen hábito: `git status` y `git log --graph` antes y después de cada commit.
  - Error conceptual: trabajó en *detached HEAD* sobre el commit del instructor y perdió esos commits al volver a la rama (Git lo advirtió en L473–L479).
  - Los `git pull --rebase` fueron apoyo del instructor para limpiar su árbol. No se consideran.
- **Cronología del problema al subir cambios (verificada en la terminal)**

  | Líneas | Qué hizo | Resultado |
  |---|---|---|
  | L66–L79 | `git push origin feature/jose-gil` con sus 5 commits | Éxito: todo su trabajo quedó publicado. |
  | L80–L89 | `git fetch --all` | Detecta el cambio del instructor (`a3be436..ecb5446`). |
  | L117 | `git checkout ecb5446` | Sale de su rama: HEAD separado. |
  | L143, L161 | `git push origin feature/jose-gil` | Rechazado: envía su rama local (`a3be436`), que no avanzó. |
  | L209, L248 | `git checkout a3be436` y otra vez `git checkout ecb5446` | Sigue fuera de la rama. |
  | L292–L293 | Commit `fdbfac4` | Se crea en `[detached HEAD]`, no en su rama. |
  | L329, L389 | `git push origin feature/jose-gil` | Rechazado por la misma razón. |
  | L337 | `git pull` | Falla: "You are not currently on a branch". |
  | L434–L435 | Commit `1beb687` | También en `[detached HEAD]`. |
  | L470–L473 | `git switch feature/jose-gil` | Git advierte "leaving 2 commits behind": `fdbfac4` y `1beb687` quedan huérfanos. |
  | L593–L1002 | Más `checkout ecb5446`/`switch`, `restore .`, `fetch --origin` (opción inválida) y push repetidos | Todos los push rechazados. Su rama local nunca incorporó `ecb5446`. |

  **Causa raíz:** `git push origin feature/jose-gil` publica la rama local `feature/jose-gil`, no el lugar donde está HEAD. Como sus commits nuevos se hacían fuera de la rama, esta seguía en `a3be436`, por detrás del remoto (`ecb5446`), y cada push era rechazado como *non-fast-forward*.
- **Discrepancias:** la terminal termina con la rama local divergente y el push rechazado. Lo que está en el remoto (`ecb5446`) no incluye ningún trabajo del alumno posterior al cambio del instructor.
- **Violaciones a reglas:** PR hacia `main` (#7).

## Retroalimentación
- **Fortalezas**
  - Su archivo es el más completo y prolijo.
  - Sus commits son descriptivos y hay uno por sección.
  - Usó `git status` y `git log --graph` de forma constante, y mantuvo `borrador.txt` fuera.
  - Abrió el PR hacia develop.
- **Áreas de mejora**
  - Para traer un cambio de su propia rama remota, quedarse en la rama y fusionar: `git fetch origin` → `git merge origin/feature/jose-gil` (o `git pull origin feature/jose-gil`) → `git push origin feature/jose-gil`. Evitar `git checkout <sha>`.
  - Configurar el upstream correcto para que `pull`/`push` sin argumentos apunten a su rama: `git branch -u origin/feature/jose-gil`.
  - Poner las respuestas en el PR hacia `develop` y no abrir PR hacia `main`.

### Retroalimentación específica: trabajo fuera de la rama (HEAD separado)
**Qué pasó.** Al ver que su rama remota tenía un commit nuevo del instructor, José quiso "pararse" en ese commit con `git checkout ecb5446`. Ese comando no mueve la rama: lo deja en un estado **HEAD separado**, donde los commits no pertenecen a ninguna rama. Hizo dos commits ahí (`fdbfac4`, `1beb687`), y al regresar con `git switch feature/jose-gil` Git le advirtió que los dejaba atrás. Mientras tanto, su rama local seguía sin el cambio del instructor, por eso todos los `git push` fueron rechazados.

**Cómo reconocerlo a tiempo.** Git lo avisa en tres lugares, y los tres aparecen en su terminal:
- Al hacer checkout: "You are in 'detached HEAD' state" (L117).
- En `git branch`: `* (HEAD detached at ecb5446)`.
- En `git status` y en cada commit: "HEAD detached from ecb5446" y `[detached HEAD fdbfac4]` (L293).

**Lo que debió hacer** (desde su rama, sin cambios pendientes):
```bash
git switch feature/jose-gil
git fetch origin
git merge origin/feature/jose-gil   # avance rápido: trae el commit "Cambio"
# editar, git add, git commit
git push origin feature/jose-gil
```

**Cómo rescatarlo** si ya hizo commits en HEAD separado (antes de cambiar de rama):
```bash
git switch -c temp-rescate          # crea una rama donde está HEAD y conserva los commits
git switch feature/jose-gil
git merge temp-rescate              # avance rápido: incluye el Cambio y sus commits
git push origin feature/jose-gil
git branch -d temp-rescate
```
Si ya cambió de rama, los commits se recuperan con `git reflog` (o con el sha que Git mostró en la advertencia): `git switch -c temp-rescate 1beb687`.

**Mensaje para José:** el orden que describió en su respuesta 3 (traer → integrar → publicar) es exactamente el correcto. Lo que faltó fue aplicarlo **dentro de su rama**. Cuando Git muestre "detached HEAD", lo primero es detenerse y crear una rama (`git switch -c`) antes de hacer cualquier commit.
