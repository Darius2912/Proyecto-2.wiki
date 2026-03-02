 
 
### **Especificaciones de Requerimientos de Software**

José Dario Chaves López
Jean Carlo Retana Valverde
Rayner Rodríguez Suárez
Melany Valverde Mora

Universidad CENFOTEC
Proyecto de Ingeniería del Software 2
BISOFT-13
Isaias Jesús Chavarría Mora
Dennis Alberto Cordoba López
Jessica Cerdas Álvarez

Febrero, 2026
Cuatrimestre I, 2026 


**Especificación de Requerimientos del Software**
**I.Introducción**
La presente Especificación de Requerimientos de Software (ERS) tiene como finalidad describir de manera detallada, estructurada y formal las características, funcionalidades y restricciones del Sistema de Pago por Servicios Ambientales (PSA). Este documento constituye la base oficial para el diseño, desarrollo, validación e implementación del sistema, garantizando que todas las partes involucradas tengan una comprensión clara y precisa del alcance del proyecto.

Mediante la implementación de una plataforma tecnológica centralizada, se busca automatizar el registro de propiedades, la evaluación técnica, la determinación de elegibilidad, la generación de planes de pago y la administración de parámetros financieros. Además, el sistema permitirá mantener un control estructurado de estados, auditoría de cambios y generación de información relevante para la toma de decisiones.

Este documento se encuentra organizado en secciones que describen el propósito del sistema, las definiciones necesarias para su correcta interpretación y los requerimientos funcionales del módulo principal. Cada requerimiento ha sido redactado siguiendo criterios de claridad, precisión y verificabilidad, con el objetivo de evitar indeterminación y facilitar su posterior validación durante las etapas de desarrollo y pruebas.

**II. Propósito**
El propósito del Sistema de Pago por Servicios Ambientales es proporcionar una solución informática que permita gestionar de manera integral el proceso de registro, evaluación y compensación económica de propiedades que contribuyen a la conservación y protección de recursos naturales.

El sistema permitirá centralizar la información relacionada con las propiedades, almacenar datos técnicos relevantes, administrar parámetros financieros configurables y ejecutar automáticamente el cálculo de pagos anuales conforme a reglas previamente establecidas. Asimismo, facilitará el seguimiento del estado de cada propiedad dentro del flujo operativo definido.

Con la implementación de esta solución se pretende mejorar la eficiencia administrativa, reducir errores derivados de procesos manuales, garantizar transparencia en los cálculos financieros y asegurar la trazabilidad de todas las operaciones realizadas dentro de la plataforma.


**III.Ámbito del sistema**

     	**i. 	Descripción de la industria y del cliente.**
      	El sistema se desarrolla dentro de la industria de gestión de servicios ambientales, específicamente en el área de programas de incentivos económicos por la conservación y protección de recursos naturales. Este sector tiene como objetivo promover la conservación de ecosistemas mediante compensaciones económicas a propietarios de fincas que mantienen o mejoran condiciones ambientales como cobertura forestal, protección de fuentes de agua y uso sostenible del suelo.

El cliente corresponde a una organización encargada de administrar y gestionar el programa de pago por servicios ambientales, la cual coordina la participación de propietarios de fincas, ingenieros forestales y personal administrativo. Esta organización es responsable de registrar propiedades, evaluar su elegibilidad mediante inspecciones técnicas, calcular los montos correspondientes según criterios técnicos y financieros, y administrar los pagos de forma controlada y auditable.

Actualmente, la gestión de estos procesos presenta limitaciones debido al manejo manual o parcialmente automatizado de la información, lo que genera riesgos de errores, falta de trazabilidad, dificultad en el seguimiento de solicitudes, y retrasos en la evaluación técnica y generación de pagos. Asimismo, la falta de un sistema centralizado dificulta la administración de parámetros financieros, el control de usuarios y la generación de reportes confiables para la toma de decisiones.
                                           	 
    	**ii. 	Problema a resolver**
El problema principal consiste en la ausencia de una plataforma centralizada que permita gestionar de manera eficiente, segura y controlada el proceso completo de registro, evaluación, aprobación y pago de servicios ambientales a propietarios de fincas.
Actualmente, los procesos relacionados con el registro de propiedades, asignación de ingenieros forestales, realización de visitas técnicas, evaluación de elegibilidad y cálculo de pagos se realizan de forma manual o mediante herramientas dispersas, lo que genera:
Falta de trazabilidad en las acciones realizadas por los diferentes actores.


Riesgo de inconsistencias en la información registrada.


Dificultad en el seguimiento del estado de las solicitudes.


Limitaciones en el control de los parámetros financieros utilizados para el cálculo de pagos.


Falta de mecanismos eficientes para la generación de reportes.


Riesgos en la seguridad y control de acceso de los usuarios.


El proceso que se requiere automatizar incluye:
Registro y gestión de usuarios con roles específicos.


Registro y administración de propiedades ambientales.


Asignación y gestión de visitas técnicas por parte de ingenieros forestales.


Evaluación técnica de las propiedades y determinación de elegibilidad.


Cálculo automático del pago basado en parámetros configurables.


Generación y registro de planes de pago.


Administración de parámetros financieros.


Registro de auditoría y trazabilidad de todas las acciones.


Generación de reportes interactivos para el análisis y control administrativo.


**iii. 	Objetivos primarios**
1. Optimizar el proceso de gestión del Programa de Pago por Servicios Ambientales, digitalizando el registro, evaluación y aprobación de propiedades.


2. Garantizar la correcta administración del modelo financiero, asegurando que el cálculo de los pagos se realice de manera automática, parametrizada y transparente.


3. Establecer un control integral de trazabilidad, permitiendo registrar y auditar todas las acciones relevantes realizadas por los usuarios dentro del sistema.


4. Estandarizar el flujo de estados de las propiedades, asegurando un proceso ordenado, cronológico y controlado desde el registro hasta la aprobación o rechazo.


5. Fortalecer la seguridad y control de acceso, mediante validación de usuarios, gestión de roles y restricciones de conflicto de interés.


 **iv. 	Objetivos secundarios**

1. Permitir la configuración dinámica de parámetros financieros, tales como precio base por hectárea, porcentajes por tipo de bosque y topes máximos.


2. Implementar un módulo de seguridad robusto, que incluya autenticación mediante OTP, recuperación de contraseña y control de duplicidad de información.


3. Facilitar la gestión administrativa de usuarios y roles, garantizando cumplimiento de restricciones operativas.


4. Incorporar un módulo de reportes interactivos, con filtros por período, ubicación geográfica y solicitante, que apoyen la toma de decisiones.


5. Brindar una experiencia de usuario accesible mediante tema claro/oscuro e indicadores visuales complementados con iconografía.


6. Permitir la generación automática de planes de pago anuales con desglose detallado del cálculo aplicado.


**v.  	Restricciones o limitaciones del sistema.**

**Restricciones Técnicas**

* No se realizará integración con sistemas nacionales reales.

* No se implementará validación bancaria contra entidades financieras externas.

* No se incorporará inteligencia artificial para análisis técnico de planos o propiedades.

* No se desarrollará jerarquía organizacional tipo manager para ingenieros forestales.


**Restricciones Funcionales**

* Un usuario con propiedades activas no podrá asumir roles de administrador ni ingeniero.

* No se permitirán reportes estáticos sin filtros interactivos.

* No se permitirá la duplicidad de correo electrónico ni número de cédula.

* No se permitirá la duplicidad de registro de fincas.


**Restricciones Operativas**

* La validación OTP tendrá una vigencia máxima de un minuto.

* La cuenta bancaria solo tendrá validación básica de formato numérico.

* El flujo de estados deberá respetar el orden cronológico según fecha de registro.


**IV.Definiciones, acrónimos y abreviaturas**

**PSA:** Pago por Servicios Ambientales.

**ERS:** Especificación de Requerimientos de Software.

**OTP (One Time Password):** Código de verificación temporal utilizado para validar la identidad de un usuario durante procesos de autenticación.

**Bitácora:** Registro histórico de acciones realizadas dentro del sistema, incluyendo modificaciones y cambios relevantes.

**Auditoría:** Proceso de registro detallado de actividades críticas con fines de control y seguimiento.

**Parametrización:** Configuración editable de valores financieros o técnicos que afectan el funcionamiento del sistema.

**Flujo de estados:** Secuencia ordenada de estados por los que pasa una propiedad durante su gestión.

**Plan de pago:** Documento generado automáticamente que detalla el cálculo anual correspondiente a una propiedad aprobada.

**V. Referencias**

International Organization for Standardization & Institute of Electrical and Electronics Engineers. (2018). Systems and software engineering — Life cycle processes — Requirements engineering (ISO/IEC/IEEE 29148:2018). ISO.

Pressman, R. S., & Maxim, B. R. (2020). Software engineering: A practitioner’s approach (9th ed.). McGraw-Hill Education.

Sommerville, I. (2016). Software engineering (10th ed.). Pearson.


**VI.Perspectiva del producto**

**Descripción General**

El Sistema de Pago por Servicios Ambientales es una plataforma web orientada a la gestión integral del proceso de registro, evaluación técnica y generación de planes de pago para propietarios de fincas que ofrecen servicios ambientales.

El sistema funciona como una solución autónoma, sin integración con sistemas nacionales reales ni entidades bancarias externas. Su arquitectura se basa en módulos funcionales interrelacionados que permiten gestionar usuarios, propiedades, visitas técnicas, parametrización financiera, generación de pagos, auditoría y reportería.

El sistema opera bajo un modelo basado en roles (Dueño de Finca, Ingeniero Forestal y Administrador), con control de acceso y restricciones específicas según el tipo de usuario.

**Arquitectura General del Sistema (Vista Modular)**

El sistema se compone de los siguientes módulos:

1. Módulo de Gestión de Usuarios

2. Módulo de Gestión de Propiedades

3. Módulo de Visitas Técnicas

4. Módulo de Plan de Pago

5. Módulo de Parametrización

6. Módulo de Auditoría

7. Módulo de Reportes

Cada módulo interactúa con la base de datos central y se encuentra protegido por mecanismos de autenticación y control de roles.

**Procesos Principales del Sistema**

**Proceso 1: Registro y Gestión de Usuarios**

**Descripción**

Este proceso permite la creación, autenticación y administración de usuarios dentro del sistema, incluyendo validación mediante OTP y asignación de roles.

**Módulos involucrados**

* Gestión de Usuarios

* Seguridad (OTP)

* Auditoría

**Diagrama del Proceso**

[Usuario]
     |
     v
[Formulario de Registro]
     |
     v
[Validación de duplicidad]
     |
     v
[Envío OTP]
     |
     v
[Validación OTP]
     |
     v
[Creación de Usuario]
     |
     v
[Asignación de Rol]
     |
     v
[Registro en Bitácora]



**Proceso 2: Registro de Propiedad**

**Descripción**

El dueño de finca registra una o varias propiedades, ingresando información técnica y geográfica. El sistema valida datos y asigna estado inicial.

**Módulos involucrados**

* Gestión de Propiedades

* Geolocalización

* Auditoría


**Diagrama del Proceso**

[Dueño de Finca]
       |
       v
[Formulario de Registro de Finca]
       |
       v
[Validación de Datos]
       |
       v
[Selección en Mapa]
       |
       v
[Identificación automática de ubicación]
       |
       v
[Asignación Estado: Registrada]
       |
       v
[Almacenamiento en Base de Datos]
       |
       v
[Registro en Bitácora]


**Proceso 3: Asignación y Visita Técnica**

**Descripción**

El ingeniero forestal toma manualmente un caso pendiente, realiza visita técnica, adjunta evidencia y determina aprobación o rechazo.

**Módulos involucrados**

* Gestión de Visitas

* Gestión de Propiedades

* Auditoría

* Notificaciones

**Diagrama del Proceso**

[Ingeniero Forestal]
        |
        v
[Consulta propiedades pendientes]
        |
        v
[Toma manual del caso]
        |
        v
[Visita Técnica]
        |
        v
[Registro de observaciones y fotos]
        |
        v
[Decisión]
   /           \
[Aprobada]   [Rechazada]
    |              |
    v              v
[Actualizar Estado]
    |              |
    v              v
[Notificación]  [Notificación]
        |
        v
[Registro en Bitácora]


**Proceso 4: Generación del Plan de Pago**

**Descripción**

Cuando una propiedad es aprobada, el sistema genera automáticamente el plan de pago anual según parámetros configurados.

**Módulos involucrados**

* Plan de Pago

* Parametrización

* Auditoría


**Diagrama del Proceso**

[Propiedad Aprobada]
        |
        v
[Obtener Precio Base]
        |
        v
[Aplicar porcentaje tipo bosque]
        |
        v
[Aplicar tope máximo]
        |
        v
[Generar Plan de Pago]
        |
        v
[Mostrar desglose al usuario]
        |
        v
[Registro en Bitácora]


**Proceso 5: Parametrización Administrativa**

**Descripción**

Permite al administrador modificar valores financieros, porcentajes y configuraciones del sistema.

**Módulos involucrados**

* Parametrización

* Auditoría


**Diagrama del Proceso**

[Administrador]
        |
        v
[Editar Parámetro]
        |
        v
[Guardar Cambios]
        |
        v
[Registrar Valor Anterior y Nuevo]
        |
        v
[Actualizar Configuración]

**Proceso 6: Generación de Reportes Interactivos**

**Descripción**

El administrador genera reportes dinámicos utilizando filtros por periodo, cliente o ubicación.

**Módulos involucrados**

* Reportes

* Base de Datos


**Diagrama del Proceso**

[Administrador]
        |
        v
[Seleccionar Filtros]
        |
        v
[Consulta a Base de Datos]
        |
        v
[Procesamiento de Datos]
        |
        v
[Generación de Reporte Interactivo]


**VII.Características de los usuarios**

**Dueño de Finca (Solicitante)**

**Perfil general:**

* Persona propietaria de terrenos con cobertura forestal.

* Conocimiento básico en uso de tecnología (correo electrónico, formularios web).

* No necesariamente posee conocimientos técnicos en gestión ambiental o sistemas informáticos.


**Nivel técnico:**

* Básico a intermedio.

* Capacidad para cargar documentos digitales y consultar estados en plataforma.


**Frecuencia de uso:**

* Esporádica.

* Principalmente en registro de propiedad, consulta de estado y visualización del plan de pago.


**Necesidades clave:**

* Interfaz clara e intuitiva.

* Transparencia en el cálculo del pago.

* Notificaciones claras en caso de aprobación o rechazo.

* Posibilidad de apelación sencilla.

**Ingeniero Forestal**

**Perfil general:**

* Profesional en ingeniería forestal.

* Responsable de visitas técnicas y evaluación de elegibilidad.


**Nivel técnico:**

* Intermedio a avanzado.

* Capacidad para gestionar información técnica y documentación digital.


**Frecuencia de uso:**

* Frecuente.

* Consulta diaria de propiedades pendientes y registro de visitas.


**Necesidades clave:**

* Acceso rápido a propiedades pendientes.

* Registro estructurado de observaciones.

* Carga eficiente de evidencia fotográfica.

* Bitácora automática de cambios.


**Administrador del Sistema**

**Perfil general:**

* Personal administrativo con responsabilidad de control del sistema.

* Encargado de configuración, parametrización y supervisión.


**Nivel técnico:**

* Intermedio a avanzado.

* Comprensión de gestión de usuarios, roles y configuración de parámetros financieros.


**Frecuencia de uso:**

* Continua o periódica.

* Especialmente en configuración y generación de reportes.


**Necesidades clave:**

* Control total sobre usuarios y roles.

* Configuración flexible de parámetros financieros.

* Acceso a auditoría completa.

* Generación de reportes interactivos con filtros dinámicos.


**VIII.Supuestos y Dependencias**

**Supuestos**

El sistema se desarrolla bajo los siguientes supuestos:

Los usuarios disponen de conexión estable a internet.

Los propietarios ingresarán información veraz sobre sus fincas.

Los ingenieros forestales cuentan con criterio profesional válido para determinar aprobación o rechazo.

El cálculo financiero depende exclusivamente de los parámetros configurados en el sistema.

La validación de cuentas bancarias será únicamente sintáctica (formato numérico).

El sistema será utilizado en un entorno web moderno con navegadores actualizados.

La geolocalización mediante mapa provee datos correctos de provincia, cantón y distrito.


**Dependencias**

 El sistema depende de:

Servicios de mapas para la ubicación geográfica interactiva.

Servicio de envío de correos electrónicos para notificaciones y OTP.

Infraestructura de servidor para almacenamiento seguro de datos.

Base de datos relacional para almacenamiento estructurado.

Disponibilidad de almacenamiento para evidencia fotográfica.

Parámetros financieros configurados correctamente por el administrador.


VIV.Requerimientos.

** Requerimientos funcionales**

1. Requerimientos funcionales-Módulo Principal

El Módulo Principal gestiona el ciclo completo de una propiedad dentro del sistema, desde su registro hasta la generación del plan de pago o su eventual rechazo.

RF-MP-01 Registro de Propiedades
El sistema debe permitir registrar una o múltiples propiedades dentro de la plataforma.

RF-MP-02 Validación de Duplicidad
El sistema debe impedir el registro de propiedades duplicadas.

RF-MP-03 Tamaño de la Propiedad
El sistema debe permitir ingresar el tamaño de la propiedad en hectáreas, aceptando valores decimales mayores a cero y rechazando valores iguales o menores a cero.

RF-MP-04 Datos Obligatorios de la Propiedad
El sistema debe exigir el ingreso obligatorio de los siguientes datos:

* Tipo de superficie (configurable).

* Tipo de vegetación (configurable).

* Uso de suelo (configurable y selección múltiple).

* Indicación de existencia de ríos o quebradas (sí/no).

* Indicación de existencia de nacientes (sí/no) y cantidad si aplica.


RF-MP-05 Ubicación Geográfica
El sistema debe permitir seleccionar la ubicación exacta de la propiedad mediante un mapa interactivo integrado en la plataforma.

RF-MP-06 Identificación Automática de División Territorial
El sistema debe identificar automáticamente provincia, cantón y distrito a partir del punto geográfico seleccionado.

RF-MP-07 Información Geográfica Complementaria
El sistema debe mostrar información geográfica asociada a la ubicación seleccionada, incluyendo elevación, altitud y datos climáticos disponibles.

RF-MP-08 Documentación Adjunta
El sistema debe permitir adjuntar documentación digital relacionada con la propiedad, incluyendo fotografías, planos u otros documentos relevantes.

RF-MP-09 Estado Inicial
El sistema debe asignar automáticamente el estado “Registrada” al completar el proceso de registro.

RF-MP-10 Flujo de Estados
El sistema debe permitir que las propiedades transiten entre los siguientes estados:

* Registrada

* Pendiente de visita

* En proceso

* Aprobada

* Rechazada

El flujo debe respetar un orden lógico y quedar registrado en el historial.

RF-MP-11 Orden por Fecha
El sistema debe organizar las propiedades en cola según la fecha de registro.

RF-MP-12 Toma Manual de Casos
El sistema debe permitir seleccionar manualmente una propiedad pendiente para iniciar su evaluación.

RF-MP-13 Modificación Durante Evaluación
El sistema debe permitir la actualización o corrección de información técnica registrada en la propiedad durante el proceso de evaluación.

RF-MP-14 Registro de Evidencia
El sistema debe permitir adjuntar fotografías y registrar observaciones técnicas durante el proceso de evaluación.

RF-MP-15 Registro en Bitácora
El sistema debe registrar en bitácora todas las modificaciones realizadas a la propiedad, incluyendo:

* Usuario responsable

* Fecha y hora

* Valor anterior y nuevo

* Tipo de acción


RF-MP-16 Determinación de Elegibilidad
El sistema debe permitir determinar si la propiedad califica o no para el pago por servicios ambientales.

RF-MP-17 Notificación de Rechazo
En caso de rechazo, el sistema debe enviar una notificación por correo electrónico con el resumen correspondiente.

RF-MP-18 Apelación
El sistema debe permitir registrar una apelación o actualización de información cuando una propiedad haya sido rechazada.

RF-MP-19 Generación Automática del Plan de Pago
Cuando una propiedad sea aprobada, el sistema debe generar automáticamente un plan de pago anual en formato tipo factura.

RF-MP-20 Cálculo del Pago
El sistema debe calcular el monto del pago utilizando:

* Precio base por hectárea.

* Porcentaje aplicado según tipo de bosque.

* Tope máximo parametrizable.


RF-MP-21 Visualización del Desglose
El sistema debe mostrar el detalle completo del cálculo realizado antes de confirmar el plan de pago.

RF-MP-22 Registro de Pago en Auditoría
El sistema debe registrar el plan de pago generado dentro del módulo de auditoría para efectos de trazabilidad.

**Módulo de Seguridad**

1. Gestión de Registro y Autenticación

RF-SEG-01: El sistema debe permitir el registro de usuarios mediante correo electrónico y contraseña.
RF-SEG-02: El sistema debe validar que no exista duplicidad de correo electrónico ni número de cédula al momento del registro.
RF-SEG-03: El sistema debe implementar validación de identidad mediante código OTP con vigencia máxima de un minuto.
RF-SEG-04: El sistema debe permitir la recuperación de contraseña mediante envío de código OTP.
RF-SEG-05: El sistema debe permitir el inicio de sesión únicamente cuando las credenciales sean correctas y el usuario esté activo.

2. Gestión de Usuarios
RF-SEG-06: El sistema debe permitir la edición de datos del usuario, excepto correo electrónico y número de cédula.
RF-SEG-07: El sistema debe permitir al administrador inactivar usuarios.
RF-SEG-08: El sistema debe impedir el acceso al sistema a usuarios inactivos.
RF-SEG-09: El sistema debe registrar en bitácora cualquier modificación realizada a la información del usuario.

3. Gestión de Roles y Permisos
RF-SEG-10: El sistema debe permitir al administrador asignar y modificar roles de usuario.
RF-SEG-11: El sistema debe validar que un usuario con propiedades activas no pueda asumir el rol de administrador ni ingeniero forestal.
RF-SEG-12: El sistema debe restringir el acceso a funcionalidades según el rol asignado (Dueño de finca, Ingeniero forestal, Administrador).
RF-SEG-13: El sistema debe registrar en auditoría los cambios de rol realizados.

4. Control y Auditoría
RF-SEG-14: El sistema debe registrar usuario responsable, fecha y hora en cada acción relevante.
RF-SEG-15: El sistema debe almacenar valor anterior y valor nuevo en modificaciones críticas.
RF-SEG-16: El sistema debe permitir consulta de auditoría administrativa y técnica por parte del administrador.


**Módulo de Reportes**

1. Generación de Reportes
RF-REP-01: El sistema debe permitir la generación de reportes interactivos sobre propiedades registradas.
RF-REP-02: El sistema debe permitir la generación de reportes sobre pagos aprobados y montos calculados.
RF-REP-03: El sistema debe permitir la generación de reportes de estado de solicitudes (Registrada, Pendiente, En proceso, Aprobada, Rechazada).

2. Filtros de Reporte
RF-REP-04: El sistema debe permitir filtrar reportes por período (fecha específica, semana o mes).
RF-REP-05: El sistema debe permitir filtrar reportes por solicitante (cliente).
RF-REP-06: El sistema debe permitir filtrar reportes por provincia, cantón y distrito.
RF-REP-07: El sistema no debe permitir la generación de reportes sin aplicar al menos un filtro de búsqueda.

3. Visualización y Accesibilidad
RF-REP-08: El sistema debe presentar los reportes en formato interactivo dentro de la plataforma.
RF-REP-09: El sistema debe permitir la visualización clara de datos numéricos relacionados con montos y porcentajes aplicados.
RF-REP-10: Los reportes deben respetar criterios de accesibilidad, incluyendo indicadores visuales alternativos al uso exclusivo de colores.

**Requerimientos no funcionales**


**Seguridad**
El sistema debe implementar autenticación mediante correo y contraseña.
El sistema debe validar usuarios mediante OTP con vigencia de 1 minuto.
Debe existir control de acceso basado en roles.
El sistema debe prevenir duplicidad de correo y cédula.
Toda acción crítica debe registrarse en bitácora.
La información bancaria debe almacenarse de forma cifrada.


**Usabilidad**
La interfaz debe ser intuitiva y de fácil navegación.
Debe ofrecer indicadores visuales y alternativas con íconos (accesibilidad).
Debe permitir tema claro y oscuro.
El cálculo del plan de pago debe mostrarse desglosado.
Los mensajes de error deben ser claros y descriptivos.


**Rendimiento**
El tiempo de respuesta no debe superar 3 segundos en operaciones estándar.
El sistema debe soportar múltiples usuarios concurrentes sin degradación significativa.
La generación de reportes con filtros no debe exceder 5 segundos.


**Escalabilidad**
El sistema debe permitir la creación de nuevos roles sin rediseño estructural.
Debe permitir agregar nuevos estados de flujo.
Debe permitir agregar nuevos tipos de bosque.
Debe permitir modificar parámetros financieros sin recompilar el sistema.


**Trazabilidad**
Toda modificación debe registrar:

Usuario responsable.
Fecha y hora.
Valor anterior y nuevo.
Contexto del cambio.

Debe existir auditoría administrativa y técnica diferenciada.


**Disponibilidad**
El sistema debe estar disponible al menos el 95% del tiempo mensual.
Debe contar con respaldos periódicos de base de datos.


**Compatibilidad**
Compatible con navegadores modernos (Chrome, Edge, Firefox).
Diseño responsive básico (si el alcance lo permite).


[1] Palabra formada por las iniciales, y a veces por más letras, de otras palabras: "ICE" es el acrónimo de Instituto Costarricense de Electricidad.
[2] Representación abreviada de una palabra en la lengua escrita:  "Ing." es la abreviatura de "Ingeniero". 



