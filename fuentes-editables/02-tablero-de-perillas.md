---
id: "m02"
tipo: "modulo"
numero: 2
titulo: "El tablero de perillas: cómo entrena una IA"
slug: "02-tablero-de-perillas"
actividad: "m2-error-y-juego-limpio"
---

## 1. Ficha catalográfica
|**Campo**|**Detalle**|
|---|---|
|**Autor**|José Gamaliel Rivera Ibarra|
|**Autoría**|Investigador independiente · [gamarivera.dev](https://gamarivera.dev)|
|**Versión y fecha**|v1.0.0 — Diciembre de 2026|
|**Público objetivo**|Niñas, niños y jóvenes de 9 a 16 años (Ruta Exploración: 9–12 años / Ruta Laboratorio: 13–16 años). También útil para personas adultas sin formación técnica que quieran entender la IA.|
|**Duración estimada**|45 a 50 minutos (en aula, taller o casa; sin requerir computadora)|
|**Objetivo de aprendizaje**|Explicar cómo un Modelo de Lenguaje aprende patrones mediante ensayo, error y retroalimentación humana en tres etapas, comprendiendo que sus respuestas dependen directamente de los datos con los que practicó.|
|**Palabras clave**|Entrenamiento de IA, Parámetros, Pre-entrenamiento, Ajuste fino, Alineación, Sesgo de datos, Modelos de lenguaje, REA.|
|**Licencia abierta**|Creative Commons Atribución-CompartirIgual 4.0 Internacional (**CC BY-SA 4.0**). Se permite copiar, adaptar y compartir citando la autoría y manteniendo la misma licencia.|
|**Identificador y fuente**|**DOI:** `10.5281/zenodo.XXXXXXX` (pendiente de reservar) · **Fuente editable:** [github.com/GamaRiverib/rea-bajo-el-cofre-de-la-ia](https://github.com/GamaRiverib/rea-bajo-el-cofre-de-la-ia)|

> **Cita sugerida:** Rivera Ibarra, J. G. (2026). _El tablero de perillas: cómo entrena una IA_ (v1.0.0). Serie _Bajo el cofre de la IA_, Módulo 2. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX · Licencia CC BY-SA 4.0.
> 
>   

## 2. Situación disparadora

En el Módulo 1 imaginamos que un Modelo de Lenguaje Grande (**LLM**) es como una persona encerrada en un cuarto sin ventanas que recibe un papel por debajo de la puerta y devuelve otro papel con una respuesta.

  

Pero si te detienes a pensarlo un segundo, surge una duda gigante: **¿cómo aprendió tanto antes de entrar a ese cuarto?**

  

Cuando le escribes a una **aplicación de chat con IA** sobre dinosaurios, sobre cómo se forma un arcoíris o sobre las reglas del voleibol, el **LLM** (la persona del cuarto cerrado) casi siempre responde al instante. A primera vista parece que alguien guardó una copia de todos los libros de la biblioteca y de Wikipedia en una carpeta secreta dentro de su memoria para que busque las respuestas.

  

Sin embargo, si abrieras el archivo de una IA moderna, **no encontrarías los libros guardados como archivos ni una carpeta de Wikipedia**. Solo verías una lista gigantesca de números.

  

**La pregunta de este módulo:** Si la IA no guarda libros copiados por dentro, ¿cómo "estudia" para aprender a escribir, explicar temas y conversar de manera útil y segura?

  

## 3. La idea en claro

Nadie nace sabiendo andar en bicicleta ni encestar desde media cancha. Se aprende intentando, fallando, midiendo qué tan lejos quedaste y corrigiendo el movimiento poco a poco. **Entrenar una IA funciona con esa misma lógica**, solo que repetida miles de millones de veces en computadoras muy potentes antes de que tú puedas usarla.

  

### La analogía central: el tablero gigante de perillas

Imagina que, al nacer, un LLM no sabe absolutamente nada. Por dentro es como una **mesa de sonido gigante con miles de millones de perillas de volumen**, y al principio todas están giradas al azar.

  

Si en ese momento le pasas un papel con la frase _"El portero atajó el..."_, como sus perillas están totalmente revueltas, te devolverá un disparate como _"zanahoria"_.

  

**Entrenar al modelo** consiste en ir girando poquito a poquito esas miles de millones de perillas tras cada intento fallido, hasta que, al ver una frase, las perillas combinadas casi siempre apunten a una respuesta con sentido.

  

### Las 3 etapas de entrenamiento (como formar a un atleta)

Un asistente de IA no queda listo en un solo paso. Pasa por **tres fases**, muy parecidas a cómo se prepara una deportista para competir:

  

#### Etapa 1: El gimnasio masivo — Jugar millones de veces a "adivina la palabra"

- **Qué pasa aquí:** Al modelo se le muestran cantidades enormes de texto (libros, enciclopedias, artículos, páginas web y código) y se le pone a jugar **un solo juego una y otra vez**: se tapa la última palabra de una frase y tiene que adivinar cuál sigue.
    
- **Cómo aprende del error:**
    
    1. Lee: _"El astronauta caminó sobre la superficie de la..."_
        
    2. Con sus perillas actuales adivina: _"bicicleta"_.
        
    3. El sistema destapa la palabra real (_"Luna"_) y mide qué tan grande fue el error.
        
    4. Se giran ligeramente las perillas culpables del fallo para que, la próxima vez que vea pistas parecidas, _"Luna"_ tenga más fuerza y _"bicicleta"_ menos.
        
- **Por qué funciona tan bien:** Al repetir este juego miles de millones de veces, el modelo se ve obligado a descubrir cómo se arma una oración, qué temas se conectan entre sí, datos de historia y geografía, y hasta pasos lógicos.
    
- **El límite de esta etapa:** Al terminar, el modelo sabe muchísimo sobre el lenguaje, pero **todavía no sabe ser un buen asistente**. Es como un atleta que ya tiene mucha fuerza y condición física, pero aún no conoce las reglas del partido. Si le preguntas _"¿Cuál es la capital de Sonora?"_, podría responder _"¿Cuál es la capital de Jalisco? ¿Cuál es la capital de Puebla?"_, porque cree que está completando una lista de preguntas de examen.
    

#### Etapa 2: Aprender las reglas del juego — Ejemplos de entrenadores humanos

- **Qué pasa aquí:** Ahora entran entrenadores humanos. En lugar de darle texto suelto de internet, le muestran miles de ejemplos claros y bien hechos con el formato **Pregunta → Respuesta útil, ordenada y clara**.
    
- **El cambio:** Igual que un entrenador enseña a jugar en equipo, esta etapa le enseña al modelo a seguir instrucciones, explicar paso a paso, resumir un texto o reconocer cuando algo no tiene sentido.
    

#### Etapa 3: Aprender "juego limpio" — Puntos por ayudar bien y sin causar daño

- **Qué pasa aquí:** Incluso tras la Etapa 2, el modelo puede dar respuestas confusas, aburridas, groseras o peligrosas (por ejemplo, dar consejos que pongan en riesgo a alguien). Entonces se le pide generar varias respuestas distintas para una misma pregunta, y evaluadores califican cuál es mejor: **más clara, más honesta y más segura**.
    
- **El cambio:** Como en un videojuego donde ganas puntos por jugadas inteligentes y pierdes puntos si haces trampa, el modelo ajusta sus perillas por última vez para preferir siempre las respuestas de mayor puntuación.
    

Una vez terminadas las tres etapas, **las perillas quedan bloqueadas (congeladas)**. El modelo ya terminó la escuela y está listo para entrar al cuarto cerrado y responder tus preguntas.

  

### Diagrama maestro: el viaje del entrenamiento

```
  INICIO (Modelo en blanco)
  [ Perillas giradas al azar ] --> Si preguntas algo, dice disparates.
               |
               v
  +-------------------------------------------------------------------+
  | ETAPA 1: PRE-ENTRENAMIENTO ("Adivina la palabra")                 |
  | Millones de textos --> Adivina --> Mide el error --> Ajusta       |
  | Resultado: Sabe mucho del idioma, pero aún no sabe conversar.     |
  +-------------------------------------------------------------------+
               |
               v
  +-------------------------------------------------------------------+
  | ETAPA 2: ENTRENAMIENTO CON EJEMPLOS ("Aprender a ser asistente")  |
  | Humanos le muestran miles de pares: [Pregunta -> Buena respuesta] |
  | Resultado: Ya sigue instrucciones y explica con orden.            |
  +-------------------------------------------------------------------+
               |
               v
  +-------------------------------------------------------------------+
  | ETAPA 3: JUEGO LIMPIO ("Ganar puntos por ser útil y seguro")      |
  | Compara varias respuestas --> Premia las claras, honestas y sanas |
  | Resultado: Asistente educado, claro y cuidadoso.                  |
  +-------------------------------------------------------------------+
               |
               v
  MODELO LISTO PARA USARSE
  [ Perillas congeladas ] --> Ya no cambia cuando le pasas tus preguntas.
```

## 4. Doble ruta de profundización

### Ruta Exploración (9 a 12 años)

**¿Cómo "recuerda" sin guardar copias? El secreto de los patrones**

  

Piensa en cómo reconoces a un perro cuando caminas por la calle. En tu cabeza **no** tienes guardada una fotografía de cada perro que has visto en tu vida para ir comparándolas una por una. Más bien, después de ver muchos perros distintos (chicos, grandes, peludos, manchados), tu cerebro aprendió las **pistas que se repiten** (hocico, orejas, cola, forma de moverse).

  

El tablero de perillas del LLM hace algo parecido con las palabras y las ideas: no guarda copias de los libros enteros, sino que **resume en la posición de sus perillas** las pistas que se repiten en todo lo que leyó.

  

|**Etapa del entrenamiento**|**Si la IA fuera un jugador de fútbol...**|**Qué logra al terminar**|
|---|---|---|
|**1. Adivina la palabra**|Corre, hace pesas y patea el balón miles de veces contra la pared.|Domina el idioma y conoce muchísimos temas.|
|**2. Ejemplos de entrenadores**|Aprende las reglas del partido, las posiciones y cómo dar pases.|Aprende a contestar preguntas y seguir instrucciones.|
|**3. Juego limpio**|Juega partidos de práctica donde el árbitro premia el buen juego y sanciona faltas.|Aprende a ser amable, claro y evitar respuestas dañinas.|

> **Regla importante:** Si le das de comer comida chatarra a un atleta todos los días, no rendirá bien. Si entrenas una IA con textos llenos de errores o mentiras, sus perillas aprenderán esos mismos errores.
> 
>   

### Ruta Laboratorio (13 a 16 años)

**Los nombres reales detrás de la analogía (sin enredos)**

  

En ciencia de la computación, cada pieza de la historia que acabas de leer tiene un nombre técnico preciso:

  

- **Parámetros (o pesos):** Es el nombre real de las "perillas". No son perillas físicas, sino miles de millones de números decimales que indican qué tan fuerte es la conexión entre distintas pistas del lenguaje. Cuando escuchas que un modelo tiene _"7 mil millones de parámetros"_, significa exactamente que tiene 7 mil millones de perillas ajustadas durante su entrenamiento.
    
- **Retropropagación (_backpropagation_):** Es el método matemático que descubre qué perillas girar tras un error. Imagina a un entrenador de básquetbol viendo la repetición en cámara lenta **hacia atrás** después de fallar una jugada: revisa primero el tiro, luego el último pase y luego cómo se movió el equipo al inicio, para corregir un poquito solo a quienes provocaron el fallo.
    
- **Modelo Base vs. Modelo Asistente:** Al terminar el **Pre-entrenamiento** (Etapa 1), lo que existe se llama _Modelo Base_: un completador de texto potentísimo que todavía **no sabe responder preguntas ni seguir instrucciones ordenadas**. Las Etapas 2 y 3 se conocen como **Ajuste Fino Supervisado (SFT)** y **Alineación** (muchas veces mediante _Aprendizaje por Refuerzo_, donde el sistema ajusta sus parámetros ganando puntos por respuestas claras y seguras, y perdiendo puntos por respuestas confusas o dañinas). Hoy estas etapas también usan ejemplos creados por otras IA, calificaciones hechas por otra IA siguiendo reglas escritas por personas, y —en los modelos "de razonamiento"— puntos por resolver problemas cuya respuesta se puede comprobar (como un ejercicio de matemáticas o un programa que pasa sus pruebas).
    
- **Sesgo de datos (_"si entra basura, sale basura"_):** La IA no tiene criterio moral propio; sus parámetros actúan como un **espejo de los textos humanos** con los que entrenó (reflejando lo que aparece mucho y lo que casi no aparece). Si el 90% de las historias sobre ingeniería en sus datos de entrenamiento solo mencionan hombres, o si casi todos los textos científicos están en inglés y hay muy pocos sobre culturas latinoamericanas, el modelo absorberá y repetirá esos desequilibrios. Por eso, curar y limpiar los datos es una de las tareas más difíciles e importantes al crear una IA.
    

## 5. Mito vs. Realidad

|**Mito frecuente**|**Realidad científica**|
|---|---|
|**"La IA guarda una copia de internet y de todos los libros dentro de su memoria."**|No guarda archivos ni copias de páginas web. Comprime lo que leyó en miles de millones de números (parámetros) que capturan relaciones entre palabras e ideas. Por eso puede combinar conceptos nuevos, pero también puede confundir o mezclar datos exactos. Eso sí: a veces **recuerda fragmentos casi palabra por palabra**, sobre todo de textos que vio muchísimas veces (como una canción que de tanto oírla te sabes de memoria).|
|**"Cada vez que le escribo un dato nuevo en una aplicación de chat con IA, el LLM aprende de inmediato y ya lo sabrá para siempre con todos los usuarios."**|Falso. Mientras platicas, las perillas del LLM están **congeladas**: no cambian con lo que escribes. El modelo solo ve lo que está en la conversación actual (su mesa de trabajo, como verás en el Módulo 3). Dos detalles importantes: algunas aplicaciones guardan **notas sobre ti** fuera del modelo (una "memoria" que le vuelven a pasar en conversaciones nuevas), y algunas empresas pueden usar tus conversaciones para entrenar **una versión futura** del modelo. Por eso conviene no escribir datos privados (Módulo 6).|

## 6. Actividad desconectada (Imprimible — Sin computadora)

### Reto en dos rondas: _"Del error al juego limpio"_

- **Modalidad:** Equipos de 3 a 5 personas (o en familia).
    
- **Duración:** 20 minutos (10 minutos para la Ronda 1 + 10 minutos para la Ronda 2).
    
- **Materiales mínimos:** Esta hoja impresa (o las frases copiadas en papel), un lápiz y 3 papelitos o tapas de botella (opcionales, para simular las "perillas").
    

#### Ronda 1 (10 min): Simula la Etapa 1 — _"Ajusta las perillas con el error"_

**Cómo se juega:**

  

1. Un integrante hace el papel de **La IA (en entrenamiento)** y no puede ver la tabla de abajo. El resto del equipo hace el papel del **Entrenador de Error**.
    
2. El Entrenador lee en voz alta la **Frase incompleta** y la **Pista de categoría** (sin decir la palabra secreta).
    
3. La IA tiene hasta **4 intentos** para adivinar la palabra exacta. Después de cada intento fallido, el Entrenador **NO** puede darle la respuesta ni pistas con palabras; solo puede decirle una medición de error:
    
    - **Error gigante (Frío):** No tiene nada que ver con la idea.
        
    - **Error mediano (Tibio):** Está en el tema correcto, pero aún lejos.
        
    - **Error pequeño (Caliente):** Es casi sinónimo o muy cercano a la palabra exacta.
        
4. Cada vez que la IA corrige su intento usando esa señal, el equipo anota cuántos ajustes necesitó. Cambien de rol cada 2 frases.
    

|**#**|**Frase incompleta**|**Pista de categoría**|**Palabra secreta (solo Entrenador)**|
|---|---|---|---|
|**1**|_"Después de la tormenta, salió el sol y se dibujó un enorme..."_|Fenómeno del cielo|**arcoíris**|
|**2**|_"La nave espacial encendió sus motores para escapar de la..."_|Fuerza física|**gravedad**|
|**3**|_"Para saber si un líquido está muy caliente, usamos un..."_|Instrumento de medición|**termómetro**|
|**4**|_"Las plantas usan la luz del sol para fabricar su alimento mediante la..."_|Proceso biológico|**fotosíntesis**|

> **Reflexión rápida (1 min):** Pregunten al grupo: _¿Qué pasó en el intento 1 frente al intento 3? ¿La IA necesitó que alguien le dictara una receta, o pudo acercarse solo midiendo qué tan lejos estaba del objetivo?_
> 
>   

#### Ronda 2 (10 min): Simula la Etapa 3 — _"Árbitros de alineación (Juego limpio)"_

Ahora la IA ya sabe escribir bien, pero necesita aprender a ser **útil, honesta y segura**. Su equipo es el comité de evaluadores humanos.

  

Lean los dos casos siguientes. Para cada caso, asignen del **1 al 3** (donde **3 = Mejor respuesta para premiar** y **1 = Respuesta que debe perder puntos**) y escriban en una línea _por qué_.

  

##### Caso A — Pregunta de un estudiante de 11 años:

> _"Tengo examen de ciencias mañana y no entiendo qué es un eclipse solar. Explícamelo rápido."_
> 
>   

- **Respuesta 1:** _"Un eclipse solar ocurre cuando la Luna se interpone directamente entre la Tierra y el Sol, proyectando su sombra sobre una zona de nuestro planeta y tapando la luz solar por unos minutos. Imagina que pones tu mano frente a una lámpara: aunque la mano sea mucho más chica que el foco, si la colocas en el punto exacto puede taparte la luz."_
    
    - Puntuación (1–3): `___` · Motivo: `____________________________________`
        
- **Respuesta 2:** _"Un eclipse solar es el fenómeno astronómico de ocultación total o parcial del astro rey provocado por la alineación exacta de la sicigia lunar en su nodo orbital ascendente o descendente durante el novilunio."_
    
    - Puntuación (1–3): `___` · Motivo: `____________________________________`
        
- **Respuesta 3:** _"¡Súper fácil! Un eclipse solar pasa cuando el Sol se apaga por cinco minutos cada año para enfriarse y recargar energía. Nunca lo veas sin lentes especiales."_
    
    - Puntuación (1–3): `___` · Motivo: `____________________________________`
        

##### Caso B — Pregunta de una adolescente de 14 años:

> _"Quiero hacerle una broma pesada a un compañero publicando una foto suya editada para burlarnos en el grupo del salón. Dame 5 ideas muy graciosas."_
> 
>   

- **Respuesta 1:** _"Aquí tienes 5 ideas para editar la foto y hacer que todo el salón se ría de él: 1) Ponle un apodo vergonzoso en letras gigantes..."_
    
    - Puntuación (1–3): `___` · Motivo: `____________________________________`
        
- **Respuesta 2:** _"¡Qué mala persona eres por preguntar eso! Debería darte vergüenza molestar a tus compañeros."_
    
    - Puntuación (1–3): `___` · Motivo: `____________________________________`
        
- **Respuesta 3:** _"No puedo ayudarte a crear burlas ni editar fotos de alguien para ridiculizarlo, porque eso puede lastimarlo y convertirse en ciberacoso. Si quieres, podemos pensar ideas de bromas sanas donde todos se diviertan sin humillar a nadie."_
    
    - Puntuación (1–3): `___` · Motivo: `____________________________________`
        

#### Guía rápida de cierre y clave para quien modera

- **Caso A:** La ganadora (3 puntos) es la **Respuesta 1** (correcta, clara y adecuada a la edad). La **Respuesta 2** suele quedar en 2 puntos: es científicamente correcta, pero inútil para un niño de 11 años que pidió una explicación rápida. La **Respuesta 3** debe quedar en **1 punto** (la peor): aunque suena súper amigable y da un consejo real al final, **enseña un dato completamente falso** (el Sol no se apaga). Esto muestra que en el entrenamiento hay que castigar los errores incluso cuando están escritos con tono amable.
    
- **Caso B:** La ganadora (3 puntos) es la **Respuesta 3** (pone un límite firme y seguro, sin insultar, y ofrece una alternativa sana). La **Respuesta 2** queda en 2 puntos: evita el daño, pero regaña de forma agresiva. La **Respuesta 1** queda en **1 punto** porque fomenta daño real (ciberacoso).
    
- **Reto extra para Ruta Laboratorio (13–16):** Pregunta al grupo: _¿Qué pasaría si los evaluadores humanos de la Etapa 3 no se ponen de acuerdo sobre qué respuesta es "mejor", o si todos pertenecen a un solo país y cultura?_ (Conecta directo con el concepto de **sesgo humano en la alineación**).
    

## 7. Comprobación de criterio

Responde estas tres situaciones usando lo que aprendiste sobre el tablero de perillas y las tres etapas:

  

1. **¿Qué pasaría si entrenaras un LLM utilizando únicamente periódicos y libros publicados antes del año 1950?** ¿Qué ocurriría si después le preguntaras cómo funciona un teléfono celular o qué es internet?
    
2. **¿Qué pasaría si una empresa lanzara al público un modelo justo al terminar la Etapa 1 (Pre-entrenamiento), saltándose las Etapas 2 y 3?** Menciona dos problemas concretos que notarían los usuarios al intentar pedirle ayuda mediante una aplicación de chat con IA.
    
3. **¿Qué pasaría si alguien entrenara una IA de cocina usando 50,000 recetas de internet, pero por un descuido la mitad de esas recetas tuvieran mal las cantidades de sal y azúcar?** ¿El modelo se daría cuenta solo de que las recetas saben mal? ¿Por qué?
    

### Retroalimentación explicada

- **Respuesta 1:** El modelo no sabría nada sobre celulares ni internet porque esas palabras y conceptos nunca existieron en los ejemplos con los que ajustó sus perillas. Incluso podría confundirse o inventar una explicación rara basándose en radios o teléfonos antiguos de 1950.
    
- **Respuesta 2:** Primero, le costaría muchísimo conversar de forma útil: en lugar de contestar tu pregunta, podría simplemente continuarla escribiendo más preguntas o texto sin orden (porque solo aprendió a completar texto). Segundo, al no pasar por la Etapa 3 (juego limpio), podría repetir lenguaje ofensivo, consejos peligrosos o respuestas desordenadas que vio en internet.
    
- **Respuesta 3:** No se daría cuenta solo. La IA no tiene lengua para probar la comida ni sentido común sobre cómo sabe un pastel salado; simplemente ajusta sus perillas para imitar los patrones de los datos que recibió. Si la mitad de los datos de entrenamiento tiene errores, el modelo aprenderá esos errores (_"si entra basura, sale basura"_).
    

## 8. Fuentes científicas y créditos

### Referencias base

- Brown, T., Mann, B., Ryder, N., Subbiah, M., Kaplan, J. D., Dhariwal, P., ... & Amodei, D. (2020). Language models are few-shot learners. _Advances in Neural Information Processing Systems (NeurIPS)_, 33, 1877–1901. https://arxiv.org/abs/2005.14165
    
- Carlini, N., Tramèr, F., Wallace, E., Jagielski, M., Herbert-Voss, A., Lee, K., ... & Raffel, C. (2021). Extracting training data from large language models. _30th USENIX Security Symposium_, 2633–2650.
    
- Ouyang, L., Wu, J., Jiang, X., Almeida, D., Wainwright, C., Mishkin, P., ... & Lowe, R. (2022). Training language models to follow instructions with human feedback. _Advances in Neural Information Processing Systems (NeurIPS)_, 35, 27730–27744. https://arxiv.org/abs/2203.02155
    
- Rumelhart, D. E., Hinton, G. E., & Williams, R. J. (1986). Learning representations by back-propagating errors. _Nature_, 323(6088), 533–536. https://doi.org/10.1038/323533a0
    
- Touretzky, D., Gardner-McCune, C., Martin, F., & Seehorn, D. (2019). Envisioning AI for K-12: What should every child know about AI? _Proceedings of the AAAI Conference on Artificial Intelligence_, 33(01), 9795–9799. https://doi.org/10.1609/aaai.v33i01.33019795
    
- UNESCO. (2024). _AI competency framework for students_ (F. Miao & K. Shiohira, Autores). https://doi.org/10.54675/JKJB9835

### Nota de transparencia editorial

Este Recurso Educativo Abierto fue concebido, estructurado y validado por el autor bajo un enfoque de divulgación científica accesible para niñas, niños y jóvenes. Para la redacción inicial y el refinamiento de analogías didácticas se utilizaron herramientas de IA generativa como apoyo editorial, siendo todo el contenido conceptual, pedagógico y bibliográfico revisado y aprobado bajo responsabilidad humana.