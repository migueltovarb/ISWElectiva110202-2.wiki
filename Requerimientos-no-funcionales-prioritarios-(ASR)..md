* Autenticación y Autorización (Microservicio de Autenticación y Autorización)

ASR 1.1: Validación de credenciales y roles. El microservicio de autenticación debe garantizar que solo los usuarios con roles específicos puedan acceder a funcionalidades críticas.
ASR 1.2: El microservicio de autorización debe permitir la asignación de roles y permisos.


**Protección de Datos (Microservicio de Privacidad)**

ASR 2.1: El microservicio de privacidad debe asegurar la protección de datos sensibles de usuarios e invitados según normativas (por ejemplo, GDPR, CCPA). Este es un requisito clave desde el principio.

* Comunicación Cifrada (Microservicio de Comunicación Segura)

ASR 3.1: Implementación de comunicación cifrada entre microservicios (HTTPS) para proteger datos sensibles, especialmente al manejar credenciales y accesos.

* Escalabilidad y Rendimiento (Microservicio de Escalabilidad y Monitoreo de Rendimiento)

ASR 5.1: El sistema debe garantizar tiempos de respuesta rápidos en todos los microservicios (latencia < 3 segundos), por lo que es esencial optimizar y priorizar la infraestructura para escalabilidad.
ASR 6.1: Escalabilidad horizontal de los microservicios. El sistema debe soportar un gran número de usuarios simultáneamente sin comprometer el rendimiento.

* Alta Disponibilidad (Microservicio de Alta Disponibilidad)

ASR 7.1: Garantizar que los microservicios tengan alta disponibilidad (99.9% del tiempo), lo que es fundamental para una arquitectura distribuida de microservicios.

* Resiliencia y Recuperación ante Fallos (Microservicio de Resiliencia y Recuperación)
ASR 8.1: Los microservicios deben ser resilientes, permitiendo la recuperación ante fallos sin comprometer la continuidad de la operación.

* Gestión de Contraseñas Seguras (Microservicio de Gestión de Contraseñas)

ASR 4.1: Implementar políticas de contraseñas fuertes (longitud mínima, caracteres especiales, etc.) y validar su cumplimiento.
ASR 4.2: Bloqueo temporal de cuentas tras múltiples intentos fallidos, para proteger la integridad de las cuentas.

* Monitoreo de Actividades (Microservicio de Auditoría)

ASR 10.1: Mantener un registro detallado de todas las actividades realizadas por los usuarios (inicios de sesión, cambios, intentos fallidos). El microservicio de auditoría es esencial para cumplir con la trazabilidad del sistema.

* Compatibilidad con Navegadores (Microservicio de Compatibilidad)

ASR 15.1: El sistema debe ser compatible con los principales navegadores web para asegurar que los microservicios relacionados con la interfaz de usuario sean accesibles para todos los usuarios en diferentes plataformas.