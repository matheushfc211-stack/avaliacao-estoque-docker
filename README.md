1. Abra o **PowerShell como Administrador** no Windows.
2. Execute o comando de instalação automática do subsistema Linux:
Crie o arquivo Dockerfile utilizando a imagem php:8.2-apache
cria os arquivos
banco.sql
config.php
docker- compose.yml
dockfile
index.php
db: Utiliza a imagem mysql:8.0, define senha root e banco db_estoque_ti, importa automaticamente o ./banco.sql via /docker-entrypoint-initdb.d/banco.sql e persiste os dados em um volume nomeado.
Adaptação do config.php: Ajuste as variáveis de conexão ($host, $senha, $banco) para que o PHP se conecte ao contêiner MySQL.
depois so testar - Suba o ambiente com `docker compose up -d --build`.
- Acesse `http://localhost:8080`

