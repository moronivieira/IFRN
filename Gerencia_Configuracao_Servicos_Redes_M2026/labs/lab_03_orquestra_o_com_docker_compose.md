# Lab 03: Orquestração de Ambientes com Docker Compose

**Disciplina:** Gerência e Configuração de Serviços para a Internet  
**Unidade Curricular:** 1.3. Orquestração de contêineres (1.3.1 e 1.3.2)

---

## 🎯 Objetivos
- Compreender a sintaxe declarativa YAML aplicada ao Docker Compose.
- Criar redes virtuais isoladas (*bridge*) para comunicação interna entre serviços.
- Orquestrar uma pilha completa (Aplicação + Cache + Monitoramento) com um único comando.

---

## 🛠️ Parte 1: Estruturação do Ambiente Multi-Contêiner

Vamos subir um ambiente onde uma aplicação web em Python/Flask (ou Nginx) se comunica com um banco em memória **Redis** através de uma rede interna isolada, sem expor o Redis para a rede externa do laboratório.

1. Crie o diretório `~/lab03-compose` e entre nele.
2. Crie o arquivo `docker-compose.yml`:
   ```yaml
   services:
     web-proxy:
       image: nginx:alpine
       container_name: compose-nginx
       ports:
         - "8080:80"
       volumes:
         - ./html:/usr/share/nginx/html:ro
       networks:
         - rede_frontend
         - rede_backend
       depends_on:
         - cache-redis

     cache-redis:
       image: redis:7-alpine
       container_name: compose-redis
       command: redis-server --appendonly yes
       volumes:
         - redis_data:/data
       networks:
         - rede_backend

   networks:
     rede_frontend:
       driver: bridge
     rede_backend:
       driver: bridge
       internal: true

   volumes:
     redis_data:
   ```
3. Crie a pasta `./html` e um `index.html` simples dentro dela.

---

## 🚀 Parte 2: Operação e Testes de Isolamento de Rede

1. Suba toda a infraestrutura em segundo plano:
   ```bash
   docker compose up -d
   ```
2. Verifique os serviços ativos, redes e volumes criados automaticamente:
   ```bash
   docker compose ps
   docker network ls
   ```
3. **Teste de Resolução DNS Interna:** O Docker Compose possui um servidor DNS embutido que resolve os nomes dos serviços. Execute:
   ```bash
   docker exec -it compose-nginx ping -c 3 cache-redis
   ```
4. **Teste de Isolamento:** Tente acessar a porta padrão do Redis (`6379`) diretamente da sua máquina hospedeira (ex: `nc -zv localhost 6379` ou `telnet localhost 6379`). Observe que a conexão é recusada, garantindo segurança à camada de dados.
5. Encerre e limpe o ambiente (incluindo volumes):
   ```bash
   docker compose down -v
   ```

---

## 📝 Questões para Entrega (`RELATORIO.md`)
1. Qual o efeito prático da diretiva `internal: true` na configuração da rede `rede_backend`?
2. Como os contêineres conseguem se comunicar usando o nome do serviço (`cache-redis`) sem precisarmos configurar IPs estáticos?
3. Submeta o `docker-compose.yml` modificado adicionando um terceiro serviço (ex: `adminer` ou `portainer`) conectado apenas à `rede_frontend`.