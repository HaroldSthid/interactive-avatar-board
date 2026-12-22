# Interactive Avatar Board

Juego de preguntas en vivo tipo "carrera de avatares": el docente hostea una sala, los estudiantes se conectan desde su celular o compu y compiten para responder más rápido. El frontend sigue siendo estático (se sirve desde GitHub Pages), pero ahora sincroniza a los jugadores a través de un servidor relay propio por WebSocket (`server/`, desplegado en Render) en vez de conexiones P2P directas.

**Link en vivo**: https://haroldsthid.github.io/interactive-avatar-board/

## Instrucciones para el docente (host)

1. Abrí el link.
2. Click en **"Start Hosting"**.
3. Compartí el **Room ID** que se genera (decilo en voz alta o proyectalo) para que los estudiantes lo usen al unirse.
4. Opcional: click en **"Simulator: On"** para armar una demo/prueba rápida con estudiantes simulados, sin necesitar conexiones reales.
5. Click en **"Start Game"** para arrancar la primera pregunta del banco. Cada pregunta tiene un **cronómetro de 20 segundos** (barra que se va vaciando, con tick-tock y alarma). Si llega a 0, la ronda termina sola, se muestra el leaderboard unos segundos (8 por defecto, con una cuenta regresiva "Next question in Ns") y **pasa sola a la siguiente pregunta**. Podés apagar esto o cambiar los segundos (3 a 60) con el control **"Auto-advance"** de la barra del host.
6. Click en **"Next Question"** para avanzar a la siguiente pregunta (también corta el cronómetro si todavía estaba corriendo).
7. Click en **"Finalizar sesión"** en cualquier momento (excepto en LOBBY) para cerrar la sesión y mostrar el ranking final acumulado, tanto en el board como en el celular de cada estudiante.
8. Click en **"Reset"** para reiniciar toda la sesión (vuelve al banco de preguntas desde el principio y borra el puntaje acumulado), incluso después de "Finalizar sesión".

### Flujo rápido del host (resumen)

Son botones distintos para fases distintas — no se reemplazan entre sí:

1. **Start Game** — arranca el quiz (solo funciona desde el lobby).
2. **End Question / Next Question** — es el mismo botón: durante la pregunta termina la ronda y muestra el leaderboard; después, pasa a la siguiente. Cuando se acaba el cronómetro la pregunta termina sola y, con **Auto-advance** prendido (por defecto), pasa sola a la siguiente después de unos segundos de leaderboard. Si terminás la pregunta a mano con "End Question" **nunca avanza sola** (el control es tuyo), y clickear "Next Question" durante la espera salta el tiempo restante.
3. **Finalizar sesión** — cierra el quiz y muestra el ranking final.
4. **Start Bonus Round** — se habilita solo después de "Finalizar sesión"; lanza el juego para los finalistas (se juega tocando la pantalla del celular para saltar).
5. **Download results** — descarga el CSV, desde el ranking final o desde los resultados del bonus.
6. **Reset** — borra la sesión y vuelve al lobby (los estudiantes tienen que volver a unirse).

### Regla de alias (identificar a los estudiantes)

En la barra del host, antes de empezar, podés elegir cómo se valida el alias con el que se unen los estudiantes:

- **Any alias** (por defecto): cualquier alias.
- **Student ID prefix**: el alias debe empezar con el ID de estudiante (cantidad de dígitos configurable, 10 por defecto) seguido de `_`, por ejemplo `0000298552_Shadow`.
- **Custom regex**: una expresión regular propia, útil para otras universidades o empresas.

Si el alias no cumple, el estudiante ve el motivo y no puede participar. La regla se bloquea al iniciar la sesión y se recuerda en el navegador del host. Solo valida el **formato**, no que el ID exista en tu lista.

### Descargar resultados (CSV)

Con el botón **"Download results"** se baja un CSV con: `student_id`, `alias`, `correct_answers`, `total_questions`, `speed_points`, `rank`, `bonus_score` y `bonus_champion`. Notas:

- `correct_answers` cuenta las respuestas correctas; `speed_points` es el puntaje por velocidad (no son lo mismo — para una nota, usá las correctas).
- El `student_id` conserva los ceros iniciales en Excel (se escribe como texto).
- Una sesión = un CSV. Si hacés varias rondas, juntá los archivos en una hoja de cálculo.

## Instrucciones para el estudiante

1. Abrí el mismo link, desde tu propio dispositivo.
2. Andá a **"Join a Board"**.
3. Pegá el **Room ID** que te pasó el docente.
4. Poné tu nombre o ID de estudiante.
5. Elegí uno de los 4 avatares pixel-art (diseños originales tipo héroe tech, ver previsualización al lado del selector) **o** subí tu propia foto en JPG (opcional, tiene prioridad sobre el avatar elegido si la subís). Cualquier foto real sacada con el celular sirve — se achica y comprime automáticamente en el navegador antes de enviarse, así que no hay que preocuparse por el tamaño del archivo original.
6. Click en **"Join Board"**.
7. Esperá a que el docente arranque la pregunta.
8. Tocá A, B, C o D antes que el resto — la velocidad de respuesta define el ranking.

## Puntaje acumulado y ranking final

Además del ranking de velocidad de cada ronda (que se muestra y se descarta en cada vuelta), el juego lleva un **puntaje acumulado por estudiante** a lo largo de toda la sesión.

**Regla de puntaje** (simple, fácil de explicar en clase): en cada ronda, entre los estudiantes que respondieron **correcto**, si hubo `N` respuestas correctas, el más rápido se lleva `N` puntos, el segundo más rápido `N-1`, y así hasta el último correcto, que se lleva `1` punto. Quien respondió mal o no respondió, `0` puntos esa ronda. Esos puntos se suman al total acumulado del estudiante en toda la sesión.

Al clickear **"Finalizar sesión"**, el docente cierra la sesión y se muestra el **ranking final** (ordenado de mayor a menor puntaje acumulado, con el ganador destacado) tanto en el board del docente como en la pantalla de cada estudiante conectado. Los estudiantes que nunca sumaron puntos igual aparecen en el ranking (al final), para que el docente vea el panorama completo de la clase, no solo a los que puntuaron.

## Ronda bonus: Husky Jump

Al terminar el quiz, el docente puede lanzar una **ronda extra de habilidad** para los mejores puntajes — pensada como algo aparte de la velocidad para responder, más parecida a reflejos/timing.

1. Con la sesión en estado "Finalizar sesión" (después del ranking final), aparece el botón **"Start Bonus Round"** en el board del docente.
2. Clasifican los **3 mejores puntajes acumulados** del quiz — si hay empate en el 3er puesto, entran todos los empatados (puede terminar siendo "top 4" o más ese día, nadie queda afuera por un empate).
3. Cada finalista juega en **su propio celular**, al mismo tiempo que los demás (no hace falta turnarse). El juego es tipo "el dinosaurio de Chrome sin internet", pero con un husky: tocá la pantalla para saltar y esquivar los conos de tránsito que van apareciendo. La dificultad sube gradualmente cuanto más dura la partida.
4. El resto de la clase (los que no clasificaron) ve un mensaje simple avisando que hay una ronda bonus en curso — el resultado se sigue en el board del docente, que muestra el **puntaje de cada finalista actualizándose en vivo** mientras juegan.
5. Cuando todos terminan (o se agota el tiempo, o el docente corta la ronda a mano con **"Finalizar ronda bonus"**), se anuncia un **campeón de habilidad** — separado del campeón del quiz, no modifica el ranking acumulado. Si hay empate en el puntaje más alto, se anuncian co-campeones.

**Ojo con el arte del husky:** es una silueta simple dibujada en el canvas (no una ilustración detallada) — suficiente para reconocer al personaje corriendo/saltando, pero no busques un dibujo realista.

## Cómo editar el banco de preguntas

Las preguntas se organizan **por tema**: hay un archivo por tema en la carpeta `questions/` (hoy `scrum.json`, `programacion.json` —"Fundamentos de programación"— y `cultura-general.json`). Cada archivo tiene el `id` del tema (solo minúsculas, números y guiones), su `title` y la lista de preguntas — pregunta, opciones A-D y respuesta correcta juntos, todo en el mismo lugar:

```json
{
  "id": "cultura-general",
  "title": "Cultura general",
  "questions": [
    {
      "id": 9,
      "text": "¿Cuál es la capital de Francia?",
      "options": { "A": "Madrid", "B": "París", "C": "Roma", "D": "Berlín" },
      "correctAnswer": "B"
    }
  ]
}
```

Después de editar cualquier archivo de `questions/`, corré:

```bash
node scripts/generate-questions.mjs
```

Esto regenera la carpeta `banks/` a partir de las fuentes, validando de paso que los `id` de tema sean únicos y válidos, que no haya `id` de pregunta duplicados dentro de un tema, que las 4 opciones estén completas y que `correctAnswer` sea A/B/C/D — si algo está mal, el script corta con un mensaje señalando el archivo y la pregunta exactas, en vez de dejarte con archivos desincronizados.

**Para agregar un tema nuevo:** creá un archivo nuevo en `questions/` (por ejemplo `questions/historia.json`, con su `id`, `title` y `questions`) y corré el generador. Aparece solo en el selector, sin tocar `app.js`. Los `id` de pregunta solo tienen que ser únicos dentro de su tema (pueden repetirse entre temas).

**`banks/`** es una carpeta **generada** (tiene un `README.md` que lo avisa) — no hace falta editarla a mano, y si lo hacés, el próximo `generate-questions.mjs` la reconstruye de cero. Contiene `index.json` (la lista de temas con su cantidad de preguntas) y, por tema, `<tema>.questions.json` (enunciados y opciones, sin respuestas) y `<tema>.answers.json` (las respuestas).

### Cómo redactar buenas preguntas

El quiz sirve para **repasar vocabulario y distinguir términos parecidos** (por ejemplo, *Sprint*, *Sprint Planning* y *Sprint Review* no son lo mismo), no para tender trampas. Algunas pautas:

- **Distinguí hermanos:** los distractores tienen que ser los términos que se confunden con la respuesta correcta (si la respuesta es *Sprint Review*, las otras opciones son *Sprint Planning*, *Sprint Retrospective* y *Daily Scrum*), no opciones absurdas.
- **Variá la dirección:** definición → término ("¿Qué reunión sirve para planificar el Sprint?"), término → definición ("¿Qué es el Sprint Backlog?") y rol → responsabilidad.
- **Enunciados cortos y palabras simples**, sin jerga más allá del término que se está evaluando. Una sola respuesta claramente correcta y ninguna opción tipo "todas las anteriores".
- **Opciones de largo parecido y gramática paralela**, para que el largo no delate la respuesta. En las numéricas, ordenalas de menor a mayor.
- **Balanceá las letras:** que la respuesta correcta caiga en A, B, C y D más o menos por igual (cerca del 25% cada una) y que no se repita la misma letra tres veces seguidas.

Al correr `node scripts/generate-questions.mjs` se imprime una **tabla de distribución** por tema y para el modo mixto, y aparecen `WARNING` (no frenan la generación) si alguna letra queda fuera del 15%-35%, si la opción correcta es la más larga en más del 40% de las preguntas de un tema, o si hay 3 o más respuestas seguidas con la misma letra. Lo ideal es que no aparezca ninguno.

### Elegir el tema al armar la sala

En el formulario **"Host a Board"**, antes de clickear "Start Hosting", elegí el tema en el selector **"Question topic"**: un tema puntual o **"All topics (mixed)"**, que mezcla todos (por defecto, o el último que elegiste: se recuerda en el navegador del host). El tema se bloquea cuando la sala está creada, y se muestra en el board junto al Room ID. Si no se pueden cargar las preguntas, se muestra un error y no se crea la sala.

Con un tema puntual, el **Room ID** lleva el nombre del tema como prefijo, por ejemplo `SCRUM-4821`; con "All topics" queda el formato de siempre (`ROOM-4821`). Los estudiantes no eligen ni cargan nada: usan el Room ID que les pasás y el host les envía cada pregunta.

### ¿Por qué siguen siendo dos archivos separados?

Los enunciados y opciones (`<tema>.questions.json`) y las respuestas correctas (`<tema>.answers.json`) viven en archivos distintos, y el navegador del **docente** solo pide los del tema elegido, recién al hacer click en "Start Hosting". Los estudiantes **no** cargan ningún banco ni ninguna respuesta al abrir la app. Separar la respuesta correcta evita que cualquiera que abra la consola del navegador vea todas las respuestas de antemano.

**Ojo:** esto sigue siendo una mitigación, no seguridad real. Como es un sitio 100% estático sin backend, no hay forma de ocultarle un archivo a alguien que sepa pedirlo directamente por URL (un estudiante técnicamente decidido podría igual entrar a `.../banks/<tema>.answers.json` a mano). El generador no cambia esa garantía — solo evita que la separación se rompa por un error de tipeo al mantener los archivos a mano. Si el docente necesita una garantía real de que las respuestas no se puedan ver, hace falta un backend — eso queda fuera del alcance de este proyecto.

El juego arranca con **64 preguntas de ejemplo** repartidas en cuatro temas: SCRUM (16), fundamentos de programación (18), herramientas — CodePen, Colab y GitHub (15) y cultura general (15). El orden es **aleatorio** (no repite ninguna hasta usar todas las del tema elegido, o las 64 en modo mixto), y recién ahí vuelve a mezclar el mazo para la siguiente vuelta — así que con una clase de 40 alumnos y varias rondas, no es tan predecible ni se repite tan rápido como con un orden fijo. Podés agregar todas las preguntas y temas que quieras en `questions/` siguiendo el mismo formato, sin tocar `app.js`.

## Limitaciones conocidas

- Depende de que el servidor relay (`server/`) esté levantado y accesible — si el relay se cae, se cae el juego entero para todos los conectados (host y estudiantes). Ya no hay dependencia de WiFi compartida, aislamiento de clientes, ni servidores TURN: todo el tráfico pasa por el relay, no por conexiones P2P directas entre dispositivos.
- El relay corre en el free tier de Render, que duerme la instancia tras un rato sin tráfico. El servidor se auto-hace ping cada 10 minutos para evitar ese cold start (ver `server/README.md`); si ese mecanismo falla o se desactiva, el primer host de la clase puede tardar hasta ~60s en conectar mientras la instancia se despierta.
- El relay está desplegado en `https://avatar-board-relay.onrender.com` (Render free tier) — ver `server/README.md` para redeploy o cambio de URL si hace falta.
- Si un estudiante real se une **después** de activar el simulador, el simulador no genera estudiantes mock nuevos (no se mezclan automáticamente).
- Si un estudiante pierde la conexión (por ejemplo, se le apaga la pantalla), su celular intenta reconectarse solo con el mismo alias y el host le reenvía el estado actual; mientras tanto no se marca como desconectado en el board del host. Si el host recarga la página o hace **Reset**, la lista de estudiantes se pierde y todos deben volver a unirse.
- La separación entre `<tema>.questions.json` y `<tema>.answers.json` (en `banks/`) es una mitigación contra exposición casual, no seguridad real (ver arriba) — no hay backend que pueda garantizar que las respuestas queden realmente ocultas.
- La ronda bonus (Husky Jump) es una feature nueva — probada con grupos chicos, todavía no con una clase completa jugándola en simultáneo. El arte del husky y los conos son formas simples dibujadas en canvas, no ilustraciones.
- Los efectos de sonido de la ronda bonus (salto/choque) dependen de que el navegador permita reproducir audio — algunos navegadores mobile lo bloquean sin una interacción previa del usuario en esa página; si no se escucha nada, revisá que el celular no esté en silencio antes de asumir que es un bug.

## Licencia

El código y los bancos de preguntas se publican con licencia [MIT](LICENSE). Los avatares de `avatars/` se generaron con IA y tienen una nota propia: ver [`CREDITS.md`](CREDITS.md).
