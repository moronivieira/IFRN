# Lab 09: Transferência de Arquivos (SFTP) e Correio Eletrônico (SMTP/IMAP)

**Disciplina:** Gerência e Configuração de Serviços para a Internet  
**Unidade Curricular:** 2.7. Serviço de transferência de arquivos e 2.8. Serviço de correio eletrônico

---

## 🎯 Objetivos
- Implantar um servidor seguro de transferência de arquivos (**SFTP**) com isolamento de diretório (*chroot*).
- Implantar uma pilha de correio eletrônico (**SMTP/IMAP**) integrada a um cliente **Webmail** para testes de envio e recebimento em intranet.

---

## 📂 Parte 1: Serviço de Transferência de Arquivos (SFTP)

Ao contrário do FTP tradicional (que trafega credenciais e dados em texto claro), o **SFTP** opera sobre o protocolo SSH.

1. Crie o diretório `~/lab09-arquivos-email/sftp-dados` e acesse `~/lab09-arquivos-email`.
2. Crie um `docker-compose.yml` contemplando tanto o servidor SFTP quanto um ambiente completo de E-mail + Webmail (usando `poste.io` ou `roundcube` + `mailserver`):
   ```yaml
   services:
     servidor-sftp:
       image: atmoz/sftp
       container_name: srv-sftp
       volumes:
         - ./sftp-dados:/home/aluno_ftp/arquivos
       ports:
         - "2223:22"
       command: aluno_ftp:SenhaFtp123:1001

     servidor-email:
       image: analogic/poste.io
       container_name: srv-mail
       hostname: mail.tsi.ifrn.local
       environment:
         - HTTPS=OFF
         - TZ=America/Fortaleza
       ports:
         - "8095:80"    # Webmail e Painel Admin
         - "2525:25"    # SMTP
         - "1143:143"   # IMAP
       volumes:
         - mail_data:/data

   volumes:
     mail_data:
   ```
3. Suba os serviços:
   ```bash
   docker compose up -d
   ```

---

## 🔄 Parte 2: Testando Transferência via SFTP

1. Conecte-se ao servidor SFTP pela linha de comando (ou via FileZilla usando `sftp://localhost` na porta `2223`):
   ```bash
   sftp -P 2223 aluno_ftp@localhost
   ```
2. Dentro da sessão `sftp>`, execute os comandos para navegar, enviar (`put`) e baixar (`get`) arquivos:
   ```text
   sftp> ls
   sftp> cd arquivos
   sftp> put /etc/hosts hosts_enviado.txt
   sftp> ls -l
   sftp> exit
   ```
3. Confirme que o arquivo apareceu na pasta local `./sftp-dados/hosts_enviado.txt`.

---

## 📧 Parte 3: Configurando Domínio e Testando Correio Eletrônico

1. Aguarde cerca de 1 minuto para a inicialização do `srv-mail` e acesse o painel administrativo em `http://localhost:8095/admin/install/server`.
2. Configure o domínio `tsi.ifrn.local` e crie a conta administradora `admin@tsi.ifrn.local`.
3. No painel administrativo, crie uma segunda conta de e-mail: `aluno@tsi.ifrn.local`.
4. Acesse o Webmail em `http://localhost:8095`, autentique-se como `admin@tsi.ifrn.local` e envie um e-mail para `aluno@tsi.ifrn.local`.
5. Saia, faça login como `aluno@tsi.ifrn.local` e verifique o recebimento da mensagem na Caixa de Entrada.

---

## 📝 Questões para Entrega (`RELATORIO.md`)
1. Explique o papel dos protocolos **SMTP**, **IMAP** e **POP3** na arquitetura de correio eletrônico.
2. Por que o protocolo FTP clássico caiu em desuso na Internet moderna em favor do SFTP e FTPS?
3. Anexe um print da caixa de entrada do Webmail mostrando a mensagem recebida e o cabeçalho técnico (*Show Source/Headers*) do e-mail.