
# **Classe Main**

## ***Descrição:***
A classe `Main` é a classe principal do Sistema de Reservas de Hotel. Ela gerencia o fluxo principal do programa, incluindo opções de login, cadastro, reserva de quartos e checkout.

## ***Atributos:***
- `clientes` (List<Cliente>): Armazena a lista de clientes registrados no sistema.
- `clienteLogado` (Cliente): Mantém o cliente atualmente logado no sistema.
- `scanner` (Scanner): Utilizado para entrada de dados do usuário.
- `quartoComum` (QuartoComum): Representa um quarto comum disponível.
- `quartoPremium` (QuartoPremium): Representa um quarto premium disponível.

## ***Métodos:***

- `main(String[] args)`: Método principal que inicia o programa.
    - Parâmetros: `args` (String[]): Argumentos da linha de comando (não utilizado).
    - Retorno: Nenhum.

- `iniciar()`: Inicia o sistema e exibe o menu principal para o usuário.

- `fazerLogin()`: Realiza o processo de login para o cliente.

- `fazerCadastro()`: Permite que um novo cliente seja cadastrado no sistema.

- `menuPrincipal()`: Exibe o menu principal com opções disponíveis para o cliente logado.

- `verQuartosDisponiveis(QuartoComum quartoComum, QuartoPremium quartoPremium)`: Mostra os quartos disponíveis para reserva.

- `verificarSenha()`: Permite que o cliente verifique se a senha inserida está correta.

- `fazerCheckout()`: Realiza o checkout para o cliente logado, liberando o quarto.

- `encontrarClientePorNome(String nomeUsuario)`: Procura um cliente na lista pelo nome de usuário.

- `nomeUsuarioExistente(String nomeUsuario)`: Verifica se um nome de usuário já existe na lista de clientes.

## ***Uso:***
1. Execute o programa Java.
2. Siga as instruções exibidas no console para fazer login, cadastrar-se ou realizar outras operações.

## ***Exemplo de Uso:***

```java
public static void main(String[] args) {
    Main main = new Main();
    main.iniciar();
}
```

