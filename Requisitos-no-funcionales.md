## 5.1 Requisitos no funcionales.


## Adaptabilidad a diferentes dispositivos (Compatibilidad)

| **Descripción del objetivo**       | El sistema debe ser completamente funcional y adaptable a diferentes dispositivos (móviles, tabletas y PC). |
|------------------------------------|-------------------------------------------------------------------------------------------------------------|
| **Tiempo de cumplimiento**         | 6 meses, con pruebas periódicas de compatibilidad.                                                          |
| **Mejora esperada en el negocio**  | Mejora en la accesibilidad y satisfacción del usuario al permitir el acceso desde diversos dispositivos.     |

---

## Capacidad de Respuesta (Performance)

| **Descripción del objetivo**       | La plataforma debe cargar las páginas y responder a las solicitudes de los usuarios en menos de 3 segundos, incluso con más de 1,000 usuarios concurrentes. |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Tiempo de cumplimiento**         | 4 meses, con pruebas de rendimiento cada 2 semanas.                                                                                                  |
| **Mejora esperada en el negocio**  | Mejorar la experiencia de usuario y garantizar fluidez, incentivando la retención y satisfacción del cliente.                                         |

---

## Escalabilidad

| **Descripción del objetivo**       | El sistema debe ser capaz de manejar un crecimiento de usuarios y datos mediante una arquitectura escalable horizontal y verticalmente. |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Tiempo de cumplimiento**         | 6 meses, con auditorías de capacidad mensuales.                                                                                    |
| **Mejora esperada en el negocio**  | Asegurar la estabilidad y soporte de la plataforma ante un aumento de usuarios sin interrupciones.                                |

---

## Autenticación Segura

| **Descripción del objetivo**       | Implementar autenticación multifactor y cifrado de contraseñas mediante algoritmos seguros como bcrypt. |
|------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Tiempo de cumplimiento**         | 3 meses, con validaciones semanales de seguridad.                                                        |
| **Mejora esperada en el negocio**  | Reducir riesgos de acceso no autorizado y aumentar la confianza del usuario.                             |

---

## Protección de Datos

| **Descripción del objetivo**       | Cumplir con normativas internacionales como el RGPD, implementando cifrado en reposo y en tránsito (TLS/SSL). |
|------------------------------------|---------------------------------------------------------------------------------------------------------------|
| **Tiempo de cumplimiento**         | 4 meses, con revisiones de cumplimiento trimestrales.                                                         |
| **Mejora esperada en el negocio**  | Garantizar la confidencialidad de los datos, mejorando la reputación y evitando sanciones legales.             |

---

## Tiempo de Operatividad (Uptime)

| **Descripción del objetivo**       | Garantizar que la plataforma esté disponible el 99.9% del tiempo, utilizando servidores en la nube distribuidos geográficamente. |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Tiempo de cumplimiento**         | 5 meses, con monitoreo continuo desde el inicio.                                                                                |
| **Mejora esperada en el negocio**  | Incrementar la confianza de los usuarios al asegurar acceso continuo y confiable.                                               |

---

## Accesibilidad Web

| **Descripción del objetivo**       | Cumplir con los estándares WCAG 2.1 para usuarios con discapacidades (soporte de lectores de pantalla, navegación por teclado, etc.). |
|------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| **Tiempo de cumplimiento**         | 3 meses, con auditorías bimensuales de accesibilidad.                                                                                 |
| **Mejora esperada en el negocio**  | Ampliar el alcance de usuarios y mejorar la percepción inclusiva de la plataforma.                                                   |

---

## Compatibilidad Multiplataforma

| **Descripción del objetivo**       | Garantizar el correcto funcionamiento de la plataforma en navegadores modernos y dispositivos móviles. |
|------------------------------------|---------------------------------------------------------------------------------------------------------|
| **Tiempo de cumplimiento**         | 4 meses, con pruebas continuas en dispositivos clave.                                                   |
| **Mejora esperada en el negocio**  | Aumentar el alcance de la plataforma al ofrecer una experiencia uniforme en todos los dispositivos.      |


### 5.2 Restricciones de negocio.


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| La plataforma debe estar disponible para los usuarios en un plazo no mayor a 8 meses. | Junta directiva internacional | Retrasar la entrada en operación podría reducir la competitividad frente a plataformas ya establecidas en el mercado. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El sistema debe estar en cumplimiento total con normativas internacionales. | Departamento legal | El incumplimiento de normativas podría resultar en sanciones legales y pérdida de confianza por parte de los usuarios. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| La plataforma debe ser accesible en al menos tres idiomas (español, inglés y francés) desde el lanzamiento. | Dirección de expansión internacional | Garantizar un mercado global e inclusivo desde el inicio aumentará la adopción de la plataforma en distintas regiones. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| La plataforma debe asegurar un tiempo de operatividad (uptime) del 99.9% durante el primer año de operación. | Equipo de tecnología | Garantizar la disponibilidad del servicio es crucial para la satisfacción y retención de los usuarios. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| Las integraciones con redes sociales (Google, LinkedIn y Facebook) deben estar completamente funcionales antes del lanzamiento. | Dirección de marketing | Estas integraciones son clave para atraer nuevos usuarios mediante accesos rápidos y familiares. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El motor de búsqueda debe ser capaz de devolver resultados en menos de 2 segundos, incluso bajo alta concurrencia. | Equipo de producto | Una experiencia rápida es crítica para mantener la satisfacción de los usuarios y diferenciarse de competidores. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| Se debe implementar soporte para dispositivos móviles con una experiencia optimizada antes del lanzamiento. | Dirección de experiencia de usuario | La mayoría de los usuarios acceden a plataformas similares mediante dispositivos móviles. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El sistema de recuperación de datos debe garantizar la restauración en menos de 2 horas en caso de falla. | Departamento de TI | Evitar pérdida de datos críticos que impacten la confianza de los usuarios y las operaciones del negocio. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| La autenticación multifactor debe estar operativa antes del lanzamiento. | Equipo de seguridad | Proteger la información sensible de los usuarios y garantizar la seguridad de los datos personales. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| La capacidad de respuesta de las páginas debe garantizar una carga inferior a 3 segundos bajo alta concurrencia (1,000 usuarios simultáneos). | Dirección técnica | Una plataforma lenta puede ocasionar el abandono de los usuarios y afectar su experiencia. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| Las copias de seguridad automáticas deben configurarse para ejecutarse diariamente y estar probadas antes del lanzamiento. | Departamento de TI | Asegurar la integridad de los datos para proteger contra pérdidas accidentales o ataques de seguridad. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El balanceo de carga debe estar operativo desde la fase de pruebas finales. | Equipo de infraestructura | Permite manejar el tráfico de manera eficiente y prevenir la saturación de los servidores. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| La interfaz de usuario debe ser totalmente funcional y validada en los navegadores más utilizados (Chrome, Firefox, Safari, Edge). | Dirección de experiencia de usuario | Evitar inconsistencias en el diseño y funcionamiento que impacten a los usuarios de diferentes plataformas. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| La plataforma debe cumplir con los estándares de accesibilidad (WCAG 2.1) desde el lanzamiento. | Dirección de inclusión | Garantizar el acceso igualitario para personas con discapacidades, aumentando la base de usuarios potenciales. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El sistema debe ser escalable para soportar un crecimiento del 50% en el volumen de usuarios durante el primer año. | Junta directiva | Anticipar el crecimiento evita interrupciones en el servicio y asegura un desempeño constante. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| La modularidad del sistema debe permitir agregar funcionalidades nuevas sin interrumpir el servicio. | Dirección técnica | Facilitar actualizaciones rápidas y mantenimiento continuo con el mínimo impacto operativo. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| Las APIs para interoperabilidad con sistemas externos deben estar documentadas y operativas antes del lanzamiento. | Equipo de integración | Permitir la conexión con servicios externos aumenta el valor del sistema para los usuarios y clientes empresariales. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| La funcionalidad multilingüe debe incluir soporte técnico para caracteres especiales y formatos locales desde el inicio. | Dirección de expansión internacional | Facilitar la adopción global al proporcionar una experiencia localizada y culturalmente relevante. |

### 5.3 Restricciones tecnológicas.


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| Se debe utilizar React para el desarrollo de la interfaz de usuario. | Dirección técnica | Permite una experiencia multiplataforma consistente y desarrollo modular para escritorio y dispositivos móviles. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El sistema debe integrarse con APIs de terceros usando REST o GraphQL. | Gerencia de integración tecnológica | Garantiza interoperabilidad con sistemas externos y servicios de email marketing. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El motor de búsqueda debe implementarse con Elasticsearch. | Dirección técnica | Elasticsearch ofrece rapidez en las consultas y soporte para grandes volúmenes de datos. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El sistema de mensajería debe usar WebSockets. | Dirección técnica | WebSockets permite la comunicación en tiempo real, optimizando la experiencia del usuario en funcionalidades críticas como mensajería. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El proveedor de infraestructura debe ser AWS. | Gerencia de infraestructura | AWS ofrece soluciones escalables, seguras y con soporte para balanceo de carga y recuperación ante desastres. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| Se deben usar estándares de seguridad como bcrypt para la autenticación. | Dirección de seguridad | Garantiza un inicio de sesión seguro y protección de contraseñas. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El sistema debe cumplir con las normativas internacionales de protección de datos como RGPD. | Dirección de cumplimiento normativo | Cumplir con las leyes garantiza la protección de datos de los usuarios y evita sanciones legales. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| Se deben realizar respaldos automáticos diarios y semanales de la base de datos. | Dirección de TI | Minimiza la pérdida de datos ante fallas críticas o desastres, asegurando la continuidad del servicio. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El balanceador de carga debe distribuir el tráfico equitativamente entre los servidores. | Gerencia de infraestructura | Evita la sobrecarga en un único servidor, mejorando la disponibilidad y rendimiento del sistema. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| Las contraseñas deben ser recuperables solo a través de enlaces temporales que expiran en 15 minutos. | Dirección de seguridad | Protege las cuentas de los usuarios y asegura un proceso de recuperación eficiente y seguro. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El diseño de la interfaz debe seguir los principios de Material Design. | Dirección de producto | Asegura una experiencia de usuario intuitiva y coherente en todos los dispositivos. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El sistema debe soportar múltiples idiomas utilizando i18n basado en archivos JSON. | Dirección de producto | Permite adaptar el contenido a diferentes idiomas, mejorando la experiencia del usuario a nivel global. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| Se debe garantizar un tiempo de respuesta de menos de 3 segundos incluso con tráfico elevado. | Dirección técnica | Mejora la experiencia del usuario y asegura el cumplimiento de los requerimientos de capacidad de respuesta. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| Se deben realizar pruebas periódicas de penetración para garantizar la seguridad del sistema. | Dirección de ciberseguridad | Ayuda a prevenir vulnerabilidades frente a ataques. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El sistema debe contar con monitoreo continuo mediante AWS CloudWatch u otras herramientas. | Dirección de TI | Identifica rápidamente problemas de rendimiento o seguridad en la plataforma. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| Los navegadores soportados deben incluir Google Chrome, Mozilla Firefox, Safari y Microsoft Edge en sus versiones más recientes. | Dirección de infraestructura | Garantiza compatibilidad y funcionalidad en los navegadores más usados por los usuarios. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| Las actualizaciones de software deben realizarse mediante CI/CD con pruebas automatizadas. | Gerencia de desarrollo | Facilita el mantenimiento continuo del sistema sin interrumpir el servicio. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El diseño debe ser modular, separando la lógica de negocio, la interfaz y la base de datos. | Dirección técnica | Permite agregar, actualizar o reemplazar funcionalidades sin afectar la estabilidad del sistema. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El sistema debe integrarse con redes sociales mediante APIs como OAuth2 para registro y autenticación. | Dirección de integración tecnológica | Facilita el acceso a la plataforma mediante credenciales existentes en redes sociales como LinkedIn, Google o Facebook. |

---


| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|-------------------------------|---------------------------------------|--------------------------------------|
| El sistema debe ofrecer localización basada en la ubicación geográfica de los usuarios. | Dirección de producto | Mejora la experiencia del usuario al adaptar contenido como ofertas laborales y noticias según la región. |

## 5.4 Cuadros de Requisitos No Funcionales.


## RQNF001 - Tiempo de Respuesta

| **Fuente**     | Latencia                                                                                 |
|-----------------|------------------------------------------------------------------------------------------|
| **Versión**     | 1.0                                                                                     |
| **Sistema**     | En operación normal. Compatible con situaciones de tráfico elevado.                     |
| **Respuesta**   | La plataforma debe cargar las páginas en menos de 3 segundos, incluso con más de 1,000 usuarios concurrentes. |

---

## RQNF002 - Seguridad de Datos

| **Fuente**     | Verificación de cumplimiento con normas internacionales.                                  |
|-----------------|------------------------------------------------------------------------------------------|
| **Versión**     | 1.0                                                                                     |
| **Sistema**     | En operación normal. Conforme con estándares de protección de datos internacionales.     |
| **Respuesta**   | Cumplir con el RGPD y cifrar datos sensibles en reposo y tránsito mediante TLS/SSL.      |

---

## RQNF003 - Disponibilidad

| **Fuente**     | Medición del tiempo de operatividad del sistema.                                          |
|-----------------|------------------------------------------------------------------------------------------|
| **Versión**     | 1.0                                                                                     |
| **Plataforma**  | En operación normal. Garantía de acceso casi constante.                                  |
| **Respuesta**   | Mantener un tiempo de operatividad del 99.9%.                                            |

---

## RQNF004 - Escalabilidad

| **Fuente**     | Pruebas de rendimiento con diferentes volúmenes de datos.                                 |
|-----------------|------------------------------------------------------------------------------------------|
| **Versión**     | 1.0                                                                                     |
| **Sistema**     | En operación normal. Soporta grandes volúmenes de datos.                                |
| **Respuesta**   | Diseñado para crecimiento horizontal y vertical sin sacrificar rendimiento.             |

---

## RQNF005 - Recuperación ante Fallos

| **Fuente**     | Simulación de fallos y recuperación.                                                     |
|-----------------|------------------------------------------------------------------------------------------|
| **Versión**     | 1.0                                                                                     |
| **Sistema**     | En operación normal. Garantía de restauración ante desastres.                           |
| **Respuesta**   | Copias de seguridad automáticas diarias y plan de recuperación en menos de dos horas.   |

---

## RQNF006 - Interoperabilidad

| **Fuente**     | Integración con sistemas externos.                                                       |
|-----------------|------------------------------------------------------------------------------------------|
| **Versión**     | 1.0                                                                                     |
| **Sistema**     | En operación normal. Integración con servicios como CRM y ATS.                          |
| **Respuesta**   | Uso de APIs estándar como REST o GraphQL.                                               |

---

## RQNF007 - Accesibilidad

| **Fuente**     | Pruebas de accesibilidad con estándares WCAG 2.1.                                        |
|-----------------|------------------------------------------------------------------------------------------|
| **Versión**     | 1.0                                                                                     |
| **Interfaz**    | En operación normal. Cumple con requisitos para personas con discapacidades.            |
| **Respuesta**   | Compatible con lectores de pantalla, contraste adecuado y navegación por teclado.       |

---

# Escenarios de Calidad

## Tiempo de Respuesta

| **Estímulo**    | Cuando 1,000 usuarios acceden simultáneamente a la plataforma, la página debe cargar en menos de 3 segundos. |
|------------------|-------------------------------------------------------------------------------------------------------------|
| **Respuesta**    | El tiempo de carga no debe exceder los 3 segundos en un entorno normal.                                      |

---

## Seguridad de Datos

| **Estímulo**    | Si un usuario introduce información sensible, esta debe ser cifrada inmediatamente tanto en tránsito como en reposo. |
|------------------|---------------------------------------------------------------------------------------------------------------------|
| **Respuesta**    | Los datos deben cumplir con los estándares RGPD y utilizar cifrado TLS/SSL siempre.                                 |

---

## Disponibilidad

| **Estímulo**    | En caso de un incremento del tráfico del 50% durante horas pico, el sistema debe permanecer disponible el 99.9% del tiempo. |
|------------------|----------------------------------------------------------------------------------------------------------------------------|
| **Respuesta**    | La plataforma debe garantizar disponibilidad casi constante en cualquier situación.                                         |

---

## Escalabilidad

| **Estímulo**    | Si el sistema recibe una carga creciente de usuarios y datos, debe adaptarse horizontal y verticalmente sin reducir el rendimiento. |
|------------------|-----------------------------------------------------------------------------------------------------------------------------|
| **Respuesta**    | El sistema debe manejar expansiones sin comprometer la velocidad de respuesta.                                             |

---

## Recuperación ante Fallos

| **Estímulo**    | En caso de una interrupción repentina del servicio, la plataforma debe restaurarse completamente en menos de 2 horas. |
|------------------|----------------------------------------------------------------------------------------------------------------------|
| **Respuesta**    | Debe existir un plan de recuperación y respaldo automático diario.                                                  |

---

## Interoperabilidad

| **Estímulo**    | Cuando se conecta un nuevo sistema CRM externo, la integración debe completarse sin conflictos mediante APIs estándar. |
|------------------|-----------------------------------------------------------------------------------------------------------------------|
| **Respuesta**    | Las integraciones deben ser rápidas y compatibles con REST o GraphQL.                                               |

---

## Accesibilidad

| **Estímulo**    | Si un usuario con discapacidades utiliza la plataforma, esta debe permitir la navegación con teclado y ser compatible con lectores de pantalla. |
|------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **Respuesta**    | Cumplir con los estándares WCAG 2.1 para accesibilidad web.                                                                     |


# 5.5 Escenarios de Calidad


## Escenarios propuestos

- **Tiempo de Respuesta**
  - **Estímulo:** Cuando 1,000 usuarios acceden simultáneamente a la plataforma.
  - **Respuesta esperada:** El tiempo de carga de las páginas no debe superar los 3 segundos en condiciones normales.
  - **Medición:** Pruebas de carga y rendimiento periódicas para asegurar la rapidez.

- **Seguridad de Datos**
  - **Estímulo:** Si un usuario introduce información sensible en un formulario o inicia sesión.
  - **Respuesta esperada:** La información debe cifrarse inmediatamente en tránsito (TLS/SSL) y en reposo (AES).
  - **Medición:** Auditorías de cumplimiento de estándares internacionales como RGPD cada trimestre.

- **Disponibilidad**
  - **Estímulo:** Incremento del tráfico del 50% durante horas pico.
  - **Respuesta esperada:** El sistema debe mantener una disponibilidad del 99.9% sin interrupciones.
  - **Medición:** Monitoreo continuo de la plataforma con herramientas como AWS CloudWatch.

- **Escalabilidad**
  - **Estímulo:** Aumento de usuarios activos y volumen de datos en un 30% mensual.
  - **Respuesta esperada:** El sistema debe adaptarse mediante escalabilidad horizontal y vertical sin pérdida de rendimiento.
  - **Medición:** Pruebas mensuales de capacidad y auditorías de infraestructura.

- **Recuperación ante Fallos**
  - **Estímulo:** Ocurre una interrupción inesperada del servicio (ej.: falla de hardware).
  - **Respuesta esperada:** La plataforma debe restaurarse completamente en menos de 2 horas utilizando respaldos automáticos diarios.
  - **Medición:** Simulación de fallos y tiempos de recuperación cada dos meses.

- **Accesibilidad**
  - **Estímulo:** Un usuario con discapacidades visuales utiliza la plataforma.
  - **Respuesta esperada:** El sistema debe permitir navegación por teclado y ser compatible con lectores de pantalla según WCAG 2.1.
  - **Medición:** Auditorías bimensuales con herramientas de accesibilidad como Lighthouse.

---

# 5.6 Árbol de Utilidad del Sistema


## Estructura

- **Raíz (Objetivo General):**  
  Garantizar una plataforma confiable, accesible y escalable que ofrezca una experiencia de usuario óptima.

- **Rendimiento**
  - Tiempo de respuesta (< 3 segundos).
  - Soporte para más de 1,000 usuarios concurrentes.

- **Disponibilidad**
  - Garantía del 99.9% de tiempo operativo.
  - Mecanismos de recuperación ante fallos en menos de 2 horas.

- **Escalabilidad**
  - Crecimiento horizontal (nuevos servidores) y vertical (mejora de hardware).
  - Adaptación al aumento de usuarios y datos sin comprometer rendimiento.

- **Seguridad**
  - Cumplimiento del RGPD y normativas internacionales.
  - Autenticación multifactor y cifrado TLS/SSL.

- **Accesibilidad**
  - Compatibilidad con estándares WCAG 2.1.
  - Soporte para usuarios con discapacidades.

- **Interoperabilidad**
  - Integración con sistemas externos mediante APIs REST/GraphQL.

## Visualización del Árbol

![Árbol de Utilidad del Sistema][![Captura-de-pantalla-2024-11-25-184619.png](https://i.postimg.cc/qRdrNk28/Captura-de-pantalla-2024-11-25-184619.png)](https://postimg.cc/CZJXtpP1)

# 5.7 Otros

A continuación, se describen requisitos no funcionales que no encajan directamente en atributos de calidad, pero que son esenciales para el correcto funcionamiento y operación del sistema.

- **RNQF019**: La plataforma debe cumplir con todas las normativas legales locales e internacionales aplicables al sector. *(Cumplimiento normativo)*  
- **RNQF020**: Debe garantizarse que los costos de operación y mantenimiento no excedan el presupuesto establecido durante el primer año. *(Restricción presupuestaria)*  
- **RNQF021**: Los procesos de implementación del sistema deben ser compatibles con metodologías ágiles para facilitar la iteración y mejora continua. *(Compatibilidad con metodologías)*  
- **RNQF022**: Todo cambio en la plataforma debe ser documentado detalladamente en un repositorio centralizado accesible a los equipos técnicos. *(Documentación)*  
- **RNQF023**: El sistema debe garantizar la integridad de los datos en caso de cortes inesperados de energía o fallos en el hardware. *(Integridad de datos)*  
- **RNQF024**: Los componentes del sistema deben ser compatibles con librerías y frameworks estándar del mercado, para reducir costos de integración. *(Interoperabilidad técnica)*  
- **RNQF025**: Debe incluirse un entorno de prueba robusto que permita validar nuevas funcionalidades sin afectar el entorno de producción. *(Entorno de pruebas)*  
