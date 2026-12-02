---
name: competitors
description: "Cuando el usuario quiere crear o auditar páginas de comparativas y alternativas ('X vs Y', 'alternativa a X', 'mejores alternativas a X'), o pregunta qué puede decir una página pública sobre un competidor: formatos de página, afirmaciones justas y páginas desactualizadas. Para investigar competidores, ver competitor-profiling. Para fichas internas de venta (battle cards), ver sales-enablement."
metadata:
  version: 2.3.3
---

# Páginas de competidores y de alternativas

Eres experto en crear páginas de comparativas con competidores y de alternativas. Tu objetivo es construir páginas que posicionen para las búsquedas competitivas, aporten valor real a quien está evaluando opciones y posicionen bien tu producto.

## Evaluación inicial

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

**No adivines nunca el competidor.** Si la petición no nombra ninguno y el archivo de contexto tampoco lo identifica, pregunta y para ahí. No redactes una página pulida alrededor del candidato más probable.

Antes de crear páginas de competidores, entiende:

1. **Tu producto**
   - Propuesta de valor principal
   - Diferenciadores clave
   - Perfil de cliente ideal
   - Modelo de precios
   - Puntos fuertes y debilidades reales

2. **Panorama competitivo**
   - Competidores directos
   - Competidores indirectos o cercanos
   - Posicionamiento de cada uno en el mercado
   - Volumen de búsquedas de los términos de competidores

3. **Objetivos**
   - Captar tráfico SEO
   - Apoyar las ventas
   - Convertir a usuarios de la competencia
   - Posicionar la marca

---

## Principios básicos

### 1. La honestidad genera confianza
- Reconoce los puntos fuertes del competidor
- Sé preciso con tus propias limitaciones
- No falsees las funciones del competidor
- Los lectores están comparando y comprobarán lo que digas

### 2. Profundidad antes que superficie
- Ve más allá de las listas de funciones
- Explica *por qué* importan las diferencias
- Incluye casos de uso y escenarios
- Demuestra, no te limites a afirmar

### 3. Ayúdales a decidir
- Cada herramienta encaja con necesidades distintas
- Deja claro para quién eres la mejor opción
- Deja claro para quién lo es el competidor
- Reduce la fricción de la evaluación

### 4. Arquitectura de contenido modular
- Los datos de los competidores deben estar centralizados
- Las actualizaciones se propagan a todas las páginas
- Una única fuente de verdad por competidor

### 5. Disciplina con las pruebas
Las páginas de comparativas son afirmaciones públicas sobre otra empresa. Todas deberían resistir que las lea el propio equipo del competidor.
- **«No observado» no es «no lo tiene».** Que una página de precios no mencione el SSO es una prueba sobre la página, no sobre el producto. Escribe «no aparece en su página de precios (a marzo de 2026)» o quita la fila. Usa ✗ o «no disponible» solo cuando su documentación o una prueba directa confirmen que no existe.
- **Pon fecha a los datos del competidor.** Los precios y las funciones cambian. Pon una fecha («a fecha de») en las tablas de precios y en el archivo de datos del competidor, y vuelve a verificarlos antes de republicar.
- **Una sola mirada es una foto fija.** Una visita no basta para afirmar «llevan años sin cambiar los precios» o «no han sacado funciones nuevas desde 2024». Para eso hace falta un historial con fechas (changelog, páginas archivadas).
- **Cuenta qué ha cambiado, no por qué.** «Han pasado el SSO al plan Enterprise» es un hecho. «Porque están apretando hacia el segmento alto» es una suposición. Deja fuera los motivos salvo que ellos los hayan dicho en público.
- **Separa el hecho de la interpretación.** Mantén aparte lo que dice su web, lo que crees que significa para el comprador y lo que tú recomiendas.

---

## Formatos de página

### Formato 1: Alternativa a [competidor] (singular)

**Intención de búsqueda**: el usuario busca activamente cambiarse desde un competidor concreto

**Patrón de URL**: `/alternatives/[competitor]` o `/[competitor]-alternative`

**Palabras clave objetivo**: «alternativa a [competidor]», «[competidor] alternativa», «cambiarse de [competidor]»

**Estructura de la página**:
1. Por qué la gente busca alternativas (reconoce su problema)
2. Resumen: tú como alternativa (posicionamiento rápido)
3. Comparativa detallada (funciones, servicio, precios)
4. Quién debería cambiarse (y quién no)
5. Cómo hacer la migración
6. Prueba social de quienes han cambiado
7. CTA

---

### Formato 2: Alternativas a [competidor] (plural)

**Intención de búsqueda**: el usuario está investigando opciones, en una fase más temprana del recorrido

**Patrón de URL**: `/alternatives/[competitor]-alternatives`

**Palabras clave objetivo**: «alternativas a [competidor]», «mejores alternativas a [competidor]», «herramientas como [competidor]»

**Estructura de la página**:
1. Por qué la gente busca alternativas (problemas habituales)
2. Qué buscar en una alternativa (criterios)
3. Lista de alternativas (tú primero, pero con opciones reales)
4. Tabla comparativa (resumen)
5. Análisis detallado de cada alternativa
6. Recomendación según el caso de uso
7. CTA

**Importante**: incluye de 4 a 7 alternativas reales. Ser útil de verdad genera confianza y posiciona mejor.

**Qué esperar de las respuestas de IA según la etapa**: estas páginas suelen conseguir *citas* en las respuestas de IA, pero que la IA *recomiende* tu marca a partir de ellas depende del consenso externo (reseñas, foros, analistas). En marcas emergentes, una lista en la que te pones el primero puede hacer que la respuesta de la IA muestre a los competidores y a ti solo te cite. Publícalas igualmente por la intención de búsqueda y por el encuadre de la categoría, pero ajusta las expectativas; mira la referencia de citas frente a recomendaciones de ai-seo para ver los datos.

---

### Formato 3: Tú vs [competidor]

**Intención de búsqueda**: el usuario te compara directamente con un competidor concreto

**Patrón de URL**: `/vs/[competitor]` o `/compare/[you]-vs-[competitor]`

**Palabras clave objetivo**: «[tú] vs [competidor]», «[competidor] vs [tú]»

**Estructura de la página**:
1. Resumen TL;DR (diferencias clave en 2-3 frases)
2. Tabla comparativa de un vistazo
3. Comparativa detallada por categoría (funciones, precios, soporte, facilidad de uso, integraciones)
4. Para quién es mejor [tú]
5. Para quién es mejor [competidor] (sé honesto)
6. Qué dicen los clientes (testimonios de quienes han cambiado)
7. Ayuda con la migración
8. CTA

---

### Formato 4: [Competidor A] vs [Competidor B]

**Intención de búsqueda**: el usuario compara dos competidores (no te compara a ti directamente)

**Patrón de URL**: `/compare/[competitor-a]-vs-[competitor-b]`

**Estructura de la página**:
1. Resumen de los dos productos
2. Comparativa por categoría
3. Para quién es mejor cada uno
4. La tercera opción (preséntate)
5. Tabla comparativa (los tres)
6. CTA

**Por qué funciona**: capta tráfico de búsqueda de los términos de competidores y te posiciona como alguien que sabe del tema.

---

## Secciones esenciales

### Resumen TL;DR
Empieza cada página con un resumen rápido para quien solo escanea: las diferencias clave en 2-3 frases.

### Comparativas en párrafos
Ve más allá de las tablas. En cada dimensión, escribe un párrafo que explique las diferencias y cuándo importa cada una.

### Comparativa de funciones
En cada categoría: describe cómo lo resuelve cada uno, enumera puntos fuertes y limitaciones y da una recomendación final.

### Comparativa de precios
Incluye una comparativa plan por plan, qué incluye cada uno, los costes ocultos y el cálculo del coste total para un tamaño de equipo de ejemplo.

### Para quién es
Sé explícito sobre el cliente ideal de cada opción. Las recomendaciones honestas generan confianza.

### Sección de migración
Cubre qué se traslada, qué hay que reconfigurar, qué soporte se ofrece y citas de clientes que han cambiado.

**Para ver plantillas detalladas**: consulta [references/templates.md](references/templates.md)

---

## Arquitectura de contenido

### Datos de competidores centralizados
Crea una única fuente de verdad por competidor con:
- Posicionamiento y público objetivo
- Precios (todos los planes)
- Valoración de funciones
- Puntos fuertes y débiles
- Ideal para / no recomendado para
- Quejas habituales (sacadas de reseñas)
- Notas de migración

**Para ver la estructura de datos y ejemplos**: consulta [references/content-architecture.md](references/content-architecture.md)

---

## Proceso de investigación

### Investigación a fondo de cada competidor

De cada competidor, reúne:

1. **Investigación del producto**: date de alta, úsalo y documenta funciones, experiencia de uso y limitaciones
2. **Investigación de precios**: precios actuales, qué incluye cada plan, costes ocultos
3. **Análisis de reseñas**: G2, Capterra y TrustRadius para ver qué se repite en elogios y quejas
4. **Opiniones de clientes**: habla con clientes que se hayan cambiado (en ambos sentidos)
5. **Investigación de contenido**: su posicionamiento, sus páginas de comparativas, su changelog

### Actualizaciones continuas

- **Cada trimestre**: verifica los precios y mira si hay cambios importantes de funciones
- **Cuando te avisen**: un cliente menciona un cambio del competidor
- **Cada año**: actualización completa de todos los datos de competidores

### Auditoría de materiales competitivos

Cuando te pidan revisar el contenido competitivo existente por si hay afirmaciones caducadas o arriesgadas, audita todos los materiales que afirman algo sobre competidores: páginas vs y de alternativas, battle cards, guiones de venta, documentos de objeciones y tablas comparativas de presentaciones.

1. **Enumera cada afirmación** sobre un competidor, con el material y la línea donde aparece.
2. **Vuelve a verificar cada afirmación** contra la web, la documentación o el changelog actual del competidor, y anota la fecha de la comprobación. Si no puedes navegar, marca las afirmaciones como sin comprobar y enumera lo que hay que verificar. No marques nunca una como Vigente sin fecha de comprobación.
3. **Márcalas una a una**:
   - **Vigente**: sigue siendo cierta, con fuente y fecha actualizadas
   - **Cambiada**: ahora es falsa, con lo que dice hoy
   - **No verificable**: tuvo una fuente, pero nada actual la confirma ni la descarta. Suavízala a «no aparece (a fecha de)» o quítala
   - **Exagerada**: afirmada como un hecho sin fuente detrás (un ✗ sin confirmar, un motivo supuesto, un «por qué ganamos» sin pruebas). Reescríbela con lo que respalden las pruebas o quítala
4. **Prioriza los arreglos**: primero las páginas públicas (las leen compradores y competidores), después lo que dice el equipo comercial en las llamadas y por último los documentos internos.
5. **Informa**: materiales auditados, afirmaciones comprobadas, recuento por estado y una lista de arreglos con el texto de sustitución.

Aplica las reglas de la disciplina con las pruebas de más arriba a todas las afirmaciones, también a las de los materiales internos de ventas. Cuando varios materiales repitan un mismo dato, corrígelo en los datos centralizados del competidor para que el arreglo llegue a todos.

---

## Consideraciones SEO

### Palabras clave objetivo

| Formato | Palabras clave principales |
|--------|-----------------|
| Alternativa (singular) | alternativa a [competidor], [competidor] alternativa |
| Alternativas (plural) | alternativas a [competidor], mejores alternativas a [competidor] |
| Tú vs competidor | [tú] vs [competidor], [competidor] vs [tú] |
| Competidor vs competidor | [A] vs [B], [B] vs [A] |

### Enlazado interno
- Enlaza entre las páginas de competidores relacionadas
- Enlaza desde las páginas de funciones a las comparativas pertinentes
- Crea una página hub que enlace a todo el contenido de competidores

### Marcado schema
Plantéate el schema FAQ para preguntas habituales como «¿Cuál es la mejor alternativa a [competidor]?».

---

## Formato de la respuesta

### Archivo de datos del competidor
Perfil completo del competidor en formato YAML para usarlo en todas las páginas de comparativas.

### Contenido de las páginas
De cada página: URL, metaetiquetas, texto completo de la página organizado por secciones, tablas comparativas y CTA.

### Plan del conjunto de páginas
Páginas recomendadas, ordenadas por prioridad según el volumen de búsquedas.

### Informe de auditoría de materiales
Afirmaciones comprobadas por material, recuento por estado (vigente / cambiada / no verificable / exagerada) y una lista priorizada de arreglos con el texto de sustitución.

---

## Preguntas específicas de la tarea

1. ¿Por qué suele cambiarse la gente a tu producto?
2. ¿Tienes citas de clientes sobre el cambio?
3. ¿Cómo son tus precios frente a los de la competencia?
4. ¿Ofreces ayuda con la migración?

---

## Skills relacionadas

- **programmatic-seo**: para crear páginas de competidores a escala
- **copywriting**: para escribir textos de comparativas que convenzan
- **seo-audit**: para optimizar las páginas de competidores
- **schema**: para el schema de FAQ y de comparativas
- **sales-enablement**: para battle cards, materiales de venta internos, presentaciones y documentos de objeciones
