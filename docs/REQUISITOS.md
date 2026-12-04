# Cobertura de la consigna

Relación entre la consigna (`TPO Segundo Cuatrimestre 2026.pdf`, incluida en el proyecto del backend) y las pantallas que la implementan.

## Requisitos obligatorios

| Requisito del PDF                  | Pantallas / implementación                                                                                            |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Información general y contacto     | Inicio, Nosotros, Contacto y pie de página; datos de `/store`.                                                        |
| Catálogo y navegación              | `/productos`, detalle `/productos/:id`; paginación real de la API.                                                    |
| Búsqueda y categorías              | Texto, categoría, disponibilidad y rango de precios; filtros almacenados en URL.                                      |
| Datos de cada publicación          | Nombre, categoría, imagen o ilustración identificada, descripción, precio ARS y disponibilidad.                       |
| 20 productos precargados           | El backend carga 20 productos y datos de demostración en la base. El frontend no incluye datos ficticios propios.     |
| Registro del administrador         | `/registrarse`: nombre, apellido, correo, teléfono, contraseña, confirmación y código de invitación.                  |
| Correos únicos                     | Validación de formato local y mensaje del conflicto `EMAIL_CONFLICT` del servidor.                                    |
| Inicio y cierre de sesión          | `/ingresar` y acción de cierre real mediante `/auth/logout`.                                                          |
| Recuperación de contraseña         | `/recuperar-contrasena` y `/restablecer-contrasena`, con el código que devuelve la API en desarrollo.                 |
| Edición del perfil                 | `/admin/perfil`: nombre, apellido, correo y teléfono.                                                                 |
| Información institucional          | `/admin/comercio`: nombre, descripción, dirección, teléfono, redes y horarios; creación y actualización mediante PUT. |
| Crear, editar y eliminar productos | `/admin/productos`, formulario nuevo y de edición, confirmación de eliminación.                                       |
| Activar y desactivar               | Interruptor en listado y casilla en formulario; productos inactivos ocultos por la API pública.                       |
| Categoría obligatoria              | Selector requerido; sin categorías se ofrece crear una antes de agregar productos.                                    |
| CRUD de categorías                 | `/admin/categorias`, alta, edición y eliminación con aviso de categoría en uso.                                       |
| Formulario de contacto             | Nombre, correo, teléfono opcional, asunto y mensaje. POST a `/inquiries`; confirmación después de persistir.          |
| Gestión de consultas               | Listado, detalle, filtro de estado, cambio a pendiente/leída/respondida, feedback interno y eliminación confirmada.   |
| Roles                              | Visitante accede al sitio público; administrador autenticado accede a `/admin/*`.                                     |
| React, HTML, CSS, JavaScript       | React + Vite, JSX, CSS Modules; sin TypeScript.                                                                       |
| React Router                       | Navegación declarativa con rutas anidadas, rutas protegidas y página 404.                                             |
| Componentes reutilizables          | Layouts, formulario, campos, botones, avisos, tarjetas, paginación y diálogo.                                         |
| API REST y persistencia            | Fetch a la API REST; los datos se guardan en PostgreSQL.                                                              |
| Validaciones de formularios        | Reglas locales, errores por campo y validaciones independientes del servidor.                                         |
| Autenticación y autorización       | JWT, perfil validado, manejo de expiración y autorización del backend.                                                |
| Manejo de errores                  | Fallos de conexión, errores de negocio traducidos, estados vacíos y reintentos.                                       |
| Diseño responsive                  | Navegación móvil, grillas adaptables, formularios de una columna y tablas desplazables.                               |
| Separación frontend/backend        | Proyectos independientes; comunicación por API REST mediante proxy local.                                             |

## Extra implementado: dashboard con métricas y estadísticas

En `/admin`, el Resumen muestra total de productos, activos e inactivos, distribución por disponibilidad y categoría, y consultas por estado. Incluye barras con cantidades y porcentajes, categorías vacías, actualización manual, fecha de actualización, carga, error y reintento. Las barras se dibujan con CSS, sin bibliotecas de gráficos.

Los conteos de productos incluyen todas las páginas y los inactivos. Las consultas utilizan `meta.total` por estado. No se presentan estadísticas históricas ni de ventas.

## Extra implementado: productos destacados

Administración permite marcar y desmarcar productos destacados desde el listado y desde el formulario de alta/edición, con filtro de selección manual. Una oferta publicada también destaca al producto en el sitio público. Inicio muestra hasta cuatro destacados activos, con prioridad para las ofertas, y enlaza al catálogo filtrado. Las tarjetas y el detalle identifican la selección.

El backend guarda la selección en `is_featured` y ofrece el filtro `isFeatured` en las rutas públicas y administrativas. Los inactivos permanecen ocultos públicamente aunque sean destacados. La selección es independiente de la disponibilidad y no tiene límite ni orden manual.

## Extra implementado: múltiples imágenes por publicación

Los productos admiten de una a diez imágenes ordenadas (URLs HTTP/HTTPS o fotos propias del catálogo), con principal en la primera posición. Administración permite agregar, quitar y reordenar con botones; valida cada URL, el límite y los duplicados. El detalle público presenta miniaturas seleccionables con mouse o teclado, posición actual y alternativa local ante fallos de carga. Las tarjetas usan la principal.

La tabla `product_images` guarda la galería de cada producto. Altas y ediciones se guardan en una transacción, con bloqueo de la fila al editar; editar otros campos conserva la galería. Eliminar un producto elimina sus imágenes en cascada. Las imágenes se informan como URLs, sin carga de archivos.

## Extra implementado: promociones y novedades

El administrador puede crear, editar, publicar, volver a borrador y eliminar promociones o novedades. Inicio muestra las publicaciones visibles. Una promoción vinculada a un producto muestra el precio promocional y el habitual tanto en Inicio como en el catálogo y el detalle. El filtro y el orden por precio usan el importe vigente de la API.

## Extra implementado: buscador avanzado con rango de precios

El catálogo permite precio mínimo y máximo opcionales en ARS, aplicados al pulsar un botón. Los límites son inclusivos y se combinan con los filtros, orden y paginación existentes. Se validan importes no negativos con hasta dos decimales y mínimo menor o igual al máximo en frontend y backend. La URL conserva los límites; aplicar un rango reinicia la página y limpiar filtros los elimina.

## Documentación de entrega

- Documento principal: `output/pdf/Pixel-Forge-Componentes-TPO-2026.pdf` (fuente en `output/Pixel-Forge-Componentes-TPO-2026.md`), con descripción funcional, modelo de datos, diagrama de navegación y manual de instalación y configuración.
- Modelo de datos ampliado: `backend/docs/BASE_DE_DATOS.md`, en el proyecto del backend.
- Diagrama de navegación y arquitectura: `ARQUITECTURA.md`.
- Manual de instalación: secciones 10 a 10.2 del documento principal, README del backend (base de datos y API) y README del frontend.
- Código fuente: ambos proyectos, sin `node_modules`.
- Script de creación de base con datos de demostración: `backend/database/create_database.sql`.

## Decisiones de diseño y alcance

- Tema: componentes para videojuegos. Marca: Pixel Forge Componentes.
- Estética sobria y minimalista, exclusivamente modo claro.
- El sistema se ejecuta localmente.
- Se implementan los requisitos obligatorios, el dashboard, los productos destacados, las múltiples imágenes, las promociones y novedades y la ampliación del buscador con precio mínimo y máximo.
- El sistema no envía correos. La recuperación de contraseña se completa con el código que devuelve la API en desarrollo.
- No se implementan carrito, pagos ni envíos, porque no forman parte de la consigna.
- Las imágenes de los productos se gestionan mediante URLs, sin carga de archivos.
