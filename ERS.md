 
 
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