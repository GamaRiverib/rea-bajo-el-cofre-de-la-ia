---
id: "m03"
tipo: "modulo"
numero: 3
titulo: "Adivina la siguiente pieza: la IA en acción"
slug: "03-adivina-la-siguiente-pieza"
actividad: "m3-marcatextos-y-arbol-dado"
---

## 1. Ficha catalográfica
|**Campo**|**Detalle**|
|---|---|
|**Autor**|José Gamaliel Rivera Ibarra|
|**Autoría**|Investigador independiente · [gamarivera.dev](https://gamarivera.dev)|
|**Versión y fecha**|v1.0.0 — Diciembre de 2026|
|**Público objetivo**|Niñas, niños y jóvenes de 9 a 16 años (Ruta Exploración: 9–12 años / Ruta Laboratorio: 13–16 años). También útil para personas adultas sin formación técnica que quieran entender la IA.|
|**Duración estimada**|45 a 50 minutos (en aula, taller o casa; sin requerir computadora)|
|**Objetivo de aprendizaje**|Comprender qué ocurre dentro de un Modelo de Lenguaje en los segundos en que responde una pregunta (inferencia), explicando cómo corta el texto en piezas, usa el contexto, calcula probabilidades y construye su respuesta paso a paso.|
|**Palabras clave**|Inferencia, Tokens, Mecanismo de atención, Probabilidad, Temperatura, Ventana de contexto, Modelos de lenguaje, REA.|
|**Licencia abierta**|Creative Commons Atribución-CompartirIgual 4.0 Internacional (**CC BY-SA 4.0**). Se permite copiar, adaptar y compartir citando la autoría y manteniendo la misma licencia.|
|**Identificador y fuente**|**DOI:** `10.5281/zenodo.XXXXXXX` (pendiente de reservar) · **Fuente editable:** [github.com/GamaRiverib/rea-bajo-el-cofre-de-la-ia](https://github.com/GamaRiverib/rea-bajo-el-cofre-de-la-ia)|

> **Cita sugerida:** Rivera Ibarra, J. G. (2026). _Adivina la siguiente pieza: la IA en acción_ (v1.0.0). Serie _Bajo el cofre de la IA_, Módulo 3. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX · Licencia CC BY-SA 4.0.
> 
>   

## 2. Situación disparadora

En el Módulo 2 vimos cómo se entrena un LLM ajustando miles de millones de perillas hasta que quedan congeladas y listas para entrar al cuarto cerrado. Ahora imagina que abres una aplicación de chat con IA (la ranura de la puerta) y notas tres cosas muy curiosas:

  

1. Le escribes una pregunta y la respuesta **no aparece toda de golpe** como cuando cargas una página web; las palabras van saliendo una tras otra, como si alguien estuviera tecleando rápido al otro lado.
    
2. Copias exactamente la misma pregunta en una conversación nueva y el LLM te responde con **palabras ligeramente diferentes**, aunque le preguntaste lo mismo.
    
3. Al principio de una plática muy larga le pediste: _"Explícame todo como si fueras un capitán pirata"_. Durante varios minutos cumple muy bien, pero media hora después, tras muchos mensajes, de repente **olvida la regla** y vuelve a hablar normal.
    

Nada de esto es casualidad ni un capricho de la máquina. Estas tres pistas revelan exactamente cómo trabaja el LLM dentro del cuarto cerrado cuando le toca responder.

  

**La pregunta de este módulo:** ¿Qué pasa exactamente dentro de la IA en los pocos segundos entre que presionas "Enviar" y aparece su respuesta en la pantalla?

  

## 3. La idea en claro

Si el **entrenamiento** (Módulo 2) fue la etapa de práctica y gimnasio, el momento en que tú haces una pregunta y el modelo te contesta se llama **inferencia**: es la "hora del partido". Durante la inferencia, las perillas ya están congeladas; el LLM no está aprendiendo nada nuevo, solo está usando lo que ya aprendió para armar una respuesta.

  

### La analogía central: el autocompletado del celular en versión gigante

Cuando escribes un mensaje en un celular y tecleas _"El portero atajó el..."_, arriba del teclado aparecen tres sugerencias rápidas: `penal`, `balón`, `tiro`.

  

Un LLM hace exactamente ese mismo truco, pero elevado a una escala extraordinaria y equipado con **tres herramientas internas**: una caja de piezas de LEGO, un marcatextos invisible y una ruleta de creatividad.

  

### Los 5 pasos que ocurren cada vez que el LLM responde

#### Paso 1: Cortar tu mensaje en piezas de LEGO (_Tokens_)

Las computadoras no entienden letras; solo hacen operaciones con números. Por eso, lo primero que hace el sistema es cortar tu mensaje en pedacitos llamados **tokens** y cambiar cada pedacito por un número.

  

- Un token puede ser una palabra corta (`sol`), un pedazo de una palabra larga (`compu` + `tadora`), un signo de interrogación (`¿`) o un espacio.
    
- _Imagínalo así:_ Desarma tu mensaje en piezas de LEGO numeradas para poder meterlas en la máquina.
    

#### Paso 2: Pasar el marcatextos mental (_Atención_)

Muchas palabras cambian por completo de significado según las palabras que las rodean. Mira la palabra **banco** en estas dos frases:

  

- _"Me senté en el **banco** del parque a descansar."_
    
- _"Fui al **banco** a guardar mis ahorros."_
    

En lugar de leer cada pieza por separado, el modelo compara cada pieza con todas las demás de tu mensaje y pasa un **marcatextos mental** para conectar las pistas importantes: ilumina _"senté / parque"_ en la primera frase, o _"guardar / ahorros"_ en la segunda. Así entiende a qué tipo de "banco" te refieres antes de contestar.

  

#### Paso 3: Calcular las apuestas (_Probabilidades_)

Con el mensaje ya iluminado por sus pistas, los números pasan a través de todas las perillas entrenadas. Al salir del otro lado, la IA **no produce un párrafo completo**, sino una lista de apuestas (porcentajes) sobre cuál es **la única pieza siguiente** con más sentido.

  

Por ejemplo, después de leer _"El portero atajó el..."_, su lista de apuestas podría verse así (números ilustrativos, inventados para el ejemplo):

  

- `penal` → **52%**
    
- `balón` → **30%**
    
- `tiro` → **12%**
    
- `sombrero` → **0.01%**
    

#### Paso 4: Girar la ruleta de creatividad (_Temperatura_)

Si el modelo eligiera _siempre_ la opción número 1, respondería siempre de forma muy rígida y repetitiva. Por eso existe una perilla de control llamada **temperatura**, que decide qué tan arriesgada es la ruleta al elegir de esa lista:

  

- **Temperatura baja (modo seguro):** Casi siempre elige la opción con mayor porcentaje. Es ideal para matemáticas, resúmenes exactos o programación. Ojo: elegir siempre lo más probable **no garantiza que sea verdad**; con temperatura baja también puede inventar datos (lo verás en el Módulo 6).
    
- **Temperatura alta (modo aventurero):** Le da oportunidad a opciones menos obvias (2.º, 3.º o 4.º lugar). Es genial para inventar cuentos o ideas originales, pero si la subes demasiado empieza a mezclar disparates.
    

#### Paso 5: Pegar la pieza y empezar de nuevo (_Una pieza a la vez_)

Una vez que la ruleta elige **una sola pieza** (por ejemplo, `penal`), el LLM la pega al final de la frase original y **vuelve a repetir los Pasos 2, 3 y 4 desde el principio** para adivinar la pieza siguiente. Observa cómo se construye una idea completa ronda por ronda:

  

```
Ronda 1: "El portero atajó el..."
         Apuestas: [penal 52%] [balón 30%] [tiro 12%]        --> Elige: "penal"

Ronda 2: "El portero atajó el penal..."
         (Ahora sabe que es un penal; cambian las apuestas)
         Apuestas: [en 41%] [y 34%] [con 15%]                --> Elige: "en"

Ronda 3: "El portero atajó el penal en..."
         Apuestas: [el 68%] [la 19%] [los 6%]                --> Elige: "el"

Ronda 4: "El portero atajó el penal en el..."
         Apuestas: [último 49%] [minuto 28%] [aire 9%]       --> Elige: "último"

Ronda 5: "El portero atajó el penal en el último..."
         Apuestas: [minuto 84%] [segundo 11%] [instante 4%]  --> Elige: "minuto"

Ronda 6: "El portero atajó el penal en el último minuto..."
         Apuestas: [. 71%] [del 20%] [y 7%]                  --> Elige: "." y luego [FIN]
```

> **Mira el efecto dominó:** Si en la Ronda 1 la ruleta hubiera elegido **`balón`** en lugar de **`penal`**, la frase probablemente habría tomado otro rumbo (_"El portero atajó el **balón con una sola mano**"_). La IA escribe **una pieza a la vez y no puede borrar** lo que ya puso. Por dentro puede ir "anticipando" hacia dónde va la frase (los investigadores han visto que, al escribir un poema, el modelo ya tiene en mente la palabra que rimará), pero cada pieza que pega cambia las pistas del marcatextos para la siguiente, hasta que la opción ganadora es la señal invisible de **`[FIN]`**.
> 
>   

### Diagrama maestro: el ciclo de la inferencia

```
  TU MENSAJE: "El portero atajó el..."
                  |
                  v
  [1. PIEZAS DE LEGO (Tokens)]
      "El" | "portero" | "atajó" | "el"
                  |
                  v
  +----------------------------------------------------------+
  |  [2. MARCATEXTOS MENTAL (Atención)]                      |
  |      Conecta "portero" + "atajó" -> contexto: fútbol     |
  |                         |                                |
  |                         v                                |
  |  [3. LISTA DE APUESTAS (Probabilidades)]                 |
  |      penal (52%) | balón (30%) | tiro (12%) | ...        |
  |                         |                                |
  |                         v                                |
  |  [4. RULETA DE CREATIVIDAD (Temperatura)]                |
  |      Elige UNA sola pieza -> "penal"                     |
  +-------------------------|--------------------------------+
                            |
                            v
  [5. PEGA LA PIEZA] --> "El portero atajó el penal"
                            |
           +----------------+----------------+
           |                                 |
      ¿Salió [FIN]?                     ¿Todavía no?
           |                                 |
           v                                 v
    Entrega el papel                  Vuelve al Paso 2
    con la respuesta                  con la frase nueva
```

### El cuaderno en tu pantalla vs. la mesa pequeña del cuarto cerrado

Muchos jóvenes se preguntan: _"Si WhatsApp guarda mis mensajes de hace dos años y puedo subir la pantalla para verlos, ¿por qué una IA olvida lo que le dije al principio?"_.

  

La clave está en separar dos lugares distintos:

  

1. **El cuaderno en tu pantalla (la aplicación):** Todos los mensajes de la conversación siguen guardados y visibles en tu celular o computadora si subes el dedo.
    
2. **La mesa de trabajo dentro del cuarto cerrado (la ventana de contexto):** Recuerda que el LLM (Módulo 1) **no conserva recuerdos propios entre un mensaje y otro**. Cada vez que envías un mensaje nuevo, la aplicación arranca las hojas del cuaderno y se las pasa por debajo de la puerta para que el LLM las extienda sobre **su mesa de trabajo**.
    

Esa mesa es enorme (en los modelos actuales caben cientos o miles de hojas), pero tiene dos problemas. Primero, **cuando está muy llena, el LLM presta menos atención a las hojas del medio y del principio**: siguen ahí, pero las "ve borrosas". Segundo, la mesa tiene un tamaño fijo: si la conversación es larguísima, **para poner las hojas nuevas hay que sacar o resumir las más viejas**. En ambos casos, aunque tú todavía veas tu primer mensaje en la pantalla, el LLM puede dejar de tomarlo en cuenta.

  

## 4. Doble ruta de profundización

### Ruta Exploración (9 a 12 años)

**El mapa rápido de los trucos que usa el LLM para contestar**

  

Ahora ya puedes resolver las tres curiosidades del inicio del módulo usando este resumen:

  

|**Truco interno**|**Cómo imaginarlo**|**Qué explica de lo que ves en pantalla**|
|---|---|---|
|**Piezas de LEGO (Tokens)**|Cortar palabras en bloques con número.|Por qué la IA a veces se equivoca al contar letras de una palabra: no ve letras, ve piezas.|
|**Una pieza a la vez (Generación)**|Pegar la pieza elegida y volver a calcular la siguiente.|Por qué la respuesta aparece pedacito por pedacito y no toda de golpe.|
|**Marcatextos (Atención)**|Subrayar pistas que se conectan en la frase.|Cómo distingue entre el _banco_ de sentarse y el _banco_ del dinero.|
|**Ruleta (Temperatura)**|Elegir entre lo más seguro o algo más creativo.|Por qué dos preguntas iguales pueden recibir respuestas algo distintas.|
|**Mesa de trabajo (Contexto)**|Una mesa grande, pero de tamaño fijo, para extender las hojas del chat.|Por qué en pláticas muy largas puede olvidar reglas del comienzo aunque sigan en tu pantalla.|

> **El truco de la hoja de borrador:** Como el LLM solo puede adivinar una pieza a la vez, si le pides resolver un acertijo difícil de un solo golpe suele equivocarse —igual que si te pidieran resolver `47 × 18` en la cabeza sin usar lápiz. Por eso, cuando le pides _"explícalo paso a paso"_ (o en las IAs modernas que muestran su proceso), lo que hace es escribir primero una **hoja de borrador** sobre su mesa de trabajo. Al leer sus propios pasos, le resulta mucho más fácil acertar al final.
> 
>   

### Ruta Laboratorio (13 a 16 años)

**Los conceptos técnicos detrás de una respuesta en segundos**

  

Cada metáfora de la sección anterior corresponde a una pieza clave en la ingeniería de modelos modernos:

  

- **Arquitectura Transformer y Mecanismo de Atención:** Los LLMs actuales se construyen sobre una arquitectura llamada _Transformer_ (presentada en 2017). Su gran avance fue el **mecanismo de atención**: en lugar de leer una frase estrictamente de izquierda a derecha olvidando el principio, procesa muchas piezas en paralelo y calcula matemáticamente qué tanto debe "prestar atención" cada token a los demás para resolver ambigüedades, pronombres y relaciones lejanas en un texto largo. Un detalle técnico: en los LLM que escriben texto (tipo GPT), **cada pieza solo puede mirar a las piezas anteriores** (atención causal). Por eso, cuando la pista aparece después de la palabra ambigua (_"el banco... del parque"_), es al leer _"parque"_ cuando el modelo conecta ambas ideas.
    
- **Generación autorregresiva:** Es el nombre técnico del Paso 5 (el efecto dominó que viste con _"El portero atajó el penal..."_). Significa que la salida que el modelo acaba de generar se vuelve parte de su propia entrada para calcular el paso siguiente. Como el modelo **no puede volver atrás a borrar** una palabra que ya escribió en pantalla, un mal arranque en las primeras palabras puede arrastrar toda la respuesta hacia un error.
    
- **Sin memoria permanente (_stateless_) y Ventana de Contexto:** Un LLM en inferencia funciona como una calculadora muy sofisticada: no guarda estado interno entre una petición y otra. La ilusión de "conversación continua" la crea la aplicación enviando de nuevo el historial dentro de la **ventana de contexto** (la mesa de trabajo, medida en miles o cientos de miles de tokens). Cuanto más llena esté esa mesa, más trabajo de cálculo requiere cada nuevo token.
    
- **Cadena de razonamiento paso a paso:** Como el modelo solo calcula un token a la vez, pedirle de golpe la respuesta final a un problema difícil de matemáticas o lógica suele hacerlo fallar. Para superar esto, los modelos modernos de razonamiento generan primero un **borrador oculto** (una cadena de pasos intermedios donde descomponen el problema y verifican sus propias cuentas) antes de mostrarte la respuesta final.
    

## 5. Mito vs. Realidad

|**Mito frecuente**|**Realidad científica**|
|---|---|
|**"La IA ya tiene escrita toda su respuesta en secreto antes de mostrarla, y la presenta palabra por palabra solo para imitar a un humano tecleando."**|Falso. El LLM va construyendo su respuesta **una pieza (token) a la vez**, y cada pieza que aparece en pantalla es el resultado de una ronda completa de cálculo sobre todo lo escrito hasta ese instante. Por dentro puede ir anticipando hacia dónde quiere llegar, pero la respuesta no existe completa hasta que termina de escribirla.|
|**"Si le pregunto exactamente lo mismo dos veces y me contesta diferente, significa que cambió de opinión o que ya aprendió algo nuevo."**|No cambió de opinión ni modificó sus perillas. La diferencia ocurre porque la **temperatura** (la ruleta de probabilidades) introduce una pequeña dosis de azar controlado al elegir entre las palabras mejor calificadas, y basta con cambiar una sola palabra al inicio para que el efecto dominó lleve el resto del texto por otro camino.|

## 6. Actividad desconectada (Imprimible — Sin computadora)

### Reto en dos rondas: _"El marcatextos y el árbol de historias"_

- **Modalidad:** 2 o más equipos de 3 a 4 personas compitiendo en paralelo (o en familia con dos hojas).
    
- **Duración:** 20 minutos (8 minutos para la Ronda 1 + 12 minutos para la Ronda 2).
    
- **Materiales mínimos:** Esta hoja impresa, un marcatextos o lápiz de color, y **un dado normal de 6 caras** por equipo (si no tienen dado, escriban los números del 1 al 6 en papelitos doblados dentro de un vaso).
    

#### Ronda 1 (8 min): _"Detective de pistas"_ — Simula el mecanismo de atención

**Cómo se juega:**

Cada frase de abajo contiene una palabra en **negritas** que tiene dos significados completamente distintos. En equipo, lean cada pareja de frases y **subrayen con color** las 2 o 3 palabras que sirven de pistas (como el marcatextos mental del LLM) para descubrir el significado real.

  

1. **Gato**
    
    - A) _"El **gato** se subió al techo maullando porque vio un pájaro."_ → Significado: `______________`
        
    - B) _"Tuvimos que usar el **gato** de la cajuela para levantar el coche y cambiar la llanta ponchada."_ → Significado: `______________`
        
2. **Vela**
    
    - A) _"Cuando se fue la luz, encendimos una **vela** de cera sobre la mesa."_ → Significado: `______________`
        
    - B) _"El viento fuerte infló la **vela** blanca y el barco avanzó mucho más rápido."_ → Significado: `______________`
        
3. **Planta**
    
    - A) _"No olvides regar la **planta** de la ventana para que no se sequen sus hojas."_ → Significado: `______________`
        
    - B) _"Después de caminar cinco kilómetros me dolía mucho la **planta** del pie izquierdo."_ → Significado: `______________`
        
4. **Llama**
    
    - A) _"Durante nuestro viaje por los Andes fotografiamos una **llama** comiendo pasto."_ → Significado: `______________`
        
    - B) _"Ten cuidado al acercar el papel a la **llama** de la estufa."_ → Significado: `______________`
        

#### Ronda 2 (12 min): _"El árbol de historias con dado"_ — Simula generación autorregresiva y temperatura

Dos o más equipos van a actuar como LLMs respondiendo al **mismo inicio exacto**, construyendo la historia en **3 niveles seguidos**. Fíjense cómo lo que salga en el Nivel 1 **cambia por completo las opciones coherentes** de los Niveles 2 y 3.

  

> **Inicio común para todos los equipos:** _"Al abrir la mochila misteriosa, Sofía encontró..."_
> 
>   

##### Nivel 1 — Todos los equipos lanzan el dado (1 al 6)

El número decide qué encontró Sofía **y a qué ruta salta el equipo** en los niveles siguientes:

  

|**Dado**|**Opción elegida**|**Ruta para los Niveles 2 y 3**|
|---|---|---|
|**1**|un mapa antiguo|Pasar a la **Ruta A (Aventura)**|
|**2**|un pergamino enrollado|Pasar a la **Ruta A (Aventura)**|
|**3**|un robot diminuto|Pasar a la **Ruta B (Tecnología)**|
|**4**|un reloj futurista|Pasar a la **Ruta B (Tecnología)**|
|**5**|un cachorro curioso|Pasar a la **Ruta C (Mascota)**|
|**6**|un gatito travieso|Pasar a la **Ruta C (Mascota)**|

##### Nivel 2 — Cada equipo lanza el dado usando SOLO la columna de su ruta

|**Dado**|**Ruta A (Aventura)**|**Ruta B (Tecnología)**|**Ruta C (Mascota)**|
|---|---|---|---|
|**1**|que marcaba una cruz en el patio|que proyectó un holograma azul|que saltó de inmediato al escritorio|
|**2**|que señalaba un rincón de la biblioteca|que escaneó todo el salón|que empezó a olfatear las loncheras|
|**3**|que escondía un acertijo en la esquina|que mostró un mensaje en código|que corrió detrás de una pelota roja|
|**4**|que dibujaba un túnel bajo la escuela|que emitió un pitido misterioso|que se escondió debajo de una silla|
|**5**|que mostraba unas coordenadas exactas|que encendió una pantalla secreta|que miró a todos moviendo las orejas|
|**6**|que brillaba con un sello dorado|que pidió recargar su energía|que caminó directo hacia la maestra|

##### Nivel 3 — Último lanzamiento en la columna de cierre de su misma ruta

|**Dado**|**Cierre Ruta A (Aventura)**|**Cierre Ruta B (Tecnología)**|**Cierre Ruta C (Mascota)**|
|---|---|---|---|
|**1**|y los guio hasta una cápsula del tiempo.|y les reveló cómo reparar la computadora.|y terminó ganándose el cariño del grupo.|
|**2**|y los llevó a un cofre con fotos viejas.|y activó un mapa estelar en el techo.|y se volvió la mascota oficial del recreo.|
|**3**|y reveló el escondite de una llave antigua.|y tradujo las notas de una científica.|y provocó las risas de toda la clase.|
|**4**|y les dio la pista para ganar un tesoro.|y abrió un reto lógico para continuar.|y se quedó dormido sobre una mochila.|
|**5**|y mostró dónde había un fósil enterrado.|y avisó que venía una tormenta solar.|y ayudó a localizar a su dueño en el patio.|
|**6**|y los invitó a un club secreto de lectura.|y apagó las luces para mostrar un secreto.|y logró que todos olvidaran el examen.|

**Anoten su historia final y compárenla en voz alta con los demás equipos:**

  

> _"Al abrir la mochila misteriosa, Sofía encontró `________________________` `____________________________________` `____________________________________`"_
> 
>   

> **Variante opcional — Prueba de Temperatura (5 min extra):** Jueguen una segunda vuelta donde la mitad de los equipos usa **Temperatura Baja (modo seguro)** (si cae 1, 2, 3 o 4 siempre eligen la fila **#1**; si cae 5 o 6 eligen la fila **#2**) y la otra mitad usa **Temperatura Alta (modo aventurero)** (usan libremente todas las filas del 1 al 6). Comparen cuántas historias repetidas salen en cada grupo.
> 
>   

#### Guía rápida de cierre y clave para quien modera

- **Cierre de la Ronda 1 (Atención):** Resalta que ninguna palabra tiene un significado fijo si la miras sola. En _gato_ (A: _techo, maullando, pájaro_ vs. B: _cajuela, levantar el coche, llanta_), las pistas pueden estar **antes o después** de la palabra ambigua; las personas, al leer la frase completa, conectamos todas. Para Ruta Laboratorio: un LLM que escribe solo mira hacia atrás, así que conecta las pistas en el momento en que aparecen.
    
- **Cierre de la Ronda 2 (Efecto dominó y variación):** Al leer las historias de todos los equipos, destaca dos hallazgos clave:
    
    1. **Generación autorregresiva:** Quien sacó un _gatito_ en el Nivel 1 nunca vio opciones de _hologramas_, porque cada elección condicionó qué opciones eran coherentes en los niveles siguientes.
        
    2. **Respuestas parecidas pero diferentes:** Dos equipos que cayeron en la misma ruta (por ejemplo, _mapa antiguo_ y _pergamino enrollado_) terminan con historias del mismo universo y totalmente coherentes, pero distintas palabra por palabra —exactamente como un LLM cuando le preguntas lo mismo dos veces. Si jugaron la variante de Temperatura, notarán que con Temperatura Baja casi todos los equipos repiten el mismo cuento.
        
- **Reto extra para Ruta Laboratorio (13–16):** Pregunta al grupo: _En la vida real, ¿en cuál de estas dos situaciones configurarías la temperatura cerca de cero y en cuál la subirías un poco: a) un asistente que te ayuda a resumir un tema de biología para un examen, o b) un asistente que te ayuda a inventar nombres originales para tu equipo de deportes?_
    

## 7. Comprobación de criterio

Responde estas tres situaciones aplicando lo que viste sobre tokens, atención, temperatura, mesa de trabajo y hoja de borrador:

  

1. **¿Qué pasaría si usaras un LLM con la temperatura al máximo (modo súper aventurero) para que te ayude a repasar fechas de historia o fórmulas de matemáticas?** ¿Te serviría bien o te causaría problemas? Explica por qué.
    
2. **¿Qué pasaría si platicas durante dos horas seguidas en la misma conversación con una aplicación de IA —cambiando de música a deportes y luego a recetas— y al final le preguntas por un detalle que le contaste en el primer mensaje, pero ya no lo recuerda aunque tú todavía lo veas en tu pantalla?** ¿Significa que el programa se descompuso? ¿Qué ocurrió con la "mesa de trabajo" del cuarto cerrado?
    
3. **¿Qué pasaría si le das a un LLM un acertijo lógico complicado y le pones la regla _"Responde en UNA sola palabra sin explicar nada"_, comparado con pedirle _"Piensa paso a paso antes de dar tu respuesta final"_?** ¿En cuál caso tiene más probabilidades de acertar y por qué?
    

### Retroalimentación explicada

- **Respuesta 1:** Te causaría muchos problemas. Con la temperatura muy alta, la ruleta le da oportunidad a palabras raras o poco probables; en lugar de darte una fecha exacta o una fórmula confiable, el LLM empezaría a mezclar datos y a inventar respuestas disparatadas. Para temas exactos conviene siempre temperatura baja.
    
- **Respuesta 2:** No se descompuso. Aunque el historial completo siga guardado en el cuaderno de tu pantalla, la **ventana de contexto** (la mesa de trabajo dentro del cuarto cerrado) está muy llena: el LLM presta menos atención a las hojas viejas, y si ya no cabían, la aplicación pudo sacarlas o resumirlas. Por eso, en pláticas largas conviene repetir lo importante o empezar una conversación nueva con un resumen.
    
- **Respuesta 3:** Tiene muchas más probabilidades de acertar cuando le pides **pensar paso a paso**. Como el LLM solo genera una pieza (token) a la vez, si lo obligas a soltar la respuesta final en una sola palabra tiene que apostar en un solo intento. Al escribir pasos intermedios, usa esas palabras como una **hoja de borrador** sobre su mesa de trabajo para revisar pistas antes de concluir.
    

## 8. Fuentes científicas y créditos

### Referencias base

- Lindsey, J., Gurnee, W., Ameisen, E., Chen, B., Pearce, A., Turner, N. L., ... & Batson, J. (2025). On the biology of a large language model. _Transformer Circuits Thread_. https://transformer-circuits.pub/2025/attribution-graphs/biology.html
    
- Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F., & Liang, P. (2024). Lost in the middle: How language models use long contexts. _Transactions of the Association for Computational Linguistics_, 12, 157–173. https://doi.org/10.1162/tacl_a_00638
    
- Sennrich, R., Haddow, B., & Birch, A. (2016). Neural machine translation of rare words with subword units. _Proceedings of the 54th Annual Meeting of the Association for Computational Linguistics (ACL)_, 1715–1725. https://doi.org/10.18653/v1/P16-1162
    
- Touretzky, D., Gardner-McCune, C., Martin, F., & Seehorn, D. (2019). Envisioning AI for K-12: What should every child know about AI? _Proceedings of the AAAI Conference on Artificial Intelligence_, 33(01), 9795–9799. https://doi.org/10.1609/aaai.v33i01.33019795
    
- UNESCO. (2024). _AI competency framework for students_ (F. Miao & K. Shiohira, Autores). https://doi.org/10.54675/JKJB9835
    
- Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., & Polosukhin, I. (2017). Attention is all you need. _Advances in Neural Information Processing Systems (NeurIPS)_, 30. https://arxiv.org/abs/1706.03762
    
- Wei, J., Wang, X., Schuurmans, D., Bosma, M., Ichter, B., Xia, F., ... & Zhou, D. (2022). Chain-of-thought prompting elicits reasoning in large language models. _Advances in Neural Information Processing Systems (NeurIPS)_, 35, 24824–24837. https://arxiv.org/abs/2201.11903

### Nota de transparencia editorial

Este Recurso Educativo Abierto fue concebido, estructurado y validado por el autor bajo un enfoque de divulgación científica accesible para niñas, niños y jóvenes. Para la redacción inicial y el refinamiento de analogías didácticas se utilizaron herramientas de IA generativa como apoyo editorial, siendo todo el contenido conceptual, pedagógico y bibliográfico revisado y aprobado bajo responsabilidad humana.