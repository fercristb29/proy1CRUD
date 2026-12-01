# Rediseño visual: tema "Esmeralda"

Este documento describe el cambio de apariencia del Sistema Escolar. **No se modificó la lógica del proyecto**: modelos, vistas, formularios, rutas, migraciones y base de datos permanecen igual. Solo cambió la capa visual (CSS y plantillas HTML).

## Qué cambió

| Elemento | Antes | Ahora |
| --- | --- | --- |
| Paleta | Azul Bootstrap y barra oscura | Verde esmeralda (`#0f766e`) con acento ámbar (`#f59e0b`) y fondo gris cálido |
| Barra superior | Oscura, solo icono de usuario | Clara, con logotipo y chip con el nombre del usuario |
| Menú lateral | Oscuro, secciones "Principal" y "Módulos" | Claro, con opciones tipo pastilla; secciones "Panel" y "Gestión escolar" |
| Inicio | Emblema circular centrado | Portada con degradado y tarjetas con icono en caja |
| Login | Tarjeta centrada sobre fondo azul | Pantalla dividida: panel de marca y formulario |
| Tablas | Rayadas estándar | Encabezado verde, esquinas redondeadas y sombra suave |
| Botones | Rellenos azul/gris/rojo | Primario verde; Editar y Eliminar en estilo contorno |
| Pie de página | No existía | Pie con el nombre del sistema |

## Archivos

| Archivo (dentro de `sistema_escolar/`) | Cambio |
| --- | --- |
| `static/css/tema.css` | **Nuevo.** Sobrescribe los estilos de SB Admin mediante variables CSS. |
| `templates/base.html` | Carga `tema.css`, nueva barra superior, menú lateral, encabezados de sección y pie. |
| `templates/login.html` | Nueva estructura visual del inicio de sesión. |
| `inicio/templates/inicio/index.html` | Nueva portada y tarjetas de resumen. |

`static/css/styles.css` no se tocó: `tema.css` se carga después y tiene prioridad.

## Qué se conservó

- Los `id` y clases que usa SB Admin (`sidebarToggle`, `layoutSidenav`, `sb-sidenav`, etc.), por lo que el botón de mostrar u ocultar menú sigue funcionando.
- Todas las etiquetas de Django (`{% url %}`, `{% block %}`, `{% csrf_token %}`, `{% static %}`) y las variables de contexto (`tarjetas`, `user`, `messages`, `form`).
- Las plantillas de catálogos y CRUD heredan el nuevo aspecto sin editarse, porque extienden `base.html` y usan clases de Bootstrap.

## Personalizar los colores

Los colores están en variables al inicio de `static/css/tema.css`:

```css
:root {
    --ee-primario: #0f766e;
    --ee-primario-osc: #115e59;
    --ee-primario-claro: #ccfbf1;
    --ee-acento: #f59e0b;
    --ee-fondo: #f4f6f3;
}
```

Cambiando estos valores se actualiza todo el sistema.

## Cómo probarlo

```bash
cd sistema_escolar
python manage.py runserver
```

Si el navegador muestra los colores anteriores, recarga sin caché (`Ctrl + F5`). Revisa `/`, `/login/`, `/catalogos/` y una lista de Carreras o Materias.

## Pendientes

- Probar el aspecto en pantallas pequeñas con las pantallas de catálogos.
- Las plantillas `crud/*.html` y las de catálogos siguen usando los mismos textos; solo se renovó su apariencia.
