# 🧮 Calculadora Semántica HTML5

> **Una exploración profunda de la semántica web, accesibilidad y buenas prácticas sin una sola línea de CSS o JavaScript.**

![HTML5 Badge](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Accessibility Badge](https://img.shields.io/badge/A11y-WCAG_2.1-blue?style=for-the-badge)
![Pedagogical Badge](https://img.shields.io/badge/Focus-Education-success?style=for-the-badge)

---

## 📖 Sobre el Proyecto

Este repositorio aloja una **Calculadora Básica** construida exclusivamente con **HTML5**. No se han utilizado hojas de estilo (CSS) ni scripts (JS). El propósito fundamental no es la funcionalidad operativa, sino demostrar la riqueza semántica que ofrece el estándar HTML moderno.

Sirve como material didáctico para estudiantes de desarrollo web que deseen trascender el uso excesivo de `<div>` y `<button>`, entendiendo cómo una estructura correcta beneficia la accesibilidad (Screen Readers) y el SEO, además de preparar el terreno para estilos y lógica robustos.

---

## ✨ Características Pedagógicas

Este proyecto implementa y explica el uso de etiquetas avanzadas y atributos específicos:

### 🏛️ Estructura Semántica
- **`<article>`**: Encapsula la calculadora como un componente independiente.
- **`<header>` & `<footer>`**: Utilizados contextualmente tanto para la página como para el componente.
- **`<main>`**: Delimita el contenido principal del documento.

### ⌨️ Interacción y Formularios
- **`<fieldset>` & `<legend>`**: Agrupación lógica y accesible de controles (Pantalla vs. Teclado).
- **`<output>`**: Elemento semántico específico para mostrar resultados de cálculos.
- **`<data>`**: Asocia valores legibles por máquina a contenido legible por humanos (ej. `<data value="7">Siete</data>`).
- **`<kbd>`**: Representa entradas de teclado, ideal para los operadores de la calculadora.

### ♿ Accesibilidad (A11y)
- **`aria-label` & `aria-labelledby`**: Proveen descripciones textuales para elementos visuales o icónicos.
- **`role` attributes** (implícitos y explícitos).
- Navegación lógica por teclado (Tab Index natural).

### 🔧 Preparación para Desarrolladores
- **Metodología BEM**: Clases nombradas estrictamente (ej. `calculator__btn--operator`) para facilitar el estilizado futuro con CSS.
- **Data Attributes**: Uso de `data-type` y `data-value` para facilitar la selección y lógica con JavaScript.

---

## 📂 Estructura del Proyecto

```text
/
├── index.html      # El núcleo del proyecto. Contiene toda la estructura y comentarios explicativos.
└── README.md       # Esta documentación.
```

## 🚀 Cómo Usar Este Material

1.  **Clonar/Descargar** este repositorio.
2.  **Abrir `index.html`** en cualquier navegador web moderno.
3.  **Inspeccionar el Código**: Haz clic derecho > "Ver código fuente" o usa las DevTools (F12).
4.  **Leer los Comentarios**: El código está profusamente comentado explicando el *porqué* de cada decisión técnica.

---

## 🎓 Lecciones Clave

Al estudiar este código, el alumno aprenderá:
*   Por qué `<button type="button">` es crucial dentro de formularios que no envían datos.
*   Cómo organizar una interfaz compleja sin necesidad de `divs` anidados innecesarios ("divitis").
*   La importancia de etiquetar correctamente los inputs y outputs para usuarios de tecnologías de asistencia.

---

## 🤝 Autoría y Licencia

Creado con fines educativos por **Adakademy**.
Libre para uso en aulas y material didáctico.

> *"El código limpio se lee como prosa bien escrita."*
