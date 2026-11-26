
**Objetivo:** ter um projeto Java rodando na sua máquina e um banco de dados de teste funcionando dentro do Docker.

#### Parte 1: Criar o projeto Java

1. Instale o JDK 21. No terminal, rode `java -version` e confirme que aparece a versão 21.
2. Instale o Maven. Rode `mvn -version` e confirme que o comando responde.
3. Instale o IntelliJ IDEA (a versão Community é suficiente).
4. Acesse [https://start.spring.io](https://start.spring.io) e preencha:
    - Project: Maven
    - Language: Java
    - Spring Boot: a versão 3 mais recente que aparecer na lista
    - Group: `com.exemplo`
    - Artifact: `api-cadastro`
    - Java: 21
5. Adicione as dependências **Spring Web**, **Spring Data JDBC** e **PostgreSQL Driver**.
6. Clique em **Generate**, extraia o arquivo zip e abra a pasta no IntelliJ.
7. Espere o IntelliJ baixar as dependências. O progresso aparece na barra inferior.
8. Abra o arquivo `pom.xml` e confirme que existe a linha `<java.version>21</java.version>`.
9. Abra `src/main/resources/application.properties` e adicione esta linha:

```
server.port=8080
```

10. Abra a classe `ApiCadastroApplication` e clique em **Run**. No console deve aparecer a frase `Started ApiCadastroApplication`.
11. Acesse [http://localhost:8080](http://localhost:8080) no navegador. A página de erro 404 é o resultado esperado, porque ainda não existem rotas.

#### Parte 2: Instalar o Docker e testar

Docker é um programa que roda outros programas isolados, chamados containers. Eles ajudam a ter um banco de dados na sua máquina sem instalar o banco de forma tradicional.

1. Instale o **Docker Desktop** (Windows ou Mac) ou o **Docker Engine** (Linux). Abra o programa e espere aparecer o status "running".
2. No terminal, rode `docker --version` e confirme que aparece uma versão.
3. Rode `docker run hello-world`. A mensagem "Hello from Docker!" confirma que o Docker funciona.
4. Rode este comando para subir um container de teste:

```
docker run -d --name teste-web -p 8081:80 nginx
```

5. Abra [http://localhost:8081](http://localhost:8081) no navegador. Deve aparecer a página "Welcome to nginx".
6. Remova o container de teste:

```
docker rm -f teste-web
```

#### Parte 3: Criar o PostgreSQL com o schema

Aqui você cria o banco que simula a base final. Ele já sobe com os dados de teste prontos.

1. Na pasta raiz do repositório, crie a pasta `infra/postgres-final/init`.
2. Dentro dela, crie o arquivo `01-exposicao.sql` com este conteúdo:

sql

```sql
CREATE SCHEMA IF NOT EXISTS exposicao;

CREATE TABLE exposicao.cliente_base (
  cliente_id     BIGINT PRIMARY KEY,
  nome           TEXT NOT NULL,
  cpf_mascarado  TEXT NOT NULL,
  uf             CHAR(2),
  atualizado_em  TIMESTAMP NOT NULL,
  sigiloso       BOOLEAN NOT NULL DEFAULT FALSE
);

CREATE VIEW exposicao.vw_dim_cliente AS
SELECT cliente_id, nome, cpf_mascarado, uf, atualizado_em
FROM exposicao.cliente_base
WHERE NOT sigiloso;

INSERT INTO exposicao.cliente_base VALUES
  (1, 'Maria Souza Lima', '***.456.789-**', 'SP', '2026-11-18 10:32:00', FALSE),
  (2, 'João Pereira',     '***.111.222-**', 'RJ', '2026-11-17 09:10:00', FALSE),
  (3, 'Cliente Sigiloso', '***.999.888-**', 'MG', '2026-11-16 08:00:00', TRUE);

CREATE ROLE api_read LOGIN PASSWORD 'api_read_local';
GRANT USAGE ON SCHEMA exposicao TO api_read;
GRANT SELECT ON exposicao.vw_dim_cliente TO api_read;
```

3. Na pasta raiz, crie o arquivo `docker-compose.yml`:

yaml

```yaml
services:
  postgres-final:
    image: postgres:16
    container_name: postgres-final
    environment:
      POSTGRES_DB: warehouse
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: senha_local_123
    ports:
      - "5433:5432"
    volumes:
      - ./infra/postgres-final/init:/docker-entrypoint-initdb.d
```

4. No terminal, dentro da pasta raiz, rode:

```
docker compose up -d
```

5. Confira se o banco subiu com:

```
docker logs postgres-final
```

A frase `database system is ready to accept connections` deve aparecer.  
6. Conecte no banco pelo IntelliJ (aba Database, com o driver PostgreSQL) usando:

- Host: `localhost`
- Port: `5433`
- Database: `warehouse`
- User: `postgres`
- Password: `senha_local_123`

7. Rode esta consulta:

sql

```sql
SELECT * FROM exposicao.vw_dim_cliente;
```

Devem aparecer **duas linhas**: Maria e João. O cliente sigiloso não aparece.

**Se você mudar o arquivo SQL:** rode `docker compose down -v` e depois `docker compose up -d`. O script só roda quando o banco é criado do zero.

#### Critérios de aceitação da História 1

- `java -version` e `mvn -version` mostram Java 21 e Maven instalados.
- O projeto abre no IntelliJ e roda na porta 8080, sem erros.
- `docker run hello-world` funciona.
- O container `postgres-final` está rodando.
- A consulta na view retorna Maria e João, e não retorna o cliente sigiloso.**