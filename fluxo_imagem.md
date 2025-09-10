# Explicação do Fluxo da Arquitetura

## Arquivo local / Sistema de Arquivos
Um usuário ou sistema possui arquivos que precisam ser processados e armazenados.

A transferência inicial é feita usando o **AWS CLI** (`aws s3 cp` ou comandos similares), que permite enviar arquivos do seu ambiente local para o **S3** de forma segura.

---

## Amazon S3 (Simple Storage Service)
O **S3** atua como armazenamento de objetos escalável e durável.

O upload do arquivo para um bucket S3 pode ser configurado para acionar eventos (**triggers**).

Na imagem, o evento de upload é usado como gatilho para disparar uma função **Lambda**.

---

## AWS Lambda
O **Lambda** é um serviço de computação *serverless* que executa código em resposta a eventos, sem necessidade de gerenciar servidores.

Aqui, ele é acionado automaticamente pelo evento do **S3**.

A função Lambda processa o arquivo enviado, podendo transformar, validar ou extrair informações.

 - Serverless: Você não precisa criar ou manter servidores. A AWS cuida da infraestrutura.
---

## Amazon DynamoDB
Após o processamento, os dados resultantes são armazenados no **DynamoDB**, que é um banco de dados **NoSQL** totalmente gerenciado e de alta performance.

Essa etapa garante que os dados processados pelo Lambda fiquem persistidos e possam ser consultados rapidamente.

---

## Resumo do fluxo

Upload do arquivo → S3 → Evento dispara Lambda → Processamento do arquivo → Persistência em DynamoDB

Essa arquitetura é **serverless**, **escalável** e minimiza a necessidade de gerenciar infraestrutura.
