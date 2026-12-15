# Lab 06: Configuração de Serviço de Resolução de Nomes (DNS com BIND9)

**Disciplina:** Gerência e Configuração de Serviços para a Internet  
**Unidade Curricular:** 2.4. Configuração de serviço de resolução de nomes

---

## 🎯 Objetivos
- Configurar um servidor DNS autoritativo utilizando o **ISC BIND9** em Docker.
- Configurar arquivos de zona direta e zona reversa.
- Compreender e testar registros `SOA`, `NS`, `A`, `CNAME`, `MX` e `PTR`.

---

## 🛠️ Parte 1: Preparando os Arquivos de Configuração do BIND9

1. Crie a estrutura de diretórios em `~/lab06-dns`:
   ```bash
   mkdir -p ~/lab06-dns/config ~/lab06-dns/zones
   cd ~/lab06-dns
   ```
2. Crie o arquivo `config/named.conf.local` declarando a zona direta `tsi.ifrn.local` e a zona reversa `10.168.192.in-addr.arpa`:
   ```text
   zone "tsi.ifrn.local" {
       type master;
       file "/var/lib/bind/db.tsi.ifrn.local";
   };

   zone "10.168.192.in-addr.arpa" {
       type master;
       file "/var/lib/bind/db.192.168.10";
   };
   ```
3. Crie o arquivo de **Zona Direta** `zones/db.tsi.ifrn.local`:
   ```text
   $TTL    604800
   @       IN      SOA     ns1.tsi.ifrn.local. admin.tsi.ifrn.local. (
                                 2         ; Serial
                            604800         ; Refresh
                             86400         ; Retry
                           2419200         ; Expire
                            604800 )       ; Negative Cache TTL
   ;
   @       IN      NS      ns1.tsi.ifrn.local.
   @       IN      MX 10   mail.tsi.ifrn.local.

   ns1     IN      A       192.168.10.2
   www     IN      A       192.168.10.10
   mail    IN      A       192.168.10.20
   db      IN      A       192.168.10.30
   portal  IN      CNAME   www.tsi.ifrn.local.
   ```
4. Crie o arquivo de **Zona Reversa** `zones/db.192.168.10`:
   ```text
   $TTL    604800
   @       IN      SOA     ns1.tsi.ifrn.local. admin.tsi.ifrn.local. (
                                 1         ; Serial
                            604800         ; Refresh
                             86400         ; Retry
                           2419200         ; Expire
                            604800 )       ; Negative Cache TTL
   ;
   @       IN      NS      ns1.tsi.ifrn.local.
   2       IN      PTR     ns1.tsi.ifrn.local.
   10      IN      PTR     www.tsi.ifrn.local.
   20      IN      PTR     mail.tsi.ifrn.local.
   30      IN      PTR     db.tsi.ifrn.local.
   ```

---

## 🚀 Parte 2: Subindo o Contêiner BIND9 e Validando

1. Crie o `docker-compose.yml` em `~/lab06-dns`:
   ```yaml
   services:
     bind9:
       image: ubuntu/bind9:9.18-22.04_beta
       container_name: srv-dns-bind9
       environment:
         - BIND9_USER=root
         - TZ=America/Fortaleza
       ports:
         - "5353:53/tcp"
         - "5353:53/udp"
       volumes:
         - ./config/named.conf.local:/etc/bind/named.conf.local:ro
         - ./zones/db.tsi.ifrn.local:/var/lib/bind/db.tsi.ifrn.local:ro
         - ./zones/db.192.168.10:/var/lib/bind/db.192.168.10:ro
   ```
2. Inicie o servidor e verifique se há erros de sintaxe:
   ```bash
   docker compose up -d
   docker logs srv-dns-bind9
   ```
3. Realize consultas diretas, reversas e de registro MX apontando para `localhost` na porta `5353`:
   ```bash
   dig @localhost -p 5353 www.tsi.ifrn.local A
   dig @localhost -p 5353 portal.tsi.ifrn.local
   dig @localhost -p 5353 tsi.ifrn.local MX
   dig @localhost -p 5353 -x 192.168.10.10
   ```

---

## 📝 Questões para Entrega (`RELATORIO.md`)
1. Qual a importância de incrementar o número **Serial** no registro `SOA` sempre que uma zona DNS é alterada?
2. Qual a diferença funcional entre um registro `A` e um registro `CNAME`?
3. Adicione mais dois registros `A` (`gitlab` -> `192.168.10.40` e `moodle` -> `192.168.10.50`) com seus respectivos `PTR` e anexe as saídas do `dig`.