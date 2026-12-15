# Lab 08: Configuração de Serviço de Banco de Dados (MariaDB)

**Disciplina:** Gerência e Configuração de Serviços para a Internet  
**Unidade Curricular:** 2.6. Configuração de serviço de banco de dados

---

## 🎯 Objetivos
- Implantar um Sistema Gerenciador de Banco de Dados (SGBD) relacional (**MariaDB**) em rede privada.
- Configurar variáveis de inicialização, usuários com privilégios restritos e persistência.
- Realizar procedimentos administrativos de **Backup (`mysqldump`)** e **Restore**.

---

## 🛠️ Parte 1: Provisionando o SGBD e Interface de Gerência

1. Crie o diretório `~/lab08-db` e o arquivo `docker-compose.yml`:
   ```yaml
   services:
     mariadb:
       image: mariadb:10.11
       container_name: srv-mariadb
       environment:
         MARIADB_ROOT_PASSWORD: "RootSecretPassword!"
         MARIADB_DATABASE: "db_academico"
         MARIADB_USER: "app_user"
         MARIADB_PASSWORD: "AppUserPass123"
       volumes:
         - db_storage:/var/lib/mysql
         - ./backups:/backups
       networks:
         - rede_dados

     adminer:
       image: adminer:4
       container_name: web-adminer
       ports:
         - "8088:8080"
       depends_on:
         - mariadb
       networks:
         - rede_dados

   networks:
     rede_dados:

   volumes:
     db_storage:
   ```
2. Crie a pasta `./backups` e suba os contêineres:
   ```bash
   mkdir -p ~/lab08-db/backups
   docker compose up -d
   ```

---

## 💾 Parte 2: Operações SQL, Backup e Restore

1. Acesse o Adminer em `http://localhost:8088` (Sistema: `MySQL`, Servidor: `mariadb`, Usuário: `app_user`, Senha: `AppUserPass123`, Base: `db_academico`).
2. Crie uma tabela `estudantes` e insira pelo menos 3 registros via interface ou via terminal:
   ```bash
   docker exec -it srv-mariadb mariadb -u app_user -pAppUserPass123 db_academico -e \
     "CREATE TABLE estudantes (id INT AUTO_INCREMENT PRIMARY KEY, matricula VARCHAR(20), nome VARCHAR(100)); \
      INSERT INTO estudantes (matricula, nome) VALUES ('2026101', 'Maria Silva'), ('2026102', 'Joao Santos');"
   ```
3. **Realizando o Backup Lógico (Dump):**
   ```bash
   docker exec srv-mariadb mariadb-dump -u app_user -pAppUserPass123 db_academico > ./backups/backup_academico.sql
   ```
4. **Simulando Desastre e Restore:**
   Apague a tabela `estudantes` (`DROP TABLE estudantes;`) e em seguida restaure o banco a partir do arquivo gerado:
   ```bash
   docker exec -i srv-mariadb mariadb -u app_user -pAppUserPass123 db_academico < ./backups/backup_academico.sql
   ```
   Verifique que os dados foram recuperados com `SELECT * FROM estudantes;`.

---

## 📝 Questões para Entrega (`RELATORIO.md`)
1. Por que as aplicações web não devem se conectar ao banco de dados utilizando o usuário `root` do SGBD?
2. Qual a diferença entre o backup gerado via `mariadb-dump` (backup lógico) e a cópia direta do volume `/var/lib/mysql` (backup físico)?
3. Submeta o arquivo `backup_academico.sql` gerado no seu repositório.