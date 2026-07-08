# 🗡️ Randongeon

> RPG textual com geração procedural de masmorras, inimigos e narrativa dinâmica.  
> Backend FastAPI · Frontend React/TypeScript · 352+ testes unitários · ~96% de cobertura

---

## Sobre o projeto

Randongeon é um RPG de texto completo, desenvolvido com arquitetura em três camadas: lógica de jogo em Python puro, API REST em FastAPI e interface web em React com TypeScript.

O jogador controla um aventureiro que desce andares de uma masmorra gerada proceduralmente — enfrentando inimigos com dificuldade escalável, comprando itens com o mercador e enfrentando chefões a cada quinto andar.

O projeto foi concebido com duplo propósito: entregar um sistema de jogo funcional e interativo, e servir como plataforma de demonstração de boas práticas de engenharia de software — em especial **padrão Strategy**, **injeção de dependência**, **separação de camadas** e **testes unitários automatizados com pytest**.

**Desenvolvido em:** Universidade Tiradentes (UNIT) · Ciência da Computação · Laboratório de Programação · 2026  
**Colaboradores:** João Pedro Neiva, Gabriel Novaes, Moisés Menezes, Raphael Paiva, Letícia Freire, João Aragão, Eduarda Santana

---

## Stack

| Camada | Tecnologia |
|--------|-----------|
| Lógica do jogo | Python 3.10+ |
| API REST | FastAPI + Uvicorn |
| Frontend | React + TypeScript + Vite + Zustand |
| Testes | pytest + pytest-cov |

---

## Destaques técnicos

- **352+ testes unitários** com ~96% de cobertura de código
- **Padrão Strategy** no sistema de geração — trocar o backend de conteúdo não modifica a lógica de jogo
- **Injeção de dependência** na classe `Jogo` — permite testes determinísticos com `FakeGerador`
- **Separação total entre lógica e apresentação** — nenhum `print()` ou `input()` dentro das entidades testáveis
- **Mocks e fixtures** com `@patch`, `MagicMock` e `@pytest.mark.parametrize`
- **Script `start.bat`** que inicializa backend e frontend automaticamente

---

## Arquitetura

```
Randongeon/
├── api/                    # API REST (FastAPI)
│   ├── main.py             # Endpoints e roteamento
│   ├── schemas.py          # Modelos Pydantic
│   └── session.py          # Sessões em memória
├── frontend/               # Interface web (React + Vite)
│   └── src/
│       ├── api/client.ts   # Cliente HTTP
│       ├── components/     # HPBar, DialogBox, etc.
│       ├── screens/        # Combat, Shop, Chest, etc.
│       └── store/          # Estado global (Zustand)
├── randongeon/             # Lógica do jogo (Python puro)
│   ├── jogo/
│   │   ├── entidades/      # Jogador, Inimigo, Item, Loja
│   │   └── sistemas/       # GeradorSala, Masmorra
│   └── tests/              # Suíte de testes (pytest)
├── start.bat               # Inicialização automática
└── README.md
```

### Padrão Strategy no gerador

```python
# A classe Jogo depende apenas da abstração — não da implementação
jogo = Jogo(GeradorSimples())   # troca de backend sem tocar na lógica
```

### Injeção de dependência nos testes

```python
class FakeGerador:
    def gerar_sala(self): return "Sala fake"
    def gerar_inimigo(self): return Inimigo("Fake", 5, 1)

jogo = Jogo(FakeGerador())  # testes 100% determinísticos
```

---

## Funcionalidades

**Sistema de combate por turnos**
- Atacar, esquivar (risco/recompensa) e fugir com 50% de chance
- Jogador sempre age primeiro; inimigo contra-ataca se sobreviver

**Geração procedural de salas**

| Tipo | Chance |
|------|--------|
| Inimigo | 80% |
| Item (baú) | 10% |
| Loja do mercador | 10% |

**Inimigos com dificuldade escalável**
- Comum (andar 1+), Elite (andar 3+, 30% de chance), Boss (a cada 5 andares), Mímico (1/20 de chance disfarçado de baú)

**Progressão:** XP, moedas, atributos escaláveis por andar

---

## Cobertura de testes

```
Name                              Stmts   Miss  Cover
-----------------------------------------------------
src/jogo/inimigo.py                  12      0   100%
src/jogo/jogador.py                  10      0   100%
src/jogo/jogo.py                     28      3    89%
src/geradores/gerador_simples.py     14      0   100%
-----------------------------------------------------
TOTAL                                68      3    96%
```

Os 4% restantes correspondem a métodos de apresentação com `input()` — não testáveis por design.

---

## Como executar

### Forma rápida (Windows)

```bash
start.bat
```

O script verifica dependências, cria o ambiente virtual, instala tudo e abre backend e frontend automaticamente.

### Forma manual

**Terminal 1 — API:**
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r api/requirements.txt
uvicorn api.main:app --reload --port 8000
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm install
npm run dev
```

**Terminal 3 — Testes:**
```bash
pytest randongeon/tests/ -v --cov=src --cov-report=term-missing
```

### Endpoints principais da API

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/game/new` | Nova partida |
| POST | `/game/{id}/advance` | Avançar sala |
| POST | `/game/{id}/combat/attack` | Atacar |
| POST | `/game/{id}/combat/dodge` | Esquivar e atacar |
| POST | `/game/{id}/combat/flee` | Fugir |
| POST | `/game/{id}/shop/buy` | Comprar item |
| GET | `/game/{id}/status` | Status do jogador |

Documentação interativa disponível em `http://localhost:8000/docs`

---

## Conceitos aplicados

- **POO:** herança, encapsulamento, polimorfismo e composição
- **Padrões de projeto:** Strategy, Dependency Injection
- **SOLID:** Single Responsibility (separação lógica/apresentação), Open/Closed (geradores intercambiáveis)
- **Testes:** fixtures, parametrize, mocks com `@patch` e `MagicMock`, cobertura com pytest-cov
- **Estruturas de dados:** listas, dicionários e tuplas para retornos de combate e geração de salas

---

*Randongeon · UNIT 2026*