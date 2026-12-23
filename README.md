# Evaluación práctica de Git/GitHub: segunda evaluación

## Objetivo
Corregir y aprender de los errores de la primera evaluación aplicando el flujo de Git/GitHub en un repositorio compartido. Los temas y comandos son **los mismos que ya conoces**, pero las situaciones son distintas. **Esta evaluación se realiza sin guía de comandos**: tú decides qué comando usar y en qué momento.

## Tiempo: 60 minutos
La evaluación es **cronometrada**. Lo que no esté publicado en GitHub al minuto 60 no se evalúa. El instructor integrará los PR conforme lleguen, para que también alcances a hacer la limpieza final.

| Minuto | Fase |
|---|---|
| 0 – 10 | Fase 1: Preparación |
| 10 – 30 | Fase 2: Desarrollo |
| 30 – 45 | Fase 3: Imprevisto (el instructor avisa cuándo empieza) |
| 45 – 60 | Fase 4: Entrega y cierre |

> **Consejo:** las preguntas de razonamiento se responden en el PR. Léelas desde el inicio y ve anotando tus ideas en `notas.txt` mientras trabajas.

## Reglas
- No se permite push directo a `main`, `develop` ni `develop-old`. Todo entra por Pull Request **hacia `develop`**.
- **No hagas merge de tu propio PR**: lo revisa e integra el instructor.
- No se permite `git push --force` ni subir tu trabajo a una rama distinta de la tuya.
- Tu rama debe llamarse `feature/eval2-nombre-apellido` (minúsculas, sin acentos).
- Lo único que tú agregas o modificas en tu PR es `participantes/nombre_apellido.md` (y `CONTRIBUTORS.md` solo si haces el reto extra). Además puede aparecer lo que integres del cambio del instructor en la Fase 3.
- Cada mensaje de commit debe describir claramente el cambio que contiene.

> Un PR hacia `main` o `develop-old`, un merge de tu propio PR o un push directo a `main`/`develop`/`develop-old` anulan el criterio de PR de la rúbrica.

## Ramas del repositorio
| Rama | Uso en esta evaluación |
|---|---|
| `develop` | Rama base de la segunda evaluación. De aquí creas tu rama y hacia aquí abres tu PR. |
| `develop-old` | Conserva el estado de la primera evaluación. Es **solo de consulta**: no crees ramas desde ella, no la integres en tu rama y no abras PR hacia ella. |
| `main` | No se usa en esta evaluación. |

## Instrucciones de trabajo
- **Todo se realiza en una sola terminal**, sin interfaces gráficas de Git. No la cierres ni la limpies durante la evaluación.
- Si ya tienes en tu equipo el repositorio de la primera evaluación, **úsalo y no lo vuelvas a clonar**. Si no lo tienes, clónalo y explica en `notas.txt` por qué los pasos 2 y 3 se ven distintos para ti.
- Trabaja con **copiar y pegar**: la evidencia se entrega con la salida real de la terminal, no con descripciones.

## Nivel de dificultad
Igual que en la primera evaluación, no basta con repetir una secuencia de comandos. Varias tareas te piden **descubrir algo antes de actuar**. Verifica el estado de tu repositorio en cada paso y anota lo que observes.

## Tu archivo
`participantes/nombre_apellido.md` debe tener estas secciones, en este orden:

~~~markdown
# Nombre Apellido

## Datos generales
- Usuario de GitHub:
- Rama de trabajo:

## Lo que aprendí de la primera evaluación
<!-- Dos errores (tuyos o que viste en el grupo) y el comando que los habría evitado -->

## Mis comandos clave
| Comando | ¿Cuándo lo uso? |
|---|---|
<!-- Mínimo 5 comandos -->

## Código del día
~~~

## Tareas

### Fase 1: Preparación (min 0–10)
1. Abre tu copia local del repositorio. **Sin modificar todavía ninguna rama**, actualiza la información del remoto.
2. Identifica:
   - En qué rama estás parado.
   - Qué ramas existen en el remoto.
   - Cuántos commits le faltan a tu `develop` local respecto a `origin/develop`.
3. Si todavía tienes tu rama local de la primera evaluación, intenta borrarla con el comando **seguro** (no forzado). Si Git se niega, **no la fuerces**: anota qué respondió y por qué crees que se negó.
4. Crea tu rama `feature/eval2-nombre-apellido` a partir de la versión **más reciente** de `develop`.
5. Crea `notas.txt` **dentro de la carpeta del repositorio**. Debe permanecer ahí durante toda la evaluación y no debe llegar al remoto. No está permitido moverlo fuera de la carpeta ni configurar Git para ignorarlo.
6. Anota en `notas.txt` lo que encontraste en los pasos 2 y 3.

### Fase 2: Desarrollo (min 10–30)
Construye tu archivo **sección por sección**. Cada sección es un commit que se sube a tu rama.

7. Crea el archivo con el título y la sección **Datos generales**. Haz commit y sube tu rama por primera vez.
8. Comprueba **a qué rama remota sigue** tu rama local y anótalo en `notas.txt`. Debe seguir a `origin/feature/eval2-nombre-apellido`. Si sigue a otra, corrígelo antes de continuar.
9. Agrega la sección **Lo que aprendí de la primera evaluación**. Haz commit y sube tu rama.
10. Agrega la sección **Mis comandos clave**. Esta vez prepara el commit con `git add .` **a propósito**. Antes de confirmar, revisa qué se va a incluir. Si se coló algo que no debe ir, sácalo **sin borrarlo** y confirma solo tu archivo. Anota en `notas.txt` qué detectaste y qué comando usaste. Haz commit y sube tu rama.

### Fase 3: Imprevisto (min 30–45)
El instructor anunciará que publicó el **código del día** en el repositorio remoto, pero **no dirá en qué rama**: puede ser `develop` o cualquier otra rama.

11. Sin modificar todavía tu rama, actualiza la información del remoto y **descubre en qué rama se publicó el cambio** y qué commits llegaron que tú todavía no tienes. Anota en `notas.txt` la rama y los commits.
12. Antes de integrarlo, revisa **qué cambiaría en tu rama** si lo integras. Anota en `notas.txt` qué archivos o líneas cambian.
13. Integra esa rama en tu rama de trabajo, **en tu repositorio local**. Si aparece un conflicto, resuélvelo sin dejar marcadores.
14. Escribe en la sección **Código del día** el código que encontraste, haz commit y sube tu rama. Si Git rechaza el push, resuélvelo sin forzar y sin subir a otra rama.

### Fase 4: Entrega y cierre (min 45–60)
15. Antes de abrir el PR, actualiza la información del remoto y revisa el historial para confirmar tres cosas. Anota en `notas.txt` lo que encontraste:
    - **Último commit de `develop`:** consulta cuál es el último commit de `origin/develop` y anota su hash. Comprueba que ese mismo hash aparece en el historial de tu rama. Si no aparece, `develop` avanzó: intégralo en tu rama antes de continuar.
    - **Tus commits:** en el historial gráfico de todas las ramas, identifica qué commits existen en tu rama y todavía no están en `develop`. Anota sus hashes y mensajes.
    - **Nada pendiente:** confirma que tu rama local no tiene commits sin subir a su rama remota.
16. Abre **tú mismo** un Pull Request **hacia `develop`** con el título `Evaluación 2 - Nombre Apellido`. Revisa la base antes de crearlo. En la descripción incluye:
    - Las respuestas a las preguntas de razonamiento.
    - Lo que confirmaste en el paso 15: el hash del último commit de `develop` y la lista de tus commits.
    - La salida de `git log --oneline --graph --all`, como texto en un bloque de código, donde se vea la integración del cambio del instructor.
    - El contenido de tu `notas.txt`.
17. Cuando el instructor integre tu PR, actualiza tu `develop` local, borra tu rama local ya integrada y depura las referencias a ramas remotas que ya no existen.
18. Pega la salida de `git branch -a` como **comentario** en tu PR.

## Preguntas de razonamiento
Responde en la descripción del PR, con tus propias palabras. En cada caso explica **qué está pasando, qué comando usarías y por qué**.

1. Ejecutas `git push` y Git responde `rejected (non-fast-forward)`. Un compañero te sugiere `git push origin HEAD:develop` "para que sí entre". ¿Qué pasaría si lo haces y qué harías en su lugar?
2. Al ejecutar `git pull` aparece `Your local changes to the following files would be overwritten by merge`. ¿Qué está protegiendo Git? Describe dos formas de continuar y en qué caso elegirías cada una.
3. `git status` muestra `HEAD detached at 3f2a1c9` y ya hiciste dos commits ahí. ¿Cómo pudiste llegar a esa situación y cómo vuelves a tu rama **sin perder** esos commits?
4. Al crear tu PR, GitHub muestra `base: main ← compare: feature/eval2-...` y el botón *Merge* está habilitado. ¿Qué está mal, qué riesgo hay en presionar *Merge* tú mismo y cómo lo corriges?
5. `git branch -vv` muestra tu rama así: `feature/eval2-ana-lopez a1b2c3d [origin/develop: ahead 3]`. ¿Qué problema te causará al hacer `git pull` y `git push`, y cómo lo corriges?

## Puntos extra: conflicto de merge
Agrega tu nombre en `CONTRIBUTORS.md` **justo debajo** del comentario. Como todos editan el mismo lugar, cuando el instructor integre el primer PR los demás tendrán un conflicto. Resuélvelo **en tu terminal** (no en la web de GitHub), conservando todos los nombres y sin dejar marcadores.

## Rúbrica (100 pts)

| # | Criterio | Puntos |
|---|----------|--------|
| 1 | Rama `feature/eval2-...` creada desde el `develop` más reciente | 10 |
| 2 | Upstream correcto hacia tu propia rama remota (paso 8) | 5 |
| 3 | Archivo en la ruta correcta, con todas sus secciones y el código del día completo | 10 |
| 4 | Un commit por sección (mínimo 4), con mensaje claro, y todos publicados | 10 |
| 5 | `notas.txt` fuera del PR y conservado localmente; archivo colado detectado y corregido (paso 10) | 10 |
| 6 | Rama del cambio identificada y revisada antes de integrarla (pasos 11 y 12) | 10 |
| 7 | Cambio integrado en tu rama local y publicado antes del PR (pasos 13 y 14) | 15 |
| 8 | PR hacia `develop` abierto por ti, sin merge propio ni push directo | 10 |
| 9 | Limpieza: `develop` actualizado, rama local borrada y referencias depuradas | 5 |
| 10 | Preguntas de razonamiento (2 pts c/u) | 10 |
| 11 | Evidencia en el PR: lo confirmado en el paso 15, historial gráfico y `notas.txt` | 5 |
| | **Extra:** conflicto en `CONTRIBUTORS.md` resuelto en terminal | +10 |

