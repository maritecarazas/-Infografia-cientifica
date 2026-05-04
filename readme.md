# Gestión Sanitaria en el Cultivo de Trucha Arcoíris - Infografía Interactiva

Este proyecto es una infografía estadística e interactiva de alta fidelidad, diseñada para la visualización de datos académicos relacionados con la acuicultura. El diseño se centra en la "revelación progresiva", manteniendo una interfaz limpia que muestra cifras y gráficos complejos únicamente mediante la interacción del usuario (hover).

## 🚀 Tecnologías Utilizadas

Para garantizar un rendimiento óptimo y una carga ligera, el proyecto utiliza tecnologías web estándar sin dependencias externas:

* **HTML5 Semántico:** Estructura clara para accesibilidad y SEO académico.
* **CSS3 (Vanilla):**
    * **Diseño Responsivo:** Metodología *Mobile First* con CSS Grid y Flexbox.
    * **Efectos Hover:** Implementación de transformaciones 3D, sombras interiores y transiciones fluidas.
    * **Gráficos CSS:** Visualizaciones estadísticas (barras, circulares y líneas) generadas íntegramente con estilos.
* **JavaScript (ES6+):** Lógica asíncrona preparada para la integración de datos externos (Fetch API) sin bloquear el renderizado.
* **SVG Inline:** Íconos vectoriales integrados directamente en el código para permitir el control de color mediante `currentColor`.

## 📂 Estructura del Proyecto

El código está diseñado para ser modular y escalable. Aunque se entrega en un formato integrado para facilitar su portabilidad, se recomienda la siguiente organización:

```text
/infografia-trucha
│
├── index.html          # Contenedor principal (HTML, CSS y JS integrado)
├── data/
│   └── stats.json      # (Opcional) Archivo para carga dinámica de estadísticas
└── assets/
    └── icons/          # Almacén de archivos vectoriales originales