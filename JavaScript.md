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

---

# Vetores (Arrays) — Manipulação, Iteração e Métodos Principais

## Visão Geral
Nesta aula, entrei em um dos tópicos mais fundamentais de toda a ciência da computação: os **Vetores (Arrays)**. Aprendi como armazenar múltiplos valores dentro de uma única variável e como utilizar métodos nativos do JavaScript para manipular essas listas.

- **O que é:** Um Vetor (ou Array) é uma estrutura de dados linear que permite guardar uma coleção ordenada de elementos (textos, números, booleanos, objetos ou até outros arrays) sob um único nome de variável.
- **Para que serve:** Evita a necessidade de criar dezenas de variáveis isoladas para guardar dados do mesmo tipo. Em vez de ter `cor1`, `cor2`, `cor3`, agrupamos tudo em um único vetor `cores`.
- **Por que é importante:** Na vida real, os sistemas tratam dados em listas: listas de produtos no carrinho, lista de usuários cadastrados, lista de mensagens de um chat. O domínio de vetores é pré-requisito indispensável para qualquer programador.
- **Ideia principal da aula:** Aprender a criar vetores (com sintaxe literal e construtores), acessar posições específicas via índice, utilizar a propriedade `.length`, percorrer vetores dinamicamente com laços `for` para montar estruturas HTML e utilizar os métodos `.concat()`, `.unshift()` e `.push()`.

---

## Entendendo o Conceito

Pense em um vetor como uma caixa organizadora com várias divisórias numeradas.

**Vetor 'cores':**
```text
 Index:    [ 0 ]       [ 1 ]       [ 2 ]       [ 3 ]
        ┌───────────┬───────────┬───────────┬───────────┐
Valor:  │ 'Verde'   │ 'Amarelo' │  'Azul'   │ 'Branco'  │
        └───────────┴───────────┴───────────┴───────────┘
```

- **O Nome do Vetor:** É a etiqueta colada na caixa inteira (`cores`).
- **Os Elementos:** São os itens guardados dentro de cada divisória (`'Verde'`, `'Amarelo'`).
- **O Índice (Index):** É o número impresso em cima de cada divisória. No JavaScript, a contagem de índices sempre começa no número 0.
- **O Tamanho (length):** É a quantidade total de divisórias existentes na caixa (neste exemplo, 4).

### Analogia do Cotidiano
Imagine um porta-comprimidos semanal:
1. A caixa inteira é o Array.
2. Cada gavetinha é uma posição do vetor.
3. A primeira gavetinha é a posição 0 (Domingo), a segunda é a posição 1 (Segunda), e assim por diante.
4. Se você quer tomar o remédio da terça-feira (3º dia), você abre a gaveta de índice 2.

---

## Conceitos Fundamentais

### A. Formas de Criar um Vetor
Existem duas maneiras de declarar um array em JavaScript:

- **Sintaxe Literal (Recomendada):** Utiliza colchetes `[]`. É a forma mais simples, limpa e performática.
  ```javascript
  let cores = ['Verde', 'Amarelo', 'Azul'];
  ```

- **Sintaxe Construtora:** Utiliza a instrução `new Array()`.
  ```javascript
  let cores = new Array('Verde', 'Amarelo', 'Azul');
  ```

### B. Acessando Elementos e a Propriedade `.length`
Para acessar um item individual do vetor, passamos o índice desejado dentro de colchetes ao lado do nome do vetor:
- **Primeiro elemento:** Sempre estará no índice 0 (`cores[0]`).
- **Tamanho total:** A propriedade `.length` informa quantos itens o vetor contém.
- **Último elemento:** Como o índice começa em 0, o último elemento sempre estará na posição `tamanho - 1` (`cores[cores.length - 1]`).

### C. Métodos Principais de Manipulação de Vetores

#### 1. `.concat()` — Unindo Vetores (Imutável)
O método `.concat()` junta dois ou mais vetores em uma nova lista.
*Importante:* Ele não altera os arrays originais; ele retorna um novo array resultante da fusão.

#### 2. `.unshift()` — Adicionando no Início (Mutável)
O método `.unshift()` insere um ou mais elementos no começo (índice 0) do vetor.
*Efeito colateral:* Ele reindexa todos os elementos antigos para a direita (o que era 0 vira 1, o que era 1 vira 2, etc.) e modifica o vetor original.

#### 3. `.push()` — Adicionando no Final (Mutável)
O método `.push()` insere um ou mais elementos no final do vetor.
*Efeito colateral:* Aumenta o tamanho do vetor adicionando os itens após o último elemento existente e modifica o vetor original.

---

## Código / Exemplos Práticos

### Exemplo 1: Declaração e Acesso Direto por Índice
Demonstração das duas formas de declaração e acesso individual a posições do vetor.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Declaração e Acesso</title>
</head>
<body>
    <h1>Exemplo de Vetor</h1>
    <p id="teste1">Conteúdo do vetor 1: </p>
    <p id="teste2">Conteúdo do vetor 2: </p>
    <p id="teste3">Segunda posição do vetor 1 (índice 1): </p>
    <p id="teste4">Terceira posição do vetor 2 (índice 2): </p>

    <script>
        // Criando vetor com a sintaxe literal (colchetes)
        let cores1 = ['Verde', 'Amarelo', 'Azul', 'Branco'];

        // Criando vetor com o construtor new Array()
        let cores2 = new Array('Laranja', 'Vermelho', 'Preto', 'Cinza');

        // Exibindo todo o conteúdo do vetor (JavaScript converte para texto separado por vírgulas)
        document.getElementById('teste1').innerHTML += cores1;
        document.getElementById('teste2').innerHTML += cores2;

        // Acessando posições específicas via índice [i]
        document.getElementById('teste3').innerHTML += cores1[1]; // Exibe: Amarelo (2º item)
        document.getElementById('teste4').innerHTML += cores2[2]; // Exibe: Preto (3º item)
    </script>
</body>
</html>
```

---

### Exemplo 2: Descobrindo o Tamanho e Acessando Limites (`.length`)
Como calcular dinamicamente o total de itens e acessar o primeiro e o último elemento sem saber o tamanho fixo do array.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Propriedade Length</title>
</head>
<body>
    <h1>Exemplo de Vetor - Propriedades</h1>
    <p id="teste1">Quantidade de itens do vetor: </p>
    <p id="teste2">Primeiro item do vetor: </p>
    <p id="teste3">Último item do vetor: </p>

    <script>
        let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];

        // Exibindo o tamanho total (quantidade de itens)
        document.getElementById('teste1').innerHTML += cores.length; // Exibe: 4

        // Primeiro item (sempre índice 0)
        document.getElementById('teste2').innerHTML += cores[0]; // Exibe: Verde

        // Último item (tamanho - 1 = índice 3)
        document.getElementById('teste3').innerHTML += cores[cores.length - 1]; // Exibe: Branco
    </script>
</body>
</html>
```

---

### Exemplo 3: Percorrendo Vetores com `for` para Gerar HTML Dinâmico
Uso do laço de repetição `for` para varrer todos os elementos de um vetor e montar uma lista não ordenada (`<ul><li>...</li></ul>`).

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Iteração com For</title>
</head>
<body>
    <h1>Lista Dinâmica de Cores</h1>
    <div id="teste"></div>

    <script>
        let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];
        let fim = cores.length; // Armazena a quantidade de elementos (4)
        let resultado = '<ul>';  // Abre a tag da lista HTML

        // O laço inicia em 0 e roda enquanto cont for menor que o tamanho (0, 1, 2, 3)
        for (let cont = 0; cont < fim; cont++) {
            resultado += '<li>' + cores[cont] + '</li>';
        }

        resultado += '</ul>'; // Fecha a tag da lista HTML

        // Injeta a estrutura completa de uma só vez no DOM
        document.getElementById('teste').innerHTML = resultado;
    </script>
</body>
</html>
```

---

### Exemplo 4: Unindo Vetores com `.concat()`
Unificação de três vetores distintos em um novo vetor sem alterar as variáveis originais.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Método Concat</title>
</head>
<body>
    <h1>Unindo Vetores com concat()</h1>
    <p id="teste"></p>

    <script>
        let vetor1 = [1, 2, 3];
        let vetor2 = [4, 5, 6];
        let vetor3 = [7, 8, 9];

        // Cria um NOVO array unindo vetor1, vetor2 e vetor3
        let resultado = vetor1.concat(vetor2, vetor3);

        // Exibe: 1,2,3,4,5,6,7,8,9
        document.getElementById('teste').innerHTML = resultado;
    </script>
</body>
</html>
```

---

### Exemplo 5: Adicionando Elementos no Início com `.unshift()`
Inserção de novos elementos no começo do vetor, alterando a estrutura do array original.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Método Unshift</title>
</head>
<body>
    <h1>Adicionando Elementos no Início (unshift)</h1>
    <p id="teste1">Vetor original: </p>
    <p id="teste2">Vetor após unshift: </p>

    <script>
        let vetor = [2, 3, 4, 5, 6];

        document.getElementById('teste1').innerHTML += vetor; // Exibe: 2,3,4,5,6

        // Adiciona 0 e 1 no início do array
        vetor.unshift(0, 1);

        document.getElementById('teste2').innerHTML += vetor; // Exibe: 0,1,2,3,4,5,6
    </script>
</body>
</html>
```

---

### Exemplo 6: Adicionando Elementos no Final com `.push()`
Inserção de novos elementos no final do vetor.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Método Push</title>
</head>
<body>
    <h1>Adicionando Elementos no Final (push)</h1>
    <p id="teste1">Vetor original: </p>
    <p id="teste2">Vetor após push: </p>

    <script>
        let vetor = [1, 2, 3, 4, 5];

        document.getElementById('teste1').innerHTML += vetor; // Exibe: 1,2,3,4,5

        // Adiciona 6 e 7 no final do array
        vetor.push(6, 7);

        document.getElementById('teste2').innerHTML += vetor; // Exibe: 1,2,3,4,5,6,7
    </script>
</body>
</html>
```

---

### Exemplo 7: Atividade Prática — Gerenciador de Times de Futebol
Exercício integrando a declaração de vetores e a aplicação combinada dos métodos `.unshift()` e `.push()`.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Atividade Prática - Manipulação de Times</title>
</head>
<body>
    <h1>Atividade Prática - Vetores (unshift e push)</h1>
    <p id="timesi">Times iniciais: </p>
    <p id="timec">Times após inserção no começo: </p>
    <p id="timef">Times após inserção no final: </p>

    <script>
        // 1. Criar vetor inicial com 4 times de futebol
        let times = ['Corinthians', 'Palmeiras', 'Grêmio', 'Vasco'];
        document.getElementById('timesi').innerHTML += times.join(', ');

        // 2. Inserir 2 times no início do vetor
        times.unshift('Flamengo', 'Ceará');
        document.getElementById('timec').innerHTML += times.join(', ');

        // 3. Inserir 2 times no final do vetor
        times.push('Fortaleza', 'Internacional');
        document.getElementById('timef').innerHTML += times.join(', ');
    </script>
</body>
</html>
```

---

## Desmontando o Código

### A. Desmontando a Fórmula do Último Elemento: `cores[cores.length - 1]`
1. Suponha que o vetor `cores` possua 4 elementos: `['Verde', 'Amarelo', 'Azul', 'Branco']`.
2. A propriedade `cores.length` retorna **4** (quantidade total de itens).
3. As posições válidas dos índices são: **0, 1, 2 e 3**.
4. Se tentássemos acessar `cores[4]`, o JavaScript retornaria `undefined`, pois a posição 4 não existe!
5. Subtraindo 1 do tamanho total (4 - 1), obtemos o índice exato **3**, que corresponde à última posição (`'Branco'`).

### B. Desmontando a Iteração do Laço `for` com Array
```javascript
for (let cont = 0; cont < fim; cont++) {
    resultado += '<li>' + cores[cont] + '</li>';
}
```
- `let cont = 0`: O contador começa obrigatoriamente em 0, porque o primeiro índice de um array é 0.
- `cont < fim`: A condição usa o operador estritamente menor `<` (e não `<=`). Se `fim = 4`, o laço vai rodar para `cont` valendo 0, 1, 2 e 3. Quando `cont` virar 4, o teste `4 < 4` resulta em `false` e o laço para, evitando acessar um índice inexistente.
- `cores[cont]`: A cada volta, a variável `cont` assume o valor do índice atual, resgatando a cor daquela posição exata.

### C. Desmontando a Diferença entre `.concat()`, `.unshift()` e `.push()`
- `let novo = v1.concat(v2)` -> Preserva `v1` e `v2` intactos. Cria uma terceira variável `novo` na memória RAM.
- `v1.unshift('X')` -> Pega o vetor `v1` existente, empurra todos os itens uma casa para a direita e grava `'X'` no índice 0.
- `v1.push('Y')` -> Pega o vetor `v1` existente e pendura `'Y'` logo após o último item.

---

## Passo a Passo: Construindo uma Lista HTML a partir de um Array

1. **Declarar o Vetor:**
   Crie o vetor com os dados brutos (ex: `let produtos = ['Arroz', 'Feijão', 'Batata']`).

2. **Criar a Variável Acumuladora de HTML:**
   Inicialize uma string com a tag de abertura da lista: `let html = '<ul>';`

3. **Medir o Tamanho do Vetor:**
   Armazene o tamanho em uma variável para evitar reavaliar a propriedade a cada volta: `let total = produtos.length;`

4. **Percorrer o Vetor com o Laço For:**
   Crie um laço que vai de `index = 0` até `index < total`.
   A cada volta, concatene a tag `<li>`: `html += '<li>' + produtos[index] + '</li>';`

5. **Fechar a Tag da Lista:**
   Após a saída do laço, adicione a tag de fechamento: `html += '</ul>';`

6. **Injetar no DOM:**
   Use `document.getElementById('id').innerHTML = html` para renderizar a lista na tela de uma só vez.

---

## Tabelas Comparativas

### Comparativo de Métodos de Arrays
| Método | Onde Adiciona/Une? | Altera o Array Original? | O que Retorna? |
| :--- | :--- | :---: | :--- |
| **`.concat()`** | Une múltiplos arrays | ❌ Não (Imutável) | Retorna um novo array resultante. |
| **`.unshift()`** | Adiciona no início (índice 0) | ✅ Sim (Mutável) | Retorna o novo tamanho (`length`) do array. |
| **`.push()`** | Adiciona no final | ✅ Sim (Mutável) | Retorna o novo tamanho (`length`) do array. |

### Formas de Declaração de Vetores
| Sintaxe | Exemplo | Recomendação | Motivo |
| :--- | :--- | :---: | :--- |
| **Literal `[]`** | `let a = [1, 2, 3];` | ⭐ Altamente Recomendado | Sintaxe mais rápida, enxuta e padrão da indústria. |
| **Construtor `new Array()`** | `let a = new Array(1, 2, 3);` | ⚠️ Evitar | Mais verboso e pode gerar comportamentos confusos se passado apenas um número inteiro `new Array(5)`. |

---

## Erros Comuns e Cuidados

### 1. Tentar Acessar o Último Elemento Usando `array[array.length]`
- ❌ **Incorreto:** `let ultimo = cores[cores.length];` -> Retorna `undefined`.
- **Motivo:** Se um array tem 4 elementos, seus índices são 0, 1, 2, 3. A propriedade `.length` vale 4. Tentar acessar `cores[4]` busca uma posição que não existe.
- ✅ **Correto:** `let ultimo = cores[cores.length - 1];`

### 2. Acreditar que `.concat()` Altera o Vetor Original
- ❌ **Incorreto:**
  ```javascript
  let v1 = [1, 2];
  let v2 = [3, 4];
  v1.concat(v2); // Tenta concatenar sem guardar a resposta
  console.log(v1); // Exibe [1, 2] - O vetor não mudou!
  ```
- ✅ **Correto:**
  ```javascript
  let resultado = v1.concat(v2); // O retorno precisa ser armazenado numa variável
  ```

### 3. Usar `<=` no Laço `for` com `.length`
- ❌ **Incorreto:** `for (let i = 0; i <= cores.length; i++)`
- **Sintoma:** O laço tenta dar uma volta a mais do que a quantidade de itens, gerando uma tag `<li>undefined</li>` no final da lista.
- ✅ **Correto:** Usar obrigatoriamente `<` (`i < cores.length`) ou subtrair 1 (`i <= cores.length - 1`).

---

## Correções Técnicas das Minhas Anotações

- **Ortografia de Nomes de Times e Variáveis:** Corrigida a grafia de 'Corinthias' para 'Corinthians' e separados todos os nomes de variáveis colados.
- **Uso de `.join(', ')` na Exibição:** Ao exibir o array no DOM em tarefas textuais, é boa prática utilizar o método `.join(', ')` para adicionar espaço entre as vírgulas, melhorando a legibilidade na tela do navegador.
- **Comentário sobre `new Array()`:** Ajustado tecnicamente: o método construtor cria uma instância da classe `Array`, mas pode apresentar comportamentos ambíguos quando invocado com um único argumento numérico `new Array(5)` (que cria um array vazio de 5 posições, e não um array com o número 5).
- **Substituição de `var` por `let`:** Todas as declarações de vetores foram atualizadas para a sintaxe moderna `let` / `const`.

---

## Aprofundamento e Boas Práticas

### A. O Método Moderno `.at()` para Índices Negativos
No JavaScript moderno (ES2022+), existe um método alternativo para acessar o último elemento sem precisar escrever `array[array.length - 1]`. É o método `.at()`:

```javascript
let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];

// Acessa o último elemento passando índice negativo
console.log(cores.at(-1)); // Exibe: 'Branco'
console.log(cores.at(-2)); // Exibe: 'Azul' (penúltimo)
```

### B. O Operador Spread (`...`) como alternativa ao `.concat()` e `.push()`
Em projetos modernos com ES6+, costuma-se usar o Operador Spread (`...`) para unificar vetores. Ele "desempacota" os itens de um array dentro de outro:

```javascript
let v1 = [1, 2, 3];
let v2 = [4, 5, 6];

// Unindo vetores com Spread operator
let juncao = [...v1, ...v2]; // Resulta em [1, 2, 3, 4, 5, 6]

// Adicionando item no início sem unshift
let novoInicio = ['Zero', ...v1]; // Resulta em ['Zero', 1, 2, 3]
```

---

## Resumo Relâmpago

- **Vetores (Arrays)** armazenam múltiplos valores organizados sob um único nome de variável.
- A criação de vetores deve ser feita preferencialmente pela sintaxe literal de colchetes `[]`.
- A contagem de índices no JavaScript sempre inicia na posição 0.
- A propriedade `.length` retorna a quantidade total de elementos presentes no vetor.
- O último elemento do vetor é acessado dinamicamente através da fórmula `array[array.length - 1]`.
- Para percorrer um vetor com laços `for`, a condição de parada deve ser `índice < array.length`.
- O método `.concat()` une dois ou mais vetores em um novo array sem alterar os originais.
- O método `.unshift()` insere elementos no início do vetor e altera o array original.
- O método `.push()` insere elementos no final do vetor e altera o array original.
- Injetar o HTML gerado pelo laço `for` de uma só vez no DOM evita lentidão na página web.

---

## Guia Rápido de Memorização

- **Criar Array:** `let lista = ['A', 'B', 'C'];`
- **Primeiro Item:** `lista[0]`
- **Último Item:** `lista[lista.length - 1]` ou `lista.at(-1)`
- **Tamanho do Array:** `lista.length`
- **Adicionar no Início (Começo):** `lista.unshift('Item')`
- **Adicionar no Final (Fim):** `lista.push('Item')`
- **Juntar dois Arrays:** `let novo = array1.concat(array2)`
- **Estrutura para Percorrer Array:**
  ```javascript
  for (let i = 0; i < array.length; i++) {
      console.log(array[i]);
  }
  ```

---

# Controle de Fluxo (Break/Continue), Funções em JavaScript e Modularização de Código

## Visão Geral
Nesta etapa do aprendizado de lógica e arquitetura de software, exploramos o controle fino de laços de repetição e a criação de funções reutilizáveis, além de modularizar o projeto separando o código JavaScript em arquivos externos `.js`.

- **Controle de Fluxo (`break`/`continue`):** Instruções para alterar a execução normal de um laço de repetição.
- **Funções:** Blocos reutilizáveis que realizam tarefas específicas, recebem parâmetros e retornam resultados (`return`).
- **Modularização:** Separação da estrutura (HTML) da lógica/comportamento (JavaScript) em arquivos distintos.

---

## Entendendo o Conceito

### O Desvio de Fluxo no Loop
- **`break` (O Freio de Mão):** Interrompe o laço e encerra a execução imediatamente.
- **`continue` (O Pulo/Lomba):** Ignora o restante do código da iteração atual e avança direto para a próxima volta.

### O Conceito de Função (A Caixa-Preta)
Uma função processa dados de entrada (parâmetros) dentro de seu corpo de execução e devolve um resultado (`return`):

```
[ Entradas / Parâmetros ] ───► ┌─────────────────────────┐
                               │     FUNÇÃO / MÁQUINA    │
                               │  (Processa a lógica)    │ ───► [ Saída / Return ]
                               └─────────────────────────┘
```

- **Parâmetros (Entrada):** Dados passados para a função.
- **Corpo da Função (Processamento):** Lógica executada internamente.
- **`return` (Saída):** Resultado devolvido para quem a chamou.

### Analogia do Cotidiano: O Micro-ondas
- **Função:** `esquentarAlimento()`
- **Parâmetros:** O prato de comida e o tempo em segundos.
- **Processamento:** O aquecimento interno.
- **`return`:** O "bip" com o prato aquecido.
- *Sem parâmetros:* Apertar o botão "Pipoca" pré-programado sem alterar tempo ou potência.

---

## Conceitos Fundamentais

### Interruptores de Laço: `break` vs `continue`

```javascript
// Exemplo com break: Interrompe no 8
for (let cont = 0; cont <= 10; cont++) {
    if (cont === 8) {
        break; // Cancela o laço no 8. Não exibe 8, 9 ou 10.
    }
}

// Exemplo com continue: Pula o 8
for (let cont = 0; cont <= 10; cont++) {
    if (cont === 8) {
        continue; // Pula a iteração 8 e continua no 9 e 10.
    }
}
```

### Anatomia de uma Função em JavaScript

```javascript
function nomeDaFuncao(parametro1, parametro2) {
    // Bloco de código / Lógica
    let resultado = parametro1 + parametro2;
    
    return resultado; // Devolve o valor para quem chamou
}
```

- **`function`:** Palavra-chave obrigatória.
- **Nome da Função:** Identificador claro em formato de ação (`Soma`, `CalcularMedia`).
- **Parâmetros:** Variáveis locais declaradas para receber argumentos na chamada.
- **Instrução `return`:** Encerra a função e devolve o valor calculated. Caso omitido, retorna `undefined`.

### Separação de Responsabilidades: HTML vs JS Externo

```html
<!-- No arquivo HTML -->
<script src="02-funcao-com-parametros.js"></script>
```

> **Dica de Produtividade no VS Code:**
> 1. Escreva a tag `<script src="nomeDoArquivo.js"></script>`.
> 2. Mantenha a tecla **Ctrl** pressionada e clique sobre `"nomeDoArquivo.js"`.
> 3. Clique em **Create File** para gerar o arquivo `.js` instantaneamente.

---

## Código / Exemplos Práticos

### Exemplo 1: Interrompendo o Laço com `break` (`break.html`)

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Controle de Fluxo - break</title>
</head>
<body>
    <h1>Controle de Fluxo - break</h1>
    <p id="teste"></p>

    <script>
        let resposta = '';

        for (let cont = 0; cont <= 10; cont++) {
            if (cont === 8) {
                break; // Cancela o laço ao atingir 8
            }
            resposta += 'Valor da variável é: ' + cont + '<br/>';
        }

        document.getElementById('teste').innerHTML = resposta;
    </script>
</body>
</html>
```

### Exemplo 2: Pulando uma Iteração com `continue` (`continue.html`)

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Controle de Fluxo - continue</title>
</head>
<body>
    <h1>Controle de Fluxo - continue</h1>
    <p id="teste"></p>

    <script>
        let resposta = '';

        for (let cont = 0; cont <= 10; cont++) {
            if (cont === 8) {
                continue; // Pula apenas o valor 8
            }
            resposta += 'Valor da variável é: ' + cont + '<br/>';
        }

        document.getElementById('teste').innerHTML = resposta;
    </script>
</body>
</html>
```

### Exemplo 3: Função Sem Parâmetros Disparada por Botão (`funcao-sem-parametro.html`)

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Função sem Parâmetro</title>
</head>
<body>
    <h1>Função sem Parâmetro</h1>
    <p id="teste"></p>
    
    <button type="button" onclick="mostraTexto();">Mostrar Dados</button>

    <script>
        function mostraTexto() {
            let texto = 'Linguagem JavaScript<br/>';
            let media = ((2 + 5 + 8) / 3) + '<br/>';
            let resposta = true;

            document.getElementById('teste').innerHTML = texto + media + resposta;
        }
    </script>
</body>
</html>
```

### Exemplo 4: Função Com Parâmetros e Arquivo JS Externo

**Arquivo HTML (`funcao-com-parametros.html`):**
```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Função com Parâmetros</title>
</head>
<body>
    <h1>Função com Parâmetros</h1>
    <p id="teste">A soma dos números é: </p>

    <script src="02-funcao-com-parametros.js"></script>
</body>
</html>
```

**Arquivo JS (`02-funcao-com-parametros.js`):**
```javascript
// Declaração da função com dois parâmetros (a, b)
function Soma(a, b) {
    return a + b;
}

let num1 = 0;
let num2 = 0;

num1 = parseInt(prompt('Digite o 1º número:', '0')) || 0;
num2 = parseInt(prompt('Digite o 2º número:', '0')) || 0;

document.getElementById('teste').innerHTML += Soma(num1, num2);
```

### Exemplo 5: Calculadora com 4 Funções Matemáticas e Eventos de Botão

**Arquivo HTML (`calculadora-botoes.html`):**
```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Calculadora com Funções e Botões</title>
</head>
<body>
    <h1>Calculadora com Funções e Parâmetros</h1>
    
    <p id="teste1">A soma dos números é: </p>
    <p id="teste2">A subtração dos números é: </p>
    <p id="teste3">A multiplicação dos números é: </p>
    <p id="teste4">A divisão dos números é: </p>

    <button type="button" onclick="document.getElementById('teste1').innerHTML += Soma(num1, num2);">Soma</button>
    <button type="button" onclick="document.getElementById('teste2').innerHTML += Sub(num1, num2);">Subtração</button>
    <button type="button" onclick="document.getElementById('teste3').innerHTML += Mult(num1, num2);">Multiplicação</button>
    <button type="button" onclick="document.getElementById('teste4').innerHTML += Div(num1, num2);">Divisão</button>

    <script src="03-funcao-com-parametros.js"></script>
</body>
</html>
```

**Arquivo JS (`03-funcao-com-parametros.js`):**
```javascript
// Módulo de Funções Aritméticas (Retornam valores puros)
function Soma(a, b) {
    return a + b;
}

function Sub(a, b) {
    return a - b;
}

function Mult(a, b) {
    return a * b;
}

function Div(a, b) {
    return a / b;
}

let num1 = 0;
let num2 = 0;

num1 = parseInt(prompt('Digite o 1º número:', '0')) || 0;
num2 = parseInt(prompt('Digite o 2º número:', '0')) || 0;
```

### Exemplo 6: Sistema de Média Escolar com Função de 4 Parâmetros

**Arquivo HTML (`media-aluno.html`):**
```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Cálculo de Média do Aluno</title>
</head>
<body>
    <h1>Cálculo de Média Escolar</h1>
    <p id="teste">A média do(a) aluno(a) é: </p>

    <script src="04-funcao-com-parametros.js"></script>
</body>
</html>
```

**Arquivo JS (`04-funcao-com-parametros.js`):**
```javascript
function Media(a, b, c, d) {
    return (a + b + c + d) / 4;
}

let nota1 = 0, nota2 = 0, nota3 = 0, nota4 = 0;
alert('Informe as 4 notas do(a) aluno(a)');

nota1 = parseFloat(prompt('Digite a 1ª nota:', '0')) || 0;
nota2 = parseFloat(prompt('Digite a 2ª nota:', '0')) || 0;
nota3 = parseFloat(prompt('Digite a 3ª nota:', '0')) || 0;
nota4 = parseFloat(prompt('Digite a 4ª nota:', '0')) || 0;

document.getElementById('teste').innerHTML += Media(nota1, nota2, nota3, nota4).toFixed(1);
```

---

## Desmontando o Código

### 1. Funcionamento do `break` (Exemplo 1)
1. O laço `for` inicia com `cont = 0`.
2. Concatena e imprime `"Valor da variável é: X"`.
3. Quando `cont` atinge `8`, `if (cont === 8)` torna-se verdadeiro.
4. O `break` encerra o laço na hora, sem concatenar o valor `8`.
5. A execução avança para o `document.getElementById()`, exibindo de `0` até `7`.

### 2. Funcionamento de `Media(nota1, nota2, nota3, nota4)` (Exemplo 6)
1. Se as notas inseridas forem `8`, `7`, `6` e `9`:
2. A chamada realiza a associação posicional: `a = 8`, `b = 7`, `c = 6`, `d = 9`.
3. O cálculo interno realiza `(8 + 7 + 6 + 9) / 4 = 7.5`.
4. `return 7.5` envia o valor de volta.
5. `.toFixed(1)` formata o número com 1 casa decimal antes da exibição no DOM.

### Passo a Passo: Criando e Ligando Arquivos JS Externos
1. Crie o arquivo HTML (`index.html`).
2. Adicione a tag `<script src="meuscript.js"></script>` no `<body>`.
3. Pressione **Ctrl + Clique** sobre `"meuscript.js"`.
4. Clique em **Create File** no VS Code.
5. Escreva apenas código JavaScript puro (sem tags `<script>`).

---

## Tabelas Comparativas

### `break` vs `continue`
| Característica | `break` | `continue` |
| :--- | :--- | :--- |
| **Ação no Laço** | Encerra o laço completamente. | Pula apenas a iteração atual e passa para a próxima. |
| **Próxima Linha Executada** | A primeira linha após o laço. | O incremento e o teste da próxima volta. |
| **Uso Comum** | Parar buscas ao encontrar o item desejado. | Ignorar dados inválidos ou filtrar elementos. |

### Funções Sem Parâmetro vs Com Parâmetros
| Tipo de Função | Recebe Dados Externos? | Flexibilidade | Exemplo de Uso |
| :--- | :--- | :--- | :--- |
| **Sem Parâmetro** | Não | Baixa (executa tarefas fixas). | Limpar tela, exibir aviso genérico. |
| **Com Parâmetros** | Sim | Alta (trabalha com dados dinâmicos). | Somar valores variáveis, calcular médias. |

### Script Interno vs Script Externo
| Abordagem | Onde fica o código JS? | Vantagem | Desvantagem |
| :--- | :--- | :--- | :--- |
| **Script Interno** | Dentro da tag `<script>` no HTML | Rápido para testes isolados. | Dificulta reuso e polui a estrutura HTML. |
| **Script Externo** | Em arquivo `.js` separado | Código modular, limpo e reutilizável. | Requer atenção aos caminhos de arquivo (`src`). |

---

## Erros Comuns e Cuidados

1. **Colocar Tags `<script>` em Arquivos `.js`:**
   - ❌ **Incorreto:** Escrever `<script> let x = 10; </script>` dentro do arquivo `.js`.
   - **Solução:** Arquivos `.js` contêm apenas lógica JavaScript pura.
2. **Confusão entre Parâmetros e Argumentos:**
   - **Parâmetros:** Variáveis declaradas na assinatura da função (`function Soma(a, b)`).
   - **Argumentos:** Valores reais passados ao invocar a função (`Soma(num1, num2)`).
3. **Dupla Extensão no Nome do Arquivo (`.html.html`):**
   - **Cuidado:** Ao criar o arquivo no editor, evite digitar a extensão duas vezes caso o programa já a adicione automaticamente.

---

## Aprofundamento e Boas Práticas

### Funções Puras vs Manipulação Direta do DOM
Manter funções como `Soma(a, b)` focadas unicamente no cálculo (`return a + b;`) é uma boa prática chamada **Função Pura**:
- A função processa os dados e retorna o resultado sem causar efeitos colaterais.
- A camada de apresentação (HTML/DOM) decide como e onde exibir a informação.

### Arrow Functions (Sintaxe ES6)
Em JavaScript moderno, funções simples podem ser escritas de forma mais enxuta:

```javascript
// Função tradicional:
function Soma(a, b) {
    return a + b;
}

// Arrow Function equivalente:
const Soma = (a, b) => a + b;
```

---

## Resumo Relâmpago

- `break` encerra um laço de repetição imediatamente.
- `continue` pula a volta atual e avança para a próxima iteração.
- Funções são blocos reutilizáveis de código com tarefas definidas.
- `return` envia o resultado da função de volta ao ponto de chamada.
- Arquivos `.js` externos isolam a lógica do documento HTML.
- `parseFloat()` e `parseInt()` convertem entradas de texto (`prompt`) em valores numéricos.
- Funções puras aumentam a reusabilidade do código em diferentes partes do sistema.

---

## Guia Rápido de Memorização

- **Sintaxe de Função:** `function nome(p1, p2) { return p1 + p2; }`
- **Interromper Loop:** `break;`
- **Pular Iteração:** `continue;`
- **Ligar JS Externo:** `<script src="script.js"></script>`
- **Chamar Função:** `let res = nome(val1, val2);`
- **Criar Arquivo no VS Code:** `Ctrl + Clique` sobre o caminho na tag `<script src="...">`

---

# Animações no DOM com Temporizadores (`setInterval`/`clearInterval`) e Eventos de Mouse (`onmousedown`/`onmouseup`)

---

**Visão Geral**

Nesta aula, dei um passo importante na manipulação avançada do **DOM (Document Object Model)**. Aprendi a criar **animações dinâmicas via código** utilizando temporizadores em JavaScript, além de responder a interações físicas do usuário na tela através de **eventos de clique e pressão do mouse**.

- **O que é:** *Temporizadores (`setInterval`/`clearInterval`):* Funções nativas que executam um bloco de código repetidamente em intervalos fixos de tempo (em milissegundos).
- *Eventos de Mouse (`onmousedown`/`onmouseup`):* Eventos do DOM disparados exatamente no momento em que o usuário pressiona ou solta o botão do mouse.
- **Para que serve:**
  - Criar efeitos visuais, jogos, banners animados e contadores na tela.
  - Alterar elementos visuais (como trocar uma imagem ou mudar cores) enquanto o usuário mantém o botão do mouse pressionado.
- **Por que é importante:** A Web moderna é rica em microinterações e elementos visuais responsivos. Saber manipular estilos e atributos dinamicamente em relação ao tempo e ao comportamento do mouse torna nossas páginas vivas e atraentes.
- **Ideia principal da aula:** Entender a relação indispensável entre o **CSS (`position: relative` / `position: absolute`)** e o **JavaScript (`element.style.top` / `element.style.left`)** para mover objetos na tela, controlar o ciclo de execução de temporizadores com `clearInterval()` e trocar atributos HTML (`src`) em tempo de execução.

---

**Entendendo o Conceito**

## Como Funciona a Animação por Código?

Uma animação em tela nada mais é do que uma **sequência de fotos paradas exibidas rapidamente**, onde a posição do elemento muda ligeiramente a cada quadro (*frame*).

    [ Posição: 0px ] ──► (Espera 5ms) ──► [ Posição: 1px ] ──► (Espera 5ms) ──► [ Posição: 2px ] ...

1. Definimos o ponto de partida (`posicao = 0`).
2. O `setInterval()` dispara uma função de deslocamento a cada X milissegundos.
3. A função incrementa a variável (`posicao++`) e aplica o novo valor no CSS do elemento (`elemento.style.top = posicao + 'px'`).
4. Quando atinge o limite do contêiner, o `clearInterval()` cancela o temporizador para interromper o movimento.

---

## Eventos de Clique Continuado (`mousedown` vs `mouseup`)

Diferente do evento `onclick` (que só dispara quando o clique é completo — apertar + soltar), dividimos essa ação em duas etapas:

- **`onmousedown`:** Dispara no exato milissegundo em que o botão do mouse é **pressionado** para baixo.
- **`onmouseup`:** Dispara no exato momento em que o botão do mouse é **solto**.

    [ Pressionou o botão ] ──► Evento onmousedown ──► [ Executa Acende() / Carro1() ]
    [ Soltou o botão ]     ──► Evento onmouseup   ──► [ Executa Apaga() / Carro2() ]

> **Analogia do Cotidiano**
>
> - **Animação com Temporizador:** Pense em uma **esteira rolante com um cronômetro de precisão**. A cada bipe do relógio (`setInterval`), a esteira anda 1 milímetro. Quando o pacote chega ao fim da esteira (`limite == 350`), o sensor desliga o motor (`clearInterval`).
> - **Eventos `mousedown`/`mouseup`:** Pense na **campainha de uma casa ou na buzina de um carro**. Enquanto você mantém a mão pressionando o botão (`mousedown`), o som toca/a luz acende. No momento em que você tira o dedo (`mouseup`), o som para/a luz apaga.

---

## Conceitos Fundamentais

**O Papel do CSS no Movimento com JS**

Para que o JavaScript consiga mover um elemento usando as propriedades `style.top` e `style.left`, a estrutura do CSS **deve obrigatoriamente** definir o posicionamento:

- **Contêiner Pai (`#quadrado`):** Deve ter `position: relative`. Ele serve como o mapa/fronteira de referência.
- **Elemento Filho (`#bola`):** Deve ter `position: absolute`. Isso permite que ele flutue e se desloque livremente dentro dos limites do pai a partir das coordenadas `top` (topo) e `left` (esquerda).

---

**Os Métodos de Temporização**

**`setInterval(funcao, tempoEmMs)`**

Executa a função passada repetidamente a cada intervalo de tempo especificado em milissegundos (`1 segundo = 1000 ms`). Retorna um número identificador (**ID**) do temporizador.

    let id = setInterval(Local, 5); // Executa a função Local() a cada 5 milissegundos

**`clearInterval(idDoTemporizador)`**

Interrompe e cancela a execução do temporizador associado ao ID informado. É essencial para impedir que o elemento continue se movendo infinitamente para fora da tela.

---

**Manipulação de Atributos com o DOM (`.src`)**

Podemos alterar qualquer atributo de uma tag HTML diretamente via JavaScript. Para trocar o caminho de uma imagem dinamizada por eventos de mouse, basta reatribuir a propriedade `.src` do elemento capturado:

    document.getElementById('lampada').src = 'luz-acesa.gif';

---

### Código / Exemplos Práticos

**Exemplo 1: Animação Diagonal Simples (`animacao-simples.html`)**

Animação onde uma bola desliza na diagonal do canto superior esquerdo `(0,0)` até o limite inferior direito `(350,350)` do quadrado.

    <!DOCTYPE html>
    <html lang="pt-br">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Exemplo de DOM - Animação Simples</title>
        <style>
            #quadrado {
                width: 400px;
                height: 400px;
                position: relative; /* Define o limite para o elemento filho */
                background-color: #F5DEB3;
                border: 1px solid #333;
                border-radius: 30px;
            }

            #bola {
                width: 50px;
                height: 50px;
                border-radius: 50%;
                position: absolute; /* Permite movimentação via top e left */
                background-color: #A52A2A;
                top: 0px;
                left: 0px;
            }
        </style>
    </head>
    <body>
        <h1>Exemplo de setInterval() e clearInterval()</h1>
        <p><button type="button" onclick="Anima();">Anima</button></p>

        <div id="quadrado">
            <div id="bola"></div>
        </div>

        <script>
            function Anima() {
                let elemento = document.getElementById('bola');
                let posicao = 0;
                
                // Dispara a função Local() a cada 5ms e guarda o ID do timer
                let id = setInterval(Local, 5);

                function Local() {
                    // Largura do Quadrado (400px) - Largura da Bola (50px) = 350px (Limite)
                    if (posicao >= 350) {
                        clearInterval(id); // Para a animação ao atingir o limite
                    } else {
                        posicao++; // Incrementa a posição
                        elemento.style.top = posicao + 'px';  // Move para baixo
                        elemento.style.left = posicao + 'px'; // Move para a direita
                    }
                }
            }
        </script>
    </body>
    </html>

---

**Exemplo 2: Interação com Imagem e Eventos de Mouse (`lampada.html`)**

Efeito de acender uma lâmpada ao pressionar o botão do mouse e apagar ao soltar.

    <!DOCTYPE html>
    <html lang="pt-br">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Exemplo de DOM - Eventos de Mouse</title>
    </head>
    <body>
        <h1>Eventos onmousedown e onmouseup</h1>

        <img src="luz-apagada.gif" alt="Lâmpada" title="Lâmpada" id="lampada"
             onmousedown="Acende();" onmouseup="Apaga();">

        <p>Clique na lâmpada e mantenha o botão do mouse pressionado.</p>

        <script>
            // Função para acender a lâmpada (disparada ao pressionar o botão)
            function Acende() {
                document.getElementById('lampada').src = 'luz-acesa.gif';
            }

            // Função para apagar a lâmpada (disparada ao soltar o botão)
            function Apaga() {
                document.getElementById('lampada').src = 'luz-apagada.gif';
            }
        </script>
    </body>
    </html>

---

**Exemplo 3: Atividade Prática 1 — Animação com Botões de Ida e Volta**

Aprimoramento da animação adicionando controle completo de ida e retorno da bola ao ponto de origem `(0,0)`.

    <!DOCTYPE html>
    <html lang="pt-br">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Exemplo de DOM - Atividade Animação Completa</title>
        <style>
            #quadrado {
                width: 400px;
                height: 400px;
                position: relative;
                background-color: #000000;
                border: 1px solid #2f2930;
                border-radius: 30px;
            }

            #bola {
                width: 50px;
                height: 50px;
                border-radius: 50%;
                position: absolute;
                background-color: #4c0d70;
                top: 0px;
                left: 0px;
            }
        </style>
    </head>
    <body>
        <h1>setInterval() e clearInterval() - Controle de Ida e Volta</h1>
        <p>
            <button type="button" onclick="Anima();">Avançar (Ida)</button>
            <button type="button" onclick="Voltar();">Retornar (Volta)</button>
        </p>

        <div id="quadrado">
            <div id="bola"></div>
        </div>

        <script>
            // Função para mover a bola para frente (Ida)
            function Anima() {
                let elemento = document.getElementById('bola');
                let posicao = 0;
                let id = setInterval(Local, 5);

                function Local() {
                    if (posicao >= 350) {
                        clearInterval(id);
                    } else {
                        posicao++;
                        elemento.style.top = posicao + 'px';
                        elemento.style.left = posicao + 'px';
                    }
                }
            }

            // Função para retornar a bola para a origem (Volta)
            function Voltar() {
                let elemento = document.getElementById('bola');
                let posicao = 350;
                let id = setInterval(Local, 5);

                function Local() {
                    if (posicao <= 0) {
                        clearInterval(id);
                    } else {
                        posicao--;
                        elemento.style.top = posicao + 'px';
                        elemento.style.left = posicao + 'px';
                    }
                }
            }
        </script>
    </body>
    </html>

---

**Exemplo 4: Atividade Prática 2 — Troca de Imagem Dinâmica (Carro)**

Exercício praticando a substituição de imagens dinâmicas sob controle do mouse.

    <!DOCTYPE html>
    <html lang="pt-br">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Exemplo de DOM - Atividade Troca de Carro</title>
    </head>
    <body>
        <h1>Atividade: Manipulação de Imagem com Mouse</h1>

        <img src="carro1.jpg" alt="Carro" title="Clique para alterar" id="carro"
             onmousedown="MudaCarro();" onmouseup="RestauraCarro();">

        <p>Clique na imagem do carro e mantenha o mouse pressionado.</p>

        <script>
            // Exibe a imagem secundária enquanto pressionado
            function MudaCarro() {
                document.getElementById('carro').src = 'carro2.jpg';
            }

            // Restaura a imagem original ao soltar o botão
            function RestauraCarro() {
                document.getElementById('carro').src = 'carro1.jpg';
            }
        </script>
    </body>
    </html>

---

**Desmontando o Código**

**Desmontando o Cálculo de Limite da Animação: `posicao == 350`**

Por que o limite é `350px` e não `400px` (largura do quadrado)?

    Espaço Livre = Largura do Contêiner − Largura do Elemento

    Espaço Livre = 400px − 50px = 350px

Se permitíssemos `posicao` chegar a `400px`, a bola ultrapassaria e sairia para fora da borda do quadrado pai!

---

**Desmontando a Concatenação de Unidades CSS: `elemento.style.top = posicao + 'px';`**

O JavaScript manipula valores numéricos puros (ex: `10`, `11`, `12`). No entanto, regras de estilo CSS exigem **unidades de medida** obrigatórias (como `px`, `%`, `rem`).

- Portanto, devemos sempre concatenar o valor numérico com a string `'px'`.
- Sem a inclusão da string `'px'`, a propriedade do CSS simplesmente ignora a instrução e o objeto não se move.

---

**Desmontando a Função Interna (*Closure/Scope*): `setInterval(Local, 5)`**

Reparou que a função `Local()` foi declarada **dentro** da função `Anima()`?

- Isso garante que a função de deslocamento tenha acesso direto às variáveis `elemento`, `posicao` e `id` declaradas na função pai.
- O primeiro parâmetro do `setInterval` recebe apenas o **nome da função** `Local` (sem parênteses `()`). Se colocássemos `Local()`, a função seria executada imediatamente uma única vez, em vez de ser agendada pelo temporizador.

---

**Passo a Passo: Construindo Animações com DOM e CSS**

    1. Montar a Estrutura HTML:
       Crie uma <div> pai (caixa) e uma <div> filho (objeto a mover) com IDs únicos.

    2. Configurar o Posicionamento CSS:
       Aplique `position: relative` na <div> pai e `position: absolute` com `top: 0` e `left: 0` na <div> filho.

    3. Mapear o Elemento no JavaScript:
       Capture a div filho usando `document.getElementById('objeto')`.

    4. Inicializar Temporizador:
       Crie uma variável de controle (`posicao = 0`) e chame `let id = setInterval(funcaoCallback, tempoMs)`.

    5. Atualizar Posição na Callback:
       A cada ciclo, altere `posicao++` (ou `posicao--`) e injete no CSS com `elemento.style.top = posicao + 'px'`.

    6. Validar Ponto de Parada:
       Verifique se atingiu o limite pretendido com `if` e cancele o temporizador imediatamente com `clearInterval(id)`.

---

## Tabelas Comparativas

**Eventos de Clique e Mouse no DOM**

| **Evento HTML**   | **Quando Dispara?**                                              | **Exemplo Prático** |
| ----------------- | ---------------------------------------------------------------- | ------------------- |
| **`onclick`**     | Ao completar a ação inteira de clicar (pressionar + soltar).     | Botões de formulário, links, confirmações. |
| **`onmousedown`** | No exato milissegundo em que o botão do mouse é **pressionado**. | Mirar em jogos, dar zoom visual, acender luzes. |
| **`onmouseup`**   | No exato instante em que o botão do mouse é **solto**.          | Soltar itens arrastados (*Drag & Drop*), apagar luzes. |

---

**Temporizadores em JavaScript**

| **Método**                | **Funcionamento**                                                    | **Como Interromper?** |
| ------------------------- | -------------------------------------------------------------------- | --------------------- |
| **`setInterval(fn, ms)`** | Executa a função **repetidamente em loop** a cada intervalo de tempo. | `clearInterval(id)` |
| **`setTimeout(fn, ms)`**  | Executa a função **uma única vez** após aguardar o tempo estipulado. | `clearTimeout(id)` |

---

## Erros Comuns e Cuidados

**Erro de Digitação no Nome do Método de Limpeza (`clearInterfal`)**

- **Incorreto:** `clearInterfal(id);`
- **Correto:** `clearInterval(id);`
- **Sintoma:** O navegador lança um erro `Uncaught TypeError: clearInterfal is not a function` e a animação **não para nunca**, ultrapassando as bordas da página.

**Esquecer de Definir `position: absolute` no CSS**

- **Sintoma:** O código executa, a variável `posicao` incrementa, mas a bola continua parada no canto da tela.
- **Motivo:** No CSS, as propriedades `top`, `bottom`, `left` e `right` são **completamente ignoradas** em elementos com posicionamento padrão (`position: static`).

**Escrever Parênteses no Parâmetro do `setInterval`**

- **Incorreto:** `setInterval(Local(), 5);`
- **Correto:** `setInterval(Local, 5);`
- **Motivo:** Passar `Local()` executa a função uma vez no ato e entrega o seu *retorno* para o temporizador. Passar apenas `Local` envia a **referência da função** para que o temporizador a invoque repetidamente a cada 5ms.

**Conectar o Mesmo Evento para Ações Opostas**

- **Incorreto:** No código de troca do carro, atribuir a mesma imagem nos dois eventos ou trocar a ordem de `onmousedown` e `onmouseup`.
- **Correto:** `onmousedown` deve chamar a ação de alteração inicial e `onmouseup` deve obrigatoriamente chamar a ação de restauração.

---

## Aprofundamento e Boas Práticas

**Animações Modernas de Alta Performance: `requestAnimationFrame()`**

Embora o `setInterval()` seja excelente para entender temporizadores na lógica de programação, animações profissionais modernas para navegadores costumam utilizar o método **`requestAnimationFrame()`**.

- **Por que usar `requestAnimationFrame`?**
  - O `setInterval(..., 5)` tenta rodar o código rigidamente mesmo se a aba do navegador estiver minimizada, consumindo bateria e processamento à toa.
  - O `requestAnimationFrame()` sincroniza os quadros da animação diretamente com a taxa de atualização do monitor do usuário (ex: 60Hz / 120Hz), produzindo movimentos **muito mais suaves** e economizando processamento.

    // Exemplo conceitual moderno com requestAnimationFrame:
    function mover() {
        if (posicao < 350) {
            posicao++;
            elemento.style.left = posicao + 'px';
            requestAnimationFrame(mover);
        }
    }

    requestAnimationFrame(mover);

**Separação de Eventos JS do HTML (`addEventListener`)**

Em vez de poluir a tag `<img>` ou `<button>` com atributos HTML inline (`onmousedown="..."`, `onclick="..."`), a boa prática moderna recomenda atribuir os escutadores de eventos (*Event Listeners*) via script:

    const lampada = document.getElementById('lampada');

    // Adiciona os escutadores sem mexer no arquivo HTML
    lampada.addEventListener('mousedown', Acende);
    lampada.addEventListener('mouseup', Apaga);

---

**Resumo Relâmpago**

1. O método `setInterval(funcao, ms)` executa um bloco de código repetidamente em intervalos de tempo fixos.
2. O método `clearInterval(id)` cancela a execução de um temporizador ativo usando seu identificador.
3. Para movimentar elementos via JavaScript, o contêiner deve ser `position: relative` e o elemento `position: absolute`.
4. As coordenadas de deslocamento são aplicadas alterando propriedades do DOM como `style.top` e `style.left`.
5. Valores atribuídos ao CSS pelo JavaScript devem ser sempre concatenados com a unidade de medida `'px'`.
6. O evento `onmousedown` dispara no instante em que o botão do mouse é pressionado para baixo.
7. O evento `onmouseup` dispara no momento em que o botão do mouse é solto pelo usuário.
8. A propriedade `.src` do DOM permite substituir o caminho e o arquivo de uma imagem dinamicamente.
9. Passar parênteses ao definir o nome da callback em `setInterval(Local, 5)` é um erro comum.
10. O cálculo de limites de animação deve considerar a largura total do contêiner menos a largura do elemento animado.

---

## Guia Rápido de Memorização

- **Iniciar Temporizador:** `let id = setInterval(nomeFuncao, tempoEmMs);`
- **Parar Temporizador:** `clearInterval(id);`
- **Mover Elemento para Baixo:** `elemento.style.top = posicao + 'px';`
- **Mover Elemento para Direita:** `elemento.style.left = posicao + 'px';`
- **Pressionar Botão do Mouse:** `onmousedown="Funcao()"`
- **Soltar Botão do Mouse:** `onmouseup="Funcao()"`
- **Trocar Imagem via DOM:** `document.getElementById('id').src = 'nova-imagem.jpg';`
- **CSS Obrigatório para Animação:**

      #conteiner { position: relative; }
      #objetoAnimado { position: absolute; top: 0px; left: 0px; }