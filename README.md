# Escrevendo Classes de Um Jogo

Desafio prático final do Módulo 7 (Estruturas de Dados e Objetos) do curso **Formação Lógica de Programação** da DIO.

## Descrição

Implementação em JavaScript (Node.js) de uma classe `Heroi` genérica que representa um herói de aventura com propriedades e comportamento de ataque polimórfico baseado no tipo.

## Tabela de Tipos e Ataques

| Tipo | Ataque |
|------|--------|
| `mago` | magia |
| `guerreiro` | espada |
| `monge` | artes marciais |
| `ninja` | shuriken |

## Conceitos Demonstrados

1. **Classes** (ES6+ `class` syntax)
2. **Constructor** com parâmetros
3. **Propriedades de instância** (`this.nome`, `this.idade`, `this.tipo`)
4. **Método de instância** (`atacar()`)
5. **Estrutura de decisão** (`switch`) para mapear `tipo` → `ataque`
6. **Template strings** (`` `o ${this.tipo} atacou usando ${ataque}` ``)
7. **Instanciação** com `new`

## Pré-requisitos

- Node.js instalado (versão 14+ recomendada)
- npm (geralmente vem com Node.js)

## Instalação

```bash
# Clone o repositório
git clone <url-do-repositorio>

# Entre no diretório
cd classes-jogos

# Instale as dependências
npm install
```

## Como Executar

```bash
npm start
# ou
node heroi.js
```

## Exemplo de Uso

```bash
$ node heroi.js
o mago atacou usando magia
o guerreiro atacou usando espada
o monge atacou usando artes marciais
o ninja atacou usando shuriken
```

## Casos de Teste

| Nome | Idade | Tipo | Saída Esperada |
|------|-------|------|----------------|
| Gandalf | 1000 | mago | o mago atacou usando magia |
| Aragorn | 35 | guerreiro | o guerreiro atacou usando espada |
| Liang | 28 | monge | o monge atacou usando artes marciais |
| Hanzo | 30 | ninja | o ninja atacou usando shuriken |

## Restrições do Desafio

- Não usar herança (`extends`) — classe genérica apenas
- Não usar `console.log` fora do método `atacar()`
- Código limpo, legível, em JavaScript moderno (ES6+)

## Tecnologias

- JavaScript (Node.js)
- ES6+ Classes

## Licença

MIT