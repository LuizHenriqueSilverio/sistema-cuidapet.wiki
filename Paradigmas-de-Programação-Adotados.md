O sistema foi desenvolvido utilizando predominantemente dois paradigmas de programação:

## Programação Orientada a Objetos (POO): Este foi o paradigma principal, conforme solicitado nos requisitos do projeto.

Justificativa: A POO foi escolhida por sua capacidade de modelar o problema de forma intuitiva e organizada. Entidades do mundo real, como Cliente, Produto, Servico e Carrinho, foram representadas como classes, cada uma com seus próprios atributos e comportamentos. Isso resultou em um código mais modular, reutilizável e de fácil manutenção. O uso de encapsulamento (ex: a classe Carrinho gerencia sua própria lista de itens), herança (ex: Produto e Servico herdam de ItemVenda) e polimorfismo (a lista no carrinho pode conter tanto Produtos quanto Serviços) foi fundamental para criar uma estrutura lógica e escalável.

## Programação Imperativa/Procedural: Este paradigma foi utilizado dentro dos métodos das classes.

Justificativa: A lógica de controle de fluxo (loops while, condicionais if/else, switch case) para interagir com o usuário e orquestrar as operações do sistema segue uma abordagem imperativa. Os métodos descrevem passo a passo "como" o sistema deve executar uma tarefa, como _executarAtendimentoCliente, que define a sequência exata de ações para atender um cliente. Essa abordagem é natural e direta para a lógica interna de um sistema orientado a objetos.