# Checkpoint Docker Compose - DimDim

## Integrantes

- RM560671 - Gabriel Nakamura Ogata
- RM560628 - Guilherme Costeira Braganholo
- RM560494 - Julio Cesar Dias Vilella

---

## Arquitetura atual (antes da containerização)

A aplicação e o banco de dados rodavam diretamente na máquina local, com configuração manual do ambiente.

Problemas dessa abordagem:

- Dependência da máquina local
- Dificuldade de replicar ambiente
- Deploy manual
- Escalabilidade limitada

---

## Arquitetura futura (com Docker Compose)

A aplicação foi migrada para uma arquitetura containerizada utilizando Docker Compose.

Componentes:

- Container PostgreSQL (Banco de dados)
- Rede gerenciada pelo Docker
- Volume para persistência de dados
- Healthcheck para monitoramento do banco

---

## Como rodar o projeto

Na pasta do projeto execute:

```bash
docker compose up -d