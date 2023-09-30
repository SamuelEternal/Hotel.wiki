
# Documentação do Sistema de Reservas de Hotel

Bem-vindo à documentação do Sistema de Reservas de Hotel. Este wiki fornece informações detalhadas sobre o funcionamento do sistema.

## Introdução

O Sistema de Reservas de Hotel é uma aplicação Java que permite aos clientes fazer login, reservar quartos de hotel comuns ou premium e realizar o checkout. A documentação abaixo descreve os principais componentes do sistema.

## Índice

- [Arquitetura do Sistema](#arquitetura-do-sistema)
- [Classe Main](#classe-main)
- [Classe Cliente](#classe-cliente)
- [Classe Quarto](#classe-quarto)
- [Classe QuartoComum](#classe-quartocomum)
- [Classe QuartoPremium](#classe-quartopremium)
- [Exceções Personalizadas](#exceções-personalizadas)

## Arquitetura do Sistema

O sistema é composto por diversas classes que desempenham papéis específicos. Aqui está uma visão geral da arquitetura:

![Arquitetura do Sistema](link-para-imagem-da-arquitetura.png)

## Classe Main

A classe `Main` é a classe principal do sistema e contém o método `main`. Ela é responsável por iniciar o sistema e gerenciar as opções de login e menu principal.

- [Código Fonte da Classe Main](link-para-codigo-fonte-main.java)
- [Documentação Completa da Classe Main](link-para-documentacao-main.md)

## Classe Cliente

A classe `Cliente` representa um cliente do hotel. Ela contém informações sobre o cliente, como nome, senha e quarto reservado.

- [Código Fonte da Classe Cliente](link-para-codigo-fonte-cliente.java)
- [Documentação Completa da Classe Cliente](link-para-documentacao-cliente.md)

## Classe Quarto

A classe `Quarto` é a classe base para os tipos de quarto, como Quarto Comum e Quarto Premium. Ela contém informações sobre o número do quarto, preço da diária e comodidades.

- [Código Fonte da Classe Quarto](link-para-codigo-fonte-quarto.java)
- [Documentação Completa da Classe Quarto](link-para-documentacao-quarto.md)

## Classe QuartoComum

A classe `QuartoComum` representa um quarto comum do hotel. Ela herda da classe `Quarto` e define as comodidades específicas.

- [Código Fonte da Classe QuartoComum](link-para-codigo-fonte-quartocomum.java)
- [Documentação Completa da Classe QuartoComum](link-para-documentacao-quartocomum.md)

## Classe QuartoPremium

A classe `QuartoPremium` representa um quarto premium do hotel. Ela herda da classe `Quarto` e define as comodidades específicas.

- [Código Fonte da Classe QuartoPremium](link-para-codigo-fonte-quartopremium.java)
- [Documentação Completa da Classe QuartoPremium](link-para-documentacao-quartopremium.md)

## Exceções Personalizadas

O sistema utiliza exceções personalizadas para lidar com situações excepcionais, como quartos ocupados ou senhas incorretas.

- [Código Fonte das Exceções Personalizadas](link-para-codigo-fonte-excecoes.java)
- [Documentação das Exceções Personalizadas](link-para-documentacao-excecoes.md)

## Contribuição

Contribuições para a documentação são bem-vindas! Se você identificar erros ou tiver sugestões de melhorias, sinta-se à vontade para contribuir.

Esta documentação é uma visão geral do sistema. Para obter detalhes completos, consulte os links para as documentações individuais das classes e exceções.

**Nota**: Substitua os links acima pelos links reais para os arquivos e documentações relevantes do seu projeto.

Dessa forma, você pode criar uma documentação de estilo wiki que fornece uma visão geral do seu sistema e links para informações mais detalhadas sobre classes específicas, métodos e exceções. Certifique-se de personalizar a documentação de acordo com o seu código e as necessidades do seu projeto.