# Lab 01: Fundamentos de Docker — Operações, Recursos e Persistência

**Disciplina:** Gerência e Configuração de Serviços para a Internet  
**Unidade Curricular:** 1.2. Instalação e Configuração do Docker (1.2.1 a 1.2.3)

---

## 🎯 Objetivos
- Executar e gerenciar o ciclo de vida de contêineres Docker.
- Aplicar restrições de hardware (CPU e Memória RAM) em contêineres.
- Configurar persistência de dados utilizando **Volumes Gerenciados** e **Bind Mounts**.

---

## 🛠️ Parte 1: Operações Básicas com Contêineres

1. Verifique a versão e o status do daemon do Docker no laboratório:
   ```bash
   docker version
   docker info
   ```
2. Execute um contêiner web simples baseado no `nginx:alpine` em modo *detached* (`-d`), mapeando a porta `8080` do host para a porta `80` do contêiner:
   ```bash
   docker run -d --name web-ifrn -p 8080:80 nginx:alpine
   ```
3. Inspecione os contêineres em execução, visualize os logs e acesse o terminal interativo do contêiner:
   ```bash
   docker ps
   docker logs web-ifrn
   docker exec -it web-ifrn sh
   ```
   *(Dentro do contêiner, execute `hostname -i` e saia com `exit`).*

---

## ⚙️ Parte 2: Gerenciamento de Recursos (CPU e Memória)

Em ambientes de produção, um contêiner não deve consumir todos os recursos do servidor hospedeiro.

1. Crie um contêiner estressando recursos (usando a imagem `progrium/stress` ou `polinux/stress`) limitado a **256MB de RAM** e **0.5 núcleo de CPU**:
   ```bash
   docker run -d --name teste-recursos \
     --memory="256m" \
     --memory-swap="256m" \
     --cpus="0.5" \
     polinux/stress stress --vm 1 --vm-bytes 150M --cpu 2
   ```
2. Monitore o consumo em tempo real e verifique se os limites estão sendo respeitados:
   ```bash
   docker stats
   ```
   *(Pressione `Ctrl+C` para sair do monitoramento e remova o contêiner com `docker rm -f teste-recursos`).*

---

## 💾 Parte 3: Persistência de Dados (Volumes vs Bind Mounts)

1. **Usando Bind Mount:** Crie uma pasta local e sirva uma página HTML customizada:
   ```bash
   mkdir -p ~/lab01-site
   echo "<h1>IFRN Currais Novos - Gerencia de Servicos</h1>" > ~/lab01-site/index.html

   docker run -d --name site-bind \
     -p 8081:80 \
     -v ~/lab01-site:/usr/share/nginx/html \
     nginx:alpine
   ```
   Acesse `http://localhost:8081` no navegador ou via `curl localhost:8081`.

2. **Usando Volumes Gerenciados:**
   ```bash
   docker volume create dados_app
   docker volume inspect dados_app
   docker run -d --name site-vol -p 8082:80 -v dados_app:/usr/share/nginx/html nginx:alpine
   ```
   Copie o arquivo `index.html` para dentro do volume usando `docker cp`:
   ```bash
   docker cp ~/lab01-site/index.html site-vol:/usr/share/nginx/html/index.html
   ```
   Remova o contêiner `site-vol` (`docker rm -f site-vol`), suba um novo contêiner apontando para o mesmo volume `dados_app` e comprove que os dados permaneceram intactos.

---

## 📝 Questões para Entrega (`RELATORIO.md`)
1. Qual a diferença prática entre *Bind Mount* e *Docker Volume* em termos de gerenciamento e segurança?
2. O que acontece quando um contêiner tenta alocar mais memória RAM do que o definido no parâmetro `--memory` (com swap desabilitado)?
3. Anexe o print do comando `docker stats` executado na Parte 2.