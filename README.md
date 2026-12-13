# ⚔️ Arena PK

Arena PK é um projeto em Python baseado em batalhas Pokémon por turnos,
o projeto foi desenvolvido por **Igor Vinicius**, **Guilherme Bernardo** e
**Maria Eduarda** no **Instituto Federal de Educação, Ciência e Tecnologia do
Rio Grande do Norte (IFRN) – Campus Pau dos Ferros**, no curso de **Análise e
Desenvolvimento de Sistemas (ADS)** como trabalho final da disciplina de Programação Orientada a Objetos (POO).

O projeto separa as regras do domínio da interface: os módulos em `dominio/`
implementam Pokémon, treinadores, habilidades, itens e o fluxo de batalha,
enquanto `jogo.py` permanece vazio no estado atual. A demonstração executável
é iniciada por `dominio/demo.py` e oferece uma interface textual formatada no
terminal.

> **Status:** domínio, batalha por turnos e demonstração terminal implementados.
> O arquivo `jogo.py` ainda não fornece um ponto de entrada completo do jogo.

## ✨ Funcionalidades atuais

- Criação e validação de treinadores e equipes de 1 a 6 Pokémon.
- Um Pokémon ativo por treinador e troca entre membros disponíveis da equipe.
- Pokémon com HP máximo, HP atual, tipos, atributos físicos e especiais e estado
  de nocaute.
- Habilidades físicas e especiais com tipo, poder, precisão, custo e PP.
- Cálculo de dano baseado nos atributos do atacante e do defensor, com bônus
  STAB quando o tipo do golpe corresponde ao tipo do Pokémon.
- Habilidade de cura que recupera parte do HP máximo.
- Poções de cura, Reviver e Elixir para restaurar HP ou PP.
- Batalhas por turnos com ações de atacar, trocar, usar item ou desistir.
- Adversário controlado por escolhas aleatórias entre habilidades disponíveis.
- Seleção automática de outro Pokémon após um nocaute.
- Interface visual no terminal construída com `rich`, incluindo tabelas, painéis,
  regras e indicadores de progresso das ações.
- Exibição do vencedor e da quantidade de turnos ao concluir uma batalha.

## 🎮 Como funciona

Cada batalha recebe dois treinadores e um Pokémon ativo para cada participante.
Durante o turno do jogador, o menu permite atacar, trocar de Pokémon, usar um
item ou desistir. O adversário escolhe aleatoriamente uma habilidade disponível
ou troca de Pokémon caso tenha PP insuficiente.

O vencedor é determinado quando o oponente perde todos os Pokémon utilizáveis.
A batalha registra o número de turnos e pode ser encerrada pelo jogador ao
desistir.

Na demonstração, o jogador pode enfrentar:

- **Brock**, com Geodude, Bulbassauro e Pidgey.
- **Misty**, com Psyduck, Staryu e Starmie.

A equipe inicial do jogador é composta por Pikachu, Squirtle e Charmander.

## 🧩 Diagrama UML

O diagrama de classes de referência está em
[docs/UML.png](docs/UML.png). Ele orienta o modelo do domínio e continua sendo
utilizado como referência para a evolução do projeto.

| Classe ou interface | Responsabilidade |
| --- | --- |
| `Atacavel` | Interface abstrata para objetos que recebem dano e podem ser nocauteados. |
| `Pokemon` | Mantém atributos, HP, estado de nocaute, habilidades e tipos. |
| `Habilidade` | Representa ataques e cura, incluindo poder, categoria e PP. |
| `Item` | Classe abstrata para itens utilizáveis em Pokémon. |
| `PocaoDeCura` | Recupera uma quantidade fixa de HP. |
| `Reviver` | Restaura um Pokémon nocauteado com parte do HP máximo. |
| `Elixir` | Restaura PP de uma habilidade. |
| `Treinador` | Mantém nome, equipe, Pokémon atual e inventário. |
| `Batalha` | Controla participantes, turnos, ações, substituições e vencedor. |

O projeto aplica encapsulamento, herança, abstração e polimorfismo. As classes
do domínio não dependem da interface para executar suas regras.

## 📁 Estrutura do projeto

```text
.
├── dominio/
│   ├── batalha.py         # Fluxo e ações da batalha
│   ├── demo.py            # Demonstração executável da batalha
│   ├── habilidades.py     # Classe e catálogo de habilidades
│   ├── itens.py           # Classe abstrata e itens disponíveis
│   ├── pokemon.py         # Interface Atacavel e classe Pokemon
│   └── treinador.py       # Treinador e gerenciamento da equipe
├── docs/
│   └── UML.png            # Diagrama de classes
├── diarios/               # Registros individuais de desenvolvimento
├── jogo.py                # Futuro ponto de entrada da interface
├── LICENSE                # Licença MIT
└── README.md
```

## 🛠️ Tecnologias

- **Python 3.9 ou superior** (o código utiliza tipos com a sintaxe `list[...]`)
- Módulos padrão da biblioteca Python
- **Rich** para apresentação interativa no terminal
- **Git e GitHub** para controle de versão e colaboração

O projeto não possui arquivo de dependências ou suíte de testes configurada.
Para executar a demonstração, a biblioteca `rich` deve estar instalada.

## ▶️ Executando

Na raiz do projeto, execute:

```bash
python -m pip install rich
python dominio/demo.py
```

No Linux ou macOS, caso `python` não esteja disponível, use `python3`:

```bash
python3 -m pip install rich
python3 dominio/demo.py
```

A demonstração permite escolher Brock ou Misty e solicita todas as ações pelo
terminal. Após selecionar um adversário, use os números exibidos nos menus para
atacar, trocar de Pokémon ou usar itens.

O arquivo `jogo.py` está vazio no estado atual e não inicia o jogo sozinho.

## 📝 Licença

Este projeto está licenciado sob a [Licença MIT](LICENSE).

## 👥 Equipe

- [Igor Vinicius](https://github.com/IgorVadsOficial)
- [Guilherme Bernardo](https://github.com/Guilherme-Souza-DTC)
- [Maria Eduarda](https://github.com/EduardaFernandes-Rocha)
