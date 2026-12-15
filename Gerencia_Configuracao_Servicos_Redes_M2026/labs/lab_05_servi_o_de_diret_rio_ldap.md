# Lab 05: Configuração de Serviço de Diretório (OpenLDAP)

**Disciplina:** Gerência e Configuração de Serviços para a Internet  
**Unidade Curricular:** 2.3. Configuração de serviço de diretório

---

## 🎯 Objetivos
- Compreender a arquitetura hierárquica do protocolo LDAP (DIT, DN, CN, OU, DC).
- Implantar um servidor **OpenLDAP** e uma interface web de gerência (**phpLDAPadmin**) via Docker Compose.
- Criar Unidades Organizacionais (OUs), grupos e usuários do domínio acadêmico.

---

## 🛠️ Parte 1: Implantação da Pilha OpenLDAP + phpLDAPadmin

1. Crie o diretório `~/lab05-ldap` e o arquivo `docker-compose.yml`:
   ```yaml
   services:
     openldap:
       image: osixia/openldap:1.5.0
       container_name: srv-ldap
       environment:
         LDAP_ORGANISATION: "IFRN Campus Currais Novos"
         LDAP_DOMAIN: "curraisnovos.ifrn.local"
         LDAP_ADMIN_PASSWORD: "AdminPassword123"
       ports:
         - "389:389"
         - "636:636"
       volumes:
         - ldap_data:/var/lib/ldap
         - ldap_config:/etc/ldap/slapd.d
       networks:
         - rede_diretorio

     phpldapadmin:
       image: osixia/phpldapadmin:0.9.0
       container_name: web-ldapadmin
       environment:
         PHPLDAPADMIN_LDAP_HOSTS: "openldap"
         PHPLDAPADMIN_HTTPS: "false"
       ports:
         - "8085:80"
       depends_on:
         - openldap
       networks:
         - rede_diretorio

   networks:
     rede_diretorio:

   volumes:
     ldap_data:
     ldap_config:
   ```
2. Inicie os serviços:
   ```bash
   docker compose up -d
   ```

---

## 🌳 Parte 2: Estruturação da Árvore de Diretório (DIT)

1. **Via Interface Gráfica:**
   - Acesse `http://localhost:8085` no navegador.
   - Clique em **Login**, informe o Login DN: `cn=admin,dc=curraisnovos,dc=ifrn,dc=local` e a senha `AdminPassword123`.
   - Crie duas **Unidades Organizacionais (`organizationalUnit`)**:
     - `ou=Docentes`
     - `ou=Discentes`
   - Dentro de `ou=Discentes`, crie um usuário (`inetOrgPerson` ou `posixAccount`) com seus dados (Nome, Sobrenome, `uid`, `mail` e `userPassword`).

2. **Via Linha de Comando (`ldapsearch`):**
   Execute uma consulta diretamente no contêiner do OpenLDAP para validar que o registro foi persistido na base:
   ```bash
   docker exec -it srv-ldap ldapsearch -x -H ldap://localhost \
     -b "dc=curraisnovos,dc=ifrn,dc=local" \
     -D "cn=admin,dc=curraisnovos,dc=ifrn,dc=local" \
     -w AdminPassword123 "(objectClass=organizationalUnit)"
   ```

---

## 📝 Questões para Entrega (`RELATORIO.md`)
1. Escreva o *Distinguished Name* (DN) completo do usuário que você criou dentro de `ou=Discentes`.
2. Cite dois serviços de rede que podem utilizar o OpenLDAP como base centralizada de autenticação.
3. Insira o print da árvore expandida no phpLDAPadmin e a saída do comando `ldapsearch`.