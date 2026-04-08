# Encurtador de URLs

API REST para encurtar URLs longas, gerando links compactos e fáceis de compartilhar. As URLs encurtadas expiram automaticamente após **1 minuto**.

## Tecnologias

- Java 21
- Spring Boot 3.3.0
- MongoDB
- Docker

## Pré-requisitos

- Java 21+
- Maven
- Docker

## Como Rodar

**1. Suba o banco de dados com Docker:**

```bash
cd docker
docker compose up -d
```

Isso inicializa um container MongoDB na porta `27017` com as credenciais configuradas em `application.properties`.

**2. Execute a aplicação:**

```bash
./mvnw spring-boot:run
```

Ou rode diretamente a classe principal `ApiUrlShortenerApplication`.

A API estará disponível em `http://localhost:8080`.

## Endpoints

### Encurtar URL

Gera um ID aleatório (5–10 caracteres) e salva o mapeamento para a URL original.

**`POST /shorten-url`**

**Request:**
```json
{
    "url": "https://www.exemplo.com/pagina-muito-longa"
}
```

**Response `200 OK`:**
```json
{
    "url": "http://localhost:8080/aB3xY"
}
```

---

### Redirecionar

Redireciona para a URL original a partir do ID gerado. Retorna `404` caso o ID não exista ou a URL tenha expirado.

**`GET /{id}`**

**Response `302 Found`** — redireciona para a URL original.

**Response `404 Not Found`** — ID inválido ou URL expirada.

## Estrutura do Projeto

```
src/main/java/com/example/api_url_shortener/
├── controller/   # UrlController — endpoints da API
├── dto/          # ShortenUrlRequestDto, ShortenUrlResponseDto
├── entities/     # UrlEntity — modelo persistido no MongoDB
├── repository/   # UrlRepository — acesso ao banco
└── service/      # UrlService — lógica de negócio
```

## Configuração

As configurações do banco estão em `src/main/resources/application.properties`:

| Propriedade | Valor padrão |
|---|---|
| Host | `localhost` |
| Porta | `27017` |
| Database | `urlshortenerdb` |
| Usuário | `admin` |
| Senha | `admin` |
