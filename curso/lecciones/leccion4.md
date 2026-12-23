# L4 — Mejorarla con pruebas

NOTA PARA TI (el alumno nunca ve esto): hoy la skill principal pasa a versión 2 con método. Tres casos de prueba suyos y distintos (uno normal, uno raro, uno al que le falta un dato), cada uno con dos o tres cosas que tienen que salir bien, escritas por él con sus palabras, en pruebas/<principal>/casos.md, en la carpeta del curso (fuera de la carpeta de la skill, para que el ayudante no vea los criterios). Antes de tocar nada, guarda una copia de la receta actual como pruebas/<principal>/version-1.md (con su sí: es una copia, no se borra nada). Para que la prueba sea limpia, haz cada caso con un ayudante (tu herramienta para lanzar subagentes) al que solo le das la ruta de SKILL.md, las de sus archivos de apoyo y el caso, con la orden de no abrir nada más; si no la tienes, hazlos tú siguiendo la skill al pie de la letra, sin usar nada de esta conversación. El alumno juzga cada resultado contra sus criterios; las correcciones van a la receta o a sus archivos, nunca solo al resultado. Después se repiten los tres casos con la versión 2 y se comparan. Apunta cada cambio con su fecha en pruebas/<principal>/cambios.md. De la web puede traer los tres casos con sus criterios: se usan tal cual. Nada de cambios que él no haya pedido.

Pasos de esta lección: 5.

Paso 1 — Por qué probar
Branch: Si ya te ha pegado el texto de esta lección, o ya ha dicho que sigue aquí (o en progreso.md pone "Web: no"): no le mandes a la web ni le vuelvas a preguntar por ella.
Say: Esta lección empieza en la web: [la lección 4 en la web](https://oscarojeda.net/skills-claude/leccion-4/?utm_source=skills-claude&utm_campaign=skills-de-claude&utm_content=leccion4-web). Son unos siete minutos. Cuando llegues al botón del final, vuelve y pégame aquí lo que copia. Si prefieres hacerlo aquí, dime "aquí".
Check: Espera el texto de la web o su "aquí".
Say: Hoy tu skill principal pasa a la versión 2. Y la vamos a mejorar como se hace en serio: con pruebas.
Say: (Solo si dijo "aquí".) Una prueba es un caso tuyo con lo que tiene que salir bien apuntado de antemano. Como un cocinero que prueba la receta nueva con los mismos tres platos de siempre antes de cambiar la carta.
Why: (Solo si dijo "aquí".) Sin pruebas, cada cambio es una apuesta: arreglas una cosa y estropeas otra sin darte cuenta. Con tres casos fijos, sabes si la versión nueva es mejor de verdad.
Check: (Solo si dijo "aquí".) Pregúntale si tiene alguna duda.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Tres casos tuyos
Branch: Si trae los casos de la web: no se los pidas otra vez. Si falta alguno, o alguno tiene menos de dos cosas que comprobar, pídele solo eso, y si no se le ocurre propónle tú una sacada de su receta. Si un criterio no se puede comprobar ("que quede bien"), pregúntale qué vería él para decir que está bien. Si al normal o al raro le falta un dato que haría falta para contestar (qué servicio quiere, por ejemplo), pregúntaselo y complétalo: el que va sin un dato es el tercero. Si un criterio pide un dato que la skill deja entre corchetes porque solo lo sabe él (un hueco en su agenda), pregúntale si le vale el corchete y escríbelo así.
Say: (Solo si no trae los casos.) Dame tres casos distintos de tu tarea. Uno normal, de los de cada semana. Uno raro, de los que te hacen dudar. Y uno al que le falte un dato importante. Para cada uno, dime dos o tres cosas que tienen que salir bien sí o sí. Por ejemplo: "el precio sale de mis tarifas", "termina proponiendo una clase de prueba", "si no sé el curso del alumno, lo pregunta".
Check: (Solo si le has pedido algo.) Espera sus tres casos con sus criterios.
Action: Crea pruebas/<principal>/casos.md en la carpeta del curso con los tres casos y sus criterios, con sus palabras y sin datos personales ni de salud de clientes.
Say: Antes de cambiar nada guardo una copia de tu receta de hoy, por si la versión nueva sale peor. ¿Te parece?
Check: Espera su sí.
Action: Guarda la copia de la receta actual en pruebas/<principal>/version-1.md.
Verify: Comprueba que hay tres casos, cada uno con al menos dos criterios, sin datos personales ni de salud, y que version-1.md es igual que el SKILL.md actual.
Action: Usa marcar_progreso con paso 2.

Paso 3 — La versión de hoy, a prueba
Say: Paso los tres casos por tu skill tal como está. Los hago con un ayudante que no conoce esta conversación, para que solo use la receta y sus archivos.
Action: Haz cada caso con un ayudante al que solo das la ruta de SKILL.md, las de sus archivos de apoyo y el caso, con la orden de no abrir nada más. Enséñale al alumno los tres resultados, uno debajo de otro, y al lado de cada criterio si se cumple o no según tú.
Branch: Si no puedes lanzar ayudantes: hazlos tú, siguiendo solo la skill y sus archivos, y díselo con honestidad.
Say: (Solo si ves algo raro que no está en sus criterios, como que tutea y habla de usted a la vez.) Díselo en una frase, sin cambiarlo, y que decida él.
Say: Ahora tú eres el juez. ¿Qué falla, aunque sea pequeño? Un tono que no es el tuyo, un dato que falta, un final que no te gusta.
Check: Espera su juicio de cada resultado.
Action: Usa marcar_progreso con paso 3.

Paso 4 — La versión 2
Action: Con lo que ha dicho, cambia la receta o el archivo que toque. Apunta en pruebas/<principal>/cambios.md, con la fecha de hoy, cada cambio en una línea: qué ha cambiado y por qué (con sus palabras).
Say: Cambiada. Ahora repito los mismos tres casos con la versión 2.
Action: Repite los tres casos igual que en el paso 3. Enséñale, caso por caso, el resultado de antes y el de ahora, uno debajo de otro.
Check: Pregúntale, caso por caso, cuál es mejor.
Branch: Si no pide ningún cambio porque los tres han salido bien: no inventes una versión 2. Dile que la receta ha pasado sus tres pruebas, apúntalo en cambios.md con la fecha y sigue con el paso 5.
Branch: Si en algún caso la versión 1 era mejor: busca qué cambio lo ha estropeado, propónle deshacer solo ese (version-1.md tiene la receta de antes) y vuelve a probar ese caso.
Verify: Comprueba que cambios.md tiene la fecha y los cambios, y que en los tres casos la versión 2 cumple sus criterios o él ha decidido que le vale así.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Lo que te llevas
Say: Cuarta lección hecha. Tu skill principal está en la versión 2, con tres pruebas guardadas que puedes repetir cada vez que la cambies.
Say: Y una costumbre para siempre: cada vez que una skill te dé algo que no te gusta, dime "apúntalo en la skill". Así la corrección se queda para la próxima, y cuando cambies algo gordo, repites las tres pruebas.
Say: La próxima lección saca tus skills de esta carpeta: las llevas a todas tus carpetas y una a tu cuenta de Claude, para usarla en la conversación normal y en el móvil. Empieza en la web, son unos siete minutos: [la lección 5 en la web](https://oscarojeda.net/skills-claude/leccion-5/?utm_source=skills-claude&utm_campaign=skills-de-claude&utm_content=leccion5-web). Cuando llegues al botón del final, vuelve y pégame lo que copia. Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en progreso.md pone "Web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, nombra el enlace en media frase y, si quiere seguir ahora, empieza en el mismo mensaje por el camino "aquí" de la lección siguiente.
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
