---
documento: README · One-pager ejecutivo Subproyecto 910
empresa: KUO Spain (GRUPO KUO) · subproyecto 910 KUO Seguridad
version: 0.1 (V01 · sesión 2026-05-06)
fecha: 2026-05-06
autor: Joan Marquez Sotoca + Claude
estado: 🟡 listo para enviar a Begoña + JADJ tras validación Joan
audiencia: Begoña Jausas (Directora Ejecutiva) · José Antonio de Juan (CEO)
---

# One-pager ejecutivo · Subproyecto 910 KUO Seguridad

Brief ejecutivo de 2 páginas A4 que sintetiza el avance del subproyecto vertical 910 KUO Seguridad de la sesión 2026-05-06. Diseñado para ser enviado por email a Begoña + JADJ antes de la sesión del equipo del lunes 11-may, para que lleguen con contexto digerido.

## Cómo abrir

```bash
open index.html
```

Se abre en el navegador con vista de pantalla (toolbar negro con botón "Imprimir").

## Cómo generar el PDF

1. Abrir `index.html` en navegador (Chrome / Safari / Firefox)
2. Click en el botón rojo **"Imprimir / Guardar como PDF"** del toolbar (o `Cmd+P`)
3. En el diálogo de impresión:
   - Destino: **Guardar como PDF**
   - Tamaño papel: **A4**
   - Márgenes: **Ninguno** (los márgenes ya están en el HTML)
   - Imprimir fondos: **Activado** (importante · si no, el rojo y negro no salen)
4. Guardar como `KUO_Brief_Ejecutivo_910_2026-05-06.pdf`

El resultado son **2 páginas A4 limpias** con branding Grupo Kuo, listas para mandar como adjunto de email.

## Cómo enviarlo a Begoña + JADJ

### Email sugerido (Begoña)

> Asunto: Avance Subproyecto 910 KUO Seguridad · 2 páginas para tu informe del viernes
>
> Hola Begoña,
>
> Te dejo en 2 páginas el resumen ejecutivo del avance del subproyecto vertical 910 KUO Seguridad esta semana. Lo más relevante:
>
> · Hay un blue ocean confirmado en lead magnet con IA — ningún competidor B2C español lo tiene.
> · Hemos construido 4 piezas navegables (auditoría B2C + B2B + emails + comparador público) listas para demo.
> · Necesitamos 5 decisiones validadas — la más bloqueante es la confirmación operacional de las 10 promesas KUO Shield.
> · El lunes 11-may presento al equipo. Si quieres unirte 30 min, encantado.
>
> Cualquier consulta antes, me dices.
>
> Joan

### Email sugerido (JADJ)

> Asunto: Avance Subproyecto 910 · Brief ejecutivo 2 páginas
>
> Hola José Antonio,
>
> Te paso brief de 2 páginas del subproyecto vertical 910 KUO Seguridad. Highlights:
>
> · Lead magnet propietario con IA · ventana 6-12 meses para inaugurar la categoría B2C+B2B en España.
> · 4 piezas navegables construidas esta semana · pendiente decisión arranque MVP funcional.
> · Inversión estimada 15-35k € en 6 meses · revenue acumulado 24m: 75-450k € (orden de magnitud).
> · Bloqueante crítico activo: pricing oficial servicios seguridad.
>
> Si quieres revisarlo conmigo en 15 min antes del lunes, me dices hueco.
>
> Joan
> j.marquez@kuospain.com

## Estructura del documento

### Página 1 · El proyecto en una mirada

- **Hero** · "Cómo Grupo Kuo puede captar leads B2C y B2B con un funnel digital que ningún competidor tiene en España"
- **Sección A · El insight estratégico** · cita destacada blue ocean + contexto del 63% quejas contractuales
- **Sección B · Las 4 piezas construidas hoy** · grid 2x2 con descripción + tag
- **Sección C · Las 10 promesas KUO Shield** · strip 5x2 compacta

### Página 2 · Roadmap, decisiones, ROI, próximos pasos

- **Sección D · Roadmap** · timeline horizontal 7 hitos en 14 semanas
- **Sección E · 5 decisiones que necesitamos validar** · numerada con owner + plazo + tags (Bloqueante / Plazo X)
- **Sección F · Inversión y retorno** · 2 cards comparadas (Inversión 15-35k € · Retorno 24m 75-450k €)
- **Sección G · Próximos pasos inmediatos** · Sesión equipo lunes + Informe Begoña viernes
- **Stripe contacto** · datos Joan al final

## Decisiones de diseño

| Decisión | Opción tomada | Por qué |
|---|---|---|
| **Formato** | A4 portrait imprimible (no slide deck) | Begoña/JADJ leen mejor en formato documento que en slides · email-friendly |
| **Longitud** | 2 páginas exactas | 1 página queda corta, 3+ no se leen completas. 2 es el sweet spot ejecutivo |
| **Densidad** | Alta · 7 secciones en 2 páginas | Aprovechar cada cm² sin perder legibilidad · directivos prefieren denso bien organizado a aireado superficial |
| **Tipografía body** | 9.5-11px | Compromiso legibilidad/densidad · pasable en print A4 |
| **Branding** | Negro + Rojo Pantone 485 C + Blanco | Branding oficial Grupo Kuo del manual de identidad |
| **Imprimibilidad** | `print-color-adjust: exact` + `@page` + `@media print` | Asegura que rojo y negro salen en PDF · márgenes ya integrados en HTML |
| **Toolbar pantalla** | Botón "Imprimir / Guardar como PDF" + "Volver al prototipo" | Solo visible en pantalla · no aparece en PDF · usabilidad |
| **Citas / fuentes** | Resumen sin enlaces clicables (a diferencia del comparador) | Para impreso · referencias internas · no es pieza pública |
| **Audiencia** | Marca explícita "Confidencial · Para Begoña + JADJ" | Cabecera de cada página · aclara contexto de uso |

## Lo que el documento NO es

- ❌ **No es un pitch de venta** — es un brief interno entre Joan y la dirección de KUO
- ❌ **No incluye pricing real** — cifras son orden de magnitud (V01 sin validar)
- ❌ **No es publicable externamente** — algunas afirmaciones requieren validación operacional antes de ser comunicadas
- ❌ **No sustituye a la sesión del lunes** — es preparación, no reemplazo

## Pendientes para V02

- [ ] **Validación Joan** del contenido antes de enviar a Begoña/JADJ — específicamente cifras inversión y revenue (son orden de magnitud)
- [ ] **Capturas reales** de las 4 piezas en la página 1 (hoy es solo descripción textual) — opcional, mejora visual
- [ ] **Versión inglés** si JADJ lo necesita en inglés
- [ ] **Versión más larga** (4 páginas) con más detalle si Begoña pide profundizar
- [ ] **Plantilla reutilizable** para futuros briefs ejecutivos del subproyecto · cada 2-4 semanas

## Archivos

```
one-pager-ejecutivo/
├── README.md (este archivo)
├── index.html (HTML imprimible · 2 páginas A4 · ~700 líneas)
└── isotipo-kuo.png (logo oficial Grupo Kuo)
```

## Tip para Joan

Antes de mandarlo, prueba a generar el PDF y abrirlo. Comprueba que las 2 páginas se ven bien y que ningún bloque queda partido entre páginas. Si algo no encaja, avísame y ajustamos en 5 minutos.
