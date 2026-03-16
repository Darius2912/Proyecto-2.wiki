<p align="center">
  <img width="200" alt="cenfotec" src="https://github.com/user-attachments/assets/e70366a5-7a08-44e2-82fb-48fdfa64a84a" />
</p>


<p align="center">
Informe de Diseño de Software del Equipo Nexus Software
</p>

<p align="center">
José Darío Chaves López
</p>
<p align="center">
Jean Carlo Retana Valverde
</p>
<p align="center">
Rayner Rodríguez Suárez
</p>
<p align="center">
Melany Valverde Mora
</p>
<p align="center">
Universidad CENFOTEC
</p>
<p align="center">
Proyecto de Ingeniería del Software 2
</p>
<p align="center">
BISOFT-13
</p>
<p align="center">
Isaías Jesús Chavarría Mora
</p>
<p align="center">
Marzo, 2026
</p>
<p align="center">
Cuatrimestre I, 2026
</p>

# Tabla de Contenido

- [Introducción](#introducción)
  - [Propósito](#propósito)
  - [Antecedentes](#antecedentes)
  - [Audiencia](#audiencia)
  - [Visión General](#visión-general)

- [Especificación de Diseño](#especificación-de-diseño)
  - [Diseño Técnico](#diseño-técnico)
    - [Arquitectura de la Aplicación](#arquitectura-de-la-aplicación)
      - [Capa de Presentación](#capa-de-presentación)
      - [Capa de Lógica de Negocio](#capa-de-lógica-de-negocio)
      - [Capa de Datos](#capa-de-datos)
      - [Ventajas de la Arquitectura Utilizada](#ventajas-de-la-arquitectura-utilizada)
      - [Ejemplo Arquitectura](#ejemplo-arquitectura)

    - [Modelo de Base de Datos](#modelo-de-base-de-datos)
      - [Ejemplo Diagrama Base de Datos](#ejemplo-diagrama-base-de-datos)

    - [Modelo de Objetos](#modelo-de-objetos)
      - [Ejemplo de un Modelo de Objetos](#ejemplo-de-un-modelo-de-objetos)

  - [Diseño Gráfico](#diseño-gráfico)
    - [Paleta de Colores](#paleta-de-colores)
    - [Tipografía](#tipografía)
    - [Imágenes y Recursos](#imágenes-y-recursos)

  - [Estructura de la Aplicación](#estructura-de-la-aplicación)
    - [Arquitectura General](#arquitectura-general)
    - [Estructura de Carpetas](#estructura-de-carpetas)
    - [Modularización del Sistema](#modularización-del-sistema)
    - [Diagrama de Arquitectura del Sistema](#diagrama-de-arquitectura-del-sistema)
      - [Diagrama de Componentes](#diagrama-de-componentes)
      - [Diagrama de Capas del Sistema](#diagrama-de-capas-del-sistema)

  - [Convenciones Generales](#convenciones-generales)

- [Mapa de Navegación](#mapa-de-navegación)
  - [Descripción](#descripción)
  - [Mapa de Navegación](#mapa-de-navegación-1)

- [Wireframes](#wireframes)
  - [Wireframe – Página de Inicio de Sesión](#wireframe--página-de-inicio-de-sesión)
  - [Wireframe – Panel Principal (Dashboard)](#wireframe--panel-principal-dashboard)
  - [Wireframe – Lista de Propiedades](#wireframe--lista-de-propiedades)
  - [Wireframe – Registro de Propiedad](#wireframe--registro-de-propiedad)
  - [Wireframe – Registro de Visita Técnica](#wireframe--registro-de-visita-técnica)
  - [Wireframe – Plan de Pago](#wireframe--plan-de-pago)

- [Estándares](#estándares)
  - [Estándares de HTML](#estándares-de-html)
  - [Estándares de CSS](#estándares-de-css)
  - [Estándares de JavaScript](#estándares-de-javascript)
  - [Convenciones de Nombres](#convenciones-de-nombres)
  - [Buenas Prácticas Generales](#buenas-prácticas-generales)
<p align="center">
<h1>Introducción</h1>
</p>
<p align="center">
<h2>Propósito</h2>
</p>
El presente documento tiene como propósito describir de manera detallada el diseño del sistema de gestión del programa de Pago por Servicios Ambientales (PSA). En este informe se presentan los aspectos principales relacionados con la estructura del sistema, los estándares técnicos utilizados, el diseño gráfico de la interfaz, la organización de la aplicación y el flujo de navegación entre las diferentes páginas.
Este documento servirá como guía para el desarrollo, implementación y mantenimiento del sistema, permitiendo que el equipo de trabajo cuente con una referencia clara sobre la arquitectura del software, los componentes del sistema y los lineamientos establecidos para su construcción.

<p align="center">
<h2>Antecedentes</h2>
</p>
El diseño del sistema surge como parte del Proyecto del curso, con el objetivo de aplicar los principios fundamentales de la ingeniería de software y del diseño estructurado en el desarrollo de una aplicación web.
El proyecto plantea la creación de un sistema que permita gestionar la información relacionada con propiedades que participan en el programa de Pago por Servicios Ambientales, incluyendo el registro de fincas, la gestión de visitas técnicas, el almacenamiento de evidencias y el cálculo de planes de pago basados en las características de cada propiedad y el tipo de bosque.
De esta forma, el sistema busca facilitar la organización, control y seguimiento de los procesos asociados al programa de conservación ambiental.

<p align="center">
<h2>Audiencia</h2>
</p>
Este documento está dirigido a las siguientes personas o grupos involucrados en el desarrollo y evaluación del sistema:
Equipo de desarrollo


* Equipo de calidad


* Coordinación del proyecto


* Docentes evaluadores


Cada uno de estos actores podrá utilizar este documento como referencia para comprender el diseño general del sistema y los lineamientos establecidos para su implementación.

<p align="center">
<h2>Visión General</h2>
</p>
El documento se encuentra organizado en diferentes secciones que describen los componentes principales del diseño del sistema. Entre los apartados incluidos se encuentran:

* Especificación de diseño, donde se describe la arquitectura del sistema y los modelos utilizados.


* Diseño gráfico, que define los lineamientos visuales de la aplicación.


* Estructura de la aplicación, donde se detalla la organización del proyecto y sus componentes.


* Mapa de navegación, que representa el flujo de interacción entre las diferentes páginas del sistema.


* Wireframes, que muestran la estructura visual básica de las interfaces principales.


* Estándares técnicos, donde se establecen las convenciones de desarrollo para HTML, CSS y JavaScript.


<p align="center">
<h1>Especificación de Diseño</h1>
</p>

<p align="center">
<h2>Diseño Técnico</h2>
</p>

<p align="center">
<h3>Arquitectura de la aplicación</h3>
</p>
El sistema SistemaPSA se diseñó utilizando una arquitectura de tres capas (Three-Tier Architecture), la cual permite separar las responsabilidades del sistema en diferentes niveles para facilitar el mantenimiento, la escalabilidad y la seguridad.
Las capas que conforman la arquitectura son:

* Capa de Presentación

* Capa de Lógica de Negocio

* Capa de Datos

Esta separación permite que cada componente del sistema tenga responsabilidades claramente definidas y facilita futuras modificaciones o ampliaciones del sistema.

<p align="center">
<h3>Capa de Presentación</h3>
</p>
La capa de presentación es la encargada de la interacción directa con los usuarios del sistema. Esta capa se implementa mediante una interfaz web accesible desde un navegador.
Sus principales responsabilidades son:
  

* Mostrar formularios de registro y autenticación.

* Permitir el registro de propiedades por parte de los usuarios.

* Permitir a los ingenieros registrar visitas técnicas.

* Visualizar reportes y estados de solicitudes.

* Mostrar resultados de cálculos de pagos por servicios ambientales.

Esta capa se implementa utilizando tecnologías web estándar como:

* HTML para la estructura de las páginas.

* CSS para el diseño visual.

* JavaScript para la interacción dinámica con el usuario. 


Las páginas principales del sistema incluyen:


* Inicio de sesión

* Registro de usuario

* Panel principal (dashboard)

* Registro de propiedad

* Gestión de visitas técnicas

* Visualización de pagos

* Reportes administrativos


<p align="center">
<h3>Capa de Lógica de Negocio</h3>
</p>
La capa de lógica de negocio contiene las reglas y procesos que gobiernan el funcionamiento del sistema.  
Esta capa actúa como intermediaria entre la interfaz de usuario y la base de datos, asegurando que todas las operaciones cumplan con las reglas definidas para el sistema.

**Entre sus responsabilidades se encuentran:**

- Validación de credenciales de usuario.
- Gestión de roles y permisos.
- Registro y administración de propiedades.
- Gestión de solicitudes y apelaciones.
- Registro de visitas técnicas por parte de ingenieros.
- Cálculo de pagos por servicios ambientales.
- Generación de auditorías de cambios en el sistema.
- Validación de códigos OTP para autenticación.

**Los principales componentes de esta capa incluyen:**

- **UsuarioService:** gestión de usuarios y autenticación.
- **PropiedadService:** registro y administración de fincas.
- **VisitaTecnicaService:** gestión de evaluaciones técnicas.
- **PagoService:** cálculo de pagos y generación de planes de pago.
- **AuditoriaService:** registro de acciones realizadas en el sistema.

Esta capa asegura que todas las operaciones sigan las reglas de negocio definidas para el programa de pago por servicios ambientales.


<p align="center">
<h3>Capa de Datos</h3>
</p>

La capa de datos es responsable del almacenamiento y recuperación de la información del sistema.  
Esta capa se implementa mediante una base de datos relacional **SQL Server**, donde se almacenan todas las entidades necesarias para el funcionamiento del sistema.

**Las principales tablas del sistema incluyen:**

#### Gestión de Usuarios
- **Usuario**
- **Rol**
- **UsuarioRol**
- **OTP**

#### Ubicación Geográfica
- **Provincia**
- **Canton**
- **Distrito**

#### Gestión de Solicitudes
- **Propiedad**
- **EstadoSolicitud**
- **Apelacion**

#### Evaluación Técnica
- **VisitaTecnica**
- **BitacoraVisita**
- **Evidencia**

#### Gestión Financiera
- **TipoBosque**
- **ParametroFinanciero**
- **PlanPago**
- **DetallePago**
- **CuentaBancaria**

#### Control y Auditoría
- **Auditoria**

La base de datos garantiza la integridad de la información mediante:

- **Claves primarias**
- **Claves foráneas**
- **Restricciones de integridad**
- **Relaciones entre entidades**

---

<p align="center">
<h3>Ventajas de la Arquitectura Utilizada</h3>
</p>


La arquitectura de **tres capas** ofrece múltiples beneficios para el desarrollo del sistema:

**Separación de responsabilidades**  
Cada capa tiene funciones específicas, lo que facilita el mantenimiento del sistema.

**Escalabilidad**  
Permite agregar nuevas funcionalidades sin afectar otras partes del sistema.

**Mantenibilidad**  
Los cambios en la interfaz de usuario no afectan la lógica de negocio ni la base de datos.

**Seguridad**  
La lógica de negocio controla el acceso a los datos y valida las operaciones realizadas por los usuarios.

<p align="center">
<h3>Ejemplo Arquitectura</h3>
</p>

<img width="724" height="362" alt="Captura de pantalla 2026-03-15 215512" src="https://github.com/user-attachments/assets/4bb9306c-45ce-40fb-b54e-37f40ceb622e" />

<p align="center">
<h2>Modelo de Base de Datos</h2>
</p>

#### 1. Módulo de Seguridad y Usuarios

El sistema inicia con el módulo de seguridad, que permite gestionar los usuarios que utilizan la plataforma.

- La tabla **Rol** almacena los diferentes tipos de roles dentro del sistema, por ejemplo: administrador, ingeniero o propietario.
- La tabla **Usuario** almacena la información de las personas que utilizan el sistema, incluyendo su identificación, nombre, apellido, correo, contraseña, teléfono y estado del usuario. También se guarda la fecha de registro.
- Para permitir que un usuario pueda tener uno o varios roles, se utiliza la tabla **UsuarioRol**, que funciona como una tabla intermedia que relaciona los usuarios con sus respectivos roles.
- Además, se utiliza la tabla **OTP**, la cual permite manejar códigos temporales de verificación para procesos de seguridad como autenticación o recuperación de contraseña.

---

#### 2. Módulo de Ubicación Geográfica

El sistema necesita almacenar la ubicación de las propiedades dentro del país, por lo que se modeló una jerarquía geográfica.

- La tabla **Provincia** almacena las provincias.
- La tabla **Canton** se relaciona con **Provincia**, ya que cada cantón pertenece a una provincia.
- La tabla **Distrito** se relaciona con **Canton**, ya que cada distrito pertenece a un cantón.

De esta manera se mantiene una estructura jerárquica que permite ubicar correctamente cada propiedad dentro del territorio.

---

#### 3. Módulo de Gestión de Propiedades

La tabla **Propiedad** es una de las tablas principales del sistema.

Esta tabla almacena la información de las fincas o terrenos que participan en el programa de Pago por Servicios Ambientales.

**Entre los datos que se almacenan están:**

- Usuario propietario de la finca
- Nombre de la finca
- Tamaño en hectáreas
- Tipo de superficie
- Tipo de vegetación
- Uso del suelo
- Presencia de río
- Ubicación geográfica
- Coordenadas de latitud y longitud
- Estado de la solicitud
- Fecha de registro

**Relaciones de la tabla Propiedad:**

- **Usuario** (propietario de la finca)
- **Provincia**
- **Cantón**
- **Distrito**
- **EstadoSolicitud**

---

#### 4. Módulo de Estado de Solicitudes

La tabla **EstadoSolicitud** permite controlar el flujo del proceso de evaluación de una propiedad dentro del sistema.

Cada estado representa una etapa del proceso, por ejemplo:

- Registrado
- En revisión
- Aprobado
- Rechazado

El campo **OrdenFlujo** permite definir el orden en el que se van moviendo las solicitudes dentro del sistema.

---

#### 5. Módulo de Visitas Técnicas

Cuando una propiedad es evaluada, un ingeniero realiza una visita técnica.

La tabla **VisitaTecnica** almacena la información de estas visitas, incluyendo:

- Propiedad evaluada
- Ingeniero responsable
- Fecha de la visita
- Observaciones
- Resultado de la evaluación

Además, cada visita puede tener evidencias asociadas.

---

#### 6. Módulo de Evidencias

Para evitar duplicación de documentos se creó una tabla central llamada **Evidencia**.

Esta tabla almacena:

- Ruta del archivo
- Descripción
- Tipo de evidencia
- Fecha en que se cargó

Las evidencias pueden ser utilizadas tanto por visitas técnicas como por apelaciones, por lo que estas tablas almacenan el **IdEvidencia** como referencia.

Esto permite reutilizar archivos sin duplicar información.

---

#### 7. Módulo de Apelaciones

La tabla **Apelacion** permite que un usuario pueda presentar una apelación sobre el resultado de la evaluación de su propiedad.

Esta tabla almacena:

- Propiedad asociada
- Usuario que realiza la apelación
- Motivo
- Fecha
- Estado de la apelación
- Evidencias asociadas

---

#### 8. Módulo de Bitácora

La tabla **BitacoraVisita** registra cambios o acciones realizadas durante una visita técnica.

Esto permite mantener un historial de modificaciones y seguimiento de actividades realizadas por los ingenieros.

---

#### 9. Módulo Financiero

El sistema incluye varias tablas relacionadas con el cálculo y pago de incentivos.

- La tabla **TipoBosque** define los diferentes tipos de bosque y el porcentaje de pago asociado a cada uno.
- La tabla **ParametroFinanciero** almacena parámetros utilizados para el cálculo de pagos y se relaciona con el tipo de bosque.

La tabla **PlanPago** almacena el cálculo del pago que se realizará a una propiedad, tomando en cuenta:

- Tipo de bosque
- Precio base por hectárea
- Porcentaje de cobertura
- Total calculado

---

#### 10. Desglose de Pagos

Para mantener un historial detallado del cálculo de pagos se creó la tabla **DetallePago**.

Esta tabla almacena el desglose de cada pago, incluyendo:

- Concepto
- Cantidad
- Precio unitario
- Subtotal

Esto permite mantener el detalle del cálculo incluso si en el futuro cambian los parámetros financieros del sistema.

---

#### 11. Cuentas Bancarias

La tabla **CuentaBancaria** almacena la información bancaria asociada a una propiedad, incluyendo el número de cuenta y el banco.

Se relaciona con **Propiedad** y no directamente con **Usuario**, ya que el usuario puede ser obtenido a través de la propiedad.

---

#### 12. Auditoría

Finalmente, la tabla **Auditoria** permite registrar las acciones realizadas dentro del sistema.

Esta tabla guarda:

- Usuario que realizó la acción
- Tabla afectada
- Tipo de acción
- Valor anterior
- Nuevo valor
- Fecha del cambio

Esto permite llevar control y trazabilidad de las modificaciones realizadas en el sistema.

<p align="center">
<h2>Ejemplo diagrama Base de Datos</h2>
</p>

<img width="1311" height="757" alt="Captura de pantalla 2026-03-15 220131" src="https://github.com/user-attachments/assets/f410e02b-d5c1-4225-a5e9-38af244c6625" />



<p align="center">
<h2>Modelo de Objetos</h2>
</p>

El modelo de objetos representa las entidades principales del sistema y las relaciones existentes entre ellas. Este modelo permite describir cómo se estructura la información dentro de la aplicación y cómo interactúan los distintos componentes del dominio del problema.

Las clases del modelo de objetos fueron derivadas a partir del análisis de los requerimientos del sistema y del modelo de base de datos definido para el proyecto. Cada clase representa un concepto importante dentro del sistema de Pago por Servicios Ambientales.

El modelo busca reflejar las entidades del negocio, sus atributos principales y las relaciones que existen entre ellas.

---

### Clases principales del sistema

#### Usuario

La clase **Usuario** representa a las personas que interactúan con el sistema. Un usuario puede registrarse en la plataforma y realizar diferentes acciones dependiendo de su rol.

**Entre sus atributos principales se encuentran:**

- Identificación del usuario  
- Cédula  
- Nombre y apellido  
- Correo electrónico  
- Contraseña  
- Estado de la cuenta  
- Fecha de registro  

Los usuarios pueden tener distintos roles dentro del sistema, como solicitantes, ingenieros forestales o administradores.

**Un usuario puede:**

- Registrar propiedades  
- Realizar apelaciones  
- Registrar visitas técnicas (en el caso de los ingenieros)  
- Generar registros en la auditoría del sistema  

---

#### Rol y UsuarioRol

La clase **Rol** define los distintos tipos de roles que pueden existir dentro del sistema, como por ejemplo administrador, ingeniero o solicitante.

Debido a que un usuario puede tener uno o varios roles, se utiliza la clase **UsuarioRol**, la cual establece la relación entre los usuarios y sus roles correspondientes.

Esta estructura permite manejar el control de acceso del sistema de forma flexible.

---

#### Propiedad

La clase **Propiedad** representa las fincas registradas por los usuarios dentro del sistema para participar en el programa de Pago por Servicios Ambientales.

**Entre los atributos más importantes se encuentran:**

- Nombre de la finca  
- Tamaño en hectáreas  
- Tipo de superficie  
- Tipo de vegetación  
- Uso del suelo  
- Presencia de ríos  
- Coordenadas geográficas  
- Ubicación administrativa (provincia, cantón y distrito)

Cada propiedad pertenece a un usuario y puede pasar por diferentes estados dentro del proceso de evaluación.

---

#### EstadoSolicitud

La clase **EstadoSolicitud** define los distintos estados por los que puede pasar una solicitud de registro de propiedad dentro del sistema.

**Ejemplos de estados:**

- Registrada  
- En revisión  
- Aprobada  
- Rechazada  

Además, cada estado posee un orden dentro del flujo del proceso.

---

#### VisitaTecnica

La clase **VisitaTecnica** representa las inspecciones realizadas por los ingenieros forestales a las propiedades registradas.

Durante una visita técnica se registran:

- Fecha de la visita  
- Observaciones del ingeniero  
- Resultado de la evaluación  

Cada visita técnica está asociada a una propiedad y es realizada por un usuario con rol de ingeniero.

---

#### BitacoraVisita

La clase **BitacoraVisita** permite registrar los cambios o actualizaciones realizadas durante el proceso de evaluación de una visita técnica.

Este registro permite mantener un historial de las modificaciones realizadas, lo que contribuye a la trazabilidad de la información.

---

#### Evidencia

La clase **Evidencia** almacena los documentos o archivos que respaldan la información registrada en el sistema.

**Entre los tipos de evidencia se pueden incluir:**

- Fotografías de la propiedad  
- Documentos técnicos  
- Archivos adjuntos relacionados con apelaciones  

Las evidencias pueden asociarse tanto a visitas técnicas como a apelaciones.

---

#### Apelacion

La clase **Apelacion** permite a los usuarios presentar una solicitud de revisión en caso de desacuerdo con el resultado de una evaluación.

**Una apelación incluye:**

- Motivo de la apelación  
- Fecha de registro  
- Estado de la apelación  
- Evidencia asociada  

---

#### TipoBosque

La clase **TipoBosque** representa las diferentes categorías de bosque que pueden existir en una propiedad.

Cada tipo de bosque posee un porcentaje asociado que influye en el cálculo del pago por servicios ambientales.

---

#### ParametroFinanciero

La clase **ParametroFinanciero** almacena los valores utilizados para realizar el cálculo de los pagos, como el precio base por hectárea.

Estos parámetros pueden ser actualizados con el tiempo y permiten mantener la flexibilidad del sistema ante cambios en las políticas de pago.

---

#### PlanPago

La clase **PlanPago** representa el cálculo final del pago que recibirá una propiedad por participar en el programa.

Este cálculo toma en cuenta:

- Tamaño de la propiedad  
- Precio base por hectárea  
- Tipo de bosque  
- Porcentaje aplicable  

El resultado es el monto total que se asignará al propietario.

---

#### DetallePago

La clase **DetallePago** permite desglosar el cálculo del pago en diferentes conceptos, proporcionando mayor transparencia en la generación del monto final.

---

#### CuentaBancaria

La clase **CuentaBancaria** almacena la información bancaria asociada a una propiedad, permitiendo realizar la transferencia del pago correspondiente al propietario.

---

#### Auditoria

La clase **Auditoria** registra todas las acciones relevantes realizadas dentro del sistema.

**Este registro incluye información como:**

- Usuario que realizó la acción  
- Tabla afectada  
- Tipo de operación realizada  
- Valores anteriores y nuevos  
- Fecha del cambio  

Este mecanismo permite garantizar la trazabilidad y seguridad de la información.

---

### Relaciones principales del modelo de objetos

Las relaciones más importantes dentro del modelo de objetos son:

- Un usuario puede registrar múltiples propiedades.  
- Una propiedad puede tener varias visitas técnicas.  
- Una visita técnica puede tener múltiples registros en la bitácora.  
- Una propiedad puede generar un plan de pago.  
- Un plan de pago puede tener múltiples detalles de pago.  
- Un usuario puede registrar múltiples acciones en la auditoría del sistema.  

Estas relaciones permiten representar adecuadamente el flujo de información dentro del sistema.


<p align="center">
<h2>Ejemplo de un modelo de objetos</h2>
</p>

<img width="878" height="880" alt="Captura de pantalla 2026-03-15 220558" src="https://github.com/user-attachments/assets/e908c714-31da-444a-959c-4c946975d027" />

<p align="center">
<h1>Diseño Gráfico</h1>
</p>

En esta sección se definen los lineamientos visuales del sistema.

<p align="center">
<h2>Paleta de Colores</h2>
</p>

- **Color primario:** #2C5282  
- **Color secundario:** #1A365D  
- **Color de acento:** #EDA71D  
- **Fondo principal:** #F7FAFC  
- **Alertas / Importante:** #E53E3E  

<p align="center">
<h2>Tipografía</h2>
</p>

- **Fuente principal:** Inter  
- **Fuente secundaria:** Merriweather  
- **Tamaño base:** 16px  

**Encabezados:**

- **H1:** 32px  
- **H2:** 24px  
- **H3:** 20px  

<p align="center">
<h2>Imágenes y Recursos</h2>
</p>

- **Formatos permitidos:** .png, .jpg, .svg  
- **Tamaño máximo recomendado:** 500KB  
- **Resolución mínima:** 72dpi  
- **Íconos:** estilo consistente 24x24 (Lucide Icons)

<p align="center">
<h2>Estructura de la Aplicación</h2>
</p>

La arquitectura del Sistema de Pago por Servicios Ambientales (PSA) se diseña siguiendo un enfoque modular y organizado por capas, con el propósito de garantizar mantenibilidad, escalabilidad, seguridad y facilidad de evolución del sistema. Este enfoque permite separar claramente las responsabilidades del sistema, facilitando el desarrollo colaborativo, la reutilización de componentes y la reducción de dependencias innecesarias entre módulos.
El sistema se implementará como una aplicación web que centraliza la gestión del registro de propiedades ambientales, evaluación técnica, determinación de elegibilidad y generación de planes de pago asociados al programa de compensación por servicios ambientales. La plataforma permitirá además el control de usuarios, la auditoría de acciones y la generación de reportes administrativos que apoyen la toma de decisiones dentro del programa.


<p align="center">
<h1>Arquitectura General</h1>
</p>

La arquitectura del sistema se organiza en tres capas principales:

#### 1. Capa de Presentación

Corresponde a la interfaz de usuario que interactúa directamente con los diferentes actores del sistema. Esta capa es responsable de mostrar la información, recibir entradas del usuario y facilitar la navegación dentro de la plataforma.

**Entre sus responsabilidades principales se incluyen:**

- Visualización de formularios para registro de propiedades.
- Consulta del estado de solicitudes.
- Registro de evaluaciones técnicas por parte de ingenieros forestales.
- Administración de parámetros por parte del administrador del sistema.
- Visualización de reportes y planes de pago.

La interfaz será diseñada priorizando la **usabilidad, accesibilidad y claridad visual**, permitiendo además la utilización de **temas claro y oscuro** para mejorar la experiencia de usuario.

---

#### 2. Capa de Lógica de Negocio

Esta capa contiene las reglas de negocio y procesos que gobiernan el funcionamiento del sistema. Aquí se implementan las validaciones, cálculos y flujos operativos relacionados con la gestión del programa de servicios ambientales.

**Entre las principales funcionalidades gestionadas por esta capa se encuentran:**

- Validación de duplicidad de propiedades registradas.
- Gestión del flujo de estados de las propiedades (Registrada, Pendiente de visita, En proceso, Aprobada o Rechazada).
- Determinación de elegibilidad de una propiedad.
- Cálculo automático del monto del pago anual basado en parámetros configurables.
- Generación automática de planes de pago.
- Registro de acciones en bitácora para fines de auditoría.

Esta capa constituye el **núcleo del sistema**, garantizando que todas las operaciones se realicen conforme a las reglas definidas en el modelo del programa de pago por servicios ambientales.

---

#### 3. Capa de Datos

La capa de datos es responsable del almacenamiento, recuperación y administración de la información del sistema mediante una **base de datos relacional**. Esta capa asegura la integridad de los datos y permite la persistencia de toda la información generada durante la operación del sistema.

**Los principales conjuntos de datos almacenados incluyen:**

- Información de usuarios y roles.
- Registro de propiedades ambientales.
- Información geográfica asociada a las propiedades.
- Registro de visitas técnicas y evaluaciones.
- Parámetros financieros del sistema.
- Planes de pago generados.
- Bitácora de auditoría de acciones.

La base de datos garantizará **consistencia y trazabilidad de los datos** mediante mecanismos de validación, restricciones de integridad y control de acceso.


<p align="center">
<h2>Estructura de Carpetas</h2>
</p>

Para facilitar el desarrollo, mantenimiento y escalabilidad del sistema, la estructura del proyecto seguirá una organización basada en módulos funcionales y separación de responsabilidades.

Una estructura general del proyecto puede representarse de la siguiente manera:

<p align="center">
  <img width="604" src="https://github.com/user-attachments/assets/43aa3f8c-c39e-474e-86a4-678e4e85b7e7" />
  <br><br>
  <img width="602" src="https://github.com/user-attachments/assets/7766c7ea-5836-4edb-8157-5dec392e6cbb" />
</p>

Esta organización permite una clara separación entre la interfaz del usuario, la lógica de negocio y el acceso a datos, reduciendo el acoplamiento entre componentes y facilitando futuras ampliaciones del sistema.



<p align="center">
<h2>Modularización del Sistema</h2>
</p>

El sistema se divide en **módulos funcionales claramente definidos**, los cuales responden a los requerimientos identificados en la **Especificación de Requerimientos del Software (ERS)**.

**Los módulos principales son:**

#### Módulo de Gestión de Propiedades
Encargado del **registro, administración y seguimiento de propiedades ambientales** dentro del sistema.

#### Módulo de Evaluación Técnica
Permite a los **ingenieros forestales** registrar visitas técnicas, adjuntar evidencia fotográfica y emitir evaluaciones sobre la **elegibilidad de las propiedades**.

#### Módulo de Seguridad
Gestiona la **autenticación de usuarios**, el **control de acceso basado en roles**, la **validación OTP** y la **administración de cuentas de usuario**.

#### Módulo de Cálculo de Pagos
Implementa el **modelo financiero del sistema**, calculando automáticamente el monto de compensación económica en función del **tamaño de la propiedad**, el **tipo de bosque** y los **parámetros financieros definidos**.

#### Módulo de Reportes
Permite generar **reportes interactivos** sobre propiedades registradas, pagos aprobados y estados de solicitudes, utilizando **filtros dinámicos** que facilitan el análisis administrativo.


<p align="center">
<h2>Diagrama de Arquitectura del Sistema</h2>
</p>

A continuación, se presentan los diagramas arquitectónicos del Sistema de Pago por Servicios Ambientales, los cuales permiten visualizar la organización estructural de la solución propuesta desde diferentes perspectivas. En primer lugar, se expone la arquitectura general del sistema, identificando la interacción entre usuarios, módulos internos y servicios externos. Posteriormente, se presenta el diagrama de componentes, el cual muestra la descomposición funcional de la aplicación en subsistemas especializados. Finalmente, se incluye el diagrama de capas, que evidencia la separación lógica entre presentación, control, negocio, persistencia e integraciones externas. Estos diagramas sirven como apoyo para comprender la estructura técnica del sistema y justificar decisiones de diseño orientadas a la mantenibilidad, seguridad y escalabilidad.

<img width="1408" height="644" alt="Captura de pantalla 2026-03-15 222814" src="https://github.com/user-attachments/assets/f8609220-65f8-4627-a40b-8a8b21329698" />

**Figura 1.** Arquitectura general del Sistema de Pago por Servicios Ambientales.  

**Fuente:** Elaboración propia con base en la Especificación de Requerimientos de Software del proyecto PSA (2026).

La arquitectura del **Sistema de Pago por Servicios Ambientales** se estructura como una **aplicación web centralizada** compuesta por una **capa de presentación**, una **capa de control y servicios de negocio**, y una **capa de persistencia de datos**.

Los usuarios del sistema interactúan mediante una **interfaz web**, desde la cual se ejecutan operaciones asociadas al **registro de propiedades**, **evaluación técnica**, **autenticación**, **cálculo de pagos**, **auditoría** y **generación de reportes**.

Adicionalmente, el sistema depende de **servicios externos** para:

- Geolocalización  
- Envío de correos con códigos **OTP**  
- Almacenamiento de evidencia documental  

Estas integraciones se establecen de acuerdo con los **requerimientos funcionales y dependencias definidas en el ERS**.


<p align="center">
<h2>Diagrama de Componentes</h2>
</p>

**Figura 2**

Diagrama de componentes del Sistema de Pago por Servicios Ambientales

<img width="795" height="822" alt="image" src="https://github.com/user-attachments/assets/43b6660d-e9e1-47c7-85a4-91154e07d6ee" />


**Figura 2.** Diagrama de componentes del Sistema de Pago por Servicios Ambientales.  

**Fuente:** Elaboración propia con base en la Especificación de Requerimientos de Software del proyecto PSA (2026).

El sistema se descompone en **componentes especializados** que responden a las funciones principales identificadas en la **especificación de requerimientos**.

- **Componente de Seguridad:** administra autenticación, validación OTP, recuperación de contraseña y control de roles.  
- **Componente de Gestión de Propiedades:** administra el registro, validación de duplicidad y seguimiento de estados de las propiedades.  
- **Componente de Evaluación Técnica:** permite registrar visitas técnicas, observaciones y evidencias asociadas a las evaluaciones.  
- **Componente de Cálculo y Plan de Pago:** aplica los parámetros financieros configurables para generar automáticamente el pago anual correspondiente a cada propiedad.  
- **Componente de Reportes:** proporciona salidas interactivas con filtros dinámicos que facilitan el análisis de la información.  
- **Componente de Auditoría:** garantiza la trazabilidad de todas las acciones relevantes realizadas dentro del sistema.



<p align="center">
<h2>Diagrama de Capas del Sistema</h2>
</p>

<img width="788" height="748" alt="Captura de pantalla 2026-03-15 223426" src="https://github.com/user-attachments/assets/cdbdb70b-0e42-4049-8dbf-7a348eb4444e" />


**Figura 3.** Diagrama de capas del Sistema de Pago por Servicios Ambientales.  

**Fuente:** Elaboración propia con base en la Especificación de Requerimientos de Software del proyecto PSA (2026).

El sistema se estructura mediante una **arquitectura por capas**, lo que permite **separar responsabilidades** y mejorar la **mantenibilidad del software**.

- **Capa de Presentación:** se encarga de la interacción con los usuarios del sistema mediante **interfaces web** y **formularios interactivos**.
- **Capa de Aplicación:** gestiona la **validación de datos**, los **controladores** y la **administración de sesiones**.
- **Capa de Negocio:** implementa las **reglas principales del sistema**, incluyendo la gestión de propiedades, evaluación técnica, cálculo de pagos y control de seguridad.
- **Capa de Datos:** administra la **persistencia de la información** mediante una **base de datos relacional** que almacena propiedades, planes de pago y registros de auditoría.

Finalmente, el sistema interactúa con **servicios externos**, tales como:

- Envío de correos electrónicos con **códigos OTP**
- Servicios de **mapas para geolocalización**
- **Almacenamiento de evidencia documental**



<p align="center">
<h1>Convenciones Generales</h1>
</p>

- **Separación clara** entre lógica (**JavaScript**), estructura (**HTML**) y presentación (**CSS**).
- **Modularización del código JavaScript** para mejorar la organización y reutilización.
- **Uso de nombres descriptivos y consistentes** en variables, funciones y archivos.

<p align="center">
<h2>Mapa de Navegación</h2>
</p>

<p align="center">
<h3>Descripción</h3>
</p>

Este mapa de navegación representa la estructura jerárquica del sistema PSA, comenzando desde la página principal (Home) y el panel central (Dashboard). Desde el Dashboard, los usuarios acceden a módulos específicos como Pagos, Visitas Técnicas, Propiedades y Dueño Finca, cada uno con subpáginas que permiten realizar acciones como registrar, consultar o editar información. También se incluye el flujo de autenticación mediante la página de Inicio de Sesión y la opción de Recuperar Contraseña. El diagrama indica claramente los accesos diferenciados según el tipo de usuario (Administrador, Ingeniero Forestal, Propietario), asegurando que cada funcionalidad esté disponible únicamente para los perfiles autorizados.

<p align="center">
<h3>Mapa de Navegación</h3>
</p>

<img width="1209" height="502" alt="Captura de pantalla 2026-03-15 224229" src="https://github.com/user-attachments/assets/b2776ba0-c5c0-4670-a075-82612682d1ca" />



<p align="center">
<h1>Wireframes</h1>
</p>

<p align="center">
<h2>Wireframe – Página de Inicio de Sesión</h2>
</p>

Figura 1. Wireframe – Página de Inicio de Sesión

<img width="830" height="762" alt="Captura de pantalla 2026-03-15 224524" src="https://github.com/user-attachments/assets/b3cd6a46-c494-49cb-937d-c22722a99b15" />


**Descripción:**  
Este wireframe representa la **página de inicio de sesión del sistema**. En esta interfaz el usuario ingresa sus **credenciales**, como **correo electrónico** y **contraseña**, para acceder a la aplicación.

También se incluye el **botón de acceso al sistema** y la opción de **recuperación de contraseña**.



<p align="center">
<h2>Wireframe – Panel Principal (Dashboard)</h2>
</p>

Figura 2. Wireframe – Panel Principal

<img width="828" height="239" alt="Captura de pantalla 2026-03-15 224638" src="https://github.com/user-attachments/assets/9f4f28bf-caa0-4400-95f2-06bb341d97bd" />


**Descripción:**  
Este wireframe muestra la **página principal del sistema** después de que el usuario inicia sesión. El panel presenta un **resumen de información relevante**, como:

- Propiedades registradas  
- Visitas técnicas realizadas  
- Planes de pago asociados al programa


<p align="center">
<h2>Wireframe – Lista de Propiedades</h2>
</p>

Figura 3. Wireframe – Lista de Propiedades

<img width="887" height="395" alt="Captura de pantalla 2026-03-15 224836" src="https://github.com/user-attachments/assets/904402d1-840a-4442-a8b2-e0e8db6984f1" />


**Descripción:**  
Este wireframe presenta la **interfaz para visualizar las propiedades registradas en el sistema**. La información se muestra en **formato de tabla**, permitiendo consultar datos como:

- **Nombre de la finca**
- **Tamaño**
- **Estado de la solicitud**


<p align="center">
<h2>Wireframe – Registro de Propiedad</h2>
</p>

Figura 4. Wireframe – Registro de Propiedad

<img width="914" height="616" alt="image" src="https://github.com/user-attachments/assets/67e19e33-2b0a-435a-b0d1-b2ee4a54c793" />


**Descripción:**  
Este wireframe corresponde al **formulario de registro de propiedades**. En esta página el usuario puede ingresar la **información general de la finca**, incluyendo:

- **Nombre**
- **Tamaño en hectáreas**
- **Tipo de vegetación**
- **Uso del suelo**
- **Ubicación geográfica**


<p align="center">
<h2>Wireframe – Registro de Visita Técnica</h2>
</p>

Figura 5. Wireframe – Registro de Visita Técnica

<img width="912" height="839" alt="image" src="https://github.com/user-attachments/assets/f43a77d2-6b2c-4b6e-a21d-d1c72207ff10" />


**Descripción:**  
Este wireframe muestra el **formulario para registrar visitas técnicas** realizadas a una propiedad. Incluye campos para:

- **Seleccionar la propiedad**
- **Ingresar la fecha de la visita**
- **Agregar observaciones**
- **Registrar el resultado de la inspección**


<p align="center">
<h2>Wireframe – Plan de Pago</h2>
</p>

Figura 6. Wireframe – Plan de Pago

<img width="1073" height="801" alt="image" src="https://github.com/user-attachments/assets/e2f1ca14-4147-4619-a1bc-16e27d167629" />


**Descripción:**  
Este wireframe representa la **página donde se gestionan los planes de pago del sistema**. Permite **calcular el monto correspondiente** según:

- **Tipo de bosque**
- **Tamaño de la propiedad**
- **Parámetros financieros establecidos**




<p align="center">
<h1>Estándares</h1>
</p>

Con el objetivo de garantizar consistencia, calidad del código y facilidad de mantenimiento del sistema, se establecen una serie de estándares de desarrollo que deberán ser aplicados durante todo el proceso de implementación del software.


Estos estándares definen convenciones de nomenclatura, organización de archivos, estructura de código y buenas prácticas de programación para los diferentes componentes del sistema.

<p align="center">
<h2>Estándares de HTML</h2>
</p>


El código **HTML** utilizado para la construcción de la interfaz de usuario debe cumplir con los siguientes lineamientos:

- **Utilizar HTML5** como estándar de marcado.
- Mantener una **estructura semántica adecuada** mediante el uso de etiquetas como `header`, `nav`, `section`, `article` y `footer`.
- **Evitar el uso de estilos en línea** (*inline styles*).
- Mantener una **indentación consistente** para facilitar la lectura del código.
- Utilizar **identificadores (`id`) y clases (`class`) con nombres descriptivos**.
- Todas las páginas deben declararse con `<!DOCTYPE html>`.

Asimismo, las páginas deben estructurarse de forma clara, **separando la presentación visual del contenido** mediante **hojas de estilo externas**.


<p align="center">
<h2>Estándares de CSS</h2>
</p>

### Estándares de CSS

Las hojas de estilo deben seguir una **organización estructurada** que permita la **reutilización de componentes** y la **fácil modificación del diseño**.

**Se establecen los siguientes lineamientos:**

- Utilizar **archivos CSS separados** para estilos globales y estilos específicos de componentes.
- Mantener una **convención de nombres basada en kebab-case**.

**Ejemplo:**

<img width="660" height="91" alt="image" src="https://github.com/user-attachments/assets/7241b3d7-76f2-4591-9c23-814b834c4376" />



- Evitar la **duplicación de reglas de estilo**.
- Agrupar **estilos relacionados por componente o módulo**.
- Priorizar el uso de **clases sobre identificadores (`id`)** para aplicar estilos.
- El diseño deberá ser **adaptable a diferentes resoluciones de pantalla**, permitiendo una **experiencia de usuario consistente en distintos dispositivos**.




<p align="center">
<h2>Estándares de JavaScript</h2>
</p>


### Estándares de JavaScript

El código **JavaScript** debe seguir **buenas prácticas de programación** que faciliten la **mantenibilidad** y **legibilidad del sistema**.

**Entre las principales convenciones se incluyen:**

- Uso de **camelCase** para nombres de **variables y funciones**.

**Ejemplo:**

<img width="744" height="110" alt="Captura de pantalla 2026-03-15 230332" src="https://github.com/user-attachments/assets/d9fde53f-41de-460f-a82b-2231f3124edf" />


- Utilizar **nombres descriptivos** que reflejen claramente la **funcionalidad implementada**.
- Separar la **lógica del sistema** en **archivos JavaScript independientes** según su funcionalidad.
- Evitar **funciones excesivamente largas** o con **múltiples responsabilidades**.
- Implementar un **manejo adecuado de errores y validaciones**.
- Utilizar **programación modular** para **reducir dependencias entre componentes**.


<p align="center">
<h2>Convenciones de Nombres</h2>
</p>


Para mantener **consistencia en todo el proyecto**, se establecen las siguientes convenciones:

#### Archivos

- Usar **minúsculas**.
- Utilizar **palabras separadas por guiones** (*kebab-case*).

**Ejemplo:**

<img width="746" height="102" alt="image" src="https://github.com/user-attachments/assets/07a198c9-1d4d-40ca-a7aa-5a31bee4e5d4" />


<p align="center">
<h3>Variables</h3>
</p>

<img width="748" height="127" alt="image" src="https://github.com/user-attachments/assets/7852c94d-5312-46c7-b9bd-d7e41c9761dc" />



<p align="center">
<h3>Funciones</h3>
</p>


<img width="744" height="127" alt="image" src="https://github.com/user-attachments/assets/96c63e1f-1571-40d8-acfd-7f283b2f1e96" />


<p align="center">
<h3>Clases</h3>
</p>

Las clases utilizarán **PascalCase**.

**Ejemplo:**


<img width="747" height="124" alt="image" src="https://github.com/user-attachments/assets/19ffaa76-34d0-464e-bee5-906eccb12b63" />



<p align="center">
<h2>Buenas Prácticas Generales</h2>
</p>

Durante el desarrollo del sistema se deberán aplicar las siguientes **buenas prácticas**:

- Mantener **comentarios claros en el código** cuando se implementen **reglas de negocio complejas**.
- Evitar **duplicación de lógica** dentro del sistema.
- Utilizar **validaciones tanto en el lado del cliente como en el servidor**.
- Registrar **todas las acciones críticas** dentro del **módulo de auditoría del sistema**.
- Diseñar el código pensando en **escalabilidad** y **futuras ampliaciones del sistema**.

La aplicación de estos estándares permitirá **mantener un desarrollo ordenado**, facilitar el **trabajo colaborativo del equipo** y mejorar la **calidad general del software desarrollado**.


