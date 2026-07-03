# Arquitetura de Processamento de Arquivos - AWS (S3 / EC2 / Lambda)

Este repositório apresenta o desenho de arquitetura de uma solução serverless orientada a eventos na AWS, desenvolvida como parte do desafio prático da DIO.

## 🗺️ Fluxo da Arquitetura

1. **Entrada de Dados:** O usuário ou cliente envia um arquivo ou requisição para uma aplicação hospedada em uma instância **Amazon EC2**.
2. **Armazenamento:** A instância EC2 processa a entrada inicial e faz o upload do arquivo bruto de forma persistente para um bucket no **Amazon S3**.
3. **Notificação de Evento:** O upload aciona uma notificação de evento nativa do S3 (`ObjectCreated`).
4. **Processamento Serverless:** Este evento dispara automaticamente uma função **AWS Lambda**, que executa uma tarefa específica (como processamento de dados, redimensionamento de imagens ou extração de metadados) de forma 100% serverless, otimizando os custos de computação.
