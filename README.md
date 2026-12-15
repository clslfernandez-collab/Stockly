# Stockly

Integrantes: 
- Acuña Melany 
- Galarza Yuliana 
- Espinoza Olivo Pamela
- Morante Ashley
- Parrales Allison

# Stockly
## Sistema Inteligente de Gestión y Control de Inventarios

### 1. Descripción del proyecto

Stockly es una plataforma web desarrollada con Python y Django, que permite a pequeños y medianos negocios gestionar y controlar sus inventarios de manera organizada y eficiente.

El sistema permite administrar productos, controlar existencias, registrar ventas, gestionar proveedores y consultar movimientos de inventario. Además, facilita la identificación de productos agotados, existencias bajas y necesidades de reposición.

### 2. Problemática que resuelve

Muchos pequeños negocios realizan el control de sus inventarios manualmente o mediante hojas de cálculo, lo que puede ocasionar errores, pérdidas económicas y dificultades para administrar sus productos.

Entre los principales problemas se encuentran:

- Falta de control sobre las cantidades disponibles.
- Desconocimiento de los productos agotados.
- Dificultades para registrar ventas y movimientos.
- Pérdida de información sobre los productos.
- Falta de control sobre los productos próximos a caducar.
- Problemas para identificar cuándo realizar nuevas compras.

Stockly busca solucionar estas dificultades mediante una plataforma centralizada que permita gestionar los inventarios y mejorar la toma de decisiones de los negocios.

### 3. Características claves del sitio

- **Dashboard:** visualización de estadísticas generales del negocio.
- **Gestión de productos:** registro, consulta, edición y desactivación de productos.
- **Control de inventario:** seguimiento de existencias y cantidades disponibles.
- **Categorías:** organización y clasificación de productos.
- **Movimientos:** registro de entradas, salidas y ajustes de inventario.
- **Proveedores:** administración de información de proveedores.
- **Ventas:** registro de ventas y actualización automática de existencias.
- **Alertas:** notificaciones de productos con stock bajo, agotados o próximos a caducar.
- **Reportes:** consulta de información y estadísticas del inventario.
- **Usuarios:** administración de cuentas y roles de acceso.

### 4. Diagrama de arquitectura cliente-servidor

Stockly utiliza una arquitectura cliente-servidor. El navegador permite al usuario interactuar con la plataforma y enviar solicitudes al servidor Django, que procesa la información y se comunica con la base de datos.

#### Diagrama

```mermaid
flowchart TD
    A["NAVEGADOR WEB<br/>Cliente"] <-->|"Peticiones y respuestas HTTP"| B["DJANGO<br/>Servidor"]
    B <-->|"Consultas y operaciones"| C[("BASE DE DATOS<br/>SQLite")]
    B --> D["HTML y CSS"]
    D --> A
```

**Componentes:**

- **Navegador:** permite visualizar e interactuar con la aplicación web.
- **Django:** procesa las solicitudes, ejecuta la lógica del sistema y gestiona los datos.
- **Base de datos:** almacena la información de usuarios, productos, proveedores, ventas y movimientos.
- **HTML y CSS:** permiten estructurar y diseñar la interfaz de usuario.

### 5. Diagrama del patrón MVT (Model-View-Template)

Django utiliza el patrón MVT para organizar el funcionamiento de la aplicación, separando los datos, la lógica del sistema y la presentación visual.

#### Diagrama MVT

```mermaid
flowchart TD
    A["Usuario realiza una petición"] --> B["URL Dispatcher"]
    B --> C["VIEW<br/>Procesa la solicitud"]
    C --> D["MODEL<br/>Gestiona los datos"]
    D <--> E[("Base de datos")]
    D --> C
    C --> F["TEMPLATE<br/>Genera la página HTML"]
    F --> G["Respuesta HTTP"]
    G --> H["Navegador del usuario"]
```

**Componentes del patrón MVT:**

**Model (Modelo):**

Se encarga de definir y gestionar los datos de la aplicación. En Stockly representa los productos, usuarios, proveedores, ventas y movimientos de inventario.

**View (Vista):**

Se encarga de recibir las solicitudes del usuario, ejecutar la lógica del sistema, consultar o modificar los datos y enviar la información correspondiente a las plantillas.

**Template (Plantilla):**

Se encarga de presentar la información mediante páginas HTML, utilizando CSS para dar estilo y diseño a la interfaz.

#### Flujo de una petición

1. El usuario realiza una acción desde el navegador.
2. Django recibe la petición HTTP.
3. El sistema de URLs identifica la ruta correspondiente.
4. La View procesa la solicitud.
5. La View consulta o modifica los datos mediante el Model.
6. El Model interactúa con la base de datos.
7. La View envía la información al Template.
8. El Template genera el contenido HTML.
9. Django devuelve la respuesta al navegador.
10. El usuario visualiza el resultado de la operación.
