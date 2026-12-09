# Nueve Reinos · Guía de God of War (2018)

Guía interactiva de **God of War (2018)** hecha con **HTML, CSS y JavaScript puro**, sin librerías. Reúne personajes, enemigos, armas y reinos en tarjetas que se giran, con buscador, filtros, favoritos, modo oscuro y un formulario para añadir tus propias entradas.

**🔗 Web en directo: [raulo9.github.io/web-god-of-war](https://raulo9.github.io/web-god-of-war/)**

Proyecto de la asignatura de **Diseño de Interfaces Web** (2.º DAW). Es mi primer proyecto con JavaScript.

## Páginas

| Página | Qué hay |
|---|---|
| **[Catálogo](https://raulo9.github.io/web-god-of-war/)** (`index.html`) | 25 entradas (8 personajes, 7 enemigos, 4 armas y 6 reinos) en tarjetas que se giran. Buscador, filtro por categoría, orden por nombre, poder o peligro, solo favoritos y una ficha ampliada de cada entrada. |
| **[Añadir entrada](https://raulo9.github.io/web-god-of-war/anotar.html)** (`anotar.html`) | Formulario validado para crear tus propias entradas, con imagen opcional. Desde «Mis entradas» se pueden editar y borrar. |
| **[Documento de diseño](https://raulo9.github.io/web-god-of-war/diseno.html)** (`diseno.html`) | La idea del proyecto, wireframes, paleta y tipografía, la tabla de funcionalidades, los problemas que encontré y cómo los resolví, y qué mejoraría en una versión 2. |

## Funcionalidades

- **Tarjetas que giran:** por delante, la imagen y el nombre; por detrás, la categoría, el reino, la descripción, una barra de poder y las estrellas de peligro. Giran con un botón, también con el teclado.
- **Buscador en tiempo real** que no distingue tildes ni mayúsculas, con un resumen de resultados y el poder medio.
- **Filtros y orden:** categorías en «píldoras», orden por nombre, poder o peligro, e interruptor de solo favoritos.
- **Favoritos y modo oscuro** que se recuerdan entre visitas.
- **Entradas propias:** el formulario valida cada campo, cuenta los caracteres de la descripción y recorta la imagen subida con un `canvas` al formato de la tarjeta (4:5).
- **Ficha ampliada** en un `<dialog>` con la imagen completa.
- **Modo espartano:** un easter egg que se activa con el código Konami (↑ ↑ ↓ ↓ ← → ← → B A). La página arde y tiembla durante unos segundos, con sonido incluido.

## Lo técnico

- **Un solo script** (`js/main.js`) para las tres páginas: cada parte solo se activa si su elemento existe en la página.
- **DOM dinámico:** las tarjetas se crean desde un array de objetos y los clics se gestionan con delegación de eventos.
- **`localStorage`** para el tema, los favoritos y las entradas propias.
- **Accesibilidad:** HTML semántico, todo lo que se pulsa es un `button` o un enlace, `aria-expanded`, `aria-pressed`, `aria-invalid` y `aria-live` en los mensajes, el foco se mantiene al redibujar, y se respeta «reducir movimiento». Cada categoría tiene su color, pero también su nombre escrito, para no depender solo del color.
- **Responsive, mobile first:** 1 columna en móvil, 3 en tablet y 4 en escritorio. Menú hamburguesa hasta 1280 px.
- **Tipografía:** Cinzel, de Google Fonts, inspirada en las inscripciones romanas.

## Estructura

```
├── index.html       Catálogo
├── anotar.html      Añadir entrada
├── diseno.html      Documento de diseño
├── css/estilos.css  Hoja de estilos común, con modo claro y oscuro
├── js/main.js       Toda la lógica de las tres páginas
├── img/             Imágenes del juego (img/grande/ tiene las versiones verticales)
└── audio/           Sonido del modo espartano
```

## Verlo en local

No hace falta instalar nada: abre `index.html` en el navegador o usa la extensión Live Server de VS Code.

## Créditos y aviso

- God of War y sus imágenes son propiedad de Sony Interactive Entertainment y Santa Monica Studio. Los textos de las tarjetas son míos, y los valores de poder y peligro son una valoración personal, no datos oficiales.
- **Proyecto de clase sin ánimo de lucro y sin relación con Sony.** El material del juego se usa solo con fines educativos.
- Para preparar el proyecto me apoyé en una IA (Claude) y después leí y probé cada función para poder explicarla. Está indicado en el documento de diseño.

## Autor

**Raúl Oliva García** · [LinkedIn](https://www.linkedin.com/in/raul-oliva-garc%C3%ADa/) · [Portfolio](https://raulo9.github.io/) · [GitHub](https://github.com/raulo9)
