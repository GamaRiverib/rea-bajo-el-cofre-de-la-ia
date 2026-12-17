## Ficha exacta de metadatos para Zenodo (obtención del DOI)

Al crear un nuevo depósito (_New upload_) en **Zenodo**, llena cada campo con los valores siguientes para maximizar la trazabilidad académica (DataCite / OpenAIRE / evidencia SNII):

### Paso previo recomendado: reserva el DOI antes de compilar los PDFs

En el formulario de Zenodo haz clic en **"Reserve DOI"** (botón _Get a DOI now!_) antes de subir los archivos finales. Zenodo te asignará de inmediato el identificador definitivo (`10.5281/zenodo.XXXXXXX`). Con ese número ya reservado, sustitúyelo en la ficha catalográfica de los 7 archivos Markdown, genera los PDFs finales, actualiza el `README.md` y súbelos al depósito antes de presionar **Publish**.

### Campos exactos del formulario de Zenodo

|**Campo en Zenodo**|**Valor exacto para copiar / seleccionar**|
|---|---|
|**Digital Object Identifier (DOI)**|Seleccionar _"No"_ (no tengo DOI previo) → clic en **"Get a DOI now!"** para reservarlo antes de publicar.|
|**Resource type**|**`Lesson`** _(es el tipo oficial de DataCite/Zenodo para Recursos Educativos Abiertos, módulos didácticos y guías de taller; evita usar "Other" si `Lesson` está disponible)._|
|**Title**|`Bajo el cofre de la IA: Serie de Recursos Educativos Abiertos sobre Inteligencia Artificial, LLMs y Agentes para niñas, niños y jóvenes (9 a 16 años)`|
|**Publication date**|`2026-12-XX` _(fecha exacta del día en que publiques)._|
|**Creators**|**Family name:** `Rivera Ibarra`<br><br>  <br><br>**Given name:** `José Gamaliel`<br><br>  <br><br>**Identifier (ORCID):** `[Tu ORCID 0000-000X-XXXX-XXXX]` _(muy importante incluirlo para que se vincule automáticamente a tu perfil ORCID y CVU/RIZOMA)._<br><br>  <br><br>**Affiliation:** `Investigador independiente (gamarivera.dev)` _(opcional: añadir ITSON como segunda afiliación solo si tu contrato lo permite)_|
|**Version**|`1.0.0`|
|**Publisher**|`Zenodo` (valor por defecto; no usar ITSON)|
|**Languages**|`Spanish` (`spa`)|
|**License / Rights**|**`Creative Commons Attribution Share Alike 4.0 International`** (`cc-by-sa-4.0`)|
|**Keywords / Subjects**|`Recursos Educativos Abiertos`, `REA`, `Open Educational Resources`, `OER`, `Inteligencia Artificial`, `Artificial Intelligence`, `Modelos de Lenguaje`, `LLM`, `Agentes de IA`, `AI Agents`, `Alfabetización en IA`, `AI Literacy`, `Educación K-12`, `Pensamiento computacional`, `Actividades desconectadas`, `Divulgación científica`|
|**Additional notes**|`Colección modular 6+1 diseñada bajo el principio de Acceso Universal al Conocimiento (AUC). Todas las actividades son 100% aplicables sin computadora ni conexión a internet. Alineada con el Marco de Competencias en IA para Estudiantes de la UNESCO (2024) y las cinco grandes ideas de AI4K12. Se incluyen archivos fuente editables en Markdown (.md) y versiones listas para impresión (.pdf) en cumplimiento con las 5R de los REA.`|

---

### Texto listo para el campo **Description** de Zenodo

Copia y pega este texto directamente en el editor de _Description_ de Zenodo:

> **Bajo el cofre de la IA (v1.0.0)** es una serie modular **6 + 1** de Recursos Educativos Abiertos (REA) diseñada para introducir a niñas, niños y jóvenes de **9 a 16 años** en los fundamentos técnicos, el potencial científico y los límites éticos de la Inteligencia Artificial moderna, los Modelos de Lenguaje Grandes (LLMs) y los Agentes de IA.
> 
> La colección utiliza una estructura replicable de 8 secciones por módulo, un vocabulario unificado y una **doble ruta pedagógica interna**: _Ruta Exploración_ (9 a 12 años) y _Ruta Laboratorio_ (13 a 16 años). Todas las actividades prácticas siguen un enfoque **100% desconectado (_unplugged_)**, sin requerir computadoras ni internet, para facilitar su adopción en escuelas públicas, clubes de ciencia y familias.
> 
> **Contenido del paquete (7 documentos en Markdown editable y PDF listo para uso + 6 fichas de actividades en blanco y negro):**
> 
> - **Guía +1:** _Guía para docentes y familias: cómo facilitar la serie de IA (9 a 16 años)_ — Guion de sesiones de 50 minutos, pautas de adaptación por edad, rúbrica de evaluación formativa y protocolo para talleres piloto.
>     
> - **Módulo 1:** _¿Receta o aprendizaje? El mapa de la IA_ — Software determinista tradicional frente a Machine Learning, Deep Learning, LLMs y Agentes.
>     
> - **Módulo 2:** _El tablero de perillas: cómo entrena una IA_ — Parámetros, pre-entrenamiento por ensayo y error, ajuste fino supervisado, alineación y sesgo de datos.
>     
> - **Módulo 3:** _Adivina la siguiente pieza: la IA en acción_ — Inferencia, tokenización, mecanismo de atención, generación autorregresiva, temperatura y ventana de contexto.
>     
> - **Módulo 4:** _Del papel a la acción: ¿qué es un Agente de IA?_ — Llamado a herramientas (APIs), memoria externa, ciclo ReAct y supervisión humana (_human-in-the-loop_).
>     
> - **Módulo 5:** _El súper embudo: cómo la IA acelera la ciencia_ — Modelos especializados en biología (AlphaFold), arqueología digital (Vesuvius Challenge / papiros de Herculano) y algoritmos (AlphaDev), destacando la validación experimental humana.
>     
> - **Módulo 6:** _Copiloto, no piloto automático: límites y criterio_ — Alucinaciones, ausencia de comprensión real, adulación (_sycophancy_), sesgos, huella energética, privacidad y uso responsable.
>     
> 
> **Nota de transparencia editorial:** Concebida, estructurada y validada por el autor bajo un enfoque de divulgación científica accesible. Se utilizaron herramientas de IA generativa como apoyo editorial en la redacción inicial y refinamiento de analogías; todo el contenido conceptual, pedagógico y bibliográfico fue revisado y aprobado bajo responsabilidad humana.

### Campos de **Related works** (enlaces verificables)

Añade estas dos entradas en la sección _Related works_ de Zenodo para conectar el depósito con tu repositorio de código y tu sitio profesional:

|**Relation**|**Identifier**|**Scheme**|**Resource type**|
|---|---|---|---|
|**`isSupplementedBy`**|`https://github.com/GamaRiverib/bajo-el-cofre-de-la-ia` _(URL final del repositorio)_|`URL`|`Software`|
|**`isDocumentedBy`**|`https://gamarivera.dev/rea/bajo-el-cofre-de-la-ia` _(o la URL final en tu sitio)_|`URL`|`Other`|

---

### Comunidades sugeridas en Zenodo (_Communities_)

Comunidades verificadas en Zenodo el 17 de diciembre de 2026. Ambas aceptan envíos abiertos y los curadores revisan cada solicitud antes de aceptarla:

| Comunidad | Identificador | Por qué encaja |
| --- | --- | --- |
| [Recursos Educativos Abiertos (REA)](https://zenodo.org/communities/r_e_a/) | `r_e_a` | Comunidad en español para REA propios con licencia Creative Commons (recomiendan CC BY-SA) y aplicación directa en docencia. |
| [Educación Abierta](https://zenodo.org/communities/educacion_abierta/) | `educacion_abierta` | Curada por la Red Argentina de Educación Abierta (AREA); repositorio de recursos educativos abiertos. |

**Descartadas:** no hay comunidades generales de "IA en educación" ni de "divulgación científica" que acepten este tipo de recurso. `ai_edu` solo admite materiales del grupo GRIAL; `aige` es de investigación sobre educación general en IA; las de divulgación son revistas que solo publican sus propios artículos.

- **Comunidad propia:** crear una comunidad para agrupar todos tus futuros REA de _gamarivera.dev_.
    

### Qué archivos subir exactamente al depósito de Zenodo

Para que cualquier evaluador o docente pueda previsualizar el material directamente desde el navegador de Zenodo **sin tener que descomprimir un ZIP**, sube:

1. **`serie-completa-bajo-el-cofre-de-la-ia-v1.0.0.pdf`** (suelto, como primer archivo, para que el visor integrado de Zenodo lo muestre de inmediato en la página del DOI).
    
2. **`bajo-el-cofre-de-la-ia-v1.0.0-paquete-completo.zip`** (conteniendo las tres carpetas `fuentes-editables/`, `pdf-lectura/` y `pdf-actividades-bn/`, más `README.md`, `LICENSE` y `CITATION.cff`).