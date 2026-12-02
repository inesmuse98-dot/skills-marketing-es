# Skills de marketing para Claude, en español

53 skills que convierten a Claude (y a otros agentes de IA) en un equipo de marketing: CRO, copywriting, SEO, SEO para IA, anuncios, email, precios, ventas, lanzamientos y crecimiento.

Es la **versión en español** de [marketingskills](https://github.com/coreyhaines31/marketingskills), creado por **Corey Haines** y publicado con licencia MIT. La traducción y la adaptación al español de España son de [Inés Muse](https://inesmuse.com).

> Las fichas principales de cada skill (`SKILL.md`) están en español. Los documentos de consulta de cada carpeta `references/` siguen en inglés: Claude los lee igual de bien y así se pueden poner al día con el original.

## Qué es una skill

Una skill es un archivo de texto con el método completo para una tarea. Claude la carga solo cuando hace falta: si le pides «revisa mi página de precios», usa la skill **pricing** y la de **cro** y sigue su proceso paso a paso en vez de darte generalidades.

Todas parten de **product-marketing**: un documento con tu producto, tu público y tu posicionamiento (`.agents/product-marketing.md`) que el resto de skills lee antes de empezar. Empieza por ahí.

## Instalación

### Opción 1: con `npx skills` (recomendada)

```bash
# Todas las skills
npx skills add inesmuse98-dot/skills-marketing-es

# Solo algunas
npx skills add inesmuse98-dot/skills-marketing-es --skill cro copywriting

# Si lo instalas desde dentro de Claude Code, indica el agente
npx skills add inesmuse98-dot/skills-marketing-es -a claude-code
```

### Opción 2: como plugin de Claude Code

```bash
/plugin marketplace add inesmuse98-dot/skills-marketing-es
/plugin install skills-marketing-es
```

### Opción 3: copiarlas a mano

```bash
git clone https://github.com/inesmuse98-dot/skills-marketing-es.git
cp -r skills-marketing-es/skills/* .claude/skills/
```

Funciona con Claude Code y con cualquier agente compatible con el estándar de [Agent Skills](https://agentskills.io) (Codex, Cursor, Windsurf…).

## Cómo usarlas

No hace falta llamarlas por su nombre. Pide lo que necesitas y Claude elige la skill:

- «Mi landing no convierte, ¿qué cambio primero?» → **cro**
- «Escríbeme los textos de la página de inicio» → **copywriting**
- «¿Cuánto debería cobrar? ¿Subo precios?» → **pricing**
- «Prepárame una secuencia de emails de bienvenida» → **emails**
- «¿Por qué no salgo en las respuestas de ChatGPT?» → **ai-seo**

## Las 53 skills

| Skill | Para qué sirve |
|-------|----------------|
| [ab-testing](skills/ab-testing/) | Planificar, lanzar o interpretar A/B tests, o necesita una opinión sobre uno: si el resultado es real, si se puede parar, qué versión ha… |
| [ad-creative](skills/ad-creative/) | Escribir o valorar creatividades de anuncios, o pregunta qué anuncio, hook o ángulo lanzar o descartar: titulares, texto principal y… |
| [ads](skills/ads/) | Planificar, lanzar o arreglar anuncios de pago en Google, Meta y LinkedIn, o necesita una opinión sobre ellos: si los anuncios merecen… |
| [ai-seo](skills/ai-seo/) | Que lo citen y lo recomienden en las respuestas de IA (ChatGPT, Perplexity, AI Overviews), o pregunta por qué la IA cita a un… |
| [analytics](skills/analytics/) | Configurar o auditar la analítica, o pregunta si una métrica o una cifra está bien calculada, qué medir o cómo nombrar los eventos:… |
| [aso](skills/aso/) | Auditar u optimizar una ficha de la App Store o de Google Play, o pregunta qué título, palabras clave o capturas elegir o por qué las… |
| [attribution](skills/attribution/) | Saber qué marketing genera ingresos, o pregunta si un canal funciona de verdad, en qué cifras confiar o cómo acreditar los podcasts y el… |
| [churn-prevention](skills/churn-prevention/) | Reducir el churn (la tasa de bajas), o pregunta por qué cancelan los clientes, si ofrecer un descuento o una pausa: flujos de… |
| [co-marketing](skills/co-marketing/) | Partners de co-marketing o campañas conjuntas, o pregunta si un partner encaja, si importa que haya diferencia de tamaño o cómo… |
| [cold-email](skills/cold-email/) | Escribir o llevar prospección B2B en frío, o pregunta si funciona un arranque, un motivo para escribir o un email, o por qué nadie… |
| [community-marketing](skills/community-marketing/) | Crear o hacer crecer una comunidad online, o pregunta si una comunidad merece la pena, dónde alojarla o por qué los miembros no… |
| [competitor-profiling](skills/competitor-profiling/) | Investigar a la competencia y recogerla en fichas con fecha, o pregunta qué cobra un rival, qué afirma o qué está haciendo, o si una… |
| [competitors](skills/competitors/) | Crear o auditar páginas de comparativas y alternativas ('X vs Y', 'alternativa a X', 'mejores alternativas a X'), o pregunta qué puede… |
| [content-strategy](skills/content-strategy/) | Planificar contenido, o pregunta qué tema o pieza priorizar, sobre qué escribir o por qué los artículos no traen clientes: clústeres de… |
| [conversion-tracking](skills/conversion-tracking/) | Configurar, auditar o arreglar el seguimiento de conversiones hacia Google Ads, Meta, GA4, LinkedIn y TikTok, o pregunta por qué faltan… |
| [copy-editing](skills/copy-editing/) | Editar, afinar, corregir o refrescar un copy que ya existe, o pregunta si conservar, quitar o cambiar una línea, sin reescribirlo desde… |
| [copywriting](skills/copywriting/) | Escribir o reescribir el copy de una página (portada, landing, precios, funciones), o pregunta con qué titular, promesa o mensaje abrir.… |
| [cro](skills/cro/) | Más conversiones de una página o un formulario, o pregunta por qué una página no convierte, qué cambiar primero o si añadir o quitar un… |
| [customer-research](skills/customer-research/) | Hacer o sintetizar una investigación de clientes, o pregunta qué significan de verdad las citas, reseñas u opiniones de los clientes,… |
| [directory-submissions](skills/directory-submissions/) | Dar de alta un producto en directorios de startups, SaaS, IA, MCP y reseñas, o pregunta qué directorios merecen la pena o si las fichas… |
| [emails](skills/emails/) | Crear o mejorar secuencias de email automatizadas, o pregunta qué enviar, cuándo, o si un email o un flujo funciona: flujos de… |
| [events](skills/events/) | Planificar, organizar, patrocinar o dar charlas en eventos, o pregunta si un evento o un stand compensa el dinero: webinars, congresos,… |
| [free-tools](skills/free-tools/) | Planificar o crear una herramienta gratuita como forma de marketing, o pregunta si merece la pena una idea de herramienta o cuál elegir:… |
| [image](skills/image/) | Crear, generar, editar u optimizar imágenes de marketing, o pregunta qué enfoque seguir (generar, diseñar o fotografiar): cabeceras de… |
| [influencer-marketing](skills/influencer-marketing/) | Colaboraciones con creadores, influencers o embajadores, o pregunta qué creadores encajan, cuánto pagar, qué derechos comprar o si un… |
| [launch](skills/launch/) | Planificar el lanzamiento de un producto o de una función, o pregunta si está listo, cuándo anunciarlo o cómo llamar la atención:… |
| [lead-magnets](skills/lead-magnets/) | Planificar o mejorar un lead magnet, o pregunta qué regalar a cambio de emails o cuánto pedir a cambio (gating, campos del formulario):… |
| [link-building](skills/link-building/) | Backlinks y menciones que mejoren el posicionamiento y las citas en IA, o pregunta cómo conseguir que otras webs lo enlacen, si una… |
| [marketing-council](skills/marketing-council/) | La opinión de varios expertos sobre una decisión de marketing, o pregunta qué diría de ello un marketer famoso: un consejo simulado… |
| [marketing-ideas](skills/marketing-ideas/) | Ideas de marketing o tácticas de crecimiento para un producto de software, o pregunta qué probar para conseguir atención o los… |
| [marketing-loops](skills/marketing-loops/) | Una tarea de marketing recurrente que un agente de IA ejecute con una cadencia o un disparador, o pregunta qué debe hacer, recordar y… |
| [marketing-plan](skills/marketing-plan/) | Un plan completo de marketing o de salida al mercado para un cliente, una empresa a la que asesora o su propio producto, o pregunta cómo… |
| [marketing-psychology](skills/marketing-psychology/) | Aplicar la psicología al marketing, o pregunta por qué los compradores se comportan o valoran las cosas como lo hacen, o si una táctica… |
| [offers](skills/offers/) | Diseñar o mejorar la oferta en sí, o pregunta por qué no se vende o cómo crear urgencia de forma honesta: apilar valor, bonus,… |
| [onboarding](skills/onboarding/) | Mejorar el onboarding y la activación, o pregunta por qué los usuarios nuevos no se quedan o qué debería conseguir la primera sesión:… |
| [paywalls](skills/paywalls/) | Crear o mejorar paywalls dentro de la app y los momentos de upgrade, o pregunta cuándo y con cuánta insistencia pedir el pago a los… |
| [popups](skills/popups/) | Crear o mejorar popups, modales, slide-ins, barras fijas y banners, o pregunta si uno ayudará o molestará y cuándo mostrarlo: intención… |
| [pricing](skills/pricing/) | Fijar precios y empaquetado, o pregunta cuánto cobrar, si subir los precios o cómo mover a los clientes actuales: planes, métrica de… |
| [product-marketing](skills/product-marketing/) | Crear o actualizar el documento de contexto de marketing de producto (.agents/product-marketing.md), o pregunta qué debe incluir o si el… |
| [programmatic-seo](skills/programmatic-seo/) | Crear páginas SEO a escala a partir de plantillas y datos, o pregunta si un conjunto de páginas va a posicionar o va a parecer contenido… |
| [prospecting](skills/prospecting/) | Encontrar y cualificar prospectos para outbound, o pregunta a quién dirigirse primero, qué señal priorizar o dónde detectar compradores… |
| [public-relations](skills/public-relations/) | Salir en prensa y medios, o pregunta qué decirle a un periodista, si una historia tiene interés informativo o cómo gestionar una crisis:… |
| [referrals](skills/referrals/) | Programas de referidos y de afiliados o boca a boca, o pregunta qué premiar, cuánto pagar o con qué bucle empezar: incentivos de… |
| [reverse-engineer-marketing](skills/reverse-engineer-marketing/) | Saber cómo creció otra empresa y qué copiar, o pregunta qué hizo un competidor y cuándo: un registro con fechas de sus movimientos… |
| [revops](skills/revops/) | Diseñar las operaciones de ingresos (revenue operations), o pregunta cuándo un lead está listo para ventas o por qué ventas y marketing… |
| [sales-enablement](skills/sales-enablement/) | Material de ventas, o pregunta qué darle a un champion o a un comercial, o cómo responder a una objeción o defender el caso:… |
| [schema](skills/schema/) | Añadir, corregir o validar marcado schema (JSON-LD), o pregunta qué tipo encaja con una página o si un marcado está permitido: product,… |
| [seo-audit](skills/seo-audit/) | Auditar o diagnosticar el SEO, o pregunta por qué ha caído el tráfico, por qué una página no posiciona o si una configuración como las… |
| [signup](skills/signup/) | Mejorar los flujos de alta, registro e inicio de prueba, o pregunta qué campos o pasos quitar o si pedir tarjeta: SSO y abandonos antes… |
| [site-architecture](skills/site-architecture/) | Planificar o reestructurar una web, o pregunta qué páginas necesita o dónde encaja algo: jerarquía, navegación, estructura de URL,… |
| [sms](skills/sms/) | Hacer marketing por SMS, MMS o WhatsApp, o pregunta si merece la pena mandar mensajes de texto o si un mensaje está permitido: carrito… |
| [social](skills/social/) | Contenido orgánico para LinkedIn, X, Instagram, TikTok o Facebook, o pregunta qué publicar, qué formato priorizar o desde qué cuenta:… |
| [video](skills/video/) | Crear vídeo con herramientas de IA o con código, o pregunta qué enfoque usar (grabación de pantalla, avatar de IA, generado o con… |

## Créditos y licencia

- Original: [marketingskills](https://github.com/coreyhaines31/marketingskills), de [Corey Haines](https://corey.co). Todo el mérito del método es suyo.
- Traducción al español: [Inés Muse](https://inesmuse.com).
- Licencia MIT: puedes usarlo, cambiarlo y compartirlo. Ver [LICENSE](LICENSE), que conserva el aviso de copyright original.

Basado en la versión 2.14.30 del original. Si ves una traducción mejorable, abre un issue.
