# MaquinaCaf-P2
# Avaliação P2 - Linguagem de Programação - Prof. Bruno Zolotareff
Avaliação P2 - Linguagem de Programação - Prof. Bruno Zolotareff

Nomes: Pedro Henrique Oliveira Dias /
Davy Zanini

Máquina de Café com POO
Descrição do Projeto

Este projeto consiste no desenvolvimento de uma Máquina de Café utilizando a linguagem Java e os conceitos de Programação Orientada a Objetos (POO). A aplicação simula uma máquina de café com 6 sabores diferentes, permitindo ao usuário acessar um menu e selecionar a bebida desejada.

Para o desenvolvimento foram utilizadas uma classe abstrata chamada Drink, uma classe concreta chamada Cafe e uma classe principal responsável pela execução do sistema.

Aplicação dos Conceitos de POO
Encapsulamento

O encapsulamento foi utilizado para proteger os dados das classes. Os atributos foram declarados como privados (private), permitindo que sejam acessados e modificados apenas por meio de métodos específicos.

Dessa forma, os dados permanecem protegidos e o sistema se torna mais seguro e organizado.

Herança

A herança foi aplicada através da classe abstrata Drink, que contém características comuns às bebidas.

A classe Cafe herda os atributos e métodos da classe Drink, reaproveitando código e facilitando futuras expansões do sistema.

Estrutura:

abstract class Drink
class Cafe extends Drink
Abstração

A abstração foi utilizada na criação da classe abstrata Drink.

Essa classe representa o conceito geral de uma bebida e define comportamentos que deverão ser implementados pelas classes filhas.

Assim, a classe Cafe implementa as funcionalidades específicas relacionadas ao preparo do café.

Como o Polimorfismo Poderia Ser Utilizado

O polimorfismo permite que um objeto seja tratado pelo tipo de sua classe pai, executando comportamentos específicos da classe filha.

Mesmo que a variável seja do tipo Drink, o método executado será o da classe Cafe.

Caso o sistema fosse expandido para outras bebidas, como:

class Cappuccino extends Drink
class CafeComLeite extends Drink
class ChocolateQuente extends Drink

o mesmo código poderia trabalhar com qualquer uma dessas classes:

Drink bebida = new Cappuccino();

ou

Drink bebida = new ChocolateQuente();

Isso torna o sistema mais flexível, reutilizável e fácil de manter.

Conclusão

A utilização da Programação Orientada a Objetos permitiu desenvolver uma aplicação organizada e de fácil manutenção. Os conceitos de Encapsulamento, Herança e Abstração foram aplicados diretamente na estrutura das classes, enquanto o Polimorfismo possibilita a expansão do sistema para novos tipos de bebidas sem a necessidade de alterar a lógica principal da aplicação.
