# Tarjeta de Perfil Responsive (Mobile-First)

Maquetación de una tarjeta de perfil de usuario aplicando un patrón **mobile-first** completo, con foco en la mecánica del diseño responsivo, unidades relativas, Flexbox y validación sistemática en Chrome DevTools.

## Objetivos técnicos

* **CSS base mobile-first (320px):** layout funcional y legible sin overflow horizontal, tipografía base de `16px`, espaciado en `rem`, estadísticas apiladas en columna y botones con área táctil accesible (`min-height: 44px`).
* **Media query para tablet (`@media (min-width: 768px)`):** aumento progresivo de `padding`, escalado de avatar (`100px`) y cambio de `.card__stats` a fila horizontal (`flex-direction: row`).
* **Media query para desktop (`@media (min-width: 1024px)`):** límite de ancho legible (`max-width: 32rem`), centrado con `margin: 0 auto`, mayor aire interno (`2rem`) y botones dispuestos en fila.
* **Cascada limpia:** las media queries sobrescriben únicamente las propiedades que cambian, heredando el resto de la base.

## Tecnologías

* HTML5 semántico (`<meta name="viewport">`)
* CSS3 (Flexbox, unidades `rem`, metodología BEM, media queries con `min-width`)
* Chrome DevTools (Device Mode)

## Validación en Chrome DevTools

| Breakpoint | Validaciones clave | Captura |
| :--- | :--- | :---: |
| **Mobile (320px)** | Sin scroll horizontal, tipografía legible, stats apilados y botones accesibles. | ![Vista 320px](./screenshots/320px.png) |
| **Tablet (768px)** | Stats en fila horizontal, mayor aire interno y media query activa en Styles. | ![Vista 768px](./screenshots/768px.png) |
| **Desktop (1024px)** | Tarjeta centrada con `max-width`, botones en fila y sin ocupar todo el ancho. | ![Vista 1024px](./screenshots/1024px.png) |

## Estructura del proyecto

```text
tarjeta-perfil-responsive/
├── screenshots/
│   ├── 320px.png
│   ├── 768px.png
│   └── 1024px.png
├── index.html
├── styles.css
└── README.md