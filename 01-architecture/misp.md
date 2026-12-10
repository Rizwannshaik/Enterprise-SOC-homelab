cd ~/soc-stack/misp
git clone [https://github.com](https://github.com/MISP/misp-docker.git ) .
cp template.env .env
# Edit .env so MISP binds to HTTPS port 8443 instead of 443
sed -i 's|BASE_URL=.*|BASE_URL=https://10.10.20.10:8443|' .env
sed -i 's|"443:443"|"8443:443"|g' docker-compose.yml
sed -i 's|"80:80"|"8080:80"|g' docker-compose.yml
docker compose up -d
