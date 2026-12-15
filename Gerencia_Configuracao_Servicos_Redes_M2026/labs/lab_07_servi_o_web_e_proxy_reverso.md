# Lab 07: Configuração de Serviço Web, Virtual Hosts e Proxy Reverso

**Disciplina:** Gerência e Configuração de Serviços para a Internet  
**Unidade Curricular:** 2.5. Configuração de serviço de web

---

## 🎯 Objetivos
- Configurar **Virtual Hosts** (hospedagem baseada em nome) para servir múltiplos sites em um único servidor.
- Configurar o **Nginx** como **Proxy Reverso** e **Load Balancer** para instâncias de backend.
- Configurar comunicação segura via **HTTPS (SSL/TLS)** com certificado autoassinado.

---

## 🛠️ Parte 1: Arquitetura de Proxy Reverso e Balanceamento de Carga

Vamos criar dois servidores web de backend (`app1` e `app2`) e um servidor frontal `nginx-proxy` que distribui as requisições entre eles.

1. Crie a estrutura em `~/lab07-web`:
   ```bash
   mkdir -p ~/lab07-web/app1 ~/lab07-web/app2 ~/lab07-web/nginx/certs
   cd ~/lab07-web
   ```
2. Crie páginas distintas para identificar cada servidor de backend:
   ```bash
   echo "<h1>Resposta do Servidor BACKEND 01 - IFRN</h1>" > app1/index.html
   echo "<h1>Resposta do Servidor BACKEND 02 - IFRN</h1>" > app2/index.html
   ```
3. Gere um certificado SSL/TLS autoassinado para o domínio `sistemas.ifrn.local`:
   ```bash
   openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
     -keyout nginx/certs/ifrn.key \
     -out nginx/certs/ifrn.crt \
     -subj "/C=BR/ST=RN/L=Currais Novos/O=IFRN/CN=sistemas.ifrn.local"
   ```
4. Crie o arquivo de configuração `nginx/default.conf`:
   ```nginx
   upstream backend_cluster {
       server app1:80;
       server app2:80;
   }

   server {
       listen 80;
       server_name sistemas.ifrn.local;
       return 301 https://$host$request_uri;
   }

   server {
       listen 443 ssl;
       server_name sistemas.ifrn.local;

       ssl_certificate /etc/nginx/certs/ifrn.crt;
       ssl_certificate_key /etc/nginx/certs/ifrn.key;

       location / {
           proxy_pass http://backend_cluster;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```

---

## 🚀 Parte 2: Orquestração e Testes

1. Crie o `docker-compose.yml`:
   ```yaml
   services:
     nginx-proxy:
       image: nginx:alpine
       container_name: web-proxy-ssl
       ports:
         - "8080:80"
         - "8443:443"
       volumes:
         - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
         - ./nginx/certs:/etc/nginx/certs:ro
       depends_on:
         - app1
         - app2

     app1:
       image: httpd:alpine
       container_name: backend-apache-1
       volumes:
         - ./app1:/usr/local/apache2/htdocs/:ro

     app2:
       image: httpd:alpine
       container_name: backend-apache-2
       volumes:
         - ./app2:/usr/local/apache2/htdocs/:ro
   ```
2. Suba o ambiente (`docker compose up -d`) e faça múltiplas requisições usando `curl`:
   ```bash
   curl -k -H "Host: sistemas.ifrn.local" https://localhost:8443
   curl -k -H "Host: sistemas.ifrn.local" https://localhost:8443
   ```
   Observe que a cada requisição o Proxy Reverso alterna entre `BACKEND 01` e `BACKEND 02` (algoritmo *Round-Robin*).

---

## 📝 Questões para Entrega (`RELATORIO.md`)
1. Quais vantagens de segurança e desempenho um Proxy Reverso oferece ao ficar à frente dos servidores de aplicação?
2. Por que foi necessário usar a flag `-k` (ou `--insecure`) no comando `curl` durante o teste HTTPS?
3. Anexe o `default.conf` e o print das requisições alternadas entre os backends.