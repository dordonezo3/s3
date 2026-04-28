# Revisión de la mini landing page

## 1. Qué etiquetas semánticas usaron

La página usa etiquetas semánticas básicas y correctas para una landing page:

- `header`: para el encabezado principal con el nombre del producto.
- `section`: para separar bloques de contenido como hero, beneficios y formulario.
- `article`: para cada tarjeta de beneficio, lo que ayuda a identificar contenido independiente dentro de la sección.
- `footer`: para el pie de página con el aviso de copyright.
- `form`: para agrupar el formulario de contacto.
- `label`: para describir cada campo del formulario de forma explícita.

Esto mejora la estructura del documento y facilita la lectura por personas y tecnologías de asistencia.

## 2. Dónde aplicaron variables CSS

Las variables CSS se definieron en `:root` para centralizar colores y espaciado:

- `--color-primario`: se usa en el fondo del bloque `#hero` y en el color del botón.
- `--color-secundario`: se usa en el fondo del `header`.
- `--espaciado`: se usa en padding y separaciones internas de varias secciones, botones, tarjetas, formulario e inputs.

En general, se aplicaron en:

- Colores de fondo y texto.
- Espaciado de secciones, botones y formularios.
- Diseño visual reutilizable para evitar repetir valores fijos.

## 3. Cómo hicieron responsive

El diseño responsive se resolvió con una regla media query:

```css
@media (min-width: 768px) {
  .contenedor {
    flex-direction: row;
  }
}
```

Comportamiento esperado:

- En móvil, `.contenedor` organiza las tarjetas en una sola columna.
- En desktop, cambia a `row`, por lo que las tarjetas se muestran en dos columnas o lado a lado.

Esto cumple con el cambio de layout solicitado entre móvil y escritorio.

## 4. Qué aplicaron de accesibilidad

La página incluye varias prácticas básicas de accesibilidad:

- `lang="es"` en la etiqueta `html`, para indicar el idioma del contenido.
- `meta name="viewport"`, que mejora la visualización en dispositivos móviles.
- `label` asociado a cada input mediante `for` e `id`, lo que ayuda a lectores de pantalla y mejora la usabilidad.
- `aria-label="Formulario de contacto"` en el formulario, aportando una descripción adicional del propósito del bloque.
- Uso de estructura semántica, que facilita la navegación y comprensión del contenido.

## Conclusión

La mini landing page sí cumple con los requisitos solicitados: usa semántica HTML, variables CSS, responsive design, accesibilidad básica, formulario simple y selectores por etiqueta, clase e id.