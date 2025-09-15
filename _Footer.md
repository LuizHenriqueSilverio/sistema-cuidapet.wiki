# Bem-vindo ao Sistema Cuidapet!

Este projeto representa a implementação de um sistema de autoatendimento para um pet shop, desenvolvido como parte dos estudos em Tópicos Especiais em Computação. O objetivo foi criar uma aplicação de console funcional e bem estruturada, aplicando conceitos fundamentais de desenvolvimento de software.

## O Que Foi Feito?

O **Sistema Cuidapet** é uma aplicação em Dart que simula um terminal de autoatendimento, permitindo que os clientes comprem produtos e serviços de forma interativa.

As principais funcionalidades desenvolvidas incluem:

* **Fluxo de Atendimento ao Cliente**: Um processo completo que guia o usuário desde a identificação e cadastro de seu pet, passando pela escolha de itens, até a finalização da compra.
* **Carrinho de Compras Dinâmico**: Os clientes podem adicionar produtos e serviços ao carrinho, visualizar o subtotal e, ao final, escolher a forma de pagamento.
* **Lógica de Negócio**: Foram implementadas regras como um limite de itens no carrinho e um desconto automático de 10% para pagamentos em dinheiro.
* **Área Restrita para Funcionários**: Uma seção protegida por senha (`cuidapetrestrito`) que permite o lançamento manual de vendas, simulando uma operação interna.
* **Geração de Relatórios**: Ao final da execução, o sistema consolida e exibe um relatório simples com o total de clientes atendidos e o faturamento do período.

## Arquitetura e Tecnologia

O sistema foi construído sobre uma base sólida de **Programação Orientada a Objetos (POO)**, utilizando classes para modelar as entidades do negócio (`Cliente`, `Produto`, `Carrinho`). A estrutura do projeto foi organizada para separar as responsabilidades, com pastas dedicadas para modelos, serviços e utilitários, visando um código limpo e de fácil manutenção.

## Explore a Documentação

Esta Wiki serve como a documentação técnica central do projeto. Utilize o menu de navegação (ou os links na barra lateral) para explorar em detalhes:

* Os **Diagramas UML** (Caso de Uso e Classe) para uma visão visual da arquitetura.
* Os **Paradigmas e Padrões** que guiaram o desenvolvimento.
* O **Registro de Decisões Técnicas** com as justificativas para as escolhas feitas.

Obrigado pela visita!