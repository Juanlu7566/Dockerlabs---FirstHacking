# DockerLabs · FirstHacking

En este laboratorio identifiqué una copia de vsftpd con una puerta trasera. La evidencia fue el cambio entre dos escaneos y la confirmación de que la sesión remota tenía privilegios de root.

## 1. Despliegue y conectividad

Desde la carpeta con el paquete del reto y el script de DockerLabs inicié el contenedor.

```bash
bash auto_deploy.sh firsthacking.tar
```

![Despliegue de FirstHacking y dirección IP asignada](capturas/01-despliegue.png)

En otra terminal comprobé la conectividad. Si el despliegue asigna otra IP, sustituye la del ejemplo.

```bash
ping -c 4 172.17.0.2
```

El resultado fue de cuatro paquetes enviados, cuatro recibidos y un 0 % de pérdida.

![Comprobación de conectividad mediante ping](capturas/02-conectividad.png)

## 2. Reconocimiento del servicio FTP

Escaneé todos los puertos TCP con detección de versiones y los scripts predeterminados de Nmap. Guardé la salida en el archivo `escaneo`.

```bash
nmap -sVC -p- 172.17.0.2 -oN escaneo
```

| Puerto | Estado | Servicio | Versión detectada |
| --- | --- | --- | --- |
| 21/tcp | Abierto | FTP | vsftpd 2.3.4 |

![El primer escaneo muestra vsftpd 2.3.4](capturas/03-escaneo-inicial.png)

## 3. Comparación de escaneos

La versión detectada me llevó a investigar la puerta trasera asociada a `CVE-2011-2523`, que afectó a una copia manipulada de vsftpd 2.3.4. El número de versión por sí solo sirve como pista, ya que el problema estaba en el paquete alterado.

Tras la prueba en FTP, repetí el escaneo. Además de `21/tcp`, apareció `6200/tcp`. Nmap mostró la etiqueta provisional `lm-x?` y recibió respuestas de una shell. La comprobación de la sesión permitió confirmar qué había detrás de ese puerto.

![El segundo escaneo muestra un puerto TCP adicional](capturas/04-segundo-escaneo.png)

## 4. Confirmación de privilegios

Dentro de la sesión remota comprobé la identidad.

```bash
whoami
id
```

`whoami` devolvió `root` e `id` devolvió `uid=0(root) gid=0(root) groups=0(root)`. La puerta trasera dio acceso con privilegios de administrador desde el inicio.

![Salida de whoami e id en la sesión remota](capturas/05-identidad-root.png)

## Mitigaciones

- Sustituir cualquier instalación afectada por un paquete verificado procedente de un repositorio de confianza.
- Restringir el acceso al servicio FTP e investigar puertos en escucha inesperados.
- Ante un acceso confirmado como root, aislar el sistema y reconstruirlo desde una imagen de confianza.
