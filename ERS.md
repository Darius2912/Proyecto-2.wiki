 
 
# Especificación de Requerimientos de Software  
Sistema de Pago por Servicios Ambientales (PSA)

## Autores
- José Dario Chaves López
- Jean Carlo Retana Valverde
- Rayner Rodríguez Suárez
- Melany Valverde Mora

Universidad CENFOTEC  
Proyecto de Ingeniería del Software 2  
BISOFT-13  

Profesores:
- Isaias Jesús Chavarría Mora
- Dennis Alberto Cordoba López
- Jessica Cerdas Álvarez

Febrero 2026  
Cuatrimestre I, 2026

---

# 1. Introducción

La presente **Especificación de Requerimientos de Software (ERS)** describe de manera detallada las características, funcionalidades y restricciones del **Sistema de Pago por Servicios Ambientales (PSA)**.

Este documento constituye la base para el diseño, desarrollo, validación e implementación del sistema.

La plataforma busca automatizar:

- Registro de propiedades
- Evaluación técnica
- Determinación de elegibilidad
- Generación de planes de pago
- Administración de parámetros financieros

Además, el sistema permitirá:

- Control estructurado de estados
- Auditoría de cambios
- Generación de información para toma de decisiones

---

# 2. Propósito

El sistema PSA proporcionará una solución informática para gestionar el proceso completo de:

- Registro de propiedades
- Evaluación técnica
- Compensación económica por servicios ambientales

Permitirá:

- Centralizar información
- Administrar parámetros financieros
- Calcular pagos automáticamente
- Controlar el estado de cada propiedad

---

# 3. Ámbito del Sistema

## 3.1 Industria y cliente

El sistema se desarrolla dentro del sector de **gestión de servicios ambientales**, orientado a programas de incentivos económicos por conservación de recursos naturales.

La organización cliente administra el programa de PSA y coordina:

- Propietarios de fincas
- Ingenieros forestales
- Personal administrativo

---

## 3.2 Problema a resolver

Actualmente el proceso presenta limitaciones debido a:

- Manejo manual de información
- Falta de trazabilidad
- Retrasos en evaluaciones técnicas
- Dificultad en seguimiento de solicitudes
- Problemas en generación de reportes

El sistema automatizará:

- Gestión de usuarios
- Registro de propiedades
- Visitas técnicas
- Evaluación de elegibilidad
- Cálculo de pagos
- Planes de pago
- Auditoría
- Reportes administrativos

---

# 4. Objetivos

## Objetivos primarios

1. Digitalizar el proceso de gestión del PSA.
2. Automatizar el cálculo financiero de pagos.
3. Garantizar trazabilidad de las operaciones.
4. Estandarizar el flujo de estados de propiedades.
5. Fortalecer la seguridad y control de acceso.

## Objetivos secundarios

1. Configuración dinámica de parámetros financieros.
2. Implementación de autenticación OTP.
3. Gestión administrativa de usuarios y roles.
4. Implementación de reportes interactivos.
5. Experiencia de usuario accesible (tema claro/oscuro).
6. Generación automática de planes de pago.

---

# 5. Restricciones del Sistema

## Restricciones técnicas

- No integración con sistemas nacionales.
- No validación bancaria externa.
- No uso de inteligencia artificial.
- No jerarquía organizacional tipo manager.

## Restricciones funcionales

- Usuarios con propiedades activas no pueden ser administradores.
- No reportes sin filtros.
- No duplicidad de correo o cédula.
- No duplicidad de registro de fincas.

## Restricciones operativas

- OTP con vigencia de 1 minuto.
- Validación bancaria solo sintáctica.
- Flujo cronológico obligatorio.

---

# 6. Definiciones

| Término | Definición |
|------|------|
| PSA | Pago por Servicios Ambientales |
| ERS | Especificación de Requerimientos de Software |
| OTP | Código de verificación temporal |
| Bitácora | Registro histórico de acciones |
| Auditoría | Registro de actividades críticas |
| Parametrización | Configuración editable del sistema |
| Flujo de estados | Secuencia de estados de una propiedad |
| Plan de pago | Documento generado automáticamente |

---

# 7. Perspectiva del Producto

El sistema PSA es una **plataforma web de gestión ambiental** que administra:

- Registro de propiedades
- Evaluación técnica
- Generación de pagos

Operará bajo un sistema de **roles**:

- Dueño de finca
- Ingeniero forestal
- Administrador

---

# 8. Arquitectura del Sistema

El sistema se compone de los siguientes módulos:

1. Gestión de Usuarios
2. Gestión de Propiedades
3. Visitas Técnicas
4. Plan de Pago
5. Parametrización
6. Auditoría
7. Reportes

---

# 9. Características de los Usuarios

## Dueño de finca

Nivel técnico: **básico**

Necesidades:

- Interfaz simple
- Transparencia en pagos
- Notificaciones claras

---

## Ingeniero forestal

Nivel técnico: **intermedio / avanzado**

Necesidades:

- Registro de visitas técnicas
- Carga de evidencia
- Bitácora de cambios

---

## Administrador

Nivel técnico: **intermedio / avanzado**

Necesidades:

- Gestión de usuarios
- Configuración financiera
- Generación de reportes

---

# 10. Supuestos y Dependencias

## Supuestos

- Usuarios con acceso a internet
- Información ingresada es veraz
- Ingenieros forestales con criterio técnico

## Dependencias

- Servicios de mapas
- Servicio de correo electrónico
- Infraestructura de servidor
- Base de datos relacional
- Almacenamiento de archivos


# 11. Requerimientos

## 11.1 Requerimientos Funcionales

### Módulo Principal

El **Módulo Principal** gestiona el ciclo completo de una propiedad dentro del sistema, desde su registro hasta la generación del plan de pago o su eventual rechazo.

#### RF-MP-01 Registro de Propiedades
El sistema debe permitir registrar una o múltiples propiedades dentro de la plataforma.

#### RF-MP-02 Validación de Duplicidad
El sistema debe impedir el registro de propiedades duplicadas.

#### RF-MP-03 Tamaño de la Propiedad
El sistema debe permitir ingresar el tamaño de la propiedad en hectáreas, aceptando valores decimales mayores a cero y rechazando valores iguales o menores a cero.

#### RF-MP-04 Datos Obligatorios de la Propiedad
El sistema debe exigir el ingreso obligatorio de los siguientes datos:

- Tipo de superficie (configurable)
- Tipo de vegetación (configurable)
- Uso de suelo (configurable y selección múltiple)
- Existencia de ríos o quebradas (sí/no)
- Existencia de nacientes (sí/no) y cantidad si aplica

#### RF-MP-05 Ubicación Geográfica
El sistema debe permitir seleccionar la ubicación exacta de la propiedad mediante un mapa interactivo integrado en la plataforma.

#### RF-MP-06 Identificación Automática de División Territorial
El sistema debe identificar automáticamente provincia, cantón y distrito a partir del punto geográfico seleccionado.

#### RF-MP-07 Información Geográfica Complementaria
El sistema debe mostrar información geográfica asociada a la ubicación seleccionada, incluyendo elevación, altitud y datos climáticos disponibles.

#### RF-MP-08 Documentación Adjunta
El sistema debe permitir adjuntar documentación digital relacionada con la propiedad, incluyendo fotografías, planos u otros documentos relevantes.

#### RF-MP-09 Estado Inicial
El sistema debe asignar automáticamente el estado **“Registrada”** al completar el proceso de registro.

#### RF-MP-10 Flujo de Estados
Las propiedades deben poder transitar entre los siguientes estados:

- Registrada
- Pendiente de visita
- En proceso
- Aprobada
- Rechazada

El flujo debe respetar un orden lógico y quedar registrado en el historial.

#### RF-MP-11 Orden por Fecha
El sistema debe organizar las propiedades en cola según la fecha de registro.

#### RF-MP-12 Toma Manual de Casos
El sistema debe permitir seleccionar manualmente una propiedad pendiente para iniciar su evaluación.

#### RF-MP-13 Modificación Durante Evaluación
El sistema debe permitir la actualización o corrección de información técnica registrada en la propiedad durante el proceso de evaluación.

#### RF-MP-14 Registro de Evidencia
El sistema debe permitir adjuntar fotografías y registrar observaciones técnicas durante el proceso de evaluación.

#### RF-MP-15 Registro en Bitácora
El sistema debe registrar todas las modificaciones realizadas a la propiedad incluyendo:

- Usuario responsable
- Fecha y hora
- Valor anterior
- Valor nuevo
- Tipo de acción

#### RF-MP-16 Determinación de Elegibilidad
El sistema debe permitir determinar si la propiedad califica o no para el pago por servicios ambientales.

#### RF-MP-17 Notificación de Rechazo
En caso de rechazo, el sistema debe enviar una notificación por correo electrónico con el resumen correspondiente.

#### RF-MP-18 Apelación
El sistema debe permitir registrar una apelación o actualización de información cuando una propiedad haya sido rechazada.

#### RF-MP-19 Generación Automática del Plan de Pago
Cuando una propiedad sea aprobada, el sistema debe generar automáticamente un plan de pago anual en formato tipo factura.

#### RF-MP-20 Cálculo del Pago
El sistema debe calcular el monto del pago utilizando:

- Precio base por hectárea
- Porcentaje aplicado según tipo de bosque
- Tope máximo parametrizable

#### RF-MP-21 Visualización del Desglose
El sistema debe mostrar el detalle completo del cálculo realizado antes de confirmar el plan de pago.

#### RF-MP-22 Registro de Pago en Auditoría
El sistema debe registrar el plan de pago generado dentro del módulo de auditoría para efectos de trazabilidad.

---

# 12. Módulo de Seguridad

## 12.1 Gestión de Registro y Autenticación

- **RF-SEG-01:** Registro de usuarios mediante correo electrónico y contraseña.
- **RF-SEG-02:** Validación de duplicidad de correo electrónico y número de cédula.
- **RF-SEG-03:** Validación de identidad mediante código OTP con vigencia máxima de un minuto.
- **RF-SEG-04:** Recuperación de contraseña mediante envío de OTP.
- **RF-SEG-05:** Inicio de sesión solo cuando credenciales sean correctas y el usuario esté activo.

---

## 12.2 Gestión de Usuarios

- **RF-SEG-06:** Edición de datos del usuario excepto correo y número de cédula.
- **RF-SEG-07:** El administrador puede inactivar usuarios.
- **RF-SEG-08:** Usuarios inactivos no pueden acceder al sistema.
- **RF-SEG-09:** Registro en bitácora de cualquier modificación.

---

## 12.3 Gestión de Roles y Permisos

- **RF-SEG-10:** El administrador puede asignar o modificar roles.
- **RF-SEG-11:** Usuarios con propiedades activas no pueden ser administradores ni ingenieros forestales.
- **RF-SEG-12:** Restricción de acceso según rol (Dueño de finca, Ingeniero forestal, Administrador).
- **RF-SEG-13:** Registro en auditoría de cambios de rol.

---

## 12.4 Control y Auditoría

- **RF-SEG-14:** Registro de usuario responsable, fecha y hora en cada acción.
- **RF-SEG-15:** Registro de valor anterior y nuevo en modificaciones críticas.
- **RF-SEG-16:** Consulta de auditoría administrativa y técnica por parte del administrador.

---

# 13. Módulo de Reportes

## 13.1 Generación de Reportes

- **RF-REP-01:** Reportes interactivos sobre propiedades registradas.
- **RF-REP-02:** Reportes sobre pagos aprobados y montos calculados.
- **RF-REP-03:** Reportes del estado de solicitudes.

---

## 13.2 Filtros de Reporte

- **RF-REP-04:** Filtros por período (fecha, semana o mes).
- **RF-REP-05:** Filtros por solicitante.
- **RF-REP-06:** Filtros por provincia, cantón y distrito.
- **RF-REP-07:** No se permitirán reportes sin al menos un filtro aplicado.

---

## 13.3 Visualización y Accesibilidad

- **RF-REP-08:** Reportes interactivos dentro de la plataforma.
- **RF-REP-09:** Visualización clara de datos numéricos.
- **RF-REP-10:** Cumplimiento de criterios de accesibilidad.

---

# 14. Requerimientos No Funcionales

## Seguridad

- Autenticación mediante correo y contraseña.
- Validación OTP con vigencia de 1 minuto.
- Control de acceso basado en roles.
- Prevención de duplicidad de correo y cédula.
- Registro en bitácora de acciones críticas.
- Información bancaria almacenada cifrada.

---

## Usabilidad

- Interfaz intuitiva y fácil de navegar.
- Indicadores visuales accesibles.
- Tema claro y oscuro.
- Desglose del cálculo del plan de pago.
- Mensajes de error claros.

---

## Rendimiento

- Tiempo de respuesta máximo de **3 segundos**.
- Soporte para múltiples usuarios concurrentes.
- Reportes generados en menos de **5 segundos**.

---

## Escalabilidad

- Creación de nuevos roles sin rediseño.
- Agregar nuevos estados de flujo.
- Agregar nuevos tipos de bosque.
- Modificar parámetros financieros sin recompilar.

---

## Trazabilidad

Toda modificación debe registrar:

- Usuario responsable
- Fecha y hora
- Valor anterior
- Valor nuevo
- Contexto del cambio

Debe existir auditoría administrativa y técnica diferenciada.

---

## Disponibilidad

- Disponibilidad mínima del sistema del **95% mensual**.
- Respaldos periódicos de la base de datos.

---

## Compatibilidad

- Compatible con Chrome, Edge y Firefox.
- Diseño responsive básico.