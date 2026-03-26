# Opción recomendada: instalar Bagisto con Docker Compose

## 1) Requisitos

Necesitas tener instalado en tu host:

* **Docker**
* **Docker Compose**
* **Git**

Bagisto oficialmente soporta instalación con Docker y también con Composer. ([Bagisto][1])

---

## 2) Clona el entorno Docker oficial

```bash
git clone https://github.com/bagisto/bagisto-docker.git
cd bagisto-docker
```

Bagisto documenta este repositorio como la base para levantarlo con Docker Compose. ([Bagisto][1])

---

## 3) Revisa el `docker-compose.yml`

Normalmente verás servicios parecidos a estos:

* `bagisto-php-apache`
* `bagisto-mysql`
* `bagisto-phpmyadmin`

Y quizás otros dependiendo de la versión.

---

## 4) Ajusta puertos si hace falta

Si tu host ya usa el puerto **80**, cámbialo por otro como **8080**.

Busca algo así:

```yaml
ports:
  - "80:80"
```

Y cámbialo por:

```yaml
ports:
  - "8080:80"
```

Así entrarás luego por:

```txt
http://localhost:8080
```

---

## 5) Ejecuta el setup inicial

La guía oficial indica correr:

```bash
sh setup.sh
```

Ese script normalmente:

* construye las imágenes
* instala dependencias
* prepara el entorno
* deja los contenedores listos

Esto está documentado por Bagisto como el flujo recomendado para Docker Compose. ([Bagisto][1])

---

## 6) Levanta los contenedores

Si no quedaron levantados automáticamente:

```bash
docker compose up -d
```

---

## 7) Accede a Bagisto

Abre en tu navegador:

```txt
http://localhost
```

o si cambiaste puerto:

```txt
http://localhost:8080
```

Panel admin:

```txt
http://localhost/admin
```

Bagisto también documenta el acceso al admin en `/admin`. ([Bagisto][1])

---

## 8) Si te pide instalación dentro del contenedor

A veces necesitas entrar al contenedor PHP y ejecutar el instalador manualmente.

Primero mira los contenedores:

```bash
docker ps
```

Luego entra al contenedor principal (el nombre puede variar):

```bash
docker exec -it bagisto-php-apache bash
```

Y dentro ejecuta:

```bash
php artisan bagisto:install
```

Ese es el comando oficial de instalación de Bagisto. ([Bagisto][1])

---

## 9) Si no carga imágenes o assets

Ejecuta dentro del contenedor:

```bash
php artisan storage:link
php artisan optimize:clear
```

Y revisa tu `.env`:

```env
APP_URL=http://localhost:8080
```

> Si usas otro puerto o dominio, **APP_URL debe coincidir exactamente**.

La documentación oficial menciona que los problemas de imágenes y assets suelen venir de `APP_URL` o del `storage:link`. ([Bagisto][1])

---

---

## Opción 2: instalar Bagisto sin Docker (Composer)

Esta opción sirve si quieres correrlo “más directo” en tu host Linux.

## 1) Requisitos oficiales

Bagisto pide como base:

* **PHP 8.2+**
* **Composer 2.5+**
* **MySQL 8.0.32+**
* Apache o Nginx

Eso aparece en la guía oficial actual. ([Bagisto][1])

---

## 2) Crear el proyecto

```bash
composer create-project bagisto/bagisto my-bagisto-store
cd my-bagisto-store
```

---

## 3) Configurar `.env`

Copia el archivo de entorno si hace falta:

```bash
cp .env.example .env
php artisan key:generate
```

Luego edita esto:

```env
APP_NAME=Bagisto
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=bagisto
DB_USERNAME=root
DB_PASSWORD=tu_password
```

---

## 4) Crea la base de datos en MySQL

En MySQL:

```sql
CREATE DATABASE bagisto CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

---

## 5) Instala Bagisto

```bash
php artisan bagisto:install
```

Ese comando te va guiando para:

* base de datos
* configuración básica
* usuario administrador

---

## 6) Corre el servidor

```bash
php artisan serve
```

Y abres:

```txt
http://localhost:8000
```

Eso también está alineado con la guía oficial. ([Bagisto][1])

---

## Para producción real (importante)

Si vas a ponerlo en un VPS o servidor real:

## Nunca lo sirvas desde la raíz del proyecto

Debes apuntar el servidor web a:

```txt
/public
```

No a la carpeta principal del proyecto.

Bagisto lo recalca en su documentación de despliegue porque si no expones archivos sensibles. ([Bagisto][2])

---

## Ejemplo de Nginx para producción

Tu `root` debe verse así:

```nginx
root /ruta/a/tu-bagisto/public;
```

Y la parte importante:

```nginx
location / {
    try_files $uri $uri/ /index.php?$query_string;
}
```

Esto está basado en la configuración oficial de despliegue de Bagisto. ([Bagisto][2])

---

## Qué te recomiendo a ti específicamente

Por lo que vienes haciendo con Docker y Laravel, **yo te diría**:

## Usa esta ruta

1. **Instalar Bagisto con Docker Compose**
2. Probar localmente en tu host
3. Luego montarlo en:

   * **VPS Ubuntu + Nginx + Docker**
   * o **Coolify / Dokploy / Portainer**
   * o directo en un VPS con reverse proxy

Eso te deja listo para:

* dominio
* SSL
* base de datos persistente
* backups
* despliegue serio

---

## Mi recomendación final

## Si quieres rapidez

👉 **Docker Compose**

## Si quieres entenderlo más a fondo

👉 **Composer + MySQL + Nginx**

## Si quieres algo profesional y fácil de mover a producción

👉 **Docker Compose + Nginx Proxy**

---

Si quieres, te puedo dejar **ahorita mismo** un:

### `docker-compose.yml` limpio y moderno para Bagisto

con:

* PHP
* MySQL
* Redis
* phpMyAdmin
* volúmenes persistentes
* puertos corregidos
* listo para usar en tu host Linux

Y te lo adapto a **tu máquina actual**.

[1]: https://devdocs.bagisto.com/getting-started/installation.html?utm_source=chatgpt.com "Installation | Bagisto"
[2]: https://devdocs.bagisto.com/getting-started/deployment.html?utm_source=chatgpt.com "🚀 Deployment | Bagisto"

---

Te falta un detalle pequeño pero obligatorio 👍

En la imagen se ve este error:

```txt
The Direction field is required
```

## Qué debes hacer

En el campo:

```txt
Direction *
```

Selecciona:

```txt
LTR (Left To Right)
```

---

## ¿Por qué?

* **LTR (Left To Right)** → Español, Inglés, etc.
* **RTL (Right To Left)** → Árabe, Hebreo

El español se escribe de izquierda a derecha, así que:

👉 **Debes elegir `LTR`**

---

## Cómo dejarlo correctamente

* Code: `es` ✅
* Name: `Spanish` (o mejor `Español`) ✅
* Direction: **LTR** ✅

Luego:

👉 Click en **Save Locale**

---

## Después de guardarlo (importante)

No termina ahí, ahora haz esto:

### 1. Ve a

```txt
Settings → Channels
```

### 2. Abre el canal (Default)

### 3. Cambia

```txt
Default Locale → Español (es)
```

---

## Resultado esperado

* Tienda (frontend) → en español
* Admin → parcialmente en español (depende de traducciones disponibles)

---

Si después de esto ves cosas en inglés, no es error tuyo — es porque Bagisto no traduce todo por defecto.

Si quieres, en el siguiente paso te ayudo a dejarlo **100% en español (frontend + admin)** sin partes en inglés 👍

---

### Comando para limpiar la cache al cambiar de idioma

1) Limpia toda la caché de Bagisto/Laravel
docker exec -it bagisto-docker-php-fpm-1 sh -c "cd /var/www/html/bagisto && php artisan optimize:clear && php artisan config:clear && php artisan cache:clear && php artisan view:clear && php artisan route:clear"
2) Reinicia los servicios
docker compose restart php-fpm nginx
