# Estruturas de Dados e Sequências em Python

Este repositório contém um **notebook educacional** com exemplos práticos e explicações sobre as principais **estruturas de dados e sequências em Python**, com foco em clareza conceitual, legibilidade e boas práticas da linguagem.

Este material é indicado para:
- Estudos de Python básico a intermediário
- Revisão de fundamentos
- Base para Data Science, Análise de Dados e Desenvolvimento de Software

---

## 📚 Conteúdo Abordado

### 1. Tuplas (`tuple`)
- Criação de tuplas
- Uso de parênteses (opcional em muitos casos)
- Conversão de outras estruturas para tupla
- Imutabilidade
- Acesso por índice
- Desempacotamento

Exemplo:
```python
tup = (4, 5, 6)
a, b, c = tup
```

---

### 2. Listas (`list`)
- Criação de listas
- Conversão entre tipos
- Indexação e slicing
- Métodos principais:
  - `append`
  - `insert`
  - `remove`
  - `pop`
- Listas aninhadas
- Diferença entre cópia e referência

Exemplo:
```python
lista = [1, 2, 3]
lista.append(4)
```

---

### 3. Dicionários (`dict`)
- Criação de dicionários
- Acesso a valores por chave
- Inserção e remoção de elementos
- Métodos importantes:
  - `keys()`
  - `values()`
  - `items()`
  - `get()`
- Iteração sobre chaves e valores

Exemplo:
```python
d = {"nome": "Ana", "idade": 30}
for chave, valor in d.items():
    print(chave, valor)
```

---

### 4. Conjuntos (`set`)
- Criação de conjuntos
- Propriedade de unicidade (não permite duplicatas)
- Operações matemáticas
- Testes de relacionamento entre conjuntos

#### Operações de conjuntos em Python

| Função                               | Sintaxe alternativa | Descrição                                                                 |
|--------------------------------------|---------------------|---------------------------------------------------------------------------|
| `a.add(x)`                           | N/A                 | Adiciona o elemento `x` ao conjunto `a`.                                  |
| `a.clear()`                          | N/A                 | Remove todos os elementos do conjunto `a`.                                |
| `a.remove(x)`                        | N/A                 | Remove o elemento `x` do conjunto `a`.                                    |
| `a.pop()`                            | N/A                 | Remove um elemento arbitrário de `a`.                                     |
| `a.union(b)`                         | `a \| b`           | União dos elementos de `a` e `b`.                                          |
| `a.update(b)`                        | `a \|= b`          | Atualiza `a` com a união de `a` e `b`.                                     |
| `a.intersection(b)`                  | `a & b`             | Elementos comuns a `a` e `b`.                                              |
| `a.intersection_update(b)`           | `a &= b`            | Atualiza `a` com a interseção de `a` e `b`.                                |
| `a.difference(b)`                    | `a - b`             | Elementos de `a` que não estão em `b`.                                     |
| `a.difference_update(b)`             | `a -= b`            | Atualiza `a` removendo elementos que estão em `b`.                         |
| `a.symmetric_difference(b)`          | `a ^ b`             | Elementos que estão em `a` ou `b`, mas **não em ambos**.                   |
| `a.symmetric_difference_update(b)`   | `a ^= b`            | Atualiza `a` com elementos exclusivos de `a` ou `b`.                      |
| `a.issubset(b)`                      | `a <= b`            | `True` se `a` é subconjunto de `b`.                                        |
| `a.issuperset(b)`                    | `a >= b`            | `True` se `a` é superconjunto de `b`.                                      |
| `a.isdisjoint(b)`                    | N/A                 | `True` se `a` e `b` não possuem elementos em comum.                        |

> Observação: métodos com `_update` modificam o conjunto **no lugar (in-place)**.

---

### 5. Estruturas de Controle e Iteração

#### Iteração básica com índice manual
```python
index = 0
for value in collection:
    # faz algo com value
    index += 1
```

#### Forma mais idiomática (pythonica)
```python
for index, value in enumerate(collection):
    # faz algo com value
```

---

## 🧠 Boas Práticas Pythonicas
- Prefira `enumerate()` ao usar contadores manuais
- Use métodos próprios das estruturas (`set`, `dict`, `list`)
- Priorize legibilidade e clareza
- Evite código redundante
- Aproveite as abstrações nativas da linguagem

---

## 🛠️ Tecnologias Utilizadas
- Python 3.x
- Jupyter Notebook

---

## 🎯 Objetivo do Material

Consolidar os **fundamentos essenciais do Python**, servindo como base sólida para:
- Data Science
- Análise de Dados
- Machine Learning
- Desenvolvimento de Software
- Estudos avançados (ex: *Fluent Python*)

---

## 🚀 Como Utilizar

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
```

2. Abra o notebook:
```bash
jupyter notebook
```

3. Execute as células e explore os exemplos.

---

## ✍️ Autor

Leandro Maia Facchini