---
documento: README · Auditoría IA Grupo Kuo 360 (B2B) · Prototipo V01
empresa: KUO Spain (GRUPO KUO) · subproyecto 910 KUO Seguridad
version: 0.1 (V01 prototipo B2B · sin backend)
fecha: 2026-05-06
autor: Joan Marquez Sotoca + Claude
estado: 🟡 prototipo navegable · pdte feedback Joan + equipo
vertical: B2B Seguridad Corporativa (KUO 360 / KUO 360 Critical)
audiencia: Director de Seguridad · Facility Manager · CISO · Director de Operaciones
---

# Auditoría IA Grupo Kuo 360 · Prototipo V01 B2B

Variante B2B del prototipo de auditoría IA. Pareja con la versión B2C en `../v01-prototype/`. Misma identidad de marca Grupo Kuo. Tono y profundidad técnica diferentes.

## Cómo abrirlo

Doble clic en `index.html` o desde terminal:

```bash
open index.html
```

Demos disponibles desde el banner V01:
- **Inicial** — pyme industrial 100-500 emp, sin ENS, vigilancia mixta, sin SOC, 4-10 incidentes
- **Reactivo** — mid-market financiero 500-2000, ENS Medio, alarma OK, MSSP, gap regulatorio NIS2
- **Estructurado** — retail 2000+ con ENS Medio, CCTV IA, SOC mixto, comité formal
- **Op. Crítico** — operador crítico energético, ENS Alto, NIS2 esencial, SOC 24x7, comité formal

## Qué tiene

- **Landing institucional B2B** — hero técnico + 8 compromisos B2B + cómo funciona + CTA + footer con badges (ENS Alto, ISO 9001/27001/14001/45001, UNE 17483, UNE 18788)
- **Cuestionario** de 20 preguntas técnicas en 6 bloques:
  - Tu organización (3): sector, empleados, instalaciones
  - Marco regulatorio (3): PIC Ley 8/2011, ENS, NIS2
  - Seguridad física (5): vigilancia, alarmas, accesos, CCTV, CRA
  - Seguridad lógica (3): SOC, OT/IT, madurez ciber
  - Gobernanza (3): Director Seguridad, comité, auditoría externa
  - Estado actual (3): incidentes físicos, incidentes ciber, objetivo
- **Loading IA** — 5 pasos teatrales con narrativa "Aplicando KUO Security Maturity Model"
- **Email gate** — nombre + cargo + email corporativo + empresa + checkbox NDA
- **Informe ejecutivo confidencial** con:
  - Tier CMMI 1-5 (Inicial → Optimizado) + score global decimal
  - **Score multidimensional**: 6 dimensiones evaluadas con barras horizontales (cumplimiento regulatorio · física · lógica · gobernanza · detección · OT/IT)
  - Brechas críticas detectadas con tagging por área (Compliance/NIS2/Física/Acuda/Acceso/Vídeo/Ciber/OT/Gobernanza/Auditoría/Incidentes)
  - **Benchmark sectorial** dinámico con datos por vertical (P50/P75 de cada sector + top performers nombrados)
  - **Roadmap 24 meses** en 3 horizontes (0-6m Quick wins · 6-12m Estructuración · 12-24m Optimización) con acciones priorizadas según tier + objetivo
  - **Encaje Grupo Kuo 360**: 8 módulos (Shield · Sentinel · TruePort · SkyWatch · CCTV IA · Realbotix · 360 Critical · Univ. Salamanca) marcados como activos/no según perfil
  - CTA: reunión 60 min con consultor senior
  - Disclaimer NDA + tratamiento confidencial

## Diferencias B2B vs B2C

| Elemento | B2C (Shield · alarmas hogar) | B2B (360 · Director de Seguridad) |
|---|---|---|
| Audiencia | Familias / propietarios vivienda | Director Seguridad / Facility / CISO / Operaciones |
| Tono | Cercano, sin miedo, "tu casa" | Técnico, sobrio, métricas, "tu organización" |
| Preguntas | 13 (4 vivienda + 5 rutina + 4 percepción) | 20 (3 organización + 3 regulatorio + 5 física + 3 lógica + 3 gobernanza + 3 estado) |
| Tiempo | 5 minutos | 7 minutos |
| Score | 0-100 con tier 4 (bajo/moderado/alto/crítico) | CMMI 1-5 (Inicial/Reactivo/Estructurado/Predictivo/Optimizado) |
| Visualización | Score circle único | **6 barras multidimensionales** (radar simulado) |
| Email gate | email + CP | nombre + cargo + email corporativo + empresa + NDA |
| Informe | 5 secciones (resumen + vulnerabilidades + quick wins + recos + KUO Shield) | 5 secciones (score multidim + brechas + benchmark sectorial + roadmap 3 horizontes + encaje 360) |
| CTA | Reunión 30 min con consultor | Reunión 60 min con consultor senior |
| Promesas | 10 anti-quejas sectoriales (precio, baja, etc.) | 8 compromisos B2B (NDA, sin venta agresiva, marco propietario, benchmark real, etc.) |
| Marco intelectual | "Tu nivel de exposición" | **"KUO Security Maturity Model"** (CMMI adaptado + Universidad Salamanca) |
| Ejemplo encaje KUO | "KUO Shield Esencial / Pro" | **8 módulos del stack 360** (Shield + Sentinel + TruePort + SkyWatch + CCTV IA + Realbotix + 360 Critical + Salamanca) |

## Lógica de scoring multidimensional

Cada respuesta multiple choice tiene `weight` por dimensión. Hay 6 dimensiones (claves internas):

- **cmpl** — Cumplimiento regulatorio (Q4 PIC + Q5 ENS + Q6 NIS2)
- **fis** — Seguridad física (Q7 vigilancia + Q8 alarmas + Q9 accesos + Q10 CCTV + Q11 CRA)
- **log** — Seguridad lógica (Q12 SOC + Q14 madurez ciber + Q19 incidentes ciber)
- **gov** — Gobernanza (Q15 director + Q16 comité + Q17 auditoría externa)
- **det** — Detección y respuesta (Q10 CCTV + Q11 CRA + Q12 SOC + Q18-19 incidentes)
- **oti** — Convergencia OT/IT (Q13)

Cada dimensión recibe el promedio de sus señales en escala 1-5. El score global es el promedio de las 6 dimensiones (solo cuentan las que tienen datos).

Mapeo a tier CMMI:
- < 1.8 → **Tier 1 Inicial**
- 1.8-2.6 → **Tier 2 Reactivo**
- 2.6-3.4 → **Tier 3 Estructurado**
- 3.4-4.2 → **Tier 4 Predictivo**
- ≥ 4.2 → **Tier 5 Optimizado**

## Lógica de brechas críticas

Hasta 6 brechas se generan según condicionales cruzados, ej:

- Operador crítico (PIC) sin ENS Alto → high
- Entidad esencial NIS2 sin SOC → high
- CRA externa sin certificación → med
- OT e IT en silos en sector OT crítico → high
- Sin Director Seguridad designado en 100+ empleados → high
- Frecuencia alta incidentes (>4 al año) → high

11 condiciones programadas, se muestran las 6 más relevantes según respuestas.

## Lógica de benchmark sectorial

Cada sector tiene definidos `p50` (mediana), `p75` (cuartil superior) y top performers reales. La narrativa cambia según dónde caes:

- < P50 - 0.3: por debajo de la mediana
- P50 ± 0.3: en línea con la mediana
- < P75: por encima de la mediana
- ≥ P75: cuartil superior

Los benchmarks son **estimativos** en V01. En el MVP real se calibrarán con datos reales del sector.

## Lógica de roadmap

3 horizontes (0-6m / 6-12m / 12-24m). Las acciones se generan condicionalmente según gaps detectados:

- Quick wins (0-6m): acciones inmediatas — CRA, alarma, Director, CCTV
- Estructuración (6-12m): proyectos formales — ENS Alto, NIS2, MSSP, comité, auditoría externa, KPIs
- Optimización (12-24m): madurez avanzada — convergencia OT/IT, threat hunting, robótica/drones, simulacros

Si los condicionales no llenan los 4 items por horizonte, se rellenan con "best practices" genéricas.

## Lógica de encaje KUO 360

Los 8 módulos del stack se marcan activos (rojo) o atenuados (gris) según el perfil:

- **KUO Shield** — siempre activo (vigilancia base)
- **KUO Sentinel** — activo si la CRA actual no es propia
- **KUO TruePort** — activo si los accesos no son multi-factor
- **KUO SkyWatch** — activo si tienen 6+ instalaciones
- **CCTV IA** — activo si su CCTV no tiene IA
- **Realbotix** — activo si tienen 2000+ empleados
- **KUO 360 Critical** — activo si son operador crítico / ENS Alto / NIS2 esencial
- **Universidad Salamanca** — siempre activo (formación operadores)

Esto es la **clave comercial del informe**: el cliente ve qué del stack KUO le aplica realmente sin que se le venda lo que no necesita.

## Decisiones tomadas en V01 B2B

| Decisión | Opción | Por qué |
|---|---|---|
| **Vertical objetivo** | Director Seguridad / Facility / CISO en empresas 100-2000+ | Mayor LTV · ticket KUO 360 · alineado fase 1 subproyecto |
| **Score** | CMMI 1-5 con 6 dimensiones | Lenguaje familiar a CISOs · permite comparación sectorial honesta |
| **Marco propietario** | "KUO Security Maturity Model" + Universidad Salamanca | Diferencia institucional · activa la alianza académica como ventaja |
| **Email gate** | 4 campos (nombre + cargo + email corp + empresa) + NDA | Estándar B2B · NDA da seriedad · barrera más alta = lead más cualificado |
| **CTA final** | "Reservar 60 min con consultor senior" | NO "comercial" · NO "demo" · senior comunica nivel del stakeholder |
| **Benchmark sectorial** | Datos estimados con top performers nombrados | Credibilidad inmediata · validar con Joan + Begoña antes de publicar |
| **Tono visual** | Mismo branding KUO que B2C, pero con tablas y barras (no score circle) | Visual técnico vs visual emocional |

## Decisiones a validar mañana con el equipo

- [ ] **Naming de la auditoría** · "Auditoría 360" · "KUO Security Audit" · "Diagnóstico de Madurez Corporativo" · otro
- [ ] **¿20 preguntas son demasiadas?** · ¿Reducir a 15 o ampliar a 25?
- [ ] **Marco propietario "KUO Security Maturity Model"** · ¿OK como nombre? ¿Lo trabajamos con Universidad Salamanca?
- [ ] **Benchmarks por sector** · Validar P50/P75 con datos reales o ajustar a horquillas más conservadoras
- [ ] **Top performers nombrados** (Iberdrola, Santander, etc.) · ¿OK mencionarlos o sin nombres?
- [ ] **Reserva 60 min con consultor senior** · ¿Tienes un consultor senior asignable? Si no, ¿quién lo cubre? (Joan / Juan Antonio López / externo?)
- [ ] **¿Lanzar B2C y B2B en paralelo o serializar?** · Recomendación: lanzar B2C primero (mayor volumen + test rápido) y B2B 2-3 meses después con feedback aplicado
- [ ] **¿Compartir auditoría B2B con prospects warm directamente?** · O solo desde landing pública

## Lo que tendría la V02 / MVP real

Igual que el B2C pero con:

- Autenticación de email corporativo verificada (no genéricos como gmail/hotmail)
- Generación de PDF brandeado de 15-20 páginas con datos sectoriales reales
- Integración con Linkedin para enriquecer perfil del lead automáticamente
- NDA digital firmable (DocuSign / similar) si el lead lo solicita
- Cita Calendly directa con consultor senior (Joan u otro)
- Webhook a Clientify con scoring lead automático
- Dashboard interno KUO con las auditorías recibidas y su estado
- Análisis comparativo cross-clientes para alimentar el informe Begoña

## Roadmap si Joan da luz verde a MVP B2B

| Hito | ETA | Owner |
|---|---|---|
| Validación V01 con equipo Joan | 2026-05-07 | Joan |
| Validación marco "KUO Security Maturity Model" con Univ. Salamanca | 2026-05-15 | Joan |
| Calibración benchmarks sectoriales reales | 2026-05-25 | Claude + datos cliente |
| V02 con feedback equipo | 2026-06-05 | Claude |
| Brief MVP funcional B2B + arquitectura | 2026-06-15 | Joan + Claude |
| Desarrollo backend + LLM integration | 2026-07-15 | TBD |
| Beta con 5 cuentas KUO friendly | 2026-08-01 | Joan |
| Lanzamiento público | 2026-09-01 | TBD |

## Archivos del prototipo

```
v01-b2b-prototype/
├── README.md (este archivo)
├── index.html (HTML standalone con CSS + JS embebidos)
└── isotipo-kuo.png (logo oficial Grupo Kuo)
```

Sin dependencias externas excepto Google Fonts (Oswald + Montserrat + Open Sans).
