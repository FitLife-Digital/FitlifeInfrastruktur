# FitlifeInfrastruktur

Fælles infrastruktur til FitLife Digital: MongoDB, RabbitMQ og Vault, startet med Docker Compose.

## Kom i gang
1. Kopiér `.env.example` til `.env`, og udfyld værdierne:
   `cp .env.example .env`
2. Læg `cert.pem` og `key.pem` i mappen `vault/` (lavet som i Vault-modulet).
3. Start: `docker compose up -d`
4. Tjek: `docker compose ps`

## Adresser
- MongoDB: `localhost:27017`
- RabbitMQ: http://localhost:15672 (guest / guest)
- Vault: https://localhost:8200 (log ind med token fra `.env`)