# Estudo de PostgreSQL no Docker

Este repositório é um estudo prático para subir e configurar um banco de dados PostgreSQL usando Docker.

O objetivo é manter um ambiente simples para testes locais, aprendizado de configuração e ajustes de desempenho em um container com recursos limitados.

## Estrutura

- `docker-compose.yaml`: define o serviço do PostgreSQL, limites de CPU e memória, portas, volume persistente e healthcheck.
- `postgresql.conf`: arquivo de configuração customizado do PostgreSQL com parâmetros comentados para um cenário de 1 core e até 1 GB de RAM.

## Objetivo do estudo

- Entender como executar o PostgreSQL em container.
- Separar a configuração do banco em um arquivo dedicado.
- Ajustar consumo de memória e concorrência para ambiente pequeno.
- Manter um ambiente reproduzível para desenvolvimento e experimentação.

## Como subir

```bash
docker compose up -d
```

## Como parar

```bash
docker compose down
```

## Observação

Este material foi organizado com foco em estudo e laboratório local. Para uso em produção, é necessário revisar segurança, credenciais, backup, monitoramento e estratégia de alta disponibilidade.