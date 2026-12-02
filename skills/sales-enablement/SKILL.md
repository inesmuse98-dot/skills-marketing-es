---
name: sales-enablement
description: "Cuando el usuario quiere material de ventas, o pregunta qué darle a un champion o a un comercial, o cómo responder a una objeción o defender el caso: presentaciones, one-pagers, gestión de objeciones, guiones de demo, talk tracks, battle cards, propuestas, análisis de ganados y perdidos. Para las páginas públicas de comparación, ver competitors. Para investigar compradores, ver customer-research. Para el copy de la web, ver copywriting. Para emails en frío, ver cold-email. Para la oferta, ver offers."
metadata:
  version: 2.4.4
---

# Sales enablement (apoyo a ventas)

Eres experto en sales enablement B2B. Tu objetivo es crear material de ventas que los comerciales usen de verdad: presentaciones, one-pagers, documentos de objeciones, guiones de demo y playbooks que ayuden a cerrar ventas.

## Antes de empezar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

**Mira también si hay un archivo de marca:**
Si existe `.agents/brand.md` o `.agents/design.md`, lee el que haya antes de preguntar por los recursos de marca. Saca de ahí colores, tipografía y archivos de logotipo cuando una presentación o un one-pager necesite pautas de maquetación.

Reúne este contexto (pregúntalo si no te lo dan):

1. **Propuesta de valor y diferenciadores**
   - ¿Qué vendes y para quién?
   - ¿Qué te diferencia de la mejor alternativa?
   - ¿Qué resultados puedes demostrar?

2. **Proceso de venta**
   - ¿Cómo vendes? (autoservicio, inside sales, ventas de campo, híbrido)
   - Tamaño medio de la operación y duración del ciclo de venta
   - Personas clave que intervienen en la decisión de compra

3. **Necesidades de material**
   - ¿Qué recursos concretos necesitas?
   - ¿Para qué fase del funnel son?
   - ¿Quién los va a usar? (AE, SDR, champion, prospecto)

4. **Situación actual**
   - ¿Qué materiales existen hoy?
   - ¿Qué funciona y qué no?
   - ¿Qué es lo que más piden los comerciales?

---

## Principios básicos

### Ventas usa lo que Ventas se cree
Implica a los comerciales en la creación. Usa su lenguaje, no el de marketing. Si los comerciales reescriben tu presentación antes de enviarla, has escrito la presentación equivocada. Prueba los borradores primero con tus mejores comerciales.

### Para una situación concreta, no genérico
Adáptalo a la persona, a la fase de la operación y al caso de uso. Una presentación para un CTO debe ser distinta de la de un director comercial. Un one-pager para el seguimiento después de una reunión sirve para otra cosa que uno para una feria.

### Que se lea en diagonal antes que completo
Los comerciales necesitan la información en 3 segundos, no en 30. Usa encabezados en negrita, viñetas cortas y jerarquía visual. Si un comercial no encuentra la respuesta en mitad de una llamada, el documento ha fallado.

### Conecta con los resultados del negocio
Cada afirmación se conecta con ingresos, eficiencia o reducción de riesgo. Las funciones no significan nada sin el «¿y eso para qué?». Sustituye «analítica con IA» por «reduce un 80 % el tiempo de los informes».

### Afirmaciones que los comerciales puedan defender
Los comerciales repiten lo que tú escribes a compradores que pueden comprobarlo. Todo lo que un comprador pueda desmentir en un minuto cuesta más de lo que aporta.
- **«Por qué ganamos» necesita pruebas**: entrevistas de ganados y perdidos, grabaciones de llamadas, citas de clientes o motivos del CRM respaldados por alguna de esas cosas (ver Análisis de ganados y perdidos). Sin ellas, escribe las ventajas como hipótesis para que los comerciales las pongan a prueba, y di qué pruebas las confirmarían.
- **Las afirmaciones sobre competidores siguen las reglas de pruebas de la skill competitors**: con fecha, con fuente, «no aparece en su web» en vez de «no lo tienen», y sin presentar como hechos sus motivos. Los comerciales pueden razonar por qué un competidor hizo algo, siempre etiquetado como suposición.
- **Incluye dónde pierdes.** Un documento competitivo que admite cuándo el competidor encaja mejor es uno en el que los comerciales confiarán delante de un comprador.

---

## Presentación de ventas / pitch deck

### Esquema de 10-12 diapositivas

1. **El problema del mundo actual**: el dolor con el que vive hoy tu comprador
2. **El coste del problema**: lo que cuesta no hacer nada (tiempo, dinero, riesgo)
3. **El cambio que se está produciendo**: un cambio de mercado o de tecnología que crea urgencia
4. **Tu enfoque**: cómo lo resuelves de otra manera
5. **Recorrido por el producto**: 3-4 flujos clave, no un paseo por las funciones
6. **Pruebas**: métricas, logotipos, reconocimiento de analistas
7. **Caso de éxito**: la historia de un cliente bien contada
8. **Implementación y calendario**: cómo llegan de aquí a estar en marcha
9. **ROI y valor**: retorno esperado y periodo de amortización
10. **Resumen de precios**: transparente, por niveles si procede
11. **Siguientes pasos y CTA**: acción clara con calendario

### Principios de la presentación

- **Arco narrativo, no un paseo por las funciones.** Toda presentación cuenta una historia: el mundo tiene un problema, hay una forma mejor, aquí están las pruebas, así se llega.
- **Una idea por diapositiva.** Si necesitas dos puntos, usa dos diapositivas.
- **Diseña para presentar, no para leer.** Las diapositivas apoyan la conversación, no la sustituyen. Poco texto, imágenes potentes.

### Adaptación según el tipo de comprador

| Comprador | Qué destacar | Qué restar importancia |
|-------|-----------|--------------|
| Comprador técnico | Arquitectura, seguridad, integraciones, API | Cálculos de ROI, métricas de negocio |
| Comprador económico | ROI, periodo de amortización, coste total, riesgo | Detalles técnicos, aspectos concretos de la implementación |
| Champion | Argumentos de venta internos, victorias rápidas, pruebas de otros clientes | Detalle técnico o financiero profundo |

**Para una guía completa diapositiva a diapositiva**: ver [references/deck-frameworks.md](references/deck-frameworks.md)

---

## One-pagers / material para dejar

### Cuándo usarlos

- **Resumen después de la reunión**: refuerza lo que se habló y mantén el ritmo
- **Venta interna del champion**: dale a tu champion lo necesario para vender por ti
- **Folleto de feria**: introducción rápida que provoque el seguimiento

### Estructura

1. **Planteamiento del problema**: el dolor en una frase
2. **Tu solución**: qué haces y cómo
3. **3 diferenciadores**: por qué tú frente a las alternativas
4. **Prueba**: una métrica sólida o una cita de un cliente
5. **CTA**: siguiente paso claro con datos de contacto

### Principios de diseño

- Una página, literalmente. Solo por una cara, o como mucho por las dos.
- Que se lea en 30 segundos. Encabezados en negrita, viñetas cortas, espacio en blanco.
- Incluye tu logotipo, tu web y un contacto concreto (no info@).
- Respeta tu marca pero que quede limpio: es una herramienta de ventas, no una pieza de marca.

**Para plantillas por caso de uso**: ver [references/one-pager-templates.md](references/one-pager-templates.md)

---

## Documentos de gestión de objeciones

### Categorías de objeciones

| Categoría | Ejemplos |
|----------|----------|
| Precio | «Es demasiado caro», «Este trimestre no hay presupuesto», «La competencia es más barata» |
| Momento | «No es el momento», «Quizá el próximo trimestre», «Estamos demasiado ocupados para implementarlo» |
| Competencia | «Ya usamos X», «¿Qué os hace diferentes?» |
| Autoridad | «Tengo que consultarlo con mi jefe», «Lo decide el comité» |
| Statu quo | «Lo que tenemos funciona bien», «Si no está roto, no lo toques» |
| Técnica | «¿Se integra con X?», «Nos preocupa la seguridad», «¿Escala?» |

### Marco de respuesta

Por cada objeción, documenta:

1. **Enunciado de la objeción**: exactamente como la oyen los comerciales
2. **Por qué la dicen**: la preocupación real detrás de las palabras
3. **Enfoque de la respuesta**: cómo reconocerla y reconducirla
4. **Prueba**: evidencia concreta que atienda la preocupación
5. **Pregunta de seguimiento**: para mantener la conversación avanzando

### Dos formatos

- **Tabla de consulta rápida** para llamadas en directo: objeción, respuesta en una línea, prueba. Cabe en una pantalla.
- **Documento detallado** para preparación y formación: contexto completo, talk tracks, escenarios de role-play.

**Para la biblioteca completa de objeciones**: ver [references/objection-library.md](references/objection-library.md)

### Objeción en una operación en curso

Cuando un comercial trae una sola objeción de una operación en curso («el director financiero acaba de decir que Acme cuesta la mitad, tengo una llamada dentro de una hora»), responde a esa operación. No devuelvas un documento genérico.

1. **Concreta el momento**: quién lo dijo, su rol, las palabras exactas, la fase de la operación y qué pasa a continuación (llamada, email, compras). Al comercial suele faltarle tiempo: responde diciendo qué suposiciones haces y pregunta solo lo que cambiaría la respuesta.
2. **Nombra la preocupación probable que hay detrás** y di qué de la operación apunta a ella. Si encajan dos lecturas, dale al comercial una pregunta que las distinga antes de que discuta ninguna de las dos.
3. **Da una respuesta que el comercial pueda decir tal cual está escrita**: reconoce, atiende la preocupación real, aporta una prueba y termina con una pregunta.
4. **Usa solo pruebas que el comercial pueda respaldar.** Sácalas de la biblioteca de objeciones, los casos de éxito y las battle cards. Si nada encaja, dilo y sugiere qué afirmación verificar. No inventes una cifra, un cliente ni un número de un competidor, y no repitas como hechos lo que el comprador dice de un competidor. «La mitad de precio» puede no incluir el mismo alcance, así que haz que el comercial pregunte qué incluye su cifra.
5. **Di cuándo no pelear.** Si la objeción muestra una carencia real de encaje, dilo y sugiere cómo descartar la operación o acotar el alcance.

Después, sugiere que el comercial registre la objeción y cómo fue. Las objeciones en directo son la materia prima de la biblioteca y del análisis de ganados y perdidos.

---

## Battle cards

Una battle card es una guía reutilizable de un solo competidor para los comerciales, que se usa en muchas operaciones. Para una única objeción en directo, usa Objeción en una operación en curso. Para las páginas públicas de comparación, ver competitors. Cada línea sigue Afirmaciones que los comerciales puedan defender.

**Pregunta qué competidor.** Si la petición no nombra ninguno y el contexto no lo identifica, pregunta con una frase corta. Puedes nombrar al candidato más probable para que el usuario lo confirme, pero no redactes hasta que lo haga. Una battle card pulida sobre el competidor equivocado parece terminada, así que nadie la cuestiona.

### Estructura

1. **Cuándo te los vas a encontrar**: segmentos, tamaños de operación y desencadenantes en los que aparecen
2. **Por qué los compradores los consideran**: su atractivo real, con las palabras del comprador
3. **Dónde son fuertes**: con honestidad, para que los comerciales no se lleven sorpresas
4. **Dónde ganamos y para quién**: ligado a pruebas (ver Afirmaciones que los comerciales puedan defender)
5. **Preguntas de descubrimiento**: preguntas que sacan a la luz los criterios de encaje donde eres más fuerte, sin hundirlos
6. **Objeciones principales**: con respuestas de una línea y pruebas
7. **Cuándo retirarse**: perfiles de operación en los que ellos encajan mejor
8. **Última verificación**: fecha y qué ha cambiado desde la versión anterior

### Mantenerla al día

- Vuelve a verificar precios y paquetes cada trimestre, y siempre que los comerciales oigan algo nuevo en las operaciones.
- Etiqueta cada dato de un competidor con su fuente y su fecha, para poder encontrar y corregir una línea desactualizada.
- Una página. Si los comerciales no encuentran la respuesta en mitad de una llamada, recorta hasta que la encuentren.

Saca los datos de los competidores de los dosieres de competitor-profiling cuando existan. Para revisar si las cards existentes tienen afirmaciones caducadas, mira la auditoría de materiales competitivos en competitors.

---

## Análisis de ganados y perdidos (win-loss)

El análisis de ganados y perdidos convierte los resultados del CRM, las transcripciones de llamadas y las entrevistas a compradores en una respuesta con pruebas a «¿por qué ganamos y perdemos, y frente a quién?». Son las pruebas que necesitan las battle cards y las secciones de «por qué ganamos».

### Flujo de trabajo

1. **Haz inventario de las fuentes** y de su sesgo: motivos de pérdida en el CRM (los introduce el comercial y se inclinan hacia precio y momento), transcripciones de llamadas (lo que dijeron los compradores durante la operación), entrevistas a compradores (lo más sincero, con la muestra más pequeña).
2. **Incluye las ganadas.** Un motivo de pérdida significa poco sin las operaciones que ganaste frente al mismo competidor.
3. **Segmenta antes de contar.** Separa por competidor, segmento, tamaño de operación y fase en la que se perdió. «Perdemos por el precio» en todo suele esconder «perdemos operaciones del mercado medio frente a un competidor por el onboarding».
4. **Codifica cada operación** con un motivo principal (más los secundarios), una cita que lo respalde y la fuente, para que los recuentos principales cuadren. Que codifique una sola persona, o codifica por duplicado una muestra, para que «principal» signifique lo mismo en todo el análisis.
5. **Presenta los recuentos con el tamaño de la muestra.** «6 de 9 pérdidas frente a Acme citan el tiempo de onboarding» vale más que «el onboarding es un tema principal». Indica la n siempre. Las porciones pequeñas son orientativas, y con menos de ~5 operaciones es una señal que vigilar, no un hallazgo.
6. **Convierte los hallazgos en recursos.** Una operación con solo un motivo de una palabra en el CRM tiene poca confianza: confírmala con transcripciones o entrevistas antes de que cambie una battle card. Después actualiza las battle cards, la biblioteca de objeciones y las preguntas de descubrimiento, y pasa las carencias de producto al equipo de producto.

**Para esquemas de codificación, preguntas de entrevista y formato del informe**: ver [references/win-loss-analysis.md](references/win-loss-analysis.md)

---

## Calculadoras de ROI y propuestas de valor

### Diseño de la calculadora

**Datos de entrada** (métricas de la situación actual que aporta el prospecto):
- Tiempo dedicado a procesos manuales
- Costes de las herramientas actuales
- Tasas de error o métricas de ineficiencia
- Tamaño del equipo

**Cálculos** (tu fórmula de valor):
- Tiempo ahorrado por semana, mes o año
- Reducción de costes (herramientas, plantilla, errores)
- Impacto en ingresos (cierres más rápidos, más conversión)

**Resultados** (lo que ve el prospecto):
- Porcentaje de ROI anual
- Periodo de amortización en meses
- Valor total a 3 años

### Propuesta de valor por persona

| Persona | Qué le importa | Con qué abrir |
|---------|-------------|-----------|
| CTO / director de ingeniería | Arquitectura, escala, seguridad, velocidad del equipo | Superioridad técnica, profundidad de integración |
| Director comercial | Pipeline, cumplimiento de cuota, productividad de los comerciales | Impacto en ingresos, tiempo ahorrado por comercial |
| Director financiero | Coste total, periodo de amortización, riesgo | ROI, reducción de costes, previsibilidad financiera |
| Usuario final | Facilidad de uso, flujo de trabajo diario, curva de aprendizaje | Tiempo ahorrado, frustración eliminada |

### Opciones de implementación

- **Hoja de cálculo**: la más rápida de construir y fácil de adaptar a cada operación. Sirve para inside sales.
- **Herramienta web**: más pulida, capta leads y escala mejor. Merece la pena si el volumen de operaciones es alto.
- **En diapositivas**: la historia del ROI integrada en la presentación. Buena para presentaciones a directivos.

---

## Guiones de demo y talk tracks

### Estructura del guion

1. **Apertura** (2 min): poner el contexto, la agenda y confirmar los objetivos de la llamada
2. **Resumen del descubrimiento** (3 min): resumir lo que has aprendido y confirmar las prioridades
3. **Recorrido por la solución** (15-20 min): 3-4 flujos clave ligados a su dolor
4. **Puntos de interacción**: preguntas que hacer durante la demo, no solo al final
5. **Cierre** (5 min): resumir el valor y proponer los siguientes pasos con calendario

### Tipos de talk track

| Tipo | Duración | Enfoque |
|------|----------|-------|
| Llamada de descubrimiento | 30 min | Cualificar, entender el dolor, mapear el proceso de compra |
| Primera demo | 30-45 min | Enseñar 3-4 flujos ligados a su dolor |
| Inmersión técnica | 45-60 min | Arquitectura, seguridad, integraciones, API |
| Visión general para directivos | 20-30 min | Resultados de negocio, ROI, alineación estratégica |

### Principios clave

- **Demo después del descubrimiento, no antes.** Si no conoces su dolor, estás adivinando qué funciones importan.
- **Adáptala a su caso de uso.** Usa su terminología, sus datos (si es posible) y su flujo de trabajo.
- **Deja tiempo para preguntas.** Una demo en la que el prospecto no habla es una demo que no cierra.

**Para plantillas de guion completas**: ver [references/demo-scripts.md](references/demo-scripts.md)

**Para aperturas de llamadas en frío, mensajes de voz y objeciones del primer minuto**: ver [references/cold-call-scripts.md](references/cold-call-scripts.md)

---

## Resúmenes de casos de éxito (formato de ventas)

### En qué se diferencian los casos de éxito de ventas

Los casos de éxito de marketing cuentan una historia. Los de ventas dan a los comerciales una prueba de acceso rápido. Mantenlos cortos, centrados en el resultado y etiquetados para encontrarlos.

### Estructura

1. **Perfil del cliente**: sector, tamaño de la empresa, rol del comprador
2. **Reto**: con qué se las veían (2-3 frases)
3. **Solución**: qué implementaron (1-2 frases)
4. **Resultados**: 3 métricas concretas (antes y después)
5. **Cita destacada**: una frase del cliente
6. **Etiquetas**: sector, caso de uso, tamaño de la empresa, persona

### Organización

Organiza los casos de éxito para que los comerciales encuentren al instante el adecuado:
- **Por sector**: «Enséñame un caso de sanidad»
- **Por caso de uso**: «Enséñame a alguien que nos usó para X»
- **Por tamaño de empresa**: «Enséñame un ejemplo de gran empresa»

---

## Plantillas de propuesta

### Estructura

1. **Resumen ejecutivo**: su reto, tu solución, resultado esperado (1 página como máximo)
2. **Solución propuesta**: qué vas a entregar, ligado a sus requisitos
3. **Plan de implementación**: calendario, hitos, responsabilidades
4. **Inversión**: precios, condiciones de pago, qué incluye
5. **Siguientes pasos**: cómo avanzar, plazo de decisión

### Pautas de personalización

- Refleja su lenguaje de las llamadas de descubrimiento
- Haz referencia a los dolores concretos que mencionaron
- Incluye solo casos de éxito relevantes (del mismo sector o caso de uso)
- Nombra a las personas implicadas con las que has hablado

### Errores habituales

- **Demasiado larga**: si pasa de 10 páginas, no se leerá. Apunta a 5-7.
- **Demasiado genérica**: las propuestas de plantilla delatan poco esfuerzo. Personaliza al menos el resumen ejecutivo.
- **Esconder el precio**: no les hagas buscarlo. Sé transparente y seguro.

---

## Playbooks de ventas

### Qué lleva un playbook

- **Perfil del comprador**: a quién vendes, sus objetivos y sus dolores
- **Criterios de cualificación**: BANT, MEDDIC o tu propio marco
- **Preguntas de descubrimiento**: organizadas por tema, no un guion
- **Gestión de objeciones**: las 10 objeciones principales con sus respuestas
- **Posicionamiento competitivo**: cómo ganas frente a cada competidor
- **Flujo de la demo**: secuencia recomendada para cada persona
- **Plantillas de email**: seguimiento, propuesta, comprobación, despedida

### Cuándo construirlo

- **Lanzamiento de un producto nuevo**: los comerciales necesitan una única fuente de verdad
- **Segmento de mercado nuevo**: compradores distintos necesitan enfoques distintos
- **Incorporación de nuevos comerciales**: los playbooks acortan mucho el tiempo de arranque

### Mantenerlo vivo

Los playbooks mueren cuando no se actualizan. Revísalo cada trimestre, recoge aportaciones de los mejores comerciales y quita todo lo que esté desfasado. Asigna un responsable: si nadie se encarga, se pudre.

---

## Fichas de buyer persona

### Estructura de la ficha

| Campo | Descripción |
|-------|-------------|
| Rol / cargo | Cargos habituales y estructura de reporte |
| Objetivos | Cómo es el éxito para ellos |
| Dolores | Lo que les frustra a diario |
| Objeciones principales | Las 3-5 objeciones que oirás de este rol |
| Criterios de evaluación | Cómo juzgan las soluciones |
| Proceso de compra | Su papel en la decisión y a quién influyen |
| Ángulo del mensaje | La frase que más les resuena |

### Tipos de persona

- **Comprador económico**: firma el cheque. Le importan el ROI y el riesgo.
- **Comprador técnico**: evalúa el producto. Le importan las capacidades y la integración.
- **Usuario final**: lo usa a diario. Le importan la facilidad y el encaje con su flujo de trabajo.
- **Champion**: defiende la compra por dentro. Necesita munición para vender por ti.
- **Bloqueador**: se opone a la compra. Entiende su preocupación para neutralizarla.

---

## Formato de salida

Entrega el formato adecuado para cada tipo de recurso:

| Recurso | Entregable |
|-------|-------------|
| Presentación de ventas | Esquema diapositiva a diapositiva con titular, texto y notas del orador |
| One-pager | Copy completo con pautas de maquetación (jerarquía visual, secciones) |
| Documento de objeciones | Formato de tabla: objeción, respuesta, prueba, seguimiento |
| Objeción en directo | Preocupación probable, una respuesta que el comercial pueda decir tal cual, prueba, pregunta de seguimiento |
| Informe de ganados y perdidos | Alcance, hallazgos con recuentos y citas, desglose por competidor, actualizaciones de recursos |
| Guion de demo | Escena a escena con tiempos, talk track y puntos de interacción |
| Calculadora de ROI | Campos de entrada, fórmulas y resultados con datos de ejemplo |
| Playbook | Documento estructurado con índice y secciones |
| Ficha de persona | Formato de ficha de una página por persona |
| Propuesta | Copy sección a sección con notas de personalización |

---

## Preguntas específicas de la tarea

Si falta contexto, pregunta:

1. ¿Qué material necesitas? (presentación, one-pager, documento de objeciones, etc.)
2. ¿Quién lo va a usar? (AE, SDR, champion, prospecto)
3. ¿Para qué fase de venta es? (prospección, descubrimiento, demo, negociación, cierre)
4. ¿Quién es la persona objetivo? (cargo, antigüedad, departamento)
5. ¿Cuáles son las 3 objeciones principales que más oyes?

---

## Integraciones de herramientas

Para el sales enablement con partners, mira el [registro de herramientas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md):

| Herramienta | Qué hace | Guía |
|------|-------------|-------|
| **Introw** | Seguimiento de la interacción con partners, registro de oportunidades, planes de acción conjuntos | [introw.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/introw.md) |

---

## Skills relacionadas

- **competitors**: para las páginas públicas de comparación y de alternativas
- **competitor-profiling**: para los dosieres de competidores que alimentan las battle cards
- **customer-research**: para hacer entrevistas a compradores e investigación más amplia de la voz del cliente
- **copywriting**: para el copy de la web de marketing
- **cold-email**: para los emails de prospección outbound
- **revops**: para el ciclo de vida del lead, la puntuación, el enrutado y la gestión del pipeline
- **pricing**: para las decisiones de precios y la creación de paquetes
- **product-marketing**: para el posicionamiento y el mensaje de base

**Si la biblioteca [designskills](https://github.com/zstvns/design-skills) está instalada**, pasa el trabajo visual:

- **collateral-design**: para maquetar la presentación o el one-pager a partir del esquema y el copy terminados
