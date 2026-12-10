# Actividad práctica: Mejora, optimización y publicación de una imagen Docker con Apache y PHP

## 1. Situación inicial: construir y comprobar la imagen original

Realiza la actividad práctica **UD 04. Caso práctico 02 - Apache 2 con PHP desde Alpine**. Tienes el enunciado y los ficheros necesarios en este [enlace](https://github.com/msolds/CursoIntroduccionADocker/tree/main/FuentesCurso/UD%2004.%20Gestion%20de%20imagenes%20en%20Docker).

Debes comprobar que funciona correctamente antes de comenzar las modificaciones.

### Construcción de la imagen original

Para conservar la imagen inicial y poder compararla con la versión mejorada, construye la imagen utilizando la etiqueta `v1`.

Utiliza el siguiente formato:

```bash
docker build -t nombreusuario/apache-php:v1 .
```

Comprueba que la imagen se ha creado correctamente:

```bash
docker images
```

Inicia un contenedor a partir de ella:

```bash
docker run -d --name apache-php-v1 -p 8080:80 nombreusuario/apache-php:v1
```

Accede desde el navegador a:

```text
http://localhost:8080/index.php
```

Comprueba que el servidor web funciona correctamente.

**Importante:** Esta imagen representa la versión original del proyecto. No debes modificar su etiqueta ni reconstruirla con `v1`. Todas las mejoras se realizarán sobre el Dockerfile y se construirán utilizando una etiqueta diferente: `v2`.

---

## 2. Tarea de optimización y mejora de la imagen

Has recibido el encargo de mantener la imagen Docker anterior.

El Dockerfile original funciona, pero presenta algunos aspectos mejorables relacionados con la optimización, la seguridad, la organización y el mantenimiento de las imágenes.

Tu trabajo consiste en revisar el Dockerfile, aplicar las mejoras estudiadas en clase y construir una nueva versión de la imagen para publicarla posteriormente en tu cuenta de Docker Hub.

**A partir de este momento, trabaja sobre el Dockerfile para preparar la versión mejorada. La imagen original `v1` debe permanecer sin modificaciones.**

### Tarea 1. Sustituir instrucciones obsoletas e incorporar metadatos

En Dockerfiles antiguos se utilizaba la instrucción `MAINTAINER` para indicar quién había creado la imagen. Esta instrucción está obsoleta y se recomienda utilizar `LABEL`.

Incorpora al Dockerfile metadatos que permitan identificar:

- El autor de la imagen.
- La versión de la imagen.
- Una descripción del servidor web.

Corrige además el warning que aparece durante la construcción de la imagen original.

**Pista:** Revisa la sintaxis utilizada en `CMD`. Docker recomienda la sintaxis exec (JSON) frente a la sintaxis shell para evitar problemas relacionados con la transmisión y gestión de señales del sistema operativo.

**Comprobación:** Cuando construyas la nueva imagen, revisa los mensajes que muestra Docker. Utiliza `docker image inspect` para localizar los metadatos incorporados a la imagen.

### Tarea 2. Optimizar la instalación de paquetes

Modifica la instrucción de instalación de paquetes para evitar conservar la caché de paquetes innecesaria.

**Información que debes tener en cuenta:**

- Alpine utiliza el gestor de paquetes `apk`.
- La opción `--no-cache` permite realizar la instalación sin conservar la caché local de paquetes.
- Agrupar operaciones relacionadas puede ayudar a reducir las capas generadas.

### Tarea 3. Incorporar variables de entorno

Añade una variable de entorno denominada `APP_ENV` con el valor `production`.

Después, crea un contenedor a partir de tu nueva imagen y comprueba que la variable está disponible en su interior.

**Información que debes tener en cuenta:**

- `ENV` define variables de entorno disponibles en los contenedores creados a partir de la imagen.
- `ARG` permite definir variables utilizadas durante la construcción.
- No debes utilizar variables de entorno para almacenar contraseñas, claves privadas u otros datos sensibles.

### Tarea 4. Revisar las instrucciones COPY y ADD

En el Dockerfile original aparecen instrucciones `ADD`. Revisa estas instrucciones y realiza las modificaciones necesarias.

**Información que debes tener en cuenta:**

- `COPY` permite copiar archivos y directorios desde el contexto de construcción.
- `ADD` incorpora funcionalidades adicionales, como descargar archivos desde una URL o extraer determinados archivos comprimidos.
- Se recomienda utilizar `COPY` para las copias habituales de archivos locales y reservar `ADD` para los casos en los que necesitemos sus funcionalidades adicionales.

### Tarea 5. Incorporar un archivo .dockerignore

Crea un archivo llamado `.dockerignore` en el directorio del proyecto.

Debe excluir, como mínimo, los siguientes elementos:

```text
.git
.env
*.log
```

**Información que debes tener en cuenta:**

- `.dockerignore` permite excluir archivos y directorios del contexto de construcción.
- Los archivos excluidos no estarán disponibles para las instrucciones `COPY` y `ADD` que utilicen ese contexto.
- Evitar incluir archivos innecesarios ayuda a reducir el contexto de construcción y mejora la seguridad.

### Tarea 6. Incorporar una comprobación de funcionamiento

Un contenedor puede aparecer como `running` aunque el servidor web no esté respondiendo correctamente.

Investiga la instrucción `HEALTHCHECK` e incorpórala al Dockerfile para comprobar que Apache está funcionando.

Configura los siguientes aspectos:

- Intervalo entre comprobaciones.
- Tiempo máximo de espera.
- Número de intentos fallidos.
- Comando que comprobará la respuesta del servidor.

**Información que debes tener en cuenta:**

- `HEALTHCHECK` permite comprobar el estado de una aplicación dentro de un contenedor.
- El programa utilizado para realizar la comprobación debe estar instalado en la imagen.
- Puedes utilizar una petición HTTP a `localhost` para comprobar que Apache responde.
- Docker muestra estados como `starting`, `healthy` y `unhealthy`.

Comprueba el estado del contenedor mediante:

```bash
docker ps
docker inspect nombre_contenedor
```

---

## 3. Construcción y comparación de imágenes

### Tarea 7. Construir la nueva versión

Una vez realizadas las modificaciones, construye una nueva imagen utilizando la etiqueta `v2`.

Utiliza el siguiente formato:

```bash
docker build -t nombreusuario/apache-php:v2 .
```

**No utilices la etiqueta `v1` para esta construcción.** Debes conservar la imagen original para poder compararlas.

Realiza las siguientes comprobaciones:

1. Consulta las imágenes almacenadas localmente.
2. Compara el tamaño de ambas imágenes.
3. Consulta el historial de construcción.
4. Inspecciona la configuración de la nueva imagen.
5. Comprueba los metadatos incorporados.
6. Comprueba que la variable de entorno está disponible.

Puedes utilizar los siguientes comandos:

```bash
docker images
docker history nombreusuario/apache-php:v1
docker history nombreusuario/apache-php:v2
docker image inspect nombreusuario/apache-php:v2
```

Comprueba también que puedes iniciar un contenedor con la nueva imagen y acceder al servidor web desde el navegador.

Por ejemplo:

```bash
docker run -d --name apache-php-v2 -p 8081:80 nombreusuario/apache-php:v2
```

Accede a `http://localhost:8081` y comprueba que Apache responde correctamente.

Recuerda que los dos contenedores utilizan puertos diferentes para poder ejecutarse simultáneamente.

### Tarea 8. Publicar la imagen en Docker Hub

La empresa quiere compartir la nueva imagen para que otros técnicos puedan utilizarla sin tener que construirla desde cero.

Para ello, debes publicarla en Docker Hub.

**Pasos que debes realizar:**

1. Accede a [Docker Hub](https://hub.docker.com/) y crea una cuenta si todavía no tienes una.
2. Crea un repositorio público llamado `apache-php`.
3. Inicia sesión desde la terminal:

   ```bash
   docker login
   ```

4. Comprueba que tu imagen tiene el nombre y la etiqueta adecuados. Debe seguir este formato:

   ```text
   nombreusuario/apache-php:v2
   ```

5. Si tu imagen tiene otro nombre, utiliza `docker tag` para asignarle el nombre del repositorio. Por ejemplo:

   ```bash
   docker tag imagen_origen nombreusuario/apache-php:v2
   ```

6. Sube la imagen a Docker Hub:

   ```bash
   docker push nombreusuario/apache-php:v2
   ```

7. Accede de nuevo a Docker Hub y comprueba que la imagen aparece publicada.
8. Comprueba que puede descargarse utilizando:

   ```bash
   docker pull nombreusuario/apache-php:v2
   ```

**Información que debes tener en cuenta:**

- Docker Hub es un registro remoto donde se pueden almacenar y compartir imágenes.
- `docker login` permite autenticarse.
- `docker tag` asigna un nombre y una etiqueta a una imagen.
- `docker push` sube una imagen al registro.
- `docker pull` descarga una imagen desde el registro.
- El nombre debe coincidir con el usuario y el repositorio de Docker Hub.
- No incluyas contraseñas, tokens ni otras credenciales en las capturas o en los ficheros que entregues.

---

## 4. Entrega de la actividad

Entrega un documento PDF que incluya:

1. El Dockerfile original utilizado para construir la imagen `v1`.
2. El Dockerfile modificado para construir la imagen `v2`.
3. El archivo `.dockerignore`.
4. Las comprobaciones de funcionamiento de ambas versiones.
5. Las evidencias de las mejoras realizadas:
   - Metadatos de la imagen.
   - Variable de entorno.
   - Estado de salud del contenedor.
   - Comparación de tamaño e historial de las imágenes.
6. La evidencia de publicación de la imagen `v2` en Docker Hub, incluyendo el enlace al repositorio público.

Las capturas deben permitir identificar claramente cada apartado y demostrar que las operaciones se han realizado correctamente.

**Importante:** Debes conservar las dos versiones durante toda la actividad. La etiqueta `v1` identifica la imagen original y la etiqueta `v2` identifica la imagen mejorada.