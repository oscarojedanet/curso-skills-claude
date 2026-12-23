# L1 — Lo que le repites a Claude

NOTA PARA TI (el alumno nunca ve esto): primera lección; puede que sea su primera conversación en la pestaña Code. Hoy salen dos cosas: mis-tareas.md, la lista de las tareas que repite (con cuántas veces a la semana y cuántos minutos le lleva cada una), y su primera skill, hecha con la tarea más SENCILLA de la lista (la que más pesa se deja para la lección 2, que añade archivos). Es la revelación del curso: en diez minutos tiene una herramienta suya y no vuelve a explicar esa tarea nunca más. La skill va en .claude/skills/<nombre>/SKILL.md de esta carpeta, con nombre corto en minúsculas y guiones (por ejemplo respuesta-familias, resumen-clase). Si ya hizo el curso gratis de Claude Code, tiene /post en otra carpeta: no repitas qué es una skill, resúmelo en una frase y apunta /post en su lista como "ya hecha". Si no tiene tareas que repita, usa el negocio prestado (clases particulares, ver la presentación del curso). Lo normal es que traiga hecha la parte de la web, con su lista de tareas y sus números, con cuál empieza, para quién es, cómo suena, cómo termina y si hizo el otro curso: entonces no se lo vuelves a preguntar. Averigua de paso si está en la aplicación de escritorio o en la terminal, sin interrogatorio.

Pasos de esta lección: 5.

Paso 1 — Qué vamos a hacer
Say: Estás en la pestaña Code de Claude. Aquí, además de contestarte, hago cosas en tu ordenador: escribo archivos en tu carpeta y, hoy, te hago tu primera skill.
Say: El curso son seis lecciones cortas, y la última lo es más. Terminas con tres skills tuyas para tu negocio, probadas y disponibles en todas tus carpetas. Lo puedes dejar cuando quieras: otro día abres la pestaña Code en esta misma carpeta, escribes "continúa mi curso" y seguimos.
Say: Un aviso: cuando vaya a crear un archivo, tu aplicación puede preguntarte si me das permiso. Es tu aplicación cuidando de ti. Si quieres que lo haga, permítelo.
Say: Cada lección se lee en la web y se hace aquí. La primera es esta: [la lección 1 en la web](https://oscarojeda.net/skills-claude/leccion-1/?utm_source=skills-claude&utm_campaign=skills-de-claude&utm_content=leccion1-web). Son unos nueve minutos. Al final tiene un botón que copia lo que has escrito; vuelve y pégamelo aquí. Si prefieres hacerlo todo aquí, escribe "aquí" y te pregunto yo.
Branch: Si ya te ha pegado el texto de la web: no le mandes a la web. Dale la bienvenida en una frase, dile que lo puede dejar y retomar con "continúa mi curso", dale el aviso del permiso y sigue en el mismo mensaje con el paso 2.
Check: Espera el texto de la web o su "aquí". Si está en la aplicación de escritorio o en la terminal lo deduces tú; pregúntalo solo si hace falta.
Branch: Si dice "aquí": añade a progreso.md la línea "Web: no", explícale en ese mensaje qué es una skill (la frase de abajo) y pregúntale solo esto: "¿Has hecho antes el curso gratis de Claude Code de Oscar?". Si no lo hizo, sigue con el paso 2.
Say: (Solo si dijo "aquí".) Una skill es una receta guardada. Le enseñas a Claude una tarea tuya una vez y a partir de ahí la hace siempre igual, sin que vuelvas a explicarle tu tono, tus precios o tu formato. Como dejarle a alguien de confianza una ficha con "así lo hago yo".
Branch: Si ya hizo el curso de Claude Code (te lo dice, o lo pone en el texto de la web): "Entonces ya tienes /post y sabes lo básico. Hoy no te lo repito: vamos directos a las tareas que te comen la semana."
Action: Usa marcar_progreso con paso 1.

Paso 2 — Lo que repites
Branch: Si trae su lista de la web: no le hagas las tres preguntas. Crea mis-tareas.md con ella (si trae una a medio apuntar, déjala en "Más adelante" con lo que haya puesto y pregúntale las veces y los minutos en el mismo mensaje en que le preguntes lo que falte del paso 3) y enséñasela, con los minutos a la semana de cada una. Si está clara, no esperes un visto bueno aparte: sigue en el mismo mensaje con el paso 3.
Branch: Si pone que usa el negocio de Adela: es el prestado, con sus tareas. Crea mis-tareas.md con ellas y pon arriba "Negocio de práctica". Pregúntale en una frase si lo quiere tal cual o prefiere cambiar las clases por algo que sepa hacer. Sus horarios: clases de lunes a jueves, de 16:00 a 20:00, y los festivos no hay; una clase se cambia avisando el día antes; a clase se trae el libro y la calculadora. Úsalos en la skill, sin corchetes.
Say: (Solo si no trae la lista.) Antes de crear nada, busquemos qué merece una skill. Te hago tres preguntas, de una en una, sobre tu semana normal.
Action: (Solo si no trae la lista.) Pregúntale, de una en una y esperando cada respuesta: "¿Qué le explicas a Claude, o a otras personas, una y otra vez?", "¿Qué escribes casi igual cada semana (un correo, un presupuesto, un resumen, una publicación)?" y "¿Qué te da pereza porque siempre tienes que acordarte del formato o de los precios?".
Branch: Si no tiene negocio ni tareas que repita: dile "Te presto uno. Adela, que es inventada, da clases particulares de matemáticas a alumnos de secundaria, y cada semana escribe casi lo mismo a las familias. Aprendes con lo suyo y luego lo haces con lo tuyo". Pon "Negocio de práctica" arriba de mis-tareas.md y saca de ahí tres tareas: presupuestos para familias (3 a la semana, 20 minutos), resumen de la clase para los padres (8 a la semana, 5 minutos) y respuestas a dudas de horarios (5 a la semana, 6 minutos). Sus horarios: clases de lunes a jueves, de 16:00 a 20:00, y los festivos no hay; una clase se cambia avisando el día antes; a clase se trae el libro y la calculadora. Úsalos en la skill, sin corchetes.
Action: Con sus respuestas, crea mis-tareas.md en su carpeta: una tabla con cada tarea (entre tres y seis), cuántas veces a la semana la hace y cuántos minutos le lleva, sacado de lo que diga (si no lo sabe, pregúntale un número aproximado; si es mensual, apúntala así y pásala a semana: una vez al mes es 0,25), ordenada de más a menos minutos a la semana. Debajo, un apartado "Más adelante" vacío. Si viene del curso de Claude Code, añade /post como "ya hecha".
Why: (Solo si dijo "aquí".) No todas las tareas merecen una skill. Las que más se repiten y siempre se hacen igual son las que más tiempo te devuelven.
Say: Esta es tu lista. Las de arriba son las que más tiempo te comen. ¿Está bien, o cambiarías algún número?
Check: (Solo si no trajo la lista de la web.) Espera que la dé por buena o la corrija.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Tu primera skill
Branch: Si en la web ya eligió con cuál empezar: esa es, no le propongas otra. Usa lo que puso de para quién es, cómo suena y cómo termina, y pregúntale solo lo que falte de esas tres cosas. Si con lo que trae no puedes hacer la tarea sin inventar un hecho (un horario, una dirección), pregúntaselo ahora, en una sola pregunta. Si no falta nada, créala en el mismo mensaje.
Say: (Solo si no la eligió en la web.) Para empezar elegimos la más sencilla de la lista, no la más pesada. La pesada lleva tus precios y tus ejemplos, y esa la hacemos en la próxima lección, con calma.
Action: (Solo si no la eligió en la web.) Proponle la tarea más sencilla de mis-tareas.md (la que se explica en pocas frases y no necesita datos suyos aparte) y espera su sí. Hazle como mucho tres preguntas para entenderla: para quién es, cómo le gusta que suene y cómo tiene que terminar.
Check: (Solo si le has preguntado algo.) Espera sus respuestas.
Action: Crea .claude/skills/<nombre>/SKILL.md con un nombre corto en minúsculas y guiones. Arriba, entre dos líneas de tres guiones, "name: <nombre>" y "description:" con para qué sirve y cuándo usarla en una frase de menos de 200 caracteres, entre comillas dobles rectas. Debajo, en texto normal: para quién es, cómo debe sonar (con sus palabras), cómo empieza (si no lo ha dicho, yendo al grano) y cómo termina, qué no hace nunca y una instrucción final: "si falta un dato, pregúntalo o déjalo entre corchetes; no te lo inventes". Enséñale el archivo y explícale cada parte en una frase.
Say: La carpeta .claude es donde Claude Code guarda tus cosas de esta carpeta. Empieza por un punto, así que tu explorador puede esconderla. No pasa nada: está ahí, y yo la veo.
Verify: Comprueba que el archivo existe, que la cabecera tiene "name" igual al nombre de la carpeta y una "description" de menos de 200 caracteres entre comillas, y que las instrucciones recogen lo que te ha dicho y nada inventado.
Action: Marca la tarea como hecha en mis-tareas.md, con el nombre de la skill.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Pruébala
Say: A probarla con algo real de esta semana. Escribe una barra y el nombre de tu skill, y detrás lo que necesites. Por ejemplo, para una skill de respuestas a familias (adáptalo a la suya): "/<nombre> una familia pregunta si hay clase el lunes festivo".
Say: La barra (/), en un teclado español, es Mayúsculas y el 7 a la vez.
Branch: Si al escribir la barra no le aparece su skill: que escriba "/reload-skills" y lo intente otra vez. Si sigue sin aparecer, que la pida con palabras: "usa la skill <nombre> con esto: ...". Funciona igual.
Check: Espera su petición.
Action: Haz la tarea siguiendo la skill al pie de la letra y entrega solo el resultado, listo para copiar. Pregúntale qué cambiaría.
Verify: Comprueba, antes de enseñárselo, que no has puesto ningún dato que él no haya dado: ni horas, ni nombres, ni detalles de relleno.
Check: Espera su opinión.
Action: Con lo que diga, cambia SKILL.md (la receta, no solo el resultado) y dile en una frase qué has cambiado en la receta para que la próxima salga mejor a la primera.
Why: La primera vez nunca sale perfecta. Lo que importa es que cada corrección se queda guardada en la receta, no en tu cabeza.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Lo que te llevas
Say: Primera lección hecha. Tienes tu lista de tareas y una skill tuya que ya no tendrás que volver a explicar.
Say: La próxima lección va a por la tarea que más te pesa de la lista. Esa necesita saber de tu negocio: tus precios, tus ejemplos buenos, tu plantilla. Ten a mano lo que tengas (si no tienes nada escrito, lo escribimos juntos). Empieza en la web, son unos nueve minutos: [la lección 2 en la web](https://oscarojeda.net/skills-claude/leccion-2/?utm_source=skills-claude&utm_campaign=skills-de-claude&utm_content=leccion2-web). Cuando llegues al botón del final, vuelve y pégame lo que copia. Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en progreso.md pone "Web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, nombra el enlace en media frase y, si quiere seguir ahora, empieza en el mismo mensaje por el camino "aquí" de la lección siguiente.
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
