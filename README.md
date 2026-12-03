# Brasa & Bollo

Aplicación web para la gestión de pedidos de un restaurante de
hamburguesas al carbón. El proyecto integra un sitio público para
clientes y un panel interno para el personal.

## Características

### Sitio público

-   Presentación del restaurante y carrusel de especialidades.
-   Menú organizado por categorías.
-   Carrito de compras para preparar pedidos.
-   Captura del nombre del cliente o número de mesa.
-   Selección de método de pago: efectivo, tarjeta o transferencia.
-   Envío de pedidos al sistema interno.

### Panel de personal

-   Acceso diferenciado para administración/caja y cocina.
-   Punto de venta para registrar órdenes.
-   Monitor de pedidos y seguimiento de entregas.
-   Administración del catálogo: agregar, editar y eliminar productos.
-   Reportes de ventas por periodo.
-   Generación e impresión de tickets para cliente y cocina.

### Cocina

-   Tablero de órdenes por estado.
-   Flujo de preparación: **Recibida → En Parrilla → Lista**.
-   Visualización de folio, hora, cliente, productos y notas especiales.

## Tecnologías

-   **HTML5** para la estructura.
-   **JavaScript (ES Modules)** para la lógica de la aplicación.
-   **Tailwind CSS** mediante CDN para los estilos.
-   **Lucide** para los iconos.
-   **Google Fonts**: Inter y Fraunces.
-   **Firebase 13.4.0 / Cloud Firestore** para la persistencia y
    sincronización de datos.

## Estructura del proyecto

``` text
brasa-y-bollo/
├── index.html      # Interfaz y lógica principal de la aplicación
└── README.md       # Documentación del proyecto
```

El código de la interfaz y la lógica se encuentran actualmente
concentrados en `index.html`.

## Requisitos

-   Navegador moderno con soporte para JavaScript ES Modules.
-   Conexión a Internet para cargar las dependencias CDN y conectar con
    Firebase.
-   Proyecto de Firebase con Cloud Firestore configurado y reglas de
    acceso adecuadas.

## Ejecución local

Al utilizar módulos de JavaScript, es recomendable servir el proyecto
mediante un servidor local en lugar de abrir el archivo directamente.

1.  Clona el repositorio:

    ``` bash
    git clone https://github.com/USUARIO/REPOSITORIO.git
    ```

2.  Entra en la carpeta:

    ``` bash
    cd REPOSITORIO
    ```

3.  Inicia un servidor local. Por ejemplo, con la extensión **Live
    Server** de Visual Studio Code, abre `index.html` y selecciona
    **Open with Live Server**.

4.  Abre en el navegador la dirección local que indique el servidor.

## Configuración de Firebase

La aplicación inicializa Firebase directamente desde `index.html` y
utiliza Cloud Firestore. Antes de desplegar:

1.  Crea o selecciona un proyecto en Firebase.
2.  Habilita Cloud Firestore.
3.  Revisa la configuración del proyecto utilizada por la aplicación.
4.  Configura reglas de seguridad para permitir únicamente las
    operaciones autorizadas.
5.  Evita incluir credenciales privadas o secretos en el repositorio.

La configuración de Firebase incluida en el cliente identifica el
proyecto, pero **no sustituye las reglas de seguridad** de Firestore.

## Acceso de personal

El código contiene credenciales de demostración para los accesos de
personal y botones para autocompletarlas. No deben utilizarse como
mecanismo de autenticación en producción: las credenciales están
escritas en el código del navegador y pueden ser consultadas por
cualquier visitante.

Para un despliegue real, implementa Firebase Authentication o un
mecanismo de autenticación seguro y aplica autorización mediante reglas
de Firestore.

## Despliegue

Puede publicarse como sitio estático en un servicio compatible, por
ejemplo **GitHub Pages**, siempre que la configuración de Firebase y sus
reglas permitan el uso previsto.

Pasos generales:

1.  Sube `index.html` y `README.md` a un repositorio de GitHub.
2.  En el repositorio, abre **Settings → Pages**.
3.  Selecciona la rama y la carpeta desde donde se publicará el sitio.
4.  Guarda los cambios y espera a que GitHub Pages genere la URL.
5.  Comprueba el sitio publicado y la conexión con Firestore.

## Notas importantes

-   La aplicación depende de servicios externos (CDN, Google Fonts y
    Firebase); requiere conexión a Internet.
-   Los datos operativos se gestionan mediante Cloud Firestore.
-   Antes de usar el sistema con pedidos reales, revisa las reglas de
    Firestore, la autenticación, la validación de datos y los permisos
    por rol.
-   Verifica que la información comercial mostrada (dirección, horarios,
    productos y precios) sea la correcta antes de publicar.

## Estado del proyecto

Documentación basada en la implementación actual de `index.html`. No se
describe una API propia ni un backend independiente, ya que no forman
parte de los archivos revisados.

## Licencia

Agrega aquí la licencia que corresponda al proyecto antes de
distribuirlo públicamente.
