# 📘 Documentación Técnica Completa - SERVITIC Website

## Índice de Contenidos
1. [Información del Proyecto](#información-del-proyecto)
2. [Arquitectura General](#arquitectura-general)
3. [Documentación HTML Detallada](#documentación-html-detallada)
4. [Documentación CSS Detallada](#documentación-css-detallada)
5. [Documentación JavaScript](#documentación-javascript)
6. [Guía de Mantenimiento](#guía-de-mantenimiento)
7. [SEO y Optimización](#seo-y-optimización)
8. [Ejercicios de Ampliación](#ejercicios-de-ampliación)
9. [Glosario Técnico Completo](#glosario-técnico-completo)
10. [Recursos Adicionales](#recursos-adicionales)

---

## Información del Proyecto

### Descripción General

**Nombre del Proyecto**: SERVITIC - Servicios Tecnológicos y Mantenimiento Informático  
**Tipo**: Landing Page corporativa one-page (página única)  
**Fecha de Creación**: Enero 2026  
**Versión Actual**: 1.0

### Propósito del Sitio

Este website tiene como objetivo principal:
- Presentar los servicios de la empresa SERVITIC
- Captar clientes potenciales mediante formulario de contacto
- Establecer presencia online profesional
- Proporcionar información de contacto y horarios
- Generar confianza mediante sección "Quiénes Somos"

### Audiencia Objetivo

- **Primaria**: Pequeñas y medianas empresas que necesitan soporte IT
- **Secundaria**: Autónomos y profesionales independientes
- **Terciaria**: Grandes corporaciones buscando partners tecnológicos

### Stack Tecnológico

| Tecnología | Versión | Uso en el Proyecto |
|------------|---------|-------------------|
| HTML5 | Estándar W3C | Estructura y contenido semántico |
| CSS3 | Estándar W3C | Diseño visual, layout y responsive |
| JavaScript | ES6+ (Vanilla) | Interactividad sin dependencias |

**Características Técnicas**:
- ✅ Sin frameworks ni librerías externas
- ✅ Un solo archivo HTML autónomo
- ✅ CSS y JavaScript inline
- ✅ Rendimiento óptimo
- ✅ Fácil de mantener y modificar

---

## Arquitectura General

### Estructura del Sitio (One-Page)

```
┌─────────────────────────────────────┐
│         HEADER (Sticky)             │
│  ┌──────────┐  ┌─────────────────┐ │
│  │  LOGO    │  │   NAVEGACIÓN    │ │
│  └──────────┘  └─────────────────┘ │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│        HERO SECTION                 │
│   Título Principal + Subtítulo      │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│    SECCIÓN SERVICIOS (#servicios)   │
│  ┌───────┐ ┌───────┐ ┌───────┐    │
│  │ Card1 │ │ Card2 │ │ Card3 │    │
│  └───────┘ └───────┘ └───────┘    │
│  ┌───────┐ ┌───────┐ ┌───────┐    │
│  │ Card4 │ │ Card5 │ │ Card6 │    │
│  └───────┘ └───────┘ └───────┘    │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│  QUIÉNES SOMOS (#quienes-somos)     │
│     Texto informativo centrado      │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│    CONTACTO (#contacto)             │
│        Formulario centrado          │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│           FOOTER                    │
│  ┌──────────┐ ┌──────────┐        │
│  │ Contacto │ │ Horario  │ Legal  │
│  └──────────┘ └──────────┘        │
│         Copyright 2026              │
└─────────────────────────────────────┘
```

### Mapa de Navegación

El sitio utiliza **navegación por anchors** (enlaces internos):

```
Header Nav Links:
├── Servicios → #servicios
├── Quiénes Somos → #quienes-somos
└── Contacto → #contacto

Footer Links:
├── Política de Privacidad → #politica-privacidad (placeholder)
├── Política de Cookies → #politica-cookies (placeholder)
└── Aviso Legal → #aviso-legal (placeholder)
```

### Flujo del Usuario

```
Usuario llega al sitio
    ↓
Ve Hero Section (primera impresión)
    ↓
Navega por el menú o hace scroll
    ↓
Explora Servicios (tarjetas interactivas)
    ↓
Lee "Quiénes Somos" (genera confianza)
    ↓
Completa Formulario de Contacto
    ↓
Recibe confirmación
```

---

## Documentación HTML Detallada

### Estructura del `<head>`

#### Metadatos Esenciales

```html
<meta charset="UTF-8">
```
**Función**: Define codificación de caracteres UTF-8  
**Propósito**: Permitir caracteres especiales (tildes, ñ, símbolos)  
**Sin esto**: Los caracteres especiales se mostrarían como símbolos extraños  
**Importancia**: CRÍTICA - debe ser la primera meta tag

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
**Función**: Configura el viewport para dispositivos móviles  
**Componentes**:
- `width=device-width`: Ancho de página = ancho del dispositivo
- `initial-scale=1.0`: Zoom inicial al 100%

**Impacto**: Sin esto, la página se vería microscópica en móviles

```html
<title>SERVITIC - Servicios Tecnológicos y Mantenimiento Informático</title>
```
**Función**: Título de la pestaña del navegador  
**Importancia SEO**: Alta - aparece en resultados de Google  
**Mejores Prácticas**:
- 50-60 caracteres
- Incluir palabras clave principales
- Nombre de marca al inicio o final

#### Mejoras Recomendadas para `<head>`

```html
<!-- Meta Description para SEO -->
<meta name="description" content="SERVITIC ofrece servicios de mantenimiento informático, soporte técnico y soluciones tecnológicas en Valencia. +10 años de experiencia.">

<!-- Keywords -->
<meta name="keywords" content="mantenimiento informático Valencia, soporte técnico, IT, cloud computing">

<!-- Autor -->
<meta name="author" content="SERVITIC">

<!-- Favicon -->
<link rel="icon" href="favicon.ico" type="image/x-icon">

<!-- Open Graph para redes sociales -->
<meta property="og:title" content="SERVITIC - Servicios Tecnológicos">
<meta property="og:description" content="Soluciones IT profesionales para empresas">
<meta property="og:image" content="https://servitic.com/og-image.jpg">
<meta property="og:url" content="https://servitic.com">
<meta property="og:type" content="website">
```

### Estructura del `<body>`

#### 1. Header (Cabecera)

```html
<header>
    <div class="container">
        <div class="header-content">
            <div class="logo">SERVITIC</div>
            <nav>
                <ul>
                    <li><a href="#servicios">Servicios</a></li>
                    <li><a href="#quienes-somos">Quiénes Somos</a></li>
                    <li><a href="#contacto">Contacto</a></li>
                </ul>
            </nav>
        </div>
    </div>
</header>
```

**Análisis de Elementos**:

- **`<header>`**: Etiqueta semántica HTML5, representa cabecera del sitio
- **`.container`**: Clase reutilizable, centra contenido, limita ancho máximo (1200px)
- **`.header-content`**: Contenedor Flexbox, distribuye logo y navegación
- **`.logo`**: Actualmente texto plano, 20% del ancho, futuro: imagen
- **`<nav>`**: Etiqueta semántica para navegación, 80% del ancho
- **`<ul>` y `<li>`**: Lista no ordenada, estructura semántica
- **Enlaces `<a>`**: `href="#id"` navegación interna, JavaScript añade smooth scrolling

#### 2. Hero Section

```html
<section class="hero">
    <div class="container">
        <h1>Soluciones Tecnológicas Profesionales</h1>
        <p>Servicios de mantenimiento informático y soporte técnico especializado</p>
    </div>
</section>
```

**Análisis**:
- **`<h1>`**: SOLO UNO por página (regla SEO), título principal del sitio
- **`<p>`**: Subtítulo o tagline, amplía información del h1

#### 3. Sección Servicios

```html
<section id="servicios">
    <div class="container">
        <h2>Nuestros Servicios</h2>
        <div class="services-grid">
            <div class="service-card">
                <div class="service-icon">💻</div>
                <h3>Mantenimiento Preventivo</h3>
                <p>Descripción del servicio...</p>
            </div>
            <!-- 5 tarjetas más -->
        </div>
    </div>
</section>
```

**Servicios Incluidos**:
1. Mantenimiento Preventivo (💻)
2. Soporte Técnico (🔧)
3. Redes y Conectividad (🌐)
4. Seguridad Informática (🔒)
5. Cloud Computing (☁️)
6. Consultoría TI (📊)

#### 4. Sección Contacto

```html
<section id="contacto">
    <div class="container">
        <h2>Contacto</h2>
        <form class="contact-form">
            <div class="form-group">
                <label for="nombre">Nombre completo *</label>
                <input type="text" id="nombre" name="nombre" required>
            </div>
            <!-- Más campos -->
            <button type="submit" class="btn-submit">Enviar mensaje</button>
        </form>
    </div>
</section>
```

**Tipos de Input**:

1. **`type="text"`** (Nombre): Acepta cualquier texto, `required` validación HTML5
2. **`type="email"`** (Email): Valida formato email, requiere @, teclado optimizado
3. **`type="tel"`** (Teléfono): Campo opcional, teclado numérico en móvil
4. **`<textarea>`** (Mensaje): Texto multilínea, `resize: vertical` en CSS

---

## Documentación CSS Detallada

### Reset CSS

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

**Propósito**: Normalizar estilos entre navegadores

- **`margin: 0`**: Elimina márgenes externos predeterminados
- **`padding: 0`**: Elimina relleno interno predeterminado
- **`box-sizing: border-box`**: width incluye padding y border

**Ejemplo Práctico**:
```
Elemento con width: 300px, padding: 20px, border: 2px

content-box: Ancho real = 300 + 40 + 4 = 344px
border-box: Ancho real = 300px (incluye todo)
```

### Estilos Globales

```css
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    line-height: 1.6;
    color: #333;
}
```

- **`font-family`**: Lista de fuentes fallback (orden de prioridad)
- **`line-height: 1.6`**: 1.6 veces el tamaño de fuente (rango óptimo: 1.4-1.8)
- **`color: #333`**: Gris oscuro, más suave que negro puro

### Contenedor Principal

```css
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}
```

**Comportamiento Responsive**:
- Desktop (>1200px): 1200px centrado
- Tablet/móvil (<1200px): 100% del ancho menos 40px de padding

### Header Styles

```css
header {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 1rem 0;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}
```

**`position: sticky`**:
- Comportamiento híbrido: relative + fixed
- Se desplaza normalmente hasta `top: 0`
- Luego se "pega" y queda fijo
- **Ventaja**: Header siempre visible al scrollear

### Layout del Header

```css
.header-content {
    display: flex;
    align-items: center;
    justify-content: space-between;
}
```

**Flexbox**:
- `display: flex`: Activa Flexbox
- `align-items: center`: Centra verticalmente
- `justify-content: space-between`: Logo izquierda, nav derecha

### CSS Grid para Servicios

```css
.services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 2rem;
}
```

**Desglose**:
- `repeat()`: Repite patrón
- `auto-fit`: Crea tantas columnas como quepan
- `minmax(280px, 1fr)`: Mínimo 280px, máximo 1 fracción
- `1fr`: 1 fracción del espacio disponible

**Comportamiento Responsive Automático**:
```
Pantalla 1400px: 4-5 columnas
Pantalla 1200px: 4 columnas
Pantalla 900px: 3 columnas
Pantalla 600px: 2 columnas
Pantalla 300px: 1 columna
```

### Tarjetas de Servicio

```css
.service-card {
    background: white;
    padding: 2rem;
    border-radius: 10px;
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    text-align: center;
}

.service-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 10px 25px rgba(0,0,0,0.15);
}
```

**Efecto Hover**:
- `translateY(-10px)`: Sube 10px
- Sombra aumenta: más grande y oscura
- **Resultado**: Efecto "levitación" 3D

### Formulario de Contacto

```css
.contact-form {
    max-width: 600px;
    margin: 0 auto;
    background: white;
    padding: 2rem;
    border-radius: 10px;
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}
```

**Ancho**: 600px máximo (formularios estrechos más fáciles de completar)

### Media Queries - Responsive

```css
@media (max-width: 768px) {
    .header-content {
        flex-direction: column;
        gap: 1rem;
    }

    .logo, nav {
        width: 100%;
        text-align: center;
    }

    nav ul {
        justify-content: center;
        flex-wrap: wrap;
    }

    .hero h1 {
        font-size: 2rem;
    }
}
```

**Breakpoint 768px**: Estándar industria (separa tablet/móvil de desktop)

**Cambios**:
- Header: De horizontal a vertical
- Logo y Nav: 100% ancho cada uno
- Tipografía: Tamaños reducidos

---

## Documentación JavaScript

### Funcionalidad 1: Smooth Scrolling

```javascript
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function (e) {
        e.preventDefault();
        const target = document.querySelector(this.getAttribute('href'));
        if (target) {
            target.scrollIntoView({
                behavior: 'smooth',
                block: 'start'
            });
        }
    });
});
```

**Análisis**:

1. **`querySelectorAll('a[href^="#"]')`**: Selecciona todos los enlaces internos
2. **`forEach()`**: Itera sobre cada enlace
3. **`preventDefault()`**: Evita salto brusco predeterminado
4. **`getAttribute('href')`**: Obtiene valor href (ej: "#servicios")
5. **`querySelector()`**: Busca elemento con ese ID
6. **`scrollIntoView()`**: Desplaza vista suavemente

**Opciones**:
- `behavior: 'smooth'`: Scroll animado
- `block: 'start'`: Elemento al inicio de la vista

### Funcionalidad 2: Manejo del Formulario

```javascript
document.querySelector('.contact-form').addEventListener('submit', function(e) {
    e.preventDefault();
    alert('Gracias por tu mensaje. Nos pondremos en contacto contigo pronto.');
    this.reset();
});
```

**Análisis**:
- **`preventDefault()`**: Previene recarga de página
- **`alert()`**: Muestra mensaje (en producción usar mensaje inline)
- **`reset()`**: Limpia todos los campos

**Integración Real (Producción)**:

```javascript
// Opción 1: Fetch API
const response = await fetch('/api/contact', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify(data)
});

// Opción 2: EmailJS
emailjs.sendForm('service_id', 'template_id', this);

// Opción 3: Formspree
<form action="https://formspree.io/f/YOUR_ID" method="POST">
```

---

## Guía de Mantenimiento

### Tareas Comunes

#### 1. Actualizar Servicios

**Para añadir nuevo servicio**:
```html
<div class="service-card">
    <div class="service-icon">🆕</div>
    <h3>Nuevo Servicio</h3>
    <p>Descripción del nuevo servicio...</p>
</div>
```

#### 2. Modificar Información de Contacto

**Email y Teléfono**:
```html
<p>📧 Email: <a href="mailto:info@servitic.com">info@servitic.com</a></p>
<p>📱 Teléfono: <a href="tel:+34900123456">+34 900 123 456</a></p>
```

#### 3. Cambiar Colores del Tema

**Método con CSS Variables**:
```css
:root {
    --color-primario: #667eea;
    --color-secundario: #764ba2;
}

header {
    background: linear-gradient(135deg, var(--color-primario), var(--color-secundario));
}
```

### Errores Comunes

| Error | Síntoma | Solución |
|-------|---------|----------|
| Smooth scrolling no funciona | Enlaces saltan bruscamente | Verificar JavaScript en consola |
| Formulario recarga página | Página se recarga al enviar | Añadir preventDefault() |
| Grid no responsive | No se adapta a móvil | Revisar media query 768px |

### Checklist de Testing

- [ ] Probar en Chrome, Firefox, Safari
- [ ] Probar en móvil (DevTools)
- [ ] Todos los enlaces funcionan
- [ ] Formulario valida correctamente
- [ ] No hay errores en consola
- [ ] Textos sin errores ortográficos

---

## SEO y Optimización

### Meta Tags Esenciales

```html
<!-- Descripción -->
<meta name="description" content="SERVITIC ofrece servicios profesionales de mantenimiento informático en Valencia.">

<!-- Robots -->
<meta name="robots" content="index, follow">

<!-- Canonical -->
<link rel="canonical" href="https://servitic.com">
```

### Schema.org Markup

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "SERVITIC",
  "telephone": "+34900123456",
  "email": "info@servitic.com",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Valencia",
    "addressCountry": "ES"
  }
}
</script>
```

### Performance

**Optimizaciones Actuales**:
- ✅ Sin dependencias externas
- ✅ Un solo archivo HTML
- ✅ Uso de emojis (sin imágenes)

**Mejoras Futuras**:
- Minificar código (30-50% reducción)
- Lazy loading para imágenes
- Compresión Gzip
- Caché del navegador

---

## Ejercicios de Ampliación

### Nivel Básico

#### Ejercicio 1: Sección Testimonios

```html
<section id="testimonios">
  <div class="container">
    <h2>Lo Que Dicen Nuestros Clientes</h2>
    <div class="testimonios-grid">
      <div class="testimonio-card">
        <p>"Excelente servicio..."</p>
        <p class="autor">- Juan Pérez</p>
      </div>
    </div>
  </div>
</section>
```

#### Ejercicio 2: Botón Volver Arriba

```javascript
const btnVolver = document.getElementById('volver-arriba');

window.addEventListener('scroll', () => {
  if (window.scrollY > 300) {
    btnVolver.style.display = 'block';
  } else {
    btnVolver.style.display = 'none';
  }
});

btnVolver.addEventListener('click', () => {
  window.scrollTo({ top: 0, behavior: 'smooth' });
});
```

### Nivel Intermedio

#### Ejercicio 3: Modal para Detalles

```javascript
const servicios = {
  'mantenimiento': {
    titulo: 'Mantenimiento Preventivo Completo',
    descripcion: 'Información detallada...'
  }
};

document.querySelectorAll('.service-card').forEach(card => {
  card.addEventListener('click', () => {
    // Mostrar modal con información
  });
});
```

### Nivel Avanzado

#### Ejercicio 4: Sistema de Temas

```javascript
const toggleTema = document.getElementById('toggle-tema');

toggleTema.addEventListener('click', () => {
  const temaActual = document.documentElement.getAttribute('data-tema');
  const nuevoTema = temaActual === 'oscuro' ? 'claro' : 'oscuro';
  
  document.documentElement.setAttribute('data-tema', nuevoTema);
  localStorage.setItem('tema', nuevoTema);
});
```

---

## Glosario Técnico Completo

### HTML
- **Elemento Semántico**: Etiqueta que describe contenido
- **Atributo**: Información adicional de elemento
- **Validación**: Verificación de datos en formularios

### CSS
- **Box Model**: margin → border → padding → content
- **Flexbox**: Layout unidimensional
- **Grid**: Layout bidimensional
- **Pseudo-clase**: Estado (`:hover`, `:focus`)
- **Responsive**: Adaptable a pantallas

### JavaScript
- **Callback**: Función como argumento
- **DOM**: Document Object Model
- **Evento**: Acción del usuario
- **Promise**: Operación asíncrona

### Web General
- **SEO**: Optimización para buscadores
- **UX**: Experiencia de usuario
- **API**: Application Programming Interface

---

## Recursos Adicionales

### Documentación Oficial
- **MDN Web Docs**: https://developer.mozilla.org/es/
- **W3Schools**: https://www.w3schools.com/
- **Can I Use**: https://caniuse.com/

### Herramientas
- **VS Code**: Editor recomendado
- **Chrome DevTools**: Herramientas de desarrollo
- **Lighthouse**: Auditoría de performance

---

**Documentación Version**: 1.0  
**Última Actualización**: Enero 2026  
**Autor**: Material educativo SERVITIC  
**Licencia**: Uso educativo libre