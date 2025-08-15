# FlowiseAI-GoogleCloud-Installation

🚀 Instalación de FlowiseAI en VPS con Docker, Nginx y Certbot
Este repositorio contiene una guía paso a paso para instalar y configurar FlowiseAI en un VPS, asegurando su ejecución continua y segura mediante Docker, Nginx como proxy inverso y Certbot para certificados SSL.

📋 Características
Instalación y ejecución de FlowiseAI en contenedor Docker.
Configuración de Nginx como proxy inverso para acceso mediante dominio.
Protección con HTTPS usando Certbot y Let's Encrypt.
Configuración persistente de datos para evitar pérdidas al reiniciar el servidor.
Compatibilidad con cualquier VPS (Google Cloud, AWS, DigitalOcean, etc.).

🔧 Tecnologías usadas
Docker — Contenerización y gestión de servicios.
Nginx — Proxy inverso y gestión de tráfico.
Certbot — Certificados SSL gratuitos de Let's Encrypt.
Ubuntu/Debian — Sistema operativo recomendado para la instalación.

## Deployment

Para correr este proyecto sigue los pasos:


Paso 1: Actualizar el sistema
```bash
sudo apt update && sudo apt upgrade -y
```

Paso 2: Instalar Docker
```bash
sudo apt install docker.io -y
```


Paso 3: Iniciar servicio Docker
```bash
sudo systemctl start docker
```


Paso 4: Habilitar Docker al iniciar
```bash
sudo systemctl enable docker
```

Paso 5: Ejecutar el contenedor de Flowise
Cambia <tu-dominio.com> por tu dominio real.
```bash
sudo docker run -d --restart unless-stopped -it \
--name flowise \
-p 3000:3000 \
-e PORT=3000 \
-e FLOWISE_USERNAME=admin \
-e FLOWISE_PASSWORD=admin123 \
-e BASE_URL="https://tu-dominio.com" \
-v ~/.flowise:/root/.flowise \
flowiseai/flowise:latest
```



Paso 6: Instalar Nginx
```bash
sudo apt install nginx -y
```


Paso 7: Crear archivo de configuración de Nginx
```bash
sudo nano /etc/nginx/sites-available/flowise
```

Pega el siguiente contenido (cambia tu-dominio.com por el tuyo):

    server {
    
    listen 80;
    server_name tu-dominio.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        chunked_transfer_encoding off;
        proxy_buffering off;
        proxy_cache off;

        # WebSocket support
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";

        # Client info
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        }
    }

Paso 8: Activar la configuración de Nginx
```bash
sudo ln -s /etc/nginx/sites-available/flowise /etc/nginx/sites-enabled/
```

Paso 9: Probar configuración

Aqui en este paso te tiene que salir una verificacion en la terminal de que todo esta OK
sudo nginx -t

Paso 10: Reiniciar Nginx
```bash
sudo systemctl restart nginx
```


Paso 11: Instalar Certbot
```bash
sudo apt install certbot python3-certbot-nginx -y
```


Paso 12: Obtener certificado SSL
```bash
sudo certbot --nginx -d tu-dominio.com
```


Paso 13: Reiniciar Nginx
```bash
sudo systemctl restart nginx
```


Paso 14:
Ve a tu navegador y prueba el dominio tu-dominio.com


