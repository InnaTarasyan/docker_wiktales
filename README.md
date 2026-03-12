# docker_wiktales

## Running the project on another machine (Linux → Windows)

This project can be moved and run on another machine (for example from Linux to Windows 10 with Docker Desktop) in **two different ways**:

- **Variant A – Image depends on project folder (bind mounts)**
- **Variant B – Everything is inside Docker images (self‑contained images)**

Below is a detailed explanation of the difference and what you need to copy in each case.

---

## Variant A – Image depends on project folder

In this mode, the containers **do not contain your full application code**. Instead, at runtime they mount the code and configuration from your host machine into the containers. This is what the original `docker-compose.yml` used to do, for example:

```yaml
app:
  ...
  volumes:
    - ./src:/var/www

nginx:
  ...
  volumes:
    - ./src:/var/www
    - ./docker/nginx:/etc/nginx/conf.d
```

### How it works

- The **PHP app container** has PHP, extensions, and tools (like Composer), but the actual Laravel project lives **on the host** under `./src`.
- When Docker starts the container, it mounts `./src` from your machine into `/var/www` inside the container.
- The **nginx container** is similar: it reads the nginx configuration and static files directly from your project directory on the host (`./docker/nginx`, `./src`).

### What you must copy in Variant A

To run the project on another machine in this mode, **the images alone are not enough**.

You must copy at least:

- The **entire project folder**, including:
  - `src/` (Laravel code, configs, views, JS, CSS, etc.)
  - `docker/nginx/` (nginx config files, e.g. `app.conf`)
  - `docker-compose.yml`
- Optionally, prebuilt images (as `.tar` files) if you don’t want to rebuild them on the new machine.

If `./src` or `./docker/nginx` is missing on the new machine, the containers will start but:

- PHP will not see your application code.
- nginx will not see your configuration/static files.
- You will not get the same site, or containers may fail to start.

**Summary (Variant A):**  
Images contain **only the runtime environment**; the **code and configs stay outside** in the project folder. To move the app, you must move the images *and* the project files.

---

## Variant B – Everything is inside the Docker images (self‑contained)

In this mode, the images are built so that they **already contain the application code and configuration**. The containers no longer rely on bind mounts like `./src:/var/www` or `./docker/nginx:/etc/nginx/conf.d`.

This is done by copying the project into the images at build time. For example, in `docker/php/Dockerfile`:

```dockerfile
WORKDIR /var/www

# Copy the full Laravel application code into the image so it can
# run without mounting the project folder from the host.
COPY src/ /var/www/

# Ensure the web server user owns the application files
RUN chown -R www-data:www-data /var/www
```

And in `docker/nginx/Dockerfile`:

```dockerfile
FROM nginx:latest

# Copy nginx configuration into the image
COPY docker/nginx/app.conf /etc/nginx/conf.d/default.conf

# Copy the application code so nginx can serve static assets directly
COPY src/ /var/www/
```

In `docker-compose.yml`, the nginx and app services build images that already include this content, and **no longer mount** `./src` or `./docker/nginx` at runtime.

### How it works

- During `docker compose build`, Docker:
  - Copies the source code from `src/` into the image layers.
  - Copies the nginx config from `docker/nginx/` into the nginx image.
- Once built, the images contain:
  - PHP runtime + all required extensions.
  - Your full Laravel application files.
  - nginx configuration and static assets.
- When you run the containers, they **do not need** to read from your project directory. They work only with what is already inside the image.

### What you must copy in Variant B

To run the project on another machine in this mode, **the images themselves are sufficient**.

You only need to transfer:

- The exported image files, for example:
  - `wiktales_app_image.tar` (contains `wiktales-app:latest`)
  - `wiktales_nginx_image.tar` (contains `wiktales-nginx:latest`)

On the new machine (e.g. Windows 10 with Docker Desktop), you:

1. Load the images:
   ```bash
   docker load -i wiktales_app_image.tar
   docker load -i wiktales_nginx_image.tar
   ```
2. Create the Docker network (if it doesn’t exist):
   ```bash
   docker network create wiktales
   ```
3. Run the database (using the public MySQL image, configured the same way as in `docker-compose.yml`):
   ```bash
   docker run -d --name wiktales_db --network wiktales \
     -e MYSQL_DATABASE=wiktales \
     -e MYSQL_ROOT_PASSWORD=root \
     -e MYSQL_USER=wiktales \
     -e MYSQL_PASSWORD=root \
     -p 3307:3306 mysql:8.0
   ```
4. Run the PHP application container from your image:
   ```bash
   docker run -d --name wiktales_app --network wiktales wiktales-app:latest
   ```
5. Run the nginx container from your image:
   ```bash
   docker run -d --name wiktales_nginx --network wiktales -p 9090:80 wiktales-nginx:latest
   ```

After this, opening `http://localhost:9090/` in a browser on the new machine shows the same site, **without needing the original project files**.

**Summary (Variant B):**  
Images contain **both the runtime and the application code/configs**. To move the app, you just move the images (for example as `.tar` files), load them with `docker load`, and run the containers. The project folder is not required on the target machine for the site to work.

---

## Comparison: when to use which

- **Use Variant A (bind mounts) when:**
  - You are actively developing.
  - You want code changes on the host to be visible immediately in the containers.
  - You don’t mind copying the whole project when moving to another machine.

- **Use Variant B (self‑contained images) when:**
  - You want an image that you can easily ship and run on another machine.
  - You prefer a “deployable artifact” (image file) instead of syncing the project directory.
  - You are okay with rebuilding the image whenever the code changes.

For moving your site from Linux to Windows and running it with **only image files**, Variant B is the one being used now.

