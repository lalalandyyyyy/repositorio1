# 🎾 El Clubsito — Landing Page (Header & Hero Section)

Implementación responsiva (Mobile-First & Desktop) de la cabecera principal (`<header>`) y sección *Hero* para el club deportivo **El Clubsito** (Torreón, Coahuila), construida con HTML5 semántico y **Tailwind CSS v4**.

---

## URL
https://lalalandyyyyy.github.io/repositorio1/

## 📋 Características principales

* **HTML5 Semántico:** Uso estricto de etiquetas estructurales (`<header>`, `<nav>`, `<main>`, `<section>`) para accesibilidad y SEO.
* **Tailwind CSS v4 (CDN Oficial):** Configuración moderna mediante bloques `@theme` directamente en CSS sin necesidad de archivos `tailwind.config.js` externos.
* **Navbar Responsivo con Flexbox:**
  * **Desktop (`lg:`):** Distribución horizontal en tres bloques (Logotipo, enlaces de navegación centrales y botones de acción a la derecha).
  * **Mobile:** Menú compacto con CTA rápido y navegación desplegable interactiva mediante JavaScript puro.
* **Hero Adaptativo (Dual Layout):**
  * **Desktop:** Fotografía de fondo a pantalla completa (*full-bleed*) con superposición de degradados oscuros, alineación a la izquierda y tarjetas de métricas translúcidas (`backdrop-blur`).
  * **Mobile:** Diseño editorial claro con degradado cálido superior, tipografía centrada, fotografía enmarcada con bordes redondeados y cuadrícula de indicadores de 2×2.

---

## 🎨 Sistema de Diseño

Todos los tokens visuales están definidos en la directiva `@theme` dentro del documento HTML:

### Paleta de Colores

| Token CSS | Código Hex | Uso principal |
| :--- | :--- | :--- |
| `--color-brand-dark` | `#022320` | Fondos oscuros, textos principales y contrastes |
| `--color-brand-teal` | `#064446` | Superposiciones de imagen y tarjetas translúcidas |
| `--color-brand-lime` | `#8BCE08` | Botones de acción primaria en Desktop y acentos |
| `--color-brand-orange` | `#FA4B00` | Destacados tipográficos, métricas clave y CTA Mobile |
| `--color-brand-sand` | `#EBE7E5` | Bordes sutiles, fondos claros y textos secundarios |

### Tipografía

* **Títulos principales (`font-display`):** *Dazzle Unicase* (Respaldo: *Archivo Black*).
* **Subtítulos y métricas (`font-subtitle`):** *Finalsix* (Respaldo: *Plus Jakarta Sans*).
* **Cuerpo de texto (`font-sans`):** *Forma DJR Desk* (Respaldo: *DM Sans*).

---

## 📁 Estructura de Archivos Sugerida

Para que los recursos gráficos locales carguen correctamente, organiza tu proyecto de la siguiente manera:

```text
el-clubcito/
├── index.html
├── README.md
└── assets/
    ├── logo-el-clubcito.svg   # Logotipo vectorial del club
    └── hero-canchas.jpg       # Fotografía panorámica de las canchas
```

> **Nota:** El código incluye un *fallback* automático en el logotipo por si la ruta local `./assets/logo-el-clubcito.svg` aún no está disponible.

---

## 🚀 Instalación y Uso

Al utilizar **Tailwind CSS v4 vía CDN**, este proyecto no requiere procesos de compilación (`npm`, `vite` o `webpack`):

1. Clona o descarga los archivos en tu equipo.
2. Coloca tus imágenes oficiales dentro de la carpeta `./assets/` respetando los nombres indicados (o actualiza los atributos `src` en `index.html`).
3. Abre `index.html` directamente en cualquier navegador moderno o utiliza una extensión como **Live Server** en VS Code.