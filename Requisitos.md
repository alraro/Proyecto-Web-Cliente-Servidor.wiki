# **1\. Requisitos Funcionales**

Los requisitos funcionales describen las funcionalidades que el sistema debe ofrecer a los distintos actores (roles) identificados en el modelo de dominio.

## **1.1 Gestión de Usuarios y Autenticación**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RF-01** | El sistema debe permitir el registro de nuevos usuarios con los datos: nombre, email, teléfono, contraseña, domicilio, localidad y código postal. | Alta |
| **RF-02** | El sistema debe permitir el inicio de sesión mediante email y contraseña. | Alta |
| **RF-03** | El sistema debe permitir la recuperación de contraseña a través del email registrado. | Media |
| **RF-04** | XXXXX El sistema debe implementar y distinguir cinco roles diferenciados con permisos específicos: Administrador, Coordinador, Capitán, Responsable de Entidad Colaboradora y Responsable de Tienda. | Alta |
| **RF-05** | Un Administrador debe poder asignar y modificar los roles de cualquier usuario del sistema. | Alta |
| **RF-06** | XXXXXXX Un usuario puede tener diferentes roles en distintas campañas (p. ej., Coordinador en una campaña y Capitán en otra). | Media |
| **RF-07** | XXX El usuario sin roles es por defecto un voluntario, al cual se le asocian tramos de voluntariado y solamente puede consultar la información de sus turnos y campañas asignadas.() | Alta |
| **RF-08** | Cualquier usuario autenticado debe poder editar sus datos de perfil (nombre, teléfono, domicilio, localidad, CP) y cerrar sesión de forma segura. | Media |
| **RF-09** | El Administrador debe poder asignar y revocar el rol de Responsable de Entidad Colaboradora, vinculándolo a la entidad correspondiente. | Alta |

## 

## **1.2 Gestión de Campañas**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RF-10** | El Administrador debe poder crear una nueva campaña indicando: nombre, tipo (Primavera / Gran Recogida), fecha de inicio y fecha de fin. | Alta |
| **RF-11** | El Administrador debe poder editar y eliminar campañas existentes. | Alta |
| **RF-12** | Al crear o editar una campaña, el sistema debe permitir seleccionar qué cadenas y tiendas participan en ella (relación Tiendas\_en\_campaña). No requisito, sino caso de uso | Alta |
| **RF-13** | El sistema debe permitir listar las campañas activas, pasadas y futuras con sus estados correspondientes. | Media |
| **RF-14** | El Administrador debe poder asignar Coordinadores y Capitanes a cada campaña. | Alta |

## 

## **1.3 Gestión de Cadenas y Tiendas**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RF-15** | El Administrador debe poder dar de alta, editar y eliminar cadenas (nombre, código, indicador de participación). | Alta |
| **RF-16** | El Administrador debe poder dar de alta, editar y eliminar tiendas asociadas a una cadena, incluyendo: nombre, domicilio, localidad, código postal y zona geográfica. | Alta |
| **RF-17** | El Responsable de Tienda debe poder visualizar la información de su tienda asignada y los turnos programados. | Media |
| **RF-18** | El sistema debe permitir filtrar tiendas por cadena, localidad y zona geográfica. No como requisito independiente, sino como parte de los otros. | Media |

## 

## **1.4 Gestión de Entidades Colaboradoras y Voluntarios**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RF-19** | El Administrador debe poder registrar, editar y eliminar entidades colaboradoras (nombre, domicilio, teléfono). | Alta |
| **RF-20** | El Responsable de Entidad Colaboradora debe poder registrar, editar, eliminar y consultar los voluntarios asociados a su entidad. | Alta |
| **RF-21** | El sistema debe permitir registrar voluntarios vinculándolos a una entidad colaboradora y a una o varias campañas. | Alta |
| **RF-22** | El sistema debe permitir listar y buscar voluntarios por entidad colaboradora y por campaña. | Media |
| **RF-23** | El sistema debe permitir consultar el historial de campañas en las que ha participado un voluntario, incluyendo los turnos realizados. | Media |

## 

## **1.5 Gestión de Turnos de Recogida**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RF-24** | El Coordinador debe poder crear turnos de recogida para una campaña y tienda, definiendo: día, hora de inicio, hora de fin, número de voluntarios necesarios, ubicación específica y observaciones. | Alta |
| **RF-25** | El Coordinador debe poder asignar voluntarios y capitanes a turnos concretos. | Alta |
| **RF-26** | El Capitán debe poder visualizar los turnos asignados a su equipo y marcar la asistencia de los voluntarios. | Alta |
| **RF-27** | El sistema debe proporcionar una vista visual (tipo calendario o panel) de los turnos por tienda, día y franja horaria. | Media |
| **RF-28** | El sistema debe alertar si se asignan más voluntarios de los necesarios o si un voluntario tiene solapamiento de turnos. | Media |

## 

## **1.6 Cuadro de Mando y Análisis**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RF-29** | El sistema debe ofrecer un panel gráfico (dashboard) con métricas clave: cobertura por cadena, por localidad, por zona geográfica y por campaña. Quien hace o modifica, revisar | Alta |
| **RF-30** | El sistema debe permitir la exportación de datos a Excel (listados de tiendas, voluntarios, turnos, etc.). | Alta |
| **RF-31** | El Administrador y los Coordinadores deben poder generar informes de cobertura que muestren el porcentaje de tiendas cubiertas frente al total. | Media |
| **RF-32** | El panel debe actualizarse en tiempo real o con una frecuencia mínima razonable durante la campaña activa. notificaciones push | Media |

## 

## **1.7 Comunicación y Notificaciones**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RF-33** | El sistema debe permitir crear, enviar y consultar avisos y notificaciones desde la aplicación a los voluntarios y capitanes. | Alta |
| **RF-34** | XXXX El sistema debe enviar recordatorios automáticos de inicio de actividad a los voluntarios antes de su turno asignado. | Media |
| **RF-35** | Los Capitanes y voluntarios deben poder registrar incidencias asociadas a un turno o tienda. | Media |
| **RF-36** | El sistema debe permitir el registro de feedback por parte del equipo en terreno al finalizar un turno. | Baja |

# **2\. Requisitos No Funcionales**

## **2.1 Seguridad**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RNF-01** | Las contraseñas deben almacenarse con hash seguro (bcrypt, Argon2 o equivalente); nunca en texto plano. | Alta |
| **RNF-02** | El sistema debe implementar autenticación basada en tokens (JWT o sesiones seguras) con expiración configurable. | Alta |
| **RNF-03** | El sistema debe aplicar control de acceso basado en roles (RBAC) en cada endpoint/vista, garantizando que un usuario solo accede a los recursos de su rol. | Alta |
| **RNF-04** | Todas las comunicaciones entre cliente y servidor deben realizarse a través de HTTPS/TLS. | Alta |
| **RNF-05** | El sistema debe proteger contra ataques comunes: SQL Injection, XSS, CSRF y fuerza bruta en el login. | Alta |

## 

## **2.2 Rendimiento y Escalabilidad**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RNF-06** | El tiempo de respuesta para consultas habituales (listados, filtros) debe ser inferior a 2 segundos en condiciones normales. | Alta |
| **RNF-07** | El sistema debe soportar al menos 200 usuarios concurrentes durante los picos de campaña sin degradación notable. | Media |
| **RNF-08** | La arquitectura debe ser horizontalmente escalable, permitiendo aumentar la capacidad añadiendo instancias del servidor de aplicaciones. | Baja |

## **2.3 Usabilidad**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RNF-09** | La interfaz debe ser responsive, adaptándose a dispositivos móviles, tablets y escritorio (los voluntarios usarán principalmente el móvil). | Alta |
| **RNF-10** | La aplicación debe cumplir con las pautas WCAG 2.1 nivel AA de accesibilidad. | Media |
| **RNF-11** | La interfaz debe estar en español como idioma principal, con posibilidad de internacionalización futura. | Alta |
| **RNF-12** | El sistema debe proporcionar mensajes de error claros y orientativos al usuario ante cualquier fallo de validación o proceso. | Media |

## 

## **2.4 Disponibilidad y Fiabilidad**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RNF-13** | El sistema debe tener una disponibilidad mínima del 99 % durante los periodos de campaña activa. | Alta |
| **RNF-14** | Debe existir un sistema de backups automáticos de la base de datos con periodicidad diaria y retención mínima de 30 días. | Alta |
| **RNF-15** | El sistema debe registrar logs de auditoría de acciones críticas (creación/edición/borrado de campañas, asignaciones, cambios de rol). | Media |

## 

## **2.5 Mantenibilidad y Extensibilidad**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RNF-16** | El código fuente debe seguir una arquitectura por capas (presentación, lógica de negocio, acceso a datos) o equivalente (MVC, Clean Architecture). | Alta |
| **RNF-17** | El proyecto debe incluir documentación técnica (README, diagramas de arquitectura, documentación de API). | Media |
| **RNF-18** | El sistema debe exponer una API RESTful (o GraphQL) documentada con Swagger/OpenAPI para facilitar integraciones futuras. | Alta |
| **RNF-19** | El código debe contar con un mínimo del 70 % de cobertura de tests unitarios en la lógica de negocio. | Media |
| **RNF-20** | El despliegue debe estar automatizado mediante CI/CD (GitHub Actions, GitLab CI o equivalente). | Media |

## 

## **2.6 Compatibilidad**

| ID | Requisito | Prioridad |
| :---- | :---- | :---- |
| **RNF-21** | La aplicación web debe ser compatible con las últimas versiones de Chrome, Firefox, Safari y Edge. | Alta |
| **RNF-22** | La base de datos debe ser relacional (PostgreSQL recomendado) alineada con el modelo de entidades definido. | Alta |

# 

# **3\. Trazabilidad Entidades ↔ Requisitos**

| Entidad / Actor | Requisitos Relacionados |
| :---- | :---- |
| **Campaña** | RF-10, RF-11, RF-12, RF-13, RF-14 |
| **Cadena** | RF-12, RF-15 |
| **Tienda** | RF-12, RF-16, RF-17, RF-18 |
| **Usuario (superclase)** | RF-01, RF-02, RF-03, RF-04, RF-05, RF-07, RF-08 |
| **Administradores** | RF-05, RF-09, RF-10, RF-11, RF-14, RF-15, RF-16, RF-19 |
| **Coordinadores** | RF-14, RF-24, RF-25, RF-31 |
| **Capitanes** | RF-14, RF-26, RF-35 |
| **Responsable Entidad Colaboradora** | RF-09, RF-20 |
| **Responsable Tienda** | RF-17 |
| **Entidad Colaboradora** | RF-19, RF-20 |
| **Voluntario** | RF-07, RF-21, RF-22, RF-23, RF-25, RF-33, RF-34 |
| **Turnos\_Recogida** | RF-24, RF-25, RF-26, RF-27, RF-28 |
| **Tiendas\_en\_campaña** | RF-12 |
