# Lab 04: Configuração de Servidor de Acesso Remoto Seguro (OpenSSH)

**Disciplina:** Gerência e Configuração de Serviços para a Internet  
**Unidade Curricular:** 2.2. Configuração de servidores de acesso remoto

---

## 🎯 Objetivos
- Configurar um servidor OpenSSH em ambiente Linux dentro de um contêiner.
- Implementar autenticação baseada em **chaves criptográficas (assimétricas)**.
- Aplicar políticas básicas de endurecimento (*hardening*) no arquivo `sshd_config`.

---

## 🛠️ Parte 1: Provisionando o Servidor SSH

1. Crie o diretório `~/lab04-ssh` e acesse-o.
2. Crie um `Dockerfile` baseado em Ubuntu 24.04 configurando o daemon `sshd`:
   ```dockerfile
   FROM ubuntu:24.04

   RUN apt-get update && apt-get install -y openssh-server sudo && \
       mkdir /var/run/sshd && \
       useradd -m -s /bin/bash admin_ifrn && \
       echo "admin_ifrn:SenhaTemporaria123" | chpasswd && \
       adduser admin_ifrn sudo

   # Prepara diretorio SSH do usuario
   RUN mkdir -p /home/admin_ifrn/.ssh && \
       chmod 700 /home/admin_ifrn/.ssh && \
       chown -R admin_ifrn:admin_ifrn /home/admin_ifrn/.ssh

   EXPOSE 22
   CMD ["/usr/sbin/sshd", "-D"]
   ```
3. Construa e execute o contêiner mapeando a porta `2222` do host para a `22` do contêiner:
   ```bash
   docker build -t ifrn/ssh-server .
   docker run -d --name srv-ssh -p 2222:22 ifrn/ssh-server
   ```
4. Teste o acesso inicial via senha a partir do seu terminal:
   ```bash
   ssh admin_ifrn@localhost -p 2222
   ```
   *(Digite `yes` para aceitar o fingerprint da chave do host, entre e depois digite `exit`).*

---

## 🔐 Parte 2: Autenticação por Chaves e Hardening

1. Na sua máquina hospedeira (cliente), gere um par de chaves Ed25519 (caso ainda não possua):
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_ifrn -C "lab-redes-ifrn"
   ```
2. Copie a chave pública para o servidor SSH em execução:
   ```bash
   ssh-copy-id -i ~/.ssh/id_ed25519_ifrn.pub -p 2222 admin_ifrn@localhost
   ```
3. Teste o login sem senha:
   ```bash
   ssh -i ~/.ssh/id_ed25519_ifrn -p 2222 admin_ifrn@localhost
   ```
4. **Hardening do Servidor:** Acesse o contêiner e edite `/etc/ssh/sshd_config` (ou gere uma nova versão do Dockerfile) para aplicar as seguintes diretivas de segurança:
   - `PermitRootLogin no`
   - `PasswordAuthentication no`
   - `MaxAuthTries 3`
5. Reinicie o contêiner (`docker restart srv-ssh`) e tente logar passando a opção `-o PubkeyAuthentication=no` para comprovar que o login por senha foi bloqueado.

---

## 📝 Questões para Entrega (`RELATORIO.md`)
1. Por que a autenticação por chaves assimétricas (Ed25519/RSA) é considerada superior à autenticação por senha em servidores expostos na Internet?
2. Qual a função do arquivo `~/.ssh/known_hosts` no cliente SSH e que tipo de ataque ele ajuda a mitigar?
3. Anexe o trecho do seu `sshd_config` modificado e a saída da tentativa de login sem chave (mostrando `Permission denied (publickey)`).