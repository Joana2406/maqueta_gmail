# 📧 AWS Email Template — Gmail Optimized

> Plantilla HTML de email para campañas de Amazon Web Services.  
> Diseñada específicamente para **Gmail Web**, **Gmail App iOS** y **Gmail App Android**,  
> con 100% CSS inline y sin dependencia de bloques `<style>`.

---

## 📁 Archivo

```
aws-email-gmail.html
```

---

## ⚠️ Por qué Gmail necesita su propia versión

Gmail elimina el bloque `<style>` del `<head>` antes de renderizar el email en su cliente web. Esto significa que:

- Cualquier clase CSS (`.hero`, `.card`, `.btn-primary`) se vuelve inútil
- Los `@media` queries no aplican en Gmail Web
- `prefers-color-scheme` (dark mode) no se ejecuta
- Los gradientes en `background-image` pueden ignorarse → se necesita `background-color` como fallback

Esta versión fue construida desde cero respetando todas esas restricciones.

---

## 🎯 Compatibilidad objetivo

| Cliente | Soporte | Notas |
|---|---|---|
| Gmail Web (Chrome/Firefox/Safari) | ✅ Completo | 100% inline, sin clases |
| Gmail App iOS | ✅ Completo | Renderiza inline correctamente |
| Gmail App Android | ✅ Completo | Renderiza inline correctamente |
| Apple Mail iOS | ✅ Funciona | CSS inline es universal |
| Apple Mail macOS | ✅ Funciona | Sin dark mode en esta versión |
| Outlook Desktop | ⚠️ Aceptable | Estructura de tablas compatible |
| Samsung Mail | ✅ Bueno | CSS inline soportado |

> 💡 Si el destinatario usa Apple Mail, considera enviar la versión `aws-email-campaign.html` con dark mode completo.

---

## 🔑 Principios técnicos aplicados

### 1. CSS 100% inline

Cada propiedad de estilo vive directamente en el atributo `style=""` del elemento. No existe ningún selector CSS en el documento.

```html
<!-- ✅ Correcto para Gmail -->
<p style="font-size:15px;color:#4a5568;line-height:1.7;margin:0 0 32px;">
  Texto del email
</p>

<!-- ❌ Incorrecto — Gmail elimina esto -->
<style>.intro { font-size: 15px; }</style>
<p class="intro">Texto del email</p>
```

### 2. Sin clases CSS

Los atributos `class=""` fueron eliminados de todos los elementos. Gmail los ignora en su cliente web al haber eliminado el `<style>`.

### 3. Botones como tablas anidadas

Los botones se construyen con una `<table>` cuyo `<td>` tiene el `background-color`, y el `<a>` adentro lleva el texto. Esto garantiza que el color de fondo del botón se renderice en Gmail.

```html
<!-- ✅ Botón Gmail-safe -->
<table cellpadding="0" cellspacing="0" border="0">
  <tr>
    <td style="background-color:#ff9900;border-radius:8px;">
      <a href="..." style="display:inline-block;color:#ffffff;padding:15px 32px;">
        Comenzar gratis
      </a>
    </td>
  </tr>
</table>

<!-- ❌ Botón que falla en Gmail -->
<a href="..." style="background-color:#ff9900;display:block;padding:15px 32px;">
  Comenzar gratis
</a>
```

### 4. Borde lateral con tabla

El borde izquierdo del testimonial se construye con un `<td>` de 3px de ancho, no con `border-left`. Gmail no respeta `border-left` en CSS inline de forma consistente.

```html
<table>
  <tr>
    <!-- Borde naranja como celda -->
    <td width="3" style="background-color:#ff9900;width:3px;">&nbsp;</td>
    <!-- Contenido del testimonial -->
    <td style="padding:18px 20px;">...</td>
  </tr>
</table>
```

### 5. Sin dark mode

Gmail Web no soporta `prefers-color-scheme`. El template usa una paleta de colores fijos modo claro, diseñada para ser legible en cualquier contexto.

### 6. Sin fuentes externas

No se usa `@import` de Google Fonts ni ningún CDN de tipografías. El stack de fuentes es 100% del sistema:

```
-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif
```

---

## 🏗️ Estructura del layout

```
<body>
└── Tabla wrapper 100%                ← Fondo gris general
    └── Tabla contenedora 600px
        ├── HERO                      ← Gradiente oscuro + SVG logo + 2 CTAs
        ├── METRICS STRIP             ← 3 celdas: servicios / uptime / regiones
        ├── CONTENT AREA
        │   ├── Saludo                ← {{first_name}}
        │   ├── Cards fila 1          ← EC2 | S3
        │   ├── Cards fila 2          ← Lambda | RDS
        │   ├── Feature Bedrock       ← Bloque oscuro destacado + CTA
        │   ├── Testimonial           ← TD de 3px naranja + quote
        │   └── CTA final             ← Botón tabla + nota legal
        └── FOOTER                    ← Logo SVG + links | | separados + legal
```

---

## 🔗 UTM Tracking

Parámetros globales:

```
utm_source=email
utm_medium=campaign
utm_campaign=lanzamiento_producto
```

Mapa de `utm_content` por enlace:

| Sección | `utm_content` |
|---|---|
| Botón principal hero | `hero_cta` |
| Botón secundario hero | `hero_secondary` |
| Card Amazon EC2 | `card_ec2` |
| Card Amazon S3 | `card_s3` |
| Card AWS Lambda | `card_lambda` |
| Card Amazon RDS | `card_rds` |
| Feature Amazon Bedrock | `feature_bedrock` |
| CTA inferior | `bottom_cta` |
| Footer · Privacidad | `footer_privacy` |
| Footer · Términos | `footer_terms` |
| Footer · Contacto | `footer_contact` |
| Footer · Seguridad | `footer_security` |
| Footer · Unsubscribe | `footer_unsubscribe` |

---

## 🏷️ Variables dinámicas

| Variable | Descripción | Ejemplo |
|---|---|---|
| `{{first_name}}` | Nombre del destinatario | `Carlos` |
| `{{email}}` | Email del destinatario | `carlos@empresa.com` |
| `{{cta_link}}` | URL base del CTA principal | `https://aws.amazon.com/es/free/` |

> ⚠️ Los UTMs se concatenan manualmente en cada `href`. Asegúrate de que tu ESP no escapee los `&` como `&amp;` en el HTML final.

---

## 🎨 Paleta de colores (modo claro fijo)

| Nombre | Hex | Uso |
|---|---|---|
| AWS Orange | `#ff9900` | CTAs, acentos, dividers, borde testimonial |
| Navy Deep | `#0d2137` | Títulos principales |
| Navy Gradient Start | `#0f1923` | Hero / Feature fondo |
| Navy Gradient End | `#1a2a3a` | Hero / Feature fondo |
| Slate | `#4a5568` | Párrafos |
| Muted Blue | `#8ba3bc` | Texto hero sobre fondo oscuro |
| Label Gray | `#7a8a99` | Metric labels, metadata |
| Card Surface | `#f8f9fc` | Fondo tarjetas |
| Card Border | `#e8ecf2` | Borde tarjetas |
| Footer BG | `#f0f2f5` | Fondo footer |
| Footer Text | `#9aaabb` | Texto legal / unsubscribe |

---

## 📏 Dimensiones y espaciado

| Sección | Padding |
|---|---|
| Wrapper exterior | `24px 16px` |
| Hero | `48px 40px 40px` |
| Metrics strip | `22px 12px` por celda |
| Content area | `40px 40px 32px` |
| Cards | `20px` interior |
| Feature Bedrock | `28px` |
| Testimonial | `18px 20px` |
| Footer | `28px 40px` |

Touch target mínimo de botones: **`padding: 15px 32px`** → altura ≥ 44px.

---

## 🧪 Checklist QA Gmail

### Funcional

- [ ] Reemplazar `{{first_name}}`, `{{email}}`, `{{cta_link}}`
- [ ] Verificar que no queda ningún `class=""` activo en el HTML final
- [ ] Confirmar que no existe ningún `<style>` tag en el `<head>`
- [ ] Probar en Gmail Web (Chrome) — vista desktop
- [ ] Probar en Gmail Web — vista mobile (DevTools)
- [ ] Probar en Gmail App iOS
- [ ] Probar en Gmail App Android
- [ ] Verificar que los botones muestran fondo naranja

### Peso

| Recurso | Peso |
|---|---|
| HTML + CSS inline | ~26 KB |
| SVG logos inline | ~0.8 KB |
| Imágenes externas | 0 KB |
| **Total estimado** | **~27 KB** ✅ |

> Gmail hace clipping (trunca el email) si supera **102 KB**. Este template está muy por debajo del límite.

---

## ⚖️ Diferencias clave vs. versión Apple Mail

| Característica | Apple Mail (`aws-email-campaign.html`) | Gmail (`aws-email-gmail.html`) |
|---|---|---|
| `<style>` en `<head>` | ✅ Presente y funcional | ❌ Eliminado |
| Clases CSS | ✅ Usadas | ❌ Eliminadas |
| `@media` queries | ✅ Responsive completo | ❌ No aplica en Gmail Web |
| Dark mode | ✅ `prefers-color-scheme` | ❌ No soportado |
| Estructura botones | `<a>` con background | `<table>` + `<td>` con background |
| Borde testimonial | `border-left` CSS | `<td>` de 3px |
| Gradientes | `background-image` | `background-color` fallback |

---

## 📮 ESPs compatibles

| ESP | Variable syntax | Adaptar a |
|---|---|---|
| Mailchimp | `*|FNAME|*` | Reemplazar `{{first_name}}` |
| HubSpot | `{{ contact.firstname }}` | Reemplazar `{{first_name}}` |
| SendGrid | `{{first_name}}` | ✅ Compatible directo |
| Klaviyo | `{{ first_name }}` | ✅ Compatible directo |
| Brevo (ex-Sendinblue) | `{{ contact.FIRSTNAME }}` | Adaptar según atributos |

> 💡 **Recomendación:** Usa el inliner de tu ESP o herramientas como [Premailer](https://premailer.dialect.ca/) si necesitas asegurarte de que ningún CSS queda fuera del inline antes del envío.

---
Plantilla generada para ejemplo visual. Adaptar según las políticas de marca de AWS/Amazon.

*Versión optimizada exclusivamente para clientes Gmail.*
