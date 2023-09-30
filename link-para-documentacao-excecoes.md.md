# **Classe QuartoOcupadoException**

## ***Descrição:***
A classe `QuartoOcupadoException` é uma exceção personalizada lançada quando uma tentativa de reserva de quarto é feita, mas o quarto já está ocupado.

## ***Construtor:***

- `QuartoOcupadoException(String mensagem)`: Cria uma instância de QuartoOcupadoException com uma mensagem de erro específica.
    - Parâmetros:
        - `mensagem` (String): Mensagem de erro que descreve a exceção.
    - Retorno: Nenhum.

## ***Exemplo de Uso***
```java
try {
    if (quarto.getStatus()) {
        throw new QuartoOcupadoException("O quarto já está ocupado.");
    }

    // Realize a reserva do quarto
} catch (QuartoOcupadoException e) {
    System.out.println(e.getMessage());
    // Trate a exceção aqui, se necessário
}
``` 

--- 

# **Classe QuartoReservadoException**

## ***Descrição:***
A classe `QuartoReservadoException` é uma exceção personalizada lançada quando ocorre uma tentativa de reserva de quarto, mas o quarto já está reservado por outro cliente.

## ***Construtor:***

- `QuartoReservadoException(String mensagem)`: Cria uma instância de QuartoReservadoException com uma mensagem de erro específica.
    - Parâmetros:
        - `mensagem` (String): Mensagem de erro que descreve a exceção.
    - Retorno: Nenhum.
## ***Exemplo de Uso:***

```java
public void reservarQuarto(Quarto quarto, String nomeCliente) {
    try {
        if (quarto.getStatus()) {
            throw new QuartoReservadoException("O quarto " + quarto.getNumero() + " já está reservado por outro cliente.");
        }

        // Realize a reserva do quarto
    } catch (QuartoReservadoException e) {
        System.out.println(e.getMessage());
        // Trate a exceção aqui, se necessário
    }
}
```
---

# **Classe SenhaIncorretaException**

## ***Descrição:***
A classe `SenhaIncorretaException` é uma exceção personalizada lançada quando a senha inserida pelo cliente não corresponde à senha armazenada para o cliente.

## ***Construtor:***

- `SenhaIncorretaException(String mensagem)`: Cria uma instância de SenhaIncorretaException com uma mensagem de erro específica.
    - Parâmetros:
        - `mensagem` (String): Mensagem de erro que descreve a exceção.
    - Retorno: Nenhum.

## ***Uso:***
1. Capture e trate as exceções em partes relevantes do código onde a reserva de quartos ou verificações de senha são realizadas.
2. Use essas exceções personalizadas para lidar com situações específicas de erro.

## ***Exemplo de Uso:***

```java
try {
    if (quarto.getStatus()) {
        throw new QuartoOcupadoException("O quarto já está ocupado.");
    }
    
    // Realize a reserva do quarto
} catch (QuartoOcupadoException e) {
    System.out.println(e.getMessage());
}
```
