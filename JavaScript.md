# JavaScript — Introdução, Sintaxe, Variáveis e Operadores

## 1. O que é JavaScript?

O **JavaScript (JS)** é uma linguagem de programação amplamente utilizada no mercado. Embora seja essencialmente conhecida pelo desenvolvimento **Front-end**, também é muito utilizada no **Back-end**.

### Onde o JavaScript é utilizado?
* **Front-end:** Controla a interatividade, comportamento e dinamismo das páginas web.
* **Back-end:** Processamento no servidor através de ambientes como o **Node.js**.
* **Aplicações Globais:** Desenvolvimento de APIs, aplicativos mobile, aplicações desktop, entre outros.

### A Tríade da Web
* **HTML:** Estrutura da página.
* **CSS:** Aparência e estilo da página.
* **JavaScript:** Comportamento e lógica da página.

> **Exemplo:** O HTML cria um botão, o CSS deixa esse botão bonito e estilizado, e o JavaScript define a ação executada quando o usuário clica nele.

---

## 2. Sintaxe Básica do JavaScript

A **sintaxe** é o conjunto de regras gramaticais que define como o código deve ser escrito para ser interpretado corretamente.

* **Case-sensitive:** O JavaScript diferencia maiúsculas de minúsculas (`nome` e `Nome` são identificadores completamente diferentes).
* **Execução Sequencial:** As instruções são executadas de cima para baixo.
* **Ponto e Vírgula (`;`):** Utilizado para indicar o final de uma instrução. O JavaScript possui *Automatic Semicolon Insertion (ASI)*, tornando o `;` opcional em muitos casos, mas utilizá-lo é considerado uma boa prática.

```javascript
// Exemplo de diferenciação Case-Sensitive
var nome = "Daniel";
var Nome = "João";

console.log(nome); // Exibe: Daniel
console.log(Nome); // Exibe: João

// Comandos e métodos devem respeitar a escrita correta (minúsculas)
console.log("Olá Mundo!");
```

---

## 3. Comentários

Comentários servem para explicar, documentar ou organizar o código. Eles são completamente ignorados pelo interpretador do JavaScript.

```javascript
// Este é um comentário de uma linha

/* 
   Este é um comentário 
   de várias linhas.
*/

// Declarando a variável mensagem
var mensagem = "Olá Mundo";

// Mostrando o conteúdo no console
console.log(mensagem);
```

### Anatomia de uma Instrução
```text
var       mensagem       =       "Olá Mundo";
│             │          │             │
│             │          │             └─ Valor armazenado (String)
│             │          └─ Operador de atribuição
│             └─ Nome da variável
└─ Declaração da variável
```

---

## 4. Métodos Básicos de Saída e Seleção

Um **método** é uma função associada a um objeto que executa uma ação específica.

| Método | Descrição |
| :--- | :--- |
| `console.log()` | Imprime dados e informações no console/terminal de desenvolvedor. |
| `document.write()` | Escreve conteúdo diretamente no documento HTML (*usar com cuidado, pois pode substituir a página após o carregamento*). |
| `document.getElementById()` | Localiza e seleciona um elemento HTML na página pelo seu atributo `id`. |

### Exemplo de Manipulação do DOM com `document.getElementById()`
```html
<p id="teste">Olá mundo!</p>
<button onclick="mudaTexto()">Mudar texto</button>

<script>
  function mudaTexto() {
      // Localiza o elemento id="teste" e altera seu texto interno
      document.getElementById("teste").innerHTML = "JavaScript";
  }
</script>
```

---

## 5. Variáveis (`var`, `let`, `const`)

Variáveis são espaços alocados na memória para armazenar valores utilizados no programa.

* **`const`:** Para valores constantes que **não podem ser reatribuídos**.
* **`let`:** Para variáveis cujo valor **pode mudar** durante a execução.
* **`var`:** Forma legada (antiga). Possui escopo abrangente e menos previsível.

```javascript
// Exemplo com let (reatribuição permitida)
let idade = 18;
idade = 19; // Válido!

// Exemplo com const (reatribuição PROIBIDA)
const nome = "Daniel";
// nome = "João"; // Erro: Assignment to constant variable.
```

> **Regra prática:** Dê preferência ao `const` por padrão. Se precisar reatribuir o valor da variável, utilize `let`. Evite usar `var` em códigos modernos.

---

## 6. Tipos de Dados Principais

| Tipo | Descrição | Exemplo |
| :--- | :--- | :--- |
| **String** | Textos ou sequências de caracteres (entre aspas simples ou duplas) | `"Olá Mundo"`, `'JavaScript'` |
| **Number** | Números inteiros ou decimais (ponto flutuante) | `10`, `3.14`, `1.65` |
| **Boolean** | Valor lógico (apenas dois estados) | `true`, `false` |
| **Array** | Coleção / lista ordenada de valores | `["Maçã", "Pera", "Laranja"]` |
| **Object** | Estrutura de dados organizada em propriedades (chave e valor) | `{ nome: "Pedro", idade: 35 }` |

```javascript
// Exemplo reunindo os tipos de dados
var nome = "Maria Aparecida";  // String
var idade = 25;                // Number
var ativo = true;              // Boolean
var frutas = ["Maçã", "Pera"];  // Array
var pessoa = {                 // Object
    nome: "Pedro",
    idade: 35
};

console.log(nome, idade, ativo, frutas, pessoa);
```

---

## 7. Operadores

### 7.1. Operadores Aritméticos

| Operador | Operação | Exemplo | Resultado |
| :---: | :--- | :--- | :---: |
| `+` | Adição | `10 + 5` | `15` |
| `-` | Subtração | `10 - 5` | `5` |
| `*` | Multiplicação | `10 * 5` | `50` |
| `/` | Divisão | `10 / 5` | `2` |
| `%` | Resto da Divisão (Módulo) | `10 % 3` | `1` |
| `**` | Exponenciação (Potência) | `10 ** 5` | `100000` |

> **Nota:** Em JavaScript, o símbolo `^` não faz exponenciação. Para potência, utilize sempre `**`.

### 7.2. Incremento e Decremento (Pré vs. Pós-fixado)

* **Pós-fixado (`x++` / `x--`):** Utiliza o valor atual na expressão e **incrementa/decrementa depois**.
* **Pré-fixado (`++x` / `--x`):** **Incrementa/decrementa primeiro** e depois utiliza o novo valor.

```javascript
// Pós-fixado (usa -> aumenta)
var x = 10;
console.log(x++); // Exibe: 10
console.log(x);   // Exibe: 11

// Pré-fixado (aumenta -> usa)
var y = 10;
console.log(++y); // Exibe: 11
console.log(y);   // Exibe: 11
```

### 7.3. Operadores Comparativos

Servem para comparar valores, sempre retornando um resultado booleano (`true` ou `false`).

| Operador | Significado | Descrição | Exemplo | Resultado |
| :---: | :--- | :--- | :--- | :---: |
| `==` | Igualdade solta | Compara apenas os valores (converte o tipo automaticamente) | `5 == "5"` | `true` |
| `===` | Igualdade estrita | Compara **valor e tipo** (recomendado) | `5 === "5"` | `false` |
| `!=` | Diferente | Compara a diferença de valores | `5 != 3` | `true` |
| `!==` | Diferente estrito | Compara a diferença de valor e tipo | `5 !== "5"` | `true` |
| `>` | Maior que | Compara se o valor da esquerda é maior | `10 > 8` | `true` |
| `<` | Menor que | Compara se o valor da esquerda é menor | `5 < 2` | `false` |
| `>=` | Maior ou igual | Compara se é maior ou igual | `10 >= 10` | `true` |
| `<=` | Menor ou igual | Compara se é menor ou igual | `8 <= 5` | `false` |

### 7.4. Operadores Lógicos

| Operador | Nome | Regra de Funcionamento |
| :---: | :--- | :--- |
| `&&` | E (AND) | Retorna `true` **somente se todas** as condições forem verdadeiras. |
| `||` | OU (OR) | Retorna `true` se **pelo menos uma** condição for verdadeira. |
| `!` | NÃO (NOT) | **Inverte** o valor booleano (`!true` vira `false`). |

```javascript
let idade = 20;
let habilidade = true;

// E (&&)
console.log(idade >= 18 && habilidade); // true && true -> true

// OU (||)
console.log(idade >= 18 || idade == 15); // true || false -> true

// NÃO (!)
console.log(!habilidade); // !true -> false
```

> **Cuidado:** Utilize `||` para a operação lógica OU. O símbolo único `|` é um operador bitwise (operação bit a bit).

---

## 8. Configuração do Ambiente e Execução (VS Code)

1. **Criar o arquivo:** No VS Code, vá em `File → New File` e salve com o nome `olamundo.js` (a extensão `.js` identifica o arquivo como JavaScript).
2. **Instalar Extensão:** Instale a extensão **Code Runner** (por Jun Han).
3. **Executar:**
   * Clique no botão **▶️ Run Code** no canto superior direito do VS Code.
   * Ou pressione o atalho: `Ctrl + Alt + N`.
4. **Resolução de problemas:** Se o script não executar, abra a pasta raiz do projeto via `File → Open Folder`. Isso define o contexto do workspace no VS Code.

---

## 9. Exemplos Práticos

### Exemplo 1: Operações Básicas e Variáveis
```javascript
console.log("Olá Mundo!");
var a = 10, b = 5;

console.log(a + b);  // 15
console.log(a - b);  // 5
console.log(a * b);  // 50
console.log(a / b);  // 2
console.log(a % b);  // 0
console.log(a ** b); // 100000

// Imprimindo múltiplos argumentos no console.log
console.log("O resultado de a+b é:", a + b); // Exibe: O resultado de a+b é: 15
```

### Exemplo 2: Calculando Média com Precedência
```javascript
// O uso dos parênteses garante que a soma ocorra antes da divisão
const num1 = 5;
const num2 = 6;
const num3 = 2;
const num4 = 3;

const media = (num1 + num2 + num3 + num4) / 4;
console.log("A média é:", media); // Exibe: A média é: 4
```

---

## 10. Tabela Resumo dos Conceitos

| Conceito | Descrição / Função |
| :--- | :--- |
| **Sintaxe** | Conjunto de regras para a correta escrita do código |
| **`console.log()`** | Exibe dados e informações no console/terminal |
| **`document.getElementById()`** | Seleciona elementos HTML através do atributo `id` |
| **`var` / `let` / `const`** | Declaração de variáveis (`const` fixa, `let` reatribuível) |
| **`===` / `!==`** | Comparações estritas (verificam valor e tipo) |
| **`%`** | Operador módulo (retorna o resto da divisão) |
| **`**`** | Operador de exponenciação / potência |
| **`&&` / `\|\|` / `!`** | Operadores lógicos utilizados em condições e tomadas de decisão |

---

## Resumo Relâmpago

- **Declaração:** Prefira sempre `const` por padrão; use `let` caso precise reatribuir o valor. Evite `var`.
- **Comparação:** Dê preferência a `===` e `!==` para evitar bugs causados por coerção automática de tipo.
- **Aritmética:** Use `**` para exponenciação e `%` para obter o resto da divisão (muito útil para testar se um número é par).
- **Lógicos:** `&&` exige que tudo seja verdadeiro; `||` exige apenas uma condição verdadeira; `!` inverte o resultado booleano.
- **Precedência:** Use parênteses `()` para garantir a ordem correta na realização de cálculos matemáticos.

---

# Entrada de Dados pelo Usuário no JavaScript (Node.js)

## 1. Visão Geral

Até aqui, os valores eram definidos diretamente no código (`let a = 10`). Para tornar os programas dinâmicos, é necessário permitir que o usuário informe os dados durante a execução pelo terminal.

Ao executar um script no **Node.js**, utiliza-se o módulo nativo `readline` para realizar esse processo interativo:

```text
Programa ──(Pergunta)──> Usuário ──(Digita)──> Programa ──(Processa)──> Resultado
```

---

## 2. O Módulo `readline` e a Interface E/S

### 2.1. Importando o módulo
```javascript
const readline = require('readline');
```
* **`require('readline')`:** Carrega o módulo nativo do Node.js responsável por gerenciar fluxos de entrada e saída de dados.

### 2.2. Criando a Interface
```javascript
const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});
```

* **`readline.createInterface()`:** Instancia a interface de comunicação.
* **`input: process.stdin`:** Define o canal de entrada de dados (teclado / terminal).
* **`output: process.stdout`:** Define o canal de saída de mensagens (tela / terminal).

---

## 3. Fazendo Perguntas com `rl.question()`

O método `rl.question()` exibe uma mensagem no terminal e aguarda a digitação do usuário. A resposta é capturada dentro de uma função de *callback*.

```javascript
rl.question('Digite o seu nome: ', (nome) => {
    console.log(`Nome informado: ${nome}`);
    rl.close(); // Encerra a interface
});
```

> **Atenção:** É fundamental chamar `rl.close()` ao final para encerrar a leitura e permitir que o processo do Node.js finalize corretamente.

---

## 4. Conversão de Tipos com `Number()`

Todo dado capturado via `rl.question()` é retornado como **`String`**. Se for necessário realizar operações matemáticas, o valor deve ser convertido explicitamente usando `Number()`.

* Sem conversão (`String`): `"10" + "5"` $\rightarrow$ `"105"` *(concatenação)*
* Com conversão (`Number`): `Number("10") + Number("5")` $\rightarrow$ `15` *(soma matemática)*

---

## 5. Exemplos e Exercícios Práticos

### 5.1. Somar Dois Valores
```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o seu nome: ', (nome) => {
    rl.question('Digite o primeiro valor: ', (valor1) => {
        rl.question('Digite o segundo valor: ', (valor2) => {
            const soma = Number(valor1) + Number(valor2);

            console.log(`Nome: ${nome}`);
            console.log(`Soma dos valores: ${soma}`);

            rl.close();
        });
    });
});
```

### 5.2. Calculadora Simples
```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o primeiro valor: ', (valor1) => {
    rl.question('Digite o segundo valor: ', (valor2) => {
        const v1 = Number(valor1);
        const v2 = Number(valor2);

        console.log('===== RESULTADO =====');
        console.log(`Soma: ${v1 + v2}`);
        console.log(`Subtração: ${v1 - v2}`);
        console.log(`Multiplicação: ${v1 * v2}`);
        console.log(`Divisão: ${v1 / v2}`);

        rl.close();
    });
});
```

### 5.3. Área do Quadrado ($A = \text{lado} \times \text{lado}$)
```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o lado 1: ', (l1) => {
    rl.question('Digite o lado 2: ', (l2) => {
        const area = Number(l1) * Number(l2);

        console.log('===== RESULTADO =====');
        console.log(`A área do quadrado é de: ${area} m²`);

        rl.close();
    });
});
```

### 5.4. Área do Triângulo ($A = \frac{b \times h}{2}$)
```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite o valor da base: ', (b) => {
    rl.question('Digite o valor da altura: ', (h) => {
        const area = (Number(b) * Number(h)) / 2;

        console.log('===== RESULTADO =====');
        console.log(`A área do triângulo é de: ${area} m²`);

        rl.close();
    });
});
```

### 5.5. Área do Trapézio ($A = \frac{(B + b) \times h}{2}$)
```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question('Digite a base maior (B): ', (B) => {
    rl.question('Digite a base menor (b): ', (b) => {
        rl.question('Digite a altura (h): ', (h) => {
            const area = ((Number(B) + Number(b)) * Number(h)) / 2;

            console.log('===== RESULTADO =====');
            console.log(`A área do trap

---

# HTML e JavaScript

Nesta parte, o foco é conhecer o HTML e entender como o JavaScript pode interagir com uma página web. O aprofundamento de HTML e CSS ficará para etapas posteriores.

A ideia principal é sair do JavaScript executado apenas no terminal e entender como ele funciona dentro do navegador.

---

## 1. Estrutura do Projeto

Crie uma pasta chamada `exemplohtml` e abra-a no Visual Studio Code (**File → Open Folder**).

A estrutura de arquivos do projeto será organizada da seguinte forma:

```text
exemplohtml/
│
├── exemplo1.html
├── 01-primeira-pagina.html
├── tipodedados.html
├── objeto.html
└── operadoresincrementais.html
```

---

## 2. Primeiro Contato com HTML (`exemplo1.html`)

Crie o arquivo `exemplo1.html` com o seguinte código:

```html
<html>
<head>
    <title>Turma TI 0425</title>
</head>
<body>
    HTML - CSS - JAVASCRIPT
</body>
</html>
```

### Entendendo a Estrutura Básica

O HTML utiliza **tags** para estruturar o conteúdo de uma página:

* **`<html>`**: Indica o início do documento HTML (finalizado com `</html>`).
* **`<head>`**: Contém metadados, títulos e configurações da página que não são exibidos diretamente no corpo da página.
* **`<title>`**: Define o título exibido na aba do navegador.
* **`<body>`**: Contém todo o conteúdo visível da página (textos, imagens, botões, etc.).

```text
HTML
│
├── HEAD  ──> Informações e configurações da página
└── BODY  ──> Conteúdo visível apresentado ao usuário
```

---

## 3. Primeira Página em JavaScript (`01-primeira-pagina.html`)

Crie o arquivo `01-primeira-pagina.html` com a estrutura completa do HTML5:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Primeira página em JavaScript</title>
</head>
<body>

    <h1>Primeira página em JavaScript</h1>
    <p id="texto"></p>

    <script>
        // Comentário de uma linha

        /*
            Isto é um comentário
            que contém várias linhas
            de informações
        */

        document.write('Meu primeiro texto em JavaScript');

        // Localiza o elemento que possui id="texto" e altera seu conteúdo.
        document.getElementById('texto').innerHTML = 'Segundo texto em JavaScript';
    </script>

</body>
</html>

---

# Laços de Repetição e Variáveis Acumuladoras

Nesta aula foram estudados os laços de repetição e as variáveis acumuladoras no JavaScript.

Os principais laços abordados foram:
- `for`
- `while`
- `do...while`

Também foi praticado o uso de:
- **Contador** e **Acumulador**
- `prompt()`
- `parseInt()` e `parseFloat()`
- `alert()`
- Manipulação do DOM com `innerHTML`
- Repetições para gerar tabuadas e somar valores informados pelo usuário.

---

## 1. Laços de Repetição

Um laço de repetição permite executar um mesmo bloco de código várias vezes sem a necessidade de duplicar linhas de código.

Sem um laço, para mostrar números de 1 a 50 seria necessário:

```javascript
document.write(1);
document.write(2);
document.write(3);
// ...
document.write(50);
```

Com um laço de repetição, definimos o início, a condição de parada e o passo (incremento), e o navegador se encarrega de executar o bloco automaticamente.

---

## 2. O Laço `for`

O `for` é utilizado quando sabemos ou conseguimos definir claramente o início, a condição e o incremento.

### Estrutura Básica

```javascript
for (início; condição; incremento) {
    // Código que será repetido
}
```

**Fluxo de execução:**
`INÍCIO` $\rightarrow$ `VERIFICA CONDIÇÃO` $\rightarrow$ `Executa o código` $\rightarrow$ `Incrementa` $\rightarrow$ `Volta para a condição`

---

### Exemplo: Tabuada com `for` (`laco-for.html`)

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laço de repetição FOR</title>
</head>
<body>

    <h1>Laço de repetição FOR</h1>

    <p id="tabuada"></p>

    <script>
        // Criando as variáveis
        var num = 5;       // Número da tabuada
        var cont = 1;      // Contador do loop
        var resposta = ''; // String que vai armazenar o resultado

        // Criando a tabuada
        for (cont = 1; cont <= 10; cont++) {
            resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
        }

        // Mostrar o resultado da tabuada
        document.getElementById('tabuada').innerHTML = resposta;
    </script>
</body>
</html>
```

#### Entendendo as partes do `for`
- **Início (`cont = 1`)**: O contador começa com 1.
- **Condição (`cont <= 10`)**: O bloco é executado enquanto for verdadeiro.
- **Incremento (`cont++`)**: Aumenta o contador em 1 após cada repetição.

> **Operador `+=`**: O operador `resposta += ...` junta (concatena) o novo texto ao conteúdo que já existia na variável. É equivalente a `resposta = resposta + ...`.

---

## 3. O Laço `do...while` (`laco-do.html`)

A principal característica do `do...while` é que o bloco de código é **executado pelo menos uma vez**, pois a verificação da condição ocorre no final.

### Estrutura Básica

```javascript
do {
    // Código a ser executado
} while (condição);
```

**Fluxo de execução:**
`Executa o código` $\rightarrow$ `Incrementa` $\rightarrow$ `Verifica a condição` $\rightarrow$ `Se verdadeira, repete; se falsa, encerra.`

---

### Exemplo: Tabuada com `do...while`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laço de repetição DO</title>
</head>
<body>

    <h1>Laço de repetição DO</h1>

    <p id="tabuada"></p>

    <script>
        var num = 5;
        var cont = 1;
        var resposta = '';

        do {
            resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
            cont++;
        } while (cont <= 10);

        document.getElementById('tabuada').innerHTML = resposta;
    </script>
</body>
</html>
```

---

## 4. O Laço `while` (`laco-while.html`)

O `while` ("enquanto") verifica a condição **antes** de executar o bloco de código. Se a condição for falsa logo de início, o bloco não é executado nenhuma vez.

### Estrutura Básica

```javascript
while (condição) {
    // Código a ser executado
}
```

---

### Exemplo: Tabuada com `while`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laço de repetição WHILE</title>
</head>
<body>

    <h1>Laço de repetição WHILE</h1>

    <p id="tabuada"></p>

    <script>
        var num = 5;
        var cont = 1;
        var resposta = '';

        while (cont <= 10) {
            resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
            cont++;
        }

        document.getElementById('tabuada').innerHTML = resposta;
    </script>
</body>
</html>
```

> **Atenção ao Loop Infinito**: É fundamental garantir que a variável de controle seja alterada dentro do laço (ex: `cont++`). Caso contrário, a condição continuará sempre verdadeira, travando a página.

---

## 5. Comparação entre os Laços

| Laço | Onde verifica a condição? | Estrutura principal | Executa pelo menos uma vez? |
| :--- | :--- | :--- | :---: |
| **`for`** | Antes de executar | `for (início; condição; incremento)` | ❌ Não |
| **`while`** | Antes de executar | `while (condição)` | ❌ Não |
| **`do...while`** | Depois de executar | `do { ... } while (condição);` | ✅ **Sim** |

---

## 6. Atividades Práticas: Exibir Números de 1 a 50

### Atividade 1 — Usando `for`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Atividade 1 - For</title>
</head>
<body>

    <h1>Atividade 1 - For</h1>
    <p id="repetir"></p>

    <script>
        var num = '';

        for (var cont = 1; cont <= 50; cont++) {
            num += cont + '<br>';
        }

        document.getElementById('repetir').innerHTML = num;
    </script>
</body>
</html>
```

### Atividade 2 — Usando `do...while`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Atividade 2 - Do...while</title>
</head>
<body>

    <h1>Atividade 2 - Do...while</h1>
    <p id="repetir"></p>

    <script>
        var cont = 1;
        var num = '';

        do {
            num += cont + '<br>';
            cont++;
        } while (cont <= 50);

        document.getElementById('repetir').innerHTML = num;
    </script>
</body>
</html>
```

### Atividade 3 — Usando `while`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Atividade 3 - While</title>
</head>
<body>

    <h1>Atividade 3 - While</h1>
    <p id="repetir"></p>

    <script>
        var cont = 1;
        var num = '';

        while (cont <= 50) {
            num += cont + '<br>';
            cont++;
        }

        document.getElementById('repetir').innerHTML = num;
    </script>
</body>
</html>
```

---

## 7. Variáveis Acumuladoras vs. Contadores

- **Contador**: Controla o número de iterações do laço. Ele normalmente é incrementado de 1 em 1 (`cont++`).
- **Acumulador**: Armazena e atualiza a soma progressiva de valores variáveis a cada repetição (`total = total + valor` ou `total += valor`).

---

## 8. Exercícios Práticos com Acumuladores

### Exercício 1: Somar 10 Números Inteiros (`acumuladora.html`)

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Variável acumuladora</title>
</head>
<body>

    <h1>Variável acumuladora</h1>
    <p id="teste">A soma de todos os números é: </p>

    <script>
        var cont = 1;
        var total = 0;   // Acumulador
        var numero = 0;  // Entrada temporária

        alert('Digite 10 números aleatórios');

        for (cont = 1; cont <= 10; cont++) {
            numero = parseInt(
                prompt('Digite o ' + cont + 'º número', '')
            );

            total = total + numero; // Acumulando a soma
        }

        document.getElementById('teste').innerHTML += total;
    </script>
</body>
</html>
```

---

### Exercício 2: Total de Vendas (Valores Decimais)

Neste exercício, utilizamos `parseFloat()` em vez de `parseInt()` para permitir valores com casas decimais (moeda), e uma variável `fim` para definir dinamicamente a quantidade de repetições.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Total de Vendas</title>
</head>
<body>

    <h1>Controle de Vendas</h1>
    <p id="teste">O total de vendas foi: </p>

    <script>
        var cont = 1;
        var total = 0;   // Acumulador
        var venda = 0;   // Valor da venda atual
        var fim = 0;     // Quantidade total de vendas

        fim = parseInt(prompt('Digite a quantidade de vendas', ''));

        for (cont = 1; cont <= fim; cont++) {
            venda = parseFloat(
                prompt('Digite o valor da ' + cont + 'ª venda', '')
            );

            total = total + venda; // Acumulando valores com decimais
        }

        document.getElementById('teste').innerHTML += total;
    </script>
</body>
</html>
```

---

## 9. Roteiro Mental para Exercícios de Repetição

Ao resolver um problema que envolva laços de repetição, faça a si mesmo estas 4 perguntas:

1. **O que controla a repetição?** (Contador, ex: `var cont = 1;`)
2. **Até quando repetir?** (Condição, ex: `cont <= limite`)
3. **O que deve ser feito a cada repetição?** (Ler entrada, exibir mensagem, etc.)
4. **Preciso guardar/acumular algum resultado final?** (Acumulador, ex: `total += valor`)

---

## Resumo Relâmpago

- **Laços de Repetição** evitam a repetição manual de código.
- **`for`**: Ideal quando o número de iterações é pré-determinado.
- **`while`**: Executa enquanto a condição for verdadeira; testa a condição antes do bloco.
- **`do...while`**: Garante pelo menos uma execução antes de testar a condição.
- **`parseInt()`**: Converte textos para números inteiros.
- **`parseFloat()`**: Converte textos para números com casas decimais.
- **`total += valor`**: Sintaxe simplificada para acumular valores numa variável.