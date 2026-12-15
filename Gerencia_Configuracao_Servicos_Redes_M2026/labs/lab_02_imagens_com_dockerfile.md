# Lab 02: Criação e Gerenciamento de Imagens Customizadas

**Disciplina:** Gerência e Configuração de Serviços para a Internet  
**Unidade Curricular:** 1.2.4. Criando e gerenciamento de imagens

---

## 🎯 Objetivos
- Compreender a arquitetura em camadas das imagens Docker.
- Escrever um `Dockerfile` utilizando instruções fundamentais (`FROM`, `RUN`, `COPY`, `ENV`, `EXPOSE`, `CMD`).
- Otimizar o tamanho da imagem final e gerenciar tags.

---

## 🛠️ Parte 1: Criando uma Imagem de Diagnóstico de Redes

Como administradores de redes e serviços, frequentemente precisamos de uma imagem leve contendo ferramentas de diagnóstico (`ping`, `dig`, `curl`, `nmap`, `traceroute`).

1. Crie um diretório para o projeto:
   ```bash
   mkdir -p ~/lab02-nettools && cd ~/lab02-nettools
   ```
2. Crie um arquivo chamado `Dockerfile` com o seguinte conteúdo:
   ```dockerfile
   FROM alpine:3.19

   LABEL maintainer="aluno.tsi@escolar.ifrn.edu.br"
   LABEL description="Imagem customizada para diagnostico de redes - IFRN CN"

   ENV AMBIENTE="LABORATORIO_REDES"

   RUN apk update && apk add --no-cache \
       bind-tools \
       curl \
       iputils \
       net-tools \
       nmap \
       tcpdump

   WORKDIR /root

   CMD ["sh"]
   ```
3. Construa a imagem atribuindo o nome e a tag `ifrn/nettools:1.0`:
   ```bash
   docker build -t ifrn/nettools:1.0 .
   ```
4. Verifique as imagens locais e o histórico de camadas:
   ```bash
   docker images
   docker history ifrn/nettools:1.0
   ```

---

## 🚀 Parte 2: Testando a Imagem e Criando uma Aplicação Web Customizada

1. Execute um contêiner temporário (`--rm`) a partir da sua imagem para testar a resolução DNS do portal do IFRN:
   ```bash
   docker run --rm -it ifrn/nettools:1.0 dig portal.ifrn.edu.br
   ```

2. Agora, crie uma segunda pasta `~/lab02-webapp` contendo um arquivo `index.php` e um `Dockerfile` baseado em `php:8.2-apache`:
   - **`index.php`**:
     ```php
     <?php
     echo "<h1>Servidor Web Customizado - IFRN Currais Novos</h1>";
     echo "<p>Hostname do Container: " . gethostname() . "</p>";
     echo "<p>IP do Servidor: " . $_SERVER['SERVER_ADDR'] . "</p>";
     ?>
     ```
   - **`Dockerfile`**:
     ```dockerfile
     FROM php:8.2-apache
     COPY index.php /var/www/html/index.php
     EXPOSE 80
     ```
3. Faça o *build* como `ifrn/webapp:v1`, execute na porta `8090` e teste o acesso via navegador.

---

## 📝 Questões para Entrega (`RELATORIO.md`)
1. Por que utilizamos a flag `--no-cache` no comando `apk add` dentro do `Dockerfile`?
2. Explique a diferença entre as instruções `RUN` e `CMD` no processo de construção e execução de um contêiner.
3. Inclua no seu repositório os dois `Dockerfile` criados neste laboratório.