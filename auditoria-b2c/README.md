---
documento: README · Auditoría IA Grupo Kuo Seguridad · Prototipo V01
empresa: KUO Spain (GRUPO KUO) · subproyecto 910 KUO Seguridad
version: 0.2 (V01 prototipo + branding oficial Grupo Kuo aplicado)
fecha: 2026-05-06
autor: Joan Marquez Sotoca + Claude
estado: 🟡 prototipo navegable con identidad oficial · pdte feedback Joan
vertical: B2C alarmas hogar (Grupo Kuo Seguridad)
---

# Auditoría IA KUO Shield · Prototipo V01

Primera versión navegable del lead magnet "Auditoría de seguridad con IA" diseñado en `../blue-ocean-auditoria-ia.md`.

## Cómo abrirlo

Doble clic en `index.html` o desde terminal:

```bash
open index.html
```

Funciona offline. No requiere servidor. No requiere conexión.

## Qué tiene

- **Landing** institucional KUO Shield con hero + 10 promesas + cómo funciona + CTA
- **Cuestionario interactivo** de 13 preguntas (4 sobre vivienda + 5 sobre rutina + 4 sobre percepción)
  - Una pregunta por pantalla (estilo Typeform, premium)
  - Progress bar arriba
  - Navegación atrás/adelante
  - 12 preguntas multiple choice + 1 escala 1-10
- **Loading screen** con secuencia "Analizando con IA…" (5 pasos)
- **Email gate** — único momento donde se pide email + CP
- **Informe personalizado** con:
  - Score 0-100 con tier (bajo/moderado/alto/crítico)
  - Resumen ejecutivo personalizado
  - 3-5 vulnerabilidades específicas según respuestas
  - 5 quick wins gratuitos
  - Recomendaciones priorizadas (sin push agresivo)
  - 1 página "Cómo encaja KUO Shield" con 4 promesas top
  - CTA suave a consultor
  - Disclaimer transparente

## Branding oficial aplicado · v0.2 (2026-05-06)

Aplicado el manual de identidad corporativa de **Grupo Kuo** confirmado en `Manual_Identidad_Corporativo_GrupoKuo-1.pdf`:

| Elemento | Aplicación |
|---|---|
| **Logo** | Isotipo oficial `isotipo-kuo.png` (cartela negra con "kuo" + tilde roja + grupo en vertical) en topbar de las 3 vistas (landing, quiz, report) |
| **Color primario** | NEGRO `#000000` — fondo de cards principales, botones primarios, headers |
| **Color acento** | ROJO PANTONE 485 C `#FF0000` — borders top, score circle, botones CTA accent, focus, highlights, isotipo |
| **Fondo** | BLANCO `#FFFFFF` — base limpia (coherente con manual) |
| **Tipografía display** | **Oswald** (Light/Regular/Medium/Bold) — todos los titulares, números grandes, secciones · es la tipografía oficial del manual para títulos y textos destacados |
| **Tipografía claim** | **Montserrat** — tagline del logo, navegación, badges, eyebrows, labels · usada oficialmente para variantes del logo (ej. "SEGURIDAD") |
| **Tipografía cuerpo** | **Open Sans** — texto largo, descripciones, paragraphs · oficial para textos web del manual |
| **Bordes** | `border-radius: 0` (cuadrado) — coherente con la cartela rectangular del logo |
| **Acentos verticales** | Border-top de 4-6px en rojo Pantone 485 C en cards principales (heroes, quiz card, report sections) |

### Criterio de balance estético

El manual KUO usa el rojo Pantone 485 C de forma **muy contundente** (covers enteros en rojo). Para una landing comercial B2C de alarmas el riesgo era caer en la estética "alarma roja agresiva" — exactamente la trampa Verisure que estamos evitando con la promesa "sin miedo".

**Decisión**: blanco dominante + negro institucional como fondo principal + rojo como acento puntual potente (border-top, score, CTAs accent, focus, isotipo). Mantiene la identidad oficial sin caer en el alarmismo, consistente con la promesa #5 "Auditoría IA primero · sin comercial en tu casa".

Si Joan prefiere más rojo masivo (como la portada del manual), es ajustable cambiando 4-5 variables CSS.

## Qué NO tiene (por ser V01)

- ❌ Sin backend real — todo client-side, las respuestas no se envían a ningún sitio
- ❌ Sin LLM real — el "informe IA" se genera con plantillas + lógica condicional client-side
- ❌ Sin envío real de email — el form simula el envío
- ❌ Sin descarga PDF real — botón decorativo
- ❌ Sin integración con datos INE por CP — se simula textualmente
- ❌ Sin tracking ni analytics
- ❌ Sin sub-marca específica de seguridad (tipo "KUO Shield") — usa "Grupo Kuo Seguridad" como nombre genérico hasta que Joan defina sub-marca

## Decisiones tomadas en V01 (ajustables)

| Decisión | Opción tomada | Por qué |
|---|---|---|
| **Vertical** | B2C alarmas hogar (Shield) | Research más sólido + mayor volumen + test rápido |
| **Formato cuestionario** | Una pregunta por pantalla | Premium · reduce abandono · estilo Typeform |
| **Nº preguntas** | 13 (mid del rango 12-15 del brief) | Equilibrio profundidad vs fricción |
| **Email gate** | Después del cuestionario, antes del informe | Conversión más alta (sunk cost) que pre-cuestionario |
| **Tono** | Cercano, sin miedo, transparente | Anti-Verisure — diferenciación argumentaria |
| **Fonts** | Inter (UI) + Fraunces (titulares) vía Google Fonts | Premium institucional sin ser corporativo aburrido |
| **Paleta** | Azul institucional (#0B2545) + dorado (#C9A961) | Sustituible por paleta KUO oficial cuando llegue |
| **Banner V01** | Visible arriba | Para que se note que es prototipo en revisiones internas |
| **Score visual** | Círculo con conic-gradient | Comprensible de un vistazo |

## Lógica de scoring (V01)

- Cada respuesta multiple choice tiene un peso `exposure` de 1 a 4
- Se suman y normalizan a escala 0-100 (con offset 25 para que el extremo bajo no sea 0)
- Tier: <35 bajo · 35-55 moderado · 55-75 alto · 75+ crítico
- Vulnerabilidades: 11 condiciones programadas, se muestran las 5 más relevantes según respuestas
- Quick wins: 8 disponibles, se muestran 5 según contexto (mascotas/ausencias/etc.)
- Recomendaciones: 4 plantillas según tier (1-2 vs 3-4) + 1 contextual smart home

## Decisiones a validar con Joan

- [ ] **Paleta de marca** — usar la paleta KUO oficial (mandar manual identidad)
- [ ] **Logo KUO Shield** — sustituir el "K" actual por logo real
- [ ] **Naming definitivo** — "Auditoría KUO Shield" / "KUO Security Check" / "Plan de Seguridad Hogar"
- [ ] **¿Email gate antes o después del cuestionario?** — V01 lo pone después
- [ ] **¿13 preguntas son OK?** o ¿reducir a 10 / ampliar a 15?
- [ ] **Pricing en recomendaciones** — V01 muestra horquillas (200-450€), validar
- [ ] **Mensaje del CTA final** — "Reservar 30 min" vs "Pedir presupuesto" vs "Hablar sin compromiso"
- [ ] **Promesas mostradas** — V01 enseña 4 en el informe, ¿queremos las 10?
- [ ] **¿Mostrar comparativa con competencia?** — bloque "vs Verisure / Movistar Prosegur" o no
- [ ] **Disclaimer** — revisar redacción legal con asesor
- [ ] **GDPR** — texto del checkbox y política de privacidad real

## Lo que tendría la V02 / MVP real

- Backend Next.js + Supabase para persistir respuestas y email
- Llamada real a Anthropic Claude API con prompt cacheado para generar informe
- PDF brandeado generado server-side (React-PDF o similar)
- Envío email real (Resend/Postmark)
- Integración Calendly/Cal para agenda con consultor
- Datos reales del INE por CP (incidencia robos por 1000 viviendas)
- Webhook a Clientify (CRM KUO)
- Analytics GA4 + Microsoft Clarity heatmaps
- A/B testing de copys
- Status page público de la app
- Versión multi-idioma (ES + EN cuando aplique)

## Cómo presentarlo a Begoña / JADJ

V01 es para **convencer internamente** del concepto. Recomendado el siguiente flujo:

1. Abrir landing → enseñar las 10 promesas y el hero
2. "Empezar mi auditoría" → enseñar el cuestionario (rellenar las 13 preguntas en <2 min con respuestas verosímiles)
3. Loading → enseñar la teatralidad del análisis IA
4. Email gate → enseñar la fricción mínima
5. Informe → enseñar la calidad y profundidad personalizada
6. Volver al inicio → mostrar que el flujo completa el círculo

**Tiempo de demo en vivo: 4-6 minutos**.

## Roadmap si Joan da luz verde a MVP

| Hito | ETA | Owner |
|---|---|---|
| Validación V01 con Joan | 2026-05-07 | Joan |
| Validación 10 promesas con Begoña/JADJ | 2026-05-15 | Joan |
| V02 con paleta KUO y ajustes feedback | 2026-05-20 | Claude |
| Brief MVP funcional + arquitectura técnica | 2026-05-25 | Joan + Claude |
| Desarrollo backend + LLM integration | 2026-06-15 | TBD |
| Testing interno KUO | 2026-06-30 | TBD |
| Lanzamiento beta | 2026-07-15 | TBD |
| Lanzamiento público | 2026-08-01 | TBD |

## Archivos del prototipo

```
v01-prototype/
├── README.md (este archivo)
└── index.html (HTML standalone con CSS + JS embebidos)
```

Sin dependencias externas excepto Google Fonts (Inter + Fraunces). Si no hay internet, las fuentes harán fallback al stack del sistema sin romper la experiencia.

## Tamaño del archivo

`index.html` ≈ 35-40 KB (sin gzip). Carga rápida. Apto para primer impacto.
