# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 30 de Agosto de 2025  
Empresa: FarmaVirtual  
Responsável: Cristhian Campelo

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa FarmaVirtual, realizado por Cristhian Campelo. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de desenvolver uma plataforma digital para farmácia que permitisse a venda online de medicamentos de forma segura e eficiente.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- Amazon S3 e CloudFront
- Hospedagem e distribuição de conteúdo web
- Desenvolvemos uma aplicação web para a farmácia com catálogo de medicamentos, sistema de carrinho de compras e área do cliente. O S3 foi utilizado para hospedar os arquivos da aplicação, enquanto o CloudFront garante que os usuários tenham acesso rápido ao site independente de sua localização geográfica.

Etapa 2: 
- AWS Lambda e API Gateway
- Processamento de dados e criação de APIs
- Criamos as funcionalidades do sistema como cadastro de produtos, gerenciamento de pedidos e controle de usuários através de funções Lambda. O API Gateway foi configurado para expor essas funcionalidades de forma segura, permitindo que a aplicação web se comunique com o backend.

Etapa 3: 
- AWS Cognito e DynamoDB
- Autenticação de usuários e armazenamento de dados
- Implementamos um sistema de login seguro onde clientes podem criar contas e fazer pedidos, e administradores podem gerenciar o sistema. O DynamoDB armazena todas as informações de produtos, usuários e pedidos de forma rápida e confiável.

## Conclusão
A implementação das ferramentas AWS na empresa FarmaVirtual resultou na criação de uma plataforma digital moderna e eficiente para o comércio eletrônico de medicamentos. O projeto conseguiu reduzir custos operacionais, melhorar a experiência do cliente e proporcionar maior escalabilidade para o negócio. Recomendamos a continuidade do uso dessas tecnologias e a avaliação de novos serviços AWS que possam agregar ainda mais valor à operação da empresa.

## Anexos

- Documentação oficial Amazon S3: https://docs.aws.amazon.com/s3/
- Documentação oficial Amazon CloudFront: https://docs.aws.amazon.com/cloudfront/
- Documentação oficial AWS Lambda: https://docs.aws.amazon.com/lambda/
- Documentação oficial Amazon API Gateway: https://docs.aws.amazon.com/apigateway/
- Documentação oficial AWS Cognito: https://docs.aws.amazon.com/cognito/
- Documentação oficial Amazon DynamoDB: https://docs.aws.amazon.com/dynamodb/
- AWS Well-Architected Framework: https://aws.amazon.com/architecture/well-architected/
- AWS Pricing Calculator: https://calculator.aws/

Assinatura do Responsável pelo Projeto:

Cristhian Campelo.
