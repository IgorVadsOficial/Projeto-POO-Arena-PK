# ⚔️ Arena PK:

Arena PK é uma demonstração acadêmica de batalhas Pokémon por turnos,
desenvolvida em Python para a disciplina de **Programação Orientada a Objetos
(POO)** do curso de **Análise e Desenvolvimento de Sistemas (ADS)** no
**Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Norte
(IFRN), Campus Pau dos Ferros**.

Criado por **Igor Vinicius**, **Guilherme Bernardo** e **Maria Eduarda**.

O projeto separa o domínio da interface: os módulos em `dominio/` implementam
as regras de Pokémon, treinadores, habilidades, itens e batalhas. A interface
atual é uma demonstração textual construída em `dominio/demo.py` com a
biblioteca `rich`.

> **Estado atual:** domínio, sistema de batalha por turnos e demonstração
> no terminal estão implementados. `jogo.py` continua vazio e não inicia uma
> aplicação separada.

## ✨ Funcionalidades implementadas:

- Criação de treinadores com nome obrigatório e equipes de 1 a 6 Pokémon.
- Pokémon com nome, tipos, HP máximo e atual, atributos físicos e especiais,
  habilidades e estado de nocaute.
- Troca do Pokémon ativo e escolha automática do próximo membro disponível
  após um nocaute.
- Catálogo de habilidades físicas, especiais e de cura agrupadas por tipos.
- Ataques com cálculo baseado em poder, atributos do atacante e do defensor,
  precisão, PP e bônus STAB.
- Habilidades de cura que recuperam parte do HP máximo do usuário.
- Inventário inicial de cada treinador:
  - 2 Poções de Cura, que restauram 20 pontos de HP.
  - 1 Reviver, que revive um aliado com 50% do HP máximo.
  - 2 Elixires, que restauram 10 PP de uma habilidade selecionada.
- Uso da Poção de Cura no Pokémon ativo e seleção manual de aliados para
  Reviver e habilidades para Elixir.
- Menu textual com ações de atacar, trocar, usar item ou desistir.
- Adversário controlado pelo computador com escolhas aleatórias de habilidades
  disponíveis e troca aleatória quando não há PP.
- Verificação automática do vencedor, contagem de turnos e resumo ao final.
- Interface do terminal com painéis, tabelas e regras usando `rich`.

## 🎮 Demonstração:

A equipe inicial controlada pelo jogador é formada por:

- Pikachu
- Squirtle
- Charmander

Todos começam com sua equipe configurada no arquivo `dominio/demo.py`. Os
pokémons possuem os atributos, tipos e habilidades definidos na demonstração.

O jogador pode escolher entre os adversários:

- **Brock:** Geodude, Bulbassauro e Pidgey.
- **Misty:** Psyduck, Staryu e Starmie.

Durante a batalha, o jogador escolhe uma ação numerada em cada turno:

1. atacar com uma das habilidades disponíveis;
2. trocar o Pokémon ativo;
3. usar um item do inventário;
4. desistir.

O adversário ocupa o turno seguinte e atua automaticamente. A batalha termina
quando todos os Pokémon de um treinador são nocauteados ou quando o jogador
desiste.

## 🧩 Modelo do domínio:

| Classe ou interface | Responsabilidade |
| --- | --- |
| `Atacavel` | Interface abstrata com métodos de dano e nocaute. |
| `Pokemon` | Guarda atributos, HP, tipos, estado de nocaute e habilidades. |
| `Habilidade` | Representa golpes ou cura, com poder, tipo, categoria, precisão e PP. |
| `Item` | Classe abstrata para itens utilizáveis no Pokémon. |
| `PocaoDeCura` | Recupera uma quantidade fixa de HP. |
| `Reviver` | Restaura um Pokémon nocauteado com parte do HP máximo. |
| `Elixir` | Restaura o PP de uma habilidade selecionada. |
| `Treinador` | Mantém nome, equipe, Pokémon ativo e inventário. |
| `Batalha` | Controla turnos, ações, substituições, resultado e vencedor. |

As classes usam encapsulamento por propriedades, herança das classes abstratas
`Atacavel` e `Item`, além de polimorfismo na execução dos itens e habilidades.
O diagrama de referência está em
[docs/diagrama_pokemon_uml.png](docs/diagrama_pokemon_uml.png).

## 📁 Estrutura do projeto:

```text
.
├── dominio/
│   ├── batalha.py         # Fluxo e ações da batalha
│   ├── demo.py            # Demonstração executável no terminal
│   ├── habilidades.py     # Classe e catálogo de habilidades
│   ├── itens.py           # Classe abstrata e itens disponíveis
│   ├── pokemon.py         # Interface Atacavel e classe Pokemon
│   └── treinador.py       # Treinador e gerenciamento da equipe
├── docs/
│   └── diagrama_pokemon_uml.png
├── diarios/
│   ├── diario_igor.txt
│   ├── diario_guilherme.txt
│   └── diario_eduarda.txt
├── jogo.py                # Arquivo vazio no estado atual
├── LICENSE
└── README.md
```

Os arquivos `diario_igor.txt` e `diario_guilherme.txt` registram usos de
ferramentas de IA durante o desenvolvimento. O arquivo
`diario_eduarda.txt` está vazio no repositório atual.

## 🛠️ Tecnologias e requisitos:

- Python 3.9 ou superior, necessário pela sintaxe `list[...]` usada no projeto.
- Biblioteca [`rich`](https://rich.readthedocs.io/) para a interface textual.
- Git e GitHub para controle de versão.

Não há `requirements.txt`, `pyproject.toml`, pacote instalável nem suíte de
testes automatizados configurados.

## ⚠️ Limitações atuais:

- A implementação não inclui tabela de vantagem e desvantagem entre tipos.
- Não há nível, velocidade, golpes críticos ou estados de batalha como
  paralisia, apesar de alguns nomes e comentários sugerirem esses conceitos.
- Não há persistência de partidas ou interface gráfica.
- `jogo.py` não contém código e deve-se usar `dominio/demo.py` para executar
  a demonstração disponível.
- Não há testes automatizados no repositório.

## ▶️ Como executar:

Na raiz do repositório, instale a única dependência externa e execute:

```bash
python -m pip install rich
python dominio/demo.py
```

Caso `python` não esteja disponível no seu sistema, use `python3`:

```bash
python3 -m pip install rich
python3 dominio/demo.py
```

Ao iniciar, selecione **Brock**, **Misty** ou a opção para encerrar a demo.
Em seguida, use os números exibidos nos menus para executar cada ação.

## 📝 Licença:

Este projeto está licenciado sob a [Licença MIT](LICENSE).

## 👥 Equipe:

- [Igor Vinicius](https://github.com/IgorVadsOficial)
- [Guilherme Bernardo](https://github.com/Guilherme-Souza-DTC)
- [Maria Eduarda](https://github.com/EduardaFernandes-Rocha)
