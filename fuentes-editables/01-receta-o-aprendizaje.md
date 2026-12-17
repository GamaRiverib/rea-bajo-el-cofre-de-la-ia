---
id: "m01"
tipo: "modulo"
numero: 1
titulo: "¿Receta o aprendizaje? El mapa de la IA"
slug: "01-receta-o-aprendizaje"
actividad: "m1-tarjetas-clasificacion"
---

## 1. Ficha catalográfica
|**Campo**|**Detalle**|
|---|---|
|**Autor**|José Gamaliel Rivera Ibarra|
|**Autoría**|Investigador independiente · [gamarivera.dev](https://gamarivera.dev)|
|**Versión y fecha**|v1.0.0 — Diciembre de 2026|
|**Público objetivo**|Niñas, niños y jóvenes de 9 a 16 años (Ruta Exploración: 9–12 años / Ruta Laboratorio: 13–16 años). También útil para personas adultas sin formación técnica que quieran entender la IA.|
|**Duración estimada**|45 a 50 minutos (en aula, taller o casa; sin requerir computadora)|
|**Objetivo de aprendizaje**|Distinguir entre software tradicional basado en reglas fijas y sistemas de Inteligencia Artificial (Machine Learning, Deep Learning, LLMs y Agentes), reconociendo sus límites mediante ejemplos cotidianos.|
|**Palabras clave**|Inteligencia Artificial, Machine Learning, Deep Learning, LLM, Agentes de IA, Software tradicional, Pensamiento computacional, REA.|
|**Licencia abierta**|Creative Commons Atribución-CompartirIgual 4.0 Internacional (**CC BY-SA 4.0**). Se permite copiar, adaptar y compartir citando la autoría y manteniendo la misma licencia.|
|**Identificador y fuente**|**DOI:** `10.5281/zenodo.XXXXXXX` (pendiente de reservar) · **Fuente editable:** [github.com/GamaRiverib/rea-bajo-el-cofre-de-la-ia](https://github.com/GamaRiverib/rea-bajo-el-cofre-de-la-ia)|

> **Cita sugerida:** Rivera Ibarra, J. G. (2026). _¿Receta o aprendizaje? El mapa de la IA_ (v1.0.0). Serie _Bajo el cofre de la IA_, Módulo 1. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX · Licencia CC BY-SA 4.0.
> 
>   

## 2. Situación disparadora

Imagina una tarde cualquiera después de clases:

  

1. Prendes tu videojuego favorito y llegas frente a un guardia enemigo. Te escondes detrás de una piedra y observas: camina cinco pasos a la izquierda, se detiene dos segundos, da la vuelta y camina cinco pasos a la derecha. Si esperas diez minutos, repite el movimiento exactamente igual, sin importar cuántas veces pases por ahí.
    
2. Más tarde abres YouTube o TikTok. Sin que le hayas escrito nada nuevo, la aplicación te muestra justo un video sobre ese truco de fútbol o esa canción que estuviste buscando ayer.
    
3. Al final, en la computadora de la biblioteca de tu escuela abres un **tutor con Inteligencia Artificial que funciona sin internet** para que te explique cómo funcionan los volcanes. Te responde con claridad en tres segundos. Entusiasmado, le pides: _"¡Genial! Ahora busca qué clima hará mañana en mi ciudad y mándale el resumen por correo a mi compañero de equipo"_. El tutor te avisa que no puede ver internet ni enviar correos. Curiosamente, la aplicación de IA del celular de tu tío **sí** puede buscar el clima. ¿Por qué una puede y la otra no?
    

Los tres programas viven dentro de una pantalla, pero **no funcionan igual por dentro**. Hoy casi a cualquier aplicación moderna le ponen la etiqueta de "IA", y muchas personas usan _IA_, _ChatGPT_, _LLM_ y _Agente_ como si fueran sinónimos.

  

**La pregunta de este módulo:** ¿Cómo distinguimos un programa que solo obedece una receta fija de uno que realmente aprende? Y dentro de la IA, ¿en qué se diferencia un modelo que solo devuelve texto de un agente que actúa?

  

## 3. La idea en claro

Para entender la Inteligencia Artificial sin enredarte, primero hay que separar **dos formas completamente distintas de construir programas**: seguir una receta o aprender con ejemplos.

  

### El gran cambio: de la receta al aprendizaje

En el **software tradicional**, un programador humano debe pensar en todas las situaciones posibles y escribir las reglas exactas paso a paso:

  

- **Fórmula del software tradicional:** `Datos de entrada (lo que le das) + Reglas exactas (receta) = Resultado (lo que te devuelve), siempre igual`.
    
- _Ejemplo:_ El guardia del videojuego o una calculadora. Si escribes `8 × 7`, la calculadora no adivina ni aprende; ejecuta una regla exacta y siempre devuelve `56`.
    

El problema aparece cuando queremos resolver tareas donde **es imposible escribir una receta exacta**. ¿Cómo escribirías una lista de reglas fijas para que una computadora reconozca a un perro en cualquier foto (de frente, de lado, dormido, de noche o disfrazado)? Terminarías con millones de excepciones y seguiría fallando.

  

Ahí entra la **IA moderna**, que invierte la fórmula:

  

- **Fórmula del aprendizaje automático:** `Datos de entrada (lo que le das) + Miles de ejemplos de resultados = Patrones descubiertos por la máquina`.
    
- ¿Qué es un **patrón**? Son **pistas o características que se repiten en muchos ejemplos** —igual que cuando reconoces la voz de tu mamá por teléfono aunque no la estés viendo, porque tu cerebro conoce las pistas repetidas de su tono y forma de hablar.
    

### Las 5 capas: del paraguas general al Agente

Para no mezclar conceptos, imagina que la IA funciona como **muñecas rusas** (una caja dentro de otra), más una capa final que la conecta con el mundo real:

  

1. **Inteligencia Artificial (IA):** Es el paraguas más amplio. Incluye cualquier técnica para que una computadora haga tareas que solemos asociar con la inteligencia humana (decidir, reconocer imágenes, usar lenguaje).
    
2. **Machine Learning (Aprendizaje Automático):** Está dentro de la IA. Aquí el programa ya no depende solo de recetas escritas a mano, sino que **aprende patrones a partir de muchos ejemplos**. Es lo que usa YouTube, Spotify o el filtro de correo basura para mejorar con el tiempo.
    
3. **Deep Learning (Aprendizaje Profundo):** Es una forma avanzada de Machine Learning diseñada para tareas difíciles, como reconocer caras en fotos, entender voz o leer textos.
    
    - _Imagínalo así:_ Si quieres saber si en una foto hay un gato, en lugar de que una sola persona adivine todo de golpe, pasas la foto por **un equipo de detectives en fila**, donde cada uno tiene un trabajo pequeño:
        
        - El **detective 1** solo busca rayitas, bordes y manchas de color.
            
        - El **detective 2** junta esas rayitas para encontrar formas simples (triángulos, círculos, curvas).
            
        - El **detective 3** combina esas formas y reconoce partes (orejas puntiagudas, bigotes, ojos).
            
        - El **detective 4** reúne todas las pistas y concluye: _"¡Es un gato!"_.
            
    - Se llama **profundo** (_deep_) porque en la computadora no hay solo 4 detectives, sino decenas o cientos de niveles conectados uno tras otro. Así, sin que nadie les dicte una receta, entre todos aprenden en qué detalles fijarse.
        
4. **LLM (Modelo de Lenguaje Grande):** Es un tipo de Deep Learning especializado en leer y escribir lenguaje (los más nuevos también pueden "ver" imágenes o "escuchar" audio convertidos en números).
    
    - _Imagínalo así:_ Es como una persona que leyó millones de libros, artículos y guías, pero está **encerrada en un cuarto sin ventanas, sin reloj y sin celular**. La única forma de comunicarte con ella es pasarle una **hoja escrita por debajo de la puerta**; ella la lee, escribe una respuesta en otra hoja y te la devuelve por la misma ranura.
        
    - Por eso puede explicarte cómo funciona un volcán o recomendarte una estrategia para un videojuego, pero **no puede ver si está lloviendo afuera ni mover nada en el mundo real**: solo recibe hojas y devuelve hojas.
        
    - _Importante:_ la persona del cuarto es solo una forma de imaginarlo. **En realidad no hay nadie adentro**: son miles de millones de números haciendo cálculos (lo verás en el Módulo 2).
        

> **Ojo con el nombre:** Cuando usas una **aplicación de chat con IA** en un celular o computadora, la pantalla se parece a WhatsApp, pero **no estás hablando con una persona**. La pantalla es solo la **ranura de la puerta** por donde entran y salen las hojas. Detrás de esa pantalla puede haber **solo un LLM** (la persona en el cuarto cerrado) o **un LLM con ayudantes y herramientas** (un Agente, la capa 5). Hoy muchas aplicaciones populares ya son pequeños agentes: buscan en internet, guardan notas sobre ti o se conectan a tu calendario. Por eso el tutor sin internet de la biblioteca no pudo ver el clima, y la aplicación del celular de tu tío sí.
> 
>   

5. **Agente de IA:** Es lo que ocurre cuando **le abres la puerta a esa persona** y construyes un equipo alrededor de ella para que pueda actuar en el mundo real.
    
    - _Uniendo el cuarto cerrado con los videojuegos:_ Ahora la persona del cuarto ya no solo intercambia hojas de papel; afuera de la puerta hay un ayudante con una **mochila de herramientas** (calculadora, buscador de internet, calendario) y una **libreta de apuntes**. Es como pasar de un jugador veterano que leyó toda la enciclopedia del videojuego —pero sin tocar nada— a ese mismo jugador cuando por fin recibe **el control en las manos, el mapa y el inventario** para cumplir una misión completa paso a paso.
        

### Diagrama maestro: el mapa completo

```
  SOFTWARE TRADICIONAL                    INTELIGENCIA ARTIFICIAL (IA)
  (Receta fija)                     +-------------------------------------------+
                                    |  MACHINE LEARNING (Aprende de ejemplos)   |
  [Lo que le das]                   |  +-------------------------------------+  |
         +                          |  |  DEEP LEARNING                      |  |
  [Reglas escritas                  |  |  (Equipo de detectives en niveles)  |  |
   por un humano]                   |  |  +-------------------------------+  |  |
         |                          |  |  |  LLM (Experto en lenguaje)    |  |  |
         v                          |  |  |  "Persona en cuarto cerrado:  |  |  |
  [Resultado                        |  |  |   recibe y devuelve papel"    |  |  |
   siempre igual]                   |  |  +---------------+---------------+  |  |
                                    |  +------------------|------------------+  |
                                    +---------------------|---------------------+
                                                          |  Se conecta como
                                                          |  "cerebro" dentro de:
                                                          v
                                    +-------------------------------------------+
                                    |             AGENTE DE IA                  |
                                    |  "El experto + control, mapa y mochila"   |
                                    |                                           |
                                    |   [LLM] <---> [Ciclo: Pienso -> Actúo     |
                                    |                 -> Observo -> Corrijo]    |
                                    |     |                                     |
                                    |     +---> [Mochila de herramientas]       |
                                    |     |      (Buscador, calculadora, APIs)  |
                                    |     +---> [Memoria / Libreta de apuntes]  |
                                    +-------------------------------------------+
```

## 4. Doble ruta de profundización

### Ruta Exploración (9 a 12 años)

**La prueba de la sorpresa: ¿cómo saber si un programa usa receta o aprende?**

  

Cuando uses una aplicación o un videojuego, hazte estas dos preguntas rápidas:

  

1. **¿Alguien pudo escribir todas sus reglas a mano?** Si sí —como un semáforo con temporizador, una calculadora o un personaje que repite la misma caminata—, funciona con **receta fija**: una persona pensó cada paso.
    
2. **¿Resuelve algo tan variado que nadie podría escribir todas las reglas, y mejora cuando le dan más ejemplos?** Si te recomienda videos distintos a los de tu amigo según lo que cada uno ha visto, corrige tu ortografía según el contexto o reconoce tu voz aunque hables un poco distinto, está usando **aprendizaje**: sus reglas salieron de muchísimos ejemplos.
    

|**Ejemplo cotidiano**|**¿Qué capa es?**|**Qué puede hacer**|**Qué NO puede hacer solo**|
|---|---|---|---|
|**Calculadora**|Software tradicional|Operaciones exactas al instante.|Entender un problema contado en un cuento.|
|**Recomendador de YouTube**|Machine Learning|Detectar qué temas te interesan.|Escribirte un guion original desde cero.|
|**Aplicación con solo LLM (cuarto cerrado)**|LLM|Explicar temas, resumir y redactar en papel.|Revisar el clima real de hoy o enviar un correo.|
|**Asistente con herramientas y permisos**|Agente de IA|Buscar datos reales, calcular y completar varios pasos.|Actuar sin supervisión humana en decisiones delicadas.|

### Ruta Laboratorio (13 a 16 años)

**Determinismo, probabilidad y cómo se arma un sistema con IA**

  

Desde la ingeniería de software, la frontera entre el software clásico, un LLM y un Agente se entiende con tres ideas clave:

  

- **Determinista vs. Probabilístico:**
    
    - Un programa **determinista** funciona como una **máquina expendedora de jugos** o una fórmula matemática: si presionas el botón `B4`, el mecanismo sigue reglas directas (_"si pasa esto, haz aquello"_ y repeticiones exactas) y **siempre** cae exactamente el mismo jugo, sin sorpresas.
        
    - Un modelo de IA es **probabilístico**: funciona más parecido al **pronóstico del clima** (_"80% de probabilidad de lluvia"_) o a adivinar qué va a pedir tu mejor amigo en los tacos después de verlo pedir carne asada 9 de cada 10 veces. El modelo calcula qué respuesta es **la más probable** según los ejemplos que vio antes; casi siempre acierta en cosas comunes, pero no sigue una regla garantizada al 100% y puede equivocarse. Ojo: ante la misma entrada, un modelo como el filtro de spam da siempre el mismo cálculo. Las respuestas **varían** cuando además se elige al azar entre varias opciones probables, como hacen los LLM al escribir (Módulo 3).
        
- **Por qué no reemplazamos todo con IA:** Si un problema tiene reglas claras y conocidas (calcular impuestos, validar un pago, controlar el inventario de una tienda), el software tradicional determinista es superior: es más rápido, consume una fracción mínima de energía y nunca inventa una respuesta.
    
- **Modelo vs. Sistema (cómo se arma un Agente):** Un LLM por sí solo es un **modelo** aislado (la persona en el cuarto cerrado que recibe un papel con texto y devuelve otro). Un Agente es un **sistema completo** construido alrededor de ese modelo: incluye un **programa coordinador** (como un director de orquesta) que le da acceso controlado a otras aplicaciones mediante **APIs** (conectores o "meseros digitales" que permiten que un programa le pida un dato o una acción a otro, como consultar el clima), lleva una **libreta de progreso** con lo que ya intentó y repite un **ciclo de prueba y corrección** hasta cumplir el objetivo.
    

## 5. Mito vs. Realidad

|**Mito frecuente**|**Realidad científica**|
|---|---|
|**"IA, aplicación de chat, LLM y Agente significan lo mismo."**|Son piezas y niveles distintos, igual que decir _transporte_, _motor_ y _conductor con GPS_. La **IA** es el campo general; la **aplicación de chat** es solo la pantalla (la ranura de la puerta); un **LLM** es el motor entrenado para el lenguaje (la persona en el cuarto cerrado); y un **Agente** es el sistema completo que conecta ese motor a herramientas externas para ejecutar tareas.|
|**"Si una computadora resuelve algo dificilísimo muy rápido —como ganarte en un juego clásico o hacer cuentas gigantes—, seguro usa IA moderna."**|No necesariamente. El software tradicional basado en reglas fijas puede ser extremadamente rápido y preciso sin aprender nada nuevo. La velocidad no define a la IA; lo que define a la IA moderna es su capacidad de **aprender patrones a partir de ejemplos**.|

## 6. Actividad desconectada (Imprimible — Sin computadora)

### Reto en equipo: _"¿Receta fija, Aprendizaje o Agente?"_

- **Modalidad:** Equipos de 3 a 4 personas (o juego individual con un familiar).
    
- **Duración:** 15 a 20 minutos.
    
- **Materiales mínimos:** Esta hoja impresa y recortada (o las 9 frases copiadas en papelitos), 3 hojas o espacios en la mesa marcados con los títulos:
    
    - **A) Receta fija** _(Software tradicional)_
        
    - **B) Aprende patrones** _(Machine Learning / Deep Learning / LLM)_
        
    - **C) Planea y actúa con herramientas** _(Agente de IA)_
        

#### Instrucciones paso a paso

1. **Reparto (2 min):** Recorten las 9 tarjetas de abajo, revuélvanlas y colóquenlas boca abajo en el centro de la mesa.
    
2. **Clasificación justificada (8 min):** Por turnos, cada integrante toma una tarjeta, la lee en voz alta y propone en qué columna (A, B o C) debe ir. **Regla obligatoria:** antes de soltar la tarjeta, debe explicar _por qué_ usando una pista del mapa (reglas exactas, patrones de ejemplos o uso de herramientas en pasos). Si el equipo no está de acuerdo, votan o la dejan aparte como "caso dudoso".
    
3. **Reto extra para Ruta Laboratorio 13–16 (5 min):** Tomen dos tarjetas que hayan quedado en la columna **B (Aprende patrones)** y respondan en equipo: _¿Qué herramienta externa (conector/API) y qué permiso humano necesitaría ese sistema para convertirse en un Agente (columna C)?_
    
4. **Cierre en plenaria (5 min):** Comparen sus respuestas con la guía de moderación, poniendo especial atención en las tarjetas marcadas con asterisco (`*`), pensadas para debatir fronteras reales.
    

#### Tarjetas recortables (imprimir y cortar por las líneas)

|**Tarjeta 1**|**Tarjeta 2**|**Tarjeta 3**|
|---|---|---|
|**Semáforo con reloj**<br><br>  <br>  <br><br>Cambia de verde a amarillo a los 40 segundos y a rojo a los 5 segundos, sin importar si hay autos o si la calle está vacía.|**Filtro de correo basura**<br><br>  <br>  <br><br>Analiza miles de correos marcados antes por usuarios para decidir si un mensaje nuevo parece una estafa o un correo normal.|**Asistente de viaje autónomo**<br><br>  <br>  <br><br>Recibe el presupuesto familiar, consulta precios reales de autobuses en internet, revisa el calendario de vacaciones y propone un itinerario listo para aprobar.|
|**Tarjeta 4**|**Tarjeta 5**|**Tarjeta 6**|
|**Conversor de grados**<br><br>  <br>  <br><br>Toma una temperatura en grados Celsius, la multiplica por 1.8 y suma 32 para mostrar siempre el valor exacto en Fahrenheit.|**Tutor con solo LLM (sin internet)**<br><br>  <br>  <br><br>Te explica paso a paso cómo resolver ecuaciones y te inventa tres ejercicios de práctica, devolviendo texto usando solo lo que aprendió antes (cuarto cerrado).|**Enemigo patrullero (`*`)**<br><br>  <br>  <br><br>En un videojuego, persigue a tu personaje únicamente si te acercas a menos de 5 metros; si te alejas, regresa a su punto inicial.|
|**Tarjeta 7**|**Tarjeta 8**|**Tarjeta 9**|
|**Lector de placas de autos**<br><br>  <br>  <br><br>Observa fotografías de cámaras de tránsito con lluvia, sombra o ángulos inclinados y deduce qué letras y números tiene cada matrícula.|**Asistente programador con pruebas**<br><br>  <br>  <br><br>Lee un error en un proyecto de software, edita un archivo de código, ejecuta pruebas automáticas, observa si falló y vuelve a corregir hasta que funcione.|**Reloj despertador "inteligente" (`*`)**<br><br>  <br>  <br><br>Una tienda lo vende con el logo de "IA", pero en su manual solo permite programar una hora fija para sonar de lunes a viernes a las 6:30 AM.|

#### Guía rápida de cierre y clave para quien modera

- **Columna A — Receta fija (Software tradicional):** Tarjetas **1, 4, 6 y 9**.
    
    - _Nota clave sobre la Tarjeta 6 (`*`):_ Muchos chicos ponen al enemigo del videojuego en IA porque "persigue". Es una excelente oportunidad para mostrar que una regla directa (_"si la distancia es menor a 5 metros, entonces avanzar"_) parece "lista", pero sigue siendo una receta fija programada a mano.
        
    - _Nota clave sobre la Tarjeta 9 (`*`):_ Sirve para introducir pensamiento crítico frente a la publicidad engañosa (_AI washing_): que un producto diga "IA" en la caja no significa que aprenda ni que tome decisiones.
        
- **Columna B — Aprende patrones (ML / DL / LLM):** Tarjetas **2, 5 y 7**.
    
    - _Tarjetas 2 y 7_ son ejemplos claros de Machine Learning y Deep Learning (clasificación y visión por computadora con detectives en niveles). _Tarjeta 5_ es un **LLM**: genera explicaciones nuevas por patrones de lenguaje, pero sigue dentro del cuarto cerrado (sin herramientas externas).
        
- **Columna C — Planea y actúa con herramientas (Agente de IA):** Tarjetas **3 y 8**.
    
    - Ambas combinan un objetivo abierto, herramientas reales (buscador/calendario en la 3; editor/ejecutor de pruebas en la 8) y un ciclo de prueba y corrección. En la Tarjeta 3 conviene destacar que el agente _propone para aprobación humana_ antes de comprar.
        

## 7. Comprobación de criterio

Responde estas tres situaciones pensando en lo que viste en el mapa (no hace falta memorizar definiciones):

  

1. **¿Qué pasaría si tu escuela quisiera crear una app para calcular el promedio final de calificaciones de 500 estudiantes?** ¿Conviene programarla con software tradicional (receta fija) o entrenar un modelo de Deep Learning? Explica tu decisión.
    
2. **¿Qué pasaría si le pides a un LLM aislado (la persona en el cuarto cerrado sin herramientas):** _"Revisa cuánta batería le queda a mi celular y activa el modo ahorro si tiene menos de 20%"_? ¿Por qué no puede hacerlo y qué componente le faltaría para lograrlo?
    
3. **¿Qué pasaría si un amigo te dice:** _"Todos los programas de Machine Learning son LLMs"_? ¿Tiene razón o lo está diciendo al revés? Usa un ejemplo del módulo para explicárselo.
    

### Retroalimentación explicada

- **Respuesta 1:** Conviene usar **software tradicional**. Calcular promedios tiene una fórmula matemática exacta y requiere 100% de precisión (como una máquina expendedora que siempre da el resultado esperado). Usar un modelo probabilístico aquí sería más lento, gastaría más energía y correría el riesgo de equivocarse en un número.
    
- **Respuesta 2:** No puede hacerlo porque un LLM aislado solo recibe y devuelve texto dentro de su cuarto cerrado; no tiene acceso al sistema de tu teléfono. Para lograrlo necesitaría convertirse en un **Agente** con un programa coordinador conectado a herramientas del dispositivo (conectores para leer la batería y activar el modo ahorro, con tu permiso).
    
- **Respuesta 3:** Lo está diciendo al revés. Los LLMs son un tipo específico **dentro** del Deep Learning y el Machine Learning, especializado en lenguaje. Existen muchos sistemas de Machine Learning que no son LLMs, como un filtro de correo basura, el recomendador de música o un lector de placas vehiculares.
    

## 8. Fuentes científicas y créditos

### Referencias base

- LeCun, Y., Bengio, Y., & Hinton, G. (2015). Deep learning. _Nature_, 521(7553), 436–444. https://doi.org/10.1038/nature14539
    
- Mitchell, T. M. (1997). _Machine Learning_. McGraw-Hill.
    
- Russell, S., & Norvig, P. (2020). _Artificial Intelligence: A Modern Approach_ (4.ª ed.). Pearson.
    
- Searle, J. R. (1980). Minds, brains, and programs. _Behavioral and Brain Sciences_, 3(3), 417–424. https://doi.org/10.1017/S0140525X00005756
    
- Touretzky, D., Gardner-McCune, C., Martin, F., & Seehorn, D. (2019). Envisioning AI for K-12: What should every child know about AI? _Proceedings of the AAAI Conference on Artificial Intelligence_, 33(01), 9795–9799. https://doi.org/10.1609/aaai.v33i01.33019795
    
- UNESCO. (2024). _AI competency framework for students_ (F. Miao & K. Shiohira, Autores). https://doi.org/10.54675/JKJB9835
    
- Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2023). ReAct: Synergizing Reasoning and Acting in Language Models. _International Conference on Learning Representations (ICLR)_. https://arxiv.org/abs/2210.03629

### Nota de transparencia editorial

Este Recurso Educativo Abierto fue concebido, estructurado y validado por el autor bajo un enfoque de divulgación científica accesible para niñas, niños y jóvenes. Para la redacción inicial y el refinamiento de analogías didácticas se utilizaron herramientas de IA generativa como apoyo editorial, siendo todo el contenido conceptual, pedagógico y bibliográfico revisado y aprobado bajo responsabilidad humana.

