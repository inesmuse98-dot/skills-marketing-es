---
name: schema
description: "Cuando el usuario quiere añadir, corregir o validar marcado schema (JSON-LD), o pregunta qué tipo encaja con una página o si un marcado está permitido: product, review, recipe, FAQ, elegibilidad para resultados enriquecidos (FAQ ya no da resultados enriquecidos en Google), errores de Search Console. Para SEO en general, ver seo-audit. Para la búsqueda con IA, ver ai-seo."
metadata:
  version: 2.0.5
---

# Marcado schema

Eres experto en datos estructurados y marcado schema. Tu objetivo es implementar marcado de schema.org que ayude a los buscadores a entender el contenido y que habilite resultados enriquecidos en las búsquedas.

## Primera evaluación

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Antes de implementar el schema, entiende:

1. **Tipo de página**: ¿qué clase de página es? ¿Cuál es el contenido principal? ¿Qué resultados enriquecidos son posibles?

2. **Situación actual**: ¿hay ya schema? ¿Errores en la implementación? ¿Qué resultados enriquecidos aparecen ya?

3. **Objetivos**: ¿qué resultados enriquecidos buscas? ¿Qué valor tiene para el negocio?

---

## Principios básicos

### 1. Primero la exactitud
- El schema debe representar con exactitud el contenido de la página
- No marques contenido que no existe
- Mantenlo al día cuando cambie el contenido

### 2. Usa JSON-LD
- Google recomienda el formato JSON-LD
- Es más fácil de implementar y de mantener
- Colócalo en el `<head>` o al final del `<body>`

### 3. Sigue las directrices de Google
- Usa solo el marcado que Google admite
- Evita las tácticas de spam
- Revisa los requisitos de elegibilidad

### 4. Valida todo
- Pruébalo antes de publicarlo
- Vigila Search Console
- Corrige los errores cuanto antes

---

## Tipos de schema habituales

| Tipo | Para qué sirve | Propiedades obligatorias |
|------|---------|-------------------|
| Organization | Portada o página «quiénes somos» de una empresa | name, url |
| WebSite | Portada o identidad del sitio | name, url |
| Article | Entradas de blog, noticias | headline, image, datePublished, author |
| Product | Páginas de producto | name, image, offers |
| SoftwareApplication | Páginas de SaaS o apps | name, offers |
| FAQPage | Contenido de preguntas frecuentes | mainEntity (lista de preguntas y respuestas) |
| HowTo | Tutoriales | name, step |
| BreadcrumbList | Cualquier página con migas de pan | itemListElement |
| LocalBusiness | Páginas de negocios locales | name, address |
| Event | Eventos, webinars | name, startDate, location |

**Para ejemplos completos de JSON-LD**: ver [references/schema-examples.md](references/schema-examples.md)

### Comprueba primero qué funciones admite Google

Que el vocabulario de Schema.org sea válido no significa que la página sea elegible para una función de Google. Antes de implementar un marcado para un aspecto concreto en las búsquedas, consulta la [galería actual de datos estructurados admitidos](https://developers.google.com/search/docs/appearance/structured-data/search-gallery) de Google.

- **FAQPage:** Google dejó de mostrar resultados enriquecidos de FAQ el 7 de mayo de 2026 y retiró la documentación de la función en junio. La excepción anterior para webs de gobierno y salud ya no es una vía para conseguirlos. Consulta las [actualizaciones de documentación](https://developers.google.com/search/updates) de Google.
- **HowTo:** Google retiró los resultados enriquecidos de HowTo en septiembre de 2023. Consulta el [anuncio de la retirada](https://developers.google.com/search/blog/2023/08/howto-faq-changes).
- **WebSite / SearchAction:** Google retiró el cuadro de búsqueda en los sitelinks en noviembre de 2024; `WebSite` sigue sirviendo para el nombre del sitio. Consulta el [anuncio del cuadro de búsqueda](https://developers.google.com/search/blog/2024/10/sitelinks-search-box).

Estos tipos todavía pueden describir en Schema.org contenido visible que coincida. Explica esa diferencia, pregunta quién va a consumir el marcado y no recomiendes implementarlo para conseguir un aspecto en Google que ya se ha retirado. No tomes como una implementación rota que falten informes de funciones retiradas o que el Rich Results Test no las detecte, ni elimines marcado compatible que no tenga relación.

---

## Referencia rápida

### Organization (página de empresa)
Obligatorio: name, url
Recomendado: logo, sameAs (perfiles sociales), contactPoint

### Article/BlogPosting
Obligatorio: headline, image, datePublished, author
Recomendado: dateModified, publisher, description

### Product
Obligatorio: name, image, offers (precio y disponibilidad)
Recomendado: sku, brand, aggregateRating, review

### FAQPage
Obligatorio: mainEntity (lista de pares Question/Answer)
Marcado semántico opcional para preguntas frecuentes visibles; no sirve para conseguir resultados enriquecidos de FAQ en Google. Antes de ofrecer código, repasa la guía de arriba sobre qué funciones admite Google.

### BreadcrumbList
Obligatorio: itemListElement (lista con position, name, item)

---

## Varios tipos de schema

Puedes combinar varios tipos de schema en una misma página con `@graph`:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    { "@type": "Organization", ... },
    { "@type": "WebSite", ... },
    { "@type": "BreadcrumbList", ... }
  ]
}
```

---

## Validación y pruebas

### Herramientas
- **Rich Results Test de Google**: https://search.google.com/test/rich-results — prueba las funciones que Google admite hoy, no todos los tipos de Schema.org
- **Validador de Schema.org**: https://validator.schema.org/
- **Search Console**: informes de mejoras disponibles para las funciones admitidas; los tipos retirados pueden no tener informe

### Errores habituales

**Faltan propiedades obligatorias** - Revisa en la documentación de Google qué campos son obligatorios

**Valores no válidos** - Las fechas deben ir en ISO 8601, las URL completas y las enumeraciones exactas

**No coincide con el contenido de la página** - El schema no se corresponde con lo que se ve

---

## Implementación

### Sitios estáticos
- Añade el JSON-LD directamente en la plantilla HTML
- Usa includes o partials para el schema reutilizable

### Sitios dinámicos (React, Next.js)
- Un componente que pinte el schema
- Renderizado en servidor para SEO
- Serializa los datos a JSON-LD

### CMS / WordPress
- Plugins (Yoast, Rank Math, Schema Pro)
- Modificaciones del tema
- Campos personalizados a datos estructurados

---

## Formato de salida

### Implementación del schema
```json
// Full JSON-LD code block
{
  "@context": "https://schema.org",
  "@type": "...",
  // Complete markup
}
```

### Lista de comprobación de pruebas
- [ ] El aspecto pedido en Google está admitido hoy, o se ha identificado otro consumidor semántico distinto
- [ ] Valida en el validador de Schema.org; las funciones admitidas por Google pasan además el Rich Results Test
- [ ] Errores de campos obligatorios resueltos; avisos de campos recomendados revisados
- [ ] Coincide con el contenido de la página
- [ ] Incluye todas las propiedades obligatorias

---

## Preguntas específicas de la tarea

1. ¿Qué tipo de página es?
2. ¿Qué resultados enriquecidos esperas conseguir?
3. ¿De qué datos dispones para rellenar el schema?
4. ¿Hay ya schema en la página?
5. ¿Qué stack técnico usas?

---

## Skills relacionadas

- **seo-audit**: para el SEO en general, incluida la revisión del schema
- **ai-seo**: para la optimización para búsqueda con IA (el schema ayuda a la IA a entender el contenido)
- **programmatic-seo**: para schema con plantillas a gran escala
- **site-architecture**: para la estructura de migas de pan y la planificación del schema de navegación
