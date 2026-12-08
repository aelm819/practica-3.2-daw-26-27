# practica-3.2-daw-26-27

## 1.4 Entregables

**Repositorio de GitHub:** [aelm819/practica-3.2-daw-26-27](https://github.com/aelm819/practica-3.2-daw-26-27)

**Documento técnico en Markdown:** [README.md](https://github.com/aelm819/practica-3.2-daw-26-27/blob/main/README.md)

### Configuración de Docker Compose

El archivo `docker-compose.yml` define estos servicios:

| Servicio | Función |
| --- | --- |
| `mariadb` | Base de datos MariaDB. Usa variables de entorno, una comprobación de salud y el volumen persistente `mariadb_data`. |
| `db-init` | Espera a que MariaDB esté saludable y crea la base de datos y el usuario de WordPress con sus permisos. Es un servicio de ejecución única. |
| `wordpress` | WordPress con PHP-FPM. Se conecta a MariaDB mediante las variables `WORDPRESS_DB_*` y conserva sus archivos en `wordpress_data`. |
| `phpmyadmin` | Interfaz PHP-FPM para administrar MariaDB; usa `PMA_HOST` y `PMA_PORT`. |
| `nginx` | Sirve WordPress en el puerto 8080 y phpMyAdmin en el 8081, y envía los scripts PHP a sus respectivos contenedores PHP-FPM. |
| `https-portal` | Publica el dominio de WordPress en los puertos 80 y 443, termina TLS y reenvía las peticiones a `nginx:8080`. En producción obtiene el certificado mediante Let's Encrypt. |

La red `backend-network` permite la comunicación entre la base de datos, WordPress y phpMyAdmin. La red `frontend-network` conecta las aplicaciones con nginx y el portal HTTPS. Los volúmenes `mariadb_data`, `wordpress_data`, `phpmyadmin_data` y `https_portal_data` persisten los datos de sus servicios.

Las variables están documentadas en [`env.example`](env.example). Para preparar la instancia, se copia a `.env` y se cambian las contraseñas de ejemplo por valores únicos. `.env` contiene secretos y está excluido del control de versiones.

### Puesta en producción

1. Se desplegó la aplicación en una instancia EC2 Ubuntu. La instancia utilizada tiene la IP pública `34.230.190.103`.
2. Se instaló Docker Engine y el complemento Docker Compose.
3. Se configuró el DNS del dominio `pruebaa.hopto.org` con un registro A hacia `34.230.190.103`. Para emitir y renovar el certificado, el dominio debe seguir apuntando a la instancia y los puertos TCP 80 y 443 deben estar permitidos en el grupo de seguridad de AWS.
4. Se configuró `WORDPRESS_DOMAIN=pruebaa.hopto.org` y `HTTPS_PORTAL_STAGE=production` en `.env`. El portal HTTPS publica solo WordPress; `phpmyadmin.local` no es un dominio público válido para un certificado.
5. Se validó Compose con `docker compose config --quiet` y se arrancaron los servicios con `docker compose up -d`.
6. Se comprobó que `https-portal` quedó saludable, que Let's Encrypt emitió el certificado y que el navegador abre el sitio con TLS válido.

### Evidencias

Las siguientes capturas documentan la instalación y las comprobaciones realizadas durante el despliegue:

![Instalación de Docker Engine y comprobación de Docker Compose y Buildx](img/Screenshot_20261208_090517.png)

*Instalación de Docker finalizada correctamente en la instancia EC2.*

![Descarga de las imágenes de MariaDB, WordPress, phpMyAdmin, nginx y https-portal](img/Screenshot_20261208_104931.png)

*Imágenes requeridas por el proyecto descargadas con `docker compose pull`.*

![Servicios MariaDB, WordPress, phpMyAdmin, nginx y https-portal iniciados](img/Screenshot_20261208_105248.png)

*Resultado de `docker compose up -d`: los contenedores de la aplicación quedan iniciados.*

![Pantalla de instalación de WordPress abierta mediante la IP pública y el puerto 8080](img/Screenshot_20261208_121940.png)

*WordPress accesible directamente por HTTP en `34.230.190.103:8080`.*

![Formulario de acceso de phpMyAdmin abierto mediante la IP pública y el puerto 8081](img/Screenshot_20261208_122024.png)

*phpMyAdmin accesible en `34.230.190.103:8081`; esta captura es HTTP, no HTTPS.*

![Pantalla de instalación de WordPress abierta en el dominio con HTTPS](img/Screenshot_20261208_123433.png)

*WordPress abierto en `https://pruebaa.hopto.org/` con TLS habilitado.*

Para repetir el despliegue:

```bash
cp -n env.example .env
# Editar .env: definir contraseñas seguras y un dominio propio con DNS A hacia la IP de EC2.
docker compose config --quiet
docker compose up -d
docker compose ps
```

### URLs comprobadas

- **WordPress con HTTPS:** [https://pruebaa.hopto.org/](https://pruebaa.hopto.org/). El certificado TLS es válido; WordPress muestra la pantalla de instalación inicial, que queda pendiente de completar.
- **phpMyAdmin:** [http://34.230.190.103:8081/](http://34.230.190.103:8081/). En esta configuración se sirve por HTTP, no por HTTPS. Para un entorno de producción, se recomienda limitar el acceso a este puerto o publicarlo bajo un dominio con TLS.

Los puertos 8080 y 8081 también están publicados por nginx para acceso directo. El acceso recomendado a WordPress es mediante el dominio HTTPS.
