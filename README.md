# Pixel Forge Componentes: frontend

Frontend del TPO de Aplicaciones Interactivas, separado del proyecto del backend. Incluye el sitio público y el área de administración con React, JavaScript, React Router y CSS Modules. La interfaz utiliza exclusivamente modo claro y está adaptada a dispositivos móviles.

La consigna (**TPO Segundo Cuatrimestre 2026.pdf**) está en la raíz del proyecto del backend. Los requisitos se relacionan con las pantallas en [docs/REQUISITOS.md](docs/REQUISITOS.md).

## Documentación de entrega

- [output/pdf/Pixel-Forge-Componentes-TPO-2026.pdf](output/pdf/Pixel-Forge-Componentes-TPO-2026.pdf): documentación técnica y funcional completa, con descripción funcional, modelo de datos, diagrama de navegación y manual de instalación y configuración. La fuente editable es [output/Pixel-Forge-Componentes-TPO-2026.md](output/Pixel-Forge-Componentes-TPO-2026.md).
- El backend, el script de creación de la base de datos y la consigna están en el proyecto del backend (`Aplicaciones-Interactivas-TPO.zip` o el repositorio [Aplicaciones-Interactivas-TPO](https://github.com/matiasalek/Aplicaciones-Interactivas-TPO)).

## Ejecución local

Requisitos: Node.js 24 o posterior y npm (se desarrolló con 24.20.0, indicada en `.node-version`). El backend tiene que estar funcionando con su base de datos preparada.

1. Obtener el código: descomprimir `Aplicaciones-Interactivas-TPO.zip` y `Aplicaciones-Interactivas-TPO-Frontend.zip` en una misma carpeta (en Windows, clic derecho → _Extraer todo…_). Si queda una carpeta dentro de otra con el mismo nombre, usar la exterior. Como alternativa, clonar ambos repositorios:

   ```bash
   git clone https://github.com/matiasalek/Aplicaciones-Interactivas-TPO.git
   git clone https://github.com/matiasalek/Aplicaciones-Interactivas-TPO-Frontend.git
   ```

2. Instalar PostgreSQL, preparar la base y levantar la API siguiendo el «Inicio rápido» del README del backend (`Aplicaciones-Interactivas-TPO/README.md`). La API debe responder en `http://localhost:3000/api/v1/health`.
3. Abrir una terminal nueva, sin cerrar la de la API (en Windows, otra ventana del Símbolo del sistema). Desde la carpeta donde están los dos proyectos:

   ```bash
   cd Aplicaciones-Interactivas-TPO-Frontend
   npm ci
   npm run dev
   ```

4. Abrir **http://127.0.0.1:5173** en el navegador. El sitio queda disponible mientras la terminal siga abierta.
5. Para el área privada, entrar a **Acceso admin** con la cuenta de demostración que crea la carga inicial del backend:

   | Correo                 | Contraseña        |
   | ---------------------- | ----------------- |
   | `admin@pixelforge.com` | `PixelForge2026!` |

   Para probar el registro de otra cuenta, usar el código de invitación `pixel-forge-demo-2026`, configurado en `ADMIN_INVITE_CODE` del `.env` del backend.

El frontend no necesita archivo `.env` ni configuración de CORS: el servidor de Vite reenvía `/api` a `http://localhost:3000`. Solo si la API usa otro puerto, copiar `.env.example` como `.env`, ajustar `API_TARGET` y reiniciar con `npm run dev`. El puerto 5173 tiene que estar libre.

Si PostgreSQL o la API están detenidos, las pantallas muestran un error con la posibilidad de reintentar.

## Funcionalidad

- Inicio, catálogo con búsqueda por texto, categoría, disponibilidad, precio mínimo/máximo, orden y paginación.
- Detalle del producto con galería de imágenes, descripción, precio y disponibilidad; consulta con asunto precargado.
- Información del comercio, dirección, teléfono, redes y horarios obtenidos de la API.
- Formulario de contacto persistido en PostgreSQL.
- Registro, inicio y cierre de sesión, recuperación y restablecimiento de contraseña.
- Rutas administrativas protegidas y recuperación del destino solicitado al iniciar sesión.
- CRUD de productos y categorías, activación/desactivación y gestión de consultas.
- Productos destacados: selección desde el listado y formulario administrativos, sección en Inicio, filtro de catálogo e identificación en tarjetas y detalle.
- Galerías de una a diez imágenes por producto mediante URLs, con orden e imagen principal administrables.
- Promociones y novedades administrables con borradores. Las ofertas vinculadas a productos se aplican también al catálogo, los filtros y el orden por precio.
- Dashboard en Administración → Resumen: totales de productos, visibilidad, disponibilidad, categorías y consultas por estado, con actualización manual.
- Edición de información institucional y datos personales del administrador.
- Validaciones locales alineadas con los contratos del backend, estados de carga, errores y confirmaciones de eliminación.

La identidad visual es Pixel Forge Componentes; el nombre institucional y los datos publicados se gestionan en Administración → Información del comercio.

En Componentes, **Precio mínimo (ARS)** y **Precio máximo (ARS)** son opcionales. Pulsar **Aplicar precio** para filtrar; se incluyen ambos extremos y se puede completar uno solo. Se admiten importes no negativos con hasta dos decimales y el mínimo no puede superar al máximo. El rango se conserva en la URL al buscar, cambiar otros filtros, ordenar, paginar y recargar. Aplicar un rango vuelve a la primera página; **Limpiar filtros** también elimina los límites de precio.

## Dashboard administrativo

El Resumen muestra métricas reales del estado actual del comercio. La disponibilidad y las categorías incluyen productos activos e inactivos. Las barras muestran cantidad y porcentaje sobre el total de productos o consultas, según corresponda; los porcentajes se redondean a enteros y pueden no sumar exactamente 100 %.

Se carga al entrar y se vuelve a consultar con **Actualizar**. Incluye la fecha de última actualización, estados vacíos y reintento ante errores. Los accesos de gestión siguen disponibles si falla la carga.

Las métricas describen el estado actual, sin historial ni actualización en tiempo real. Las consultas se cuentan con los totales filtrados de la API; los productos se recorren en páginas de hasta 100. Las solicitudes no forman una transacción única: si se modifica el catálogo durante la lectura y se detectan cambios de total o productos repetidos, se pide reintentar.

## Primera demostración

La carga inicial del backend deja datos para recorrer todas las funciones: información del comercio, 20 productos, destacados, dos promociones, una novedad, un borrador y cuatro consultas en distintos estados.

1. Recorrer Inicio (destacados con ofertas y promociones), Componentes, un detalle con su galería, Nosotros y Contacto.
2. Enviar una consulta desde un producto o desde Contacto.
3. Entrar a **Acceso admin** con `admin@pixelforge.com` / `PixelForge2026!`. El Resumen muestra las métricas del catálogo y de las consultas.
4. En Consultas, abrir la consulta nueva, cambiar su estado, guardar un feedback y usar **Responder**.
5. Crear una categoría y un producto, editarlo, destacarlo, desactivarlo y comprobar que desaparece del catálogo público. Activarlo nuevamente.
6. En Promociones y novedades, publicar el borrador o crear una oferta y verla en Inicio y en el catálogo.
7. Modificar Información del comercio y Mi perfil, y cerrar sesión.
8. Registrar otra cuenta con el código `pixel-forge-demo-2026` y probar la recuperación de contraseña.

## Productos destacados

En Administración → Productos se puede destacar o quitar de destacados con un interruptor, o con **Destacar producto** al crear y editar. El filtro administrativo distingue la selección manual y se puede combinar con categoría, búsqueda y visibilidad. El listado muestra también cuándo un producto está destacado por su oferta.

Inicio muestra hasta cuatro productos activos en Destacados, con las ofertas primero y los destacados manuales restantes ordenados por fecha de alta. El filtro **Selección → Solo destacados** incluye ambos en el catálogo y se combina con los demás filtros, orden y paginación. Al retirar una oferta, el producto sigue en Destacados si también tiene una selección manual.

No hay límite de productos destacados ni orden manual. Un producto inactivo conserva su selección, pero queda oculto en todo el sitio público; vuelve a aparecer al activarlo. Quitar el destacado no desactiva el producto. La disponibilidad sigue siendo independiente: un destacado puede estar sin stock o a pedido.

Los productos nuevos quedan sin destacar por defecto. Sin destacados, el inicio muestra un estado vacío y el resto del catálogo sigue disponible. La sección incluye carga, error y reintento.

## Galería de imágenes

En el formulario de producto se pueden agregar de una a diez imágenes, de hasta 2000 caracteres cada una: URLs públicas HTTP/HTTPS o las rutas de las fotos propias del catálogo, que usan los productos iniciales. **Agregar imagen** incorpora una fila; los botones de subir y bajar cambian el orden, y eliminar quita una imagen del formulario. La primera es la principal y se utiliza en tarjetas del catálogo y destacados. Para cambiarla, mover la imagen elegida al primer lugar. Siempre debe quedar al menos una imagen.

Las filas incluyen una vista previa, validaciones por imagen y control de URLs repetidas. Los cambios se guardan al pulsar **Crear producto** o **Guardar producto**. El detalle público permite seleccionar miniaturas con mouse o teclado y muestra la posición actual; un producto con una sola imagen conserva la presentación simple.

El backend devuelve `imageUrls` en orden e `imageUrl` con la imagen principal. La actualización de producto y galería es transaccional y la eliminación del producto borra sus registros de imágenes. No se suben archivos al servidor.

## Promociones y novedades

En Administración → Promociones y novedades se puede crear, editar y eliminar una publicación. Se elige el tipo, se completan el título y el texto y se guarda como **Borrador** o **Publicada**. Inicio muestra las publicaciones visibles desde la más reciente.

Una promoción puede asociarse a un producto con un precio menor al habitual. Las tarjetas, el detalle y el listado de Productos en Administración muestran **Oferta**, el precio habitual tachado y el precio promocional. El rango y el orden usan el precio vigente. Se permite hasta una promoción publicada por producto. Volverla a borrador o eliminarla restablece el precio habitual. Desactivar el producto oculta también su anuncio público hasta que vuelva a estar activo.

## Validaciones

Todos los formularios validan antes de enviar y el backend vuelve a validar los datos de manera independiente. Los precios admiten desde cero hasta 9.999.999.999,99 ARS con hasta dos decimales, sin redondear valores inválidos. La interfaz convierte precio y categoría a números JSON; la API rechaza texto, booleanos y nulos en esos campos.

Imágenes y redes requieren URLs completas HTTP/HTTPS de hasta 2000 caracteres. El correo usa el mismo formato práctico en ambos lados; el servidor elimina espacios exteriores y lo guarda en minúsculas. Los teléfonos admiten al menos cinco dígitos, hasta 50 caracteres y los separadores habituales: espacios, puntos, guiones, paréntesis y `+` al inicio, sin imponer un país.

Las contraseñas nuevas requieren entre 8 y 72 caracteres y no pueden exceder 72 bytes UTF-8, límite de la biblioteca de contraseñas. Con emojis o letras acentuadas, el máximo de caracteres puede ser menor. La confirmación se comprueba en la interfaz; la unicidad de correos, las relaciones y los permisos se garantizan en el servidor y la base de datos.

## Recuperación de contraseña

El sistema no envía correos. Con el backend en desarrollo o pruebas, la pantalla muestra el código generado por la API y permite pasar directamente al formulario de nueva contraseña. El código también se puede pegar manualmente. No se guarda en almacenamiento persistente ni se agrega a la URL desde la pantalla de recuperación. Al restablecer, el backend revoca las sesiones anteriores.

## Sesión y autorización

El JWT se conserva en `sessionStorage` de la pestaña y se valida contra `/profile` al recargar. La interfaz no guarda contraseñas. Un `401` en operaciones autenticadas elimina la sesión local y redirige al acceso. Un error de conexión permite reintentar sin confundirlo con una sesión inválida. El cierre de sesión requiere que el backend confirme su revocación; si está desconectado, se informa el error.

Las rutas privadas del frontend son una ayuda de navegación; la autorización efectiva la realiza la API.

## Imágenes y enlaces

Los veinte productos iniciales incluyen fotografías o fotogramas de los modelos correspondientes, optimizados en WebP y servidos por el backend. En el pie se accede a **Créditos de imágenes**, con la fuente, autoría, licencia y adaptación. La galería conserva esas fotos locales y admite imágenes personalizadas mediante URLs HTTP/HTTPS. Si falla una imagen, se muestra una ilustración de la categoría identificada como tal. Las demás imágenes siguen disponibles.

La tipografía usa fuentes web de Google con alternativas del sistema; si no hay Internet se utilizan las alternativas. Las ilustraciones e íconos se incluyen en el frontend.

## Comandos y verificaciones

| Comando            | Función                                             |
| ------------------ | --------------------------------------------------- |
| `npm run dev`      | Desarrollo local en 5173 y proxy a la API.          |
| `npm run build`    | Comprueba y genera el frontend en `dist/`.          |
| `npm run preview`  | Previsualiza el build localmente en 4173 con proxy. |
| `npm test`         | Pruebas unitarias de validaciones y utilidades.     |
| `npm run test:e2e` | Pruebas de navegador con Chromium y API real.       |

Para las pruebas de navegador, instalar Chromium una vez con `npx playwright install chromium`. Estas pruebas **crean, modifican y eliminan sus propios registros**, por lo que necesitan una API conectada a una base exclusiva de pruebas, con las migraciones aplicadas y **solo el catálogo** cargado: las pruebas cuentan consultas y destacados. Los ejemplos usan la sintaxis de macOS y Linux para las variables de entorno.

Desde `backend/`, con una base vacía `gamer_store_e2e`:

```bash
export DATABASE_URL=postgresql://localhost:5432/gamer_store_e2e
npm run db:migrate && npm run db:seed:catalog
NODE_ENV=test PORT=3001 ADMIN_INVITE_CODE=codigo-e2e npm start
```

Desde este proyecto, en otra terminal (el frontend de las pruebas se inicia automáticamente en 5173):

```bash
API_TARGET=http://127.0.0.1:3001 E2E_ADMIN_INVITE_CODE=codigo-e2e E2E_ALLOW_WRITES=1 npm run test:e2e
```

En Windows, desde el Símbolo del sistema (cmd). El instalador no agrega `createdb` al `PATH`, por eso se usa su ruta completa; pide la contraseña del usuario `postgres`. Si se instaló otra versión, cambiar `17` en la ruta. Desde `backend/`:

```bat
"C:\Program Files\PostgreSQL\17\bin\createdb.exe" -U postgres gamer_store_e2e
set "DATABASE_URL=postgresql://postgres:CONTRASEÑA@localhost:5432/gamer_store_e2e"
npm run db:migrate && npm run db:seed:catalog
set "NODE_ENV=test"
set "PORT=3001"
set "ADMIN_INVITE_CODE=codigo-e2e"
npm start
```

Desde este proyecto, en otra ventana del Símbolo del sistema:

```bat
set "API_TARGET=http://127.0.0.1:3001"
set "E2E_ADMIN_INVITE_CODE=codigo-e2e"
set "E2E_ALLOW_WRITES=1"
npm run test:e2e
```

El detalle de la estructura y la navegación está en [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md). El recorrido manual está en [docs/PRUEBAS_MANUALES.md](docs/PRUEBAS_MANUALES.md).
