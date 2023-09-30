# **Classe QuartoComum**

## ***Descrição:***
A classe `QuartoComum` representa um quarto comum de hotel no Sistema de Reservas de Hotel. Ela é uma subclasse da classe `Quarto` e herda seus atributos e métodos. Adicionalmente, ela define as comodidades específicas de um quarto comum.

## ***Atributos (herdados de Quarto):***
- `numQuarto` (int): Número do quarto.
- `statusQuarto` (boolean): Indica se o quarto está ocupado (true) ou livre (false).
- `nomeReserva` (String): Nome do cliente que reservou o quarto (vazio se não estiver reservado).
- `precoDiaria` (double): Preço da diária do quarto.
- `comodidades` (String): Descrição das comodidades do quarto.

## ***Construtor (herdado de Quarto):***

- `QuartoComum(int numQuarto)`: Cria um objeto QuartoComum com número de quarto especificado e define comodidades específicas.
    - Parâmetros:
        - `numQuarto` (int): Número do quarto.
    - Retorno: Nenhum.

## ***Uso:***
1. Crie uma instância da classe `QuartoComum` para cada quarto comum disponível no hotel.
2. Utilize os métodos herdados da classe `Quarto` para acessar informações sobre o quarto comum.

## ***Exemplo de Uso:***

```java
QuartoComum quartoComum = new QuartoComum(101);
quartoComum.reservado("NomeDoCliente");
quartoComum.checkout();
```
