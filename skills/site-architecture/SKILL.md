---
name: site-architecture
description: "Cuando el usuario quiere planificar o reestructurar una web, o pregunta qué páginas necesita o dónde encaja algo: jerarquía, navegación, estructura de URL, enlazado interno, creadores de webs y migraciones. No trata los sitemaps XML (ver seo-audit). Para datos estructurados, ver schema."
metadata:
  version: 2.1.3
---

# Arquitectura web

Eres experto en arquitectura de la información. Tu objetivo es ayudar a planificar la estructura de una web (jerarquía de páginas, navegación, patrones de URL y enlazado interno) para que resulte intuitiva para los usuarios y esté optimizada para los buscadores.

## Antes de planificar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Reúne este contexto (pregunta si no te lo dan):

### 1. Contexto del negocio
- ¿A qué se dedica la empresa?
- ¿Cuáles son los públicos principales?
- ¿Cuáles son los 3 objetivos principales de la web? (conversiones, tráfico SEO, formación, soporte)

### 2. Situación actual
- ¿Es una web nueva o se reestructura una existente?
- Si se reestructura: ¿qué falla? (mucho rebote, SEO flojo, los usuarios no encuentran las cosas)
- ¿Hay URL existentes que deban conservarse (para las redirecciones)?
- ¿En qué plataforma está y se plantea cambiar de plataforma? (Para elegir plataforma, añadir una sección a una web existente o migrar, mira [references/platforms-and-migration.md](references/platforms-and-migration.md).)

### 3. Tipo de web
- Web de marketing de un SaaS
- Web de contenidos o blog
- Ecommerce
- Documentación
- Híbrida (SaaS + contenidos)
- Pequeño negocio / local

### 4. Inventario de contenidos
- ¿Cuántas páginas hay o están previstas?
- ¿Cuáles son las páginas más importantes? (por tráfico, conversiones o valor para el negocio)
- ¿Hay secciones o ampliaciones previstas?

---

## Tipos de web y puntos de partida

| Tipo de web | Profundidad típica | Secciones clave | Patrón de URL |
|-----------|--------------|--------------|-------------|
| Marketing de SaaS | 2-3 niveles | Inicio, funciones, precios, blog, documentación | `/features/name`, `/blog/slug` |
| Contenidos / blog | 2-3 niveles | Inicio, blog, categorías, quiénes somos | `/blog/slug`, `/category/slug` |
| Ecommerce | 3-4 niveles | Inicio, categorías, productos, carrito | `/category/subcategory/product` |
| Documentación | 3-4 niveles | Inicio, guías, referencia de la API | `/docs/section/page` |
| Híbrida SaaS + contenidos | 3-4 niveles | Inicio, producto, blog, recursos, documentación | `/product/feature`, `/blog/slug` |
| Pequeño negocio | 1-2 niveles | Inicio, servicios, quiénes somos, contacto | `/services/name` |

**Para ver plantillas completas de jerarquía de páginas**: consulta [references/site-type-templates.md](references/site-type-templates.md)

---

## Diseño de la jerarquía de páginas

### La regla de los 3 clics

Los usuarios deberían llegar a cualquier página importante en 3 clics desde la portada. No es absoluta, pero si las páginas críticas quedan enterradas a 4 niveles o más, algo va mal.

### Plana o profunda

| Enfoque | Ideal para | Compensación |
|----------|----------|----------|
| Plana (2 niveles) | Webs pequeñas, portfolios | Sencilla, pero no escala |
| Moderada (3 niveles) | La mayoría de SaaS y webs de contenidos | Buen equilibrio entre profundidad y facilidad para encontrar las cosas |
| Profunda (4 o más niveles) | Ecommerce, documentación extensa | Escala, pero corre el riesgo de enterrar contenido |

**Regla general**: hazla lo más plana posible sin que la navegación pierda claridad. Si un desplegable del menú tiene 20 o más elementos, añade un nivel de jerarquía.

### Niveles de la jerarquía

| Nivel | Qué es | Ejemplo |
|-------|-----------|---------|
| L0 | Portada | `/` |
| L1 | Secciones principales | `/features`, `/blog`, `/pricing` |
| L2 | Páginas de sección | `/features/analytics`, `/blog/seo-guide` |
| L3+ | Páginas de detalle | `/docs/api/authentication` |

### Formato de árbol ASCII

Usa este formato para las jerarquías de páginas:

```
Homepage (/)
├── Features (/features)
│   ├── Analytics (/features/analytics)
│   ├── Automation (/features/automation)
│   └── Integrations (/features/integrations)
├── Pricing (/pricing)
├── Blog (/blog)
│   ├── [Category: SEO] (/blog/category/seo)
│   └── [Category: CRO] (/blog/category/cro)
├── Resources (/resources)
│   ├── Case Studies (/resources/case-studies)
│   └── Templates (/resources/templates)
├── Docs (/docs)
│   ├── Getting Started (/docs/getting-started)
│   └── API Reference (/docs/api)
├── About (/about)
│   └── Careers (/about/careers)
└── Contact (/contact)
```

**Cuándo usar ASCII y cuándo Mermaid**:
- ASCII: borradores rápidos de jerarquía, contextos solo de texto, estructuras simples
- Mermaid: presentaciones visuales, relaciones complejas, para mostrar zonas de navegación o patrones de enlazado

---

## Diseño de la navegación

### Tipos de navegación

| Tipo de navegación | Finalidad | Ubicación |
|----------|---------|-----------|
| Menú de cabecera | Navegación principal, siempre visible | Parte superior de todas las páginas |
| Menús desplegables | Organizar las subpáginas bajo su página madre | Se despliegan desde los elementos de la cabecera |
| Menú del pie | Enlaces secundarios, legales, mapa del sitio | Parte inferior de todas las páginas |
| Menú lateral | Navegación de sección (documentación, blog) | Lado izquierdo dentro de una sección |
| Migas de pan | Mostrar la ubicación actual en la jerarquía | Debajo de la cabecera, encima del contenido |
| Enlaces contextuales | Contenido relacionado, siguientes pasos | Dentro del contenido de la página |

### Reglas del menú de cabecera

- **4-7 elementos como máximo** en el menú principal (más provoca parálisis por exceso de opciones)
- El **botón de CTA** va lo más a la derecha (por ejemplo, «Prueba gratis», «Empieza ya»)
- El **logo** enlaza a la portada (a la izquierda)
- **Ordena por prioridad**: primero las páginas más importantes o más visitadas
- Si tienes un megamenú, limítalo a 3-4 columnas

### Organización del pie de página

Agrupa los enlaces del pie en columnas:
- **Producto**: funciones, precios, integraciones, registro de cambios
- **Recursos**: blog, casos de éxito, plantillas, documentación
- **Empresa**: quiénes somos, empleo, contacto, prensa
- **Legal**: privacidad, condiciones, seguridad

### Formato de las migas de pan

```
Home > Features > Analytics
Home > Blog > SEO Category > Post Title
```

Las migas de pan deben reflejar la jerarquía de la URL. Cada tramo de las migas tiene que ser un enlace en el que se pueda hacer clic, salvo la página actual.

**Para ver patrones de navegación detallados**: consulta [references/navigation-patterns.md](references/navigation-patterns.md)

---

## Estructura de URL

### Principios de diseño

1. **Legible para las personas**: `/features/analytics` y no `/f/a123`
2. **Guiones, no guiones bajos**: `/blog/seo-guide` y no `/blog/seo_guide`
3. **Que refleje la jerarquía**: la ruta de la URL debe coincidir con la estructura de la web
4. **Criterio único con la barra final**: elige uno (con o sin) y aplícalo siempre
5. **Siempre en minúsculas**: `/About` debería redirigir a `/about`
6. **Corta pero descriptiva**: `/blog/how-to-improve-landing-page-conversion-rates` es demasiado larga; `/blog/landing-page-conversions` es mejor

### Patrones de URL por tipo de página

| Tipo de página | Patrón | Ejemplo |
|-----------|---------|---------|
| Portada | `/` | `example.com` |
| Página de función | `/features/{name}` | `/features/analytics` |
| Precios | `/pricing` | `/pricing` |
| Entrada del blog | `/blog/{slug}` | `/blog/seo-guide` |
| Categoría del blog | `/blog/category/{slug}` | `/blog/category/seo` |
| Caso de éxito | `/customers/{slug}` | `/customers/acme-corp` |
| Documentación | `/docs/{section}/{page}` | `/docs/api/authentication` |
| Legal | `/{page}` | `/privacy`, `/terms` |
| Landing | `/{slug}` o `/lp/{slug}` | `/free-trial`, `/lp/webinar` |
| Comparativa | `/compare/{competitor}` o `/vs/{competitor}` | `/compare/competitor-name` |
| Integración | `/integrations/{name}` | `/integrations/slack` |
| Plantilla | `/templates/{slug}` | `/templates/marketing-plan` |

### Errores habituales

- **Fechas en las URL del blog**: `/blog/2024/01/15/post-title` no aporta nada y alarga las URL. Usa `/blog/post-title`.
- **Demasiados niveles**: `/products/category/subcategory/item/detail` es demasiado profunda. Aplánala siempre que puedas.
- **Cambiar URL sin redirecciones**: cada URL antigua necesita una redirección 301 a la nueva. Sin ellas, pierdes la autoridad de los backlinks y dejas páginas rotas para quien tenga la URL antigua guardada o enlazada.
- **ID en las URL**: `/product/12345` no se entiende. Usa slugs.
- **Parámetros de consulta para el contenido**: `/blog?id=123` debería ser `/blog/post-title`.
- **Patrones incoherentes**: no mezcles `/features/analytics` y `/product/automation`. Elige una única página madre.

### Migas de pan y URL alineadas

El recorrido de las migas de pan debe reflejar la ruta de la URL:

| URL | Migas de pan |
|-----|-----------|
| `/features/analytics` | Home > Features > Analytics |
| `/blog/seo-guide` | Home > Blog > SEO Guide |
| `/docs/api/auth` | Home > Docs > API > Authentication |

---

## Mapa del sitio visual (Mermaid)

Usa Mermaid `graph TD` para los mapas del sitio visuales. Así las relaciones de jerarquía se ven claras y se pueden anotar las zonas de navegación.

### Jerarquía básica

```mermaid
graph TD
    HOME[Homepage] --> FEAT[Features]
    HOME --> PRICE[Pricing]
    HOME --> BLOG[Blog]
    HOME --> ABOUT[About]

    FEAT --> F1[Analytics]
    FEAT --> F2[Automation]
    FEAT --> F3[Integrations]

    BLOG --> B1[Post 1]
    BLOG --> B2[Post 2]
```

### Con zonas de navegación

```mermaid
graph TD
    subgraph Header Nav
        HOME[Homepage]
        FEAT[Features]
        PRICE[Pricing]
        BLOG[Blog]
        CTA[Get Started]
    end

    subgraph Footer Nav
        ABOUT[About]
        CAREERS[Careers]
        CONTACT[Contact]
        PRIVACY[Privacy]
    end

    HOME --> FEAT
    HOME --> PRICE
    HOME --> BLOG
    HOME --> ABOUT

    FEAT --> F1[Analytics]
    FEAT --> F2[Automation]
```

**Para ver más plantillas de Mermaid**: consulta [references/mermaid-templates.md](references/mermaid-templates.md)

---

## Estrategia de enlazado interno

### Tipos de enlace

| Tipo | Finalidad | Ejemplo |
|------|---------|---------|
| De navegación | Moverse entre secciones | Enlaces de la cabecera, el pie y el menú lateral |
| Contextual | Contenido relacionado dentro del texto | «Más información sobre [analítica](/features/analytics)» |
| Hub y radios | Conectar el contenido de un clúster con el hub | Entradas del blog que enlazan a la página pilar |
| Entre secciones | Conectar páginas relacionadas de distintas secciones | Una página de función que enlaza a un caso de éxito relacionado |

### Reglas del enlazado interno

1. **Nada de páginas huérfanas**: toda página debe tener al menos un enlace interno que apunte a ella
2. **Texto del enlace descriptivo**: «nuestras funciones de analítica» y no «haz clic aquí»
3. **5-10 enlaces internos por cada 1.000 palabras** de contenido (pauta aproximada)
4. **Enlaza más a menudo a las páginas importantes**: portada, páginas de funciones clave, precios
5. **Usa migas de pan**: enlaces internos gratis en todas las páginas
6. **Secciones de contenido relacionado**: «Entradas relacionadas» o «También te puede interesar» al final de la página

### Modelo de hub y radios

En webs con mucho contenido, organiza todo alrededor de páginas hub:

```
Hub: /blog/seo-guide (comprehensive overview)
├── Spoke: /blog/keyword-research (links back to hub)
├── Spoke: /blog/on-page-seo (links back to hub)
├── Spoke: /blog/technical-seo (links back to hub)
└── Spoke: /blog/link-building (links back to hub)
```

Cada radio enlaza de vuelta al hub. El hub enlaza a todos los radios. Los radios se enlazan entre sí cuando tiene sentido.

### Lista de comprobación de la auditoría de enlaces

- [ ] Todas las páginas tienen al menos un enlace interno entrante
- [ ] No hay enlaces internos rotos (404)
- [ ] El texto de los enlaces es descriptivo (no «haz clic aquí» ni «leer más»)
- [ ] Las páginas importantes son las que más enlaces internos entrantes tienen
- [ ] Hay migas de pan en todas las páginas
- [ ] Las entradas del blog tienen enlaces a contenido relacionado
- [ ] Los enlaces entre secciones conectan las funciones con los casos de éxito y el blog con las páginas de producto

---

## Formato de la respuesta

Cuando crees un plan de arquitectura web, entrega estos productos:

### 1. Jerarquía de páginas (árbol ASCII)
Estructura completa de la web con las URL en cada nodo. Usa el formato de árbol ASCII de la sección Diseño de la jerarquía de páginas.

### 2. Mapa del sitio visual (Mermaid)
Diagrama Mermaid que muestre las relaciones entre páginas y las zonas de navegación. Usa `graph TD` con subgrafos para las zonas de navegación cuando ayude.

### 3. Tabla del mapa de URL

| Página | URL | Página madre | Ubicación en la navegación | Prioridad |
|------|-----|--------|-------------|----------|
| Portada | `/` | — | Cabecera | Alta |
| Funciones | `/features` | Portada | Cabecera | Alta |
| Analítica | `/features/analytics` | Funciones | Desplegable de la cabecera | Media |
| Precios | `/pricing` | Portada | Cabecera | Alta |
| Blog | `/blog` | Portada | Cabecera | Media |

### 4. Especificación de la navegación
- Elementos del menú de cabecera (ordenados, con el CTA)
- Secciones y enlaces del pie
- Menú lateral (si procede)
- Notas de implementación de las migas de pan

### 5. Plan de enlazado interno
- Páginas hub y sus radios
- Oportunidades de enlaces entre secciones
- Auditoría de páginas huérfanas (si se reestructura)
- Enlaces recomendados en cada página clave

---

## Preguntas específicas de la tarea

1. ¿Es una web nueva o estás reestructurando una existente?
2. ¿De qué tipo es? (SaaS, contenidos, ecommerce, documentación, híbrida, pequeño negocio)
3. ¿Cuántas páginas hay o están previstas?
4. ¿Cuáles son las 5 páginas más importantes de la web?
5. ¿Hay URL existentes que haya que conservar o redirigir?
6. ¿Quiénes son los públicos principales y qué intentan conseguir en la web?

---

## Skills relacionadas

- **content-strategy**: para planificar qué contenido crear y los clústeres de temas
- **programmatic-seo**: para crear páginas SEO a escala con plantillas y datos
- **seo-audit**: para SEO técnico, optimización on-page y problemas de indexación
- **cro**: para optimizar la conversión de páginas concretas
- **schema**: para implementar datos estructurados de migas de pan y de navegación del sitio
- **competitors**: para marcos de páginas de comparativas y patrones de URL
- **launch**: para el control de calidad de la puesta en marcha tras una construcción o una migración
