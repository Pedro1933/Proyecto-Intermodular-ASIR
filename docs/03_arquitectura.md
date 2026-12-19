
# 3. Diseño de la arquitectura del sistema

## 3.1. Introducción

La arquitectura de Tuned define cómo se organizarán los diferentes componentes tecnológicos necesarios para el funcionamiento de la plataforma.

Se plantea una arquitectura web cliente-servidor, en la que los usuarios accederán al sistema mediante un navegador web y las operaciones se procesarán en un servidor central.

La información se almacenará en una base de datos, mientras que los archivos multimedia y documentos se gestionarán mediante un sistema de almacenamiento específico.

## 3.2. Modelo cliente-servidor

Tuned utilizará un modelo cliente-servidor compuesto por los siguientes elementos:

### Cliente

El cliente será el dispositivo desde el que el usuario accede a Tuned mediante un navegador web.

La interfaz permitirá registrarse, iniciar sesión, consultar perfiles, publicar anuncios, buscar músicos, comunicarse y gestionar las diferentes funcionalidades.

### Servidor web

El servidor web recibirá las peticiones de los usuarios y permitirá acceder a la aplicación mediante el protocolo HTTPS.

También se encargará de entregar los recursos necesarios para mostrar la interfaz.

### Servidor de aplicación

Será el encargado de procesar la lógica de negocio de Tuned.

Entre sus responsabilidades estarán:

- Gestionar los usuarios y sus permisos.
- Procesar las publicaciones.
- Realizar las búsquedas y filtros.
- Gestionar las conversaciones.
- Administrar las valoraciones.
- Registrar los acuerdos.
- Generar las notificaciones.

### Servidor de base de datos

Almacenará la información estructurada de la plataforma.

Se contemplan datos como usuarios, perfiles musicales, publicaciones, eventos, conversaciones, valoraciones y acuerdos.

### Almacenamiento de archivos

Permitirá almacenar fotografías, vídeos, documentos, partituras y otros archivos compartidos por los usuarios.

## 3.3. Esquema general de arquitectura

El funcionamiento general seguirá esta estructura:

```text
              USUARIOS
                  |
                  |
          Navegador web
                  |
                  |
             HTTPS
                  |
                  v
             SERVIDOR WEB
                  |
                  v
          SERVIDOR DE APLICACIÓN
             /           \
            /             \
           v               v
      BASE DE DATOS    ALMACENAMIENTO
                       DE ARCHIVOS
```

## 3.4. Organización por módulos

La aplicación se dividirá en módulos para facilitar su desarrollo y mantenimiento.

### Módulo de usuarios

Gestionará el registro, inicio de sesión, perfiles, roles y permisos.

### Módulo musical

Administrará los perfiles de músicos, instrumentos, estilos, formación, experiencia y acreditaciones.

### Módulo de publicaciones

Permitirá crear y administrar anuncios de eventos y solicitudes de colaboración.

### Módulo de búsqueda

Gestionará los filtros y consultas para localizar usuarios y publicaciones.

### Módulo geográfico

Permitirá representar las publicaciones en un mapa interactivo y consultar oportunidades según su ubicación.

### Módulo de comunicación

Gestionará los mensajes privados y el intercambio de archivos entre usuarios.

### Módulo de acuerdos

Permitirá registrar las condiciones pactadas entre músicos y clientes.

### Módulo de reputación

Administrará las puntuaciones, comentarios y medias de valoración.

### Módulo de notificaciones

Informará de los acontecimientos relevantes para cada usuario.

## 3.5. Arquitectura de red

La infraestructura deberá permitir que los usuarios accedan a la plataforma desde Internet de forma segura.

Se contemplan los siguientes elementos:

- Conexión a Internet.
- Resolución de nombres mediante DNS.
- Acceso a través de HTTPS.
- Servidor web.
- Servidor de aplicación.
- Base de datos protegida.
- Sistema de almacenamiento de archivos.
- Copias de seguridad.

La base de datos no deberá estar expuesta directamente a Internet. El acceso se realizará mediante los servicios autorizados de la aplicación.

## 3.6. Seguridad de la arquitectura

La arquitectura deberá incorporar medidas de seguridad desde su diseño.

Entre ellas se contemplan:

- Cifrado de las comunicaciones mediante HTTPS.
- Almacenamiento seguro de contraseñas mediante funciones de hash adecuadas.
- Control de acceso según roles y permisos.
- Protección de las sesiones de usuario.
- Validación de los datos recibidos.
- Restricción del acceso a la base de datos.
- Copias de seguridad periódicas.
- Protección de los archivos enviados por los usuarios.

## 3.7. Escalabilidad

La arquitectura se diseñará para permitir el crecimiento progresivo de Tuned.

En futuras ampliaciones se podrá aumentar la capacidad del servidor, separar servicios, incorporar almacenamiento externo y distribuir determinados componentes para soportar un mayor número de usuarios.

## 3.8. Conclusión

El modelo cliente-servidor y la separación de funcionalidades en módulos permitirán organizar Tuned de forma estructurada.

Esta arquitectura servirá como base para definir posteriormente la infraestructura física o virtual, los servicios de red, la base de datos y los mecanismos de seguridad.
```

**Importante:** en este apartado estamos definiendo una arquitectura propuesta, no afirmando que ya hayamos instalado todos esos servicios. Más adelante elegiremos tecnologías concretas y justificaremos por qué utilizarlas.

Cuando hayas creado y guardado `03_arquitectura.md`, dime «listo».
