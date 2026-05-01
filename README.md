# Sprint 3 - Totem Inteligente Flex Media

## Objetivo

Desenvolver uma solucao em nuvem para um Totem Inteligente da Flex Media, voltado ao atendimento de visitantes em um zoologico.

A aplicacao permite que o visitante faca perguntas em uma interface simples de totem. A pergunta e enviada para uma API Python Flask, hospedada em uma instancia EC2 da AWS. A API consulta uma base de conhecimento interna armazenada no Amazon RDS PostgreSQL com pgvector e retorna uma resposta baseada nos documentos mais relevantes.

## Problema

O zoologico recebe duvidas repetitivas dos visitantes, como:

- Quais animais posso visitar?
- O zoologico tem acessibilidade?
- Onde fica o refeitorio?
- Posso alimentar os animais?
- O que fazer em caso de emergencia?

A solucao automatiza esse atendimento utilizando RAG, embeddings e busca vetorial.

## Arquitetura da Solucao

Fluxo principal:

Interface do Totem -> API Python Flask na EC2 -> Geracao de embedding -> Amazon RDS PostgreSQL com pgvector -> Busca vetorial -> Resposta baseada na base de conhecimento.

## Tecnologias Utilizadas

- AWS EC2
- Amazon RDS PostgreSQL
- pgvector
- Python
- Flask
- Sentence Transformers
- Modelo all-MiniLM-L6-v2
- HTML, CSS e JavaScript
- DBeaver

## Banco de Dados

O banco utilizado foi o Amazon RDS PostgreSQL com a extensao pgvector habilitada.

A tabela principal utilizada foi documents, com os campos:

- id
- filename
- content
- embedding

O campo embedding foi configurado como vector(384), pois o modelo all-MiniLM-L6-v2 gera vetores com 384 dimensoes.

## Base de Conhecimento

A base de conhecimento interna possui 5 documentos:

- quais_animais_posso_visitar.txt
- acessibilidade.txt
- refeitorio.txt
- alimentar_animais.txt
- emergencia.txt

Esses documentos representam duvidas comuns dos visitantes do zoologico.

## Endpoints da API

GET /api/data

Endpoint usado para testar se a API esta ativa.

POST /upload

Endpoint usado para enviar documentos para a base de conhecimento.

GET /documents

Endpoint usado para listar os documentos cadastrados.

POST /ask_all

Endpoint usado para fazer perguntas e consultar a base vetorial.

GET /totem

Endpoint usado para exibir a interface simples do Totem Inteligente Flex Media.

## Exemplo de Teste

Pergunta:

Posso alimentar os animais durante a visita?

Resultado esperado:

Arquivo encontrado: alimentar_animais.txt

Resposta: Nao e permitido alimentar os animais durante a visita ao zoologico.

## Como Executar

Na pasta back, ativar o ambiente virtual:

source venv/bin/activate

Configurar as variaveis de ambiente do banco RDS:

export DB_HOST=ENDPOINT_DO_RDS
export DB_NAME=postgres
export DB_USER=postgres
export DB_PASSWORD=SENHA_DO_BANCO

Executar a API:

python main.py

A aplicacao roda na porta 5000.

## Conclusao

A solucao implementa uma aplicacao em nuvem com API Python na EC2, banco PostgreSQL no Amazon RDS, extensao pgvector, embeddings, busca vetorial e uma interface simples de totem. O sistema permite que visitantes facam perguntas e recebam respostas baseadas em uma base de conhecimento interna do zoologico.
