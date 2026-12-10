cd ~/soc-stack/misp
git clone https://github.com/MISP/misp-docker.git .
cp template.env .env

# 1. Configure BASE_URL and custom ports directly in .env
sed -i 's|BASE_URL=.*|BASE_URL=https://10.10.20.10:8443|' .env
echo "NGINX_HTTP_PORT=8080" >> .env
echo "NGINX_HTTPS_PORT=8443" >> .env

# 2. Generate self-signed SSL certs and set UID/GID 101 permissions for misp-nginx
mkdir -p ssl
openssl req -x509 -nodes -days 365 -newkey rsa:4096 \
  -keyout ssl/key.pem \
  -out ssl/cert.pem \
  -subj "/CN=10.10.20.10" \
  -addext "subjectAltName = DNS:localhost, IP:10.10.20.10, IP:127.0.0.1"
sudo chgrp 101 ssl/key.pem && sudo chmod 640 ssl/key.pem

# 3. Launch MISP
sudo docker compose up -d
