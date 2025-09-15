## 1º Dificuldade: Tratamento de Erros de Entrada do Usuário.

* Problema: O programa travava (FormatException) se o usuário digitasse um texto quando um número era esperado.

* Solução: Foi implementada a classe ConsoleUtils, que utiliza blocos try-catch para capturar exceções de formato. Se uma entrada for inválida, o sistema exibe uma mensagem de erro amigável e solicita a entrada novamente em um loop, garantindo a robustez da aplicação.

## 2º Dificuldade: Gerenciamento da Segurança de Nulos (Null Safety) do Dart.

* Problema: O compilador Dart gerou um erro ao tentar realizar uma operação matemática em uma variável que poderia ser nula (int?), impedindo a execução.

* Solução: O código foi refatorado para garantir que as operações fossem realizadas apenas em variáveis com valores confirmados (não nulos). A lógica de validação foi ajustada para que o fluxo de verificação fosse seguro e explícito, satisfazendo as exigências do compilador e prevenindo potenciais NullPointerExceptions em tempo de execução.