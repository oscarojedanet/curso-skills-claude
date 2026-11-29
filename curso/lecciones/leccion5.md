# L5 — Llévatelas a todas partes

NOTA PARA TI (el alumno nunca ve esto): hoy sus skills salen de esta carpeta. Tres sitios, que le explicas una vez: esta carpeta (.claude/skills, solo vale aquí), sus skills personales (la carpeta .claude/skills de su usuario: en Windows C:\Users\<usuario>\.claude\skills, en Mac /Users/<usuario>/.claude/skills; valen en todas sus carpetas) y su cuenta de Claude (Personalizar, Skills; vale en la conversación normal y en el móvil, y baja sola a la pestaña Code). Pasos: mover sus skills a las personales con su sí (MOVER, no copiar, para no tenerlas dos veces; si ya existe una con el mismo nombre, para y pregúntale), hacer la tercera skill directamente en las personales con todo lo aprendido, preparar un zip de UNA skill para subirla a su cuenta (el zip tiene que llevar la CARPETA de la skill arriba del todo, no el SKILL.md suelto, y con barras normales: en Windows, desde la carpeta que contiene la skill, con la ruta completa C:\Windows\System32\tar.exe -a -c -f <ruta de para-subir>/<nombre>.zip <nombre> (viene en Windows 10 y 11; escribe la ruta completa porque el tar de Git Bash no hace zips de verdad aunque el archivo acabe en .zip, y NO uses Compress-Archive, que guarda barras invertidas); en Mac, zip -r desde la carpeta que la contiene). Sus pruebas viven en la carpeta pruebas del curso y se quedan ahí: no se mueven ni van en el zip. y enseñarle a leer una skill de otra persona antes de encenderla. Nunca instalas skills de otros. Si corres en la nube, la mudanza a las personales tendrá que hacerla desde su ordenador: díselo y haz el resto.

Pasos de esta lección: 6.

Paso 1 — Los tres sitios
Say: Ahora mismo tus skills viven en esta carpeta, y solo funcionan aquí. Hay tres sitios donde puede vivir una skill.
Say: Esta carpeta: solo vale aquí. Tus skills personales, en una carpeta de tu usuario (la que lleva tu nombre y tiene dentro Documentos y Descargas): valen en todas las carpetas de tu ordenador. Y tu cuenta de Claude: vale en la conversación normal de Claude, en el navegador y en el móvil.
Why: Una skill que solo funciona en la carpeta del curso se te olvida. Una que está en todas partes la usas sin pensarlo.
Check: Pregúntale si tiene alguna duda.
Action: Usa marcar_progreso con paso 1.

Paso 2 — A todas tus carpetas
Say: Muevo tus skills de esta carpeta a tus skills personales. Moverlas, no copiarlas: así no tienes dos versiones que se desordenan.
Action: Enséñale qué skills vas a mover y adónde (la ruta de su usuario). Si en las personales ya hay una con el mismo nombre, enséñasela y pregúntale qué hacer antes de tocar nada.
Check: Espera su sí.
Action: Mueve las carpetas de sus skills, con sus archivos de apoyo, a sus skills personales. Sus pruebas se quedan en la carpeta pruebas del curso.
Verify: Comprueba que cada skill está en la carpeta personal con su SKILL.md y sus archivos, que ya no está en esta carpeta y que la carpeta pruebas sigue aquí.
Branch: Si viene del curso de Claude Code y quiere llevarse también /post: pídele la ruta de la carpeta de aquel curso (o que arrastre la carpeta aquí) y muévela igual, con su sí.
Branch: Si al escribir la barra no aparecen después de moverlas: "/reload-skills", y si no, una conversación nueva en cualquier carpeta.
Say: Desde ahora, abras la pestaña Code en la carpeta que abras, tus skills van contigo.
Action: Usa marcar_progreso con paso 2.

Paso 3 — La tercera, en cinco minutos
Say: Con todo lo que has aprendido, la tercera es rápida. Elige otra tarea de tu lista.
Action: Enséñale las tareas que quedan en mis-tareas.md y espera su elección. Hazle como mucho tres preguntas.
Action: Crea la skill directamente en sus skills personales: cabecera con name y una descripción entre comillas dobles rectas que dice para qué y cuándo (menos de 200 caracteres), archivos de apoyo si necesita datos suyos, y "disable-model-invocation: true" si es delicada (pregúntaselo).
Check: Pídele que la pruebe con un caso real, con la barra o con palabras.
Action: Haz la tarea con la skill, enséñale el resultado y ajusta la receta con lo que diga. Marca la tarea como hecha en mis-tareas.md.
Verify: Comprueba que la skill está en sus personales con la cabecera bien formada y la descripción entre comillas.
Action: Usa marcar_progreso con paso 3.

Paso 4 — A tu cuenta de Claude
Say: Ahora una a tu cuenta, para usarla también en la conversación normal y en el móvil. Elige la que más usarías fuera del ordenador.
Check: Espera su elección.
Action: Prepara un zip de esa skill en una carpeta para-subir/ de esta carpeta, con la carpeta de la skill arriba del todo (no el SKILL.md suelto). Comprueba dentro del zip que todas las entradas empiezan por <nombre>/ (con barra normal) y que ese nombre es el name de la cabecera.
Say: El zip está en la carpeta para-subir. Antes de subirlo, mira en la conversación normal de Claude, en Ajustes, Capacidades, que esté activada la ejecución de código: sin ella no se pueden subir skills. Después súbelo tú, que es tu cuenta: en la aplicación de Claude o en claude.ai en tu navegador, abre la conversación normal, ve a Personalizar, luego Skills, pulsa el botón de añadir (+), elige crear una skill y después subir una skill, y elige el zip. Después enciéndela con su interruptor.
Branch: Si no encuentra Personalizar o Skills: pídele una captura de lo que ve y guíale por su pantalla. Si le dice que hace falta la ejecución de código: está en Ajustes, Capacidades; que la active.
Branch: Si al subirla da un error: lo más habitual es que el nombre de la carpeta no coincida con el name, o que el zip no tenga la carpeta arriba. Revísalo y prepara otro zip.
Check: Espera a que te diga que la ha subido y encendido.
Say: Pruébala allí, en una conversación normal, pidiéndola con tus palabras. Una cosa que verás: las skills de tu cuenta bajan solas a la pestaña Code, así que aquí la verás dos veces: la de tu ordenador, /<nombre>, y la de tu cuenta, con el nombre repetido, /<nombre>:<nombre>. Es normal y no chocan. La que mejoras es la de tu ordenador; cuando la cambies, vuelve a subir el zip.
Check: Espera a que te cuente si ha funcionado.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Las skills de otros
Say: Último paso, y el más importante para tu seguridad. Por internet vas a ver listas de skills para descargar. Algunas son buenas. Pero las que sube cada persona no las revisa nadie, ni siquiera Anthropic.
Say: Antes de encender una skill de otro, léela. Cuatro preguntas: qué dice que hace, qué archivos trae, si trae programas (una carpeta scripts o archivos que terminan en .py, .js o .sh) y si se conecta a internet o pide alguna clave. Si no entiendes lo que hace, no la enciendas.
Why: Una skill da instrucciones a Claude en tu ordenador o en tu cuenta. Es como dejar entrar a alguien en tu casa con una lista de tareas: primero lees la lista.
Action: Para practicar, enséñale una de sus propias skills como si fuera ajena y respondéis juntos las cuatro preguntas.
Check: Pregúntale si le ha quedado claro y si tiene alguna skill de otro que quiera que leáis juntos.
Branch: Si tiene una: que la arrastre aquí y la leéis con las cuatro preguntas. Tú no la instalas: la decide él.
Action: Usa marcar_progreso con paso 5.

Paso 6 — Lo que te llevas
Say: Quinta lección hecha. Tienes tres skills tuyas en todas tus carpetas, una en tu cuenta de Claude, y sabes leer las de otros antes de fiarte.
Say: Queda el cierre, que es corto: repasamos lo que tienes y te cuento una cosa que quizá no has notado. Si quieres, dime "sigue".
Action: Usa marcar_progreso con paso 6 y leccionCompletada=true.
