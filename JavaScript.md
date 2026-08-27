# JavaScript — Introdução, Sintaxe, Variáveis e Operadores

## Visão Geral e Aplicações

O **JavaScript (JS)** é uma linguagem de programação amplamente utilizada para criar interatividade no desenvolvimento web.

* **Front-end:** Controla o comportamento, lógica e interatividade das páginas (ex: ações ao clicar em botões, validação de formulários).
* **Back-end:** Desenvolvimento do lado do servidor utilizando ambientes de execução como o **Node.js**.
* **Tríade da Web:**
  * **HTML:** Estrutura da página.
  * **CSS:** Estilo e aparência.
  * **JavaScript:** Comportamento e lógica.

---

## 1. Sintaxe Básica e Regras

A sintaxe é o conjunto de regras que orienta como o código deve ser escrito.

* **Case-Sensitive:** O JS diferencia letras maiúsculas e minúsculas. `nome` e `Nome` são identificadores totalmente distintos.
* **Ordem de Execução:** Sequencial, de cima para baixo.
* **Ponto e Vírgula (`;`):** Opcional na maioria dos casos devido ao *Automatic Semicolon Insertion (ASI)*, mas recomendado como boa prática.
* **Comentários:**
  * Linha única: `// Comentário`
  * Múltiplas linhas: `/* Comentário longo */`

---

## 2. Métodos de Saída e Manipulação Básica

| Método | Descrição |
| :--- | :--- |
| `console.log()` | Exibe mensagens e valores no console do desenvolvedor/terminal. |
| `document.write()` | Escreve diretamente no fluxo do documento HTML (usar com cuidado). |
| `document.getElementById()` | Seleciona um elemento HTML pelo seu atributo `id` para manipulação. |

```javascript
// Alterando texto de um elemento via ID
document.getElementById("teste").innerHTML = "JavaScript";
```

---

## 3. Variáveis e Declarações

Variáveis funcionam como contêineres para armazenar dados.

* **`const`:** Para valores constantes que **não serão reatribuídos**.
* **`let`:** Para variáveis cujo valor pode ser **reatribuído** ao longo do programa.
* **`var`:** Forma legada (antiga) de declaração; possui escopo abrangente e menos previsível.

```javascript
const nome = "Daniel"; // Não pode ser alterado
let idade = 19;      // Pode ser reatribuído
idade = 20;
```

---

## 4. Tipos de Dados

Os tipos fundamentais para representação de dados em JS incluem:

| Tipo | Descrição | Exemplo |
| :--- | :--- | :--- |
| **String** | Textos e caracteres (entre aspas simples ou duplas) | `"Olá Mundo"`, `'São Paulo'` |
| **Number** | Números inteiros ou decimais (ponto flutuante) | `18`, `3.14` |
| **Boolean** | Valor lógico (verdadeiro ou falso) | `true`, `false` |
| **Array** | Coleção ordenada de valores (lista) | `["Maçã", "Pera", "Laranja"]` |
| **Object** | Estrutura de dados organizada em chave/valor | `{ nome: "Pedro", idade: 35 }` |

```javascript
// Exemplo reunindo tipos de dados
const nome = "Maria";
const idade = 25;
const ativo = true;
const frutas = ["Maçã", "Pera"];
const pessoa = { nome: "Pedro", idade: 35 };

console.log(nome, idade, ativo, frutas, pessoa);
```

---

## 5. Operadores

### Aritméticos
* `+` (Adição)
* `-` (Subtração)
* `*` (Multiplicação)
* `/` (Divisão)
* `%` (Resto da Divisão / Módulo)
* `**` (Exponenciação)

### Incrementais e Decrementais
* **Pós-fixado (`x++` / `x--`):** Retorna o valor atual e incrementa/decrementa depois.
* **Pré-fixado (`++x` / `--x`):** Incrementa/decrementa primeiro e retorna o novo valor.

### Comparativos

| Operador | Nome | Descrição |
| :--- | :--- | :--- |
| `==` | Igualdade solta | Compara apenas o valor (realiza conversão implícita) |
| `===` | Igualdade estrita | Compara **valor e tipo** (recomendado no JS moderno) |
| `!=` | Diferente | Compara a diferença de valores |
| `!==` | Diferente estrito | Compara a diferença de valor ou tipo |
| `>`, `<`, `>=`, `<=` | Relacionais | Maior, menor, maior/igual e menor/igual |

### Lógicos
* `&&` (**E / AND**): Retorna `true` apenas se **todas** as condições forem verdadeiras.
* `||` (**OU / OR**): Retorna `true` se **pelo menos uma** condição for verdadeira.
* `!` (**NÃO / NOT**): Inverte o valor booleano (`!true` vira `false`).

---

## 6. Exemplo Prático: Cálculo de Média

```javascript
// Cálculo de média simples utilizando precedência de operadores
const num1 = 5;
const num2 = 6;
const num3 = 2;
const num4 = 3;

// Parênteses garantem que a soma seja feita antes da divisão
const media = (num1 + num2 + num3 + num4) / 4;

console.log("A média é:", media); // Exibe: A média é: 4
```

---

## Resumo Relâmpago

- **Declaração:** Prefira sempre `const` (para valores fixos) e `let` (quando o valor muda). Evite `var`.
- **Comparação:** Utilize `===` e `!==` para evitar bugs de coerção automática de tipo.
- **Estruturas:** Use Arrays `[]` para listas sequenciais e Objetos `{}` para estruturas chave-valor.
- **Sintaxe de Potência:** Em JS, utilize `**` para exponenciação (o operador `^` realiza operações bitwise).