# Resumen de evaluación – Práctica Git/GitHub (CoE)

| Participante | GitHub | C1 (10) | C2 (15) | C3 (15) | C4 (10) | C5 (15) | C6 (10) | C7 (5) | C8 (15) | C9 (5) | Extra (+10) | **Total** | Observaciones críticas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [Braulio César Nava Zamora](braulio_nava.md) | BN505982 | 9 | 15 | 15 | 5 | 10 | 10 | 0 | 9 | 5 | 0 | **78** | PR #1 a main con merge propio y commit directo en main (`f42f663`). `borrador.txt` commiteado y luego corregido. Los marcadores de conflicto venían del commit del instructor y no se penalizan. |
| [Heidi Fabián Martínez](heidi_fabian.md) | E0001652 | 10 | 15 | 15 | 10 | 7 | 10 | 0 | 0 | 5 | 0 | **72** | Mejor flujo de integración (fetch → merge de su rama y de develop → push). No abrió PR (el #9 lo abrió el instructor) y no respondió las preguntas. |
| [José Arturo Gil](jose_gil.md) | JG506230 | 9 | 15 | 15 | 10 | 12 | 4 | 0 | 0 | 5 | 0 | **70** | PR #7 hacia main; sus respuestas solo están ahí y no se aceptan (habrían valido 9/15). Integración parcial: trajo el cambio a su copia, pero trabajó en HEAD separado, perdió 2 commits y no logró publicar después del cambio. |
| [Rosa Isela Sánchez Buendía](rosa_sanchez.md) | RS505035 | 9 | 15 | 15 | 10 | 7 | 2 | 0 | 0 | 0 | 0 | **58** | Usó el comando correcto para traer el cambio, pero el pull falló por cambios sin commit y no lo resolvió. PR #8 abierto por el instructor. Sin respuestas ni historial gráfico. |
| [Alexis Uriel Pompa Tejeda](alexis_pompa.md) | AP505980 | 5 | 15 | 15 | 10 | 2 | 1 | 0 | 0 | 0 | 0 | **48** | Push directo a develop (`b479ce2`). PR #2 a main con merge propio y revert #3. PR #6 develop→main sigue abierto. El cambio del instructor sí está en su rama remota, pero él nunca lo integró localmente. No respondió las preguntas. |

**Criterios:**

| Criterio | Descripción |
|---|---|
| C1 | Rama desde el develop más reciente |
| C2 | Archivo, formato y código del día |
| C3 | Commits (≥5, uno por sección, mensaje claro) |
| C4 | `borrador.txt` |
| C5 | Rama subida + PR hacia develop |
| C6 | Integración del cambio del instructor |
| C7 | Limpieza de rama local |
| C8 | Respuestas de razonamiento |
| C9 | Historial gráfico |
| Extra | Conflicto en `CONTRIBUTORS.md` |

**Observaciones generales**
- Nadie hizo la limpieza de rama (C7) ni el reto extra de `CONTRIBUTORS.md`.
- 4 de 5 participantes crearon la rama con upstream `origin/develop`. Solo se penaliza en Alexis, porque le provocó el push directo a develop.
- La convención `feat:`/`docs:` no se evalúa (decisión 8).

## Decisiones del instructor aplicadas (2026-12-07)
1. **José:** las respuestas del PR #7 (hacia main) no se aceptan, porque debía trabajar solo con su rama hacia `develop`. C8 = 0.
2. **Braulio:** los marcadores de conflicto venían del commit `Cambio` del instructor (`0f2d58b`) y él sí los integró. C2 = 15.
3. **Limpieza de `develop`/`main`** (commit `b479ce2` de Alexis; PR #1 y `f42f663` de Braulio; PR #2 y revert #3; PR #6 abierto): queda pendiente y no afecta la calificación.
4. **Usuarios de GitHub confirmados:** Rosa = `RS505035`, Heidi = `E0001652`.
5. **El contenido escrito en el archivo no se evalúa, solo el uso de comandos.** C2 se ajustó a todos: Rosa 15, Heidi 15, Alexis 12 (a Alexis le restan solo 3 pts porque su commit en develop no trajo el código del día; después se ajustó a 15, ver decisión 9). En C3 los commits de Rosa ya no se descuentan por contenido vacío.
6. **Los `git pull --rebase` (José y Rosa) fueron apoyo del instructor** y no se consideran. Se eliminó el −1 por upstream `origin/develop` en Braulio, Heidi, José y Rosa. Alexis lo conserva (decisión 3).
7. **José, revisión de su caso:** se verificó que hizo 2 commits en HEAD separado (`fdbfac4`, `1beb687`), que abandonó al volver a su rama, y que sus respuestas están solo en el PR #7 (hacia main). Se ajustó: C3 = 15 (sus 5 commits se aceptan como válidos), C6 = 4 (integración parcial) y C9 = 5 (su grafo de L302 muestra el cambio del instructor). C8 sigue en 0. Total: 64 → 70.
8. **Convención `feat:`/`docs:` del README:** no se toma en cuenta (se avisó a los participantes). C3 = 15 para todos: Braulio 12 → 15, Heidi 13 → 15, Rosa 12 → 15, Alexis 12 → 15 (José ya tenía 15).
9. **Alexis, verificación del cambio del instructor:** los 3 commits `Cambio` (`4975ada` 12:54, `8d48688` 12:55, `6d05bbd` 12:57 del 2026-12-04) sí están en `origin/feature/alexis-pompa`, y el texto completo sigue en la versión final de su rama. No aparece en `develop` porque Alexis publicó ahí `b479ce2` desde su rama local, cuyo padre es `0323c5f` (sin el cambio). Tampoco aparece en `main` porque el revert #3 eliminó el archivo. Su terminal (L244) muestra que detectó `0323c5f..6d05bbd`, pero nunca hizo `pull`/`merge` de su rama remota. C6 se mantiene en 1. **C2 sube de 12 a 15** porque el cambio sí está en su rama (mismo criterio que José). El push directo a develop no se ajusta: sigue penalizado en C1 y C5. Total: 45 → 48.

Ver también [RETROALIMENTACION_LIDERES.md](RETROALIMENTACION_LIDERES.md) para la versión no técnica dirigida a líderes.
