# Introdução ao Java: História, Configuração do Ambiente e Fundamentos da Linguagem

## Visão Geral
Nesta aula, iniciei meus estudos em Java, uma das linguagens de programação mais populares, robustas e utilizadas no mercado de tecnologia em todo o mundo.

A linguagem nasceu na década de 1990, dentro da empresa Sun Microsystems, criada por uma equipe liderada por James Gosling (conhecida como Green Team). Curiosamente, a ideia inicial era desenvolver um dispositivo portátil sem fio com tela sensível ao toque para controlar eletrodomésticos e eletrônicos (o projeto Star7). Como essa tecnologia estava muito à frente do seu tempo e o mercado não comprou a ideia, a equipe retrabalhou o projeto em 1995 para voltá-lo à recém-nascida Internet, criando o navegador HotJava, capaz de executar pequenos programas (Applets) diretamente na web.

Anos mais tarde, a Sun Microsystems foi adquirida pela Oracle, que é a responsável pelo desenvolvimento e manutenção do Java até hoje.

O grande diferencial do Java é o seu slogan WORA (*"Write Once, Run Anywhere"* — "Escreva uma vez, execute em qualquer lugar"). Isso significa que um programa escrito em Java pode rodar em praticamente qualquer sistema operacional sem precisar ter seu código reescrito.

### Onde o Java é utilizado hoje?
- **Back-end de Aplicações Web:** Muito forte no mercado corporativo e bancário (usando frameworks modernos e tecnologias tradicionais como Servlets e JSP).
- **Desenvolvimento Android:** Linguagem base nativa para criação de aplicativos móveis para Android.
- **Sistemas Desktop:** Softwares locais corporativos (como o programa oficial de declaração do Imposto de Renda no Brasil).
- **Games:** Jogos de grande porte (o exemplo mais famoso feito em Java é o Minecraft).
- **Dispositivos Embarcados e Robótica:** Utilizado em cartões inteligentes (*Smartcards*), robôs, sistemas de som e até em sondas espaciais da NASA.

---

## Entendendo o Conceito

### A Arquitetura do Java e a JVM
Entendi que o grande segredo do slogan WORA está na camada intermediária que o Java utiliza entre o nosso código e o sistema operacional: a **JVM** (*Java Virtual Machine* — Máquina Virtual Java).

Em linguagens como C ou C++, o código é compilado diretamente para o "idioma" do processador da máquina (código de máquina específico para Windows, Linux ou Mac). Se você mudar de sistema, precisa recompilar tudo.

No Java, o processo funciona em duas etapas:
1. **Compilação (`javac`):** O nosso código-fonte (arquivo `.java`) é traduzido pelo compilador para uma linguagem intermediária universal chamada **Bytecode** (arquivo `.class`).
2. **Execução (`java`):** A JVM lê esse arquivo `.class` e o traduz em tempo de execução para os comandos específicos do Sistema Operacional em que ela está instalada.

```
+---------------------+        +--------------------+        +------------------+        +----------------------+
| Aplicação Java      | -----> | Compilador (javac) | -----> | Bytecode (.class)| -----> | JVM (Virtual Machine)|
| (Arquivo .java)     |        +--------------------+        +------------------+        +----------------------+
+---------------------+                                                                         |
                                                                                                v
                                                                                     +----------------------+
                                                                                     | Sistema Operacional  |
                                                                                     | (Windows/Linux/Mac)  |
                                                                                     +----------------------+
```

> **Analogia do Tradutor Universal:**  
> Imagine que você escreve um livro em um idioma neutro universal (o Bytecode). Em vez de reescrever o livro para o espanhol, francês ou japonês, você apenas contrata um tradutor nativo de cada país (a JVM de cada Sistema Operacional) para ler aquele livro universal para a plateia local. O seu texto original nunca precisa mudar.

---

## Conceitos Fundamentais

### JDK vs. JVM vs. IDE
Para começar a programar em Java, preciso entender a diferença entre as ferramentas do ecossistema:
- **JDK (*Java Development Kit*):** É o kit de ferramentas completo do desenvolvedor. Ele contém o compilador (`javac`), utilitários e a própria JVM. Se vou programar, preciso baixar o JDK.
- **JVM (*Java Virtual Machine*):** É a máquina virtual que roda o bytecode. Ela vem embutida dentro do JDK.
- **IDE (*Integrated Development Environment*):** É o programa onde escrevemos o código. Ele facilita a nossa vida oferecendo editor de texto com destaques coloridos, auto-completar, gerenciamento de projetos e botões para compilar e rodar com um clique. Exemplos: Eclipse, NetBeans, IntelliJ IDEA (ou editores de código como o VS Code).

### Variáveis e Tipos de Dados
Em Java, uma variável é um espaço reservado na memória RAM do computador para armazenar uma informação que pode mudar durante a execução do programa.

Como o Java é uma linguagem fortemente tipada, sou obrigado a declarar o tipo exato de dado que uma variável vai guardar antes de usá-la, e ela só aceitará valores daquele tipo.

Os Tipos de Dados em Java se dividem em dois grupos:
1. **Tipos Primitivos:** Tipos nativos da linguagem que guardam valores simples diretamente na memória.
2. **Tipos Não Primitivos (Tipos de Referência):** Objetos e estruturas mais complexas (como texto estruturado).

#### Tabela Completa de Tipos de Dados

| Grupo | Tipo | Tamanho na Memória | Faixa de Valores / Descrição | Exemplo de Uso |
| :--- | :--- | :--- | :--- | :--- |
| **Inteiros** | `byte` | 1 byte | -128 até 127 | `byte idade = 25;` |
| **Inteiros** | `short` | 2 bytes | -32.768 até 32.767 | `short ano = 2026;` |
| **Inteiros** | `int` | 4 bytes | -2.147.483.648 até 2.147.483.647 (Mais comum) | `int populacao = 50000;` |
| **Inteiros** | `long` | 8 bytes | Valores inteiros gigantescos (exige sufixo `L`) | `long distancia = 999999999L;` |
| **Decimais (Flutuantes)** | `float` | 4 bytes | Precisão simples de casas decimais (exige sufixo `f`) | `float nota = 8.5f;` |
| **Decimais (Flutuantes)** | `double` | 8 bytes | Precisão dupla (Mais comum para decimais) | `double preco = 29.90;` |
| **Booleano** | `boolean` | 1 byte | Apenas `true` (verdadeiro) ou `false` (falso) | `boolean ativo = true;` |
| **Caractere** | `char` | 2 bytes | Um único caractere Unicode (entre aspas simples `' '`) | `char sexo = 'M';` |
| **Não Primitivo** | `String` | Variável | Cadeia de texto/caracteres (entre aspas dobras `" "`) | `String nome = "Bruss";` |

### Regras para Nomear Variáveis (Boas Práticas e Clean Code)
- Deve começar com letra minúscula.
- Não pode conter espaços nem caracteres especiais (como acentos, `~`, `@`, `-`), exceto `$` e `_`.
- Não pode usar palavras reservadas da linguagem (como `public`, `class`, `static`, `int`, `double`).
- **Usar o padrão `camelCase`:** Se o nome da variável tiver mais de uma palavra, a primeira palavra fica toda em minúsculas e as palavras seguintes começam com a primeira letra maiúscula (exemplo: `temperaturaAmbiente`, `arCondicionado`).

> **Anotação Importante:** Em Java, uma variável não pode ser utilizada sem antes ser inicializada (ou seja, receber um valor inicial).

---

## Códigos / Exemplos Práticos

### Exemplo 1: Primeiro Programa em Java (`Hello.java`)

```java
/**
 * Programa Hello World simples para testes de compilação manual.
 * 
 * @author Bruss Loza
 */
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```

### Exemplo 2: Estrutura Padrão com Pacote no Eclipse (`Hello.java`)

```java
package cursojava;

/**
 * Exemplo de estrutura de classe Java utilizando pacote.
 * 
 * @author Bruss Loza
 */
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```

### Exemplo 3: Trabalhando com Variáveis de Texto e Atribuições (`Fundamentos.java`)

```java
package cursojava;

public class Fundamentos {
    public static void main(String[] args) {
        // Declaração e inicialização direta na mesma linha
        String nome = "Bruss Loza";
        System.out.println(nome);

        // Declaração primeiro, atribuição de valor depois
        String nome1;
        nome1 = "Bruss Loza Carrasco";
        
        // Exibição com interpolação/concatenação de texto usando o operador '+'
        System.out.println("Nome: " + nome1);
    }
}
```

### Exemplo 4: Manipulação de Múltiplos Tipos de Dados (`FundamentosTipos.java`)

```java
package cursojava;

public class FundamentosTipos {
    public static void main(String[] args) {
        // Declaração de variáveis de diferentes tipos
        String nome = "Bruss Loza";
        int idade = 19;
        char sexo = 'M';
        double temperatura = 30.5;
        boolean arCondicionado = false;

        // Impressão dos valores formatados no console
        System.out.println("Nome: " + nome);
        System.out.println("Idade: " + idade);
        System.out.println("Sexo: " + sexo);
        System.out.println("Temperatura: " + temperatura);
        System.out.println("Ar condicionado: " + arCondicionado);
    }
}
```

### Exemplo 5: Operadores Aritméticos, Atribuição e Incremento (`Operadores.java`)

```java
package cursojava;

public class Operadores {
    public static void main(String[] args) {
        double i = 10;

        System.out.println("Operadores Aritméticos e Atribuições\n");
        System.out.println("Exemplos:\n");

        System.out.println("i = " + i); // Exibe o valor inicial da variável
        
        // Operações aritméticas diretamente no print (com parênteses para prioridade)
        System.out.println(i + " + 5 | i = " + (i + 5)); // Soma (15.0)
        System.out.println(i + " - 5 | i = " + (i - 5)); // Subtração (5.0)
        System.out.println(i + " * 5 | i = " + (i * 5)); // Multiplicação (50.0)
        System.out.println(i + " / 5 | i = " + (i / 5)); // Divisão (2.0)
        System.out.println(i + " % 5 | i = " + (i % 5)); // Módulo / Resto da divisão (0.0)
        
        System.out.println("------------------------");

        // Operadores de atribuição cumulativa (modificam o valor de i)
        System.out.println(i + " += 5 | i = " + (i += 5)); // i passa a ser 15.0
        System.out.println(i + " -= 5 | i = " + (i -= 5)); // i passa a ser 10.0
        System.out.println(i + " *= 5 | i = " + (i *= 5)); // i passa a ser 50.0
        System.out.println(i + " /= 5 | i = " + (i /= 5)); // i passa a ser 10.0

        System.out.println("------------------------");

        // Operadores de incremento e decremento unitário
        i++; // Incrementa 1 unidade (i = i + 1) -> i passa a ser 11.0
        System.out.println("i++ | " + i);

        i--; // Decrementa 1 unidade (i = i - 1) -> i volta a ser 10.0
        System.out.println("i-- | " + i);
    }
}
```

---

## Desmontando o Código

Vamos entender por dentro como funciona o esqueleto básico do Java, desmontando a estrutura do `Hello World!`:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```

### `public class Hello`
- **`public`:** Modificador de acesso. Significa que esta classe é visível e pode ser acessada por qualquer outra parte do programa.
- **`class`:** Palavra-chave obrigatória para definir uma classe. Tudo no Java deve estar dentro de uma classe.
- **`Hello`:** O nome da classe. **Regra de Ouro:** O nome da classe `public` deve ser rigorosamente idêntico ao nome do arquivo (exemplo: `Hello.java`). Se mudar a letra maiúscula ou minúscula, o código não compila.

### `public static void main(String[] args)`
Esta linha é o ponto de entrada (*entry point*) da aplicação. É por aqui que a JVM começa a ler e executar o programa.
- **`public`:** Permite que a JVM acesse o método externamente para rodar o programa.
- **`static`:** Permite que a JVM execute o método `main` sem precisar criar uma instância (objeto) da classe na memória.
- **`void`:** Indica o tipo de retorno. Significa que esse método executa suas instruções e não devolve nenhum valor no final.
- **`main`:** Nome padronizado do método principal reconhecido pelo Java.
- **`String[] args`:** Parâmetro que permite receber argumentos via linha de comando no terminal em forma de um vetor (*Array*) de palavras (`String`).

### `System.out.println("Hello World!");`
- **`System`:** Uma classe nativa do Java que fornece acesso a recursos do sistema.
- **`out`:** O objeto de saída padrão (o console/terminal).
- **`println`:** Método (*print line*) que imprime o texto informado entre aspas na tela e pula automaticamente para a próxima linha.
- **`;` (Ponto e Vírgula):** Obrigatório ao final de cada instrução Java. Se esquecer, gera erro de sintaxe.

---

## Passo a Passo

### Passo a Passo 1: Compilando e Executando Java Manualmente (Terminal / VS Code)
Para fixar como o Java funciona por baixo dos panos sem a "mágica" das IDEs, fiz o processo completo pelo terminal:

1. **Criar a pasta do projeto e abrir o VS Code:** Organizar os arquivos de código em um diretório limpo.
2. **Criar o arquivo `Hello.java`:** O arquivo de código-fonte precisa obrigatoriamente ter a extensão `.java` e o mesmo nome exato da classe interna.
3. Escrever o código estruturado e salvar.
4. **Abrir o Terminal (`Ctrl + J` no VS Code ou Prompt de Comando):** Executar os comandos do JDK.
5. **Listar o conteúdo da pasta com o comando `dir` (Windows) ou `ls` (Linux/Mac):** Confirmar que o arquivo `Hello.java` está presente no diretório atual.
6. **Compilar o arquivo digitando `javac Hello.java`:**  
   *O que acontece:* O compilador do Java lê o código humano (`.java`), verifica se há erros de sintaxe e cria o arquivo compilado em bytecode chamado `Hello.class`.
7. **Digitar `dir` novamente:**  
   *O que acontece:* Agora observo que existem dois arquivos na pasta: `Hello.java` (código-fonte) e `Hello.class` (bytecode gerado).
8. **Executar a aplicação digitando `java Hello`:**  
   *O que acontece:* A JVM é chamada, lê o bytecode `Hello.class` e executa o método `main`.  
   *Atenção:* No comando `java`, não adicionamos a extensão `.class`, apenas o nome da classe.

### Passo a Passo 2: Criando um Projeto Java do Zero no Eclipse
1. Abrir o Eclipse e fechar a tela de *Welcome*.
2. **Ajustar a perspectiva de trabalho:** Ir em `Window` ➔ `Perspective` ➔ `Open Perspective` ➔ `Java`. Organiza os painéis do Eclipse com o layout ideal.
3. **Criar o Projeto:**
   - Ir em `File` ➔ `New` ➔ `Java Project` (ou clicar em `Create a Java Project`).
   - Definir o nome do projeto (ex: `CursoJava`). Nomes de projetos não devem conter espaços.
   - Desmarcar a opção *Create module-info.java file* para evitar complicações com módulos em projetos simples.
   - Clicar em `Finish`.
4. **Criar um Pacote (Package):**
   - Clicar com o botão direito na pasta `src` ➔ `New` ➔ `Package`.
   - Nomear o pacote (ex: `cursojava`). Serve para organizar as classes em pastas e evitar conflitos de nomes. Convenção: usar sempre letras minúsculas.
5. **Criar a Classe:**
   - Clicar com o botão direito no pacote criado ➔ `New` ➔ `Class`.
   - Nomear a classe (ex: `Hello`).
   - Marcar a opção `public static void main(String[] args)` e *Generate comments*.
   - Clicar em `Finish`.
6. **Executar o Código:**
   - Clicar no botão verde de *Play* (ou pressionar `Ctrl + F11`). O resultado aparecerá na aba *Console* na parte inferior da tela.

---

## Tabelas Comparativas

### Tipos de Operadores em Java

| Categoria | Operadores | Função Principal | Exemplo |
| :--- | :--- | :--- | :--- |
| **Aritméticos** | `+`, `-`, `*`, `/`, `%` | Realizar cálculos matemáticos básicos. | `i + 5` (Soma) / `i % 2` (Resto) |
| **Atribuição Combinada** | `+=`, `-=`, `*=`, `/=` | Executa a operação e atualiza a variável. | `i += 5` (Equivale a `i = i + 5`) |
| **Incremento/Decremento** | `++`, `--` | Adiciona ou subtrai 1 unidade. | `i++` (Equivale a `i = i + 1`) |
| **Comparativos** | `>`, `>=`, `<`, `<=`, `==`, `!=` | Compara valores e retorna booleano (`true`/`false`). | `idade >= 18` / `x == y` |
| **Lógicos** | `&&`, `||`, `!` | Avalia múltiplas condições booleanas. | `(idade >= 18 && ativo == true)` |

### Tabela Verdade dos Operadores Lógicos (`&&`, `||`, `!`)
Os operadores lógicos servem para tomar decisões baseadas em múltiplas condições:
- **AND (`&&`) — "E":** Retorna `true` apenas se AMBAS as condições forem verdadeiras.
- **OR (`||`) — "OU":** Retorna `true` se PELO MENOS UMA das condições for verdadeira.
- **NOT (`!`) — "NÃO":** Inverte o valor booleano (o que é `true` vira `false`, o que é `false` vira `true`).

| Condição 1 | Condição 2 | AND (`&&`) | OR (`||`) | NOT Entrada 1 (`!`) |
| :---: | :---: | :---: | :---: | :---: |
| `false` | `false` | `false` | `false` | `true` |
| `false` | `true` | `false` | `true` | `true` |
| `true` | `false` | `false` | `true` | `false` |
| `true` | `true` | `true` | `true` | `false` |

---

## Erros Comuns e Cuidados

1. **Aglutinação de Palavras Reservadas (Erro de Digitação):**
   Acontece quando esquecemos de dar espaço entre os comandos. O Java não consegue interpretar as palavras juntas.
   ```java
   // ❌ Incorreto (Erro de compilação):
   publicclass Operadores {
       publicstaticvoid main(String[] args) { ... }
   }

   // ✅ Correto:
   public class Operadores {
       public static void main(String[] args) { ... }
   }
   ```

2. **Confusão entre Aspas Duplas e Aspas Simples:**
   - **Aspas Duplas (`" "`):** Usadas exclusivamente para cadeias de caracteres (`String`).
   - **Aspas Simples (`' '`):** Usadas exclusivamente para um único caractere primitivo (`char`).
   ```java
   // ❌ Incorreto:
   char sexo = "M";   // Tentar colocar String em char gera erro
   String nome = 'Bruss'; // Tentar colocar aspas simples em String gera erro

   // ✅ Correto:
   char sexo = 'M';
   String nome = "Bruss";
   ```

3. **Divergência de Nomes de Arquivo e Classe:**
   Se o seu arquivo se chama `Hello.java`, a classe pública dentro dele deve ser `public class Hello`.
   ```java
   // Se o arquivo salvo no disco for "Hello.java":
   // ❌ Incorreto:
   public class HelloWorld { ... } // Erro: Nome da classe difere do arquivo

   // ✅ Correto:
   public class Hello { ... }
   ```

---

## Conteúdo Complementar e Aprofundamento

### A Diferença entre JDK, JRE e JVM (Visão Completa)
Para nunca mais confundir os componentes do Java, vale a pena entender a relação de "bonecas russas" que existe entre eles:

- **JVM (*Java Virtual Machine*):** É o motor. Apenas executa o bytecode.
- **JRE (*Java Runtime Environment*):** É o ambiente de execução para o usuário final. Contém a JVM + as bibliotecas padrão do Java necessárias para rodar sistemas. (Se o usuário só quer rodar um programa em Java, ele precisa apenas da JRE).
- **JDK (*Java Development Kit*):** É o pacote do desenvolvedor. Contém a JRE + Ferramentas de Desenvolvimento (como o compilador `javac`, depuradores e documentadores).

$$\text{JDK} = \text{JRE} + \text{Ferramentas de Desenvolvimento (javac)}$$
$$\text{JRE} = \text{JVM} + \text{Bibliotecas Padrão (Java API)}$$

---

## Resumo Relâmpago

- O Java foi criado nos anos 90 pela Sun Microsystems e atualmente pertence à Oracle.
- Seu grande diferencial é o slogan WORA: *"Write Once, Run Anywhere"* (portabilidade total).
- A JVM (*Java Virtual Machine*) é quem lê o Bytecode universal (`.class`) e o traduz para o sistema operacional.
- O código-fonte (`.java`) é transformado em Bytecode (`.class`) pelo compilador `javac`.
- Para desenvolver em Java precisamos do JDK (que traz o `javac` e a JVM) e de uma IDE (como Eclipse).
- Toda aplicação Java inicia sua execução obrigatoriamente a partir do método `public static void main(String[] args)`.
- O Java é fortemente tipado: todas as variáveis precisam ter seu tipo declarado antes de serem usadas.
- Os tipos primitivos incluem inteiros (`int`, `byte`, `short`, `long`), decimais (`double`, `float`), lógicos (`boolean`) e caracteres (`char`).
- `String` não é um tipo primitivo, mas sim uma classe que representa uma cadeia de caracteres (texto).
- Operadores de atribuição cumulativa (`+=`, `-=`) e de incremento (`++`, `--`) modificam diretamente o valor armazenado na variável.

---

## Guia Rápido de Memorização

### Comandos do Terminal
- `javac Arquivo.java` ➔ Compila o código-fonte humano e gera o bytecode `Arquivo.class`.
- `java Arquivo` ➔ Executa a classe no ambiente da JVM (sem a extensão `.class`).

### Convenções de Nomenclatura
- **Classes:** `PascalCase` (primeira letra de cada palavra maiúscula, ex: `MinhaClasse`).
- **Variáveis e Métodos:** `camelCase` (primeira letra minúscula, próximas palavras maiúsculas, ex: `meuNome`).
- **Pacotes:** `lowercase` (tudo minúsculo, sem acentos, ex: `meupacote`).

### Atribuições e Incremento
- `i = i + 1` ➔ `i += 1` ➔ `i++` (Aumenta 1 unidade)
- `i = i - 1` ➔ `i -= 1` ➔ `i--` (Diminui 1 unidade)
- `i = i * 5` ➔ `i *= 5` (Multiplica o valor atual por 5)

---

# Estruturas de Controle (Condicionais e Laços de Repetição) e Exercícios Práticos em Java

---

**Visão Geral**

Nesta aula, avancei nos fundamentos do Java aprendendo a controlar o fluxo de execução dos programas através de **Estruturas Condicionais** e **Laços de Repetição (Loops)**, além de aplicar tudo isso em exercícios práticos do mundo real.

Até agora, meus códigos executavam de forma estritamente sequencial (linha após linha, de cima para baixo). Com as estruturas de controle, meus programas ganham "inteligência" para:

1. **Tomar decisões:** Executar determinados blocos de código apenas se uma condição for verdadeira (`if`, `else-if`, `else`, `switch-case`).
2. **Repetir tarefas:** Executar um mesmo bloco de código várias vezes enquanto uma condição for atendida (`for`, `while`, `do-while`), sem precisar duplicar linhas de código.

Também fiz exercícios práticos focados em lógica de programação: conversão de unidades de temperatura (Fahrenheit para Celsius), cálculo de viabilidade de combustível (Álcool vs. Gasolina) e cálculo de Índice de Massa Corporal (IMC) com formatação de saída.

---

**Entendendo o Conceito**

## Estruturas Condicionais (Decisão)

Servem para mudar o caminho que o programa vai seguir com base em testes lógicos.

> **Analogia da Estrada:**
>
> Imagine que você está dirigindo em uma rodovia. Chegando a uma bifurcação, existe uma placa: *"Se a sua carteira for categoria B, dobre à direita; caso contrário, siga em frente"*. A estrutura condicional faz exatamente essa checagem antes de decidir qual caminho o programa deve tomar.

## Laços de Repetição (Iteração)

Servem para automatizar processos repetitivos.

> **Analogia da Corrida:**
>
> Imagine um atleta correndo em uma pista circular. O treinador diz: *"Dê 10 voltas na pista"*. O atleta corre a primeira volta, conta 1, corre a segunda, conta 2... até chegar na 10ª volta e parar. O laço `for` funciona exatamente assim quando sabemos o número exato de repetições. Já o laço `while` seria como: *"Continue correndo enquanto você não estiver cansado"*.

---

# Conceitos Fundamentais

**Condicionais**

- **`if` (Se):** Avalia uma expressão booleana. Se for `true`, executa o bloco interno.
- **`else if` (Senão se):** Avalia uma nova condição caso o `if` anterior tenha sido `false`. Permite testar múltiplas opções em sequência.
- **`else` (Senão):** Bloco executado como "recurso final" quando nenhuma das condições anteriores for verdadeira.
- **`switch-case`:** Estrutura de escolha múltipla ideal para testar o valor exato de uma única variável (como menus de opções). Utiliza o comando `break` para interromper a execução e não invadir o caso seguinte, e o `default` para tratar opções inválidas.

**Laços de Repetição**

- **`for`:** Ideal quando sabemos previamente **quantas vezes** o bloco deve ser repetido. Possui três partes na sua declaração: `(inicialização; condição_de_parada; incremento)`.
- **`while` (Enquanto):** Testa a condição **antes** de executar o bloco. Se a condição for falsa logo de início, o bloco **nunca** é executado.
- **`do-while` (Faça... Enquanto):** Executa o bloco de código **pelo menos uma vez** e só depois testa a condição no final. É perfeito para menus interativos ou situações onde a primeira execução é obrigatória.

---

### Código / Exemplos Práticos

**Exemplo 1: Estruturas Condicionais (`Condicional.java`)**

    package cursojava;

    public class Condicional {
        public static void main(String[] args) {
            char sexo = 'M';
            int idade = 19;

            System.out.println("Estrutura de Controle Condicional\n");

            // Exemplo 1: Uso do if simples
            System.out.println("Exemplo 1: uso do if");
            if (sexo == 'M') {
                System.out.println("Alistamento militar obrigatório!");
            }

            System.out.println("\nExemplo 2: uso do if-else");
            if (idade < 18) {
                System.out.println("Você é menor de idade!");
            } else {
                System.out.println("Você é maior de idade");
            }

            System.out.println("\nExemplo 3: uso do else-if");
            if (idade < 16) {
                System.out.println("Proibido votar!");
            } else if (idade >= 18 && idade <= 70) {
                System.out.println("Obrigatório votar!");
            } else {
                System.out.println("Voto facultativo!");
            }

            System.out.println("\nExemplo 4: uso do Switch case");
            System.out.println("1 - Cadastro de clientes");
            System.out.println("2 - Cadastro de usuários");
            System.out.println("3 - Relatórios");
            
            int opcao = 1;
            switch (opcao) {
                case 1:
                    System.out.println("Clientes");
                    break;
                case 2:
                    System.out.println("Usuários");
                    break;
                case 3:
                    System.out.println("Relatórios");
                    break;
                default:
                    System.out.println("Opção inválida!");
                    break;
            }
        }
    }

---

**Exemplo 2: Laços de Repetição (`LacoRepeticao.java`)**

    package cursojava;

    public class LacoRepeticao {
        public static void main(String[] args) {
            System.out.println("Estrutura de Repetição");
            
            // Uso do FOR - Decremento
            System.out.println("Uso do FOR (Contagem regressiva / Repetição)");
            for (int i = 10; i > 0; i--) {
                System.out.println("Hello, Bruss");
            }

            // Uso do FOR - Contagem progressiva
            System.out.println("\nContagem de 0 até 10");
            for (int j = 0; j <= 10; j++) {
                System.out.println(j);
            }

            // Uso do FOR Encadeado - Tabuada Completa (0 a 10)
            System.out.println("\nTabuada");
            for (int tab = 0; tab <= 10; tab++) {
                System.out.println("");
                for (int valor = 0; valor <= 10; valor++) {
                    System.out.println(tab + " x " + valor + " = " + (tab * valor));
                }
            }

            // Uso do WHILE
            System.out.println("\nExemplo 2: Uso do WHILE");
            int cont = 1;
            while (cont <= 10) {
                System.out.println(cont);
                cont++; // Incremento fundamental para evitar loop infinito
            }

            // Uso do DO-WHILE
            System.out.println("\nExemplo 3: Uso do DO-WHILE");
            char novoJogo = 'n';
            do {
                System.out.println("Deseja jogar novamente [s/n]?");
                novoJogo = 'n';
            } while (novoJogo == 's');
            System.out.println("Game Over");

            System.out.println("");
            String sinal = "verde";
            do {
                System.out.println("O sinal está " + sinal);
                sinal = "vermelho";
            } while (sinal.equals("verde")); // Uso de .equals() para comparar Strings
            System.out.println("O sinal mudou. Pare!");
        }
    }

---

**Exemplo 3: Exercícios Práticos Resolvidos (`Atividades.java`)**

    package aula02;

    public class Atividades {
        public static void main(String[] args) {
            /*
             * ATIVIDADE 1: Conversão de Fahrenheit para Celsius
             * Fórmula: C = (5 * (F - 32)) / 9
             */
            System.out.println("Atividade 1");
            System.out.println("Conversão de Fahrenheit para Celsius\n");
            
            double f = 100.0;
            double c = (5 * (f - 32)) / 9;
            
            System.out.println("Temperatura em Fahrenheit: " + f);
            // Formatação com printf: %.2f limita a duas casas decimais e %n pula linha
            System.out.printf("Temperatura em Celsius: %.2f%n", c);

            /*
             * ATIVIDADE 2: Calculadora Flex (Álcool vs. Gasolina)
             * Regra: Álcool é vantajoso se custar até 70% (0.70) do preço da gasolina.
             */
            System.out.println("\n----------------------------------------");
            System.out.println("Atividade 2");
            System.out.println("Qual é mais vantajoso: Álcool x Gasolina\n");
            
            double alcool = 3.50;
            double gasolina = 5.80;
            
            System.out.println("Preço do Álcool: R$ " + alcool);
            System.out.println("Preço da Gasolina: R$ " + gasolina);
            
            if (alcool < 0.7 * gasolina) {
                System.out.println("Resultado: O Álcool é mais vantajoso!");
            } else {
                System.out.println("Resultado: A Gasolina é mais vantajosa!");
            }

            /*
             * ATIVIDADE 3: Cálculo e Classificação de IMC
             * Fórmula: IMC = Peso / (Altura * Altura)
             */
            System.out.println("\n----------------------------------------");
            System.out.println("Atividade 3");
            System.out.println("Calcular valor IMC\n");
            
            double peso = 75.0;
            double altura = 1.75;
            String classificacao;
            
            double imc = peso / (altura * altura);

            if (imc < 18.5) {
                classificacao = "Abaixo do peso";
            } else if (imc <= 24.9) {
                classificacao = "Peso ideal";
            } else if (imc <= 29.9) {
                classificacao = "Levemente acima do peso";
            } else if (imc <= 34.9) {
                classificacao = "Obesidade grau I";
            } else if (imc <= 39.9) {
                classificacao = "Obesidade grau II (severa)";
            } else {
                classificacao = "Obesidade grau III (mórbida)";
            }

            System.out.println("Peso: " + peso + " kg");
            System.out.println("Altura: " + altura + " m");
            System.out.printf("IMC: %.2f%n", imc);
            System.out.println("Classificação: " + classificacao);
        }
    }

---

**Desmontando o Código**

**A. Desmontando a Tabuada com Laços Encadeados (`for` dentro de `for`)**

    for (int tab = 0; tab <= 10; tab++) {
        for (int valor = 0; valor <= 10; valor++) {
            System.out.println(tab + " x " + valor + " = " + (tab * valor));
        }
    }

1. **Primeira linha (`for` externo):** Cria a variável `tab` começando em 0. Esse laço controla **qual tabuada** estamos calculando no momento (Tabuada do 0, do 1, do 2...).
2. **Segunda linha (`for` interno):** Cria a variável `valor` começando em 0. Para **CADA** rodada do laço externo, o laço interno executa **todas as suas 11 repetições** (de 0 até 10).
3. **Terceira linha (`println`):** Imprime a multiplicação do número da tabuada atual pelo valor do multiplicador.
4. **Fluxo:** `tab=0` roda `valor` de 0 a 10 ➔ Termina o interno ➔ `tab` vira 1 ➔ `valor` roda de 0 a 10 novamente... e assim sucessivamente até `tab=10`.

---

**Desmontando a Saída Formatada (`System.out.printf`)**

    System.out.printf("Temperatura em Celsius: %.2f%n", c);

1. **`System.out.printf`**: O `f` vem de *formatted* (formatado). Permite estruturar textos com marcadores de posição para variáveis.
2. **`%.2f`**: É um **especificador de formato**:

- `%`: Indica onde a variável será inserida.
- `.2`: Determina o número exato de casas decimais após a vírgula (arredondando o valor se necessário).
- `f`: Significa que o dado recebido é um número de ponto flutuante (`float` ou `double`).

3. **`%n`**: Especificador universal para quebra de linha (equivalente ao `\n`, mas garantido de funcionar em qualquer sistema operacional).
4. **`, c`**: Passa a variável `c` cujo valor preencherá o marcador `%.2f`.

---

**Passo a Passo**

**Como Estruturar uma Cadeia de Decisão Encadeada (`if / else if / else`)**

Ao resolver o problema do cálculo do IMC, segui estes passos de raciocínio lógico:

1. **Entrada de Dados e Cálculo Base:**

- Armazenar peso e altura em variáveis do tipo `double`.
- Calcular o IMC primeiro: `IMC = peso / (altura * altura)`.

2. **Organização da Lógica por Faixas Crescentes:**

- Começar do menor valor limite de corte (< 18.5).
- Como o `else if` só é avaliado se a condição anterior for falsa, não preciso testar se `imc >= 18.5 && imc <= 24.9`. Basta colocar `else if (imc <= 24.9)`!
- Motivo: Se o fluxo chegou no primeiro `else if`, é **garantido** que o IMC já é maior ou igual a 18.5. Isso simplifica o código e reduz erros.

3. **Fechamento Genérico com `else`:**

- O último caso (caso o IMC seja maior que 39.9) não precisa de um teste `else if (imc > 39.9)`. Usamos apenas o `else`, pois se o valor não caiu em nenhuma faixa anterior, ele só pode ser Obesidade III.

---

# Tabelas Comparativas

**Comparativo das Estruturas de Repetição em Java**

| **Estrutura**  | **Momento do Teste Condicional**     | **Mínimo de Execuções** | **Quando Utilizar?** |
| -------------- | ------------------------------------ | ----------------------- | -------------------- |
| **`for`**      | No início (antes de entrar no bloco) | 0 vezes                 | Quando você **sabe exatamente o número de repetições** prévio (ex: de 1 a 10). |
| **`while`**    | No início (antes de entrar no bloco) | 0 vezes                 | Quando você **não sabe quantas vezes** o bloco rodará e a execução depende de uma condição. |
| **`do-while`** | No final (após executar o bloco)     | **1 vez**               | Quando o código precisa ser executado **obrigatoriamente ao menos uma vez** antes da checagem. |

---

**`if-else` vs. `switch-case`**

| **Recurso**           | **`if-else`** | **`switch-case`** |
| --------------------- | ------------- | ----------------- |
| **Tipo de Avaliação** | Aceita intervalos, expressões complexas e operadores lógicos (`>`, `<`, `&&`, `||`). | Ideal para comparar valores específicos de uma variável. |
| **Tipos Suportados**  | Todos os tipos compatíveis com as expressões condicionais. | Inteiros (`byte`, `short`, `int`), `char`, `String` e Enums. |
| **Readabilidade**     | Pode ficar poluído se houver muitos `else if` aninhados. | Extremamente limpo e organizado para menus e seleções de opções. |

---

## Erros Comuns e Cuidados

**Esquecer o `break` no `switch-case` (Efeito Fall-Through)**

Se esquecer a palavra `break` ao final de um `case`, o Java continuará executando **todos os cases seguintes** de forma ininterrupta até encontrar um `break` ou o fim do bloco!

    // ❌ INCORRETO (Efeito Colateral):
    switch (opcao) {
        case 1:
            System.out.println("Clientes"); // Esqueceu o break!
        case 2:
            System.out.println("Usuários"); // Essa linha TAMBÉM será executada se opcao == 1
            break;
    }

    // ✅ CORRETO:
    switch (opcao) {
        case 1:
            System.out.println("Clientes");
            break; // Interrompe o switch imediatamente
        case 2:
            System.out.println("Usuários");
            break;
    }

---

**Comparar Strings com o Operador `==` em vez de `.equals()`**

Em Java, usar `==` para comparar textos (`String`) compara a **referência de memória** dos objetos, e não o conteúdo do texto em si. Isso pode gerar erros difíceis de encontrar.

    String sinal = "verde";

    // ❌ NÃO RECOMENDADO:
    while (sinal == "verde") {
        // ...
    }

    // ✅ CORRETO E SEGURO:
    while (sinal.equals("verde")) {
        // ...
    }

---

**Escrever Laços Infinitos no `while`**

Esquecer de atualizar/incrementar a variável de controle dentro do corpo do `while` fará com que o teste condicional seja sempre verdadeiro, podendo travar a aplicação ou consumir muitos recursos.

    int cont = 1;

    // ❌ INCORRETO (Loop Infinito):
    while (cont <= 10) {
        System.out.println(cont);
    }

    // ✅ CORRETO:
    while (cont <= 10) {
        System.out.println(cont);
        cont++;
    }

---

## Conteúdo Complementar e Aprofundamento

**Aprofundando a Formatação com `System.out.printf()`**

O uso do `printf` é essencial quando precisamos exibir valores financeiros ou medições científicas sem que o Java exiba dízimas infinitas.

**Principais Especificadores de Formato em Java:**

- **`%s`**: Substitui por textos (`String`).
- **`%d`**: Substitui por números inteiros (`byte`, `short`, `int`, `long`).
- **`%f`**: Substitui por números decimais (`float`, `double`).
- **`%.2f`**: Substitui por número decimal formatado com **2 casas após a vírgula**.
- **`%.1f`**: Substitui por número decimal formatado com **1 casa após a vírgula**.
- **`%n`**: Insere uma quebra de linha independente do sistema operacional (Windows/Linux/Mac).

**Exemplo prático combinado:**

    String produto = "Caneta";
    int quantidade = 5;
    double preco = 2.508;

    System.out.printf("Item: %s | Qtd: %d | Preço Un: R$ %.2f%n", produto, quantidade, preco);

    // Saída no console:
    // Item: Caneta | Qtd: 5 | Preço Un: R$ 2,51

---

**Resumo Relâmpago**

1. Estruturas de controle alteram o fluxo sequencial básico de execução de um programa.
2. A condicional `if` testa uma expressão booleana e executa um bloco se o resultado for verdadeiro.
3. O `else if` permite testar múltiplas condições em sequência e o `else` captura todos os casos restantes.
4. O `switch-case` é ideal para testar valores exatos de uma variável e exige o `break` em cada caso.
5. O laço `for` é recomendado para repetições com número de iterações previamente definido.
6. O laço `while` testa a condição no início e pode rodar 0 ou mais vezes.
7. O laço `do-while` executa o bloco obrigatoriamente 1 vez antes de testar a condição no final.
8. Sempre use `.equals()` em vez de `==` para comparar o conteúdo de variáveis do tipo `String`.
9. Um laço `while` exige a atualização interna da variável de controle para evitar loops infinitos.
10. O método `System.out.printf()` com o marcador `%.2f` arredonda e limita números decimais no console.

---

## Guia Rápido de Memorização

**Estruturas Condicionais**

    // Se / Senão se / Senão
    if (condicao1) { ... } 
    else if (condicao2) { ... } 
    else { ... }

    // Escolha Múltipla
    switch (variavel) {
        case valor1: ... break;
        default: ... break;
    }

**Laços de Repetição**

    // FOR (Início; Fim; Passo)
    for (int i = 0; i < 10; i++) { ... }

    // WHILE (Checa no Início)
    while (condicao) { ... incremento; }

    // DO-WHILE (Checa no Fim - Roda ao menos 1x)
    do { ... incremento; } while (condicao);

---

# Apostila Completa: Estruturas de Controle e Orientação a Objetos em Java

---

# Módulo 1: Estruturas de Controle (Condicionais e Laços de Repetição) e Exercícios Práticos em Java

## Visão Geral
Nesta aula, avancei nos fundamentos do Java aprendendo a controlar o fluxo de execução dos programas através de Estruturas Condicionais e Laços de Repetição (Loops), além de aplicar tudo isso em exercícios práticos do mundo real.

Até agora, meus códigos executavam de forma estritamente sequencial (linha após linha, de cima para baixo). Com as estruturas de controle, meus programas ganham "inteligência" para:
* **Tomar decisões:** Executar determinados blocos de código apenas se uma condição for verdadeira (`if`, `else-if`, `else`, `switch-case`).
* **Repetir tarefas:** Executar um mesmo bloco de código várias vezes enquanto uma condição for atendida (`for`, `while`, `do-while`), sem precisar duplicar linhas de código.

Também fiz exercícios práticos focados em lógica de programação: conversão de unidades de temperatura (Fahrenheit para Celsius), cálculo de viabilidade de combustível (Álcool vs. Gasolina) e cálculo de Índice de Massa Corporal (IMC) com formatação de saída.

---

## Entendendo o Conceito

### Estruturas Condicionais (Decisão)
Servem para mudar o caminho que o programa vai seguir com base em testes lógicos.
* **Analogia da Estrada:** Imagine que você está dirigindo em uma rodovia. Chegando a uma bifurcação, existe uma placa: *"Se a sua carteira for categoria B, dobre à direita; caso contrário, siga em frente"*. A estrutura condicional faz exatamente essa checagem antes de decidir qual caminho o programa deve tomar.

### Laços de Repetição (Iteração)
Servem para automatizar processos repetitivos.
* **Analogia da Corrida:** Imagine um atleta correndo em uma pista circular. O treinador diz: *"Dê 10 voltas na pista"*. O atleta corre a primeira volta, conta 1, corre a segunda, conta 2... até chegar na 10ª volta e parar. O laço `for` funciona exatamente assim quando sabemos o número exato de repetições. Já o laço `while` seria como: *"Continue correndo enquanto você não estiver cansado"*.

---

## Conceitos Fundamentais

### Condicionais
* **`if` (Se):** Avalia uma expressão booleana. Se for `true`, executa o bloco interno.
* **`else if` (Senão se):** Avalia uma nova condição caso o `if` anterior tenha sido `false`. Permite testar múltiplas opções em sequência.
* **`else` (Senão):** Bloco executado como "recurso final" quando nenhuma das condições anteriores for verdadeira.
* **`switch-case`:** Estrutura de escolha múltipla ideal para testar o valor exato de uma única variável (como menus de opções). Utiliza o comando `break` para interromper a execução e não invadir o caso seguinte, e o `default` para tratar opções inválidas.

### Laços de Repetição
* **`for`:** Ideal quando sabemos previamente quantas vezes o bloco deve ser repetido. Possui três partes na sua declaração: `(inicialização; condição_de_parada; incremento)`.
* **`while` (Enquanto):** Testa a condição antes de executar o bloco. Se a condição for falsa logo de início, o bloco nunca é executado.
* **`do-while` (Faça... Enquanto):** Executa o bloco de código pelo menos uma vez e só depois testa a condição no final. É perfeito para menus interativos ou situações onde a primeira execução é obrigatória.

---

## Código / Exemplos Práticos

### Exemplo 1: Estruturas Condicionais (`Condicional.java`)
```java
package cursojava;

public class Condicional {
    public static void main(String[] args) {
        char sexo = 'M';
        int idade = 19;

        System.out.println("Estrutura de Controle Condicional\n");

        // Exemplo 1: Uso do if simples
        System.out.println("Exemplo 1: uso do if");
        if (sexo == 'M') {
            System.out.println("Alistamento militar obrigatório!");
        }

        System.out.println("\nExemplo 2: uso do if-else");
        if (idade < 18) {
            System.out.println("Você é menor de idade!");
        } else {
            System.out.println("Você é maior de idade");
        }

        System.out.println("\nExemplo 3: uso do else-if");
        if (idade < 16) {
            System.out.println("Proibido votar!");
        } else if (idade >= 18 && idade <= 70) {
            System.out.println("Obrigatório votar!");
        } else {
            System.out.println("Voto facultativo!");
        }

        System.out.println("\nExemplo 4: uso do Switch case");
        System.out.println("1 - Cadastro de clientes");
        System.out.println("2 - Cadastro de usuários");
        System.out.println("3 - Relatórios");
        
        int opcao = 1;
        switch (opcao) {
            case 1:
                System.out.println("Clientes");
                break;
            case 2:
                System.out.println("Usuários");
                break;
            case 3:
                System.out.println("Relatórios");
                break;
            default:
                System.out.println("Opção inválida!");
                break;
        }
    }
}
```

### Exemplo 2: Laços de Repetição (`LacoRepeticao.java`)
```java
package cursojava;

public class LacoRepeticao {
    public static void main(String[] args) {
        System.out.println("Estrutura de Repetição");
        
        // Uso do FOR - Decremento
        System.out.println("Uso do FOR (Contagem regressiva / Repetição)");
        for (int i = 10; i > 0; i--) {
            System.out.println("Hello, Bruss");
        }

        // Uso do FOR - Contagem progressiva
        System.out.println("\nContagem de 0 até 10");
        for (int j = 0; j <= 10; j++) {
            System.out.println(j);
        }

        // Uso do FOR Encadeado - Tabuada Completa (0 a 10)
        System.out.println("\nTabuada");
        for (int tab = 0; tab <= 10; tab++) {
            System.out.println("");
            for (int valor = 0; valor <= 10; valor++) {
                System.out.println(tab + " x " + valor + " = " + (tab * valor));
            }
        }

        // Uso do WHILE
        System.out.println("\nExemplo 2: Uso do WHILE");
        int cont = 1;
        while (cont <= 10) {
            System.out.println(cont);
            cont++; // Incremento fundamental para evitar loop infinito
        }

        // Uso do DO-WHILE
        System.out.println("\nExemplo 3: Uso do DO-WHILE");
        char novoJogo = 'n';
        do {
            System.out.println("Deseja jogar novamente [s/n]?");
            novoJogo = 'n';
        } while (novoJogo == 's');
        System.out.println("Game Over");

        System.out.println("");
        String sinal = "verde";
        do {
            System.out.println("O sinal está " + sinal);
            sinal = "vermelho";
        } while (sinal.equals("verde")); // Uso de .equals() para comparar Strings
        System.out.println("O sinal mudou. Pare!");
    }
}
```

### Exemplo 3: Exercícios Práticos Resolvidos (`Atividades.java`)
```java
package aula02;

public class Atividades {
    public static void main(String[] args) {
        /*
         * ATIVIDADE 1: Conversão de Fahrenheit para Celsius
         * Fórmula: C = (5 * (F - 32)) / 9
         */
        System.out.println("Atividade 1");
        System.out.println("Conversão de Fahrenheit para Celsius\n");
        
        double f = 100.0;
        double c = (5 * (f - 32)) / 9;
        
        System.out.println("Temperatura em Fahrenheit: " + f);
        // Formatação com printf: %.2f limita a duas casas decimais e %n pula linha
        System.out.printf("Temperatura em Celsius: %.2f%n", c);

        /*
         * ATIVIDADE 2: Calculadora Flex (Álcool vs. Gasolina)
         * Regra: Álcool é vantajoso se custar até 70% (0.70) do preço da gasolina.
         */
        System.out.println("\n----------------------------------------");
        System.out.println("Atividade 2");
        System.out.println("Qual é mais vantajoso: Álcool x Gasolina\n");
        
        double alcool = 3.50;  // Preço do litro do álcool
        double gasolina = 5.80; // Preço do litro da gasolina
        
        System.out.println("Preço do Álcool: R$ " + alcool);
        System.out.println("Preço da Gasolina: R$ " + gasolina);
        
        if (alcool < 0.7 * gasolina) {
            System.out.println("Resultado: O Álcool é mais vantajoso!");
        } else {
            System.out.println("Resultado: A Gasolina é mais vantajosa!");
        }

        /*
         * ATIVIDADE 3: Cálculo e Classificação de IMC
         * Fórmula: IMC = Peso / (Altura * Altura)
         */
        System.out.println("\n----------------------------------------");
        System.out.println("Atividade 3");
        System.out.println("Calcular valor IMC\n");
        
        double peso = 75.0;
        double altura = 1.75;
        String classificacao;
        
        double imc = peso / (altura * altura);

        if (imc < 18.5) {
            classificacao = "Abaixo do peso";
        } else if (imc <= 24.9) {
            classificacao = "Peso ideal";
        } else if (imc <= 29.9) {
            classificacao = "Levemente acima do peso";
        } else if (imc <= 34.9) {
            classificacao = "Obesidade grau I";
        } else if (imc <= 39.9) {
            classificacao = "Obesidade grau II (severa)";
        } else {
            classificacao = "Obesidade grau III (mórbida)";
        }

        System.out.println("Peso: " + peso + " kg");
        System.out.println("Altura: " + altura + " m");
        System.out.printf("IMC: %.2f%n", imc);
        System.out.println("Classificação: " + classificacao);
    }
}
```

---

## Desmontando o Código

### A. Desmontando a Tabuada com Laços Encadeados (`for` dentro de `for`)
```java
for (int tab = 0; tab <= 10; tab++) {
    for (int valor = 0; valor <= 10; valor++) {
        System.out.println(tab + " x " + valor + " = " + (tab * valor));
    }
}
```
* **Primeira linha (`for` externo):** Cria a variável `tab` começando em 0. Esse laço controla qual tabuada estamos calculando no momento (Tabuada do 0, do 1, do 2...).
* **Segunda linha (`for` interno):** Cria a variável `valor` começando em 0. Para CADA rodada do laço externo, o laço interno executa todas as suas 11 repetições (de 0 até 10).
* **Terceira linha (`println`):** Imprime a multiplicação do número da tabuada atual pelo valor do multiplicador.
* **Fluxo:** `tab=0` roda `valor` de 0 a 10 ➔ Termina o interno ➔ `tab` vira 1 ➔ `valor` roda de 0 a 10 novamente... e assim sucessivamente até `tab=10`.

### B. Desmontando a Saída Formatada (`System.out.printf`)
```java
System.out.printf("Temperatura em Celsius: %.2f%n", c);
```
* **`System.out.printf`:** O `f` vem de *formatted* (formatado). Permite estruturar textos com marcadores de posição para variáveis.
* **`%.2f`:** É um especificador de formato:
  * `%`: Indica onde a variável será inserida.
  * `.2`: Determina o número exato de casas decimais após a vírgula (arredondando se necessário).
  * `f`: Significa que o dado recebido é um número de ponto flutuante (`float` ou `double`).
* **`%n`:** Especificador universal para quebra de linha (equivalente ao `\n`, mas garantido em qualquer SO).
* **`, c`:** Passa a variável `c` cujo valor preencherá o marcador `%.2f`.

---

## Passo a Passo: Como Estruturar uma Cadeia de Decisão Encadeada (`if` / `else if` / `else`)

Ao resolver o problema do cálculo do IMC, segui estes passos de raciocínio lógico:
1. **Entrada de Dados e Cálculo Base:**
   * Armazenar peso e altura em variáveis do tipo `double`.
   * Calcular o IMC primeiro: $\text{IMC} = \frac{\text{peso}}{\text{altura}^2}$.
2. **Organização da Lógica por Faixas Crescentes:**
   * Começar do menor valor limite de corte (`< 18.5`).
   * Como o `else if` só é avaliado se a condição anterior for falsa, não preciso testar se `imc >= 18.5 && imc <= 24.9`. Basta colocar `else if (imc <= 24.9)`!
   * **Motivo:** Se o fluxo chegou no primeiro `else if`, é garantido que o IMC já é maior ou igual a 18.5. Isso simplifica o código e reduz erros.
3. **Fechamento Genérico com `else`:**
   * O último caso (caso o IMC seja maior que 39.9) não precisa de um teste `else if (imc > 39.9)`. Usamos apenas o `else`, pois se o valor não caiu em nenhuma faixa anterior, ele só pode ser Obesidade III.

---

## Tabelas Comparativas

### Comparativo das Estruturas de Repetição em Java
| Estrutura | Momento do Teste Condicional | Mínimo de Execuções | Quando Utilizar? |
| :--- | :--- | :--- | :--- |
| **`for`** | No início (antes de entrar no bloco) | 0 vezes | Quando você sabe exatamente o número de repetições prévio (ex: de 1 a 10). |
| **`while`** | No início (antes de entrar no bloco) | 0 vezes | Quando você não sabe quantas vezes o bloco rodará e depende de uma condição. |
| **`do-while`** | No final (após executar o bloco) | 1 vez | Quando o código precisa ser executado obrigatoriamente ao menos uma vez antes da checagem. |

### `if-else` vs. `switch-case`
| Recurso | `if-else` | `switch-case` |
| :--- | :--- | :--- |
| **Tipo de Avaliação** | Aceita intervalos, expressões complexas e operadores lógicos (`>`, `<`, `&&`, `||`). | Apenas igualdade exata de valores fixos (`==`). |
| **Tipos Suportados** | Todos os tipos (booleanos, números, textos, objetos). | Inteiros (`byte`, `short`, `int`), `char`, `String` e Enums. |
| **Readabilidade** | Pode ficar poluído se houver muitos `else if` aninhados. | Extremamente limpo e organizado para menus de opções. |

---

## Erros Comuns e Cuidados

### 1. Esquecer o `break` no `switch-case` (Efeito Fall-Through)
Se esquecer a palavra `break` ao final de um `case`, o Java continuará executando todos os cases seguintes de forma ininterrupta até encontrar um `break` ou o fim do bloco!

```java
// ❌ INCORRETO (Efeito Colateral):
switch (opcao) {
    case 1:
        System.out.println("Clientes"); // Esqueceu o break!
    case 2:
        System.out.println("Usuários"); // Essa linha TAMBÉM será executada se opcao == 1
        break;
}

// ✅ CORRETO:
switch (opcao) {
    case 1:
        System.out.println("Clientes");
        break; // Interrompe o switch imediatamente
    case 2:
        System.out.println("Usuários");
        break;
}
```

### 2. Comparar Strings com o Operador `==` em vez de `.equals()`
Em Java, usar `==` para comparar textos (`String`) compara a referência de memória dos objetos, e não o conteúdo do texto em si. Isso pode gerar erros difíceis de encontrar.

```java
String sinal = "verde";

// ❌ NÃO RECOMENDADO (Pode falhar dependendo de como a String foi criada na memória):
while (sinal == "verde") { ... }

// ✅ CORRETO E SEGURO (Compara o CONTEÚDO do texto):
while (sinal.equals("verde")) { ... }
```

### 3. Escrever Laços Infinitos no `while`
Esquecer de atualizar/incrementar a variável de controle dentro do corpo do `while` fará com que o teste condicional seja sempre verdadeiro, travando a aplicação ou consumindo 100% da CPU.

```java
int cont = 1;

// ❌ INCORRETO (Loop Infinito):
while (cont <= 10) {
    System.out.println(cont); // A variável 'cont' nunca muda, o loop rodará para sempre!
}

// ✅ CORRETO:
while (cont <= 10) {
    System.out.println(cont);
    cont++; // Garante que em algum momento cont será 11 e o loop encerrará
}
```

---

## Conteúdo Complementar e Aprofundamento

### Aprofundando a Formatação com `System.out.printf()`
O uso do `printf` é essencial quando precisamos exibir valores financeiros ou medições científicas sem dízimas infinitas (como `21.11111111111111` no cálculo de Celsius).

**Principais Especificadores de Formato em Java:**
* `%s`: Substitui por textos (`String`).
* `%d`: Substitui por números inteiros (`byte`, `short`, `int`, `long`).
* `%f`: Substitui por números decimais (`float`, `double`).
* `%.2f`: Substitui por número decimal formatado com 2 casas após a vírgula.
* `%.1f`: Substitui por número decimal formatado com 1 casa após a vírgula.
* `%n`: Insere uma quebra de linha independente do sistema operacional (`Windows`/`Linux`/`Mac`).

```java
// Exemplo prático combinado:
String produto = "Caneta";
int quantidade = 5;
double preco = 2.508;

System.out.printf("Item: %s | Qtd: %d | Preço Un: R$ %.2f%n", produto, quantidade, preco);
// Saída no console: Item: Caneta | Qtd: 5 | Preço Un: R$ 2,51
```

---

## Resumo Relâmpago
* Estruturas de controle alteram o fluxo sequencial básico de execução de um programa.
* A condicional `if` testa uma expressão booleana e executa um bloco se o resultado for verdadeiro.
* O `else if` permite testar múltiplas condições em sequência e o `else` captura todos os casos restantes.
* O `switch-case` é ideal para testar valores exatos de uma variável e exige o `break` em cada caso.
* O laço `for` é recomendado para repetições com número de iterações previamente definido.
* O laço `while` testa a condição no início e pode rodar 0 ou mais vezes.
* O laço `do-while` executa o bloco obrigatoriamente 1 vez antes de testar a condição no final.
* Sempre use `.equals()` em vez de `==` para comparar o conteúdo de variáveis do tipo `String`.
* Um laço `while` exige a atualização interna da variável de controle para evitar loops infinitos.
* O método `System.out.printf()` com o marcador `%.2f` arredonda e limita números decimais no console.

---

## Guia Rápido de Memorização

### Estruturas Condicionais
```java
// Se / Senão se / Senão
if (condicao1) {
    ...
} else if (condicao2) {
    ...
} else {
    ...
}

// Escolha Múltipla
switch (variavel) {
    case valor1:
        ...
        break;
    default:
        ...
        break;
}
```

### Laços de Repetição
```java
// FOR (Início; Fim; Passo)
for (int i = 0; i < 10; i++) {
    ...
}

// WHILE (Checa no Início)
while (condicao) {
    ...
    incremento;
}

// DO-WHILE (Checa no Fim - Roda ao menos 1x)
do {
    ...
    incremento;
} while (condicao);
```

---
---

# Módulo 2: Introdução à Programação Orientada a Objetos (POO): Abstração, Classes e Objetos em Java

## Visão Geral
Nesta aula, iniciei a transição da Programação Estruturada para a Programação Orientada a Objetos (POO).
A POO é um paradigma de programação que revolucionou a forma como criamos softwares, pois nos permite modelar programas de forma muito mais próxima da vida real. Em vez de pensar apenas em funções e sequências de comandos isolados, passamos a estruturar o sistema em objetos que possuem características (dados) e comportamentos (ações).

### Os 4 Pilares da POO
Toda a base da orientação a objetos se sustenta em quatro pilares fundamentais:
1. **Abstração** (Foco da aula de hoje)
2. **Encapsulamento**
3. **Herança**
4. **Polimorfismo**

### Vantagens de utilizar a POO
* **Aproximação do Mundo Real:** Facilita a tradução de problemas do cotidiano para a lógica de código.
* **Reutilização de Código:** Evita a necessidade de reescrever a mesma lógica várias vezes.
* **Organização e Modularidade:** Cada parte do sistema tem uma responsabilidade bem definida, facilitando a manutenção e a detecção de erros.
* **Escalabilidade:** Permite criar projetos grandes e complexos com estrutura limpa e sustentável.

---

## Entendendo o Conceito

### A Abstração e o Conceito de Classe vs. Objeto
A Abstração consiste em isolar do mundo real apenas as características e comportamentos essenciais para o nosso sistema, ignorando detalhes irrelevantes.
Para aplicar a abstração no Java, usamos duas estruturas chave:
* **Classe:** É o modelo (blueprint/planta baixa). Ela não é o objeto em si, mas sim a instrução de como um objeto deve ser criado.
* **Objeto:** É a instância (a concretização) criada a partir do modelo da classe.

```
+-----------------------------------+
|         CLASSE (Modelo)           |  <--- Define os atributos (dados) e métodos (ações)
|        public class Carro         |
+-----------------------------------+
                  |
                  |  Instanciação (operador 'new')
                  v
+-----------------------------------+      +-----------------------------------+
|        OBJETO 1 (Instância)       |      |        OBJETO 2 (Instância)       |
|    ferrari (cor: Roxo, ano: 2026) |      |    fusca (cor: Amarelo, ano: 1967) |
+-----------------------------------+      +-----------------------------------+
```

#### Analogia da Patente do LEGO
Imagine o desenho técnico ou a patente de fabricação de um bloco de LEGO. Essa planta descreve exatamente as dimensões do bloco e como os pinos se encaixam, mas você não pode brincar com a planta em si. A planta é a Classe. Quando a fábrica injeta plástico no molde e produz a peça física amarela ou vermelha, cada pecinha gerada é um Objeto.

---

## Conceitos Fundamentais

* **Atributos (Características / Variáveis):** São as propriedades que definem o estado de um objeto. Dentro da classe, são representados por variáveis. Exemplo na classe Carro: `int ano;`, `String cor;`.
* **Métodos (Comportamentos / Ações):** São as funções associadas à classe que definem o que o objeto pode fazer. Exemplo na classe Carro: `ligar()`, `desligar()`, `acelerar()`.
* **Instanciação (`new`):** É o ato de criar um objeto real na memória RAM a partir da classe modelo. Utilizamos a palavra reservada `new`.

---

## Código / Exemplos Práticos

### Exemplo 1: Criando a Classe Modelo (`Carro.java`)
```java
package aula03poo;

/**
 * Classe modelo que abstrai as características e ações de um carro.
 * 
 * @author Bruss Loza
 */
public class Carro {
    
    // Atributos (Variáveis da classe)
    int ano;
    String cor;

    // Métodos (Ações que o carro pode realizar)
    void ligar() {
        System.out.println("Engine ON..........");
    }

    void desligar() {
        System.out.println("Engine OFF.........");
    }

    void acelerar() {
        System.out.println("Vrummmmm...........");
    }
}
```

### Exemplo 2: Instanciando um Objeto Ferrari (`Ferrari.java`)
```java
package aula03poo;

public class Ferrari {
    public static void main(String[] args) {
        // Instanciação do objeto 'ferrari' baseado na classe Carro
        Carro ferrari = new Carro();

        // Atribuindo valores aos atributos do objeto
        ferrari.ano = 2026;
        ferrari.cor = "Roxo";

        // Exibindo os atributos
        System.out.println("Carro Ferrari");
        System.out.println("Ano: " + ferrari.ano);
        System.out.println("Cor: " + ferrari.cor);

        // Executando os métodos do objeto
        ferrari.ligar();
        ferrari.acelerar();
    }
}
```

### Exemplo 3: Instanciando um Objeto Fusca (`Fusca.java`)
```java
package aula03poo;

public class Fusca {
    public static void main(String[] args) {
        // Instanciação de outro objeto 'fusca' independente a partir da mesma classe Carro
        Carro fusca = new Carro();

        // Atribuindo valores específicos para este objeto
        fusca.ano = 1967;
        fusca.cor = "Amarelo";

        // Exibindo atributos e executando ações
        System.out.println("Carro Fusca");
        System.out.println("Ano: " + fusca.ano);
        System.out.println("Cor: " + fusca.cor);

        fusca.ligar();
        fusca.acelerar();
        fusca.desligar();
    }
}
```

### Exemplo 4: Modelando Elementos do Minecraft (`Minecraft.java` e `Steve.java`)

#### Classe Modelo (`Minecraft.java`):
```java
package aula03poo;

/**
 * Classe modelo que representa um bloco/mecanismo do jogo Minecraft.
 */
public class Minecraft {
    
    // Atributos do elemento
    int resistencia;
    String textura;

    // Ações que podem ser executadas
    void construir() {
        System.out.println("Construindo.......");
    }

    void minerar() {
        System.out.println("Minerando........");
    }

    void craftar() {
        System.out.println("Criando o item...");
    }
}
```

#### Classe Principal de Execução (`Steve.java`):
```java
package aula03poo;

public class Steve {
    public static void main(String[] args) {
        // Instanciando o objeto 'steve' a partir da classe Minecraft
        Minecraft steve = new Minecraft();

        // Definindo as propriedades
        steve.resistencia = 1000000;
        steve.textura = "Cúbica";

        System.out.println("Personagem: Steve");
        System.out.println("Resistência: " + steve.resistencia);
        System.out.println("Textura: " + steve.textura);

        // Chamando as ações
        steve.construir();
        steve.minerar();
        steve.craftar();
    }
}
```

---

## Desmontando o Código

Analisando a linha de criação de um objeto para entender como o Java opera na memória:
```java
Carro ferrari = new Carro();

-----

# Construtores, Herança, Polimorfismo e Modificadores de Acesso em Java

---

## Visão Geral

Nesta aula, avancei significativamente no estudo da **Programação Orientada a Objetos (POO)** em Java.

Explorei recursos essenciais para a construção de sistemas reais e profissionais:

1. **Métodos Construtores:** inicializam objetos com valores padrão ou valores obrigatórios no momento de sua criação (`new`).
2. **Palavra-chave `this`:** diferencia atributos do objeto de parâmetros locais.
3. **Biblioteca `Random`:** utiliza a classe `java.util.Random` para gerar dados aleatórios.
4. **Herança (`extends`):** permite reutilizar atributos e métodos de uma classe mãe (superclasse) em uma classe filha (subclasse).
5. **Polimorfismo (Sobrescrita de Método):** permite redefinir o comportamento de um método herdado em uma subclasse.
6. **Modificadores de Acesso:** `private`, `default`, `protected` e `public` controlam a visibilidade de atributos e métodos.
7. **Projeto "Agência Bancária":** início da criação de uma estrutura organizada em múltiplos pacotes, como `contas` e `seguros`.

---

# Entendendo os Conceitos

## Construtores

O **construtor** é um bloco especial de código executado automaticamente quando um objeto é criado utilizando a palavra-chave `new`.

### Analogia da Certidão de Nascimento

Quando um bebê nasce, ele precisa sair do hospital com um registro inicial, como nome, data e número de registro.

O construtor funciona de maneira semelhante: ele permite definir o estado inicial do objeto no momento em que ele é criado.

---

## Herança (`extends`)

A herança permite criar novas classes baseadas em classes existentes, aproveitando atributos e métodos que já foram desenvolvidos.

### Analogia da Genética

Um filho pode herdar características dos pais, como cor dos olhos e altura, mas também pode desenvolver características próprias.

Na POO, uma classe filha pode:

- Herdar atributos.
- Herdar métodos.
- Adicionar novos atributos.
- Adicionar novos métodos.
- Sobrescrever métodos herdados.

Exemplo:

    public class Aviao extends Carro

Nesse caso, `Aviao` é a subclasse e `Carro` é a superclasse.

---

## Polimorfismo (Sobrescrita / Overriding)

A palavra **polimorfismo** significa "muitas formas".

Na prática, permite que um método herdado tenha um comportamento diferente na classe filha.

### Analogia do Acelerar

Tanto um carro quanto um avião podem executar a ação de **acelerar**.

No carro:

    Vrummmmm...........

No avião:

    _______-------

O método possui o mesmo nome, mas apresenta comportamentos diferentes.

---

## Modificadores de Acesso

Os modificadores de acesso controlam a visibilidade dos membros de uma classe, como atributos e métodos.

### Analogia da Casa e do Condomínio

- `private` → objetos pessoais dentro do seu quarto.
- `default` → área comum do apartamento.
- `protected` → área acessível para membros do mesmo pacote e subclasses.
- `public` → área pública que qualquer pessoa pode acessar.

---

# Conceitos Fundamentais

## Construtores em Java

Os construtores possuem algumas características importantes:

- Possuem obrigatoriamente o mesmo nome da classe.
- Não possuem tipo de retorno.
- Não utilizam `void`.
- Podem receber parâmetros.
- Podem ser sobrecarregados.

### Exemplo

    public Carro() {
        System.out.println("Carro criado!");
    }

Outro construtor da mesma classe pode receber parâmetros:

    public Carro(int ano, String cor) {
        this.ano = ano;
        this.cor = cor;
    }

Isso é chamado de **sobrecarga de construtores**.

---

# A Palavra-chave `this`

A palavra-chave `this` representa o **objeto atual**.

Ela é muito utilizada quando o parâmetro do construtor possui o mesmo nome do atributo.

Exemplo:

    this.ano = ano;

Nesse caso:

- `this.ano` → atributo do objeto.
- `ano` → parâmetro recebido pelo construtor.

Outro exemplo:

    this.cor = cor;

Nesse caso:

- `this.cor` → atributo da classe.
- `cor` → valor recebido pelo parâmetro.

---

# A Classe `java.util.Random`

A classe `Random` faz parte da biblioteca padrão do Java e pode ser utilizada para gerar números aleatórios.

Para utilizá-la:

    import java.util.Random;

Depois podemos criar um objeto:

    Random gerador = new Random();

E gerar um número aleatório:

    int numero = gerador.nextInt(1000);

O método:

    nextInt(1000)

gera um número inteiro entre:

`0` e `999`.

---

# A Palavra-chave `extends`

A palavra-chave `extends` estabelece uma relação de herança entre duas classes.

Exemplo:

    public class Aviao extends Carro

Nesse exemplo:

- `Aviao` → subclasse.
- `Carro` → superclasse.
- `extends` → estabelece a herança.

A subclasse pode utilizar membros herdados que estejam acessíveis de acordo com os modificadores de acesso.

---

# Polimorfismo por Sobrescrita

A sobrescrita acontece quando uma classe filha redefine um método herdado da classe mãe.

Exemplo:

    @Override
    void acelerar() {
        System.out.println("_______-------");
    }

A anotação `@Override` indica ao compilador que o método está sobrescrevendo um método existente na superclasse.

---

# Código / Exemplos Práticos

## Exemplo 1: Classe Modelo com Construtores e Random

### `Carro.java`

    package aula04;

    import java.util.Random;

    /**
     * Classe modelo Carro demonstrando o uso de construtores
     * e da classe Random.
     */
    public class Carro {

        // Atributos
        int ano;
        String cor;

        /**
         * Construtor padrão.
         * Executado quando fazemos: new Carro();
         */
        public Carro() {

            Random gerador = new Random();

            int chassi = gerador.nextInt(1000);

            System.out.println("Chassi: " + chassi);
        }

        /**
         * Construtor sobrecarregado com parâmetros.
         */
        public Carro(int ano, String cor) {

            this.ano = ano;
            this.cor = cor;

            Random gerador = new Random();

            int chassi = gerador.nextInt(1000);

            System.out.println("Chassi: " + chassi);
        }

        // Métodos de comportamento

        void ligar() {
            System.out.println("Engine ON..........");
        }

        void desligar() {
            System.out.println("Engine OFF.........");
        }

        void acelerar() {
            System.out.println("Vrummmmm...........");
        }
    }

---

# Exemplo 2: Instanciando com Construtor Parametrizado

### `Brasilia.java`

    package aula04;

    public class Brasilia {

        public static void main(String[] args) {

            // Criação do objeto utilizando o construtor com parâmetros
            Carro brasilia = new Carro(1988, "Roxo");

            System.out.println("Carro Brasília");
            System.out.println("Ano: " + brasilia.ano);
            System.out.println("Cor: " + brasilia.cor);

            // Executando os métodos
            brasilia.ligar();
            brasilia.acelerar();
            brasilia.desligar();
        }
    }

---

# Exemplo 3: Herança e Polimorfismo

### `Aviao.java`

    package aula04;

    /**
     * Classe Aviao que herda características de Carro.
     */
    public class Aviao extends Carro {

        // Atributo específico de Aviao
        double envergadura;

        // Método específico de Aviao
        void aterrizar() {
            System.out.println("------_____");
        }

        /**
         * Polimorfismo por sobrescrita.
         *
         * O método acelerar() foi herdado de Carro,
         * mas recebeu um comportamento específico para Aviao.
         */
        @Override
        void acelerar() {
            System.out.println("_______-------");
        }
    }

---

# Exemplo 4: Testando a Subclasse e o Polimorfismo

### `Embraer.java`

    package aula04;

    public class Embraer {

        public static void main(String[] args) {

            // Instanciação da subclasse Aviao
            Aviao embraer = new Aviao();

            // Atributos herdados da classe Carro
            embraer.ano = 2000;
            embraer.cor = "Amarelo";

            // Atributo próprio da classe Aviao
            embraer.envergadura = 11;

            System.out.println("Avião Embraer");
            System.out.println("Ano: " + embraer.ano);
            System.out.println("Cor: " + embraer.cor);
            System.out.println("Envergadura: " + embraer.envergadura + "m");

            // Métodos herdados
            embraer.ligar();

            // Método sobrescrito
            embraer.acelerar();

            // Método próprio de Aviao
            embraer.aterrizar();

            // Método herdado
            embraer.desligar();
        }
    }

---

# Desmontando o Código

## A. Construtor Parametrizado e `this`

    public Carro(int ano, String cor) {
        this.ano = ano;
        this.cor = cor;
    }

### 1. `public Carro`

É um construtor público.

O nome `Carro` é exatamente igual ao nome da classe.

### 2. `(int ano, String cor)`

São os parâmetros recebidos pelo construtor.

Eles permitem criar um objeto já com valores definidos.

Exemplo:

    new Carro(1988, "Roxo");

### 3. `this.ano = ano`

- `this.ano` → atributo pertencente ao objeto.
- `ano` → parâmetro recebido pelo construtor.

### 4. `this.cor = cor`

- `this.cor` → atributo do objeto.
- `cor` → parâmetro recebido.

---

# Desmontando a Declaração de Herança

    public class Aviao extends Carro {
        ...
    }

### 1. `public class Aviao`

Declara a classe chamada `Aviao`.

### 2. `extends`

Estabelece uma relação de herança.

### 3. `Carro`

É a superclasse da classe `Aviao`.

A classe `Aviao` poderá utilizar membros herdados que estejam acessíveis.

---

# Passo a Passo

## Passo 1: Organizando Imports Automaticamente no Eclipse

Quando utilizamos `Random` pela primeira vez, precisamos importar a classe:

    import java.util.Random;

No Eclipse, podemos utilizar o atalho:

**`Ctrl + Shift + O`**

Esse comando organiza os imports do arquivo e adiciona as bibliotecas necessárias quando possível.

### Exemplo

Se digitarmos:

    Random gerador = new Random();

O Eclipse poderá adicionar automaticamente:

    import java.util.Random;

---

# Passo 2: Criando o Projeto "Agência Bancária"

Para praticar encapsulamento e modificadores de acesso, podemos criar um novo projeto no Eclipse.

### Procedimento

1. Acesse `File`.
2. Clique em `New`.
3. Selecione `Java Project`.
4. Nomeie o projeto como `AgenciaBancaria`.
5. Desmarque a opção `Create module-info.java`.
6. Clique em `Finish`.
7. Clique com o botão direito em `src`.
8. Selecione `New` → `Package`.
9. Crie o pacote `contas`.
10. Crie outro pacote chamado `seguros`.

### Estrutura

    AgenciaBancaria
    |
    └── src
        |
        ├── contas
        |
        └── seguros

---

# Modificadores de Acesso

Os quatro principais modificadores de acesso são:

- `private`
- `default`
- `protected`
- `public`

---

## Matriz de Visibilidade

| Modificador | Própria Classe | Mesmo Pacote | Subclasses em Outros Pacotes | Qualquer Classe |
|---|---|---|---|---|
| `private` | Sim | Não | Não | Não |
| `default` | Sim | Sim | Não | Não |
| `protected` | Sim | Sim | Sim | Não |
| `public` | Sim | Sim | Sim | Sim |

---

# `private`

O membro pode ser acessado somente dentro da própria classe.

Exemplo:

    private double salario;

Outra classe não poderá acessar diretamente esse atributo.

---

# `default`

Quando nenhum modificador é declarado, temos o acesso padrão, também chamado de **package-private**.

Exemplo:

    int idade;

O membro pode ser acessado por classes que estejam no mesmo pacote.

---

# `protected`

Permite acesso:

- Dentro da própria classe.
- Dentro do mesmo pacote.
- Por subclasses, inclusive em outros pacotes, respeitando as regras de acesso de Java.

Exemplo:

    protected String nome;

---

# `public`

É o modificador mais aberto.

Exemplo:

    public String nome;

O membro pode ser acessado por classes de outros pacotes, desde que a classe também seja acessível.

---

# Erros Comuns e Cuidados

## 1. Colocar Tipo de Retorno em um Construtor

Um construtor **não possui tipo de retorno**.

### Incorreto

    public void Carro() {
        System.out.println("Criando carro...");
    }

Nesse caso, `Carro()` não é um construtor.

Ele será interpretado como um método chamado `Carro`.

### Correto

    public Carro() {
        System.out.println("Criando carro...");
    }

---

# 2. Esquecer a Anotação `@Override`

A anotação `@Override` ajuda o compilador a verificar se realmente estamos sobrescrevendo um método da superclasse.

### Sem `@Override`

    void acelera() {
        ...
    }

Se o método correto da classe mãe for:

    void acelerar() {
        ...
    }

O Java entenderá que `acelera()` é um método diferente.

### Com `@Override`

    @Override
    void acelerar() {
        ...
    }

Se o nome ou assinatura estiver incorreto, o compilador poderá informar o problema.

---

# Herança Simples em Java

Java não permite herança múltipla de classes.

Uma classe pode ter apenas uma superclasse direta.

### Incorreto

    public class Aviao extends Carro, VeiculoAereo {
        ...
    }

Isso não é permitido.

### Correto

Podemos criar uma cadeia de herança:

    public class Veiculo {
        ...
    }

    public class Carro extends Veiculo {
        ...
    }

    public class Aviao extends Carro {
        ...
    }

Nesse exemplo:

`Veiculo` → superclasse de `Carro`

`Carro` → superclasse de `Aviao`

`Aviao` → subclasse de `Carro`

---

# Por que Java não possui Herança Múltipla de Classes?

Uma das razões está relacionada ao chamado **Problema do Diamante**.

Imagine uma classe que herda de duas classes diferentes e ambas possuem um método com o mesmo nome.

O compilador poderia ter dificuldade para determinar qual implementação deveria ser utilizada.

Para trabalhar com múltiplos comportamentos, Java utiliza **interfaces**, que são estudadas posteriormente.

---

# Resumo Relâmpago

1. **Construtores** são responsáveis por inicializar objetos no momento em que são criados com `new`.
2. Um construtor possui o mesmo nome da classe.
3. Construtores não possuem tipo de retorno.
4. É possível criar vários construtores na mesma classe utilizando sobrecarga.
5. A palavra-chave `this` representa o objeto atual.
6. `Random` permite gerar números aleatórios.
7. `extends` estabelece uma relação de herança.
8. A subclasse pode reutilizar membros acessíveis da superclasse.
9. **Polimorfismo** permite que um método herdado tenha um comportamento específico na subclasse.
10. `@Override` indica que um método está sendo sobrescrito.
11. Java possui herança simples entre classes.
12. Os modificadores de acesso são `private`, `default`, `protected` e `public`.
13. `Ctrl + Shift + O` organiza os imports no Eclipse.

---

# Guia Rápido de Memorização

## Atalhos do Eclipse

### `Ctrl + Shift + O`

Organiza os imports do arquivo.

### `Ctrl + F11`

Executa a aplicação Java.

---

# Sintaxe de Herança e Sobrescrita

### Classe Mãe

    public class Veiculo {

        void mover() {
            System.out.println("Veículo se movendo.");
        }
    }

### Classe Filha

    public class Carro extends Veiculo {

        @Override
        void mover() {
            System.out.println("Carro se movendo.");
        }
    }

---

# Regra dos Modificadores de Acesso

### `private`

Somente a própria classe pode acessar diretamente.

### `default`

Classes do mesmo pacote podem acessar.

### `protected`

A própria classe, classes do mesmo pacote e subclasses podem acessar conforme as regras de Java.

### `public`

Pode ser acessado por classes que tenham acesso à classe e ao membro.

---

# Mapa Mental

## POO em Java

### Construtores

→ Inicializam objetos

→ Mesmo nome da classe

→ Sem tipo de retorno

→ Podem ser sobrecarregados

### `this`

→ Representa o objeto atual

→ Diferencia atributo e parâmetro

### `Random`

→ Gera números aleatórios

→ `nextInt(1000)`

→ Valores de `0` até `999`

### Herança

→ `extends`

→ Superclasse

→ Subclasse

→ Reutilização de código

### Polimorfismo

→ Sobrescrita

→ `@Override`

→ Mesmo método

→ Comportamento diferente

### Modificadores

→ `private`

→ `default`

→ `protected`

→ `public`

---

# Conclusão

Nesta aula foram estudados conceitos fundamentais da Programação Orientada a Objetos em Java.

Os principais conceitos são:

**Construtores** → inicializam objetos.

**`this`** → representa o objeto atual.

**`Random`** → gera valores aleatórios.

**`extends`** → permite herança.

**`@Override`** → indica sobrescrita de métodos.

**Polimorfismo** → permite diferentes comportamentos para métodos herdados.

**Modificadores de acesso** → controlam a visibilidade dos membros.

Esses conceitos são fundamentais para avançar no desenvolvimento de sistemas Java maiores e mais organizados.