# 1. Create directory and clone the official MISP Docker repository
mkdir -p ~/soc-stack/misp && cd ~/soc-stack/misp
git clone https://github.com .

# 2. Copy template.env to .env and set BASE_URL to standard HTTPS
cp template.env .env
sed -i 's|^BASE_URL=.*|BASE_URL=https://10.10.20.10|' .env

# 3. Generate self-signed SSL certificates and grant read access to Nginx (UID/GID 101)
mkdir -p ssl
openssl req -x509 -nodes -days 365 -newkey rsa:4096 \
  -keyout ssl/key.pem \
  -out ssl/cert.pem \
  -subj "/CN=10.10.20.10" \
  -addext "subjectAltName = DNS:localhost, IP:10.10.20.10, IP:127.0.0.1"
sudo chgrp 101 ssl/key.pem && sudo chmod 640 ssl/key.pem

# 4. Start all MISP containers in detached mode
sudo docker compose up -d
