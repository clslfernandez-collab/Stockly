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

Stockly es una plataforma web desarrollada con Python y Django, diseñada para ayudar a pequeños y medianos negocios a gestionar y controlar sus inventarios de manera eficiente.

El sistema permite administrar productos, categorías, proveedores, ventas y movimientos de inventario desde una sola plataforma.

Además, incorpora alertas automáticas y herramientas de análisis que facilitan la toma de decisiones comerciales, permitiendo identificar productos agotados, existencias bajas, próximos vencimientos y necesidades de reposición.

### 2. Problemática que resuelve

Muchos pequeños y medianos negocios administran sus inventarios de forma manual o mediante hojas de cálculo, lo que puede ocasionar:

- Pérdida de información sobre los productos.
- Errores en el control de existencias.
- Desconocimiento de los productos agotados.
- Dificultades para identificar productos con baja rotación.
- Problemas en el seguimiento de ventas y compras.
- Pérdidas económicas por productos vencidos.
- Falta de información para tomar decisiones comerciales.

Stockly busca solucionar estas dificultades mediante un sistema centralizado que automatiza el control del inventario y proporciona información actualizada para mejorar la administración del negocio.

### 3. Características principales del sitio

El sistema contará con las siguientes funcionalidades:

- **Dashboard:** panel principal con estadísticas e indicadores del negocio.
- **Gestión de productos:** registro, consulta, edición y desactivación de productos.
- **Control de inventario:** seguimiento de existencias, cantidades disponibles y niveles mínimos.
- **Gestión de categorías:** organización y clasificación de productos.
- **Movimientos:** registro de entradas, salidas, ajustes y devoluciones.
- **Proveedores:** administración de información y relaciones comerciales con proveedores.
- **Ventas:** registro de ventas, cálculo de totales y actualización automática del inventario.
- **Alertas inteligentes:** notificaciones de stock bajo, productos agotados y próximos a caducar.
- **Reportes:** generación de estadísticas y análisis de inventario y ventas.
- **Exportaciones:** descarga de reportes en formatos Excel y PDF.
- **Usuarios y roles:** administración de usuarios mediante permisos diferenciados.
- **Configuración:** personalización de los datos y preferencias de cada negocio.
- **Seguridad:** autenticación, autorización y separación de información entre negocios.

### 4. Arquitectura cliente-servidor

Stockly utiliza una arquitectura cliente-servidor en la que el navegador realiza peticiones al servidor Django, que procesa la información y se comunica con la base de datos.

#### Diagrama de arquitectura

```mermaid
flowchart TD
    A["CLIENTE<br/>Navegador web"] <-->|"Peticiones y respuestas HTTP/HTTPS"| B["SERVIDOR<br/>Django"]
    B <-->|"Consultas y operaciones mediante Django ORM"| C[("BASE DE DATOS<br/>SQLite")]
    B --> D["HTML + CSS + JavaScript"]
    D --> A
```

#### Descripción de los componentes

**Cliente (Navegador):**

- Presenta la interfaz gráfica al usuario.
- Permite interactuar con formularios, botones y tablas.
- Envía solicitudes al servidor mediante HTTP/HTTPS.
- Visualiza la información recibida.

**Servidor (Django):**

- Recibe y procesa las solicitudes.
- Ejecuta la lógica del sistema.
- Valida los datos ingresados.
- Controla la autenticación y los permisos.
- Gestiona las operaciones mediante Django ORM.
- Devuelve las respuestas correspondientes al navegador.

**Base de datos (SQLite):**

- Almacena usuarios y negocios.
- Guarda productos y categorías.
- Registra proveedores y movimientos.
- Almacena ventas, alertas y configuraciones.
- Proporciona la información solicitada por Django.

### 5. Arquitectura MVT (Model-View-Template)

Django utiliza el patrón arquitectónico MVT (Model-View-Template), que permite organizar el código y separar la gestión de datos, la lógica de negocio y la presentación visual.

#### Diagrama del patrón MVT

```mermaid
flowchart TD
    A["Usuario realiza una petición"] --> B["URL Dispatcher"]
    B --> C["VIEW<br/>Procesa la solicitud"]
    C --> D["MODEL<br/>Gestiona los datos"]
    D <--> E[("Base de datos")]
    D --> C
    C --> F["TEMPLATE<br/>Genera la interfaz HTML"]
    F --> G["Respuesta HTTP"]
    G --> H["Navegador del usuario"]
```

#### Componentes del patrón MVT

**1. Model (Modelo)**

Es la capa encargada de definir la estructura de los datos y las relaciones entre las entidades del sistema.

En Stockly, los modelos representan:

- Negocios.
- Usuarios.
- Productos.
- Categorías.
- Proveedores.
- Movimientos.
- Ventas.
- Detalles de ventas.
- Alertas.
- Configuraciones.

Los modelos utilizan Django ORM para interactuar con la base de datos.

**2. View (Vista)**

Es la capa encargada de procesar las solicitudes realizadas por los usuarios.

Sus responsabilidades incluyen:

- Recibir las peticiones.
- Validar los datos.
- Ejecutar la lógica del negocio.
- Consultar o modificar los modelos.
- Aplicar los permisos correspondientes.
- Enviar información a las plantillas.

**3. Template (Plantilla)**

Es la capa responsable de presentar la información al usuario mediante archivos HTML.

En Stockly permite mostrar:

- Dashboard.
- Tablas de productos.
- Formularios.
- Paneles de administración.
- Gráficas estadísticas.
- Alertas y reportes.

Se utiliza el sistema de plantillas de Django junto con HTML5, CSS3, Bootstrap y JavaScript.

### 6. Flujo de una petición en Stockly

Cuando un usuario realiza una operación dentro del sistema, se ejecuta el siguiente proceso:

1. El usuario interactúa con la plataforma desde su navegador.
2. El navegador envía una petición HTTP al servidor Django.
3. El sistema de URLs identifica la ruta correspondiente.
4. La View recibe la solicitud y ejecuta la lógica necesaria.
5. La View consulta o modifica los datos mediante los Models.
6. Django ORM realiza las operaciones correspondientes en la base de datos.
7. La información obtenida se envía al Template.
8. El Template genera el contenido HTML.
9. Django devuelve una respuesta HTTP al navegador.
10. El usuario visualiza el resultado de la operación.

### 7. Tecnologías utilizadas

- **Python:** lenguaje de programación principal.
- **Django:** framework para el desarrollo backend.
- **SQLite:** sistema gestor de base de datos durante el desarrollo.
- **HTML5:** estructura de las páginas.
- **CSS3:** diseño y estilos visuales.
- **JavaScript:** interactividad del sistema.
- **Bootstrap 5:** diseño responsive.
- **Chart.js:** visualización de estadísticas.
- **Pillow:** procesamiento de imágenes.
- **OpenPyXL:** generación de archivos Excel.
- **ReportLab:** generación de reportes PDF.

### 8. Objetivo del proyecto

Desarrollar una plataforma web funcional, segura y escalable que permita a pequeños y medianos negocios optimizar la gestión de sus inventarios, reducir errores operativos, prevenir pérdidas económicas y mejorar la toma de decisiones mediante información organizada y actualizada.

---

**Stockly — Controla tu inventario. Anticípate a los problemas. Haz crecer tu negocio.**

