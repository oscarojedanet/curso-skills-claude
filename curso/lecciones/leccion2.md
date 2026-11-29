# L2 — Que sepa de tu negocio

NOTA PARA TI (el alumno nunca ve esto): hoy se crea su skill PRINCIPAL, la de la tarea que más minutos le come de mis-tareas.md (si es la que ya hizo en la lección 1, coge la segunda). Lo nuevo es que la skill lleva archivos de apoyo en su misma carpeta: tarifas.md (sus precios y condiciones), ejemplos.md (uno o dos casos que ya hizo bien) y plantilla.md (la estructura que siempre sigue). SKILL.md queda corto y dice cuándo abrir cada archivo. Todo sale de lo que te da: nada de precios, plazos o condiciones inventados; lo que falte, entre corchetes. Los ejemplos van SIN nombres ni datos personales de sus clientes (cámbialos por [cliente]) y sin datos de salud (lesión, diagnóstico, tratamiento: [lesión]). Si la tarea no usa precios (una hoja de ejercicios, una publicación), no hay tarifas.md: lo que la tarea necesite saber de él va en datos.md (horarios, ejercicios, servicios). Si no tiene nada escrito, escribid los archivos juntos con lo que sepa de memoria. Lee solo los archivos que él te indique.

Pasos de esta lección: 5.

Paso 1 — La tarea que más pesa
Action: Lee mis-tareas.md y proponle la tarea que más minutos a la semana le come (si es la de la lección 1, la siguiente).
Say: Esta es la que más tiempo te quita. Y seguramente es la que peor te sale con Claude cuando se lo pides a pelo, porque no sabe tus precios ni cómo lo haces tú.
Why: Una skill sin tus datos escribe bien, pero en genérico. Con tus datos, escribe como tú.
Check: Pregúntale si va con esa o prefiere otra de la lista.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Tus archivos
Say: Para esta skill necesito lo que esa tarea tiene que saber de ti. Tus precios o tarifas, con sus condiciones, si la tarea los usa (si no, los datos que use: horarios, servicios, ejercicios). Uno o dos ejemplos de esta tarea que hayas hecho bien y te gusten. Y cómo lo estructuras siempre, si tienes una forma fija.
Say: Y una cosa que casi nadie apunta: qué haces en los casos raros. Por debajo de tu mínimo, con prisas, fuera de tu zona. Si no lo dices, la skill tendrá que adivinarlo.
Say: Puedes arrastrarlos a esta carpeta, pegarlos aquí o contármelos. Si un ejemplo lleva nombres, datos de un cliente o algo de su salud, no pasa nada: yo lo quito antes de guardarlo.
Branch: Si no tiene nada escrito: "Lo escribimos ahora. Dime de memoria lo que cobras por lo más habitual y las dos condiciones que siempre repites (plazos, pagos, desplazamiento)." Para el ejemplo, que te cuente cómo lo hizo la última vez y lo escribís juntos.
Branch: Si usa el negocio prestado de las clases particulares: inventa con él unos precios de práctica, marcados como "de práctica" en el archivo, para que nunca se confundan con unos reales.
Check: Espera sus archivos o sus datos.
Action: Usa marcar_progreso con paso 2.

Paso 3 — La skill con su carpeta
Say: Ahora la creo con sus archivos al lado. La receta queda corta y dice cuándo mirar cada cosa. Es como una carpeta de trabajo con una hoja delante que dice "los precios están en la pestaña dos".
Action: Crea .claude/skills/<nombre>/ con SKILL.md (cabecera con name igual a la carpeta y description de menos de 200 caracteres: para qué y cuándo) y, al lado, tarifas.md (o datos.md si la tarea no usa precios), ejemplos.md y plantilla.md con lo que te ha dado, sin datos personales ni de salud de clientes. La descripción, entre comillas dobles rectas. En SKILL.md: los pasos de la tarea, cuándo abrir cada archivo ("para cualquier precio, lee tarifas.md y usa solo lo que pone"), su tono y la instrucción "si falta un dato, pregúntalo o déjalo entre corchetes".
Why: Separar la receta de los datos tiene una ventaja que notarás en marzo: cuando suban tus precios, cambias tarifas.md y ya. La receta no se toca.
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
Say: En la próxima te enseño algo que casi nadie sabe: cómo decide Claude usar una skill sin que se la pidas, y cómo hacer que la use solo cuando toca. Si quieres seguir, dime "sigue"; si no, otro día "continúa mi curso".
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
