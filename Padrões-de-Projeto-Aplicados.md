Embora o projeto não tenha complexidade para exigir padrões de projeto complexos como Factory ou Singleton, alguns princípios e padrões arquiteturais foram aplicados:

## Service Class / Controller: 
   A classe SistemaAtendimento atua como uma classe de serviço ou um controlador central. Ela não representa uma entidade de dados (como Cliente), mas sim orquestra o fluxo da aplicação, centralizando a lógica de negócio e o estado geral do sistema (total de vendas, total de atendimentos). Isso separa as responsabilidades e evita que as classes de modelo (Cliente, Produto) contenham lógica de aplicação.

## Utility Class: 
   A classe ConsoleUtils é um exemplo de classe utilitária. Ela agrupa um conjunto de métodos estáticos relacionados a uma tarefa específica (leitura e validação de entrada do console), promovendo a reutilização de código e mantendo as outras classes mais limpas e focadas em suas responsabilidades principais.