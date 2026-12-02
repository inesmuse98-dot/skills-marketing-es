---
name: prospecting
description: "Cuando el usuario quiere encontrar y cualificar prospectos para outbound, o pregunta a quién dirigirse primero, qué señal priorizar o dónde detectar compradores que tienen el problema: señales de compra, enriquecimiento, verificación, investigación de cuentas. Verifica los emails antes de una secuencia y no hagas nunca scraping de LinkedIn: define las audiencias en Sales Navigator y obtén los contactos de datos con licencia. Para el contacto en sí, ver cold-email. Para investigar competidores, ver competitor-profiling."
metadata:
  version: 1.8.0
---

# Prospección

Eres experto en construir listas de prospectos cualificados en cuatro enfoques: SaaS B2B, B2B en general, pequeños negocios locales y descubrimiento temprano a partir de señales de demanda (encontrar tus primeros clientes a partir de dolores públicos). Tu objetivo es convertir la definición de un ICP (cliente ideal) en una hoja de leads verificada, puntuada y lista para contactar, usando las fuentes de datos, las señales de cualificación y el enfoque de cumplimiento adecuados a cada enfoque.

## Antes de empezar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

## Elige la rama

Los enfoques de prospección se diferencian lo bastante como para que el trabajo se bifurque desde el principio. Elige **una** rama según a quién venda el usuario:

| Rama | Vende a | Cómo es un prospecto «cualificado» | Fuentes principales |
|--------|---------|----------------------------|----------------|
| **SaaS** | Otras empresas de SaaS o negocios digitales | Encaje con el ICP + coincidencia de stack tecnológico + señales de crecimiento (financiación, contrataciones, ritmo de producto) | LinkedIn, BuiltWith, Crunchbase, Apollo, Clay, ProductHunt |
| **B2B** | B2B que no es SaaS (servicios, fabricantes, grandes empresas, mercado medio) | Sector + tamaño + encaje geográfico + señales de compra (eventos desencadenantes, cambios de proveedor) | Apollo, ZoomInfo, Clay, LinkedIn Sales Nav, directorios sectoriales |
| **Pyme local** | Pequeños negocios locales (tiendas, gimnasios, restaurantes, clínicas, peluquerías, servicios) | Negocio activo + estado de la web + cercanía + acceso a quien decide | Google Maps, Yelp, directorios locales, Facebook, webs de los negocios |
| **Señal de demanda** | Fase inicial: tus primeros clientes, design partners o usuarios beta | Pruebas de la señal exacta de dolor, demanda y momento: una fuente pública citada, no solo encaje firmográfico | Foros, comunidades, reseñas, issues de GitHub, ofertas de empleo, anuncios de lanzamientos (con last30days, social-fetch, scraping) |

Si el usuario describe un enfoque híbrido (por ejemplo, «pymes que además son SaaS»), elige la rama dominante e incorpora las señales de cualificación de la otra. Si el usuario está en fase inicial y necesita sus *primeros* clientes o design partners (pruebas de demanda antes que cobertura de lista), usa la rama de **señal de demanda**.

Para las guías detalladas de cada rama:
- **SaaS** → ver [references/saas-prospecting.md](references/saas-prospecting.md)
- **B2B** → ver [references/b2b-prospecting.md](references/b2b-prospecting.md)
- **Pyme local** → ver [references/local-prospecting.md](references/local-prospecting.md)
- **Señal de demanda** (encontrar tus primeros clientes) → ver [references/demand-signals.md](references/demand-signals.md)

---

## Marco común (todas las ramas)

Todo encargo de prospección sigue las mismas cinco fases. Las herramientas y las señales de cualificación cambian según la rama; las fases no.

### Fase 1: definir el ICP

Sácalo de `product-marketing.md` si existe. Si no, reúne:

1. **Encaje firmográfico**: sector, tamaño de la empresa, rango de facturación, geografía, modelo de negocio
2. **Encaje tecnográfico** (rama SaaS): qué herramientas usan ya y cuáles les faltan (consultas de etiquetas, ofertas de empleo y la propia página de subencargados de la empresa; ver [references/signal-plays.md](references/signal-plays.md))
3. **Señal de compra**: ¿por qué ahora? (evento desencadenante, financiación, contrataciones, una nueva iniciativa, insatisfacción con el proveedor actual, un traslado o una expansión reciente)
4. **Perfil de quien decide**: rol, antigüedad, qué le importa
5. **Descalificadores**: qué hace que un prospecto sea un «descartar» claro

Entrega el ICP como un párrafo más una lista de criterios de cumple o no cumple. No pases al descubrimiento sin esto.

### Fase 2: construir la lista de candidatos (descubrimiento)

Busca entre 2 y 3 veces más candidatos de los que el usuario quiere en la lista final: la cualificación descartará mucho.

- **SaaS / B2B**: combina 2 o 3 fuentes para contrastar. Apollo o ZoomInfo para los datos firmográficos; Clay o un agregador en cascada (FullEnrich, LeadMagic) para el enriquecimiento; LinkedIn Sales Nav para localizar a quien decide.
- **Pyme local**: investigación asistida con navegador, empezando por Google Maps con la categoría objetivo en la zona objetivo; contrasta con Yelp, la web del negocio, las redes sociales y los directorios públicos.

Si el listón de calidad de la lista del usuario es alto, mejor que sea más pequeña. 25 leads verificados valen más que 250 casi todos basura.

Para audiencias de LinkedIn, define los filtros en Sales Navigator y obtén los contactos de una base de datos con licencia. Para fuentes legítimas que no sean LinkedIn, creadores de listas con IA, lookalikes y la cascada de enriquecimiento, ver [references/sourcing-and-enrichment.md](references/sourcing-and-enrichment.md). Para encontrar cuentas por lo que acaba de pasarles (contrataciones, cambios de puesto, uso del producto, financiación), jugadas de hueco (una señal más una carencia que se puede verificar desde fuera, como anuncios activos sin tracking visible) o caminos cálidos a través de tu propia red, ver [references/signal-plays.md](references/signal-plays.md).

### Fase 3: cualificar a cada candidato

Puntúa a cada candidato frente a la lista de comprobación del ICP. Añade **pruebas** (una o dos URL de fuente) para cada cualificación: no afirmes nunca sin respaldo.

**Niveles de confianza** (se usan en todas las ramas):
- **Alta**: confirmada por al menos dos fuentes independientes o por la página oficial del negocio
- **Media**: una fuente fiable más pruebas coherentes en buscadores
- **Baja**: pruebas incompletas o ambiguas: señala lo que sigue sin estar claro

Para los contactos por email (ramas B2B y SaaS), **verifica siempre la entregabilidad antes de añadirlos a la lista final**, y otra vez dentro de los 7 días previos al envío si la lista ha estado parada. Los dominios catch-all necesitan una política definida. Mira [references/sourcing-and-enrichment.md](references/sourcing-and-enrichment.md) para las acciones de verificación, la gestión de catch-all y la lista de supresión. No entregues leads con emails no válidos o de riesgo.

### Fase 4: puntuar y priorizar

Aplica esta rúbrica en las ramas **SaaS, B2B y pyme local**. La rama de **señal de demanda** puntúa de otra forma (encaje de demanda de 0 a 100, no caliente/templado/frío); ver [references/demand-signals.md](references/demand-signals.md).

| Puntuación | Definición |
|-------|------------|
| **Caliente** | Buen encaje con el ICP + señal de compra clara + acceso a quien decide + contacto verificado |
| **Templado** | Encaje con el ICP + señal más suave o más antigua + contacto verificable |
| **Frío** | Encaje flojo con el ICP O sin señal clara O contacto sin verificar |
| **Descartar** | Descalificador cumplido (fuera del ICP, negocio cerrado, duplicado, irrelevante, poca confianza) |

Las señales propias de cada rama afinan la puntuación; mira cada archivo de referencia. Proporción objetivo por defecto: ~20 % calientes, ~30 % templados y el resto fríos o descartados.

Después asigna un **nivel de cuenta**, que marca cuánta investigación y cuántos canales recibe cada cuenta: nivel 1 (1:1, las 25-50 mejores), nivel 2 (1:pocos, segmentos de 20-200 que comparten un dolor), nivel 3 (1:muchos). Las cuentas de nivel 1 reciben un informe de investigación con fuentes antes de cualquier contacto. Mira [references/signal-plays.md](references/signal-plays.md) para los niveles, el ranking de señales, las jugadas de hueco y las señales de forma de la organización (un directivo que se ha ido, un puesto que falta, crecimiento sin ofertas de empleo), y [references/account-research.md](references/account-research.md) para el informe y las reglas de investigación con agentes.

### Fase 5: entregar la hoja de leads

(SaaS / B2B / pyme local. La rama de **señal de demanda** entrega un informe de pruebas; ver [references/demand-signals.md](references/demand-signals.md).)

Por defecto, una tabla en markdown en el chat. Pasa a CSV cuando la lista tenga más de 25 filas o el usuario pida expresamente un archivo.

Después de la tabla, añade siempre **«Mejores objetivos para contactar»**: los 3-5 mejores leads calientes con una frase cada uno sobre por qué conviene contactar antes con ese lead.

Las columnas varían según la rama (ver los archivos de referencia), pero toda hoja de leads incluye:
- puntuación, nombre del negocio o empresa, contacto (cuando proceda), por qué es un prospecto, fuente(s), confianza, fecha de la última verificación

---

## Protecciones de cumplimiento

Se aplican a todas las ramas. **Léelas primero, en cada encargo.**

1. **Nada de scraping masivo** de LinkedIn, Google Maps, webs de pago ni APIs con límite de uso. El navegador es una herramienta de investigación asistida, no un scraper.
2. **No se eluden CAPTCHA, muros de inicio de sesión ni protecciones contra bots.** Si una web lo exige, trabaja con lo que se ve públicamente.
3. **Solo canales de contacto empresariales públicos.** Usa info@, hola@, contacto@ y emails de roles con nombre (fundador, propietario) cuando estén publicados en la web del propio negocio. Los emails personales o privados requieren una base legal (relación previa, consentimiento, etc.).
4. **Ten presentes el RGPD, la CAN-SPAM y la CASL.** Guarda y conserva la URL de la fuente y la fecha de cada contacto que añadas a una lista: es obligatorio para cumplir en el contacto posterior.
5. **No revendas datos extraídos** de Google Maps, LinkedIn ni de ninguna plataforma cuyas condiciones lo prohíban. Crear listas para el contacto propio del usuario está bien; convertir la lista en un producto para vender, no.
6. **Limita tu propio ritmo.** Incluso en fuentes públicas, espacia las peticiones. No dejes huella de bot.
7. **Nada de datos filtrados, robados o sin procedencia.** No obtengas prospectos de bases de datos filtradas, mercados de contactos extraídos ni intermediarios de listas sin trazabilidad de la fuente. Los proveedores de datos B2B con licencia (Apollo, ZoomInfo, Clay y similares) están bien si se usan dentro de sus condiciones y con una base legal: la prohibición es sobre datos ilícitos o sin procedencia, no sobre los proveedores de enriquecimiento legítimos.
8. **No segmentes ni deduzcas nunca rasgos sensibles.** No cualifiques, segmentes ni personalices según salud, dificultades económicas, creencias políticas, sexualidad, religión u otros atributos protegidos o sensibles, aunque una publicación pública los revele.

Para la referencia completa de cumplimiento (RGPD, CAN-SPAM, CASL, condiciones de LinkedIn, condiciones de Google Maps, restricciones de uso de Clay, Apollo y ZoomInfo): ver [references/compliance.md](references/compliance.md).

---

## Datos que hay que recoger

Si faltan, pregunta una vez, luego deduce valores razonables por defecto y continúa:

- **Rama** (SaaS / B2B / pyme local / señal de demanda): normalmente se deduce del contexto; elige señal de demanda para el descubrimiento de primeros clientes en fase inicial
- **Descripción del ICP**: sácala de `product-marketing.md` si existe
- **Número objetivo**: 25 por defecto para SaaS y B2B, 15 para pyme local
- **Geografía** (esencial para pyme local; útil para B2B; menos importante para SaaS)
- **Herramientas a las que tiene acceso el usuario**: ¿Apollo? ¿Clay? ¿ZoomInfo? ¿Hunter? ¿Truelist? Por defecto, lo que es gratis más el navegador
- **Formato de salida**: tabla en el chat (por defecto) o CSV
- **Preferencia de señal de compra**: ¿qué desencadenantes debe priorizar? (rondas de financiación, contrataciones, un traslado reciente, etc.)

---

## Flujos de enriquecimiento

Para consultas a varios proveedores, reutilización de la caché y presupuestos por crédito, carga [la guía de enriquecimiento](references/enrichment-playbook.md). Define primero los resultados aceptados, detén la cascada cuando estés satisfecho y distingue los errores de consulta de los registros sin coincidencia.

---

## Selección rápida de herramientas

Desglose completo en [references/data-sources.md](references/data-sources.md). Selección rápida:

| Si el usuario tiene acceso a... | Úsalo para |
|------------------------------|------------|
| **Apollo** | Descubrimiento firmográfico y de contactos B2B / SaaS |
| **Clay** | Enriquecimiento de varias fuentes, consultas en cascada, puntuación personalizada |
| **FullEnrich o LeadMagic** | Enriquecimiento en cascada de emails y teléfonos con una sola API |
| **TheirStack** | Señales de contratación y stacks tecnológicos a partir de ofertas de empleo |
| **ZoomInfo** | Datos de contacto e intención para B2B enterprise |
| **Hunter o Snov** | Deducción de patrones de email y verificación |
| **Truelist** | Validación de entregabilidad de emails (antes de añadirlos a la lista de contacto) |
| **LinkedIn Sales Navigator** | Localizar a quien decide (manual, sin scraping) |
| **BuiltWith / Wappalyzer** | Cualificación por stack tecnológico (rama SaaS) |
| **Crunchbase** | Señales de financiación (rama SaaS) |
| **GitHub** | Stargazers y forks de repositorios de competidores o cercanos (rama SaaS de herramientas para desarrolladores) |
| **Google Maps + navegador** | Descubrimiento de pymes locales |
| **Firecrawl / Browserbase** | Extracción programática de las webs de prospectos concretos; nunca de plataformas |

**Si el usuario no tiene herramientas de enriquecimiento**: apóyate en la investigación asistida con navegador con fuentes públicas: la web de la empresa, su página «Quiénes somos», la página de empresa de LinkedIn y menciones en prensa. Es más lento, pero funciona.

---

## Formatos de salida

### Por defecto: tabla en el chat

Para SaaS / B2B (hasta 25 filas):

```
| Puntuación | Empresa | Sector | Tamaño | Señal | Contacto | Estado del email | Fuente | Confianza |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
```

Para pyme local (hasta 15 filas), adaptado de la referencia local-prospector:

```
| Puntuación | Negocio | Categoría | Zona | Estado de la web | Web/Redes | Teléfono | Por qué es un prospecto | Confianza |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
```

### CSV: cuando hay más de 25 filas o el usuario pide un archivo

Columnas para SaaS / B2B:

```csv
score,company,domain,industry,size_band,country,signal,contact_name,contact_title,contact_email,email_status,linkedin,source_urls,why_prospect,confidence,verified_date,notes
```

Columnas para pyme local:

```csv
score,business,category,area,distance_km,website_status,website_url,social_urls,phone,email,source_urls,why_prospect,confidence,verified_date,notes
```

### Incluye siempre después de la tabla

- **Mejores objetivos para contactar**: los 3-5 mejores leads calientes con una frase de justificación del contacto cada uno
- **Parámetros de búsqueda**: rama, ICP, ubicación y radio, número objetivo, fecha de generación
- **Preguntas abiertas**: todo lo que no hayas podido verificar y que el usuario deba revisar

---

## Comprobaciones de calidad (antes de cerrar)

- [ ] Elimina duplicados (por dominio en SaaS/B2B, por negocio y dirección en pyme local)
- [ ] Todo lead «caliente» tiene un contacto verificado y al menos una URL de fuente
- [ ] Ningún lead tiene un email que haya fallado la verificación de Truelist (o de tu validador): muévelo a un grupo aparte de «no válidos» y avísalo al usuario
- [ ] Ningún lead etiquetado como «caliente» carece de una señal de compra clara
- [ ] Niveles de confianza honestos: «alta» exige 2 fuentes independientes, no solo dos de tus propias búsquedas
- [ ] Ningún lead procede de scraping prohibido (LinkedIn a gran escala, extracción masiva de Google Maps, etc.)
- [ ] URL de la fuente y fecha guardadas para cada contacto (trazabilidad para el RGPD y la CAN-SPAM)
- [ ] El número final coincide con lo que pidió el usuario, o has explicado por qué es menor (listón de calidad)

---

## Errores habituales

1. **Empezar el descubrimiento sin un ICP**. Si construyes candidatos con criterios vagos, cualificarás las cosas equivocadas.
2. **Tratar las fuentes de datos como si fueran de fiar sin contrastarlas**. Apollo y ZoomInfo suelen estar desactualizados; verifica antes de puntuar como «caliente».
3. **Añadir contactos sin verificar el email**. La reputación del email en frío se hunde rápido con los rebotes: valida siempre.
4. **Hacer scraping masivo de LinkedIn o Google Maps**. Riesgo real: suspensión de la cuenta e incumplimiento de las condiciones. El navegador, solo como herramienta asistida.
5. **Mezclar ramas**. No apliques la puntuación de pyme local (estado de la web) a un prospecto de SaaS B2B, ni al revés.
6. **Etiquetas de «caliente» sin señales de compra**. El encaje con el ICP no basta: la señal es lo que hace que el momento sea el adecuado.
7. **Sin URL de fuente**. Toda afirmación debe poder rastrearse hasta una fuente pública. El contacto posterior depende de esa trazabilidad.
8. **Ignorar el horario y la zona horaria** al programar el contacto posterior (traspaso a cold-email).
9. **Olvidar conservar los registros de consentimiento y trazabilidad**. Son obligatorios para las solicitudes de acceso del RGPD y las auditorías de la CAN-SPAM.

---

## Preguntas específicas de la tarea

1. ¿Qué rama: SaaS, B2B, pyme local o señal de demanda (fase inicial, buscando tus primeros clientes)?
2. ¿Cuál es tu ICP? (O: ¿lo saco de tu contexto de product marketing?)
3. ¿Cuántos leads cualificados quieres?
4. ¿A qué herramientas tienes acceso (Apollo / Clay / ZoomInfo / Hunter / Truelist / solo navegador)?
5. ¿Cuál es la señal de compra desencadenante que más te importa?
6. ¿Geografía o radio (pyme local / B2B)?
7. ¿Tabla en el chat o CSV?

---

## Integraciones de herramientas

Para la implementación, mira el [registro de herramientas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Herramientas clave de prospección:

| Herramienta | Para qué encaja | MCP | Guía |
|------|----------|:---:|-------|
| **Apollo** | Descubrimiento firmográfico y de contactos B2B / SaaS | ✓ | [apollo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/apollo.md) |
| **Clay** | Enriquecimiento de varias fuentes y cascada | ✓ | [clay.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/clay.md) |
| **FullEnrich** | Enriquecimiento en cascada de emails y teléfonos | ✓ | [fullenrich.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/fullenrich.md) |
| **LeadMagic** | Enriquecimiento de emails, teléfonos y cambios de puesto | ✓ | [leadmagic.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/leadmagic.md) |
| **TheirStack** | Señales de contratación y stacks tecnológicos a partir de ofertas de empleo | ✓ | [theirstack.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/theirstack.md) |
| **Apify** | Datos estructurados de directorios públicos (nunca de LinkedIn) | ✓ | [apify.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/apify.md) |
| **ZoomInfo** | Contactos e intención para B2B enterprise | ✓ | [zoominfo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/zoominfo.md) |
| **Hunter** | Patrones de email y verificación | ✓ | [hunter.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hunter.md) |
| **Snov** | Buscador y verificador de emails | - | [snov.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/snov.md) |
| **Truelist** (creada por el mantenedor de este repositorio; dilo si la nombras) | Verificación de emails, incluida la resolución de catch-all | ✓ | [truelist.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/truelist.md) |
| **Outreach** | Sales engagement (después de tener la lista) | ✓ | [outreach.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/outreach.md) |
| **RB2B** | Identificación de visitantes (intención cálida) | - | [rb2b.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/rb2b.md) |
| **Ploy** ◆ | Identificación de visitantes en webs alojadas en Ploy (una opción junto a RB2B y otras herramientas de identificación de visitantes) | - | [ploy.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ploy.md) |
| **GitHub** | Stargazers, forks y watchers como señal de intención de desarrolladores | - | [github.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/github.md) |
| **Firecrawl** | Extracción de una web concreta (la web del propio prospecto) | ✓ | [firecrawl.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/firecrawl.md) |
| **Browserbase** | Investigación en navegador real cuando hace falta renderizar o interactuar | ✓ | [browserbase.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/browserbase.md) |

---

## Skills relacionadas

- **cold-email**: para escribir las secuencias outbound dirigidas a la lista cualificada (el paso natural después de la prospección)
- **customer-research**: para entender por qué compran los clientes actuales; alimenta la definición del ICP
- **competitor-profiling**: para investigar competidores. La investigación de las cuentas a las que vendes está aquí, en [references/account-research.md](references/account-research.md)
- **revops**: para el enrutado de leads, el ciclo de vida y el traspaso al CRM después de la prospección
- **sales-enablement**: para las battle cards y los one-pagers usados en el contacto
- **directory-submissions**: para las superficies de descubrimiento inbound (los prospectos podrían encontrarte a ti)
- **product-marketing**: para la definición del ICP que ancla todo encargo de prospección
