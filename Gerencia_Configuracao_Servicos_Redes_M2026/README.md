# Gerência e Configuração de Serviços para a Internet (60h)
**Instituição:** Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Norte (IFRN) - *Campus* Currais Novos  
**Curso:** Tecnologia em Sistemas para Internet (TSI)  
**Ementa:** Protocolos da Pilha TCP/IP. Internet e intranet. Configuração de serviços para internet.

---

## 📋 Sobre o Repositório
Este repositório contém os roteiros de aulas práticas (Laboratórios) da disciplina. Todos os ambientes foram projetados para serem executados utilizando **Docker** e **Docker Compose**, permitindo que os estudantes reproduzam infraestruturas completas de redes e servidores diretamente em suas estações de trabalho nos laboratórios do campus ou em seus computadores pessoais.

## 🛠️ Pré-requisitos do Ambiente
Para executar os roteiros, certifique-se de ter instalado em sua máquina (preferencialmente Linux Ubuntu/Debian ou WSL2):
- [Docker Engine](https://docs.docker.com/engine/install/) (v24.0+)
- [Docker Compose](https://docs.docker.com/compose/install/) (v2.20+)
- Git
- Cliente SSH, `curl`, `dig` (`dnsutils`) e um cliente FTP/SFTP (ex: FileZilla ou linha de comando).

## 📚 Índice de Laboratórios

### Módulo 1: Virtualização e Contêineres
* **[Lab 01 - Fundamentos de Docker: Operações, Recursos e Persistência](labs/lab01-docker-fundamentos.md)**
  * *Conteúdo:* Ciclo de vida de contêineres, limitação de CPU/Memória e persistência de dados com Volumes e Bind Mounts.
* **[Lab 02 - Criação de Imagens Customizadas com Dockerfile](labs/lab02-docker-imagens.md)**
  * *Conteúdo:* Construção de imagens otimizadas, camadas, variáveis de ambiente e boas práticas.
* **[Lab 03 - Orquestração de Ambientes com Docker Compose](labs/lab03-docker-compose.md)**
  * *Conteúdo:* Redes isoladas, arquivos declarativos `docker-compose.yml` e integração multi-contêiner.

### Módulo 2: Serviços Essenciais para Internet
* **[Lab 04 - Serviço de Acesso Remoto Seguro (OpenSSH)](labs/lab04-acesso-remoto-ssh.md)**
  * *Conteúdo:* Configuração de servidor SSH em contêiner, autenticação por chaves pública/privada e hardening básico.
* **[Lab 05 - Serviço de Diretório (OpenLDAP)](labs/lab05-servico-diretorio-ldap.md)**
  * *Conteúdo:* Estruturação de árvore de diretório (DIT), criação de Unidades Organizacionais (OUs), usuários e administração via phpLDAPadmin.
* **[Lab 06 - Serviço de Resolução de Nomes (DNS com BIND9)](labs/lab06-servico-dns-bind9.md)**
  * *Conteúdo:* Configuração de zonas direta e reversa, registros A, CNAME, MX e testes com `dig`/`nslookup`.
* **[Lab 07 - Servidores Web e Proxy Reverso (Nginx e Apache)](labs/lab07-servico-web.md)**
  * *Conteúdo:* Virtual Hosts, publicação de aplicações estáticas/dinâmicas, SSL/TLS autoassinado e balanceamento/proxy reverso.
* **[Lab 08 - Serviço de Banco de Dados (MariaDB/PostgreSQL)](labs/lab08-servico-banco-dados.md)**
  * *Conteúdo:* Provisionamento de SGBD em rede privada, persistência, backup/restore e integração com aplicação Web.
* **[Lab 09 - Transferência de Arquivos (SFTP/FTPS) e Correio Eletrônico (Postfix/Dovecot)](labs/lab09-arquivos-e-email.md)**
  * *Conteúdo:* Compartilhamento seguro de arquivos e arquitetura básica de envio/recebimento de e-mails (SMTP/IMAP) com Webmail.

---

## 📦 Formato de Entrega das Atividades
Para cada laboratório concluído, o aluno deverá realizar um *commit* em seu repositório forkado contendo:
1. Os arquivos de configuração utilizados (`Dockerfile`, `docker-compose.yml`, arquivos `.conf`, zonas DNS, etc.).
2. Um arquivo `RELATORIO.md` dentro da pasta do respectivo lab contendo *prints* dos testes realizados e respostas às perguntas de verificação.