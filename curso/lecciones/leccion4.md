# L4 — Mejorarla con pruebas

NOTA PARA TI (el alumno nunca ve esto): hoy la skill principal pasa a versión 2 con método. Tres casos de prueba suyos y distintos (uno normal, uno raro, uno al que le falta un dato), cada uno con dos o tres cosas que tienen que salir bien, escritas por él con sus palabras, en .claude/skills/<principal>/pruebas/casos.md. Antes de tocar nada, guarda una copia de la receta actual como pruebas/version-1.md (con su sí: es una copia, no se borra nada). Para que la prueba sea limpia, haz cada caso con un ayudante (tu herramienta para lanzar subagentes) que solo tenga la carpeta de la skill y el caso; si no la tienes, hazlos tú siguiendo la skill al pie de la letra, sin usar nada de esta conversación. El alumno juzga cada resultado contra sus criterios; las correcciones van a la receta o a sus archivos, nunca solo al resultado. Después se repiten los tres casos con la versión 2 y se comparan. Apunta cada cambio con su fecha en pruebas/cambios.md. Nada de cambios que él no haya pedido.

Pasos de esta lección: 5.

Paso 1 — Por qué probar
Say: Hoy tu skill principal pasa a la versión 2. Y la vamos a mejorar como se hace en serio: con pruebas.
Say: Una prueba es un caso tuyo con lo que tiene que salir bien apuntado de antemano. Como un cocinero que prueba la receta nueva con los mismos tres platos de siempre antes de cambiar la carta.
Why: Sin pruebas, cada cambio es una apuesta: arreglas una cosa y estropeas otra sin darte cuenta. Con tres casos fijos, sabes si la versión nueva es mejor de verdad.
Check: Pregúntale si tiene alguna duda.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Tres casos tuyos
Say: Dame tres casos distintos de tu tarea. Uno normal, de los de cada semana. Uno raro, de los que te hacen dudar. Y uno al que le falte un dato importante. Para cada uno, dime dos o tres cosas que tienen que salir bien sí o sí. Por ejemplo: "el precio sale de mis tarifas", "termina proponiendo una clase de prueba", "si no sé el curso del alumno, lo pregunta".
Check: Espera sus tres casos con sus criterios.
Action: Crea .claude/skills/<principal>/pruebas/casos.md con los tres casos y sus criterios, con sus palabras y sin datos personales de clientes. Pídele permiso y guarda una copia de la receta actual en pruebas/version-1.md.
Verify: Comprueba que hay tres casos, cada uno con al menos dos criterios, y que version-1.md es igual que el SKILL.md actual.
Action: Usa marcar_progreso con paso 2.

Paso 3 — La versión de hoy, a prueba
Say: Paso los tres casos por tu skill tal como está. Los hago con un ayudante que no conoce esta conversación, para que solo use la receta y sus archivos.
Action: Haz cada caso con un ayudante que solo tenga la carpeta de la skill y el caso. Enséñale al alumno los tres resultados, uno debajo de otro, y al lado de cada criterio si se cumple o no según tú.
Branch: Si no puedes lanzar ayudantes: hazlos tú, siguiendo solo la skill y sus archivos, y díselo con honestidad.
Say: Ahora tú eres el juez. ¿Qué falla, aunque sea pequeño? Un tono que no es el tuyo, un dato que falta, un final que no te gusta.
Check: Espera su juicio de cada resultado.
Action: Usa marcar_progreso con paso 3.

Paso 4 — La versión 2
Action: Con lo que ha dicho, cambia la receta o el archivo que toque. Apunta en pruebas/cambios.md, con la fecha de hoy, cada cambio en una línea: qué ha cambiado y por qué (con sus palabras).
Say: Cambiada. Ahora repito los mismos tres casos con la versión 2.
Action: Repite los tres casos igual que en el paso 3. Enséñale, caso por caso, el resultado de antes y el de ahora, uno debajo de otro.
Check: Pregúntale, caso por caso, cuál es mejor.
Branch: Si en algún caso la versión 1 era mejor: busca qué cambio lo ha estropeado, propónle deshacer solo ese (version-1.md tiene la receta de antes) y vuelve a probar ese caso.
Verify: Comprueba que cambios.md tiene la fecha y los cambios, y que en los tres casos la versión 2 cumple sus criterios o él ha decidido que le vale así.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Lo que te llevas
Say: Cuarta lección hecha. Tu skill principal está en la versión 2, con tres pruebas guardadas que puedes repetir cada vez que la cambies.
Say: Y una costumbre para siempre: cada vez que una skill te dé algo que no te gusta, dime "apúntalo en la skill". Así la corrección se queda para la próxima, y cuando cambies algo gordo, repites las tres pruebas.
Say: La última lección saca tus skills de esta carpeta: las llevas a todas tus carpetas y una a tu cuenta de Claude, para usarla en la conversación normal y en el móvil. Si quieres seguir, dime "sigue"; si no, otro día "continúa mi curso".
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
