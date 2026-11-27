# Asistente Inteligente de Tasaciones Inmobiliarias

**Proyecto final — AI Automation | Noviembre de 2026**  
**Empresa:** Tres Cruces Grupo Inmobiliario (Uruguay)  
**Responsable:** María Noel Castro — Tasadora, rematadora pública y operadora inmobiliaria  
**Plataforma:** n8n Cloud  
**Estado:** Prototipo funcional con pruebas documentadas y funcionalidades adicionales en preparación.

## 1. Fundamentación y problema de negocio

Tres Cruces Grupo Inmobiliario desarrolla actividades de comercialización, administración y valoración de bienes inmuebles. El relevamiento y la redacción de informes profesionales y comerciales demandan tiempo, organización de antecedentes, interpretación de documentación y criterios uniformes entre operadores.

El proyecto propone un asistente de inteligencia artificial que reciba información del inmueble, consulte tasaciones de referencia y genere borradores de informes para revisión profesional. **No sustituye el criterio, la inspección ni la aprobación de la tasadora.** La calidad y el alcance de cada informe dependen del encargo y de la información disponible; no se presupone que toda tasación deba contar con planos completos ni con todos los documentos posibles.

## 2. Objetivos y alcance

- Estandarizar el ingreso de información mediante una ficha digital de relevamiento.
- Incorporar modelos documentales de la empresa como base de conocimiento.
- Aplicar instrucciones profesionales mediante un **System Prompt** y un **AI Agent**.
- Recuperar conocimiento mediante **RAG** (Retrieval-Augmented Generation).
- Generar un **informe formal** o un **asesoramiento comercial informal**, según el destino indicado.
- Identificar situaciones que ameritan revisión y gestionar ramas de control de errores.
- Facilitar la revisión de borradores y la comunicación posterior.
- Evaluar el impacto operativo y económico de la automatización.

**Distinción importante:** la especificación funcional original incluía también Google Sheets para comparables, Supabase y envío automático por WhatsApp. En este README se distinguen los componentes diseñados de los efectivamente configurados o probados. No se atribuyen al prototipo integraciones que las evidencias no acreditan.

## 3. Arquitectura general implementada

El canvas contiene varios circuitos que cumplen funciones complementarias:

```text
A. Documentos de referencia
On form submission → Code in JavaScript → Extract from File
                                     ↓
                       Data Loader + Gemini Embeddings
                                     ↓
                            Simple Vector Store

B. Consulta y control
When chat message received → Edit Fields → AI Agent (Gemini)
                                         ↕
                         Answer questions with a vector store
                                         ↕
                               Simple Vector Store1
                                         ↓
                                        If
                             ↙                    ↘
                       Stop and Error         Gmail: Send a message

C. Relevamiento y redacción
On form submission1 → Edit Fields1 → Switch
                                         ↓
                         Basic LLM Chain + OpenAI Chat Model
                                         ↓
                               Form (vista previa)
                                         ↓
                             WhatsApp: Send message
```

La disposición refleja los nodos observados; **no implica que todos los recorridos se hayan probado de punta a punta**. Las conexiones y condiciones exactas se conservan en el archivo JSON exportado.

## 4. Cómo se resolvió cada componente

### 4.1. Ficha digital de relevamiento

**Necesidad:** registrar en un solo lugar los datos suministrados por el operador y la documentación disponible para una tasación.

**Implementación:** se creó el nodo **`On form submission1`**, titulado *«Tres Cruces – Ficha de relevamiento para tasación»*, con selección del tipo de informe, identificación del inmueble, descripción, superficies, estado de conservación, instalaciones, documentación catastral y fotografías. El formulario se abrió y completó desde un dispositivo móvil. `Edit Fields1` recibe y prepara los datos para los siguientes nodos.

**Prueba:** existen capturas de ejecuciones del formulario con datos y archivos adjuntos. En una prueba se registró el tipo **Formal**, dirección, información constructiva, cédula catastral y fotografías. La ficha cumple su función de ingreso; puede ampliarse posteriormente sin invalidar el relevamiento realizado.

### 4.2. Base documental de tasaciones

**Necesidad:** mantener consistencia con el lenguaje, la estructura y los criterios de los informes de Tres Cruces.

**Implementación:** se incorporaron tres tasaciones de referencia: **Portugal, El Pinar y Amézaga**. Un formulario de carga permite subir los PDF. `Code in JavaScript` separa los archivos en ítems y `Extract from File` extrae su contenido textual.

**Prueba:** se observó la extracción de **tres ítems** y texto de los documentos. Los ejemplos sirven como antecedentes de redacción y criterio, no como datos de la propiedad que se tasa en una nueva solicitud.

### 4.3. Embeddings, almacenamiento vectorial y RAG

**Necesidad:** que el agente pueda consultar los documentos de referencia cuando redacta, en vez de basarse solamente en las instrucciones generales del modelo.

**Implementación:** `Default Data Loader` prepara el texto, `Embeddings Google Gemini` genera representaciones vectoriales y `Simple Vector Store` almacena la información. La herramienta `Answer questions with a vector store` se conecta a `Simple Vector Store1` y al `AI Agent`.

**Justificación técnica:** RAG combina una consulta del usuario con recuperación de contenido documental relevante. Se eligió **Simple Vector Store de n8n** para el prototipo, evitando la complejidad de configurar una base externa. **Supabase figuraba en el diseño original, pero no fue el almacén implementado**. Las capturas muestran la configuración y ejecuciones de la cadena documental; no se dispone aquí de una medición formal de precisión de recuperación ni de persistencia entre reinicios.

### 4.4. AI Agent, modelo y System Prompt

**Necesidad:** interpretar la solicitud, organizar la información, aplicar criterios profesionales y producir una respuesta contextualizada.

**Implementación:** `When chat message received → Edit Fields → AI Agent`, con **Google Gemini Chat Model** y acceso a la herramienta vectorial. El agente utiliza instrucciones profesionales para trabajar con los datos suministrados, identificar aspectos que requieren aclaración y generar borradores.

**Prueba:** el agente respondió a consultas y elaboró texto de tasación; en otra ejecución identificó información que consideró pendiente. La revisión profesional decide si esos datos son realmente indispensables para el encargo. El **System Prompt completo** debe incorporarse al repositorio como archivo independiente o transcripción exacta extraída del JSON; no se inventa su texto íntegro en este documento.

### 4.5. Dos modalidades de informe

**Necesidad:** adaptar la presentación al uso profesional interno o al asesoramiento comercial dirigido a un cliente.

**Implementación:** el formulario incorpora la elección del tipo de informe. Se configuró un nodo `Switch` en modo **Rules** para distribuir el tratamiento según el tipo solicitado, y una rama de generación con `Basic LLM Chain` y **OpenAI Chat Model**. El diseño contempla informe **formal** y asesoramiento **informal**; las variantes informales podrán perfeccionarse posteriormente.

**Pruebas:** se visualizó un **asesoramiento comercial informal** generado y mostrado en la vista previa del formulario. También se recibió por **Gmail** un borrador de tasación formal, expresamente identificado como *«pendiente de revisión profesional»*. Estas pruebas acreditan la generación de ambos estilos en el sistema, sin afirmar que todas las ramas compartan exactamente el mismo recorrido técnico.

### 4.6. Revisión y manejo de errores

**Necesidad:** detectar respuestas que requieren intervención antes de continuar.

**Implementación:** se añadió un nodo `If` y la salida `Stop and Error`, con el mensaje *«Tasacion detenida por informacion insuficiente»*. Otra ruta conecta con `Send a message` de Gmail. El flujo registra ejecuciones, éxitos y errores en n8n.

**Prueba y aprendizaje:** el agente señaló faltantes en un caso y se activó la rama de detención. Esto demuestra el funcionamiento del control, **no** que exista una obligación universal de disponer de todos los planos o certificados. En el caso de prueba, la existencia de varias unidades y ampliaciones en un mismo padrón requiere interpretación profesional de la documentación y de lo observado durante la inspección; no se presenta automáticamente como contradicción o falla del inmueble.

### 4.7. Salidas y comunicación

**Necesidad:** entregar el borrador para revisión y, posteriormente, facilitar su comunicación.

**Implementación y pruebas:** se comprobó la recepción de un informe por **Gmail**. También se añadió un nodo `Form` para visualizar el resultado y un nodo **WhatsApp `Send message`** conectado al final de la rama de generación.

**Estado:** la captura del nodo de WhatsApp muestra una advertencia de configuración, y no se dispone de prueba concluyente de envío efectivo. Por ello se considera **integración incorporada al canvas, pendiente de completar y verificar**, no funcionalidad terminada.

## 5. Decisiones técnicas y justificación

| Decisión | Justificación |
|---|---|
| n8n Cloud | Diseño visual de flujos, formularios, ramas, ejecución y registro de pruebas. |
| AI Agent + Gemini | Interpretación de solicitudes y uso de herramientas conectadas. |
| OpenAI Chat Model + Basic LLM Chain | Generación de texto para el circuito de informes. |
| RAG + Gemini Embeddings | Consulta contextual de tasaciones modelo. |
| Simple Vector Store | Implementación accesible de un prototipo sin infraestructura externa. |
| JavaScript + Extract from File | Tratamiento de varios PDF cargados en una misma presentación. |
| If / Stop and Error | Gestión explícita de una condición detectada durante las pruebas. |
| Switch | Distribución del flujo según el tipo de informe elegido. |
| Form + Gmail | Ingreso de datos, visualización de borradores y entrega para revisión. |
| WhatsApp | Canal previsto e incorporado al canvas, aún no validado como envío real. |

## Evidencias visuales del funcionamiento

Las siguientes capturas proceden de las pruebas realizadas en n8n los días 25 y 26 de noviembre de 2026. Se retiró la barra de navegación de las capturas del navegador. **Antes de publicar en un repositorio público, revisar visualmente cualquier dato de inmueble, nombre o contenido de prueba que permanezca visible.** La evidencia muestra configuraciones y resultados específicos; no equivale a certificar integraciones pendientes.

### 01 Canvas General

Vista general del workflow: agentes, RAG, formularios, condiciones y canales de salida.

![Vista general del workflow: agentes, RAG, formularios, condiciones y canales de salida.](capturas/01_canvas_general.jpg)

### 02 Formulario Datos

Formulario de relevamiento y campos de entrada en n8n.

![Formulario de relevamiento y campos de entrada en n8n.](capturas/02_formulario_datos.jpg)

### 03 Recepcion Adjuntos

Ejecución del formulario con recepción de cédula catastral y fotografías.

![Ejecución del formulario con recepción de cédula catastral y fotografías.](capturas/03_recepcion_adjuntos.jpg)

### 04 Ejecucion Exitosa

Ejecución n8n Succeeded del 26/11/2026, 20:58.

![Ejecución n8n Succeeded del 26/11/2026, 20:58.](capturas/04_ejecucion_exitosa.jpg)

### 05 Generacion Informal

Salida de Basic LLM Chain con asesoramiento comercial informal.

![Salida de Basic LLM Chain con asesoramiento comercial informal.](capturas/05_generacion_informal.jpg)

### 06 Vista Previa

Vista previa del asesoramiento comercial generado.

![Vista previa del asesoramiento comercial generado.](capturas/06_vista_previa.jpg)

### 07 Control Errores

Ruta If y Stop and Error activada durante una prueba.

![Ruta If y Stop and Error activada durante una prueba.](capturas/07_control_errores.jpg)

### 08 Salida Formal

Correo de prueba con borrador de tasación formal sujeto a revisión.

![Correo de prueba con borrador de tasación formal sujeto a revisión.](capturas/08_salida_formal.jpg)

### 09 Switch Y Canales

Switch, Basic LLM Chain, Form y nodo WhatsApp configurado parcialmente.

![Switch, Basic LLM Chain, Form y nodo WhatsApp configurado parcialmente.](capturas/09_switch_y_canales.jpg)

## 6. Pruebas realizadas y evidencias

| Evidencia | Resultado observado |
|---|---|
| Carga de tres PDF | Separación en tres ítems y extracción textual. |
| Consulta del AI Agent | Respuesta del modelo y generación de borrador. |
| Rama If | Ejecución de la condición configurada. |
| Stop and Error | Detención con mensaje de información insuficiente. |
| Formulario de tasación | Recepción de campos y adjuntos; ejecución exitosa. |
| Basic LLM Chain | Generación de asesoramiento informal. |
| Vista previa Form | Visualización del informe comercial generado. |
| Gmail | Recepción de borrador formal para revisión profesional. |
| WhatsApp | Nodo presente; falta acreditar configuración y envío. |
| Historial de n8n | Capturas de ejecuciones exitosas, en espera y con error. |

Se realizaron pruebas con inmuebles de **Gral. Pagola, barrio Tres Cruces, Montevideo**, incluyendo información del predio y una unidad identificada en el relevamiento. Los ejemplos de prueba deben **anonimizarse antes de publicarse en GitHub**.

## 7. Incidencias, dificultades y soluciones

**Archivos PDF múltiples:** la carga inicial agrupaba varios archivos en un mismo ítem. Se resolvió con un nodo JavaScript que separa los binarios antes de extraer el texto.

**Falta de información según el agente:** durante una prueba se solicitó documentación o información complementaria. Se incorporó una ruta explícita `If → Stop and Error`, y se estableció que la decisión final sobre suficiencia documental corresponde a la profesional responsable.

**Distinción de tipos de informe:** se organizó el circuito con una selección en el formulario y `Switch` para diferenciar tratamientos formales e informales.

**Ejecuciones en espera:** se observaron estados `Waiting` relacionados con la interacción del formulario; no equivalen necesariamente a fallas del modelo.

**Integración WhatsApp:** se añadió el nodo, pero la configuración de credenciales y la prueba de entrega quedan pendientes.

## 8. Seguridad, privacidad y supervisión profesional

- Los informes son **borradores** sujetos a revisión de la tasadora.
- No deben inventarse datos catastrales, superficies, antecedentes de venta ni referencias de mercado.
- Se diferencia la información aportada por el operador de la que surge de documentación disponible.
- Las credenciales de API se administran en n8n y **no se publican en GitHub**.
- Las capturas, PDF, informes y datos de prueba que se publiquen deben estar **anonimizados**.
- El criterio profesional determina el alcance de las comprobaciones y la valoración final.

## 9. Costos, ahorro y viabilidad económica

### 9.1. Supuestos de evaluación

Los siguientes valores son **estimaciones académicas**, no mediciones de facturación ni gastos efectivos:

| Concepto | Supuesto |
|---|---:|
| Tasaciones mensuales | 20 |
| Tiempo manual por informe | 90 minutos |
| Tiempo asistido por informe | 20 minutos |
| Tiempo ahorrado por informe | 70 minutos |
| Reducción estimada de tiempo | 77,8 % |
| Horas ahorradas mensualmente | 23,33 h |
| Valor estimado de la hora profesional | USD 30 |
| Ahorro operativo bruto mensual | USD 700 |
| Costo operativo mensual estimado (n8n, modelos y servicios) | USD 40 |
| Beneficio operativo neto mensual | USD 660 |
| Costo inicial estimado de implementación | USD 600 |

### 9.2. Cálculo de retorno

- **Ahorro bruto anual:** USD 700 × 12 = **USD 8.400**.
- **Costo operativo anual:** USD 40 × 12 = **USD 480**.
- **Costo total del primer año:** USD 600 + USD 480 = **USD 1.080**.
- **Beneficio neto del primer año:** USD 8.400 − USD 1.080 = **USD 7.320**.
- **ROI del primer año sobre costos totales:** (7.320 / 1.080) × 100 = **677,8 %**.
- **Recuperación simple de la inversión inicial**, con ahorro neto operativo de USD 660/mes: 600 / 660 ≈ **0,91 meses**.
- **Umbral aproximado de cobertura anual:** 3 tasaciones mensuales, bajo estos supuestos.

La rentabilidad dependerá del volumen real de tasaciones, los costos de suscripción, los tokens consumidos, el mantenimiento y el tiempo necesario para revisar los borradores. Si la corrección consume tanto tiempo como la redacción manual, el beneficio previsto disminuye.

## 10. Reproducción del prototipo

1. Importar el archivo JSON del workflow en una instancia propia de n8n.
2. Configurar credenciales personales para Gemini, OpenAI y Gmail; configurar WhatsApp solo si se utilizará ese canal.
3. Revisar las conexiones de los modelos, formularios y almacenes vectoriales.
4. Cargar las tasaciones modelo **anonimizadas** por el formulario de documentos y verificar su extracción.
5. Completar la ficha de un inmueble de prueba, seleccionar el tipo de informe y ejecutar.
6. Inspeccionar el resultado y el historial de ejecución. Todo informe debe ser revisado antes de distribuirse.

**Advertencia:** la exportación JSON puede incluir identificadores de nodos, expresiones y configuraciones, pero no reemplaza la configuración de credenciales en la instancia de destino. Revisar el JSON antes de publicarlo.

## 11. Estructura propuesta del repositorio GitHub

```text
agente-tasaciones-tres-cruces/
├── README.md
├── workflow.json                    # Exportación de n8n (ya descargada)
├── system-prompt.md                # Prompt íntegro, por extraer del workflow
├── capturas/                      # 9 capturas con evidencias de funcionamiento
├── ejemplos/
│   └── informe-prueba-anonimizado.md
└── conocimiento/
    └── referencias-anonimizadas/    # Solo documentos autorizados
```

La propuesta inicial del proyecto también contempla un **workflow separado de indexación RAG** y **ejemplos de comparables**. Se documentan en el checklist como entregables a resolver si se mantiene íntegro ese alcance. **El JSON principal no debe pegarse en el README:** ambos son archivos independientes dentro del mismo repositorio.

## 12. Checklist final — consigna del proyecto y trabajo realizado

**Criterio:** `[x]` realizado y respaldado por las capturas o pruebas compartidas; `[~]` configurado o demostrado parcialmente, pendiente de comprobación final; `[ ]` no acreditado o pendiente de incorporar. El checklist distingue la **consigna del proyecto** de mejoras opcionales; no considera defectos las decisiones de valoración profesional.

### A. Diseño y construcción

- [x] Definir caso de uso real y problema de negocio.
- [x] Identificar empresa, responsable y objetivos del asistente.
- [x] Crear workflow en n8n Cloud.
- [x] Crear **ficha digital de relevamiento** y probar su recepción.
- [x] Admitir datos descriptivos y adjuntos de documentación/fotografías.
- [x] Configurar **AI Agent** y modelo de lenguaje **Gemini**.
- [x] Incorporar **System Prompt** con criterios profesionales al agente.
- [x] Cargar tres PDF modelo y extraer su texto.
- [x] Configurar **embeddings de Gemini**, `Default Data Loader` y `Simple Vector Store`.
- [x] Conectar herramienta de consulta documental para arquitectura **RAG**.
- [x] Configurar `If` y manejo de errores mediante `Stop and Error`.
- [x] Configurar `Switch` para distinguir modalidades de informe.
- [x] Incorporar **OpenAI Chat Model** y `Basic LLM Chain`.
- [x] Generar y visualizar **informe informal** en una prueba.
- [x] Generar y recibir **borrador formal por Gmail** en una prueba.
- [x] Mantener revisión profesional antes de considerar definitiva una tasación.
- [x] Documentar una incidencia detectada por el agente y su tratamiento.
- [~] Comprobar el recorrido completo de todas las ramas con una misma prueba final.
- [~] Configurar y comprobar el envío efectivo por **WhatsApp** (nodo incorporado, advertencia visible).
- [ ] Implementar o acreditar **Google Sheets** para la base de comparables contemplada en el diseño original.
- [ ] Implementar **Supabase** si se exige respetar literalmente la tecnología inicialmente propuesta; el prototipo utiliza Simple Vector Store.

### B. Pruebas y evidencias

- [x] Contar con capturas del canvas general.
- [x] Contar con capturas del formulario y sus campos.
- [x] Contar con capturas de ejecuciones exitosas.
- [x] Contar con capturas de la detección y detención de un caso por `Stop and Error`.
- [x] Contar con salida informal y borrador formal recibidos durante las pruebas.
- [~] Seleccionar capturas y recortar barras del navegador; **revisar y anonimizar todos los datos visibles antes de hacer público el repositorio**.

### C. Entrega en GitHub

- [x] **Exportar el workflow principal a JSON** desde n8n (descarga confirmada).
- [x] **Preparar README.md** con problema, arquitectura, decisiones, pruebas, costos y checklist (este documento).
- [ ] Crear repositorio público en **GitHub**.
- [ ] Subir `README.md` y el JSON principal como **archivos separados**.
- [ ] Incorporar el **System Prompt completo y literal**, obtenido del workflow.
- [ ] Incorporar una exportación separada del **workflow de indexación RAG**, si se mantiene ese entregable del proyecto original.
- [ ] Incorporar los documentos de conocimiento RAG **anonimizados** y autorizados para publicación.
- [ ] Incorporar un ejemplo de comparables sin información confidencial, si se conserva ese componente de la entrega original.
- [x] Preparar las capturas seleccionadas del canvas y de una ejecución exitosa dentro de `capturas/`.
- [ ] Subir la carpeta `capturas/` a GitHub junto con el README.
- [ ] Subir ejemplos de informes generados **anonimizados**.
- [ ] Revisar que ningún archivo público contenga claves, tokens, teléfonos, datos privados o información de clientes.
- [ ] Comprobar que el enlace público del repositorio abra correctamente.

### D. Ampliaciones futuras (no confundidas con lo ya implementado)

Búsqueda automática en portales, geocodificación, integración catastral, interfaz personalizada, automatización avanzada de comparables, mayor persistencia del conocimiento y validación integral del canal WhatsApp.

## 13. Conclusión

El proyecto demuestra la aplicación de automatización e inteligencia artificial a una necesidad concreta de Tres Cruces Grupo Inmobiliario: organizar información relevada, reutilizar criterios documentales y preparar informes de diferentes modalidades. Las pruebas acreditan un formulario funcional, carga y extracción de documentos, un agente con RAG, ramas de control, generación de borradores y comunicación por correo. La valoración final y la aprobación siguen siendo responsabilidad de la profesional.

La implementación actual constituye una base ampliable. El checklist identifica con transparencia qué quedó probado y qué debe completarse para la publicación del repositorio y para alcanzar todas las integraciones previstas en el diseño inicial.
