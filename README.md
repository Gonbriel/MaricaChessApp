# ♟️ Maricá Chess App

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-orange)

Programa em Python para o **clube de xadrez de Maricá (RJ)**. A ideia é reunir em um só lugar o cadastro de jogadores, a organização de torneios e o cálculo de rating.

## 🎯 Objetivo

1. **Cadastro de jogadores**
2. **Organização de torneios**
3. **Cálculo de rating**

## ✅ O que já existe

O projeto está no começo. Hoje o arquivo `marica_chess_program.py` traz a modelagem orientada a objetos:

- **`Players`**: representa um jogador, com nome, idade, e-mail, telefone, rating e clube.
  - Nome é salvo com iniciais maiúsculas e o clube em caixa alta.
  - Validação na alteração da **idade** (inteiro positivo) e do **e-mail** (formato válido, por expressão regular).
  - `__str__` que mostra um resumo do jogador.
- **`Torneios`**: representa um torneio, com nome, tipo, data e local. Os métodos para adicionar e remover jogadores já estão declarados, mas ainda vazios.

## 🗺️ Próximos passos

- [ ] Implementar a inscrição e remoção de jogadores nos torneios
- [ ] Gerar emparceiramentos e registrar resultados
- [ ] Calcular e atualizar o rating dos jogadores após cada torneio
- [ ] Salvar os cadastros (arquivo ou banco de dados)
- [ ] Criar uma interface para o clube usar

## 🚀 Como usar

```bash
git clone https://github.com/Gonbriel/MaricaChessApp.git
cd MaricaChessApp
python
```

```python
from marica_chess_program import Players

jogador = Players("maria silva", 17, "maria@email.com", "(21) 99999-0000", 1500, "clube de maricá")
print(jogador)
# Nome: Maria Silva, Idade: 17, Rating: 1500, Clube: CLUBE DE MARICÁ,E-mail: maria@email.com
```

Não há dependências externas: só a biblioteca padrão do Python.

## 👤 Autor

**Gabriel Gonçalves** · [GitHub](https://github.com/Gonbriel)
