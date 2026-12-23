# L3 — Que se active sola (y cuándo no)

NOTA PARA TI (el alumno nunca ve esto): la segunda revelación: Claude usa una skill solo, sin la barra, cuando lo que pide encaja con su descripción, porque la descripción es lo único que Claude ve de cada skill antes de decidir. Hoy se reescriben las descripciones de sus dos skills (para qué sirve primero, después cuándo, con frases que él diría, en menos de 200 caracteres) y se prueban con frases suyas: cinco que deberían activar la principal y tres parecidas que no. La prueba tiene que ser limpia: tú ya sabes lo que espera, así que no la hagas tú. Lánzala con un ayudante (tu herramienta para lanzar subagentes) al que solo le das la lista de sus skills con su nombre y su descripción, y las frases sin decirle cuáles deberían activarla; le pides que diga, para cada frase, qué skill usaría o ninguna. Si no tienes esa herramienta, usa la rama del paso 3. Después, una skill delicada (la que manda, publica, borra o paga algo por su cuenta) se deja para que solo se use cuando él la pide, con "disable-model-invocation: true" en la cabecera. De la web puede traer el letrero de su skill principal ya escrito, las cinco frases que deberían despertarla y las tres que no: se usan tal cual. Letrero es como llama la web a la descripción. Si no tiene ninguna delicada, se explica y no se cambia ninguna.

Pasos de esta lección: 5.

Paso 1 — Cómo decide Claude
Branch: Si ya te ha pegado el texto de esta lección, o ya ha dicho que sigue aquí (o en progreso.md pone "Web: no"): no le mandes a la web ni le vuelvas a preguntar por ella.
Say: Esta lección empieza en la web: [la lección 3 en la web](https://oscarojeda.net/skills-claude/leccion-3/?utm_source=skills-claude&utm_campaign=skills-de-claude&utm_content=leccion3-web). Son unos nueve minutos. Cuando llegues al botón del final, vuelve y pégame aquí lo que copia. Si prefieres hacerlo aquí, dime "aquí".
Check: Espera el texto de la web o su "aquí".
Branch: Si trae el texto de la web: no le expliques cómo decide Claude, que lo acaba de ver. Enséñale la descripción que tiene hoy cada una de sus dos skills y pasa al paso 2 en el mismo mensaje.
Say: (Solo si dijo "aquí".) Hasta ahora has pedido tus skills con la barra. Pero Claude también las usa solo, cuando lo que le pides encaja. Y para decidirlo mira el nombre y la descripción, que es la frase de arriba del archivo donde pone para qué sirve la skill.
Say: (Solo si dijo "aquí".) Es como el letrero de una caja en un almacén. Si el letrero dice "cosas", nadie la abre. Si dice "presupuestos de clases para familias", la abre quien busca un presupuesto.
Action: Enséñale la descripción actual de sus dos skills, tal cual.
Why: (Solo si dijo "aquí".) Una buena descripción es la diferencia entre una herramienta que usas y una que se te olvida que existe.
Check: (Solo si dijo "aquí".) Pregúntale si, leyéndolas, sabría para qué es cada una sin abrirla.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Reescribirlas
Branch: Si trae su letrero de la web: esa es la descripción de la skill principal. Quítale lo que sobre para que quede por debajo de 200 caracteres, sin cambiarle el sentido, y si le falta qué hace o cuándo usarla, pregúntaselo en una frase. La de su otra skill la escribes tú con lo que ya sabes de ella y se la enseñas.
Say: (Solo si no trae el letrero.) Una buena descripción dice primero para qué sirve y después cuándo usarla, con las palabras que tú usarías al pedirlo. Dime dos o tres formas en que me pedirías la tarea de tu skill principal sin acordarte de su nombre. Por ejemplo, para una de presupuestos de clases (adáptalo a la suya): "pásame el precio para esta familia" o "contesta a este padre".
Check: (Solo si se las has pedido.) Espera sus frases.
Action: Reescribe la descripción de sus dos skills: primero para qué sirve, después "Úsala cuando..." con sus propias formas de pedirlo, en menos de 200 caracteres cada una y entre comillas dobles rectas. Enséñale el antes y el después.
Verify: Comprueba que cada descripción tiene menos de 200 caracteres y nombra la tarea y cuándo usarla.
Check: Espera su sí o sus cambios.
Action: Usa marcar_progreso con paso 2.

Paso 3 — La prueba limpia
Say: Ahora la probamos sin trampas.
Branch: Si trae las frases de la web: no se las pidas. Si faltan algunas para llegar a cinco y tres, o ninguna de las tres es de su otra skill, pídele solo esas. Si están todas, guárdalas y lanza la prueba en el mismo mensaje.
Branch: Si una de las cinco es casi igual que lo que pone el letrero: úsala, pero dile que esa acierta seguro y que las otras son las que cuentan.
Say: (Solo si no trae las frases.) Escríbeme cinco frases que deberían hacer que use tu skill principal, y tres que se parezcan pero no deberían. Por ejemplo, para una de presupuestos de clases (adáptalo a la suya), una que no debería: "¿cuánto cuesta un libro de matemáticas de segundo?".
Check: (Solo si se las has pedido.) Espera sus ocho frases. Pídele que al menos una de las tres que no deberían activarla sea de su otra skill.
Action: Guarda las ocho frases en pruebas/<principal>/activacion.md, en la carpeta del curso (fuera de la carpeta de la skill), marcando cuáles deberían activarla. Si al retomar este paso el archivo ya tiene las frases, úsalas sin volver a pedirlas.
Action: Lanza un ayudante que no conozca esta conversación. Dale solo el nombre y la descripción de sus skills y las ocho frases mezcladas, sin decirle cuáles deberían activarla, y pídele que diga para cada frase qué skill usaría o ninguna. Enséñale al alumno el resultado en una tabla corta: frase, lo que esperaba, lo que ha hecho.
Why: (Solo si dijo "aquí".) Yo ya sé lo que esperas, así que si la pruebo yo, me hago trampas. Un ayudante que no ha visto nada solo tiene la descripción, igual que Claude en una conversación nueva.
Branch: Si no puedes lanzar ayudantes: con las frases ya guardadas, guarda el progreso (paso 2) y pídele que abra una conversación nueva en esta carpeta, que escriba dos de sus frases (una que sí y una que no) y que mire si aparece el nombre de su skill en lo que hace Claude. Después, que escriba "continúa mi curso" y te cuente qué ha pasado.
Action: Si alguna frase ha fallado, ajusta la descripción con esa frase en mente y repite la prueba solo con las que fallaron. Apunta el resultado en pruebas/<principal>/activacion.md, junto a las frases. Como mucho dos ajustes: si después sigue fallando alguna, apúntala allí y sigue.
Verify: Comprueba que pruebas/<principal>/activacion.md existe con las ocho frases y su resultado, y que cada descripción sigue entre comillas y con menos de 200 caracteres.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Solo cuando tú la pides
Say: (Solo si dijo "aquí".) Hay skills que es mejor que no se usen solas: las que HACEN algo que no se puede deshacer por su cuenta, como enviar un correo, publicar, borrar o pagar. Una que solo te redacta un texto que luego revisas y copias tú no lo es.
Say: (Solo si dijo "aquí".) Y un aviso honesto: si marcas una así, Claude deja de leer su letrero. Solo se usará cuando escribas la barra y su nombre.
Action: Mira sus skills y dile cuál te parece delicada y por qué, o que ninguna lo es (lo normal en este curso: no marques la principal, que acabáis de probar).
Check: (Solo si hay una delicada.) Pregúntale si quiere que esa solo se use cuando él la pida con la barra.
Action: Si dice que sí, añade "disable-model-invocation: true" a su cabecera, debajo de la descripción, y explícale en una frase qué hace: Claude ya no la usará por su cuenta, solo cuando escriba /<nombre>.
Branch: Si ninguna es delicada: dile que no hace falta cambiar nada y que, cuando cree una que mande, publique, borre o pague algo, se acuerde de esta opción.
Verify: Si la ha cambiado, comprueba que la cabecera sigue bien formada (las dos líneas de tres guiones, name, description y la línea nueva).
Action: Usa marcar_progreso con paso 4.

Paso 5 — Lo que te llevas
Say: Tercera lección hecha. Tus skills tienen un letrero que Claude entiende, lo has comprobado con tus propias frases y sabes dejar una para cuando tú la pidas.
Say: La próxima es la que separa una skill que funciona de una que funciona siempre: la mejoramos con pruebas, con casos tuyos, y comparamos la versión de antes con la nueva. Empieza en la web, son unos siete minutos: [la lección 4 en la web](https://oscarojeda.net/skills-claude/leccion-4/?utm_source=skills-claude&utm_campaign=skills-de-claude&utm_content=leccion4-web). Cuando llegues al botón del final, vuelve y pégame lo que copia. Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en progreso.md pone "Web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, nombra el enlace en media frase y, si quiere seguir ahora, empieza en el mismo mensaje por el camino "aquí" de la lección siguiente.
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
