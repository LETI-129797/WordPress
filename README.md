# Site WordPress (CV) — Docker Compose

Projeto de implementação de um site WordPress (Curriculum Vitae) utilizando Docker Compose, com base de dados MySQL persistente, importação automática do dump (`db/backup.sql`) e administração via phpMyAdmin.

## Acesso e Credenciais

| Serviço | Endereço | Porta | Utilizador | Password |
| :--- | :--- | :---: | :--- | :--- |
| **Site WordPress** | `http://localhost` | `80` | — | — |
| **WordPress Admin (`wp-admin`)** | `http://localhost/wp-admin/` | `80` | `Simao_Duarte` | `#b!mzgpK*g8H4()^vJSqiaPy` |
| **phpMyAdmin** | `http://localhost:8081` | `8081` | Definido em `pass.env` | Definida em `pass.env` |

## Como Executar

1. Garantir que o ficheiro `pass.env` e o backup `db/backup.sql` estão na pasta do projeto.
2. Iniciar os contentores:
   ```bash
   docker compose --env-file pass.env up -d
