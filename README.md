# 🎮 Jogo Python — Programação Orientada a Objetos

Projeto desenvolvido em **Python** com o objetivo de consolidar os conhecimentos de Programação Orientada a Objetos (POO), dando continuidade aos estudos iniciados no primeiro módulo de Python da Rocketseat.

A proposta consiste em modelar personagens de um jogo utilizando classes, atributos e métodos, aplicando na prática os principais conceitos da orientação a objetos.

## 🎯 Objetivo do projeto

Praticar os fundamentos da POO em Python, compreendendo como organizar o código por meio de classes, estabelecer relações de herança e controlar o acesso aos atributos dos objetos.

## 🛠️ Tecnologias utilizadas

- **Python 3** — Linguagem de programação.
- **Programação Orientada a Objetos (POO)** — Paradigma utilizado no desenvolvimento.

## 📚 Conceitos de POO aplicados

### 1. Classes e objetos

Criação de classes para representar os personagens do jogo, utilizando atributos e métodos para definir suas características e comportamentos.

### 2. Encapsulamento

Utilização de atributos privados para restringir o acesso direto às informações dos objetos.

Exemplo:

```python
self.__nome = nome
self.__vida = vida
self.__nivel = nivel
```

### 3. Herança

Utilização de uma classe principal chamada `Personagem`, que serve como base para as classes `Heroi` e `Inimigo`.

```python
class Heroi(Personagem):
    pass

class Inimigo(Personagem):
    pass
```

### 4. Getters

Implementação de métodos para acessar os atributos privados das classes, como `get_nome()`, `get_vida()` e `get_nivel()`.

### 5. Sobrescrita de métodos

As classes `Heroi` e `Inimigo` possuem suas próprias implementações do método `exibir_detalhes()`, aproveitando o comportamento da classe principal.

### 6. Utilização de super()

Uso da função `super()` para reutilizar o construtor e os métodos definidos na classe `Personagem`, evitando repetição de código.

## 🧩 Estrutura das classes

```text
Personagem
    |
    |-- Heroi
    |
    |-- Inimigo
```

| Classe | Responsabilidade |
|---|---|
| `Personagem` | Define nome, vida e nível. |
| `Heroi` | Representa o personagem controlado pelo usuário e possui uma habilidade. |
| `Inimigo` | Representa um adversário e possui um tipo. |

## ▶️ Como executar o projeto

**1. Clone o repositório:**

```bash
git clone https://github.com/Carvalho-TJ/jogo-python-poo.git
```

**2. Acesse a pasta:**

```bash
cd jogo-python-poo
```

**3. Execute o programa:**

```bash
python jogo.py
```

Não é necessário instalar bibliotecas externas para executar este exercício.

## 🎓 Aprendizados

O desenvolvimento deste projeto representa mais uma etapa da minha jornada de aprendizado em Python.

Durante sua construção, pude praticar a criação de classes, instanciação de objetos, encapsulamento, herança e reutilização de código.

Mais do que escrever código, o objetivo foi compreender como a Programação Orientada a Objetos permite organizar e estruturar melhor um programa.

## 🚀 Próximos passos

Com a conclusão deste exercício, o próximo objetivo é avançar nos estudos de Python Backend, explorando:

- Tratamento de exceções;
- Manipulação de arquivos;
- Banco de dados;
- APIs REST;
- Frameworks para desenvolvimento backend;
- Testes automatizados.

## 👨‍💻 Autor

**Tiago Carvalho**

- GitHub: [@Carvalho-TJ](https://github.com/Carvalho-TJ)

---

⭐ Projeto desenvolvido para fins educacionais e prática de Programação Orientada a Objetos em Python.
