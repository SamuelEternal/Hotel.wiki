# **Classe Quarto**

***Descrição:***
A classe `Quarto` representa um quarto de hotel no Sistema de Reservas de Hotel. Ela armazena informações sobre o número do quarto, status de ocupação, preço da diária e comodidades.

## ***Atributos:***
- `numQuarto` (int): Número do quarto.
- `statusQuarto` (boolean): Indica se o quarto está ocupado (true) ou livre (false).
- `nomeReserva` (String): Nome do cliente que reservou o quarto (vazio se não estiver reservado).
- `precoDiaria` (double): Preço da diária do quarto.
- `comodidades` (String): Descrição das comodidades do quarto.

## ***Construtor:***

- `Quarto(int numQuarto, double precoDiaria, String comodidades)`: Cria um objeto Quarto com número, preço e comodidades especificados.
    - Parâmetros:
        - `numQuarto` (int): Número do quarto.
        - `precoDiaria` (double): Preço da diária do quarto.
        - `comodidades` (String): Comodidades do quarto.
    - Retorno: Nenhum.

## ***Métodos:***

- `getNumero()`: Retorna o número do quarto.
    - Parâmetros: Nenhum.
    - Retorno: `int`.

- `getStatus()`: Retorna o status de ocupação do quarto (true se ocupado, false se livre).
    - Parâmetros: Nenhum.
    - Retorno: `boolean`.

- `getPrecoDiaria()`: Retorna o preço da diária do quarto.
    - Parâmetros: Nenhum.
    - Retorno: `double`.

- `getComodidades()`: Retorna a descrição das comodidades do quarto.
    - Parâmetros: Nenhum.
    - Retorno: `String`.

- `reservado(String nomeCliente)`: Marca o quarto como reservado.
    - Parâmetros:
        - `nomeCliente` (String): Nome do cliente que está reservando o quarto.
    - Retorno: `boolean` (true se o quarto foi reservado com sucesso, false se já estiver ocupado).

- `checkout()`: Marca o quarto como disponível após o checkout do cliente.
    - Parâmetros: Nenhum.
    - Retorno: Nenhum.

## ***Uso:***
1. Crie uma instância da classe `Quarto` para cada quarto disponível no hotel.
2. Utilize os métodos para acessar informações sobre o quarto, como número, status e comodidades.
3. Realize reservas e checkouts de quartos usando os métodos apropriados.

## ***Exemplo de Uso:***

```java
Quarto quarto = new Quarto(101, 150.0, "Wi-Fi, TV, Banheiro");
quarto.reservado("NomeDoCliente");
quarto.checkout();
```

Esta documentação serve como referência para a classe `Quarto` e pode ser adaptada e expandida de acordo com as necessidades do seu projeto.