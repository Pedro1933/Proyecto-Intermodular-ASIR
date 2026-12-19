
# 2. Análisis de requisitos

## 2.1. Introducción

En este apartado se identifican y describen los requisitos que deberá cumplir Tuned para ofrecer sus funcionalidades principales.

Los requisitos permiten establecer las necesidades de los usuarios y las condiciones que deberá satisfacer la plataforma durante su desarrollo.

Se diferencian dos grandes grupos: requisitos funcionales y requisitos no funcionales.

## 2.2. Requisitos funcionales

Los requisitos funcionales describen las operaciones que podrá realizar el sistema.

### RF-01. Registro de usuarios

El sistema permitirá crear cuentas de usuario mediante un formulario de registro.

### RF-02. Inicio de sesión

Los usuarios registrados podrán acceder a la plataforma mediante sus credenciales.

### RF-03. Gestión del perfil

Los usuarios podrán consultar, modificar y completar su información personal.

### RF-04. Perfiles musicales

Los músicos podrán incluir en su perfil:

- Instrumento principal y secundarios.
- Especialidades y estilos musicales.
- Formación académica y musical.
- Experiencia profesional.
- Actuaciones y conciertos.
- Fotografías, vídeos y grabaciones.

### RF-05. Acreditaciones

El sistema permitirá aportar documentación para verificar determinados datos de formación o experiencia musical.

### RF-06. Publicación de eventos

Los clientes podrán publicar eventos indicando fecha, ubicación, tipo de evento, músicos necesarios y condiciones de la actuación.

### RF-07. Búsqueda de colaboradores

Los músicos podrán publicar solicitudes para encontrar instrumentistas y formar agrupaciones musicales.

### RF-08. Búsqueda y filtrado

La plataforma permitirá localizar usuarios y publicaciones mediante filtros como:

- Instrumento.
- Especialidad musical.
- Estilo musical.
- Ubicación.
- Disponibilidad.

### RF-09. Mapa interactivo

El sistema mostrará las publicaciones en un mapa mediante dos tipos de marcadores:

- Morado: solicitudes de clientes que buscan músicos.
- Verde: solicitudes de músicos que buscan colaboradores.

### RF-10. Mensajería privada

Los usuarios podrán comunicarse mediante un chat privado.

### RF-11. Envío de archivos

El sistema permitirá compartir archivos como fotografías, vídeos, partituras y documentos, de acuerdo con los límites establecidos.

### RF-12. Negociación

Los usuarios podrán negociar directamente las condiciones económicas y organizativas de una contratación o colaboración.

### RF-13. Confirmación de acuerdos

La plataforma permitirá registrar las condiciones acordadas, incluyendo fecha, horario, ubicación, precio, duración y ensayos.

### RF-14. Registro de acuerdos

Los participantes podrán consultar y descargar un registro de la conversación y de las condiciones confirmadas.

### RF-15. Sistema de valoraciones

Los músicos y clientes podrán valorarse mutuamente después de una colaboración o contratación.

### RF-16. Comentarios

Los usuarios podrán acompañar sus puntuaciones con comentarios escritos.

### RF-17. Reputación

Los perfiles mostrarán la puntuación media, el número de valoraciones y el historial de opiniones recibidas.

### RF-18. Notificaciones

El sistema notificará a los usuarios los nuevos mensajes, solicitudes, propuestas y valoraciones.

### RF-19. Gestión de publicaciones

Los usuarios podrán editar, pausar o eliminar sus propias publicaciones.

### RF-20. Tipos de cuenta

El sistema permitirá utilizar Tuned como músico, cliente o mediante ambas modalidades.

## 2.3. Requisitos no funcionales

Los requisitos no funcionales establecen las condiciones de calidad y funcionamiento que deberá cumplir la plataforma.

### RNF-01. Usabilidad

La interfaz deberá ser intuitiva y facilitar la navegación a usuarios con diferentes niveles de conocimientos tecnológicos.

### RNF-02. Accesibilidad

La plataforma deberá presentar una estructura clara, textos legibles y elementos de navegación comprensibles.

### RNF-03. Seguridad

El sistema deberá proteger las cuentas, las credenciales y la información privada de los usuarios.

### RNF-04. Control de acceso

Cada usuario únicamente podrá modificar la información y las publicaciones sobre las que tenga permisos.

### RNF-05. Privacidad

Los datos personales y las conversaciones privadas deberán estar protegidos frente a accesos no autorizados.

### RNF-06. Rendimiento

Las operaciones habituales, como consultar perfiles, buscar publicaciones y navegar por la plataforma, deberán realizarse con tiempos de respuesta adecuados.

### RNF-07. Compatibilidad

La plataforma deberá poder utilizarse desde navegadores web actuales y adaptarse a diferentes tamaños de pantalla.

### RNF-08. Escalabilidad

La arquitectura deberá permitir aumentar el número de usuarios y ampliar el ámbito geográfico del servicio.

### RNF-09. Disponibilidad

El servicio deberá estar diseñado para ofrecer acceso estable y reducir las interrupciones.

### RNF-10. Mantenimiento

La estructura del sistema deberá facilitar futuras modificaciones, actualizaciones y ampliaciones.

## 2.4. Restricciones iniciales

Para delimitar el alcance de la primera versión se establecen las siguientes restricciones:

- El proyecto tendrá inicialmente un ámbito geográfico limitado.
- No se integrará una pasarela de pago propia.
- Los precios se negociarán directamente entre los usuarios.
- Las acreditaciones dependerán de la documentación aportada y del proceso de verificación que se implemente.
- Las funcionalidades avanzadas podrán incorporarse progresivamente en futuras versiones.

## 2.5. Resumen

Los requisitos definidos establecen las funcionalidades y condiciones principales que deberá cumplir Tuned.

Esta especificación servirá como base para diseñar la arquitectura tecnológica, seleccionar las herramientas necesarias y planificar las diferentes fases de desarrollo.
