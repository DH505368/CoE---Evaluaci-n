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
