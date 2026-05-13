---
documento: README · Mock-ups emails KUO Shield (B2C)
empresa: KUO Spain (GRUPO KUO) · subproyecto 910 KUO Seguridad
version: 0.1 (V01 mock-ups · sin envío real)
fecha: 2026-05-06
autor: Joan Marquez Sotoca + Claude
estado: 🟡 mock-ups navegables · pdte feedback Joan + equipo
vertical: B2C alarmas hogar (KUO Shield)
---

# Mock-ups emails · KUO Shield B2C

Mock-ups de los 2 emails que el lead recibirá tras completar la auditoría B2C en el prototipo `../index.html`.

## Archivos

- **`01-bienvenida-shield.html`** — Email de confirmación de recepción (envío automático tras submit del formulario · 0 segundos)
- **`02-informe-shield.html`** — Email con el informe personalizado (envío automático tras procesamiento IA · ~5 minutos después)

## Cómo abrirlos

Doble clic en cualquiera de los dos `.html` o desde terminal:

```bash
open 01-bienvenida-shield.html
open 02-informe-shield.html
```

Funcionan offline. Diseño responsive (640px desktop, full-width mobile).

## Decisiones tomadas en V01

### Email 1 · Bienvenida

- **Subject sugerido**: "Hemos recibido tu auditoría · Tu informe llega en 5 minutos"
- **Preview text**: "Estamos generando tu informe personalizado. Lo recibirás en este email en menos de 5 minutos. Sin comerciales en tu casa."
- **Estructura**:
  - Header negro con logo + claim "Auditoría KUO Shield"
  - Hero con saludo personalizado por nombre
  - **3 promesas concretas** que refuerzan el "sin venta agresiva":
    - 01 · No habrá comerciales llamando a tu casa
    - 02 · Tus respuestas son privadas
    - 03 · El informe es tuyo · sin presión
  - CTA secundario suave: "Leer las 10 promesas KUO Shield"
  - Firma "Equipo KUO Shield"
  - Footer institucional KUO con badges + privacidad + baja

### Email 2 · Informe

- **Subject sugerido**: "Tu informe de seguridad para tu hogar (CP 29018 · Riesgo Alto)"
- **Preview text**: "Tu nivel de exposición es 64/100 · Riesgo alto. 5 vulnerabilidades detectadas y 5 acciones gratis que puedes hacer hoy mismo. PDF de 8 páginas adjunto."
- **Estructura** (autocontenida — el lead ve el valor sin tener que abrir el PDF):
  - Header + greeting personalizado
  - **Score block negro** con número grande en rojo + tier "Riesgo alto" + explicación corta
  - **5 vulnerabilidades resumidas** con icono rojo (alto riesgo) o negro (medio riesgo)
  - **Quick wins box gris** con 5 acciones gratis
  - **Caja "Cómo encaja KUO Shield"** en negro con producto recomendado (Shield Pro / Esencial según perfil)
  - **CTAs**: descargar PDF (rojo principal) + reservar 30 min consultor (ghost)
  - Firma cercana
  - Footer institucional

### Tono y voz

- Cercano y respetuoso · "tu casa" · "sin presión"
- **Anti-Verisure**: no juega con miedo, sino con transparencia y tranquilidad
- Lenguaje claro, no técnico
- Refuerzo constante de las promesas anti-quejas sectoriales (sin permanencia, baja en 7d, sin comerciales agresivos)

## Datos del demo

El email 2 está construido con el perfil **"Riesgo alto"** del prototipo (familia Martínez · Carlos · CP 29018 · adosado planta baja · sin alarma con equipo viejo · vacaciones largas · mascotas · robos en zona · intento previo). Score 64/100 · Tier "Riesgo alto".

Los datos son mock — en V02 se generarán dinámicamente desde la sesión del usuario.

## Compatibilidad técnica

- HTML email tradicional con tablas anidadas
- CSS inline en atributos críticos
- `<style>` en `<head>` para fallback (Gmail soporta)
- Web fonts vía Google Fonts con fallback Arial Black + Arial
- Botones bulletproof Outlook (VML + fallback `<a>` HTML)
- Width 640px desktop · responsive móvil con `@media`
- **Probado mentalmente** en Gmail, Outlook 2019, Apple Mail, iOS Mail. **No probado en**: Outlook.com web (puede romper algo), Yahoo Mail, ProtonMail.

## Pendientes para V02 / MVP

- [ ] **Validación del subject + preview** con A/B testing
- [ ] **Personalización profunda**: usar el `_email`, `_cp`, vulnerabilidades calculadas, score real del usuario
- [ ] **Adjunto PDF real** generado server-side (botón hoy es decorativo)
- [ ] **Logo KUO en CDN** o CID embebido (hoy es file:// local)
- [ ] **Tracking pixels** para abrir/clic (con consentimiento GDPR)
- [ ] **Plain text fallback** para clientes sin HTML
- [ ] **Test cross-client** real con Litmus o Email on Acid
- [ ] **Compliance CAN-SPAM**: dirección postal real (placeholder en V01)
- [ ] **Unsubscribe one-click** funcional
- [ ] **Si el lead no abre el email 2 en 24h**: secuencia de recordatorio
- [ ] **Si el lead descarga el PDF pero no agenda consultor en 7d**: nurturing automatizado
