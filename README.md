# WordPress – CV (Ficha 6, Parte C)

Site WordPress com o CV de João Almeida, a correr em Docker com `docker compose` (MySQL, WordPress e phpMyAdmin).
A página **CV** está definida como página inicial.

## Como correr

1. Copiar `.env.example` para `.env` e preencher as passwords da base de dados.
2. Arrancar os serviços:

   ```powershell
   docker compose up -d
   ```

3. Na primeira vez que o volume `db_data` é criado, o MySQL importa automaticamente `db/backup.sql`
   (a pasta `./db` está montada em `/docker-entrypoint-initdb.d`).

## Acessos

| Serviço | URL | Credenciais |
|---|---|---|
| Site (CV) | http://localhost (porta **80**) | – |
| wp-admin | http://localhost/wp-admin | utilizador **joao**, password **zOFlfDnh7hXrtQk4** |
| phpMyAdmin | http://localhost:8081 | utilizador e password do `.env` |

## Backup da base de dados

O dump é feito dentro do contentor (evita o UTF-16 que o `>` do PowerShell gera):

```powershell
docker compose exec db sh -c 'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --databases wordpress --no-tablespaces --single-transaction --set-gtid-purged=OFF > /docker-entrypoint-initdb.d/backup.sql'
```

## Estrutura

- `docker-compose.yml` – definição dos serviços `db`, `wordpress` e `phpmyadmin`
- `db/backup.sql` – dump da base de dados `wordpress`
- `wp-content/` – temas, plugins e uploads do WordPress
- `.env.example` – modelo das variáveis de ambiente (o `.env` real está no `.gitignore`)
