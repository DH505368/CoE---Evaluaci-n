# Evaluación: Heidi Fabián Martínez
**Rama:** `feature/heidi-fabian` | **PR(s):** #9 (feature/heidi-fabian → develop, **abierto y con merge por el instructor**) | **Archivo:** `participantes/heidi_fabian.md` | **Evidencia:** `evidencia/examen_heidi_fabian.txt` | **GitHub:** `E0001652`

## Calificación
| Criterio | Pts máx | Obtenidos | Evidencia (sha / PR / línea de terminal) |
|---|---|---|---|
| 1. Rama desde develop reciente y nomenclatura | 10 | 10 | Hizo `git fetch --all` y `git branch -r` antes de crear la rama. Luego, en L45, `git checkout -b feature/heidi-fabian origin/develop` desde `615b5ba` (verificado con `git log --oneline -1`). El nombre es correcto. El upstream quedó en `origin/develop`, pero no se penaliza (decisión del instructor). |
| 2. Archivo, formato y código del día | 15 | 15 | Ruta y nombre correctos, con título y las 5 secciones. El código del día está completo en la versión final, tanto en la rama como en develop. El contenido escrito no se evalúa (decisión del instructor). Como observación: tiene 3 aprendizajes y `## Objetivos con Git/GitHub` está duplicado. |
| 3. ≥5 commits con mensaje claro | 15 | 15 | Hay 5 commits de sección con mensajes descriptivos: `2c1d835`, `8eb140c`, `d6a3b64`, `cc1ef9b`, `1cda23e`. **Decisión del instructor:** la convención `feat:`/`docs:` del README no se toma en cuenta. |
| 4. `borrador.txt` fuera del PR | 10 | 10 | Lo creó en L60 (`New-Item borrador.txt`) y aparece como *untracked* en todos los `git status`. No está en ningún commit. |
| 5. Rama subida (7) + PR a develop (8) | 15 | 7 | La rama se subió (primer push tras `2c1d835`). El PR #9 lo abrió el instructor (decisión 5), así que no suma los 8 pts del PR. |
| 6. Integración del cambio del instructor | 10 | 10 | En L366–L373 usó `git log --oneline HEAD..origin/develop` y `HEAD..origin/feature/heidi-fabian` para diagnosticar. En L375 hizo `git merge origin/feature/heidi-fabian` (fast-forward a `bb6961c`) y en L380 `git merge origin/develop` (`f64b36f`). Publicó sin `--force` (`bb6961c..f64b36f`). Integrar también develop es una buena práctica adicional. |
| 7. Limpieza de rama local | 5 | 0 | No hay limpieza posterior al PR. El `git branch -d feature-heidi-2` fue de una rama creada por error al inicio. |
| 8. Respuestas de razonamiento | 15 | 0 | El PR #9 no tiene cuerpo y no hay respuestas en la terminal ni en el archivo. |
| 9. Historial gráfico | 5 | 5 | En L395, `git log --oneline --graph --all -15` muestra `bb6961c Cambio` y el merge `f64b36f` con `origin/develop`. |
| + Conflicto en `CONTRIBUTORS.md` | +10 | 0 | No hay commits que toquen `CONTRIBUTORS.md`. |
| **Total** | 100 (+10) | **72** | |

## Hallazgos
- **Commits analizados**

  | sha | autor | mensaje | ¿Prefijo? (no se evalúa) |
  |---|---|---|---|
  | `2c1d835` | Heidi | "feat: agrega perfil con datos generales" | Sí |
  | `8eb140c` | Heidi | "se agregó experiencia" | No (sin prefijo) |
  | `d6a3b64` | Heidi | "se agregó herramientas" | No |
  | `cc1ef9b` | Heidi | "agregué aprendizajes del curso" | No |
  | `1cda23e` | Heidi | "agregué objetivos" | No |
  | `bb6961c` | instructor | "Cambio" | Se ignora |
  | `f64b36f` | Heidi | merge de `origin/develop` | Mensaje por defecto, aceptable |

- **PRs analizados:** #9 → develop, abierto por DH505368, sin cuerpo. Archivo: `heidi_fabian.md`.
- **Hechos clave de la terminal**
  - Ejecutó `git restore participantes/PLANTILLA.md` para no alterar la plantilla.
  - Revisó el área de preparación con `git diff --staged --name-only`.
  - Usó `git add` con la ruta del archivo de forma consistente.
  - Diagnosticó la divergencia con rangos `HEAD..origin/...` antes de integrar.
- **Discrepancias:** ninguna. La terminal coincide con el historial remoto.
- **Violaciones a reglas:** ninguna. Le faltó abrir el PR ella misma.

## Retroalimentación
- **Fortalezas**
  - Tiene el flujo de integración más limpio del grupo: `fetch` → diagnóstico → `merge` de su rama remota y de develop → `push` sin force.
  - Usó `git status` y `git diff --staged` antes de cada commit, y mantuvo `borrador.txt` fuera.
  - Dejó evidencia gráfica del historial con la integración.
- **Áreas de mejora**
  - Abrir el PR ella misma hacia `develop` (GitHub → *Compare & pull request*, base `develop`) e incluir las 5 respuestas de razonamiento.
  - Completar la plantilla: 5 aprendizajes, el campo "Proyectos" y quitar el encabezado duplicado.
  - Limpiar la rama después del merge con `git switch develop` → `git pull` → `git branch -d feature/heidi-fabian`.
