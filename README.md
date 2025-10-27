# CRM de Acordos - Starter

Projeto inicial do sistema **CRM de Acordos** (teu pedido). Contém backend em Spring Boot com entidades básicas (Client, Agreement), segurança simples em memória, e Dockerfile para deploy.

**Email do contato indicado:** Lucasamado661@gmail.com

## Como rodar localmente

Pré-requisitos: Java 17, Maven, PostgreSQL (opcional)

1. Configurar o banco (ou usar H2 se preferir).
2. Ajustar `src/main/resources/application.properties` ou usar variáveis de ambiente:
   - `JDBC_DATABASE_URL`
   - `JDBC_DATABASE_USERNAME`
   - `JDBC_DATABASE_PASSWORD`
3. Build: `mvn clean package`
4. Run: `java -jar target/crm-de-acordos-0.0.1-SNAPSHOT.jar`

## Deploy gratuito recomendado

### Opção A — Render (recomendado)
1. Crie uma conta em https://render.com (use seu e-mail).
2. Crie um novo **Web Service** -> Conecte seu repositório Git (GitHub/GitLab).
3. Configure build command: `mvn clean package`
4. Start command: `java -jar target/crm-de-acordos-0.0.1-SNAPSHOT.jar`
5. Adicione um **PostgreSQL** managed service no Render e copie a `DATABASE_URL`.
6. Configure as variáveis de ambiente no Web Service:
   - `JDBC_DATABASE_URL` = <DATABASE_URL adaptada para JDBC>
   - `JDBC_DATABASE_USERNAME`
   - `JDBC_DATABASE_PASSWORD`
7. Deployar — o Render fará build e publicará uma URL pública.

### Opção B — Railway
Passos similares: crie app, adicione PostgreSQL, configure variáveis e deploy com Maven build.

### Observações
- Para publicar eu preciso de **acesso à conta de hospedagem** (ou um token/permissão) para executar o deploy por você. Se preferir, posso te guiar passo-a-passo enquanto você cria a conta e conecta o repositório.
- Incluí um Dockerfile caso prefira subir um container (ex: Railway, Render ou outros).

## Endpoints disponíveis (inicial)
- `GET /api/clients` — listar clientes
- `POST /api/clients` — criar cliente
- `GET /api/agreements` — listar acordos
- `POST /api/agreements` — criar acordo

## Próximos passos que eu posso executar agora
- Adicionar front-end básico (React) integrado.
- Implementar autenticação com banco e roles reais.
- Criar páginas administrativas (dashboard, gráficos).
- Preparar CI/CD para deploy automático (Render/GitHub Actions).
- Se quiser que eu publique de fato, me autorize a usar uma conta de hospedagem (ou me forneça instruções/token).

