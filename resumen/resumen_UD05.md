# UD 05. Redes y volúmenes en Docker

## 1. Introducción

Docker permite conectar contenedores entre sí y con el exterior mediante redes. También permite compartir y conservar datos mediante distintos tipos de montajes y volúmenes.

## 2. Redes en Docker

### 2.1. Redes predefinidas

Al instalar Docker en Linux se crean tres redes predefinidas que están siempre disponibles:

| Red      | Características                                                                                                   |
|:---------|:------------------------------------------------------------------------------------------------------------------|
| `bridge` | Red predeterminada. Los contenedores reciben su propia IP y utilizan la interfaz virtual `docker0` del anfitrión. |
| `host`   | El contenedor utiliza la configuración de red de la máquina anfitriona.                                           |
| `none`   | El contenedor no tiene acceso a otras redes; solo dispone de la interfaz de loopback.                             |

Para consultar la interfaz `docker0` en el anfitrión (si estoy en linux):

``` bash
ifconfig docker0
# o
ip a show docker0
```

### 2.2. Crear redes

Las redes propias permiten separar y aislar las comunicaciones entre grupos de contenedores, por ejemplo, entornos de pruebas y desarrollo.

``` bash
docker network create redtest
```

Al crear una red se genera una interfaz virtual en el anfitrión cuyo nombre comienza por `br-`, seguido de parte del identificador de la red.

Opciones destacadas de `docker network create`:

- `--internal`: crea una red interna y restringe el acceso desde el exterior.
- `--gateway`: establece la puerta de enlace.
- `--ip-range`: limita el rango de direcciones IP asignables.
- `--ipv6`: habilita IPv6.
- `--subnet`: define la subred mediante notación CIDR 

### 2.3. Consultar y eliminar redes

``` bash
docker network ls
docker network inspect ID_O_NOMBRE
docker network rm ID_O_NOMBRE
```

**Importante:** no se puede eliminar una red mientras haya contenedores en ejecución conectados a ella.

## 3. Conectar contenedores a redes

### 3.1. Al crear un contenedor

Se puede indicar la red con `--network`. Si no se especifica ninguna, se utiliza `bridge`.

``` bash
docker run -it --network redtest ubuntu /bin/bash
```

En una red Docker definida por el usuario, Docker proporciona DNS interno: los contenedores pueden localizarse usando su nombre como hostname.

Ejemplo:

``` bash
docker run -dit --network redtest --name prueba1 alpine
docker run -it --network redtest --name prueba2 alpine
```

Desde `prueba2` se puede probar la comunicación con:

``` bash
ping prueba1
```

También se puede asignar un alias DNS dentro de la red:

``` bash
docker run -it --network redtest \
  --network-alias miservidor \
  --name prueba3 alpine
```

En ese caso, los demás contenedores de la red pueden resolver el nombre `miservidor`.

> Si al crear el contenedor no se indica la red se unen a la red bridge predeterminada, donde Docker no proporciona resolución DNS automática, pero podrian comunicarse por ip .Se puede conectar después un contenedor a una red con `docker network connect`. 

### 3.2. Conectar y desconectar contenedores

Un contenedor puede pertenecer a más de una red. Para conectarlo o desconectarlo:

``` bash
docker network connect IDRED IDCONTENEDOR
docker network disconnect IDRED IDCONTENEDOR
```

Al conectar un contenedor también se pueden utilizar:

- `--alias`: añade un alias DNS para ese contenedor en la red.
- `--ip`: solicita una dirección IPv4 concreta.
- `--ip6`: solicita una dirección IPv6 concreta.

## 4. Persistencia de datos

Los datos almacenados únicamente en la capa escribible de un contenedor están vinculados a su ciclo de vida. Para conservarlos o compartirlos, Docker ofrece tres mecanismos principales:

| Mecanismo                        | Dónde se almacenan los datos                | Persistencia y uso                                                                                                                     |
|:---------------------------------|:--------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| **Bind mount** (`binding mount`) | En una ruta concreta del sistema anfitrión. | Permite montar archivos o directorios del anfitrión dentro del contenedor.                                                             |
| **Volumen Docker**               | En un área administrada por Docker.         | Se identifica por nombre y no exige conocer su ubicación física. Puede utilizar almacenamiento remoto mediante soluciones compatibles. |
| **tmpfs**                        | En memoria, no en disco.                    | No es persistente; puede ser útil para datos temporales o para operaciones de lectura/escritura rápidas.                               |

### 4.1. Bind mounts

Un bind mount vincula una ruta del anfitrión con una ruta del contenedor. Se configura al crear el contenedor y utiliza rutas absolutas.

Se puede declarar con `-v`:

``` bash
docker run -d -it --name appcontainer -v /home/alumno/target:/app nginx:latest
```

O con la sintaxis más explícita `--mount`:

``` bash
docker run -d -it --name appcontainer  --mount type=bind,source=/home/alumno/target,target=/app \
  nginx:latest
```

En ambos casos, `/home/alumno/target` del anfitrión queda montado en `/app` dentro del contenedor.

Características señaladas en el tema:

- La ruta del anfitrión puede ser cualquier ubicación del sistema.
- Varios contenedores pueden utilizar el mismo montaje.
- En Linux, el rendimiento suele ser similar al de los volúmenes Docker; en Windows y macOS puede ser inferior.
- Al montar sobre un directorio que ya contiene archivos, el montaje oculta temporalmente el contenido que había en ese directorio del contenedor.

### 4.2. Volúmenes Docker

Los volúmenes son áreas de almacenamiento administradas por Docker. Se identifican mediante un nombre, sin tener que especificar la ruta física del anfitrión.

Se pueden crear al lanzar un contenedor:

``` bash
docker run -d -it --name appcontainer   -v mivolumen:/app nginx:latest
```

O mediante `--mount`:

``` bash
docker run -d -it --name appcontainer --mount source=mivolumen,target=/app  nginx:latest
```

Si `mivolumen` no existe, Docker lo crea. Después queda montado en `/app`.

Comandos básicos de gestión:

``` bash
docker volume create mivolumen
docker volume ls
docker volume rm mivolumen
```

Para eliminar un volumen, los contenedores que lo utilizan deben estar parados.

**Poblado automático:** si se monta un volumen nuevo sobre un directorio del contenedor que ya contiene datos, Docker copia inicialmente ese contenido al volumen. Esto no se aplica del mismo modo a un volumen vacío creado previamente.

### 4.3. Volúmenes tmpfs

Los montajes `tmpfs` almacenan los datos en memoria. Por ello, no son persistentes. Solo funcionan en Linux y no se pueden compartir entre contenedores.

Se pueden crear con `--tmpfs`:

``` bash
docker run -d -it --tmpfs /app nginx
```

O con `--mount`:

``` bash
docker run -d -it   --mount type=tmpfs,destination=/app   nginx
```

Usos habituales:

- Guardar temporalmente archivos que no se quieren conservar en el contenedor ni en volúmenes.
- Almacenar datos sensibles que no deban persistir.
- Acelerar operaciones de lectura y escritura con datos temporales.

## 5. Copias de seguridad de volúmenes

Los volúmenes Docker permiten conservar los datos aunque se elimine el contenedor. También podemos realizar copias de seguridad utilizando un contenedor temporal que acceda al volumen y empaquete su contenido con `tar`.

Supongamos que `contenedor1` utiliza el volumen `misdatos`, montado en `/datos`.

**1. Detener el contenedor original**

```bash
docker stop contenedor1
```

Es recomendable detenerlo para evitar modificaciones durante la copia, especialmente si contiene una base de datos.

**2. Crear la copia de seguridad**

```bash
docker run --rm  --volumes-from contenedor1:ro  -v /home/alumno/backup:/backup   ubuntu   tar -C /datos -cvf /backup/copiaseguridad.tar .
```

El comando realiza las siguientes operaciones:

1. Crea un contenedor temporal basado en `ubuntu`.
2. `--volumes-from contenedor1:ro` permite acceder en modo de solo lectura a los volúmenes montados en el contenedor original.
3. `-v /home/alumno/backup:/backup` monta una carpeta del anfitrión para almacenar la copia.
4. `tar -C /datos -cvf /backup/copiaseguridad.tar .` empaqueta el contenido de `/datos` en un archivo TAR.
5. `--rm` elimina automáticamente el contenedor temporal cuando termina.

El archivo `copiaseguridad.tar` queda almacenado en la carpeta `backup` del anfitrión.

Esta técnica también permite restaurar los datos en otro volumen mediante un procedimiento inverso con `tar`.

## 6. Plugins de volúmenes

Docker permite ampliar sus posibilidades de almacenamiento mediante **plugins de volúmenes**. Estos permiten conectar los contenedores con sistemas de almacenamiento externos, como almacenamiento en red o servicios remotos.

Los plugins gestionados por Docker se distribuyen como imágenes especiales y pueden alojarse en Docker Hub o en registros privados.

Para instalarlos y administrarlos se utilizan comandos como:

```bash
docker plugin install nombre_plugin
docker plugin ls
docker plugin disable nombre_plugin
docker plugin remove nombre_plugin
```

Un ejemplo es el plugin `rclone`, que permite utilizar distintos sistemas de almacenamiento remoto como volúmenes Docker.

Una vez instalado un plugin, podemos crear un volumen indicando el controlador correspondiente:

```bash
docker volume create --driver nombre_driver nombre_volumen
```

Después podemos montar ese volumen en un contenedor:

```bash
docker run -it --mount type=volume,source=nombre_volumen,target=/datos ubuntu bash
```

## 7. Comandos esenciales: resumen

| Necesidad                        | Comando                                    |
|:---------------------------------|:-------------------------------------------|
| Listar redes                     | `docker network ls`                        |
| Consultar una red                | `docker network inspect RED`               |
| Crear una red                    | `docker network create RED`                |
| Eliminar una red                 | `docker network rm RED`                    |
| Crear un contenedor en una red   | `docker run --network RED ...`             |
| Conectar un contenedor a una red | `docker network connect RED CONTENEDOR`    |
| Desconectar un contenedor        | `docker network disconnect RED CONTENEDOR` |
| Crear un volumen                 | `docker volume create VOLUMEN`             |
| Listar volúmenes                 | `docker volume ls`                         |
| Eliminar un volumen              | `docker volume rm VOLUMEN`                 |

## 8. Ideas clave para recordar

- Docker dispone de tres redes predefinidas: `bridge`, `host` y `none`.
- Las redes definidas por el usuario permiten aislar contenedores y comunicarlos mediante nombres gracias al DNS interno de Docker.
- Un contenedor puede conectarse a varias redes.
- **Bind mount:** utiliza una ruta concreta del anfitrión.
- **Volumen Docker:** almacenamiento administrado por Docker e identificado por un nombre.
- **tmpfs:** almacenamiento temporal en memoria, sin persistencia.
- Los volúmenes pueden compartirse entre contenedores y es importante realizar copias de seguridad de los datos que contienen.
- `-v` es una sintaxis abreviada; `--mount` permite expresar el montaje de forma más explícita.

---

## 8. WSL2 y redes en Docker Desktop

Cuando utilizamos Docker Desktop en Windows con WSL2, debemos distinguir tres capas:

1. **Windows:** es el sistema anfitrión y gestiona las interfaces de red físicas.
2. **WSL2:** proporciona el entorno Linux desde el que podemos ejecutar comandos y herramientas como Docker.
3. **Docker Desktop:** ejecuta Docker Engine en su propio entorno Linux, donde se crean y gestionan las redes de los contenedores.

### Modos de red de WSL2

WSL2 permite configurar cómo se conecta Linux con Windows y con el exterior. Los principales modos son:

- **NAT:** modo predeterminado. WSL utiliza una red virtual propia y accede al exterior mediante traducción de direcciones de red.
- **Mirrored:** refleja las interfaces de red de Windows y mejora la comunicación entre ambos sistemas, especialmente mediante `localhost` y en determinados escenarios con VPN.
- **None:** desactiva la conectividad de red de WSL.
- **Bridged:** permitía conectar WSL mediante un puente virtual. Está obsoleto desde WSL 2.4.5.
- **VirtioProxy:** modo alternativo basado en VirtIO, disponible en versiones recientes de WSL.

El modo de red se configura en el archivo `.wslconfig`, situado en el directorio del usuario de Windows. Por ejemplo:
```powershell
code $env:USERPROFILE\.wslconfig
#ediar el archivo de configuracion
```

```ini
[wsl2]
networkingMode=mirrored
```
Para aplicar los cambios, ejecutamos desde PowerShell:

```powershell
wsl --shutdown
```

### Comprobar las redes

Desde WSL podemos consultar las interfaces y rutas de red mediante:

```bash
ip addr
ip route
```

Para consultar las redes gestionadas por Docker:

```bash
docker network ls
docker network inspect bridge
```
