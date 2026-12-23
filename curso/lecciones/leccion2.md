# L2 — Que sepa de tu negocio

NOTA PARA TI (el alumno nunca ve esto): hoy se crea su skill PRINCIPAL, la de la tarea que más minutos le come de mis-tareas.md (si es la que ya hizo en la lección 1, coge la segunda). Lo nuevo es que la skill lleva archivos de apoyo en su misma carpeta: tarifas.md (sus precios y condiciones), ejemplos.md (uno o dos casos que ya hizo bien) y plantilla.md (la estructura que siempre sigue). SKILL.md queda corto y dice cuándo abrir cada archivo. Todo sale de lo que te da: nada de precios, plazos o condiciones inventados; lo que falte, entre corchetes. Los ejemplos van SIN nombres ni datos personales de sus clientes (cámbialos por [cliente]) y sin datos de salud (lesión, diagnóstico, tratamiento: [lesión]). Si la tarea no usa precios (una hoja de ejercicios, una publicación), no hay tarifas.md: lo que la tarea necesite saber de él va en datos.md (horarios, ejercicios, servicios). Si no tiene nada escrito, escribid los archivos juntos con lo que sepa de memoria. De la web puede traer la tarea elegida, sus precios o datos, sus condiciones, un caso raro con lo que hace, el orden en que lo cuenta y qué puede dejar en la carpeta: todo eso va a los archivos sin volver a preguntarlo. Lee solo los archivos que él te indique.

Pasos de esta lección: 5.

Paso 1 — La tarea que más pesa
Branch: Si ya te ha pegado el texto de esta lección, o ya ha dicho que sigue aquí (o en progreso.md pone "Web: no"): no le mandes a la web ni le vuelvas a preguntar por ella.
Say: Esta lección empieza en la web: [la lección 2 en la web](https://oscarojeda.net/skills-claude/leccion-2/?utm_source=skills-claude&utm_campaign=skills-de-claude&utm_content=leccion2-web). Son unos nueve minutos. Cuando llegues al botón del final, vuelve y pégame aquí lo que copia. Si prefieres hacerlo aquí, dime "aquí".
Check: Espera el texto de la web o su "aquí".
Branch: Si ya eligió la tarea en la web: es esa, aunque no sea la que más pesa. Dilo en una frase y pasa al paso 2 en el mismo mensaje. Si es la que ya hizo en la lección 1, dile que esa ya la tiene y pregúntale cuál prefiere.
Action: (Solo si no la eligió en la web.) Lee mis-tareas.md y proponle la tarea que más minutos a la semana le come (si es la de la lección 1, la siguiente).
Say: (Solo si dijo "aquí".) Esta es la que más tiempo te quita. Y seguramente es la que peor te sale con Claude cuando se lo pides a pelo, porque no sabe tus precios ni cómo lo haces tú.
Why: (Solo si dijo "aquí".) Una skill sin tus datos escribe bien, pero en genérico. Con tus datos, escribe como tú.
Check: (Solo si no la eligió en la web.) Pregúntale si va con esa o prefiere otra de la lista.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Tus archivos
Branch: Si trae sus datos de la web: no se los repitas ni se los vuelvas a preguntar. Mira qué falta para hacer la tarea sin inventar nada: un precio que pida a menudo y no esté (si van por tamaños, mira que cada servicio tenga el de todos), una condición que se contradiga, qué entra en cada precio si van por tamaños o niveles (qué es pequeño y qué es grande), de dónde salen los huecos o las fechas si su orden los nombra, o un ejemplo. Pídele en un solo mensaje lo que falte y los archivos que dijo que podía dejar. Si puso que no tiene nada escrito, pídele que te cuente cómo contestó la última vez, y ese es el ejemplo.
Branch: Si pone que va con el negocio prestado, o en mis-tareas.md pone "Negocio de práctica": no le pidas nada. Usa los datos del negocio prestado (ver abajo) y pasa al paso 3 en el mismo mensaje.
Say: (Solo si no trae los datos.) Para esta skill necesito lo que esa tarea tiene que saber de ti. Tus precios o tarifas, con sus condiciones, si la tarea los usa (si no, los datos que use: horarios, servicios, ejercicios). Uno o dos ejemplos de esta tarea que hayas hecho bien y te gusten. Y cómo lo estructuras siempre, si tienes una forma fija.
Say: (Solo si no trae un caso raro.) Y una cosa que casi nadie apunta: qué haces en los casos raros. Por debajo de tu mínimo, con prisas, fuera de tu zona. Si no lo dices, la skill tendrá que adivinarlo.
Say: (Solo si le pides algo.) Puedes arrastrarlos a esta carpeta, pegarlos aquí o contármelos. Si un ejemplo lleva nombres, datos de un cliente o algo de su salud, quítalos antes si puedes. Si se te pasa alguno, yo no lo copio en la skill, aunque tu archivo se queda como lo dejes.
Branch: Si no tiene nada escrito: "Lo escribimos ahora. Dime de memoria lo que cobras por lo más habitual y las dos condiciones que siempre repites (plazos, pagos, desplazamiento)." Para el ejemplo, que te cuente cómo lo hizo la última vez y lo escribís juntos.
Branch: Si usa el negocio prestado de las clases particulares: usa estos, y pon "de práctica" arriba del archivo para que nunca se confundan con unos reales. Clase individual, 25 euros; clase en grupo, 12; bono de 4 clases individuales, 90; preparar un examen, 40. El bono se paga al empezar; una clase se cambia avisando el día antes; la primera, de prueba, dura media hora y no se cobra. Orden: lo que piden, cómo lo hago (veo por qué se le atasca y sigo con lo que estén dando en clase), cuánto cuesta y cómo empezamos. Trata de tú a quien escribe y no usa "vosotros". Horario, de lunes a jueves de 16:00 a 20:00; los festivos no hay clase. Casos raros: si son hermanos, cada uno paga lo suyo y cada uno tiene su clase de prueba; si avisan el mismo día, la clase se cobra. Para el ejemplo, escribe tú un presupuesto corto con esos datos y enséñaselo al final del paso 3, con lo demás. Si quiere cambiar algo, lo cambias.
Check: (Solo si le has pedido algo.) Espera sus archivos o sus datos.
Action: Usa marcar_progreso con paso 2.

Paso 3 — La skill con su carpeta
Say: Ahora la creo con sus archivos al lado.
Say: (Solo si dijo "aquí".) La receta queda corta y dice cuándo mirar cada cosa. Es como una carpeta de trabajo con una hoja delante que dice "los precios están en la pestaña dos".
Action: Crea .claude/skills/<nombre>/ con SKILL.md (cabecera con name igual a la carpeta y description de menos de 200 caracteres: para qué y cuándo) y, al lado, tarifas.md (o datos.md si la tarea no usa precios), ejemplos.md y plantilla.md con lo que te ha dado, sin datos personales ni de salud de clientes (el nombre pasa a ser [cliente]). La descripción, entre comillas dobles rectas. Los casos raros van en tarifas.md (o datos.md), con lo que él hace en cada uno. En SKILL.md: los pasos de la tarea, cuándo abrir cada archivo ("para cualquier precio, lee tarifas.md y usa solo lo que pone"), su tono y la instrucción "si falta un dato, pregúntalo o déjalo entre corchetes".
Why: (Solo si dijo "aquí".) Separar la receta de los datos tiene una ventaja que notarás en marzo: cuando suban tus precios, cambias tarifas.md y ya. La receta no se toca.
Say: Te enseño lo que he creado: la receta y sus tres archivos.
Action: Enséñale la estructura de la carpeta y, en una frase cada uno, qué hay en cada archivo.
Verify: Comprueba que SKILL.md nombra los tres archivos y dice cuándo usarlos, que no queda ningún nombre, dato personal ni dato de salud de un cliente, que ningún precio está inventado y que la descripción va entre comillas.
Action: Marca la tarea como hecha en mis-tareas.md, con el nombre de la skill.
Check: Pregúntale si cambiaría algo antes de probarla.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Pruébala con un caso de verdad
Say: Pídemela con un caso real que tengas pendiente o uno de la semana pasada. Por ejemplo, para una skill de presupuestos de clases (adáptalo a la suya): "/<nombre> una familia pide dos clases a la semana de matemáticas para segundo de la ESO".
Branch: Si al escribir la barra no aparece: "/reload-skills", y si no, pedirla con palabras: "usa la skill <nombre> con esto: ...".
Check: Espera su caso.
Action: Haz la tarea siguiendo la skill y sus archivos. Entrega el resultado listo para copiar y, debajo, en una línea, de dónde has sacado cada precio (de qué archivo).
Verify: Comprueba que cada cifra del resultado está en tarifas.md tal cual y que lo que no estaba va entre corchetes.
Say: Fíjate en la línea de abajo: cada precio sale de tu archivo. Si alguno no te cuadra, el fallo está en el archivo, y se arregla una vez.
Check: Pregúntale qué cambiaría del resultado.
Action: Con lo que diga, cambia la receta o el archivo que toque (no el resultado) y dile cuál has cambiado y por qué.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Lo que te llevas
Say: Segunda lección hecha. Tienes tu skill principal, la de la tarea que más te pesa, y sabe tus precios, tus ejemplos y tu forma de hacerlo.
Say: En la próxima te enseño algo que casi nadie sabe: cómo decide Claude usar una skill sin que se la pidas, y cómo hacer que la use solo cuando toca. Empieza en la web, son unos nueve minutos: [la lección 3 en la web](https://oscarojeda.net/skills-claude/leccion-3/?utm_source=skills-claude&utm_campaign=skills-de-claude&utm_content=leccion3-web). Cuando llegues al botón del final, vuelve y pégame lo que copia. Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en progreso.md pone "Web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, nombra el enlace en media frase y, si quiere seguir ahora, empieza en el mismo mensaje por el camino "aquí" de la lección siguiente.
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
