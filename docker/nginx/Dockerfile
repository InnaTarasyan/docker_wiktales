FROM nginx:latest

# Copy nginx configuration into the image
COPY docker/nginx/app.conf /etc/nginx/conf.d/default.conf

# Copy the application code so nginx can serve static assets directly
COPY src/ /var/www/


