# Sistema Bancário Otimizado em Python

Projeto desenvolvido como parte de um desafio prático de Python, com o objetivo de simular operações básicas de um sistema bancário utilizando conceitos fundamentais da linguagem.

## Funcionalidades

- Depósito de valores
- Saque com limite por operação
- Controle de número máximo de saques
- Consulta de extrato
- Cadastro de usuários
- Criação de contas bancárias
- Listagem de contas cadastradas

## Regras de Negócio

- O valor máximo para saque é de R$500 por operação
- Cada conta pode realizar até 3 saques por sessão
- Usuários são identificados pelo CPF
- Não é permitido cadastrar dois usuários com o mesmo CPF
- Uma conta pertence a apenas um usuário
- Um usuário pode possuir mais de uma conta
- As contas são criadas com número sequencial
- A agência é fixa ("0001")

## Conceitos aplicados

- Funções em Python
- Modularização de código
- Parâmetros posicionais e nomeados (`/` e `*`)
- Estruturas de repetição
- Estruturas condicionais
- Listas e dicionários
- Tratamento de exceções (`try/except`)
