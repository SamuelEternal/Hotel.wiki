# **Classe Cliente**

## ***Descrição:***
A classe `Cliente` representa um cliente do Sistema de Reservas de Hotel. Ela armazena informações sobre o cliente, como nome, senha e quarto reservado.

## ***Atributos:***
- `nomeCliente` (String): Nome do cliente.
- `password` (String): Senha do cliente.
- `quartoReservado` (Quarto): Referência ao quarto atualmente reservado pelo cliente.

## ***Construtor:***

- `Cliente(String nomeCliente, String password)`: Cria um objeto Cliente com nome e senha especificados.
    - Parâmetros:
        - `nomeCliente` (String): Nome do cliente.
        - `password` (String): Senha do cliente.
    - Retorno: Nenhum.

## ***Métodos:***

- `reservarQuarto(Quarto quarto, String nomeCliente, String password, String tipoQuarto)`: Permite que o cliente reserve um quarto.
    - Parâmetros:
        - `quarto` (Quarto): O quarto a ser reservado.
        - `nomeCliente` (String): Nome do cliente.
        - `password` (String): Senha do cliente.
        - `tipoQuarto` (String): Tipo de quarto a ser reservado (ex.: "Quarto Comum").
    - Retorno: Nenhum.

- `getNome()`: Retorna o nome do cliente.
    - Parâmetros: Nenhum.
    - Retorno: `String`.

- `setNome(String nomeNovo)`: Define um novo nome para o cliente.
    - Parâmetros:
        - `nomeNovo` (String): Novo nome do cliente.
    - Retorno: Nenhum.

- `getPassword()`: Retorna a senha do cliente.
    - Parâmetros: Nenhum.
    - Retorno: `String`.

- `setPassword(String senhaNova)`: Define uma nova senha para o cliente.
    - Parâmetros:
        - `senhaNova` (String): Nova senha do cliente.
    - Retorno: Nenhum.

- `getQuartoReservado()`: Retorna o quarto atualmente reservado pelo cliente.
    - Parâmetros: Nenhum.
    - Retorno: `Quarto`.

- `setQuartoReservado(Quarto quartoReservado)`: Define o quarto atualmente reservado pelo cliente.
    - Parâmetros:
        - `quartoReservado` (Quarto): Quarto a ser reservado.
    - Retorno: Nenhum.

- `passwordCheck(String password, String nomeCliente)`: Verifica se a senha inserida corresponde à senha do cliente.
    - Parâmetros:
        - `password` (String): Senha a ser verificada.
        - `nomeCliente` (String): Nome do cliente para o qual a senha está sendo verificada.
    - Retorno: `boolean`.

## ***Uso:***
1. Crie uma instância da classe `Cliente` para cada cliente no sistema.
2. Utilize os métodos para acessar e modificar as informações do cliente, bem como para realizar reservas de quartos.

## ***Exemplo de Uso:***

```java
Cliente cliente = new Cliente("NomeDoCliente", "Senha123");
cliente.reservarQuarto(quarto, cliente.getNome(), cliente.getPassword(), "Quarto Comum");
```

Esta documentação serve como referência para a classe `Cliente` e pode ser adaptada e expandida de acordo com as necessidades do seu projeto.