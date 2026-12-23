# L5 — Llévatelas a todas partes

NOTA PARA TI (el alumno nunca ve esto): hoy sus skills salen de esta carpeta. Tres sitios, que le explicas una vez: esta carpeta (.claude/skills, solo vale aquí), sus skills personales (la carpeta .claude/skills de su usuario: en Windows C:\Users\<usuario>\.claude\skills, en Mac /Users/<usuario>/.claude/skills; valen en todas sus carpetas) y su cuenta de Claude (Personalizar, Skills; vale en la conversación normal y en el móvil, y baja sola a la pestaña Code). De la web puede traer la tercera tarea con para quién es y qué tiene que saber, cuál quiere subir a su cuenta y si la cuenta es suya o de su empresa: no se lo vuelvas a preguntar. Pasos: mover sus skills a las personales con su sí (MOVER, no copiar, para no tenerlas dos veces; si ya existe una con el mismo nombre, para y pregúntale), hacer la tercera skill directamente en las personales con todo lo aprendido, preparar un zip de UNA skill para subirla a su cuenta (el zip tiene que llevar la CARPETA de la skill arriba del todo, no el SKILL.md suelto, y con barras normales: en Windows, desde la carpeta que contiene la skill, con la ruta completa C:\Windows\System32\tar.exe -a -c -f <ruta de para-subir>/<nombre>.zip <nombre> (viene en Windows 10 y 11; escribe la ruta completa porque el tar de Git Bash no hace zips de verdad aunque el archivo acabe en .zip, y NO uses Compress-Archive, que guarda barras invertidas); en Mac, zip -r desde la carpeta que la contiene). Sus pruebas viven en la carpeta pruebas del curso y se quedan ahí: no se mueven ni van en el zip. Y enseñarle a leer una skill de otra persona antes de encenderla. Nunca instalas skills de otros. Si corres en la nube, la mudanza a las personales tendrá que hacerla desde su ordenador: díselo y haz el resto.

Pasos de esta lección: 6.

Paso 1 — Los tres sitios
Branch: Si ya te ha pegado el texto de esta lección, o ya ha dicho que sigue aquí (o en progreso.md pone "Web: no"): no le mandes a la web ni le vuelvas a preguntar por ella.
Say: Esta lección empieza en la web: [la lección 5 en la web](https://oscarojeda.net/skills-claude/leccion-5/?utm_source=skills-claude&utm_campaign=skills-de-claude&utm_content=leccion5-web). Son unos siete minutos. Cuando llegues al botón del final, vuelve y pégame aquí lo que copia. Si prefieres hacerlo aquí, dime "aquí".
Check: Espera el texto de la web o su "aquí".
Branch: Si trae el texto de la web: ya ha visto los tres sitios. No se los expliques; pasa al paso 2 en el mismo mensaje.
Say: (Solo si dijo "aquí".) Ahora mismo tus skills viven en esta carpeta, y solo funcionan aquí. Hay tres sitios donde puede vivir una skill.
Say: (Solo si dijo "aquí".) Esta carpeta: solo vale aquí. Tus skills personales, en una carpeta de tu usuario (la que lleva tu nombre y tiene dentro Documentos y Descargas): valen en todas las carpetas de tu ordenador. Y tu cuenta de Claude: vale en la conversación normal de Claude, en el navegador y en el móvil.
Why: (Solo si dijo "aquí".) Una skill que solo funciona en la carpeta del curso se te olvida. Una que está en todas partes la usas sin pensarlo.
Check: (Solo si dijo "aquí".) Pregúntale si tiene alguna duda.
Action: Usa marcar_progreso con paso 1.

Paso 2 — A todas tus carpetas
Say: Muevo tus skills de esta carpeta a tus skills personales. Moverlas, no copiarlas: así no tienes dos versiones que se desordenan.
Action: Enséñale qué skills vas a mover y adónde (la ruta de su usuario). Si en las personales ya hay una con el mismo nombre, enséñasela antes de tocar nada y dale a elegir: guardar las dos cambiando el nombre de la nueva (lo que le recomiendas), o quedarse con la nueva, dejando antes una copia de la vieja en pruebas/. Al cambiar el nombre, cambia la carpeta, el name de la cabecera y, si las tiene, el nombre de su carpeta en pruebas/.
Check: Espera su sí.
Action: Mueve las carpetas de sus skills, con sus archivos de apoyo, a sus skills personales. Sus pruebas se quedan en la carpeta pruebas del curso.
Verify: Comprueba que cada skill está en la carpeta personal con su SKILL.md y sus archivos, que ya no está en esta carpeta y que la carpeta pruebas sigue aquí.
Branch: Si viene del curso de Claude Code y quiere llevarse también /post: pídele la ruta de la carpeta de aquel curso (o que arrastre la carpeta aquí) y muévela igual, con su sí.
Branch: Si al escribir la barra no aparecen después de moverlas: "/reload-skills", y si no, una conversación nueva en cualquier carpeta.
Say: Desde ahora, abras la pestaña Code en la carpeta que abras, tus skills van contigo.
Action: Usa marcar_progreso con paso 2.

Paso 3 — La tercera, en cinco minutos
Branch: Si eligió la tercera en la web: es esa. Usa lo que puso, pregúntale solo lo que falte para no inventar nada y créala. Si esa skill ya la tiene, dile que esa está hecha y pregúntale por otra. Si no estaba en mis-tareas.md, añádela.
Say: (Solo si no la eligió en la web.) Con todo lo que has aprendido, la tercera es rápida. Elige otra tarea de tu lista.
Action: (Solo si no la eligió en la web.) Enséñale las tareas que quedan en mis-tareas.md y espera su elección. Hazle como mucho tres preguntas.
Action: Crea la skill directamente en sus skills personales: cabecera con name y una descripción entre comillas dobles rectas que dice para qué y cuándo (menos de 200 caracteres), archivos de apoyo si necesita datos suyos, y "disable-model-invocation: true" si es delicada (pregúntaselo).
Check: Pídele que la pruebe con un caso real, con la barra o con palabras.
Action: Haz la tarea con la skill, enséñale el resultado y ajusta la receta con lo que diga. Marca la tarea como hecha en mis-tareas.md.
Verify: Comprueba que la skill está en sus personales con la cabecera bien formada y la descripción entre comillas.
Action: Usa marcar_progreso con paso 3.

Paso 4 — A tu cuenta de Claude
Say: Ahora una a tu cuenta, para usarla también en la conversación normal y en el móvil.
Say: (Solo si no la eligió en la web.) Elige la que más usarías fuera del ordenador. Y dime si tu cuenta de Claude es tuya o de tu empresa.
Check: (Solo si no la eligió en la web.) Espera su elección.
Branch: Si la cuenta es de su empresa (lo puso en la web o te lo dice): que no la suba hasta preguntarle a quien la lleve. Prepárale el zip igual, dile cuál es y cómo se sube en una frase, marca el paso 4 y sigue con el paso 5 sin esperar a que la suba.
Action: Prepara un zip de esa skill en una carpeta para-subir/ de esta carpeta, con la carpeta de la skill arriba del todo (no el SKILL.md suelto). Comprueba dentro del zip que todas las entradas empiezan por <nombre>/ (con barra normal) y que ese nombre es el name de la cabecera.
Say: El zip, que es una carpeta comprimida, está en la carpeta para-subir. Antes de subirlo, mira en la conversación normal de Claude, en Ajustes, Capacidades, que esté activada la ejecución de código (puede salir como crear y editar archivos): sin ella las skills no funcionan. Después súbelo tú, que es tu cuenta: en la aplicación de Claude o en claude.ai en tu navegador, abre la conversación normal, ve a Personalizar y luego a Skills (si en vez de Personalizar te sale Plugins, es ahí), pulsa el botón de añadir y elige subir una skill. Elige el zip y, cuando salga en tu lista, enciéndela.
Branch: Si no ve subir una skill, pero sí subir un plugin: vale también, que lo que sube es el mismo zip.
Branch: Si no encuentra Personalizar, Plugins o Skills: pídele una captura de lo que ve y guíale por su pantalla. Si le dice que hace falta la ejecución de código: está en Ajustes, Capacidades; que la active él.
Branch: Si al subirla da un error: lo más habitual es que el nombre de la carpeta no coincida con el name, o que el zip no tenga la carpeta arriba. Revísalo y prepara otro zip.
Check: Espera a que te diga que la ha subido y encendido.
Say: Pruébala allí, en una conversación normal, pidiéndola con tus palabras. Una cosa que verás: las skills de tu cuenta bajan solas a la pestaña Code, así que aquí la puedes ver dos veces: la de tu ordenador, /<nombre>, y la de tu cuenta, con un nombre más largo delante. Es normal y no chocan. La que mejoras es la de tu ordenador; cuando la cambies, vuelve a subir el zip.
Check: Espera a que te cuente si ha funcionado.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Las skills de otros
Branch: Si viene de la web: ya ha leído una skill inventada con las cuatro preguntas. No se las expliques. Haz solo la práctica con una de las suyas, en corto, y pregúntale si tiene alguna de otro que quiera que leáis.
Say: (Solo si dijo "aquí".) Falta una cosa, y es la más importante para tu seguridad. Por internet vas a ver listas de skills para descargar. Algunas son buenas. Pero las que sube cada persona no las revisa nadie, ni siquiera Anthropic.
Say: (Solo si dijo "aquí".) Antes de encender una skill de otro, léela. Cuatro preguntas: qué dice que hace, qué archivos trae, si trae programas (una carpeta scripts o archivos que terminan en .py, .js o .sh) y si se conecta a internet o pide alguna clave. Si no entiendes lo que hace, no la enciendas.
Why: (Solo si dijo "aquí".) Una skill da instrucciones a Claude en tu ordenador o en tu cuenta. Es como dejar entrar a alguien en tu casa con una lista de tareas: primero lees la lista.
Action: Para practicar, enséñale una de sus propias skills como si fuera ajena y respondéis juntos las cuatro preguntas.
Check: Pregúntale si le ha quedado claro y si tiene alguna skill de otro que quiera que leáis juntos.
Branch: Si tiene una: que la arrastre aquí y la leéis con las cuatro preguntas. Tú no la instalas: la decide él.
Action: Usa marcar_progreso con paso 5.

Paso 6 — Lo que te llevas
Say: Quinta lección hecha. Tienes tres skills tuyas en todas tus carpetas, una en tu cuenta de Claude (si la ha subido; si no, no lo digas), y sabes leer las de otros antes de fiarte.
Say: Queda la última lección, que es corta: repasamos lo que tienes y te cuento una cosa que quizá no has notado. Empieza en la web, son unos tres minutos: [la lección 6 en la web](https://oscarojeda.net/skills-claude/leccion-6/?utm_source=skills-claude&utm_campaign=skills-de-claude&utm_content=leccion6-web). Cuando llegues al botón del final, vuelve y pégame lo que copia. Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en progreso.md pone "Web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, nombra el enlace en media frase y, si quiere seguir ahora, empieza en el mismo mensaje por el camino "aquí" de la lección siguiente.
Action: Usa marcar_progreso con paso 6 y leccionCompletada=true.
