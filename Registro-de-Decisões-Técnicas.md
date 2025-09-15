## 1º Estrutura de Pacotes: 
  Decidiu-se por organizar o código em pastas (models, services, utils) para aplicar o princípio da Separação de Responsabilidades (Separation of Concerns). Isso torna o projeto mais fácil de navegar, manter e expandir.

## 2º Classe Abstrata ItemVenda: 
  Foi criada uma classe base abstrata para Produto e Servico para evitar duplicação de código (princípio DRY - Don't Repeat Yourself) e para permitir que o Carrinho trate ambos os tipos de forma polimórfica.

## 3º Validação de Entradas Centralizada: 
  Toda a lógica de leitura e validação de dados do console foi encapsulada na classe ConsoleUtils. A decisão foi tomada para evitar que o programa quebrasse com entradas inesperadas (ex: texto em vez de número) e para não poluir a classe de serviço principal com detalhes de I/O.

## 4º Uso do Pacote intl: 
  Para a formatação de data e hora no recibo, optou-se por usar o pacote intl, que é a solução padrão e mais robusta no ecossistema Dart, em vez de implementar uma solução manual, garantindo assim consistência e correção.

## 5º Classe Cliente como Contêiner de Sessão: 
  Foi criada a classe Cliente não apenas para guardar o nome, mas para servir como um contêiner para todos os dados de uma sessão de atendimento (nome do dono, dados do pet, carrinho de compras). Isso simplificou a passagem de dados entre os métodos e tornou o estado do atendimento mais coeso.