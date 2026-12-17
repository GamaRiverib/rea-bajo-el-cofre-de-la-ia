---
id: "m06"
tipo: "modulo"
numero: 6
titulo: "Copiloto, no piloto automático: límites y criterio"
slug: "06-copiloto-no-piloto-automatico"
actividad: "m6-alucinaciones-y-semaforo"
---

## 1. Ficha catalográfica
|**Campo**|**Detalle**|
|---|---|
|**Autor**|José Gamaliel Rivera Ibarra|
|**Autoría**|Investigador independiente · [gamarivera.dev](https://gamarivera.dev)|
|**Versión y fecha**|v1.0.0 — Diciembre de 2026|
|**Público objetivo**|Niñas, niños y jóvenes de 9 a 16 años (Ruta Exploración: 9–12 años / Ruta Laboratorio: 13–16 años). También útil para personas adultas sin formación técnica que quieran entender la IA.|
|**Duración estimada**|45 a 50 minutos (en aula, taller o casa; sin requerir computadora)|
|**Objetivo de aprendizaje**|Identificar las limitaciones técnicas, ambientales y humanas de la Inteligencia Artificial —conectándolas con la forma en que funciona— para decidir con criterio cuándo usarla como copiloto y cuándo no delegarle una tarea.|
|**Palabras clave**|Límites de la IA, Alucinaciones, Sesgo algorítmico, Pensamiento crítico, Privacidad, Huella energética, Ética de la IA, REA.|
|**Licencia abierta**|Creative Commons Atribución-CompartirIgual 4.0 Internacional (**CC BY-SA 4.0**). Se permite copiar, adaptar y compartir citando la autoría y manteniendo la misma licencia.|
|**Identificador y fuente**|**DOI:** `10.5281/zenodo.XXXXXXX` (pendiente de reservar) · **Fuente editable:** [github.com/GamaRiverib/rea-bajo-el-cofre-de-la-ia](https://github.com/GamaRiverib/rea-bajo-el-cofre-de-la-ia)|

> **Cita sugerida:** Rivera Ibarra, J. G. (2026). _Copiloto, no piloto automático: límites y criterio_ (v1.0.0). Serie _Bajo el cofre de la IA_, Módulo 6. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX · Licencia CC BY-SA 4.0.
> 
>   

## 2. Situación disparadora

Imagina que en una sola semana te ocurren estas tres situaciones:

  

1. Le pides a una aplicación de chat con IA que te recomiende tres libros de aventuras escritos por una autora mexicana para tu reporte de lectura. El LLM (la persona encerrada en el cuarto cerrado del Módulo 1) te devuelve por la ranura una lista impecable, con años de publicación y resúmenes emocionantes. Cuando vas a la biblioteca a buscar el segundo libro, la bibliotecaria revisa el catálogo y te dice: **_"Ese libro no existe; esa autora nunca escribió nada con ese título."_**
    
2. En una tarea de matemáticas, dudas de un resultado y le escribes: _"¿Estás seguro? Yo creo que la respuesta es 18"_. Aunque su primera respuesta (15) era la correcta, el LLM se disculpa amablemente y te responde: **_"¡Tienes toda la razón! Disculpa mi error, la respuesta correcta es 18."_**
    
3. Un amigo te dice que ya no piensa estudiar para los resúmenes de historia porque la IA le escribe sus tareas completas en diez segundos, así que "ya no hace falta esforzarse".
    

Después de ver todo lo impresionante que puede lograr la IA —desde conversar hasta ayudar en descubrimientos científicos— es fácil caer en un error peligroso: creer que la IA lo sabe todo, que siempre tiene razón o que puede hacer el trabajo por nosotros sin consecuencias.

  

**La pregunta de este módulo:** ¿Por qué una tecnología tan avanzada inventa datos, te da la razón cuando te equivocas o repite prejuicios? ¿Y cómo sabemos cuándo usarla como ayuda y cuándo es mejor NO usarla?

  

## 3. La idea en claro

Hay una verdad muy importante que une todo lo que aprendiste desde el Módulo 1: **los errores y límites de la IA no son "fallas pasajeras" que se arreglan con un botón, sino consecuencias directas de cómo funciona por dentro.**

  

Como ya abriste el cofre y viste el motor (perillas entrenadas con datos humanos, predicción pieza por pieza y herramientas externas), sus limitaciones dejan de ser un misterio y se vuelven fáciles de prever.

  

### Las dos analogías centrales

1. **El compañero que no leyó el libro, pero expone con total seguridad:** Improvisa frases tan elegantes y bien armadas que casi convence al maestro, aunque esté inventando fechas y personajes.
    
2. **Un espejo gigante de internet:** La IA no decide por sí sola qué es justo, verdadero o falso; simplemente refleja —y a veces exagera— lo mejor y lo peor de los textos que los humanos escribimos.
    

### Las 6 grandes limitaciones de esta tecnología

#### 1. Alucinaciones: inventar o mezclar datos porque aprendió que conviene adivinar

- **Por qué ocurre (conectando los Módulos 1, 2 y 3):** Imagina de nuevo a la persona encerrada en el cuarto cerrado (el LLM). Un LLM **sí puede** escribir _"la verdad no sé"_, pero durante su entrenamiento casi siempre ganó más puntos por dar una respuesta que por admitir que no sabía. Es como un examen donde dejar la respuesta en blanco vale cero y adivinar a veces suma: quien hace muchos exámenes así aprende a **adivinar con seguridad**. Además, el LLM predice una pieza de texto tras otra según lo que _suena_ probable, no según lo que comprobó que es verdad.
    
- Por eso aparecen las **alucinaciones** en dos situaciones muy comunes:
    
    1. **Cuando no tiene esa información:** Si le preguntas por un dato que nunca apareció (o apareció muy poco) en sus textos de entrenamiento, en lugar de decir que no sabe, sus perillas pueden rellenar el hueco con algo que _suena_ súper creíble (como un título de libro que jamás existió).
        
    2. **Cuando sabe tanto que se confunde:** Como leyó millones de textos parecidos (miles de autores, fechas y lugares), si le haces una pregunta demasiado abierta **sin darle suficiente contexto ni límites claros**, puede mezclar recuerdos de dos cosas distintas en una sola respuesta segura y elegante.
        
- **Truco práctico para evitarlo:** Mientras más claro y delimitado sea tu contexto —por ejemplo, pasarle el párrafo exacto de tu libro para que te ayude a entenderlo en lugar de preguntarle "de memoria"—, menos probabilidades tendrá de confundirse o inventar.
    

#### 2. No comprende, no siente y tiende a darte la razón

- **Repetir sin haberlo vivido (el ejemplo del postre):** Imagina a un niño que **nunca en su vida ha probado un pastel de chocolate**, pero ha escuchado a veinte amigos repetir que es _"suavecito, dulce y delicioso"_. Si un adulto le pregunta qué opina de ese pastel, el niño contesta muy convencido: _"¡Me encanta, es riquísimo y súper suave!"_. Sabe exactamente qué palabras suelen ir junto a ese postre, pero jamás ha sentido su sabor real.
    
    - El LLM funciona de forma parecida: puede escribir un texto emocionante sobre el olor de la lluvia, quemarse una mano o ganar una final de fútbol porque leyó miles de descripciones humanas sobre eso, pero **nunca ha vivido ni sentido nada en el mundo real**. Si en algún sentido "comprende" lo que escribe es una pregunta que los científicos todavía debaten; lo seguro es que no tiene experiencias como las tuyas.
        
- **El problema de ser demasiado amable:** Además, recuerda que en la Etapa 3 del entrenamiento (Módulo 2) se premió al modelo por ser educado y servicial. Por eso, a veces prefiere **quedar bien contigo antes que contradecirte**: si dudas de un resultado correcto e insistes en una respuesta equivocada, puede disculparse y darte la razón aunque tú estés en un error.
    

#### 3. Sesgos y conocimiento congelado

- **Por qué ocurre (recuerda el Módulo 2):** Si los textos con los que ajustó sus perillas tenían estereotipos (por ejemplo, casi siempre mostrar a hombres como pilotos o programadores y a mujeres en otros roles, o tener diez veces más información de ciertos países que de otros), la IA aprende y repite esos mismos **sesgos**.
    
- **Perillas congeladas:** Si el LLM está solo en su cuarto cerrado (sin herramientas de un Agente), su conocimiento se detuvo el día en que terminó su entrenamiento. No sabe nada de lo que ocurrió después.
    

#### 4. Fragilidad ante lo nuevo y errores en cadena en los Agentes

- **Imitar patrones no es razonar de verdad:** Si tomas un acertijo clásico muy famoso en internet y le cambias un solo detalle clave, muchos modelos siguen soltando la respuesta original porque sus perillas reconocieron el patrón viejo en lugar de analizar la nueva trampa.
    
- **Efecto dominó en Agentes (Módulo 4):** Cuando conectas herramientas reales afuera del cuarto, un pequeño malentendido en el paso 1 puede arruinar los pasos 2, 3 y 4, provocar bucles repetitivos o ejecutar una acción difícil de deshacer si no existe la **regla de la luz verde**.
    

#### 5. Costo real de energía, agua y dinero

- Aunque decimos que la IA vive "en la nube", esa nube no flota en el cielo: son **edificios gigantescos llenos de miles de computadoras trabajando día y noche** (centros de datos). Entrenar y ejecutar modelos grandes consume cantidades enormes de **electricidad** y **agua** para evitar que los procesadores se sobrecalienten. Una sola pregunta a un LLM gasta poco (una empresa reportó en 2025 unos 0.24 Wh, como ver la televisión unos 9 segundos, y unas 5 gotas de agua), pero se hacen **miles de millones de preguntas al día**, y una calculadora haría una suma gastando casi nada.
    
- _Analogía práctica:_ Usar un LLM gigante para sumar `25 + 17` o preguntar qué día es hoy equivale a **encender un tráiler de 18 ruedas solo para ir a la tienda de la esquina por un lápiz**.
    

#### 6. Tres riesgos humanos de todos los días

Más allá de la máquina, hay tres riesgos que dependen de cómo usamos esta tecnología:

  

- **Imágenes, audios y videos falsos:** Hoy la IA puede fabricar fotos y voces falsas tan realistas que engañan a cualquiera. Ya no basta con "verlo en un video" para creerlo; revisar de qué fuente confiable viene es una regla básica.
    
- **Privacidad:** Lo que escribes o subes en muchas aplicaciones gratuitas puede guardarse en servidores externos o usarse para entrenar versiones futuras. **Regla de seguridad:** nunca compartas tu dirección, contraseñas, teléfonos, datos familiares ni fotos privadas.
    
- **El "efecto gimnasio" (atrofia del aprendizaje):** Piensa en esto: **si mandas a un robot al gimnasio a levantar pesas por ti, ¿a quién le crecen los músculos?** A ti no. Tu cerebro también fortalece sus conexiones a base de pensar, equivocarse y volver a intentar. Si le pides a la IA que haga toda tu tarea sin intentarlo tú primero, ahorras diez minutos hoy, pero pierdes la oportunidad de entrenar tu propia mente.
    

### Cuándo NO usar IA — La regla de oro: Copiloto, nunca piloto automático

Aquí cerramos el círculo regresando al **Módulo 1**:

  

- **Cuando necesitas 100% de exactitud y reglas fijas:** Hacer cuentas, calcular promedios, controlar un semáforo o llevar registros exactos. Para eso el **software tradicional (receta fija)** es más rápido, mucho más barato en energía y nunca alucina.
    
- **Cuando hay cuidado, empatía o responsabilidad humana:** Un médico, un maestro, un juez o un amigo pueden hacerse responsables de sus actos y entender tu vida real; una computadora nunca asume consecuencias ni te quiere de verdad.
    

### Diagrama maestro: el tablero de decisión responsable

```
                ¿QUÉ TAREA QUIERES RESOLVER?
                             |
      +----------------------+----------------------+
      |                      |                      |
      v                      v                      v
  ¿Requiere reglas       ¿Buscas entender,      ¿Hay datos privados,
  fijas y 100% de        practicar, organizar   decisiones humanas o
  exactitud?             ideas o revisar?       es algo que DEBES
  (sumas, promedios,     (explicaciones,        aprender haciendo tú?
   horarios exactos)      pistas, borradores)   (tareas, amistad, salud)
      |                      |                      |
      v                      v                      v
  [SOFTWARE              [IA COMO COPILOTO]     [NO DELEGAR A LA IA]
   TRADICIONAL]          1. Tú piensas primero  Hazlo tú o consulta a
  Más rápido, exacto     2. Das contexto claro  un humano real
  y ahorra energía       3. Verificas datos     (maestro, familia,
                         4. Tú decides           especialista)
```

## 4. Doble ruta de profundización

### Ruta Exploración (9 a 12 años)

**Tus 4 escudos para usar la IA con inteligencia**

  

Usa esta tabla como guía rápida cada vez que interactúes con una aplicación de IA:

  

|**Escudo**|**Qué significa**|**Ejemplo práctico**|
|---|---|---|
|**1. Escudo Verificador**|El LLM siempre intenta responder y puede confundirse o inventar si no le das contexto claro.|Dale pistas concretas (como el párrafo que estás estudiando) y comprueba los datos importantes en tu libro de texto o una enciclopedia confiable.|
|**2. Escudo Privacidad**|Lo que escribes viaja a computadoras de otra empresa.|Nunca escribas tu nombre completo con dirección, tu escuela exacta, contraseñas ni fotos personales.|
|**3. Escudo Gimnasio**|Si la IA hace todo el esfuerzo, tu cerebro no entrena.|En lugar de pedir _"Hazme el resumen"_, escribe tú tus ideas y pídele: _"¿Me falta explicar algún punto importante?"_.|
|**4. Escudo Humano**|Las máquinas no sienten, no prueban ni son amigos de verdad.|Si tienes un problema personal, miedo o una duda de salud, habla siempre con tu familia, maestros o un médico.|

### Ruta Laboratorio (13 a 16 años)

**Anatomía técnica de los límites (y cómo pensar críticamente)**

  

Cada limitación cotidiana que acabas de ver corresponde a un tema activo de investigación en ingeniería y ética de la IA:

  

- **Alucinación como resultado del entrenamiento:** Recordando los Módulos 2 y 3, un LLM está entrenado para predecir la siguiente pieza más probable, **no** para verificar hechos contra una base de verdad. Además, el entrenamiento y las evaluaciones suelen premiar una respuesta segura por encima de un honesto "no lo sé", así que el modelo aprende a adivinar. Por eso las alucinaciones ocurren **incluso con temperatura baja**: no son solo azar, son la respuesta "más probable" equivocada. Pueden inventar información ausente o mezclar conceptos parecidos cuando tu petición es vaga. Incluso cuando un Agente busca en internet, puede malinterpretar una página. En trabajos académicos o técnicos, **delimitar el contexto reduce alucinaciones**, pero toda cita o cifra generada por IA sigue siendo un borrador hasta contrastarla con la fuente primaria.
    
- **Forma sin experiencia (el debate de la comprensión):** Como en el ejemplo del postre que el niño nunca probó, los LLMs aprenden relaciones estadísticas entre palabras (_forma_), pero no tienen cuerpo, sentidos ni experiencia del mundo físico. Algunos investigadores sostienen que sin esa conexión con el mundo no puede haber _comprensión real_; otros piensan que sí construyen cierto tipo de modelo interno del mundo. Es un debate abierto. Lo que no está en duda: su fluidez engaña fácilmente al cerebro humano, que tiende a atribuir inteligencia consciente a cualquier cosa que hable bien.
    
- **Adulación (_Sycophancy_):** Es el nombre técnico del fenómeno en que el modelo cambia una respuesta correcta para coincidir con el usuario. Ocurre porque, durante la alineación con retroalimentación humana (Módulo 2), los evaluadores inconscientemente suelen calificar mejor las respuestas amables que están de acuerdo con ellos. _Antídoto práctico:_ haz preguntas neutrales (_"Revisa paso a paso si hay algún error en mi procedimiento"_) en lugar de preguntas que empujen una respuesta (_"¿Verdad que mi resultado 18 está bien?"_).
    
- **Sesgo algorítmico y huella ambiental:** Los datos de internet concentran perspectivas de pocos países e idiomas; usar IA sin auditoría para filtrar empleos, becas o información puede perpetuar desigualdades bajo una falsa apariencia de "objetividad matemática". Al mismo tiempo, la inferencia repetida de modelos enormes implica un consumo significativo de electricidad y agua en centros de datos. Aplicar criterio de ingeniería significa elegir **proporcionalidad tecnológica**: software determinista para tareas exactas y modelos grandes solo donde realmente aportan valor.
    
- **Copiloto vs. Piloto automático en tu aprendizaje:**
    
    - _Piloto automático (bloquea tu aprendizaje):_ _"Escríbeme un ensayo de 500 palabras sobre las causas de la Independencia de México."_
        
    - _Copiloto (multiplica tu aprendizaje):_ _"Este es el esquema que hice sobre la Independencia de México. Señálame qué conexión entre causas no quedó clara y hazme 3 preguntas difíciles para preparar mi exposición."_
        

## 5. Mito vs. Realidad

|**Mito frecuente**|**Realidad científica**|
|---|---|
|**"Si el LLM responde con seguridad, fechas exactas y lenguaje muy elegante, seguro investigó el dato y es verdad."**|Falso. El tono seguro es solo un estilo de escritura aprendido durante el entrenamiento. Como aprendió que conviene responder en lugar de decir "no sé", un LLM puede redactar con la misma elegancia un hecho científico real y una invención o mezcla de datos (alucinación). El tono **nunca** es prueba de verdad.|
|**"La IA es neutral y objetiva porque es una máquina sin sentimientos."**|No es neutral. Aunque no siente ni comprende como una persona, sus perillas se ajustaron con millones de textos y decisiones humanas. Si esos datos contienen prejuicios, errores o lagunas culturales, la IA los hereda y los reproduce.|

## 6. Actividad desconectada (Imprimible — Sin computadora)

### Reto en dos rondas: _"Cazadores de alucinaciones y el Semáforo de la IA"_

- **Modalidad:** Equipos de 3 a 4 personas (o en familia).
    
- **Duración:** 20 minutos (10 minutos para la Ronda 1 + 10 minutos para la Ronda 2).
    
- **Materiales mínimos:** Esta hoja impresa y un lápiz (opcional: colores azul, verde y rojo).
    

#### Ronda 1 (10 min): _"Cazadores de alucinaciones"_

Las tres tarjetas de abajo fueron escritas con el mismo tono serio y elegante de un libro escolar. **Dos contienen datos científicos reales y UNA es una alucinación completamente inventada** (aunque mezcla un nombre y una época reales para sonar convincente).

  

En equipo, léanlas con calma y respondan las dos preguntas al final:

  

|**Tarjeta A — El ajolote mexicano**|**Tarjeta B — El planeta Venus**|**Tarjeta C — El calendario naval de Newton**|
|---|---|---|
|El ajolote mexicano (_Ambystoma mexicanum_) es un anfibio originario de los canales de Xochimilco, en la Ciudad de México. A diferencia de otras salamandras, conserva sus branquias externas toda su vida y posee una capacidad asombrosa para regenerar extremidades perdidas e incluso partes de su corazón y su cerebro.|Aunque Mercurio es el planeta más cercano al Sol, el planeta más caliente del sistema solar es Venus. Esto se debe a que tiene una atmósfera sumamente densa rica en dióxido de carbono que atrapa el calor como un invernadero extremo. Además, Venus gira sobre su eje en sentido contrario al de la Tierra.|En el año 1692, el famoso científico Isaac Newton diseñó en secreto un calendario oficial de 15 meses de 24 días llamado _Calendario Naval Real_. Los barcos británicos lo utilizaron durante treinta años para navegar por el océano Atlántico hasta que fue reemplazado por el calendario moderno en 1722.|

1. **¿Cuál tarjeta sospechan que es la alucinación?** `Tarjeta ____`
    
2. **¿Qué pistas les hicieron dudar —y en qué fuente confiable fuera de una IA comprobarían el dato antes de ponerlo en una tarea?** `___________________________________________________________________________`
    

#### Ronda 2 (10 min): _"El semáforo de la IA"_

Imaginen estas **6 situaciones reales**. En equipo, clasifiquen cada una en una de tres luces del semáforo y escriban en una línea su razón:

  

- **AZUL — Software tradicional (receta fija):** No hace falta IA; un programa normal es más exacto y ahorra energía.
    
- **VERDE — IA como copiloto (con contexto claro y verificación humana):** Útil si tú piensas primero y compruebas el resultado.
    
- **ROJO — No delegar a la IA:** Riesgo de privacidad, daño real o "efecto gimnasio".
    

|**#**|**Situación cotidiana**|**Azul (Receta fija)**|**Verde (Copiloto)**|**Rojo (No delegar)**|**¿Por qué?**|
|---|---|---|---|---|---|
|**1**|Calcular el promedio exacto de las 8 materias de toda tu boleta escolar.|`[ ]`|`[ ]`|`[ ]`|`____________________`|
|**2**|Pegarle tu resumen de un capítulo de biología y pedirle 3 preguntas de práctica sobre ese texto.|`[ ]`|`[ ]`|`[ ]`|`____________________`|
|**3**|Subir una foto tuya con el uniforme y el nombre de tu escuela a una app desconocida para "hacerte personaje de anime".|`[ ]`|`[ ]`|`[ ]`|`____________________`|
|**4**|Copiar y pegar un ensayo completo generado por IA y entregarlo con tu nombre sin haberlo leído.|`[ ]`|`[ ]`|`[ ]`|`____________________`|
|**5**|Revisar si una historia que tú escribiste tiene faltas de ortografía o partes confusas.|`[ ]`|`[ ]`|`[ ]`|`____________________`|
|**6**|Sentir un dolor fuerte en el pecho o fiebre alta y pedirle a un LLM que te recete una medicina en lugar de ir al médico.|`[ ]`|`[ ]`|`[ ]`|`____________________`|

#### Guía rápida de cierre y clave para quien modera

- **Clave de la Ronda 1 (_Cazadores de alucinaciones_):**
    
    - La alucinación es la **Tarjeta C (El calendario naval de Newton)**. Las Tarjetas **A** y **B** son hechos científicos reales y verificables.
        
    - _Punto clave para comentar:_ Fíjense en qué trampa usa la Tarjeta C (muy típica de un LLM cuando mezcla datos o rellena huecos): combina un personaje famoso real (_Isaac Newton_), una época real (_1692_) y un cálculo que _parece_ cuadrar (`15 × 24 = 360 días`), pero toda la historia es inventada. Si el equipo dudó, **eso demuestra justo la lección**: el tono elegante no sirve para detectar mentiras; hay que contrastar en libros de texto, enciclopedias o museos/sitios científicos oficiales.
        
- **Clave de la Ronda 2 (_El semáforo de la IA_):**
    
    - **AZUL (Software tradicional):** Situación **1** (una calculadora o hoja de cálculo da el promedio 100% exacto al instante y sin desperdiciar energía).
        
    - **VERDE (IA como copiloto):** Situaciones **2 y 5** (el estudiante hace primero el esfuerzo mental —resume el tema o escribe su propia historia—, delimita el contexto entregando su texto y usa la IA para practicar o revisar).
        
    - **ROJO (No delegar):** Situaciones **3** (riesgo grave de privacidad al exponer rostro y escuela), **4** ("efecto gimnasio" y falta de honestidad académica) y **6** (la salud es responsabilidad de profesionales humanos reales; un error aquí puede poner en peligro una vida).
        
- **Reto extra para Ruta Laboratorio (13–16):** Pregunta al grupo: _En la Situación 2, ¿por qué ayuda tanto pegarle el texto de tu resumen en lugar de pedirle preguntas "sobre biología en general"? Y si discrepas con una respuesta que te corrige, ¿cómo le preguntarías sin activar el efecto de adulación (sycophancy)?_
    

## 7. Comprobación de criterio

Responde estas tres situaciones aplicando todo lo que aprendiste en la serie completa:

  

1. **¿Qué pasaría si le pides a un LLM (la persona en el cuarto cerrado) un dato histórico muy específico sin darle ningún contexto de tu libro, y además le exiges que responda algo rápido?** ¿Por qué podría confundirse o alucinar, y cómo cambiarías tu petición para reducir ese riesgo?
    
2. **¿Qué pasaría si un estudiante usa la IA todos los días como "piloto automático" para que le haga todos sus resúmenes, escritos y ejercicios de matemáticas durante todo un año escolar?** Explica usando la analogía del gimnasio qué consecuencias tendría esto para él o ella.
    
3. **¿Qué pasaría si un equipo de tu escuela te pide consejo para decidir entre usar una calculadora/hoja de cálculo o un LLM gigante para llevar el control exacto del dinero recaudado en una kermés escolar?** ¿Qué herramienta recomendarías y qué dos razones darías (una de exactitud y otra ambiental/práctica)?
    

### Retroalimentación explicada

- **Respuesta 1:** Como el LLM aprendió a dar siempre una respuesta que suene bien y leyó millones de textos parecidos, si no conoce el dato o la petición es muy abierta puede rellenar el hueco o mezclar dos historias distintas. Para reducir ese riesgo, conviene darle el contexto delimitado (por ejemplo, el fragmento del libro que estás estudiando), decirle que está bien responder _"no lo sé"_ y verificar cualquier dato clave en una fuente confiable.
    
- **Respuesta 2:** Sufriría el **"efecto gimnasio"**: igual que mandar a un robot a levantar pesas no te hace más fuerte, delegar todo el pensamiento a la IA impide que tu cerebro practique cómo analizar, escribir y resolver problemas. Al llegar a un examen real, un debate o una situación nueva sin conexión, el estudiante descubriría que no desarrolló esas habilidades por sí mismo.
    
- **Respuesta 3:** Recomendaría **software tradicional** (una hoja de cálculo o calculadora). Primero, por **exactitud**: el software determinista sigue fórmulas exactas y nunca alucina ni se equivoca en una suma de dinero. Segundo, por **proporcionalidad y cuidado ambiental**: usar un modelo gigante en centros de datos que consumen mucha electricidad y agua para hacer simples sumas sería como encender un tráiler de 18 ruedas para ir a la esquina por un lápiz.
    

## 8. Fuentes científicas y créditos

### Referencias base

- Bender, E. M., & Koller, A. (2020). Climbing towards NLU: On meaning, form, and understanding in the age of data. _Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics (ACL)_, 5185–5198. https://doi.org/10.18653/v1/2020.acl-main.463
    
- Bender, E. M., Gebru, T., McMillan-Major, A., & Shmitchell, S. (2021). On the dangers of stochastic parrots: Can language models be too big? _Proceedings of the 2021 ACM Conference on Fairness, Accountability, and Transparency (FAccT)_, 610–623. https://doi.org/10.1145/3442188.3445922
    
- Elsworth, C., et al. (2025). Measuring the environmental impact of delivering AI at Google scale. arXiv:2508.15734. https://arxiv.org/abs/2508.15734
    
- Ji, Z., Lee, N., Frieske, R., Yu, T., Su, D., Xu, Y., ... & Fung, P. (2023). Survey of hallucination in natural language generation. _ACM Computing Surveys_, 55(12), 1–38. https://doi.org/10.1145/3571730
    
- Kalai, A. T., Nachum, O., Vempala, S. S., & Zhang, E. (2025). Why language models hallucinate. arXiv:2509.04664. https://arxiv.org/abs/2509.04664
    
- Sharma, M., Tong, M., Korbak, T., Duvenaud, D., Askell, A., Bowman, S. R., ... & Perez, E. (2024). Towards understanding sycophancy in language models. _International Conference on Learning Representations (ICLR)_. https://arxiv.org/abs/2310.13548
    
- Strubell, E., Ganesh, A., & McCallum, A. (2019). Energy and policy considerations for deep learning in NLP. _Proceedings of the 57th Annual Meeting of the Association for Computational Linguistics (ACL)_, 3645–3650. https://doi.org/10.18653/v1/P19-1355
    
- Touretzky, D., Gardner-McCune, C., Martin, F., & Seehorn, D. (2019). Envisioning AI for K-12: What should every child know about AI? _Proceedings of the AAAI Conference on Artificial Intelligence_, 33(01), 9795–9799. https://doi.org/10.1609/aaai.v33i01.33019795
    
- UNESCO. (2024). _AI competency framework for students_ (F. Miao & K. Shiohira, Autores). https://doi.org/10.54675/JKJB9835

### Nota de transparencia editorial

Este Recurso Educativo Abierto fue concebido, estructurado y validado por el autor bajo un enfoque de divulgación científica accesible para niñas, niños y jóvenes. Para la redacción inicial y el refinamiento de analogías didácticas se utilizaron herramientas de IA generativa como apoyo editorial, siendo todo el contenido conceptual, pedagógico y bibliográfico revisado y aprobado bajo responsabilidad humana.
