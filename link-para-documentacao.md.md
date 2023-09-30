## Arquitetura do Sistema

O sistema é organizado em três camadas distintas, cada uma com um papel específico na operação do sistema.

### Camada de Interface do Usuário (UI):

- A classe `Main` atua como a interface do usuário principal.
- Responsável por interagir com o usuário através de entrada e saída do console.
- Apresenta opções para fazer login, fazer cadastro, ver quartos disponíveis, verificar senha e fazer checkout.
- Recebe entrada do usuário e chama métodos apropriados na camada de lógica de aplicação.

### Camada de Lógica de Aplicação:

- A classe `Main` também funciona como a camada de lógica de aplicação.
- Coordena a execução do programa e gerencia a lógica de alto nível.
- Controla o fluxo do programa, chamando métodos em resposta às escolhas do usuário.
- Lida com a criação e gerenciamento de objetos `Cliente`, `Quarto` e suas interações.
- Gerencia as exceções lançadas durante a execução e as trata apropriadamente.

### Camada de Modelo de Dados:

-As classes `Cliente`, `Quarto`, `QuartoComum`, `QuartoPremium`, e exceções personalizadas (como `QuartoOcupadoException`, `QuartoReservadoException`, e `SenhaIncorretaException`) fazem parte desta camada.
- As classes de modelo de dados representam as entidades do sistema, seus atributos e comportamentos.
- As exceções personalizadas são usadas para lidar com casos excepcionais durante a execução.
- Fornece estruturas para armazenar dados de clientes e quartos, bem como métodos para interações específicas, como reservar quartos e fazer login.
