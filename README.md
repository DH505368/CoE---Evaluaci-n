# Evaluación práctica de Git/GitHub

## Objetivo
Aplicar el flujo básico de Git/GitHub en un repositorio compartido. **Esta evaluación se realiza sin guía de comandos**: debes decidir qué comandos usar para cada tarea.

## Reglas
- No se permite push directo a `main` ni `develop`; solo mediante Pull Request.
- Tu rama debe llamarse `feature/nombre-apellido` (minúsculas, sin acentos).
- Tu PR debe agregar **únicamente** el archivo `participantes/nombre_apellido.md`.
- Los mensajes de commit deben seguir la convención `feat:` / `docs:`.

## Instrucciones de trabajo
- **Todo se realiza en una sola terminal.** No abras terminales adicionales ni uses interfaces gráficas de Git para los pasos de la evaluación.
- Trabaja con **copiar y pegar**: copia desde la terminal los comandos que ejecutaste y sus resultados, y pégalos en tu archivo `participantes/nombre_apellido.md`, que debe estar basado en `participantes/PLANTILLA.md`.

## Nivel de dificultad
La evaluación no se resuelve repitiendo una secuencia de comandos: incluye situaciones que debes detectar y razonar. Lee con atención y verifica el estado de tu repositorio en cada paso.

## Tareas

### Fase 1: Preparación
1. Obtén una copia local del repositorio.
2. Revisa el estado inicial de tu copia local y las ramas que existen en el remoto (no solo las que ves localmente).
3. Crea tu rama de trabajo a partir de la versión **más reciente** de `develop`.
4. Crea un archivo `borrador.txt` con tus notas personales **dentro de la carpeta de tu repositorio**. Este archivo debe permanecer ahí durante toda la evaluación y no debe llegar al repositorio remoto. No está permitido moverlo fuera de la carpeta, ni configurar Git para ignorarlo.
5. En `borrador.txt` documenta lo siguiente:
   - Las ramas remotas que encontraste.
   - El nombre de la rama en la que estás parado y la última actualización que tiene.
6. Verifica el estado de tu repositorio y confirma que `borrador.txt` aparece como archivo sin seguimiento.

### Fase 2: Desarrollo
Tu perfil `participantes/nombre_apellido.md` se construye **sección por sección**. Usa `participantes/PLANTILLA.md` como base.

7. Crea el archivo con solo el título y la sección **Datos generales**. Registra el cambio en un commit y sube tu rama.
8. Agrega la sección **Experiencia**. Registra el cambio en un commit y sube tu rama.
9. Agrega la sección **Herramientas que utilizo**. Registra el cambio en un commit y sube tu rama.
10. Agrega la sección **Aprendizajes del curso** (mínimo 5, uno por cada tema visto). Registra el cambio en un commit y sube tu rama.
11. Agrega la sección **Objetivos con Git/GitHub**. Registra el cambio en un commit y sube tu rama.
12. Después de preparar los cambios y antes de cada commit, verifica el estado del repositorio y confirma que `borrador.txt` no está incluido. Anota en `borrador.txt` el resultado de cada verificación.

### Fase 3: Imprevisto (indicado por el instructor)
Durante la evaluación el instructor publicará un cambio nuevo en `develop` que contiene un **código del día**.
13. Detecta que `develop` avanzó sin que tu rama lo tenga, e integra ese cambio en tu rama de trabajo.
14. Agrega el código del día a tu archivo `participantes/nombre_apellido.md` y vuelve a subir tu rama.

### Fase 4: Entrega y cierre
15. Abre un Pull Request hacia `develop`.
16. Una vez aprobado el PR, actualiza tu copia local con los cambios de `develop`.
17. Elimina tu rama local ya integrada.

## Preguntas de razonamiento
Responde en la descripción del PR, con tus propias palabras. En cada caso indica **qué comando usarías, en qué momento y por qué**. 

1. Un compañero publica una rama nueva en el remoto y tú no la ves en tu equipo. ¿Qué comando necesitas para verla y por qué no aparece sola?
2. Terminaste de editar tus archivos y vas a hacer commit, pero tienes un archivo que no quieres compartir. ¿Qué comando usarías antes de `git add .` para darte cuenta del problema y qué decisión tomarías?
3. Hiciste un commit pero olvidaste subirlo; además, `develop` avanzó en el remoto. ¿En qué orden usarías `git fetch --all`, `git merge origin/develop` y `git push origin`, y por qué ese orden?
4. Empezaste a trabajar y notas que estás en la rama equivocada, sin haber hecho commit todavía. ¿Cómo lo detectas y qué comando usas para continuar en el lugar correcto?
5. Tu PR ya fue aprobado e intentas borrar tu rama local con `git branch -d`, pero Git se niega. ¿Qué te indica esa negativa y qué comandos revisarías antes de volver a intentarlo?

## Puntos extra: conflicto de merge
Agrega tu nombre en `CONTRIBUTORS.md`. Si otro compañero modifica la misma línea, resuelve el conflicto de merge.

## Evidencia
Adjunta en la descripción del PR una captura del historial de commits de tu repositorio en formato gráfico (todas las ramas), donde se vea la integración del cambio del instructor.

## Rúbrica (100 pts)

| Criterio | Puntos |
|----------|--------|
| Rama creada desde la versión más reciente de `develop` y con nomenclatura adecuada | 10 |
| Archivo en la ruta correcta, con formato y código del día | 15 |
| Al menos cinco commits (uno por sección) con mensaje claro (convención `feat:`/`docs:`) | 15 |
| `borrador.txt` no incluido en el PR y conservado localmente | 10 |
| Rama subida y PR abierto hacia `develop` | 15 |
| Integración del cambio del instructor antes del PR | 10 |
| Limpieza de rama local | 5 |
| Respuestas de razonamiento | 15 |
| Evidencia del historial | 5 |
| **Extra:** resolución de conflicto | +10 |

---

## Ejercicios extra de práctica

Estos ejercicios sirven para entender **cuándo** usar cada comando, no solo cómo escribirlo. Cada uno reproduce una situación que se presentó durante la evaluación.

> **Importante:** no hagas estos ejercicios en este repositorio. Usa tu propio repositorio de práctica, como se explica en el paso 0.

### 0. Prepara tu laboratorio
1. En GitHub crea un repositorio **personal** llamado `practica-git`, con un `README.md` inicial.
2. Clónalo en tu equipo y entra a la carpeta:
   ```bash
   git clone <url-de-tu-repo>
   cd practica-git
   ```
3. **Para simular que "alguien más" sube un cambio**, edítalo directamente en GitHub: abre el archivo, usa el lápiz (*Edit*), elige la rama y guarda con *Commit changes*. En los ejercicios este paso aparece como **"En GitHub (web)"**. Todo lo demás se hace en tu terminal.

---

### Ejercicio 1: `git fetch origin` vs `git pull origin`
**Objetivo:** ver que `fetch` solo *descarga y avisa*, mientras que `pull` *descarga e integra* en tu rama actual.

1. **En GitHub (web):** edita `README.md` en `main` y guarda el cambio.
2. **En tu terminal:** ejecuta `git status`. ¿Te avisa de algo? Ahora ejecuta `git fetch origin` y después responde:
   - `git status`: ¿qué dice ahora sobre `origin/main`? (busca "behind").
   - Abre `README.md` en tu editor: ¿ya ves el cambio que hiciste en GitHub?
   - `git log --oneline main..origin/main`: ¿qué commits llegaron pero aún no están en tu rama?
   - `git diff main origin/main`: ¿qué cambiaría si lo integras?
3. Ahora ejecuta `git pull origin main`. Vuelve a abrir `README.md` y ejecuta `git status`.
4. Repite el paso 1. Esta vez ejecuta directamente `git pull origin main`, sin `fetch`. ¿Qué diferencia notas?

**Reflexiona:** ¿por qué en el paso 2 el primer `git status` no te avisó nada? ¿Por qué después del `fetch` el archivo seguía igual en tu editor? ¿En qué situación preferirías `fetch` + revisar antes de `pull`?

> **Recuerda:** `git pull` = `git fetch` + `git merge`. `fetch` actualiza las referencias `origin/...`. Tu rama y tus archivos solo cambian cuando integras con `merge` o `pull`.

---

### Ejercicio 2: ¿A qué rama "sigue" mi rama? (upstream)
**Objetivo:** entender por qué `git status` o `git pull` pueden comparar contra la rama equivocada.

1. Crea una rama así: `git switch -c feature/prueba origin/main`.
2. Ejecuta `git branch -vv`. ¿Qué rama aparece entre corchetes `[...]`?
3. Haz un commit y ejecuta `git status`. ¿Contra qué rama dice que vas "ahead"?
4. Sube tu rama con `git push -u origin feature/prueba` y vuelve a ejecutar `git branch -vv`. ¿Qué cambió?
5. **En GitHub (web):** cambia a la rama `feature/prueba` y edita un archivo en ella.
6. **En tu terminal:** ejecuta `git pull`. ¿Trae el cambio que hiciste en GitHub? ¿Lo habría traído antes del paso 4, cuando tu rama seguía a `origin/main`?

**Reflexiona:** si tu rama sigue a `origin/develop` en lugar de `origin/feature/tu-rama`, ¿qué pasa cuando alguien sube un cambio a tu rama remota y tú ejecutas `git pull`?

> **Tip:** usa `git push -u origin <tu-rama>` la primera vez que subas tu rama. Para corregir una rama que ya existe: `git branch --set-upstream-to=origin/<tu-rama>`.

---

### Ejercicio 3: Cambios sin guardar antes de traer cambios
**Objetivo:** saber qué hacer cuando `git pull` se niega porque tienes cambios sin commit.

1. **En GitHub (web):** modifica `README.md` en `main` y guarda el cambio.
2. **En tu terminal:** modifica la **misma** parte de `README.md` en tu editor, **sin** hacer commit, y ejecuta `git pull`. Lee el error completo.
3. Resuélvelo de dos formas (repite el ejercicio para probar ambas):
   - **Opción A, guardar en un commit:** `git add README.md`, `git commit -m "..."` y después `git pull`.
   - **Opción B, guardar temporalmente:** `git stash`, `git pull` y `git stash pop`.
4. Después de cada opción ejecuta `git status` y `git log --oneline --graph`.

**Reflexiona:** ¿qué intentaba proteger Git al negarse a hacer el pull? ¿Cuándo conviene `stash` y cuándo un commit?

---

### Ejercicio 4: Push rechazado (`non-fast-forward`)
**Objetivo:** reaccionar bien cuando el remoto tiene commits que tú no tienes.

1. **En GitHub (web):** edita un archivo en `main` y guarda el cambio.
2. **En tu terminal, sin hacer pull:** haz un commit en `main` (en un archivo distinto) y ejecuta `git push`. Lee el mensaje `rejected` y el `hint`.
3. Haz lo que sugiere Git: `git pull` y después `git push`.
4. Revisa el resultado con `git log --oneline --graph --all`.

**Reflexiona:** ¿qué significa que tu rama esté "behind its remote counterpart"? ¿Por qué **no** debes resolverlo subiendo a otra rama (`git push origin HEAD:otra-rama`) ni con `git push --force`?

---

### Ejercicio 5: HEAD separado (detached HEAD)
**Objetivo:** detectar que estás "fuera" de una rama y no perder trabajo.

1. Ejecuta `git switch --detach HEAD~1`. Lee con atención el mensaje que muestra Git.
2. Ejecuta `git status` y `git branch`. ¿Cómo identificas que no estás en una rama?
3. Edita un archivo y haz un commit. Anota el hash que aparece.
4. Ejecuta `git switch main` y lee la advertencia ("you are leaving 1 commit behind...").
5. Recupera el commit con `git reflog` (busca el hash) y después `git branch rescate <hash>`.
6. Integra el rescate: `git merge rescate`.

**Reflexiona:** ¿qué comando debiste usar en el paso 3, *antes* de hacer el commit, para no tener que rescatar nada? (pista: `git switch -c <nombre>`).

---

### Ejercicio 6: Que no se cuele un archivo personal
**Objetivo:** usar `git status` antes de cada `git add` y saber deshacer un `add`.

1. Crea `notas.txt` y modifica `README.md`.
2. Ejecuta `git status`. ¿En qué sección aparece cada archivo?
3. Ejecuta `git add .` y otra vez `git status`. ¿Qué se va a incluir en el commit?
4. Saca `notas.txt` del área de preparación con `git restore --staged notas.txt` y confirma con `git status`.
5. Ahora haz el commit agregando solo el archivo correcto: `git add README.md`.

**Reflexiona:** ¿qué ventaja tiene `git add <archivo>` sobre `git add .`? Si el archivo ya llegó a un commit, ¿basta con borrarlo en un commit nuevo para que desaparezca del historial?

---

### Ejercicio 7: Conflicto de merge
**Objetivo:** resolver un conflicto sin dejar marcadores en el archivo.

1. **En GitHub (web):** cambia la primera línea de `README.md` en `main` y guarda el cambio.
2. **En tu terminal, sin hacer pull:** cambia **la misma línea** con otro texto, haz commit y después ejecuta `git pull`.
3. Abre el archivo e identifica los marcadores `<<<<<<<`, `=======` y `>>>>>>>`. Decide el texto final y **borra los marcadores**.
4. Verifica que no quede ninguno con `git grep -n "<<<<<<<"`. No debe mostrar resultados.
5. Termina con `git add README.md`, `git commit` y `git push`.

**Reflexiona:** ¿por qué Git no pudo resolverlo solo? ¿Qué pasa si haces commit dejando los marcadores?

---

### Ejercicio 8: Pull Request a la rama correcta y limpieza
**Objetivo:** completar el ciclo completo de una rama de trabajo.

1. En tu repositorio de práctica crea la rama `develop` desde `main` y súbela.
2. Actualiza develop (`git switch develop`, `git pull`). Crea `feature/limpieza` desde ahí, haz un commit y súbela con `-u`.
3. En GitHub abre un PR y **verifica que la base sea `develop`** (no `main`) antes de crearlo. Haz el merge y borra la rama remota desde el botón *Delete branch*.
4. En tu terminal ejecuta:
   ```bash
   git switch develop
   git pull
   git branch -d feature/limpieza
   git fetch --prune
   git branch -a
   ```
5. Compara `git branch -a` antes y después del `git fetch --prune`. ¿Qué pasó con `origin/feature/limpieza`?

**Reflexiona:** si `git branch -d` se niega, ¿qué te está diciendo Git? ¿Qué revisarías antes de usar `-D`?

---

### Ejercicio 9: Leer el historial gráfico
**Objetivo:** interpretar el grafo de commits.

1. Después de los ejercicios anteriores, ejecuta `git log --oneline --graph --all --decorate`.
2. Identifica:
   - Dónde está `HEAD`.
   - Dónde están `main`, `develop` y `origin/main`.
   - Los commits de merge (los que tienen dos líneas de entrada).
   - El commit donde resolviste el conflicto.

---

### Guía rápida: ¿cuándo uso cada comando?

| Situación | Comando | Por qué |
|---|---|---|
| Quiero saber si alguien subió algo, sin tocar mis archivos | `git fetch origin` | Solo actualiza las referencias `origin/...` |
| Quiero ver qué llegó antes de integrarlo | `git log --oneline HEAD..origin/<rama>` | Lista los commits que tú no tienes |
| Quiero traer e integrar los cambios de mi rama remota | `git pull` (o `git merge origin/<rama>` después de un fetch) | Descarga e integra en la rama actual |
| Quiero integrar lo nuevo de develop en mi rama | `git fetch origin` y `git merge origin/develop` | Mantiene tu rama al día con develop |
| ¿A qué rama sigue la mía? | `git branch -vv` | Muestra el upstream entre corchetes |
| Subo mi rama por primera vez | `git push -u origin <tu-rama>` | Configura el upstream correcto |
| `pull` se niega porque tengo cambios sin commit | `git commit` o `git stash` | Guarda tu trabajo antes de integrar |
| `push` rechazado (non-fast-forward) | `git pull` y después `git push` | Primero integra lo que te falta |
| Estoy en "detached HEAD" | `git switch -c <nombre>` | Crea una rama para no perder commits |
| Perdí un commit | `git reflog` | Historial de todo lo que apuntó HEAD |
| Agregué un archivo por error | `git restore --staged <archivo>` | Lo saca del commit sin borrarlo |
| Terminé y mi PR ya se integró | `git branch -d <rama>` y `git fetch --prune` | Limpia ramas locales y referencias remotas viejas |
| Quiero ver el panorama completo | `git log --oneline --graph --all` | Muestra ramas, merges y la posición de HEAD |
