---
documento: README · Mock-ups emails Grupo Kuo 360 (B2B)
empresa: KUO Spain (GRUPO KUO) · subproyecto 910 KUO Seguridad
version: 0.1 (V01 mock-ups · sin envío real)
fecha: 2026-05-06
autor: Joan Marquez Sotoca + Claude
estado: 🟡 mock-ups navegables · pdte feedback Joan + equipo
vertical: B2B Seguridad Corporativa (Grupo Kuo 360 / 360 Critical)
---

# Mock-ups emails · Grupo Kuo 360 B2B

Mock-ups de los 2 emails que el Director de Seguridad / Facility Manager / CISO recibirá tras completar la Auditoría 360 en el prototipo `../index.html`.

## Archivos

- **`01-bienvenida-360.html`** — Confirmación de recepción con explicación de NDA y tratamiento confidencial
- **`02-informe-360.html`** — Informe ejecutivo confidencial con tier CMMI + 6 dimensiones + brechas + roadmap

## Cómo abrirlos

```bash
open 01-bienvenida-360.html
open 02-informe-360.html
```

## Decisiones tomadas en V01

### Email 1 · Bienvenida B2B

- **Subject sugerido**: "[CONFIDENCIAL] Auditoría 360 recibida · BancaInvest"
- **Preview text**: "Tu informe ejecutivo confidencial estará en tu bandeja en menos de 5 minutos. Tratamiento bajo NDA estándar Grupo Kuo."
- **Estructura**:
  - **Banner rojo "CONFIDENCIAL · NDA"** arriba (firma de seriedad B2B)
  - Header negro con logo + claim "Auditoría 360"
  - Hero con saludo formal "Estimada Laura"
  - **Box NDA gris** explicando 4 puntos del tratamiento confidencial:
    - Acceso restringido a equipo senior + IA propietaria
    - No compartimos con terceros
    - Borrado completo a petición en 7 días
    - Investigación anonimizada con Universidad de Salamanca (opt-out)
  - **3 puntos sobre el seguimiento**:
    - 01 · Ningún comercial te llamará
    - 02 · Consultor senior dedicado si avanzamos
    - 03 · NDA mutuo bajo petición
  - Firma institucional: "Departamento de Consultoría Senior"
  - Footer con badges 9 certificaciones

### Email 2 · Informe B2B

- **Subject sugerido**: "[CONFIDENCIAL] Tu informe ejecutivo · Auditoría 360 BancaInvest"
- **Preview text**: "Tu informe ejecutivo confidencial · Tier 3 Estructurado · 6 dimensiones evaluadas · 3 brechas críticas · roadmap 24m · PDF 18 páginas adjunto."
- **Estructura** (autocontenida pero con remite al PDF para detalle):
  - Banner CONFIDENCIAL · NDA
  - Header + greeting "Estimada Laura"
  - **Tier CMMI box negro** con número grande "3" en rojo + label "Estructurado" + score 3.0 + lectura corta
  - **6 dimensiones con micro barras** horizontales en colores semafóricos (rojo si ≥3.5 · negro si 2.5-3.4 · gris si <2.5):
    - Cumplimiento regulatorio · 3.6
    - Seguridad física · 3.2
    - Seguridad lógica/ciber · 2.3
    - Gobernanza y procesos · 3.0
    - Detección y respuesta · 3.2
    - Convergencia OT/IT · 3.0
  - Lectura rápida bajo el gráfico
  - **3 brechas críticas** con icono rojo/negro + tag por área
  - **Roadmap 0-6m destacado** en caja gris con 4 acciones priorizadas
  - **Encaje stack KUO**: 4 módulos aplicables (CCTV IA · KUO Shield · KUO TruePort · Univ. Salamanca) en grid 2x2
  - **CTAs**: descargar PDF 18 págs (rojo) + reservar 60 min consultor senior (ghost)
  - Firma "Departamento de Consultoría Senior"
  - Footer institucional con NDA + DPO + 9 certificaciones

### Tono y voz B2B

- Formal y respetuoso · "Estimada" · "vuestro" · "Atentamente"
- Lenguaje técnico controlado: SOC, CMMI, NIS2, ENS, OT/IT, MTTD/MTTR
- Énfasis en NDA y confidencialidad desde el primer email (ribbon rojo)
- Énfasis en "consultor senior" vs "comercial" — diferencia perceptual importante para CISOs/Directores
- Refuerzo de credenciales institucionales: ENS Alto · 9 certificaciones · Univ. Salamanca · stack propio

## Datos del demo

El email 2 está construido con el perfil **"Reactivo"** del prototipo (BancaInvest · Laura Sánchez · Responsable Seguridad · sector financiero · ENS Medio · NIS2 importante · MSSP · 4-10 incidentes ciber). Score global 3.0 · Tier CMMI 3 "Estructurado".

## Diferencias B2B vs B2C en los emails

| Elemento | Email B2C (Shield) | Email B2B (360) |
|---|---|---|
| Tratamiento | "Tú" / "Hola María" | "Usted" / "Estimada Laura" |
| Subject | "Tu informe de seguridad para tu hogar" | "[CONFIDENCIAL] Tu informe ejecutivo · Auditoría 360" |
| Banner top | Solo accent rojo 6px | Ribbon "CONFIDENCIAL · NDA" rojo masivo |
| Score | Cuadrado rojo con 64/100 + "Riesgo alto" | Tier CMMI 1-5 con número grande + Score decimal + Label |
| Visualización | Score único | **6 micro barras** multidimensionales |
| Brechas | "Vulnerabilidades" (5) | **"Brechas críticas detectadas" (3)** con tag por área |
| Quick wins | "5 cosas gratis hoy mismo" | **Roadmap 0-6m** con 4 acciones priorizadas |
| KUO module | "Tu perfil encaja con KUO Shield Pro" | **Grid 2x2 con 4 módulos aplicables** |
| CTA principal | "Descargar PDF · 8 páginas" | **"Descargar informe ejecutivo · 18 páginas"** |
| CTA secundario | "Reservar 30 min con un consultor" | **"Reservar 60 min con consultor senior"** |
| Firma | "Equipo KUO Shield" | **"Departamento de Consultoría Senior"** |
| Footer | Privacidad + baja un click | NDA + DPO + solicitar borrado |
| Mención adjunto | PDF 8 páginas | **PDF 18 páginas** (más extenso, más técnico) |

## Compatibilidad técnica

Misma stack que B2C:

- HTML email tradicional con tablas anidadas
- CSS inline + `<style>` fallback
- Web fonts Google con fallback Arial Black
- Botones bulletproof Outlook
- Width 640px responsive
- Probado mentalmente Gmail/Outlook/Apple Mail/iOS Mail

## Pendientes para V02 / MVP

- [ ] Validación del subject + preview B2B (los CISO suelen filtrar muchos emails — el subject debe ser muy claro y profesional)
- [ ] Personalización: nombre, cargo, empresa, sector, tier, dimensiones reales calculadas
- [ ] PDF ejecutivo 18 páginas generado server-side (botón hoy es decorativo)
- [ ] Plantilla NDA digital (DocuSign/Signaturit) firmable desde el email si el lead la solicita
- [ ] Linkedin lookup automático del lead para enriquecer el saludo y el contexto
- [ ] Webhook a Clientify con scoring lead automático según tier + sector
- [ ] Reminder a los 7 días si no agendó consultor (pero no spam — máximo 1 reminder)
- [ ] Notificación interna al consultor senior asignado cuando un lead Tier 4-5 (Predictivo/Optimizado) descarga el PDF
- [ ] Test deliverability con servidores corporativos (algunos bloquean botones rojos masivos como spam)
