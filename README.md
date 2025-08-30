# Restaurante FU-MAN-CHU - Product Landing Page

## Descripción del Proyecto
Landing page para el restaurante de comida asiática-criolla **FU-MAN-CHU**, ubicado en Surquillo, Lima.

##  Enlaces
- **Sitio en vivo:** [Ver en GitHub Pages](https://tu-usuario.github.io/product-landing-page)
- **Repositorio:** [GitHub Repository](https://github.com/tu-usuario/product-landing-page)

##  Historias de Usuario Implementadas

### HU1: Galería de Fotos del Restaurante
**Como** cliente potencial, **quiero** ver fotos del restaurante, ambiente y platos **para** conocer el lugar antes de visitarlo y sentirme más confiado al hacer una reserva.

**Criterios de Aceptación:**
- ✅ Muestra 6 fotos organizadas en grid responsive
- ✅ Las imágenes tienen alt text descriptivo para accesibilidad
- ✅ Usa CSS Grid para layout y es responsive en móviles
- ✅ Incluye hover effects para mejorar la interactividad
- ✅ Integrada entre las secciones de Menú y Testimonios

**Implementación técnica:**
- CSS Grid con `repeat(auto-fit, minmax(300px, 1fr))`
- Hover effects con `transform: translateY(-8px)` y `box-shadow`
- Media queries específicas para tablets y móviles
- Estructura semántica con `<article>` para cada foto

### HU2: Información de Horarios y Ubicación Ampliada
**Como** cliente, **quiero** encontrar fácilmente horarios detallados, información de delivery y ubicación **para** planificar mi visita o pedido sin tener que llamar.

**Criterios de Aceptación:**
- ✅ Muestra horarios de almuerzo y cena claramente
- ✅ Incluye información completa de zonas de delivery y costos
- ✅ Usa Flexbox para organizar la información en columnas
- ✅ Responsive y accesible con enlaces funcionales
- ✅ Integrada como sección independiente antes del footer

**Implementación técnica:**
- Flexbox con `flex-wrap` para diseño responsive
- Tarjetas con hover effects y transiciones CSS
- Media queries para adaptación móvil

## 🛠️ Decisiones Técnicas Clave

### **HTML5 Semántico y Accesibilidad**
- Estructura semántica con `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`
- Roles ARIA: `role="banner"`, `role="navigation"`, `role="main"`, `role="contentinfo"`
- Skip links para navegación por teclado
- Alt text descriptivo en todas las imágenes
- Labels asociados correctamente en formularios

### **CSS Layout Moderno**
- **CSS Grid:** Implementado en menú, testimonios y galería para layouts
- **Flexbox:** Usado en navbar, beneficios e información de horarios para distribución flexible
- **Variables CSS:** `--color-principal`, `--color-secundario` para consistencia de diseño
- **Mobile-first approach:** Media queries progresivas desde 480px hasta desktop

### **Responsive Design**
- **Móviles (320px-480px):** Layout de una columna, texto optimizado
- **Tablets (481px-768px):** Distribución en 2 columnas, navegación adaptada


## 🎨 Características Implementadas

### **Secciones Principales**
- **Hero Section:** Presentación principal con call-to-action
- **Beneficios:** Razones para elegir el restaurante
- **Menú Destacado:** Platos principales con precios
- **Galería:** Fotos del ambiente y cocina (HU1)
- **Testimonios:** Reseñas de clientes
- **Información:** Horarios y delivery detallados (HU2)
- **Reservas:** Formulario completo de reserva
- **Footer:** Información de contacto y redes sociales

## 📱 Compatibilidad
- ✅ Responsive design para todos los dispositivos
- ✅ Navegación por teclado
- ✅ Lectores de pantalla
- ✅ Rendimiento optimizado

## 🚀 Tecnologías Utilizadas
- **HTML5** con estructura semántica
- **CSS3** con Flexbox y Grid
- **Responsive Design** con media queries
- **Variables CSS** para theming
- **GitHub Pages** para deployment
---
*Desarrollado como proyecto del Módulo 1: Fundamentos de la Web Moderna*