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

----

# Encapsulamento, Métodos Avançados e Modificadores de Acesso na Prática (Projeto Agência Bancária)

## Visão Geral
Nesta aula, dei um grande passo no desenvolvimento orientado a objetos aplicando conceitos em um projeto prático do mundo real: o sistema de uma Agência Bancária.

O projeto foi dividido em dois pacotes (`contas` e `seguros`) para testar, na prática, como o Java se comporta quando tentamos acessar atributos e métodos entre pacotes diferentes.

### Principais aprendizados da aula:
1. **Comprovação Prática dos Modificadores de Acesso:** Testei o comportamento de `public`, `private`, `protected` e do nível *default* (sem modificador) entre diferentes pacotes e relações de herança.
2. **Criação e Anatomia de Métodos:** Aprendi a criar métodos operacionais para saque, depósito, transferência de valores entre objetos e relatórios com retorno de dados.
3. **Passagem de Objetos como Parâmetros:** Entendi como um objeto pode receber outro objeto como parâmetro (ex: a conta de origem transferindo dinheiro diretamente para a conta de destino).
4. **Encapsulamento Completo:** Apliquei o quarto pilar da POO para fechar totalmente os atributos da classe com `private` e liberar o acesso seguro através dos métodos Getters e Setters.

---

## Entendendo o Conceito

### O Pilar do Encapsulamento
Encapsular significa proteger os dados internos de um objeto contra acessos não autorizados ou alterações indevidas feitas por outras partes do sistema.

> **Analogia do Cofre Eletrônico:**  
> Imagine um cofre de banco. O dinheiro (saldo) fica trancado dentro dele (`private`). Você não pode simplesmente enfiar a mão dentro do cofre para pegar o dinheiro ou colocar notas falsas. Para interagir com o cofre, você precisa usar o painel eletrônico (`getSaldo()`, `depositar()`, `sacar()`). O painel valida a operação antes de mexer no dinheiro que está lá dentro.

```
+-------------------------------------------------------------+
|                      CLASSE CONTA                           |
|                                                             |
|   [ ATRIBUTOS PRIVADOS ]                                    |
|   - clientes: String   <--- (Protegidos/Inacessíveis)       |
|   - saldo: double      <--- (Trancados contra uso direto)   |
|                                                             |
|   [ MÉTODOS PÚBLICOS - PAINEL DE ACESSO ]                  |
|   + getClientes() / setClientes()                           |
|   + getSaldo()    / setSaldo()                              |
|   + sacar()       / depositar()                             |
|   + transferir()                                            |
+-------------------------------------------------------------+
```

### Interação Entre Objetos (Transferência)
Na POO, métodos podem receber variáveis primitivas (como `double valor`) e também objetos inteiros (como `Conta destino`). Isso permite que dois objetos do sistema conversem diretamente entre si.

> **Analogia do Pix:**  
> Quando você faz um Pix, a sua conta (`this`) executa a ação de sacar o valor e, em seguida, chama a conta do seu amigo (`destino`) para depositar aquele mesmo valor.

### A Jornada dos Modificadores de Acesso Entre Pacotes
Durante os testes da aula, observei o comportamento dos modificadores ao tentar acessar a classe `Conta` (do pacote `contas`) a partir da classe `SeguroPessoaFisica` (do pacote `seguros`):
1. **Default (Sem modificador):** Funciona apenas dentro do mesmo pacote (`contas`). A classe no pacote `seguros` gera erro de compilação.
2. **`public`:** Libera o acesso para qualquer pacote, mas deixa a classe vulnerável a alterações diretas sem validação.
3. **`private`:** Bloqueia o acesso direto para TODAS as outras classes, inclusive do mesmo pacote. Apenas a própria classe `Conta` enxerga.
4. **`protected`:** Libera o acesso para classes do mesmo pacote e para herdeiros (`extends`) localizados em outros pacotes.

---

## Conceitos Fundamentais

### Métodos Getters e Setters
São métodos públicos criados para permitir a leitura e a escrita controlada de atributos privados:
- **Getter (`get...`):** Método de leitura. Retorna o valor atual do atributo.
- **Setter (`set...`):** Método de modificação. Recebe um parâmetro e atualiza o valor do atributo (usando o `this`).

### Métodos sem Retorno (`void`) vs. Métodos com Retorno
- **`void`:** Significa "vazio". O método executa uma instrução (ex: imprimir no console ou alterar uma variável) e não devolve nenhum valor para quem o chamou.
- **Com Retorno (ex: `double`, `String`, `int`):** O método faz um cálculo ou processamento e obrigatoriamente devolve um resultado através da instrução `return`.

---

## Código / Exemplos Práticos

Abaixo está o código completo, estruturado e corrigido do sistema bancário após a aplicação do Encapsulamento e dos novos métodos.

### Arquivo 1: `Conta.java` (Pacote `contas`)

```java
package contas;

/**
 * Classe modelo que representa uma Conta Bancária totalmente encapsulada.
 * 
 * @author Bruss Loza
 */
public class Conta {

    // Atributos Privados (Encapsulamento)
    private String clientes;
    private double saldo;

    // Construtor
    public Conta() {
        System.out.println("Agência 0123");
    }

    // --- GETTERS E SETTERS ---
    public String getClientes() {
        return clientes;
    }

    public void setClientes(String clientes) {
        this.clientes = clientes;
    }

    public double getSaldo() {
        return saldo;
    }

    public void setSaldo(double saldo) {
        this.saldo = saldo;
    }

    // --- MÉTODOS OPERACIONAIS ---

    /**
     * Exibe o saldo formatado do cliente.
     */
    protected void exibirSaldo() {
        System.out.println("Saldo: R$ " + saldo);
    }

    /**
     * Realiza o débito de um valor no saldo da conta.
     */
    void sacar(double valor) {
        saldo -= valor;
        System.out.println("Débito: R$ " + valor);
    }

    /**
     * Realiza o crédito de um valor no saldo da conta.
     */
    void depositar(double valor) {
        saldo += valor;
        System.out.println("Crédito: R$ " + valor);
    }

    /**
     * Transfere um valor desta conta (this) para uma conta de destino.
     * 
     * @param destino Objeto da conta que receberá o valor
     * @param valor Valor a ser transferido
     */
    void transferir(Conta destino, double valor) {
        this.sacar(valor);         // Tira dinheiro da conta atual
        destino.depositar(valor);  // Coloca dinheiro na conta de destino
        System.out.println("Transferência: R$ " + valor);
    }

    /**
     * Método com retorno que calcula a soma do saldo de duas contas.
     * 
     * @return Soma total dos saldos
     */
    double soma(double cc1, double cc2) {
        double total = cc1 + cc2;
        return total; // Retorna o valor processado
    }
}
```

### Arquivo 2: `PessoaFisica.java` (Pacote `contas`)

```java
package contas;

/**
 * Classe de execução para testar as operações da Conta no mesmo pacote.
 */
public class PessoaFisica {
    public static void main(String[] args) {
        
        // --- CLIENTE 1 ---
        Conta cc1 = new Conta();
        cc1.setClientes("Bruss Loza");
        cc1.setSaldo(100000);
        
        System.out.println("Cliente: " + cc1.getClientes());
        cc1.exibirSaldo();
        
        // Operação de Saque
        cc1.sacar(1000);
        cc1.exibirSaldo();

        System.out.println("\n---------------------------------");

        // --- CLIENTE 2 ---
        Conta cc2 = new Conta();
        cc2.setClientes("Sirlene Sanches");
        cc2.setSaldo(2500);
        
        System.out.println("Cliente: " + cc2.getClientes());
        cc2.exibirSaldo();
        
        // Operação de Depósito
        cc2.depositar(300);
        cc2.exibirSaldo();

        System.out.println("\n------------------------");
        System.out.println("Transferência");
        System.out.println("Cliente origem: " + cc2.getClientes());
        System.out.println("Favorecido: " + cc1.getClientes());
        
        // cc2 transfere R$ 500 para cc1
        cc2.transferir(cc1, 500);

        System.out.println("");
        System.out.println("Cliente: " + cc2.getClientes());
        cc2.exibirSaldo();
        System.out.println("Cliente: " + cc1.getClientes());
        cc1.exibirSaldo();

        System.out.println("------------------------");
        System.out.println("Relatório gerencial");
        
        // Uso de método com retorno
        Conta gerente = new Conta();
        double relatorio = gerente.soma(cc1.getSaldo(), cc2.getSaldo());
        System.out.println("Saldo total nas contas: R$ " + relatorio);
    }
}
```

### Arquivo 3: `SeguroPessoaFisica.java` (Pacote `seguros`)

```java
package seguros;

import contas.Conta;

/**
 * Classe em outro pacote que herda (extends) de Conta para testar acessos.
 */
public class SeguroPessoaFisica extends Conta {
    public static void main(String[] args) {
        
        // Instanciação utilizando a própria subclasse para herdar os recursos
        SeguroPessoaFisica cc3 = new SeguroPessoaFisica();
        
        // Acesso via métodos Setters encapsulados
        cc3.setClientes("José de Assis");
        cc3.setSaldo(2000);
        
        System.out.println("Cliente: " + cc3.getClientes());
        cc3.exibirSaldo(); // Funciona por causa do 'protected' com herança!
    }
}
```

---

## Desmontando o Código

### Desmontando o Método de Transferência (`transferir`)

```java
void transferir(Conta destino, double valor) {
    this.sacar(valor);
    destino.depositar(valor);
    System.out.println("Transferência: R$ " + valor);
}
```

1. **`Conta destino`:** O primeiro parâmetro do método é uma referência a outro objeto da classe `Conta`.
2. **`this.sacar(valor);`:** A palavra `this` garante que o método `sacar()` será executado na conta de origem (a conta que chamou o método, ex: `cc2`).
3. **`destino.depositar(valor);`:** Chama o método `depositar()` diretamente no objeto recebido pelo parâmetro (`cc1`).
4. **Resultado:** O saldo de quem envia diminui e o saldo de quem recebe aumenta na mesma operação!

### Desmontando um Método com Retorno (`soma`)

```java
double soma(double cc1, double cc2) {
    double total = cc1 + cc2;
    return total;
}
```

1. **`double` (Tipo de Retorno):** Declara que este método promete entregar um número decimal no final de sua execução.
2. **`double total = cc1 + cc2;`:** Soma as variáveis passadas via parâmetro e guarda na variável local `total`.
3. **`return total;`:** Envia o valor contido em `total` de volta para a linha onde o método foi chamado.
4. **Na chamada:** `double relatorio = gerente.soma(...)` captura esse retorno e armazena na variável `relatorio`.

### Desmontando Getters e Setters

```java
public double getSaldo() {
    return saldo;
}

public void setSaldo(double saldo) {
    this.saldo = saldo;
}
```

- **`getSaldo()`:** Não recebe parâmetros, tem tipo de retorno `double` e entrega o valor do atributo privado `saldo`.
- **`setSaldo(double saldo)`:** Tem tipo `void` (não retorna nada), recebe o novo valor por parâmetro e atribui ao atributo interno `this.saldo = saldo`.

---

## Passo a Passo

### Refatorando uma Classe para o Padrão Encapsulado
Quando precisamos transformar um código antigo em um código profissional e seguro com encapsulamento, seguimos estes passos:

1. **Passo 1: Alterar Modificadores para `private`:**
   - Mude a declaração dos atributos da classe de `String clientes;` para `private String clientes;`.
2. **Passo 2: Gerar os Métodos Getters e Setters:**
   - Crie os métodos `getAtributo()` e `setAtributo(tipo valor)` para cada variável privada.
   - *(Dica no Eclipse: Clicar com botão direito no código ➔ Source ➔ Generate Getters and Setters...)*.
3. **Passo 3: Atualizar a Atribuição de Valores (Escrita):**
   - Onde tínhamos `cc1.clientes = "Bruss";`, alteramos para `cc1.setClientes("Bruss");`.
4. **Passo 4: Atualizar a Leitura de Valores (Exibição):**
   - Onde tínhamos `System.out.println(cc1.clientes);`, alteramos para `System.out.println(cc1.getClientes());`.

---

## Tabelas Comparativas

### Resumo dos Modificadores de Acesso Testados no Projeto

| Modificador | Na Própria Classe (`Conta`) | No Mesmo Pacote (`PessoaFisica`) | Em Outro Pacote via Herança (`SeguroPessoaFisica`) | Em Outro Pacote Sem Herança |
| :--- | :---: | :---: | :---: | :---: |
| **`public`** | Acessa | Acessa | Acessa | Acessa |
| **`protected`** | Acessa | Acessa | Acessa | ❌ Bloqueia |
| **`default`** (sem nome) | Acessa | Acessa | ❌ Bloqueia | ❌ Bloqueia |
| **`private`** | Acessa | ❌ Bloqueia | ❌ Bloqueia | ❌ Bloqueia |

### Métodos `void` vs. Métodos com Retorno

| Característica | Métodos `void` | Métodos com Retorno (`double`, `String`, etc.) |
| :--- | :--- | :--- |
| **Objetivo** | Executar uma ação ou comando sem devolver dados. | Processar uma informação e devolver o resultado. |
| **Uso do `return`** | Não utiliza (ou usa apenas `return;` para sair antecipadamente). | Obrigatório usar `return valor;`. |
| **Exemplo de Chamada** | `cc1.exibirSaldo();` | `double total = gerente.soma(a, b);` |

---

## Erros Comuns e Cuidados

1. **Tentar Acessar Atributos Privados Diretamente:**
   Ao mudar um atributo para `private`, qualquer tentativa de acesso direto por outra classe gerará erro de compilação.
   ```java
   // ❌ INCORRETO (Gera erro "The field Conta.saldo is not visible"):
   cc1.saldo = 5000;

   // ✅ CORRETO:
   cc1.setSaldo(5000);
   ```

2. **Esquecer a Instrução `return` em Métodos Não-`void`:**
   Se um método declara um tipo de retorno diferente de `void`, o compilador exige que todas as rotas do código terminem com a palavra `return`.
   ```java
   // ❌ INCORRETO (Erro de compilação: "This method must return a result of type double"):
   double soma(double a, double b) {
       double total = a + b;
       // Esqueceu o return!
   }

   // ✅ CORRETO:
   double soma(double a, double b) {
       double total = a + b;
       return total;
   }
   ```

3. **Inverter a Ordem no `this` dentro do Setter:**
   Atribuir a variável na ordem invertida faz com que o atributo privado continue com o valor padrão/nulo.
   ```java
   // ❌ INCORRETO (O atributo não é atualizado):
   public void setClientes(String clientes) {
       clientes = this.clientes; 
   }

   // ✅ CORRETO:
   public void setClientes(String clientes) {
       this.clientes = clientes; 
   }
   ```

---

## Conteúdo Complementar e Aprofundamento

### Anatomia Completa da Linha `public static void main(String[] args)`
Durante a aula, mencionei que os métodos possuem palavras reservadas como `main`, `static` e `void`. Vamos abrir a "caixa-preta" dessa linha histórica do Java:
- **`public`:** Modificador de acesso. Torna o método visível para a JVM conseguir iniciá-lo de fora.
- **`static`:** Indica que este método pertence à classe e não a um objeto específico. A JVM pode executá-lo sem precisar dar um `new` na classe.
- **`void`:** Tipo de retorno. Significa que o método executa a aplicação e não devolve nenhum resultado ao sistema operacional ao finalizar.
- **`main`:** Nome do método de entrada reconhecido mundialmente pelos compiladores Java.
- **`String[] args`:** Vetor de textos que permite receber dados via terminal na inicialização do programa.

### A Verdadeira Força do Encapsulamento: Validação nos Setters
A verdadeira vantagem de não deixar o atributo `public` é que podemos impedir dados incorretos ou criminosos dentro do método `set`:

```java
// Exemplo de validação profissional dentro de um Setter:
public void setSaldo(double saldo) {
    if (saldo < 0) {
        System.out.println("ERRO: Não é permitido cadastrar saldo inicial negativo!");
    } else {
        this.saldo = saldo;
    }
}
```

Se a variável fosse `public`, qualquer um poderia fazer `cc1.saldo = -50000;` sem passar por validação alguma!

---

## Resumo Relâmpago

1. O projeto bancário dividiu as classes nos pacotes `contas` e `seguros` para testar acessibilidade.
2. Atributos sem modificador (*default*) só podem ser acessados por classes do mesmo pacote.
3. O modificador `protected` permite o acesso entre pacotes distintos apenas se houver herança (`extends`).
4. Atributos marcados como `private` ficam ocultos para todas as outras classes do projeto.
5. Encapsulamento é o pilar que protege os atributos com `private` e libera acesso via Getters e Setters.
6. Os métodos Getters (`get...`) servem para ler e retornar o valor de um atributo privado.
7. Os métodos Setters (`set...`) servem para alterar o valor de um atributo privado com uso do `this`.
8. Métodos `void` executam tarefas sem devolver nenhum valor ao término de sua execução.
9. Métodos com tipo de retorno (`double`, `String`) exigem o uso da palavra-chave `return`.
10. Métodos podem receber outros objetos por parâmetro para realizar ações integradas (como transferências).

---

## Guia Rápido de Memorização

### Padrão de Encapsulamento em Java

```java
public class Exemplo {
    // 1. Atributo Privado
    private String nome;

    // 2. Getter (Leitura)
    public String getNome() {
        return nome;
    }

    // 3. Setter (Escrita)
    public void setNome(String nome) {
        this.nome = nome;
    }
}
```

### Regra de Ouro dos Modificadores
- **`private`** ➔ Somente a própria classe.
- **`default`** ➔ Somente o mesmo pacote.
- **`protected`** ➔ Mesmo pacote + Subclasses (Herdeiras).
- **`public`** ➔ Todo o sistema.
```

---

# Impressão Térmica em Rede via Sockets e Comandos ESC/POS no Java

---

## Visão Geral

Nesta aula, aprendi a integrar o Java diretamente com um hardware do mundo real: uma **impressora térmica não-fiscal de cupom** (do tipo utilizado em caixas de supermercado, farmácias e restaurantes em sistemas de PDV — Ponto de Venda).

Entendi que não precisamos instalar drivers complexos de impressão do sistema operacional para emitir um cupom simples. Podemos conectar a impressora diretamente na **rede local (TCP/IP)** e enviar comandos e textos em nível de **bytes** direto para a porta de impressão da máquina.

Nesta prática, conectei a aplicação Java à impressora pelo seu endereço de IP na rede, formatei um cupom com data e hora dinâmicas, apliquei estilos visuais ao texto (como negrito, centralização e aumento de fonte) e, ao final, enviei o comando para avanço e **corte automático do papel (guilhotina)**.

---

## Entendendo o Conceito

### Comunicação via Sockets TCP/IP

Um **Socket** é a representação de um canal de comunicação de rede bidirecional entre duas máquinas.

- **Computador (software Java):** atua como o cliente que solicita a conexão.
- **Impressora térmica:** atua como o servidor que escuta requisições em uma porta específica, geralmente a **porta 9100**, padrão da indústria para impressão RAW/JetDirect.

### O Protocolo e Linguagem ESC/POS

As impressoras térmicas utilizam um padrão de comandos chamado **ESC/POS** (desenvolvido originalmente pela Epson e adotado por marcas como Bematech, Daruma, Elgin e Diebold).

Esses comandos não são textos comuns, mas sim **sequências de bytes hexadecimais** iniciados quase sempre pelo caractere *Escape* (`0x1B` em hexa) ou *Group Separator* (`0x1D` em hexa).

Ao receber esses bytes, a impressora interpreta o sinal e altera suas configurações físicas, como:

- Ativar ou desativar o negrito.
- Centralizar o texto.
- Alterar o tamanho da fonte.
- Avançar o papel.
- Acionar a guilhotina.

> **Analogia da Chamada Telefônica:**
>
> Imagine que abrir um `Socket` é o mesmo que fazer uma ligação telefônica para o IP da impressora. Assim que ela "atende" no ramal 9100, nós não falamos português puro; enviamos pequenos "códigos Morse" (bytes ESC/POS) para comandar o hardware: um código para ajustar a máquina, o texto do cupom e um código final que aciona a lâmina para cortar o papel.

---

## Conceitos Fundamentais

### `java.net.Socket`

Classe nativa do Java usada para estabelecer a conexão de rede TCP/IP com a impressora.

- **Sintaxe:** `Socket impressora = new Socket("IP_DA_IMPRESSORA", PORTA);`

### `java.io.OutputStream`

Fluxo de saída de dados associado ao Socket. É o "cano" por onde enviamos os arrays de bytes para a impressora.

- **Sintaxe:** `OutputStream saida = impressora.getOutputStream();`

### Tabela de Codificação de Caracteres (`CP850`)

Impressoras térmicas não utilizam o padrão moderno `UTF-8` por padrão para acentuação brasileira. Elas trabalham com tabelas de páginas de código (*Code Pages*).

A tabela **`CP850`** (ou `IBM850`) é a utilizada no Brasil para garantir que letras com acento (á, é, ç, ã) e caracteres especiais sejam impressos corretamente sem virar símbolos estranhos.

### API de Data e Hora Moderna (`java.time`)

Para imprimir o momento exato da venda, utilizei as classes da API nativa do Java 8+:

- **`LocalDateTime.now()`**: Captura a data e a hora exatas do sistema.
- **`DateTimeFormatter`**: Define a máscara de exibição visual (ex: `"dd/MM/yy HH:mm:ss"`).

---

## Código / Exemplos Práticos

### Código Completo e Corrigido (`Impressora.java`)

Abaixo está o código final ajustado, com o tratamento de exceção adequado, padrão de pacotes em letras minúsculas e espaçamentos corrigidos.

    package impressora;

    import java.io.OutputStream;
    import java.net.Socket;
    import java.time.LocalDateTime;
    import java.time.format.DateTimeFormatter;

    /**
     * Aplicação para envio de comandos de impressão e corte
     * para impressora térmica de PDV.
     *
     * @author Bruss Loza
     */
    public class Impressora {

        public static void main(String[] args) {

            // Definição do IP da impressora na rede local
            // e da porta padrão RAW (9100)
            String ipImpressora = "10.26.45.49";
            int portaImpressora = 9100;

            try {
                // 1. Conecta com a impressora via Socket de Rede
                System.out.println("Conectando à impressora no IP "
                        + ipImpressora + "...");

                Socket impressora =
                        new Socket(ipImpressora, portaImpressora);

                OutputStream saida =
                        impressora.getOutputStream();

                // 2. Comando ESC/POS para inicializar/resetar
                // a impressora (ESC @)
                saida.write(new byte[]{0x1B, 0x40});

                // 3. Captura e formatação da data e hora atuais
                LocalDateTime agora = LocalDateTime.now();

                DateTimeFormatter formato =
                        DateTimeFormatter.ofPattern("dd/MM/yy HH:mm:ss");

                String dataHora =
                        "Data: " + agora.format(formato) + "\n";

                // Impressão da linha de Data e Hora
                saida.write(dataHora.getBytes("CP850"));

                // 4. Configuração de estilo do título

                // Aumentar o tamanho da fonte
                // GS ! 0x22 = tamanho expandido
                saida.write(new byte[]{0x1D, 0x21, 0x22});

                // Centralizar o texto
                // ESC a 0x01
                saida.write(new byte[]{0x1B, 0x61, 0x01});

                // Ativar negrito
                // ESC E 0x01
                saida.write(new byte[]{0x1B, 0x45, 0x01});

                // Imprimir o título em destaque
                saida.write("PDV\n".getBytes("CP850"));

                // 5. Restaurar padrões normais de fonte

                // Voltar tamanho normal da fonte
                // GS ! 0x00
                saida.write(new byte[]{0x1D, 0x21, 0x00});

                // Desativar negrito
                saida.write(new byte[]{0x1B, 0x45, 0x00});

                // Imprimir informações do corpo
                saida.write("Bruss Loza\n".getBytes("CP850"));
                saida.write("SENAC Tatuapé\n".getBytes("CP850"));

                // 6. Comandos finais de papel

                // Avançar 5 linhas de papel
                // ESC d 0x05
                saida.write(new byte[]{0x1B, 0x64, 0x05});

                // Acionar o corte de papel / guilhotina
                // GS V 0x00
                saida.write(new byte[]{0x1D, 0x56, 0x00});

                // 7. Força o envio dos dados pendentes
                // no buffer e encerra a conexão
                saida.flush();

                saida.close();
                impressora.close();

                System.out.println("Dados enviados com sucesso! "
                        + "Cupom impresso e cortado.");

            } catch (Exception e) {

                System.err.println("Erro ao se comunicar com a impressora: "
                        + e.getMessage());

                e.printStackTrace();
            }
        }
    }

---

## Desmontando o Código

Vamos entender os comandos hexadecimais em nível de hardware que enviamos dentro do array de bytes `saida.write(new byte[]{...})`.

### 1. `new byte[]{0x1B, 0x40}` — ESC @

**Função:** Reseta/Inicializa a impressora.

- Limpa o buffer interno da impressora.
- Restaura as configurações padrão.
- Prepara a impressora para receber um novo trabalho.

### 2. `saida.write("PDV\n".getBytes("CP850"))`

Converte a String `"PDV\n"` para a tabela de caracteres `CP850`.

O caractere `\n` representa uma **quebra de linha**.

### 3. `new byte[]{0x1D, 0x21, 0x22}` — GS ! n

Altera a escala da fonte.

O byte `0x22` expande a largura e a altura do texto em impressoras compatíveis com esse comando.

### 4. `new byte[]{0x1B, 0x61, 0x01}` — ESC a n

Define o alinhamento da linha:

- `0x00` = Esquerda.
- `0x01` = Centralizado.
- `0x02` = Direita.

### 5. `new byte[]{0x1B, 0x45, 0x01}` — ESC E n

Ativa o modo de realce/negrito.

- `0x01` = Ativa.
- `0x00` = Desativa.

### 6. `new byte[]{0x1B, 0x64, 0x05}` — ESC d n

Alimenta/avança o papel.

Nesse exemplo, o valor `0x05` indica o avanço de 5 linhas.

### 7. `new byte[]{0x1D, 0x56, 0x00}` — GS V m

Comanda a guilhotina física da impressora.

Nesse exemplo, o comando solicita um corte total do papel em impressoras compatíveis.

### 8. `saida.flush()`

Força o envio dos dados que ainda estejam no buffer do Java.

---

## Passo a Passo

### Roteiro de Execução e Teste de Impressão Térmica em Rede

### Passo 1 — Descobrir/Confirmar o IP da Impressora

Imprima o teste de autodiagnóstico da própria impressora.

Em muitos modelos, isso pode ser feito segurando o botão **FEED** enquanto a impressora é ligada.

O relatório pode mostrar informações como:

    IP: 10.26.45.49

### Passo 2 — Testar a Conectividade Física/Rede via CMD

Abra o terminal do Windows (`CMD`) e digite:

    ping 10.26.45.49

**O que esperar:**

O terminal deve responder com algo semelhante a:

    Resposta de 10.26.45.49: bytes=32 tempo=...

Se aparecer `Tempo limite esgotado` ou `Destino inacessível`, pode existir algum problema de conexão entre o computador e a impressora.

### Passo 3 — Criar o Projeto no Eclipse

Crie:

- Projeto: `Impressora Termica`
- Pacote: `impressora`
- Classe: `Impressora`

### Passo 4 — Codificar o Fluxo Socket + ESC/POS + Formatação de Texto

O fluxo básico é:

    Java
      ↓
    Socket TCP/IP
      ↓
    IP da impressora
      ↓
    Porta 9100
      ↓
    OutputStream
      ↓
    Bytes ESC/POS
      ↓
    Impressora térmica

### Passo 5 — Executar o Código

Execute o programa no Eclipse usando:

    Ctrl + F11

O código deverá:

1. Abrir o Socket.
2. Conectar ao IP da impressora.
3. Enviar os comandos ESC/POS.
4. Enviar o texto.
5. Avançar o papel.
6. Solicitar o corte.
7. Fechar a conexão.

No console do Eclipse aparecerá uma mensagem semelhante a:

    Dados enviados com sucesso! Cupom impresso e cortado.

---

# Tabelas Comparativas

## Dicionário de Comandos ESC/POS Fundamentais

| **Comando ESC/POS** | **Representação em Bytes (Hex)** | **Função / Efeito no Hardware** |
|---|---|---|
| **ESC @** | `new byte[]{0x1B, 0x40}` | Reseta/Inicializa a impressora limpando a memória. |
| **GS ! n** | `new byte[]{0x1D, 0x21, 0x00}` | Define tamanho normal da fonte (`0x00`). |
| **GS ! n** | `new byte[]{0x1D, 0x21, 0x22}` | Define tamanho expandido da fonte (`0x22`). |
| **ESC a n** | `new byte[]{0x1B, 0x61, 0x01}` | Alinha o texto ao **Centro** (`0x01`). |
| **ESC a n** | `new byte[]{0x1B, 0x61, 0x00}` | Alinha o texto à **Esquerda** (`0x00`). |
| **ESC E n** | `new byte[]{0x1B, 0x45, 0x01}` | Ativa o modo **Negrito** (`0x01`). |
| **ESC d n** | `new byte[]{0x1B, 0x64, 0x05}` | Avança **5 linhas** de papel (`0x05`). |
| **GS V m** | `new byte[]{0x1D, 0x56, 0x00}` | Aciona a **Guilhotina** para corte total do papel. |

---

## Tabela de Opções de Alinhamento — ESC a n

| **Byte de Parâmetro** | **Posição do Alinhamento** |
|---|---|
| `0x00` | Alinhado à Esquerda (Padrão) |
| `0x01` | Centralizado no Cupom |
| `0x02` | Alinhado à Direita |

---

# Erros Comuns e Cuidados

## Falha na Conexão — `java.net.ConnectException` / Timeout

Ocorre quando o computador não consegue alcançar a impressora.

### Causas possíveis

- O IP informado no código está errado.
- O cabo de rede está desconectado.
- O computador está em uma rede diferente da impressora.
- A impressora está desligada.
- A porta de impressão não está disponível.

### Solução

Faça primeiro o teste:

    ping IP_DA_IMPRESSORA

Exemplo:

    ping 10.26.45.49

---

## Esquecer de Colocar o `\n` ao Final das Frases

### Problema

O texto é enviado, mas o comportamento da impressão pode não ser o esperado.

### Causa

O fluxo de impressão depende de como a impressora trata seu buffer e seus comandos.

### Solução

Utilize quebras de linha no texto:

    saida.write("Texto do Cupom\n".getBytes("CP850"));

---

## Acentos Virando Símbolos Estranhos

### Problema

Uma palavra como:

    SÃO PAULO

pode aparecer com caracteres incorretos.

### Causa

A codificação utilizada pelo programa não corresponde à tabela de caracteres configurada na impressora.

### Solução

No exemplo da aula, utilizamos:

    .getBytes("CP850")

Exemplo:

    saida.write("SÃO PAULO\n".getBytes("CP850"));

**Observação:** a tabela de caracteres precisa ser compatível com a configuração específica da impressora.

---

# Conteúdo Complementar e Aprofundamento

## Garantindo o Fechamento de Recursos com `try-with-resources`

No código da aula, abrimos o `Socket` e o `OutputStream` dentro do bloco `try` e fechamos manualmente no final com `close()`.

Se ocorresse um erro no meio da impressão, o código poderia pular diretamente para o `catch`.

Uma boa prática do Java moderno, disponível desde o Java 7, é utilizar a estrutura **`try-with-resources`**, que fecha conexões de rede e arquivos automaticamente ao final do bloco, mesmo se ocorrer uma exceção.

### Exemplo de Boa Prática Profissional

    try (Socket impressora = new Socket("10.26.45.49", 9100);
         OutputStream saida = impressora.getOutputStream()) {

        saida.write(new byte[]{0x1B, 0x40});

        saida.write(
            "Teste de Impressão Seguro\n".getBytes("CP850")
        );

        saida.flush();

    } catch (Exception e) {

        System.err.println(
            "Erro na comunicação: " + e.getMessage()
        );
    }

O Java fecha automaticamente o `Socket` e o `OutputStream` quando o programa sai do bloco `try`.

---

# Resumo Relâmpago — 10 Linhas

1. Impressoras térmicas de PDV podem ser controladas via rede TCP/IP através da classe `Socket`.
2. A porta padrão de comunicação RAW para impressoras térmicas na rede é a `9100`.
3. Antes de executar o código Java, devemos validar a conectividade de rede usando o comando `ping IP` no CMD.
4. O protocolo ESC/POS envia sequências de bytes hexadecimais para comandar recursos físicos da impressora.
5. O comando `0x1B, 0x40` (`ESC @`) reinicia a impressora e restaura suas configurações padrões.
6. A codificação de caracteres `CP850` pode ser utilizada para converter textos para uma tabela compatível com a impressora.
7. O caractere `\n` representa uma quebra de linha no texto enviado.
8. Para alterar estilos de fonte, como tamanho, negrito e centralização, enviamos bytes de controle ESC/POS específicos.
9. O avanço de papel (`0x1B, 0x64, n`) garante o avanço do papel antes do corte.
10. O comando `0x1D, 0x56, 0x00` aciona a guilhotina física para realizar o corte automático do papel em impressoras compatíveis.

---

# Guia Rápido de Memorização

## Sequência do Cupom Térmico em Java

    // 1. Abrir Canal
    Socket socket = new Socket("10.26.45.49", 9100);
    OutputStream out = socket.getOutputStream();

    // 2. Resetar Impressora
    out.write(new byte[]{0x1B, 0x40});

    // 3. Imprimir Texto
    // Acentuação CP850 + Quebra de Linha \n
    out.write("Texto do Cupom\n".getBytes("CP850"));

    // 4. Avançar 5 Linhas
    out.write(new byte[]{0x1B, 0x64, 0x05});

    // 5. Cortar Papel
    // Guilhotina
    out.write(new byte[]{0x1D, 0x56, 0x00});

    // 6. Enviar e Fechar
    out.flush();
    socket.close();

---

# Fórmula Mental para Memorizar

    SOCKET
       ↓
    IP + PORTA 9100
       ↓
    OUTPUTSTREAM
       ↓
    ESC/POS
       ↓
    TEXTO + BYTES
       ↓
    AVANÇA PAPEL
       ↓
    CORTE

### Em palavras simples:

**Socket = conexão**

**IP = endereço da impressora**

**9100 = porta**

**OutputStream = canal de envio**

**ESC/POS = comandos da impressora**

**CP850 = conversão dos caracteres**

**`\n` = quebra de linha**

**ESC/POS de feed = avança papel**

**ESC/POS de corte = corta papel**

---

# Alinhamentos de Texto, Colunas Manuais e Ajustes Finos na Impressão Térmica ESC/POS

---

**Visão Geral**

Nesta aula, aprofundei os conhecimentos em impressão térmica para PDV, focando no **posicionamento e alinhamento visual dos dados no cupom**.

Na aula anterior, já tínhamos conseguido conectar e imprimir textos básicos. Agora, evoluímos a estrutura do cupom para deixá-lo com cara de comprovante profissional. Aprendi a controlar o alinhamento do papel (esquerda, centro e direita) utilizando comandos de hardware **ESC/POS** e também aprendi uma técnica manual indispensável no dia a dia do desenvolvimento comercial: a **criação de colunas duplas na mesma linha** utilizando espaçamento por caracteres.

Além disso, atualizamos o endereço de IP da impressora do laboratório para `10.26.45.41`.

---

**Entendendo o Conceito**

## Como a Impressora Trata os Alinhamentos (`ESC a n`)

A impressora térmica processa informações **linha por linha**. Quando enviamos um comando de alinhamento, como o `ESC a n`, a impressora altera a posição de todo o texto que vier a seguir, até que outro comando de alinhamento seja enviado.

- **Esquerda (`0x00`):** Alinha o texto na margem esquerda da bobina (padrão).
- **Centro (`0x01`):** Centraliza o texto no meio da largura do papel.
- **Direita (`0x02`):** Empurra o texto para colar na margem direita.

**O Desafio da "Linha Única com Duas Colunas"**

Um dos maiores aprendizados desta aula foi perceber a limitação do comando de alinhamento por hardware: **ele afeta a linha inteira, e não palavras isoladas.**

Se eu tentar alinhar a palavra "Cliente" à esquerda e a palavra "SENAC" à direita usando dois comandos `ESC/POS` na mesma linha, o segundo comando vai sobresscrever o primeiro e empurrar a linha **inteira** para a direita!

> **Analogia da Máquina de Escrever:** Imagine uma máquina de escrever antiga. Se você ajusta a margem para a direita, todo o texto que você digitar naquela linha irá para a direita. Para colocar um texto no canto esquerdo e outro no canto direito da **mesma linha**, você precisa colocar a margem na esquerda, digitar a primeira palavra, apertar a barra de espaço várias vezes até o carrinho chegar no canto direito e, só então, digitar a segunda palavra.

Fizemos exatamente isso em Java: configuramos o alinhamento para a esquerda e preenchemos o meio do texto com **espaços em branco manuais** até empurrar a segunda informação para a borda direita da bobina.

---

**Conceitos Fundamentais**

## Parâmetros do Comando `ESC a n` (Alinhamento)

O comando hexadecimal para alterar o alinhamento é `0x1B, 0x61, n`, onde o último byte `n` define a posição:

- `0x00`: Alinhamento à esquerda (*Left*).
- `0x01`: Alinhamento centralizado (*Center*).
- `0x02`: Alinhamento à direita (*Right*).

## Formatação por Espaçamento Manual (Colunas na Mesma Linha)

Para criar o efeito de tabela/colunas (por exemplo, `Nome do Produto` na esquerda e `Preço` na direita):

1. Definimos o alinhamento da impressora para a **esquerda** (`0x00`).
2. Escrevemos a primeira string.
3. Adicionamos a quantidade de espaços em branco necessária.
4. Escrevemos a segunda string.
5. Inserimos a quebra de linha `\n`.

---

### Código / Exemplos Práticos

**Código Completo e Atualizado (`Impressora.java`)**

    package impressora;

    import java.io.OutputStream;
    import java.net.Socket; // Importação para comunicação via rede TCP/IP
    import java.time.LocalDateTime;
    import java.time.format.DateTimeFormatter;

    /**
     * Aplicação para testes de alinhamento e formatação visual em impressora térmica.
     * 
     * @author Bruss Loza
     */
    public class Impressora {

        public static void main(String[] args) {
            
            // IP atualizado da impressora no laboratório e porta padrão 9100
            String ipImpressora = "10.26.45.41";
            int portaImpressora = 9100;

            try {
                // Conexão via Socket TCP/IP
                Socket impressora = new Socket(ipImpressora, portaImpressora);
                OutputStream saida = impressora.getOutputStream();

                // Ativa/Reseta a impressora para receber comandos ESC/POS (ESC @)
                saida.write(new byte[] {0x1B, 0x40});

                // --- CORPO DO DOCUMENTO ---

                // 1. Imprimir Data e Hora Atuais
                LocalDateTime agora = LocalDateTime.now();
                DateTimeFormatter formato = DateTimeFormatter.ofPattern("dd/MM/yy HH:mm:ss");
                String dataHora = "Data: " + agora.format(formato) + "\n";
                saida.write(dataHora.getBytes("CP850"));

                // 2. Formatação do Título Principal
                // Aumentar a fonte (GS ! 0x22 -> Tamanho expandido)
                saida.write(new byte[] {0x1D, 0x21, 0x22});

                // Centralizar (ESC a 0x01)
                saida.write(new byte[] {0x1B, 0x61, 0x01});

                // Ativar Negrito (ESC E 0x01)
                saida.write(new byte[] {0x1B, 0x45, 0x01});

                // Imprimir Título
                saida.write("PDV\n".getBytes("CP850")); // Obrigatório o "\n"

                // 3. Restaurar Fonte Normal
                saida.write(new byte[] {0x1D, 0x21, 0x00});

                // 4. Teste de Alinhamento à Esquerda (ESC a 0x00)
                saida.write(new byte[] {0x1B, 0x61, 0x00});
                saida.write("Bruss Loza\n".getBytes("CP850"));

                // 5. Teste de Alinhamento à Direita (ESC a 0x02)
                saida.write(new byte[] {0x1B, 0x61, 0x02});
                saida.write("SENAC Tatuapé\n".getBytes("CP850"));

                // 6. Alinhamento à Esquerda com Colunas Manuais (Truque de Espaços)
                saida.write(new byte[] {0x1B, 0x61, 0x00});
                saida.write("Bruss Loza                        SENAC Tatuapé\n".getBytes("CP850"));

                // 7. Avanço de Papel (5 linhas -> ESC d 0x05)
                saida.write(new byte[] {0x1B, 0x64, 0x05});

                // 8. Corte de Papel / Guilhotina (GS V 0x00)
                saida.write(new byte[] {0x1D, 0x56, 0x00});

                // --- FIM DO CORPO DO DOCUMENTO ---

                // Descarrega o buffer e encerra a conexão
                saida.flush();
                saida.close();
                impressora.close();

                System.out.println("Dados enviados para a Impressora!");

            } catch (Exception e) {
                System.err.println("Erro na comunicação com a impressora: " + e.getMessage());
                e.printStackTrace();
            }
        }
    }

---

**Desmontando o Código**

Analisando especificamente os novos trechos de código adicionados nesta aula:

**Mudança para Alinhamento à Esquerda**

    saida.write(new byte[] {0x1B, 0x61, 0x00});
    saida.write("Bruss Loza\n".getBytes("CP850"));

- **`0x1B, 0x61, 0x00`**: O byte `0x00` diz para a impressora: *"A partir de agora, encoste todo texto na margem esquerda"*.
- **Resultado:** A frase `"Bruss Loza"` é impressa encostada no canto esquerdo da bobina.

---

**Mudança para Alinhamento à Direita**

    saida.write(new byte[] {0x1B, 0x61, 0x02});
    saida.write("SENAC Tatuapé\n".getBytes("CP850"));

- **`0x1B, 0x61, 0x02`**: O byte `0x02` altera o modo para alinhamento à direita.
- **Resultado:** A frase `"SENAC Tatuapé"` salta para a extremidade direita do papel.

---

**Simulando Duas Colunas na Mesma Linha (Truque do Espaçamento)**

    saida.write(new byte[] {0x1B, 0x61, 0x00});
    saida.write("Bruss Loza                        SENAC Tatuapé\n".getBytes("CP850"));

1. **`0x1B, 0x61, 0x00`**: Garante que a linha começará a ser impressa na margem esquerda.
2. **`"Bruss Loza"`**: Primeiro dado da coluna esquerda.
3. **`"                        "` (Vários espaços)**: Preenche o meio da linha com espaços em branco invisíveis.
4. **`"SENAC Tatuapé\n"`**: Segundo dado da coluna direita, empurrado até a borda.
5. **Resultado:** Ambas as informações saem impressas **na mesma linha física**, cada uma em um canto do cupom!

---

**Passo a Passo**

**Como Criar um Layout de Duas Colunas Alinhadas sem Quebrar a Linha**

Para montar uma linha estilo recibo (Exemplo: `Produto` de um lado e `Preço` do outro), siga esta sequência lógica:

1. **Passo 1: Garantir o Alinhamento à Esquerda:**

- Envie o comando `new byte[] {0x1B, 0x61, 0x00}`.

2. **Passo 2: Conhecer a Largura Máxima da Impressora:**

- A maioria das impressoras térmicas padrão de 80mm aceita **48 caracteres por linha** em fonte normal.

3. **Passo 3: Montar a String com Espaços Calculados:**

- Calcule o tamanho do texto da esquerda + tamanho do texto da direita.
- Preencha a diferença com espaços em branco entre eles.

4. **Passo 4: Finalizar obrigatoriamente com o `\n`:**

- Envie a linha inteira montada para o fluxo de saída usando `.getBytes("CP850")`.

---

## Tabelas Comparativas

**Guia dos Bytes de Alinhamento `ESC a n` (`0x1B, 0x61, n`)**

| **Byte do Parâmetro (`n`)** | **Tipo de Alinhamento**     | **Efeito no Papel**                    | **Uso Comum**                                    |
| --------------------------- | --------------------------- | -------------------------------------- | ------------------------------------------------ |
| **`0x00`**                  | **Esquerda** (*Left*)       | Encosta o texto na margem esquerda.    | Lista de itens, descrições, dados do cliente.    |
| **`0x01`**                  | **Centralizado** (*Center*) | Posiciona o texto no centro da bobina. | Título do PDV, CNPJ, mensagens de agradecimento. |
| **`0x02`**                  | **Direita** (*Right*)       | Encosta o texto na margem direita.     | Totais, subtotais, datas de emissão no rodapé.   |

---

**Alinhamento via Hardware vs. Alinhamento via String (Espaços)**

| **Método**                 | **Como Funciona**                                  | **Vantagem**                                                               | **Limitação**                                                                               |
| -------------------------- | -------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Comando `ESC a n`**      | Altera a configuração física da impressora.        | Muito simples para centralizar ou alinhar blocos inteiros.                 | Afeta a **linha inteira**. Não permite alinhar dois dados em cantos opostos na mesma linha. |
| **Espaçamento por String** | Preenche a linha com caracteres de espaço (`' '`). | Permite criar **2 ou mais colunas na mesma linha física** (estilo tabela). | Exige calcular a quantidade exata de caracteres para não estourar a margem da bobina.       |

---

## Erros Comuns e Cuidados

**Tentar Usar `ESC a 0x02` na Metade de Uma Linha**

Se você escrever `"Bruss Loza"`, mandar o comando `0x02` e depois escrever `"SENAC"`, a impressora não vai colocar a primeira palavra na esquerda e a segunda na direita. Ela vai empurrar **a linha inteira** para a direita!

- **Solução:** Use o truque de manter o alinhamento à esquerda (`0x00`) e inserir os espaços no meio da String.

**Exceder o Limite de Caracteres da Linha**

Se a sua impressora aceita 48 caracteres por linha e a sua String concatenada com espaços tiver 52 caracteres:

- A impressora cortará a palavra no final e jogará o restante para a **linha de baixo**, destruindo o visual do cupom.
- **Cuidado:** Sempre meça ou valide o tamanho total das Strings antes de imprimir.

**Grafia de Numerais Hexadecimais no Java**

No rascunho original, alguns bytes vieram escritos como `0X22` ou `0X01` (com 'X' maiúsculo).

- Embora o Java aceite a sintaxe com 'X' maiúsculo, a boa prática e convenção padrão em programação é escrever hexadecimais sempre em **letras minúsculas** (`0x22`, `0x01`, `0x00`).

---

## Conteúdo Complementar e Aprofundamento

**Gerando Colunas Perfeitas Dinamicamente com `String.format()` em Java**

Fazer o espaçamento "na raça" digitando vários espaços manualmente dentro da aspas (`"Bruss Loza                        SENAC Tatuapé"`) funciona para testes rápidos, mas é ruim em sistemas reais, pois se o nome do cliente for maior, o alinhamento quebra!

Podemos usar a função nativa **`String.format()`** do Java para calcular o alinhamento de colunas automaticamente com base na largura da bobina (ex: 48 colunas):

    // Exemplo de Função Profissional para Montar 2 Colunas em Bobina de 48 Colunas:
    public static String montarLinhaDupla(String esquerda, String direita, int larguraMax) {
        int espacosNecessarios = larguraMax - esquerda.length() - direita.length();
        
        // Se o texto for maior que a linha, trunca para não quebrar o layout
        if (espacosNecessarios < 1) {
            return esquerda.substring(0, larguraMax - direita.length() - 1) + " " + direita + "\n";
        }
        
        // Gera a quantidade exata de espaços para empurrar o texto da direita para a margem
        String espacos = " ".repeat(espacosNecessarios);
        
        return esquerda + espacos + direita + "\n";
    }

    // Como usar no código:
    String linhaFormatada = montarLinhaDupla("Bruss Loza", "SENAC Tatuapé", 48);
    saida.write(linhaFormatada.getBytes("CP850"));

---

**Resumo Relâmpago**

1. O IP da impressora do laboratório foi atualizado no código para `10.26.45.41`.
2. O comando `0x1B, 0x61, 0x00` redefine o alinhamento da impressora para a margem esquerda.
3. O comando `0x1B, 0x61, 0x01` centraliza todo o texto emitido nas linhas seguintes.
4. O comando `0x1B, 0x61, 0x02` empurra o texto das linhas seguintes para a margem direita.
5. Os comandos de alinhamento ESC/POS afetam a linha inteira, e não palavras isoladas.
6. Para colocar informações em cantos opostos da mesma linha, usamos alinhamento à esquerda + espaços no meio.
7. O caractere `\n` é obrigatório no final de cada instrução para descarregar a linha da memória da impressora.
8. Uma impressora térmica padrão de 80mm aceita em média 48 caracteres por linha em fonte normal.
9. Se a quantidade de caracteres de uma linha ultrapassar a largura do papel, o texto é cortado para a linha de baixo.
10. A codificação `CP850` continua sendo indispensável para a impressão correta de acentos e caracteres especiais.

---

## Guia Rápido de Memorização

**Tabela Rápida de Bytes de Alinhamento**

- **`0x1B, 0x61, 0x00`** ➔ Esquerda (*Left*)
- **`0x1B, 0x61, 0x01`** ➔ Centro (*Center*)
- **`0x1B, 0x61, 0x02`** ➔ Direita (*Right*)

**Fórmula da Linha com Duas Colunas**

    [Texto Esquerda] + [Espaços em Branco para Preencher] + [Texto Direita] + "\n"

---

# Estruturas de Dados em Java (Arrays e ArrayList) e Introdução a Interfaces Gráficas com Swing e WindowBuilder

## Visão Geral

Nesta aula, explorei o armazenamento e a manipulação de dados em memória através das estruturas de Arrays (Vetores) e ArrayLists (Vetores Dinâmicos) em Java.

Aprendi a diferença fundamental entre gerenciar coleções de tamanho fixo na memória e trabalhar com coleções flexíveis que crescem dinamicamente conforme a necessidade da aplicação. Para praticar, desenvolvi um exemplo de manipulação de vetores, um sorteador aleatório de cartas de baralho e um cadastro dinâmico de contatos.

Na segunda parte da aula, fechei os projetos anteriores para manter a área de trabalho do Eclipse organizada e iniciei a construção de uma Interface Gráfica (GUI) para um sistema de Ponto de Venda (PDV - blpvd). Configurei a ferramenta visual WindowBuilder, criei uma janela JFrame customizada e importei a biblioteca externa FlatLaf (flatlaf.jar) para aplicar um visual moderno aos componentes gráficos.

## Entendendo o Conceito

### Array Estático (Vetor) vs. Array Dinâmico (ArrayList)

Um Array (Vetor) é uma estrutura de dados indexada, sequencial e de tamanho fixo. No momento em que um array estático é criado na memória RAM, precisamos definir exatamente quantas posições ele terá, e esse limite não pode ser alterado durante a execução do programa.

Por outro lado, o ArrayList é uma classe nativa do Java (java.util.ArrayList) que implementa um vetor dinâmico. Ele permite adicionar, remover e pesquisar elementos sem que seja necessário definir um limite máximo de tamanho previamente.

### Analogia da Caixa de Ovos vs. Mochila Expansível

**Array Estático:** É como uma caixa de ovos de papelão com 6 compartimentos fixos. Cada posição tem um número (índice de 0 a 5). Você não pode colocar o 7º ovo na mesma caixa sem rasgá-la; se precisar de mais espaço, terá que comprar uma caixa inteira nova.

**ArrayList:** É como uma mochila expansível inteligente. À medida que você vai colocando objetos dentro dela, ela se estica automaticamente para abrir mais espaço; se você tirar itens, ela encolhe.

### Interface Gráfica (Swing e WindowBuilder)

Até agora, nossas aplicações rodavam e exibiam resultados apenas através do terminal (console). Com a biblioteca Java Swing e a ferramenta WindowBuilder, passamos a construir janelas visuais com botões, campos de texto, ícones e menus editáveis de forma drag-and-drop (arrastar e soltar).

## Conceitos Fundamentais

### Índices e Posições em Arrays

Toda estrutura indexada em Java é baseada em zero (zero-indexed). Isso significa que:

- O primeiro elemento sempre fica no índice 0.
- O segundo elemento fica no índice 1.
- O último elemento de um array de tamanho N fica no índice N - 1.

### Atributo `.length` vs. Método `.size()`

- `array.length`: É uma propriedade/atributo de arrays estáticos que informa a quantidade total de posições reservadas.
- `list.size()`: É um método de coleções dinâmicas (ArrayList) que retorna a quantidade atual de elementos armazenados na lista.

### Sorteios Aleatórios com `Math.random()`

O método `Math.random()` gera um número decimal do tipo `double` dentro do intervalo de `0.0` até `0.999...` (maior ou igual a `0.0` e estritamente menor que `1.0`). Para sortear um índice válido de um array:

1. Multiplicamos o resultado pelo tamanho do array.
2. Fazemos o casting explícito para `(int)`, descartando as casas decimais.

### Componentes da Interface Gráfica (JFrame e FlatLaf)

**JFrame:** Classe do Java Swing que representa a janela principal de uma aplicação desktop (com barra de título, botões de fechar, minimizar e redimensionar).

**flatlaf.jar:** Biblioteca externa (Look and Feel) moderna para Java Swing. Por padrão, a interface nativa do Swing tem um visual antigo; o FlatLaf aplica temas visuais limpos e modernos aos componentes gráficos.

## Código / Exemplos Práticos

### Exemplo 1: Manipulação de Vetores Estáticos (`Vetor1.java`)

    package vetor;

    /**
     * Exemplo prático de criação, leitura, alteração e iteração em Vetor Estático.
     * 
     * @author Bruss Loza
     */
    public class Vetor1 {

        public static void main(String[] args) {
            // Declaração e inicialização direta de um array de Strings com 6 posições (índices 0 a 5)
            String[] carros = {"Ferrari", "Camaro", "Fusca", "Kombi", "Brasília", "Porsche"};

            // Exibe o tamanho total reservado no array (.length)
            System.out.println("Tamanho do array: " + carros.length);

            // Acessa e exibe o elemento na posição de índice 3 ("Kombi")
            System.out.println("Carro na posição 3: " + carros[3]);

            // Modifica o valor armazenado na posição 3
            carros[3] = "Gol";
            System.out.println("Carro alterado na posição 3: " + carros[3]);

            System.out.println("\n-------------------");
            System.out.println("Lista Completa de Carros:");
            System.out.println("-------------------");

            // Laço de repetição for tradicional para percorrer todo o vetor do índice 0 até length - 1
            for (int i = 0; i < carros.length; i++) {
                System.out.println("Índice " + i + ": " + carros[i]);
            }
        }
    }

### Exemplo 2: Sorteador de Cartas com `Math.random()` (`JogoCarta.java`)

    package vetor;

    /**
     * Aplicação que utiliza arrays e geração de números aleatórios para sortear uma carta de baralho.
     */
    public class JogoCarta {

        public static void main(String[] args) {
            // Vetores com os elementos do baralho
            String[] nipes = {"Ouros", "Copas", "Espadas", "Paus"};
            String[] faces = {"Ás", "2", "3", "4", "5", "6", "7", "8", "9", "10", "Valete", "Dama", "Rei"};

            // Sorteia um índice válido para os nipes (entre 0 e 3)
            String nipe = nipes[(int) (Math.random() * nipes.length)];

            // Sorteia um índice válido para as faces (entre 0 e 12)
            String face = faces[(int) (Math.random() * faces.length)];

            // Exibe a carta sorteada
            System.out.println("Carta sorteada: " + face + " de " + nipe);
        }
    }

### Exemplo 3: Manipulação de Vetores Dinâmicos com ArrayList (`ArrayLista.java`)

    package vetor;

    import java.util.ArrayList; // Importação obrigatória para usar a coleção dinâmica

    /**
     * Exemplo prático de criação, adição, contagem e busca com ArrayList.
     */
    public class ArrayLista {

        public static void main(String[] args) {
            // Criação de um ArrayList que aceita apenas objetos do tipo String (Generics)
            ArrayList<String> contatos = new ArrayList<>();

            // Adicionando dados dinamicamente usando o método .add()
            contatos.add("Bruss Loza");
            contatos.add("11 1234-5678");
            contatos.add("brussloza@email.com");

            contatos.add("Sirlene Sanches");
            contatos.add("11 1234-1234");
            contatos.add("sirlenesanches@email.com");

            contatos.add("Leandro Ramos");
            contatos.add("11 8765-4321");
            contatos.add("ramos@email.com");

            // Exibe a quantidade de itens atualmente armazenados (.size())
            System.out.println("Tamanho do ArrayList: " + contatos.size());

            // Exibe a representação textual completa do ArrayList
            System.out.println("Conteúdo bruto: " + contatos);

            // Acessa um elemento específico pelo seu índice usando o método .get(index)
            System.out.println("\nE-mail da Sirlene Sanches (índice 5): " + contatos.get(5));

            System.out.println("\n===============================");
            System.out.println("Iteração Completa do ArrayList:");
            System.out.println("===============================");

            // Laço for para percorrer a lista do índice 0 até size() - 1
            for (int i = 0; i < contatos.size(); i++) {
                System.out.println("Posição [" + i + "]: " + contatos.get(i));
            }
        }
    }

## Desmontando o Código

### Desmontando o Sorteio de Índice em `JogoCarta.java`

    String face = faces[(int) (Math.random() * faces.length)];

`Math.random()`: Devolve um número decimal no intervalo `[0.0, 1.0)`. Suponha que sorteou `0.725`.

`* faces.length`: Multiplica pelo tamanho do array `faces` (13 elementos).

Resultado:

    0.725 × 13 = 9.425

`(int) (...)`: Faz o casting (conversão forçada) cortando toda a parte decimal.

Resultado Inteiro:

    9

`faces[9]`: Acessa o 10º elemento do array `faces` (que corresponde ao valor `"10"`).

### Desmontando a Busca em `ArrayLista.java`

    System.out.println(contatos.get(5));

- `contatos`: Nome da variável que faz referência à instância de ArrayList.
- `.get(5)`: Método utilizado para resgatar o dado presente no índice `5`.
- Em arrays estáticos, usaríamos colchetes: `array[5]`.
- Em ArrayList, é obrigatório utilizar o método `.get(5)`.

## Passo a Passo

### Passo a Passo 1: Como Fechar Projetos Inativos no Eclipse

Para economizar memória RAM e evitar poluição no painel Package Explorer:

1. Clique com o botão direito sobre a pasta do projeto que deseja fechar.
2. Selecione a opção **Close Project**.
3. O ícone da pasta do projeto ficará cinza/fechado, liberando recursos do ambiente de desenvolvimento.

### Passo a Passo 2: Configuração Inicial da Interface Gráfica no Eclipse (Projeto `blpvd`)

#### Criar o Projeto e Pacote

Crie um novo projeto Java (`File ➔ New ➔ Java Project`) chamado `blpvd`.

Crie um pacote chamado `view` dentro da pasta `src`.

#### Criar a Janela JFrame com WindowBuilder

Clique com o botão direito no pacote `view` ➔ `New ➔ Other...`.

Expanda a pasta `WindowBuilder` ➔ `Swing Designer` ➔ selecione `JFrame` e clique em `Next`.

Nomeie a classe como `Main` (com M maiúsculo) e clique em `Finish`.

#### Adicionar a Biblioteca Externa (`flatlaf.jar`)

Clique com o botão direito na raiz do projeto `blpvd` ➔ `New ➔ Folder` ➔ nomeie como `lib` e clique em `Finish`.

Arraste o arquivo `flatlaf.jar` baixado no computador para dentro da pasta `lib` recém-criada no Eclipse.

Clique com o botão direito sobre o arquivo `flatlaf.jar` dentro da pasta `lib` ➔ selecione `Build Path ➔ Add to Build Path`.

O Eclipse criará uma pasta chamada **Referenced Libraries**, confirmando a importação.

#### Configurar as Propriedades do JFrame no Modo Design

Alterne para a aba **Design** na parte inferior do editor do Eclipse.

Clique na estrutura `javax.swing.JFrame` no painel Components.

Na aba **Properties** (lado esquerdo):

- Altere os valores de dimensão da janela para `800 x 600` pixels.
- Procure a propriedade `resizable` e altere para `false` (impede que o usuário desfigure a tela redimensionando-a).
- Procure a propriedade `iconImage`, clique no botão de três pontos (`...`), selecione a opção de imagem do projeto e escolha o arquivo de ícone de `64x64` pixels.

## Tabelas Comparativas

### Array Estático vs. ArrayList (Vetor Dinâmico)

| Recurso / Operação | Array Estático (`String[]`) | ArrayList Dinâmico (`ArrayList<String>`) |
|---|---|---|
| Tamanho | Fixo (definido no momento da criação). | Dinâmico (cresce e encolhe automaticamente). |
| Performance | Levemente mais rápido e consome menos memória. | Adiciona pequena sobrecarga por usar objetos internos. |
| Adicionar Item | `array[posicao] = valor;` | `list.add(valor);` |
| Ler Item | `array[index]` | `list.get(index)` |
| Saber o Tamanho | Propriedade `.length` | Método `.size()` |
| Tipos Suportados | Aceita tipos Primitivos (`int`, `double`) e Objetos. | Aceita apenas Objetos (requer Wrapper Classes para primitivos). |

### Leitura de Tamanho e Acesso por Estrutura

| Estrutura de Dado | Como Saber o Tamanho? | Como Acessar um Elemento por Índice? |
|---|---|---|
| Array Estático | `array.length` (Atributo sem parênteses) | `array[index]` |
| ArrayList | `list.size()` (Método com parênteses) | `list.get(index)` |
| String | `texto.length()` (Método com parênteses) | `texto.charAt(index)` |

## Erros Comuns e Cuidados

### Erro de Índice Fora dos Limites (`ArrayIndexOutOfBoundsException` / `IndexOutOfBoundsException`)

Ocorre quando tentamos acessar uma posição de índice que não existe na estrutura.

    String[] carros = {"Ferrari", "Camaro"}; // Possui 2 elementos (índices 0 e 1)

    // ❌ INCORRETO (Gera ArrayIndexOutOfBoundsException: Index 2 out of bounds for length 2):
    System.out.println(carros[2]);

    // ✅ CORRETO (O último elemento sempre fica em length - 1):
    System.out.println(carros[carros.length - 1]);

### Erro de Parênteses no Casting de `Math.random()`

Esquecer de isolar a multiplicação nos parênteses fará o casting zerar a expressão antes de multiplicar!

    // ❌ INCORRETO (O casting para int ocorre PRIMEIRO no Math.random(), resultando em 0 * 4 = 0 SEMPRE):
    int indice = (int) Math.random() * 4;

    // ✅ CORRETO (A multiplicação é feita primeiro, e o resultado final é convertido em int):
    int indice = (int) (Math.random() * 4);

### Tentar Acessar Posições do ArrayList com Colchetes

A sintaxe de colchetes `[]` é exclusiva de arrays estáticos. Em ArrayList, usar colchetes gera erro de compilação.

    ArrayList<String> contatos = new ArrayList<>();
    contatos.add("Bruss");

    // ❌ INCORRETO (Erro de compilação):
    System.out.println(contatos[0]);

    // ✅ CORRETO:
    System.out.println(contatos.get(0));

## Conteúdo Complementar e Aprofundamento

### Percorrendo Arrays com o Laço For-Each (Enhanced For)

Além do laço `for` tradicional com variável contadora `i`, o Java possui uma sintaxe muito mais limpa para percorrer todos os elementos de um Array ou ArrayList quando não precisamos controlar o número do índice:

    String[] carros = {"Ferrari", "Camaro", "Fusca"};

    // Sintaxe do For-Each: para cada 'carro' do tipo String contido no vetor 'carros'
    for (String carro : carros) {
        System.out.println("Carro: " + carro);
    }

### Aplicando o Tema FlatLaf no Código Java Swing

Para que a biblioteca `flatlaf.jar` que adicionamos à pasta `lib` realmente altere o visual da janela JFrame ao rodar a aplicação, adicionamos a seguinte linha de instrução logo no início do método `main`:

    import com.formdev.flatlaf.FlatDarkLaf;

    public static void main(String[] args) {
        try {
            // Ativa o tema escuro moderno do FlatLaf na interface Swing
            FlatDarkLaf.setup();
        } catch (Exception e) {
            e.printStackTrace();
        }

        // Inicializa a janela JFrame
        Main frame = new Main();
        frame.setVisible(true);
    }

## Resumo Relâmpago

1. Arrays são estruturas de dados indexadas e de tamanho fixo alocadas na memória.
2. Todo array em Java inicia seu primeiro elemento no índice 0 e vai até o índice `length - 1`.
3. O atributo `.length` informa o número total de posições de um array estático.
4. O método `Math.random()` gera decimais entre `0.0` e `0.999...` e exige conversão explícita `(int)`.
5. O ArrayList é uma coleção dinâmica que ajusta seu tamanho automaticamente ao adicionar elementos.
6. Em um ArrayList, utilizamos o método `.add()` para inserir e `.get(index)` para recuperar dados.
7. O método `.size()` retorna a quantidade atual de elementos presentes em um ArrayList.
8. Janelas gráficas em Java utilizam a classe JFrame pertencente à biblioteca Java Swing.
9. O WindowBuilder é um construtor visual para arrastar e configurar componentes de interface gráfica.
10. A biblioteca `flatlaf.jar` é adicionada ao Build Path para aplicar um visual moderno (Look & Feel) ao Swing.

## Guia Rápido de Memorização

### Sintaxe de Arrays vs. ArrayList

    // ARRAY ESTÁTICO
    String[] vetor = new String[5];        // Criação com tamanho fixo
    String[] nomes = {"A", "B", "C"};      // Inicialização direta
    int tam = nomes.length;                // Tamanho
    String item = nomes[0];                // Leitura

    // ARRAYLIST DINÂMICO
    ArrayList<String> lista = new ArrayList<>(); // Criação
    lista.add("A");                              // Inserção
    int tam = lista.size();                      // Tamanho
    String item = lista.get(0);                  // Leitura

---

# Integrando Java com MySQL via JDBC e Indicador de Status Visual no Java Swing (Projeto BL-PDV)

---

## Visão Geral

Nesta aula, dei um dos passos mais importantes no desenvolvimento do sistema BL-PDV: integrei a aplicação Java Swing a um banco de dados relacional MySQL através do **JDBC (Java Database Connectivity)**.

Para realizar essa ponte entre o código Java e o banco de dados, utilizei o driver MySQL Connector/J 8.4.0, adicionando-o à pasta `lib` e ao Build Path do projeto.

Em seguida, desenvolvi as seguintes etapas:

- Criei o banco de dados `blpdv` e a tabela `fornecedores` no MySQL Workbench.
- Desenvolvi a classe `Database.java` com métodos para estabelecer a conexão e testar a disponibilidade do banco de dados.
- Construí visualmente no WindowBuilder um rodapé dinâmico no `Main.java`, utilizando ícones, labels e um indicador colorido (`•`) que altera sua cor para verde (conectado) ou vermelho (desconectado) ao iniciar o sistema.
- Iniciei a montagem do cabeçalho adicionando os componentes visuais para exibir a data (`lblCalendario` e `lblData`).

---

## Entendendo o Conceito

### JDBC e Funcionamento da Conexão com MySQL

O **JDBC (Java Database Connectivity)** é a API padrão do Java para executar instruções SQL e integrar aplicações com bancos de dados relacionais.

Como o Java precisa de um mecanismo específico para se comunicar com cada banco de dados, utilizamos um driver JDBC fornecido pelo fabricante.

Neste projeto, foi utilizado o arquivo:

    mysql-connector-j-8.4.0.jar

Esse driver permite que a aplicação Java estabeleça a comunicação com o MySQL.

### Analogia da Tomada e do Adaptador

Imagine que o seu código Java é um aparelho eletrônico fabricado no padrão brasileiro e o MySQL é uma tomada de parede do modelo europeu.

- **Java:** é o aparelho que precisa receber energia.
- **JDBC:** é a interface padronizada que permite ao Java trabalhar com bancos de dados.
- **Driver JDBC:** funciona como o adaptador que permite a comunicação com o MySQL.
- **MySQL:** é o banco de dados que recebe e processa as solicitações.

O arquivo `.jar` do driver fornece os recursos necessários para estabelecer essa comunicação.

### O Indicador Visual de Status da Conexão

Em sistemas comerciais de Ponto de Venda (PDV), o operador precisa saber rapidamente se o sistema consegue se comunicar com o banco de dados.

Se o banco estiver operacional, o método `testarConexao()` tenta estabelecer uma conexão, fecha-a em seguida e retorna `true`.

A interface apresenta:

- Texto: `MySQL Conectado`.
- Indicador: ponto verde.

Caso a conexão falhe, o método retorna `false` e a interface apresenta:

- Texto: `MySQL Desconectado`.
- Indicador: ponto vermelho.

**Importante:** neste projeto, o teste é realizado quando a janela é inicializada. Para acompanhar mudanças de conexão em tempo real, seria necessário executar novas verificações periodicamente ou antes das operações que dependem do banco.

---

## Conceitos Fundamentais

### As Principais Classes e Interfaces do JDBC

| Classe ou Interface | Função |
|---|---|
| `DriverManager` | Gerencia os drivers disponíveis e solicita a abertura de conexões. |
| `Connection` | Representa uma conexão ativa com o banco de dados. |
| `Statement` | Permite executar comandos SQL. |
| `PreparedStatement` | Permite executar comandos SQL parametrizados. |
| `ResultSet` | Armazena os resultados retornados por uma consulta `SELECT`. |

### URL de Conexão JDBC

A URL de conexão especifica o protocolo, o servidor e o nome do banco de dados.

Exemplo:

    jdbc:mysql://localhost/blpdv

Partes da URL:

- `jdbc:mysql://`: identifica a conexão JDBC utilizando o driver MySQL.
- `localhost`: indica que o servidor MySQL está na própria máquina.
- `blpdv`: nome do banco de dados criado no MySQL Workbench.

Se o MySQL estiver em outro computador, será necessário substituir `localhost` pelo endereço do servidor correspondente.

### Absolute Layout no WindowBuilder (`setLayout(null)`)

Para posicionar componentes no rodapé e no cabeçalho com coordenadas específicas, utilizamos o **Absolute Layout**.

No código Java Swing, ele pode ser definido assim:

    contentPane.setLayout(null);

Com esse layout, podemos configurar manualmente a posição e o tamanho de cada componente utilizando `setBounds()`.

Exemplo:

    lblStatus.setBounds(165, 533, 15, 18);

Os parâmetros representam:

    setBounds(x, y, largura, altura)

- `x`: posição horizontal.
- `y`: posição vertical.
- `largura`: largura do componente.
- `altura`: altura do componente.

**Atenção:** o posicionamento absoluto facilita a montagem visual com coordenadas fixas, mas exige cuidado com diferentes resoluções e tamanhos de tela.

---

## Código / Exemplos Práticos

### Arquivo 1: Script de Criação do Banco no MySQL Workbench (`script_blpdv.sql`)

    -- Criação do Banco de Dados com suporte a caracteres acentuados
    CREATE DATABASE blpdv
    DEFAULT CHARACTER SET utf8
    DEFAULT COLLATE utf8_general_ci;

    -- Seleciona o banco de dados
    USE blpdv;

    -- Criação da tabela de Fornecedores
    CREATE TABLE fornecedores (
        idFornecedor INT AUTO_INCREMENT,
        nome VARCHAR(50) NOT NULL,
        fone VARCHAR(20) NOT NULL,
        email VARCHAR(50),
        site VARCHAR(100),
        PRIMARY KEY (idFornecedor)
    ) DEFAULT CHARSET = utf8;

### Explicação do Script SQL

**`CREATE DATABASE blpdv`**

Cria o banco de dados chamado `blpdv`.

**`DEFAULT CHARACTER SET utf8`**

Define a codificação de caracteres utilizada pelo banco.

**`DEFAULT COLLATE utf8_general_ci`**

Define as regras de comparação e ordenação de textos.

**`USE blpdv`**

Seleciona o banco de dados que receberá os comandos seguintes.

**`CREATE TABLE fornecedores`**

Cria a tabela que armazenará os dados dos fornecedores.

| Campo | Tipo | Função |
|---|---|---|
| `idFornecedor` | `INT AUTO_INCREMENT` | Identificador numérico gerado automaticamente. |
| `nome` | `VARCHAR(50)` | Armazena o nome do fornecedor. |
| `fone` | `VARCHAR(20)` | Armazena o telefone. |
| `email` | `VARCHAR(50)` | Armazena o e-mail. |
| `site` | `VARCHAR(100)` | Armazena o endereço do site. |

O campo `idFornecedor` é a chave primária da tabela.

O atributo `NOT NULL` indica que o campo precisa receber um valor.

---

### Arquivo 2: Classe de Conexão e Teste de Status (`Database.java`)

Pacote utilizado: `database`.

    package database;

    import java.sql.Connection;
    import java.sql.DriverManager;

    /**
     * Classe responsável pelo gerenciamento da conexão
     * com o banco de dados MySQL.
     *
     * @author Bruss Loza
     */
    public class Database {

        // Informações de acesso ao banco de dados MySQL
        private String driver = "com.mysql.cj.jdbc.Driver";
        private String url = "jdbc:mysql://localhost/blpdv";
        private String user = "root";
        private String password = "";

        /**
         * Estabelece e retorna uma conexão ativa com o banco de dados.
         *
         * @return Objeto Connection ou null em caso de falha
         */
        public Connection conectar() {
            try {
                // Carrega a classe do Driver JDBC do MySQL
                Class.forName(driver);

                // Solicita a conexão ao DriverManager
                return DriverManager.getConnection(
                    url,
                    user,
                    password
                );

            } catch (Exception e) {
                System.err.println(
                    "Erro ao conectar ao banco: " + e.getMessage()
                );

                return null;
            }
        }

        /**
         * Método utilitário para testar o status da conexão
         * sem manter o canal aberto.
         *
         * @return true se o banco estiver acessível;
         *         false caso contrário.
         */
        public boolean testarConexao() {

            Connection con = conectar();

            if (con == null) {
                return false;
            }

            try {
                // Fecha a conexão de teste imediatamente
                con.close();

                return true;

            } catch (Exception e) {
                System.err.println(
                    "Erro ao fechar conexão de teste: "
                    + e.getMessage()
                );

                return false;
            }
        }
    }

### Entendendo a Classe `Database.java`

A classe `Database` centraliza as configurações e os métodos responsáveis pela comunicação entre Java e MySQL.

#### Atributos de Conexão

    private String driver = "com.mysql.cj.jdbc.Driver";
    private String url = "jdbc:mysql://localhost/blpdv";
    private String user = "root";
    private String password = "";

Esses atributos armazenam as informações utilizadas na conexão.

- `driver`: nome da classe do driver MySQL.
- `url`: endereço do banco de dados.
- `user`: usuário utilizado na autenticação.
- `password`: senha desse usuário.

**Observação:** a senha vazia do exemplo só funcionará se o usuário MySQL estiver realmente configurado dessa maneira. Em outros ambientes, utilize as credenciais corretas e evite armazenar senhas diretamente no código-fonte.

#### Método `conectar()`

    public Connection conectar() {
        try {
            Class.forName(driver);

            return DriverManager.getConnection(
                url,
                user,
                password
            );

        } catch (Exception e) {
            System.err.println(
                "Erro ao conectar ao banco: " + e.getMessage()
            );

            return null;
        }
    }

Esse método tenta estabelecer uma conexão com o MySQL.

Se a conexão funcionar, retorna um objeto `Connection`.

Se ocorrer uma falha, exibe uma mensagem de erro e retorna `null`.

#### Método `testarConexao()`

    public boolean testarConexao() {

        Connection con = conectar();

        if (con == null) {
            return false;
        }

        try {
            con.close();
            return true;

        } catch (Exception e) {
            return false;
        }
    }

O método verifica se é possível estabelecer uma conexão.

Fluxo da execução:

1. Chama `conectar()`.
2. Verifica se a conexão retornou `null`.
3. Se não existir conexão, retorna `false`.
4. Se existir conexão, tenta fechá-la.
5. Se o fechamento funcionar, retorna `true`.

Fechar a conexão de teste é importante para evitar o desperdício de recursos.

---

### Arquivo 3: Interface Principal com Status Visual (`Main.java`)

Pacote utilizado: `view`.

    package view;

    import java.awt.Color;
    import java.awt.EventQueue;
    import java.awt.Font;
    import java.awt.Toolkit;

    import javax.swing.ImageIcon;
    import javax.swing.JFrame;
    import javax.swing.JLabel;
    import javax.swing.JPanel;
    import javax.swing.SwingConstants;
    import javax.swing.border.EmptyBorder;

    import com.formdev.flatlaf.FlatLightLaf;

    import database.Database;

    /**
     * Janela principal da aplicação BL-PDV.
     */
    public class Main extends JFrame {

        private static final long serialVersionUID = 1L;

        private JPanel contentPane;

        // Objeto responsável pela conexão com o banco de dados
        private Database db = new Database();

        /**
         * Ponto de entrada do programa.
         */
        public static void main(String[] args) {

            // Aplica o visual moderno do Swing via FlatLaf
            FlatLightLaf.setup();

            EventQueue.invokeLater(new Runnable() {
                public void run() {
                    try {
                        Main frame = new Main();
                        frame.setVisible(true);

                    } catch (Exception e) {
                        e.printStackTrace();
                    }
                }
            });
        }

        /**
         * Construtor do Frame Principal.
         */
        public Main() {

            // Configurações globais da janela principal
            setTitle("BL-PDV");

            setIconImage(
                Toolkit.getDefaultToolkit().getImage(
                    Main.class.getResource("/img/blpvd.png")
                )
            );

            setResizable(false);
            setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            setBounds(100, 100, 800, 600);

            // Painel de conteúdo com layout absoluto
            contentPane = new JPanel();
            contentPane.setBorder(
                new EmptyBorder(5, 5, 5, 5)
            );

            setContentPane(contentPane);
            contentPane.setLayout(null);

            // --- RODAPÉ: COMPONENTES DE STATUS DO BANCO DE DADOS ---

            // Ícone do banco de dados (16x16)
            JLabel lblDataBase = new JLabel("");

            lblDataBase.setIcon(
                new ImageIcon(
                    Main.class.getResource("/img/banco.png")
                )
            );

            lblDataBase.setBounds(10, 530, 16, 23);
            contentPane.add(lblDataBase);

            // Label de texto para o status da conexão
            JLabel lblMysql = new JLabel("");

            lblMysql.setFont(
                new Font("Tahoma", Font.PLAIN, 11)
            );

            lblMysql.setBounds(32, 533, 130, 18);
            contentPane.add(lblMysql);

            // Ponto indicador colorido
            JLabel lblStatus = new JLabel("•");

            lblStatus.setHorizontalAlignment(
                SwingConstants.CENTER
            );

            lblStatus.setFont(
                new Font("Tahoma", Font.BOLD, 20)
            );

            lblStatus.setBounds(165, 533, 15, 18);
            contentPane.add(lblStatus);

            // --- CABEÇALHO: COMPONENTES DE DATA E CALENDÁRIO ---

            // Ícone do calendário (24x24)
            JLabel lblCalendario = new JLabel("");

            lblCalendario.setIcon(
                new ImageIcon(
                    Main.class.getResource("/img/calendario.png")
                )
            );

            lblCalendario.setBounds(620, 15, 24, 24);
            contentPane.add(lblCalendario);

            // Label de texto para exibição da data
            JLabel lblData = new JLabel("");

            lblData.setFont(
                new Font("Tahoma", Font.PLAIN, 12)
            );

            lblData.setBounds(650, 18, 120, 18);
            contentPane.add(lblData);

            // --- TESTE DE CONEXÃO AO INICIALIZAR A JANELA ---

            if (db.testarConexao()) {

                System.out.println(
                    "Banco de Dados Conectado com Sucesso!"
                );

                lblMysql.setText("MySQL Conectado");

                // Verde
                lblStatus.setForeground(
                    new Color(0, 150, 0)
                );

            } else {

                System.err.println(
                    "Erro ao Conectar com o Banco de Dados!"
                );

                lblMysql.setText("MySQL Desconectado");

                // Vermelho
                lblStatus.setForeground(Color.RED);
            }
        }
    }

---

## Desmontando o Código

### 1. Desmontando a Classe `Database.java`

Trecho responsável por carregar o driver e estabelecer a conexão:

    Class.forName(driver);

    return DriverManager.getConnection(
        url,
        user,
        password
    );

#### `Class.forName(driver)`

Carrega a classe do driver JDBC do MySQL.

O nome utilizado é:

    com.mysql.cj.jdbc.Driver

Isso exige que o driver esteja disponível no classpath do projeto.

Em versões modernas do JDBC, o carregamento explícito com `Class.forName()` geralmente não é necessário quando o driver está corretamente disponível, mas foi mantido neste projeto para demonstrar o funcionamento da conexão.

#### `DriverManager.getConnection(...)`

Solicita ao gerenciador JDBC a abertura da conexão com o banco de dados.

Utiliza três informações:

- URL do banco.
- Nome do usuário.
- Senha do usuário.

Se a conexão falhar, poderá ocorrer uma exceção, por exemplo, se o servidor estiver indisponível, as credenciais estiverem incorretas ou o banco de dados não existir.

### 2. Desmontando o Teste de Conexão (`testarConexao()`)

    public boolean testarConexao() {

        Connection con = conectar();

        if (con == null) {
            return false;
        }

        try {
            con.close();
            return true;

        } catch (Exception e) {
            return false;
        }
    }

**`Connection con = conectar();`**

Chama o método responsável por tentar estabelecer a conexão.

**`if (con == null)`**

Se não houver uma conexão válida, o método retorna `false`.

**`con.close()`**

Fecha a conexão de teste imediatamente.

Isso é importante porque manter conexões abertas desnecessariamente pode consumir recursos do MySQL e provocar problemas de gerenciamento de conexões.

**`return true`**

Indica que a conexão foi estabelecida e o fechamento ocorreu sem erro.

### 3. Desmontando a Troca Dinâmica de Cores no Swing

Trecho utilizado na classe `Main.java`:

    if (db.testarConexao()) {

        lblMysql.setText("MySQL Conectado");

        lblStatus.setForeground(
            new Color(0, 150, 0)
        );

    } else {

        lblMysql.setText("MySQL Desconectado");

        lblStatus.setForeground(Color.RED);
    }

#### `lblMysql.setText(...)`

Altera o texto exibido na interface durante a execução.

#### `lblStatus.setForeground(...)`

Altera a cor do caractere `•`.

- `new Color(0, 150, 0)`: cria um tom de verde.
- `Color.RED`: utiliza a cor vermelha.

O ponto funciona como um indicador visual simples do resultado do teste de conexão.

---

## Passo a Passo

### Passo a Passo 1: Download e Importação do Driver MySQL no Eclipse

1. Acesse o site oficial do MySQL e procure pela opção **Connector/J**.
2. Selecione a versão `8.4.0` e a plataforma independente (*Platform Independent*).
3. Baixe o arquivo compactado `.zip`.
4. Extraia o pacote e localize o arquivo `mysql-connector-j-8.4.0.jar`.
5. No Eclipse, abra a estrutura do projeto `blpvd`.
6. Arraste o arquivo `mysql-connector-j-8.4.0.jar` para dentro da pasta `lib`.
7. Clique com o botão direito no arquivo `.jar`.
8. Selecione `Build Path ➔ Add to Build Path`.

O driver ficará disponível para o projeto Java.

### Passo a Passo 2: Construção da Base no MySQL Workbench

1. Abra o MySQL Workbench.
2. Conecte-se à sua instância local do MySQL, por exemplo, `Local instance 3306`.
3. Abra uma nova aba de consulta (*Query*).
4. Execute o script SQL abaixo:

    CREATE DATABASE blpdv DEFAULT CHARACTER SET utf8;

    USE blpdv;

    CREATE TABLE fornecedores (
        idFornecedor INT AUTO_INCREMENT PRIMARY KEY,
        nome VARCHAR(50) NOT NULL,
        fone VARCHAR(20) NOT NULL,
        email VARCHAR(50),
        site VARCHAR(100)
    );

5. Execute as instruções.
6. Confirme a criação do banco no painel **Schemas**.

### Passo a Passo 3: Desenhando o Rodapé de Status no WindowBuilder

No Eclipse, abra a classe `Main.java` e alterne para a aba **Design**.

Clique no `contentPane`, vá até a aba **Properties**, selecione **Layout** e configure o layout absoluto (*Absolute Layout* ou `null`).

#### Ícone do Banco

1. Na paleta de componentes, selecione `JLabel`.
2. Clique na região inferior esquerda da janela.
3. Na propriedade `variable`, renomeie o componente para `lblDataBase`.
4. Na propriedade `icon`, selecione a imagem `banco.png` (16x16) da pasta `img`.
5. Deixe o texto do label vazio.

#### Legenda do Banco

1. Insira uma nova `JLabel` ao lado do ícone.
2. Na propriedade `variable`, utilize `lblMysql`.
3. Deixe o texto vazio no modo Design.

#### Ponto de Status

1. Insira uma terceira `JLabel` ao lado da legenda.
2. Na propriedade `variable`, utilize `lblStatus`.
3. Na propriedade `text`, digite o caractere `•`.
4. Altere a fonte para `Tahoma`, estilo `Bold`, tamanho `20`.
5. Configure o alinhamento horizontal para `Center`.

#### Salvamento

Salve o arquivo com `Ctrl + S` e alterne para a aba **Source** para conferir o código e as condicionais.

---

## Tabelas Comparativas

### Resumo das Ferramentas da Arquitetura JDBC

| Componente JDBC | Função na Aplicação | Arquivo / Classe Utilizada |
|---|---|---|
| Driver JDBC | Biblioteca que permite a comunicação do Java com o MySQL. | `mysql-connector-j-8.4.0.jar` |
| Driver Class Name | Nome da classe do driver. | `com.mysql.cj.jdbc.Driver` |
| Connection String (URL) | Endereço do servidor e nome do banco. | `jdbc:mysql://localhost/blpdv` |
| `Connection` | Representa a sessão ativa com o MySQL. | `java.sql.Connection` |
| `DriverManager` | Gerencia a abertura de conexões JDBC. | `java.sql.DriverManager` |
| `Statement` | Executa instruções SQL. | `java.sql.Statement` |
| `PreparedStatement` | Executa instruções SQL parametrizadas. | `java.sql.PreparedStatement` |
| `ResultSet` | Armazena os resultados de consultas SQL. | `java.sql.ResultSet` |

### Estados do Indicador de Conexão na Interface Swing

| Condição | Retorno de `testarConexao()` | Texto em `lblMysql` | Cor de `lblStatus` |
|---|---|---|---|
| MySQL acessível | `true` | `MySQL Conectado` | Verde (`#009600`) |
| MySQL parado ou credenciais incorretas | `false` | `MySQL Desconectado` | Vermelho (`Color.RED`) |

---

## Erros Comuns e Cuidados

### 1. Erro `ClassNotFoundException: com.mysql.cj.jdbc.Driver`

Ocorre quando o Java não consegue localizar a classe do driver MySQL.

**Possível causa:** o arquivo `.jar` não foi adicionado corretamente ao Build Path.

**Solução:**

1. Verifique se o arquivo `mysql-connector-j-8.4.0.jar` está dentro da pasta `lib`.
2. Confirme se ele foi adicionado ao Build Path.
3. Confira se a classe do driver está escrita corretamente.

### 2. Erro de Texto Cortado na `JLabel` do Swing (`setBounds`)

Ao alterar o texto de `lblMysql` de vazio para `MySQL Desconectado`, a palavra poderá ficar cortada se a largura configurada for muito pequena.

Exemplo de configuração inadequada:

    lblMysql.setBounds(32, 533, 26, 18);

Configuração utilizada no projeto:

    lblMysql.setBounds(32, 533, 130, 18);

**Solução:** aumente a largura do componente conforme o tamanho do texto que será exibido.

### 3. Esquecer de Criar o Banco no MySQL Workbench

Se a classe `Database.java` tentar se conectar a:

    jdbc:mysql://localhost/blpdv

e o banco `blpdv` não existir, o MySQL poderá retornar um erro semelhante a:

    Unknown database 'blpdv'

**Solução:** execute o comando abaixo antes de testar a aplicação:

    CREATE DATABASE blpdv;

### 4. Esquecer de Adicionar as Imagens ao Projeto

A interface utiliza imagens armazenadas em caminhos como:

    /img/blpvd.png
    /img/banco.png
    /img/calendario.png

Se os arquivos estiverem ausentes ou os caminhos estiverem incorretos, os ícones poderão não aparecer.

**Solução:** confirme a existência dos arquivos e verifique se estão disponíveis no classpath do projeto.

### 5. Confundir o Teste de Conexão com uma Operação de Banco de Dados

O método `testarConexao()` apenas verifica se consegue estabelecer uma conexão e fechá-la.

Ele não executa consultas na tabela `fornecedores` nem valida se todos os comandos SQL do sistema funcionarão corretamente.

---

## Conteúdo Complementar e Aprofundamento

### Exibindo a Data Atual Dinamicamente no Cabeçalho (`lblData`)

Para preencher a `lblData` junto com o ícone do calendário, podemos utilizar as classes da API `java.time`.

Adicione os imports:

    import java.time.LocalDateTime;
    import java.time.format.DateTimeFormatter;

Dentro do construtor de `Main.java`, depois de criar a `lblData`, adicione:

    LocalDateTime hoje = LocalDateTime.now();

    DateTimeFormatter formatoData =
        DateTimeFormatter.ofPattern("dd/MM/yyyy");

    // Atualiza a Label da data criada no WindowBuilder
    lblData.setText(hoje.format(formatoData));

O método `LocalDateTime.now()` obtém a data e a hora atuais do sistema.

O `DateTimeFormatter` define como a data será exibida.

O resultado terá um formato semelhante a:

    26/10/2026

### Melhorando o Gerenciamento de Recursos JDBC

Uma forma recomendada de trabalhar com conexões é utilizar `try-with-resources`, que fecha automaticamente os recursos quando o bloco termina.

Exemplo:

    try (Connection con = DriverManager.getConnection(
            url,
            user,
            password
    )) {
        System.out.println("Conexão estabelecida com sucesso!");

    } catch (Exception e) {
        System.err.println(
            "Erro ao conectar: " + e.getMessage()
        );
    }

Essa abordagem reduz o risco de manter conexões abertas por engano.

### Observação sobre o Layout Absoluto

O código utiliza:

    contentPane.setLayout(null);

Nesse caso, a posição de cada componente é determinada manualmente por `setBounds()`.

A abordagem é simples para aprender posicionamento visual, mas layouts como `BorderLayout`, `GridLayout` e `GroupLayout` podem facilitar a adaptação da interface a diferentes resoluções.

---

## Resumo Relâmpago

1. O JDBC possibilita a integração entre aplicações Java e bancos de dados relacionais.
2. O driver `mysql-connector-j-8.4.0.jar` precisa estar disponível no projeto e no Build Path.
3. A URL `jdbc:mysql://localhost/blpdv` identifica o servidor local e o banco de dados utilizado.
4. `Class.forName()` pode ser utilizado para carregar explicitamente a classe do driver JDBC.
5. `DriverManager.getConnection()` tenta estabelecer a conexão com o MySQL.
6. A interface `Connection` representa a conexão ativa com o banco de dados.
7. O método `testarConexao()` abre uma conexão de teste e tenta fechá-la antes de retornar o resultado.
8. O layout absoluto permite posicionar componentes com coordenadas definidas em `setBounds()`.
9. Componentes `JLabel` podem exibir imagens, textos e indicadores visuais.
10. A cor do indicador `•` muda conforme o resultado da verificação de conexão.
11. A classe `FlatLightLaf` aplica um tema visual moderno à interface Swing.
12. A classe `DateTimeFormatter` permite formatar a data exibida no cabeçalho.
13. É importante fechar conexões JDBC para evitar o consumo desnecessário de recursos.
14. O caminho das imagens precisa corresponder à organização dos arquivos disponíveis no projeto.

---

## Guia Rápido de Memorização

### Estrutura Básica de Conexão JDBC

    Class.forName("com.mysql.cj.jdbc.Driver");

    Connection con = DriverManager.getConnection(
        "jdbc:mysql://localhost/blpdv",
        "root",
        ""
    );

### Script Básico de Banco MySQL

    CREATE DATABASE blpdv DEFAULT CHARACTER SET utf8;

    USE blpdv;

    CREATE TABLE fornecedores (
        idFornecedor INT AUTO_INCREMENT PRIMARY KEY,
        nome VARCHAR(50) NOT NULL,
        fone VARCHAR(20) NOT NULL,
        email VARCHAR(50),
        site VARCHAR(100)
    );

### Teste Visual de Conexão

    if (db.testarConexao()) {
        lblMysql.setText("MySQL Conectado");
        lblStatus.setForeground(new Color(0, 150, 0));

    } else {
        lblMysql.setText("MySQL Desconectado");
        lblStatus.setForeground(Color.RED);
    }

### Formatação da Data

    LocalDateTime hoje = LocalDateTime.now();

    DateTimeFormatter formatoData =
        DateTimeFormatter.ofPattern("dd/MM/yyyy");

    lblData.setText(hoje.format(formatoData));

### Fórmula Mental para Memorizar

    DRIVER JDBC
        ↓
    URL + USUÁRIO + SENHA
        ↓
    DRIVER MANAGER
        ↓
    CONNECTION
        ↓
    TESTE DE CONEXÃO
        ↓
    INDICADOR VISUAL NO SWING

**Driver JDBC:** permite a comunicação com o MySQL.

**URL:** informa o endereço do banco de dados.

**DriverManager:** solicita a abertura da conexão.

**Connection:** representa a sessão com o banco.

**testarConexao():** verifica se a conexão pode ser estabelecida e fechada.

**JLabel:** exibe texto, imagens e o indicador de status.

**FlatLaf:** altera o visual dos componentes Swing.

**DateTimeFormatter:** formata a data exibida na interface.

---

# Painel Lateral de Navegação, Refatoração de Escopo e Janelas Secundárias com JDialog (Projeto BL-PDV)

---

## Visão Geral

Nesta aula, continuei a evolução da interface gráfica do sistema BL-PDV, avançando na organização estrutural e no design visual do programa.

Três grandes frentes foram trabalhadas nesta etapa:

1. **Refatoração do Escopo de Variáveis e Método Dinâmico de Data:** Promovi a variável `lblData` de variável local para atributo de classe (`private JLabel lblData`). Isso me permitiu criar o método modular `atualizarData()`, que obtém a data atual do sistema operacional via `LocalDate` e `DateTimeFormatter` e preenche o cabeçalho dinamicamente.

2. **Construção do Painel Lateral (`panelLateral`):** Utilizei um `JPanel` com layout absoluto para criar uma barra vertical de navegação. Adicionei a logo do sistema, os títulos (`BL-PDV` e `Sistema de PDV`), botões estilizados (`btnFornecedores` e `btnSobre`) e linhas divisórias de separação.

3. **Criação de Janelas Secundárias com JDialog (`Sobre.java`):** Aprendi a criar janelas de diálogo independentes usando a classe `JDialog`. Modelei uma tela de informações sobre o sistema contendo logotipo, autor, versão e descrição simplificada do software.

---

## Entendendo o Conceito

### Escopo de Variáveis em Interfaces Gráficas (Local vs. Atributo)

Quando um componente visual, como um `JLabel` ou `JTextField`, é declarado dentro do construtor, ele é uma variável local. Isso significa que ele só pode ser acessado diretamente dentro do escopo em que foi declarado.

Se tentarmos criar um método fora do construtor, como `atualizarData()`, para modificar o texto desse rótulo, o Java não encontrará a variável se ela existir apenas dentro do construtor.

Para resolver isso, promovemos a variável a um **atributo de classe**:

    private JLabel lblData;

Assim, o componente passa a ser um campo acessível pelos métodos da própria classe.

### Exemplo Visual do Escopo

    +-------------------------------------------------------------------+
    |                        CLASSE Main (JFrame)                       |
    |                                                                   |
    |  [ Atributos da Classe ]                                          |
    |  private JLabel lblData;  <--- Acessível pelos métodos da classe  |
    |                                                                   |
    |  public Main() {                                                  |
    |      lblData = new JLabel("");                                    |
    |      atualizarData();  <----------------------+                   |
    |  }                                            |                   |
    |                                               | Chamada           |
    |  private void atualizarData() {               |                   |
    |      lblData.setText(...);  <-----------------+                   |
    |  }                                                                |
    +-------------------------------------------------------------------+

### JFrame vs. JDialog

**JFrame — Janela Principal**

É a janela principal da aplicação. Possui barra de título e pode apresentar botões de minimizar, maximizar e fechar. Representa a tela principal do sistema.

**JDialog — Janela de Diálogo ou Secundária**

É uma janela auxiliar projetada para exibir mensagens, confirmações, avisos ou formulários curtos.

Pode ser configurada como modal, impedindo a interação com a janela principal enquanto estiver aberta.

### Analogia da Casa e da Janela Pop-up

O `JFrame` é a estrutura da sua casa inteira, representando a tela do PDV onde as vendas acontecem.

O `JDialog` é como um aviso de recado apresentado na porta de entrada, representando a tela "Sobre" ou uma caixa de confirmação de exclusão.

Ele aparece para apresentar uma informação específica e depois é fechado, liberando os recursos associados à janela por meio de `dispose()`.

---

## Conceitos Fundamentais

### Promoção de Escopo de Componentes

Sempre que um componente Swing precisar ter seu valor alterado dinamicamente durante a execução, seja por eventos de botão, banco de dados ou relógios, ele deve ser declarado como atributo de instância no topo da classe.

Exemplo:

    public class Main extends JFrame {

        private JLabel lblData;

        public Main() {
            lblData = new JLabel("");
        }

        private void atualizarData() {
            lblData.setText("...");
        }
    }

Dessa maneira, tanto o construtor quanto o método `atualizarData()` conseguem acessar o componente.

### O Atributo `borderPainted(false)` em JButton

Por padrão, o Swing desenha uma borda nos botões.

Para criar botões com design plano (*flat design*), definimos a propriedade `borderPainted` como `false`.

Exemplo:

    JButton btnSobre = new JButton("Sobre");
    btnSobre.setBorderPainted(false);

O botão deixa de desenhar a borda padrão, permitindo uma aparência visual mais simples.

### A Classe JDialog

A classe `JDialog`, pertencente ao pacote `javax.swing`, é especializada na criação de janelas secundárias.

Uma configuração importante é:

    setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);

Essa configuração fecha e descarta a janela de diálogo sem encerrar a aplicação principal.

Outra configuração importante é:

    setModal(true);

Ela impede a interação com a janela principal enquanto o diálogo estiver aberto.

---

## Código / Exemplos Práticos

### Arquivo 1: Classe Principal com Painel Lateral e Data (`Main.java`)

Pacote utilizado: `view`.

```java
package view;

import java.awt.Color;
import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingConstants;
import javax.swing.border.EmptyBorder;

import com.formdev.flatlaf.FlatLightLaf;
import database.Database;

/**
 * Janela Principal da Aplicação BL-PDV contendo Menu Lateral e Data Dinâmica.
 *
 * @author Bruss Loza
 */
public class Main extends JFrame {

    private static final long serialVersionUID = 1L;
    private JPanel contentPane;

    // ATRIBUTO PROMOVIDO: Acessível por métodos fora do construtor
    private JLabel lblData;

    // Objeto para manipulação e testes do Banco de Dados
    Database db = new Database();

    /**
     * Execução principal do programa.
     */
    public static void main(String[] args) {

        // Aplica o tema moderno do FlatLaf
        FlatLightLaf.setup();

        EventQueue.invokeLater(new Runnable() {
            public void run() {
                try {
                    Main frame = new Main();
                    frame.setVisible(true);

                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }

    /**
     * Construtor da janela principal.
     */
    public Main() {

        setTitle("BL-PDV");

        setIconImage(
            Toolkit.getDefaultToolkit().getImage(
                Main.class.getResource("/img/blpvd.png")
            )
        );

        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);
        contentPane.setBorder(new EmptyBorder(5, 5, 5, 5));

        setContentPane(contentPane);
        contentPane.setLayout(null);

        // --- PAINEL LATERAL (MENU DE NAVEGAÇÃO) ---

        JPanel panelLateral = new JPanel();
        panelLateral.setBackground(new Color(40, 45, 60));
        panelLateral.setBounds(0, 0, 196, 538);

        contentPane.add(panelLateral);
        panelLateral.setLayout(null);

        // Logo (Carrinho de Compras)
        JLabel lblLogo = new JLabel("");

        lblLogo.setIcon(
            new ImageIcon(
                Main.class.getResource("/img/carrinho.png")
            )
        );

        lblLogo.setBounds(10, 11, 48, 48);
        panelLateral.add(lblLogo);

        // Título BL-PDV
        JLabel lblBLPDV = new JLabel("BL-PDV");

        lblBLPDV.setForeground(Color.WHITE);
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 25));
        lblBLPDV.setBounds(65, 11, 120, 30);

        panelLateral.add(lblBLPDV);

        // Subtítulo
        JLabel lblSistema = new JLabel("Sistema de PDV");

        lblSistema.setForeground(Color.LIGHT_GRAY);
        lblSistema.setFont(new Font("Arial", Font.PLAIN, 12));
        lblSistema.setBounds(65, 38, 120, 14);

        panelLateral.add(lblSistema);

        // Botão Fornecedores
        JButton btnFornecedores = new JButton("Fornecedores");

        btnFornecedores.setFont(
            new Font("Arial", Font.BOLD, 15)
        );

        btnFornecedores.setIcon(
            new ImageIcon(
                Main.class.getResource("/img/fornecedor.png")
            )
        );

        btnFornecedores.setBounds(10, 90, 176, 40);
        btnFornecedores.setBorderPainted(false);

        panelLateral.add(btnFornecedores);

        // Divisória decorativa
        JLabel lblDivisor = new JLabel("----------------------------------");

        lblDivisor.setForeground(Color.GRAY);
        lblDivisor.setBounds(10, 450, 176, 14);

        panelLateral.add(lblDivisor);

        // Botão Sobre
        JButton btnSobre = new JButton("Sobre");

        btnSobre.setFont(
            new Font("Arial", Font.BOLD, 15)
        );

        btnSobre.setIcon(
            new ImageIcon(
                Main.class.getResource("/img/sobre.png")
            )
        );

        btnSobre.setBounds(10, 475, 176, 40);
        btnSobre.setBorderPainted(false);

        panelLateral.add(btnSobre);

        // --- RODAPÉ: STATUS DO BANCO DE DADOS ---

        JLabel lblDataBase = new JLabel("");

        lblDataBase.setIcon(
            new ImageIcon(
                Main.class.getResource("/img/banco.png")
            )
        );

        lblDataBase.setBounds(206, 534, 20, 27);
        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");
        lblMysql.setBounds(231, 534, 130, 27);

        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");

        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(365, 534, 20, 27);

        contentPane.add(lblStatus);

        // --- CABEÇALHO: DATA DO SISTEMA ---

        JLabel lblCalendario = new JLabel("");

        lblCalendario.setIcon(
            new ImageIcon(
                Main.class.getResource("/img/calendario.png")
            )
        );

        lblCalendario.setBounds(676, 11, 24, 36);
        contentPane.add(lblCalendario);

        // Instanciação da Label de Data (promovida a atributo)
        lblData = new JLabel("");

        lblData.setFont(new Font("Tahoma", Font.BOLD, 12));
        lblData.setBounds(710, 11, 74, 36);

        contentPane.add(lblData);

        // Teste de conexão ao carregar a janela
        if (db.testarConexao()) {

            System.out.println("Banco Conectado");

            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);

        } else {

            System.out.println("Erro na Conexão");

            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);
        }

        // Atualiza a data exibida na interface
        atualizarData();
    }

    /**
     * Método responsável por obter a data do sistema
     * e formatá-la no componente lblData.
     */
    private void atualizarData() {

        DateTimeFormatter formatoData =
            DateTimeFormatter.ofPattern("dd/MM/yyyy");

        String data = LocalDate.now().format(formatoData);

        lblData.setText(data);
    }
}
```

---

### Arquivo 2: Janela de Diálogo "Sobre" (`Sobre.java`)

Pacote utilizado: `view`.

```java
package view;

import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;

import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.SwingConstants;

/**
 * Janela Secundária de Diálogo (JDialog)
 * exibindo informações do sistema.
 *
 * @author Bruss Loza
 */
public class Sobre extends JDialog {

    private static final long serialVersionUID = 1L;

    /**
     * Launch the application.
     */
    public static void main(String[] args) {

        EventQueue.invokeLater(new Runnable() {
            public void run() {
                try {
                    Sobre dialog = new Sobre();

                    dialog.setDefaultCloseOperation(
                        JDialog.DISPOSE_ON_CLOSE
                    );

                    dialog.setVisible(true);

                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }

    /**
     * Construtor da janela de diálogo Sobre.
     */
    public Sobre() {

        setTitle("Sobre");

        setIconImage(
            Toolkit.getDefaultToolkit().getImage(
                Sobre.class.getResource("/img/sobre.png")
            )
        );

        setModal(true);
        setResizable(false);
        setBounds(100, 100, 270, 370);

        getContentPane().setLayout(null);

        // Título
        JLabel lblBLPDV = new JLabel("BL-PDV");

        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 15));

        lblBLPDV.setHorizontalAlignment(
            SwingConstants.CENTER
        );

        lblBLPDV.setBounds(10, 20, 234, 25);

        getContentPane().add(lblBLPDV);

        // Descrição do sistema
        JLabel lblDescricao =
            new JLabel("Sistema para gestão em estoque e PDV");

        lblDescricao.setFont(
            new Font("Arial", Font.BOLD, 12)
        );

        lblDescricao.setHorizontalAlignment(
            SwingConstants.CENTER
        );

        lblDescricao.setBounds(10, 55, 234, 20);

        getContentPane().add(lblDescricao);

        // Autor
        JLabel lblAutor = new JLabel("Autor: Bruss Loza");

        lblAutor.setFont(
            new Font("Arial", Font.PLAIN, 12)
        );

        lblAutor.setBounds(20, 100, 200, 20);

        getContentPane().add(lblAutor);

        // Versão
        JLabel lblVersao = new JLabel("Versão 1.0");

        lblVersao.setFont(
            new Font("Arial", Font.PLAIN, 12)
        );

        lblVersao.setBounds(20, 130, 200, 20);

        getContentPane().add(lblVersao);
    }
}
```

---

## Desmontando o Código

### 1. Desmontando o Método `atualizarData()`

    private void atualizarData() {
        DateTimeFormatter formatoData =
            DateTimeFormatter.ofPattern("dd/MM/yyyy");

        String data = LocalDate.now().format(formatoData);

        lblData.setText(data);
    }

**`DateTimeFormatter.ofPattern("dd/MM/yyyy")`**

Cria uma máscara de exibição contendo dia com dois dígitos, mês com dois dígitos e ano com quatro dígitos, separados por barras.

**`LocalDate.now()`**

Captura a data atual do sistema operacional, sem informações de horário.

**`.format(formatoData)`**

Aplica a máscara e converte a data para uma `String` formatada.

Exemplo:

    28/10/2026

**`lblData.setText(data)`**

Altera o texto do componente `lblData`, que foi declarado como atributo de classe.

### 2. Desmontando a Janela `Sobre.java` (`JDialog`)

Trecho principal:

    public class Sobre extends JDialog {
        // ...
    }

**`extends JDialog`**

Indica que a classe `Sobre` herda os recursos de uma janela de diálogo do Swing.

**`setModal(true)`**

Faz com que a janela seja modal. Enquanto estiver aberta, o usuário não poderá interagir normalmente com a janela principal.

**`getContentPane().setLayout(null)`**

Aplica o layout absoluto à área de conteúdo do `JDialog`, permitindo posicionar os componentes com coordenadas específicas.

**`setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE)`**

Fecha e descarta a janela de diálogo sem encerrar toda a aplicação.

### 3. Desmontando o Painel Lateral (`panelLateral`)

    JPanel panelLateral = new JPanel();

    panelLateral.setBackground(new Color(40, 45, 60));
    panelLateral.setBounds(0, 0, 196, 538);

    contentPane.add(panelLateral);
    panelLateral.setLayout(null);

**`new JPanel()`**

Cria um painel para agrupar componentes visuais.

**`setBackground(new Color(40, 45, 60))`**

Define a cor de fundo personalizada do painel.

**`setBounds(0, 0, 196, 538)`**

Define sua posição e dimensões:

- X: `0`
- Y: `0`
- Largura: `196`
- Altura: `538`

**`contentPane.add(panelLateral)`**

Adiciona o painel à janela principal.

**`panelLateral.setLayout(null)`**

Permite definir manualmente a posição de cada componente dentro do painel.

### 4. Desmontando `borderPainted(false)`

    btnSobre.setBorderPainted(false);

Desativa o desenho da borda padrão do botão, ajudando a criar um visual mais simples e moderno.

### 5. Desmontando a Modalidade do `JDialog`

    setModal(true);

Essa configuração determina que o diálogo seja modal.

Na prática, quando a janela "Sobre" é aberta, o usuário precisa fechá-la antes de voltar a interagir normalmente com a janela principal.

---

## Passo a Passo

### Passo a Passo 1: Construindo o Painel Lateral (`panelLateral`) no WindowBuilder

1. No Eclipse, abra a classe `Main.java`.
2. Alterne para a aba **Design**.
3. Na paleta **Containers**, selecione `JPanel`.
4. Clique dentro do `contentPane` para inserir o painel.

#### Configuração do Painel

Na aba **Properties**:

- Em `variable`, renomeie para `panelLateral`.
- Em `bounds`, defina:
  - X = `0`
  - Y = `0`
  - Largura = `196`
  - Altura = `538`
- Em `background`, escolha uma cor de fundo escura, como RGB `40, 45, 60`.
- Em `layout`, altere para `absolute`.

#### Adicionando Elementos no Painel

1. Insira uma `JLabel` com a imagem `carrinho.png` e utilize a variável `lblLogo`.
2. Insira uma `JLabel` com o texto `BL-PDV`, fonte Arial, Bold, tamanho `25` e cor branca. Utilize `lblBLPDV`.
3. Insira uma `JLabel` com o texto `Sistema de PDV`, fonte Arial, Plain, tamanho `12` e cor cinza-claro. Utilize `lblSistema`.

#### Adicionando o Botão Fornecedores (`btnFornecedores`)

1. Selecione `JButton` na paleta.
2. Clique dentro do `panelLateral`.
3. Em `variable`, defina `btnFornecedores`.
4. Em `text`, digite `Fornecedores`.
5. Em `icon`, selecione a imagem `fornecedor.png` (32x32).
6. Abra as propriedades avançadas.
7. Defina `borderPainted` como `false`.

#### Adicionando a Divisória e o Botão Sobre (`btnSobre`)

1. Insira uma `JLabel` com uma sequência de traços, como `------------------`, próximo ao rodapé do painel.
2. Insira outro `JButton` abaixo da linha.
3. Em `text`, digite `Sobre`.
4. Em `icon`, selecione `sobre.png` (32x32).
5. Defina `borderPainted` como `false`.

---

### Passo a Passo 2: Criando a Janela JDialog (`Sobre.java`) no Eclipse

1. Clique com o botão direito no pacote `view`.
2. Selecione `New ➔ Other...`.
3. Expanda `WindowBuilder ➔ Swing Designer`.
4. Selecione `JDialog` e clique em `Next`.
5. Nomeie a classe como `Sobre`.
6. Clique em `Finish`.

#### Configurando a Janela no Modo Design

1. Abra `Sobre.java` na aba **Design**.
2. Selecione os botões padrão que o WindowBuilder cria na parte inferior, como `OK` e `Cancel`, e exclua-os.
3. Clique na estrutura `javax.swing.JDialog` no painel **Components**.
4. Defina o tamanho em `bounds` para `270 x 370`.
5. Na propriedade `title`, digite `Sobre`.
6. Na propriedade `iconImage`, selecione a imagem `sobre.png`.
7. Na propriedade `layout` do `getContentPane()`, escolha `absolute`.

#### Adicionando os Textos da Tela Sobre

Adicione os seguintes componentes:

- **`lblBLPDV`**:
  - Texto: `BL-PDV`
  - Alinhamento centralizado.
  - Fonte: Arial Bold, tamanho `15`.

- **`lblDescricao`**:
  - Texto: `Sistema para gestão em estoque e PDV`
  - Alinhamento centralizado.
  - Fonte: Arial Bold, tamanho `12`.

- **`lblAutor`**:
  - Texto: `Autor: Bruss Loza`
  - Fonte: Arial Plain, tamanho `12`.

- **`lblVersao`**:
  - Texto: `Versão 1.0`
  - Fonte: Arial Plain, tamanho `12`.

---

## Tabelas Comparativas

### JFrame vs. JDialog

| Característica | JFrame | JDialog |
|---|---|---|
| Tipo de Janela | Janela principal da aplicação. | Janela de diálogo ou secundária. |
| Comportamento no Fechamento | Pode usar `EXIT_ON_CLOSE` para encerrar a aplicação. | Pode usar `DISPOSE_ON_CLOSE` para fechar apenas o diálogo. |
| Modalidade | Não oferece modalidade de diálogo como `JDialog`. | Pode ser modal com `setModal(true)`. |
| Uso Típico | Tela de vendas do PDV, dashboard. | Tela "Sobre", avisos e formulários pop-up. |

### Variável Local vs. Atributo de Classe em GUIs

| Característica | Variável Local (Dentro do Construtor) | Atributo de Classe (`private`) |
|---|---|---|
| Declaração | `JLabel lblData = new JLabel("");` | `private JLabel lblData;` no topo da classe. |
| Escopo | Pode ser acessada diretamente apenas dentro do bloco onde foi declarada. | Pode ser acessada pelos métodos de instância da própria classe. |
| Acesso por Outros Métodos | Não pode ser acessada diretamente fora do escopo local. | Permite modificação dinâmica por métodos como `atualizarData()`. |

### Componentes do Painel Lateral

| Componente | Variável | Função |
|---|---|---|
| `JPanel` | `panelLateral` | Agrupa os componentes da navegação. |
| `JLabel` | `lblLogo` | Exibe a logo do sistema. |
| `JLabel` | `lblBLPDV` | Exibe o título BL-PDV. |
| `JLabel` | `lblSistema` | Exibe o subtítulo do sistema. |
| `JButton` | `btnFornecedores` | Representa a opção de fornecedores. |
| `JLabel` | `lblDivisor` | Cria uma divisória visual. |
| `JButton` | `btnSobre` | Representa a opção Sobre. |

---

## Erros Comuns e Cuidados

### 1. Tentar Acessar uma Label em Outro Método sem Promovê-la a Atributo

Se você tentar escrever:

    lblData.setText("...");

dentro de `atualizarData()`, mantendo `JLabel lblData` como variável local do construtor, o compilador exibirá um erro semelhante a:

    lblData cannot be resolved to a variable.

**Solução:** declare `private JLabel lblData;` no topo da classe, fora do construtor, e instancie o componente dentro do construtor:

    lblData = new JLabel("");

### 2. Esquecer de Remover os Botões Padrão do JDialog

O WindowBuilder pode criar uma área inferior com botões como `OK` e `Cancel` ao gerar um `JDialog`.

Em janelas puramente informativas, como a tela "Sobre", esses botões podem não ser necessários.

**Solução:** selecione os botões na aba **Design** e remova-os caso não sejam utilizados.

### 3. Não Configurar a Janela Secundária como Modal

Se você abrir a janela `Sobre` sem definir `setModal(true)`, o usuário poderá continuar interagindo com a janela principal enquanto o diálogo estiver aberto.

Isso pode ser indesejado quando a janela precisa exigir uma decisão antes de continuar.

**Solução:** utilize `setModal(true)` quando o comportamento modal for apropriado.

### 4. Esquecer de Configurar o Fechamento do JDialog

O fechamento da janela secundária deve ser configurado para não encerrar a aplicação principal.

Exemplo:

    setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);

### 5. Esquecer de Adicionar as Imagens ao Projeto

A interface utiliza caminhos como:

    /img/blpvd.png
    /img/carrinho.png
    /img/fornecedor.png
    /img/sobre.png
    /img/banco.png
    /img/calendario.png

Se os arquivos estiverem ausentes ou os caminhos estiverem incorretos, os ícones poderão não aparecer.

**Solução:** confira se as imagens existem nos caminhos utilizados e se estão disponíveis no classpath do projeto.

---

## Conteúdo Complementar e Aprofundamento

### Ligando o Botão "Sobre" da Tela Principal à Abertura do JDialog

Para fazer com que `Sobre.java` abra quando o usuário clicar no botão `btnSobre`, adicionamos um evento de clique (`ActionListener`) ao botão.

Código para adicionar no construtor da classe `Main.java`, após a criação do botão:

```java
btnSobre.addActionListener(new java.awt.event.ActionListener() {
    public void actionPerformed(java.awt.event.ActionEvent e) {

        // Instancia e exibe a janela de diálogo Sobre
        Sobre telaSobre = new Sobre();

        // Centraliza a janela na tela
        telaSobre.setLocationRelativeTo(null);

        // Exibe a janela
        telaSobre.setVisible(true);
    }
});
```

#### Como Funciona

**`btnSobre.addActionListener(...)`**

Registra um evento para ser executado quando o usuário clicar no botão.

**`new Sobre()`**

Cria uma nova instância da janela de diálogo.

**`telaSobre.setLocationRelativeTo(null)`**

Centraliza a janela no monitor.

**`telaSobre.setVisible(true)`**

Exibe a janela na tela.

Como a classe `Sobre` utiliza `setModal(true)`, a janela principal ficará bloqueada para interação enquanto o diálogo estiver aberto.

---

## Resumo Relâmpago

1. Promover um componente a atributo (`private JLabel lblData`) permite alterá-lo em qualquer método da classe.
2. O método `atualizarData()` utiliza `LocalDate.now()` e `DateTimeFormatter` para obter e formatar a data do sistema.
3. O painel lateral foi criado com `JPanel`, layout absoluto e cor de fundo personalizada (`#282D3C`).
4. Botões de menu (`JButton`) podem receber ícones de 32x32 pixels e formatação de texto em destaque.
5. A propriedade `setBorderPainted(false)` remove o desenho da borda padrão do botão, favorecendo o design plano.
6. A classe `JDialog` é utilizada para criar janelas secundárias e auxiliares no Java Swing.
7. A configuração `DISPOSE_ON_CLOSE` fecha apenas a janela de diálogo, sem encerrar o programa principal.
8. Definir `setModal(true)` no `JDialog` impede a interação com a janela principal enquanto o diálogo estiver aberto.
9. O método `setLocationRelativeTo(null)` centraliza a janela no monitor.
10. Janelas informativas "Sobre" normalmente apresentam o nome do sistema, a descrição, o autor e o número da versão.

---

## Guia Rápido de Memorização

### Capturando e Formatando a Data Atual

```java
DateTimeFormatter formato =
    DateTimeFormatter.ofPattern("dd/MM/yyyy");

String dataHoje = LocalDate.now().format(formato);

lblData.setText(dataHoje);
```

### Declarando uma Label como Atributo

```java
public class Main extends JFrame {

    private JLabel lblData;

    public Main() {
        lblData = new JLabel("");
    }

    private void atualizarData() {
        DateTimeFormatter formato =
            DateTimeFormatter.ofPattern("dd/MM/yyyy");

        lblData.setText(
            LocalDate.now().format(formato)
        );
    }
}
```

### Abrindo um JDialog a partir de um Evento de Botão

```java
Sobre tela = new Sobre();

tela.setLocationRelativeTo(null); // Centraliza na tela
tela.setVisible(true);            // Exibe a janela
```

### Regra de Ouro

- **`JFrame`**: janela principal da aplicação.
- **`JDialog`**: janela secundária para informações, avisos ou formulários.
- **`private JLabel lblData`**: permite que vários métodos da classe acessem a mesma label.
- **`LocalDate.now()`**: obtém a data atual.
- **`DateTimeFormatter`**: define o formato de apresentação da data.
- **`setModal(true)`**: bloqueia a interação com a janela principal enquanto o diálogo estiver aberto.
- **`DISPOSE_ON_CLOSE`**: fecha a janela secundária sem encerrar a aplicação.
- **`setLocationRelativeTo(null)`**: centraliza a janela.
- **`setBorderPainted(false)`**: remove o desenho da borda padrão do botão.
- **`addActionListener()`**: associa uma ação ao clique de um botão.

---

# Eventos de Interface, Integração com o Sistema Operacional, Formulário de Fornecedores e Padrão Model (Projeto BL-PDV)

## 1. Visão Geral

Nesta aula, avancei significativamente na interatividade da interface gráfica e na arquitetura do sistema **BL-PDV**.

Aprimorei a janela `Sobre.java`, transformando uma interface estática em uma tela interativa. Aprendi a programar eventos de clique:

- O botão `OK` encerra a janela utilizando o método `dispose()`.
- O rótulo do GitHub funciona como um **hiperlink real**, utilizando a classe `java.awt.Desktop` para abrir o navegador padrão do sistema operacional diretamente na URL do meu repositório.

Também integrei a janela `Sobre` à tela principal (`Main.java`), adicionando um evento de clique no botão "Sobre" do menu lateral.

Na segunda metade da aula, iniciei o módulo de cadastros do sistema:

1. Criei a nova janela de diálogo `FrmFornecedor.java`, utilizando `JDialog`, com campos de texto (`JTextField`) e rótulos (`JLabel`) para manipular dados de fornecedores.
2. Criei o novo pacote `model` e a classe JavaBean `Fornecedor.java`, aplicando o conceito de **Padrão Model** para representar em memória os campos da tabela `fornecedores` do banco de dados MySQL.

---

## 2. Entendendo os Conceitos

### 2.1. Programação Orientada a Eventos (Event-Driven Programming)

Em interfaces gráficas, o código não roda de forma sequencial do início ao fim.

O sistema permanece em estado de espera (*Event Loop*), aguardando uma ação do usuário, como:

- Clique do mouse.
- Digitação no teclado.
- Movimento da janela.

Quando o usuário interage com um componente, um **Evento** é disparado.

Para responder a esse evento, registramos um **Listener** (ouvinte) no componente. Esse Listener executa um bloco de código específico quando o evento acontece.

#### Principais ouvintes utilizados

- **`ActionListener`:** usado principalmente para capturar cliques em botões (`JButton`).
- **`MouseListener` / `MouseAdapter`:** utilizado para capturar interações do mouse, como clique, passagem do ponteiro e clique duplo, em componentes que não são botões padrão, como um `JLabel`.

### 2.2. Integração com a Área de Trabalho (`java.awt.Desktop`)

A classe `Desktop` do Java permite que a aplicação interaja diretamente com aplicativos nativos do sistema operacional do cliente.

Exemplos:

- Navegador web padrão.
- Leitor de e-mail.
- Gerenciador de arquivos.

#### Analogia da Secretária

Imagine que sua aplicação Java é um executivo em uma reunião.

Quando ele precisa abrir uma página da web, não constrói um navegador dentro da própria sala. Ele apenas pede para a secretária (`Desktop.getDesktop()`) abrir o navegador que já está instalado no computador e acessar o endereço desejado (`browse(uri)`).

### 2.3. A Camada Model no Padrão MVC

O pacote `model` representa a camada de dados da aplicação.

A classe `Fornecedor.java` é um **JavaBean** ou **DTO (Data Transfer Object)**.

Ela não possui inteligência visual nem código de banco de dados. Sua função é servir como um contêiner de dados, utilizando atributos privados e métodos Getters e Setters para transportar as informações de um fornecedor entre a tela visual (`view`) e o banco de dados (`database`).

#### Representação da comunicação entre View e Model

```text
+------------------------------------+        +------------------------------------+
|            CAMADA VIEW             |        |            CAMADA MODEL            |
|       (FrmFornecedor.java)         |        |          (Fornecedor.java)         |
|                                    |        |                                    |
| [TextID]    -> "1"                 |        | private int idFornecedor = 1;      |
| [TextNome]  -> "Empresa X"         | -----> | private String nome = "Empresa X"; |
| [TextFone]  -> "11 9999-9999"      |        | private String fone = "...";       |
|                                    |        | (Getters & Setters)                |
+------------------------------------+        +------------------------------------+
```

---

## 3. Conceitos Fundamentais

### 3.1. O Método `dispose()`

Diferente de `System.exit(0)`, que encerra todo o programa Java e fecha todas as janelas, o método `dispose()` libera os recursos gráficos da janela atual e fecha **apenas a janela especificada**, mantendo as demais telas ativas.

Exemplo:

```java
dispose();
```

**Atenção:** `dispose()` libera os recursos gráficos da janela. O objeto Java ainda poderá existir na memória enquanto houver alguma referência a ele.

### 3.2. O Método `setLocationRelativeTo(null)`

Quando inserido no construtor de uma janela (`JFrame` ou `JDialog`), esse comando instrui o Java a posicionar a janela no centro da tela.

Exemplo:

```java
setLocationRelativeTo(null);
```

### 3.3. As Classes `java.awt.Desktop` e `java.net.URI`

- **`URI` (Uniform Resource Identifier):** representa um identificador de recurso e permite analisar sua estrutura. No projeto, é utilizado para representar o endereço web.
- **`Desktop.getDesktop().browse(uri)`:** solicita ao sistema operacional que abra o navegador padrão e carregue a URI informada.

### 3.4. Campos Desabilitados em Formulários (`setEnabled(false)`)

No formulário `FrmFornecedor`, o campo `textID` e seu rótulo foram configurados com `setEnabled(false)`.

Isso impede que o operador digite um código manualmente, pois a chave primária (`idFornecedor`) será gerada automaticamente pelo banco de dados por meio de `AUTO_INCREMENT`.

Exemplo:

```java
textID.setEnabled(false);
```

---

## 4. Código / Exemplos Práticos

### Exemplo 1: Janela de Diálogo Interativa (`Sobre.java`)

```java
package view;

import java.awt.Desktop;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;
import java.net.URI;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatDarkLaf;

/**
 * Janela de diálogo 'Sobre' com interatividade de links e modo escuro.
 *
 * @author Bruss Loza
 */
public class Sobre extends JDialog {

    private static final long serialVersionUID = 1L;

    /**
     * Execução de teste individual da janela Sobre.
     */
    public static void main(String[] args) {

        // Ativa o visual escuro do FlatLaf para testes
        FlatDarkLaf.setup();

        try {
            Sobre dialog = new Sobre();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Construtor da janela Sobre.
     */
    public Sobre() {

        setTitle("Sobre");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
            Sobre.class.getResource("/img/sobre.png")
        ));

        setBounds(100, 100, 270, 370);

        getContentPane().setLayout(null);

        // Rótulos do Cabeçalho
        JLabel lblBLPDV = new JLabel("BL-PDV");
        lblBLPDV.setHorizontalAlignment(SwingConstants.CENTER);
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 15));
        lblBLPDV.setBounds(74, 11, 90, 24);
        getContentPane().add(lblBLPDV);

        JLabel lblDescricao = new JLabel("Sistema para gestão de estoque e PDV");
        lblDescricao.setFont(new Font("Arial", Font.BOLD, 12));
        lblDescricao.setBounds(10, 46, 235, 14);
        getContentPane().add(lblDescricao);

        JLabel lblAutor = new JLabel("Autor: Bruss Loza");
        lblAutor.setFont(new Font("Arial", Font.BOLD, 12));
        lblAutor.setBounds(10, 71, 150, 14);
        getContentPane().add(lblAutor);

        JLabel lblVersao = new JLabel("Versão 1.0");
        lblVersao.setFont(new Font("Arial", Font.BOLD, 14));
        lblVersao.setBounds(10, 96, 100, 14);
        getContentPane().add(lblVersao);

        // Ícones de Licença e Repositório
        JLabel lblMit = new JLabel("");
        lblMit.setIcon(new ImageIcon(Sobre.class.getResource("/img/mit.png")));
        lblMit.setBounds(10, 174, 32, 39);
        getContentPane().add(lblMit);

        JLabel lblGithub = new JLabel("");
        lblGithub.setIcon(new ImageIcon(Sobre.class.getResource("/img/github.png")));
        lblGithub.setBounds(10, 225, 32, 32);
        getContentPane().add(lblGithub);

        // Hiperlink do GitHub com Evento de Clique do Mouse
        JLabel lblRepositorio = new JLabel("github.com/lbruss");
        lblRepositorio.setFont(new Font("Tahoma", Font.PLAIN, 11));
        lblRepositorio.setBounds(50, 233, 150, 17);

        // Registra o evento de clique no rótulo
        lblRepositorio.addMouseListener(new MouseAdapter() {

            @Override
            public void mouseClicked(MouseEvent e) {
                link("https://github.com/lbruss");
            }
        });

        getContentPane().add(lblRepositorio);

        // Botão OK com Evento de Fechamento da Tela
        JButton btnOK = new JButton("OK");

        btnOK.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                // Descarta e fecha apenas a janela atual (Sobre)
                dispose();
            }
        });

        btnOK.setBounds(85, 285, 89, 23);
        getContentPane().add(btnOK);

        // Centraliza a janela no centro da tela ao abrir
        setLocationRelativeTo(null);
    }

    /**
     * Método utilitário para abrir URLs externas no navegador padrão do SO.
     *
     * @param url Endereço web completo (ex: https://github.com/...)
     */
    private void link(String url) {

        Desktop desktop = Desktop.getDesktop();

        try {
            URI uri = new URI(url);

            desktop.browse(uri); // Abre a URI no navegador nativo

        } catch (Exception e) {
            System.err.println("Erro ao abrir o navegador: " + e.getMessage());
        }
    }
}
```

### Exemplo 2: Atualização da Tela Principal com Evento (`Main.java`)

```java
package view;

import java.awt.Color;
import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatLightLaf;

import database.Database;

/**
 * Janela Principal conectada às janelas secundárias através de eventos.
 */
public class Main extends JFrame {

    private static final long serialVersionUID = 1L;

    private JPanel contentPane;
    private JLabel lblData;
    private JButton btnSobre;

    // Promovido a atributo para gerenciar propriedades
    Database db = new Database();

    public static void main(String[] args) {

        FlatLightLaf.setup();

        EventQueue.invokeLater(new Runnable() {

            public void run() {

                try {
                    Main frame = new Main();
                    frame.setVisible(true);

                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }

    public Main() {

        setTitle("BL-PDV");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
            Main.class.getResource("/img/blpvd.png")
        ));

        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);

        setContentPane(contentPane);
        contentPane.setLayout(null);

        // Painel Lateral
        JPanel panelLateral = new JPanel();
        panelLateral.setBorder(null);
        panelLateral.setBackground(new Color(72, 61, 139));
        panelLateral.setBounds(0, 0, 196, 538);

        contentPane.add(panelLateral);
        panelLateral.setLayout(null);

        JLabel lblLogo = new JLabel("");
        lblLogo.setIcon(new ImageIcon(Main.class.getResource("/img/blpvd.png")));
        lblLogo.setBounds(10, 11, 64, 54);
        panelLateral.add(lblLogo);

        JLabel lblBLPDV = new JLabel("BL-PDV");
        lblBLPDV.setForeground(new Color(240, 248, 255));
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 25));
        lblBLPDV.setBounds(85, 23, 101, 30);
        panelLateral.add(lblBLPDV);

        JLabel lblSistema = new JLabel("Sistema de PDV");
        lblSistema.setForeground(new Color(255, 255, 255));
        lblSistema.setBounds(84, 45, 100, 30);
        panelLateral.add(lblSistema);

        JButton btnFornecedores = new JButton("Fornecedores");
        btnFornecedores.setBorderPainted(false);
        btnFornecedores.setForeground(Color.BLACK);
        btnFornecedores.setBackground(new Color(123, 104, 238));
        btnFornecedores.setFont(new Font("Arial", Font.BOLD, 15));
        btnFornecedores.setIcon(new ImageIcon(Main.class.getResource("/img/fornecedor.png")));
        btnFornecedores.setBounds(10, 102, 176, 41);
        panelLateral.add(btnFornecedores);

        JLabel lblDivisor = new JLabel("-------------------------------------");
        lblDivisor.setForeground(Color.WHITE);
        lblDivisor.setBounds(18, 457, 168, 23);
        panelLateral.add(lblDivisor);

        // Botão Sobre com evento configurado
        btnSobre = new JButton("Sobre");

        btnSobre.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                // Instancia e abre a janela de diálogo Sobre
                Sobre sobre = new Sobre();
                sobre.setVisible(true);
            }
        });

        btnSobre.setBackground(new Color(106, 90, 205));
        btnSobre.setFont(new Font("Arial", Font.BOLD, 13));
        btnSobre.setBorderPainted(false);
        btnSobre.setHorizontalAlignment(SwingConstants.LEADING);
        btnSobre.setIcon(new ImageIcon(Main.class.getResource("/img/sobre.png")));
        btnSobre.setBounds(10, 479, 176, 48);

        panelLateral.add(btnSobre);

        // Rodapé de Status do Banco
        JLabel lblDataBase = new JLabel("");

        lblDataBase.setIcon(new ImageIcon(Main.class.getResource("/img/banco.png")));
        lblDataBase.setBounds(206, 534, 20, 27);

        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");
        lblMysql.setBounds(231, 534, 130, 27);

        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(365, 534, 20, 27);

        contentPane.add(lblStatus);

        // Cabeçalho de Data
        JLabel lblCalendario = new JLabel("");

        lblCalendario.setIcon(new ImageIcon(Main.class.getResource("/img/calendario.png")));
        lblCalendario.setBounds(682, 0, 24, 36);

        contentPane.add(lblCalendario);

        lblData = new JLabel("");
        lblData.setBounds(710, 0, 70, 36);

        contentPane.add(lblData);

        if (db.testarConexao()) {

            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);

        } else {

            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);
        }

        atualizarData();
    }

    private void atualizarData() {

        DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");

        String data = LocalDate.now().format(formatoData);

        lblData.setText(data);
    }
}
```

### Exemplo 3: Formulário de Cadastro de Fornecedores (`FrmFornecedor.java`)

```java
package view;

import java.awt.Font;
import java.awt.Toolkit;

import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

/**
 * Interface gráfica (Formulário) para o Cadastro de Fornecedores.
 */
public class FrmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;

    // Componentes de entrada de texto declarados como atributos
    private JTextField textID;
    private JTextField textNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JTextField textSite;

    public static void main(String[] args) {

        FlatDarkLaf.setup();

        try {
            FrmFornecedor dialog = new FrmFornecedor();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmFornecedor() {

        setResizable(false);
        setTitle("Fornecedores");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
            FrmFornecedor.class.getResource("/img/fornecedor.png")
        ));

        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);

        setLocationRelativeTo(null); // Centraliza na tela

        // Campo ID (Desabilitado)
        JLabel lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 30, 17);

        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false); // Impede edição direta do operador
        textID.setBounds(57, 10, 96, 20);

        getContentPane().add(textID);
        textID.setColumns(10);

        // Campo Nome
        JLabel lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 44, 48, 17);

        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);

        getContentPane().add(textNome);

        // Campo Fone
        JLabel lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);

        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 150, 20);

        getContentPane().add(textFone);

        // Campo Email
        JLabel lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);

        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);

        getContentPane().add(textEmail);

        // Campo Site
        JLabel lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 138, 32, 17);

        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);

        getContentPane().add(textSite);
    }
}
```

### Exemplo 4: Classe de Modelo de Dados (`Fornecedor.java`)

```java
package model;

/**
 * JavaBean que representa o Modelo de Dados da tabela 'fornecedores'.
 *
 * @author Bruss Loza
 */
public class Fornecedor {

    // Atributos privados correspondentes às colunas da tabela MySQL
    private int idFornecedor;
    private String nome;
    private String fone;
    private String email;
    private String site;

    // --- GETTERS E SETTERS ---

    public int getIdFornecedor() {
        return idFornecedor;
    }

    public void setIdFornecedor(int idFornecedor) {
        this.idFornecedor = idFornecedor;
    }

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public String getFone() {
        return fone;
    }

    public void setFone(String fone) {
        this.fone = fone;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getSite() {
        return site;
    }

    public void setSite(String site) {
        this.site = site;
    }
}
```

---

## 5. Desmontando o Código

### 5.1. Desmontando a Abertura de Link Web (`link(String url)`)

Trecho principal:

```java
private void link(String url) {

    Desktop desktop = Desktop.getDesktop();

    try {
        URI uri = new URI(url);

        desktop.browse(uri);

    } catch (Exception e) {
        System.out.println(e);
    }
}
```

#### Explicação linha por linha

1. **`Desktop desktop = Desktop.getDesktop();`**

   Obtém uma instância da área de trabalho do sistema operacional atual.

2. **`URI uri = new URI(url);`**

   Analisa a String recebida e constrói um objeto do tipo `URI`, verificando se sua sintaxe é válida.

3. **`desktop.browse(uri);`**

   Solicita ao sistema operacional que inicie a aplicação associada ao protocolo `https://`, normalmente o navegador padrão.

4. **`try-catch`**

   Trata possíveis exceções, como problemas na sintaxe da URI ou falhas na abertura do navegador.

   Entre as exceções que podem ocorrer estão `URISyntaxException` e `IOException`.

### 5.2. Desmontando o Fechamento da Janela com `dispose()`

Trecho principal:

```java
btnOK.addActionListener(new ActionListener() {

    public void actionPerformed(ActionEvent e) {

        dispose();
    }
});
```

#### Explicação linha por linha

1. **`btnOK.addActionListener(...)`**

   Anexa um Listener ao botão OK para capturar o evento de clique.

2. **`actionPerformed(ActionEvent e)`**

   É o método executado automaticamente quando o usuário clica no botão.

3. **`dispose();`**

   Fecha a janela atual e libera seus recursos gráficos, deixando a janela `Main` aberta em segundo plano.

---

## 6. Passo a Passo

### Passo 1: Adicionando Evento de Mouse no Rótulo do GitHub no WindowBuilder

1. Na aba **Design** do arquivo `Sobre.java`, selecione o rótulo `lblRepositorio`.
2. Clique com o botão direito sobre ele.
3. Acesse **Add event handler** → **mouse** → **mouseClicked**.
4. O Eclipse criará o método `mouseClicked(MouseEvent e)` no código-fonte.
5. Dentro do método gerado, insira a chamada:

```java
link("https://github.com/lbruss");
```

### Passo 2: Criando o Formulário `FrmFornecedor` no Eclipse

1. Clique com o botão direito no pacote `view`.
2. Acesse **New** → **Other...**.
3. Selecione **WindowBuilder** → **Swing Designer** → **JDialog**.
4. Defina o nome como `FrmFornecedor`, seguindo a convenção *PascalCase*.

#### Na aba Design

Configure as propriedades:

- Defina as dimensões da janela para **680 x 480**.
- Configure `resizable = false`.
- Defina a imagem de ícone `fornecedor.png`.
- Mude o layout do `getContentPane()` para **`absolute`**.

#### Criando os campos do formulário

- Adicione `lblID` e `textID`.
- Selecione ambos e marque a propriedade `enabled` como `false`.
- Adicione os pares de `JLabel` e `JTextField` para:
  - Nome.
  - Fone.
  - Email.
  - Site.

### Passo 3: Criando a Camada Model (`Fornecedor.java`)

1. No painel *Package Explorer*, clique com o botão direito na pasta `src`.
2. Acesse **New** → **Package**.
3. Nomeie o pacote como `model`.
4. Clique com o botão direito no pacote `model`.
5. Acesse **New** → **Class**.
6. Nomeie a classe como `Fornecedor`.
7. Declare os atributos privados com os mesmos nomes das colunas da tabela MySQL:
   - `idFornecedor`
   - `nome`
   - `fone`
   - `email`
   - `site`
8. Gere os métodos Getters e Setters:
   - Clique com o botão direito no editor.
   - Acesse **Source** → **Generate Getters and Setters**.

---

## 7. Tabelas Comparativas

### Tabela 1: `ActionListener` vs. `MouseAdapter`

| Recurso | `ActionListener` | `MouseAdapter` / `MouseListener` |
|---|---|---|
| **Foco de Uso** | Botões (`JButton`) e menus (`JMenuItem`). | Componentes genéricos (`JLabel`, `JPanel`, imagens). |
| **Evento Principal** | Clique de ação padrão (`actionPerformed`). | Múltiplos eventos de mouse (`mouseClicked`, `mouseEntered`, `mouseExited`). |
| **Uso Comum no PDV** | Disparar ações de botões como "Salvar" ou "OK". | Transformar textos e imagens em links clicáveis. |

### Tabela 2: Ações de Encerramento de Janela

| Comando | O que faz no Sistema? | Aplicação Ideal |
|---|---|---|
| **`dispose()`** | Fecha a janela atual e libera seus recursos gráficos, mantendo as demais abertas. | Janelas secundárias (`JDialog`), como "Sobre" e "Cadastro". |
| **`setVisible(false)`** | Apenas oculta a janela, mas mantém o objeto e seus componentes na memória. | Janelas que precisam ser reaproveitadas rapidamente. |
| **`System.exit(0)`** | Encerra totalmente a JVM e a aplicação inteira. | Botão de saída da tela principal (`JFrame`). |

---

## 8. Erros Comuns e Cuidados

### 8.1. Nomenclatura de Classes Java (`frmFornecedor` vs. `FrmFornecedor`)

Na convenção de nomenclatura do Java, os nomes das classes começam com letra maiúscula e utilizam o padrão *PascalCase*.

**Incorreto, segundo a convenção:**

```java
public class frmFornecedor extends JDialog
```

**Correto:**

```java
public class FrmFornecedor extends JDialog
```

**Atenção:** começar o nome da classe com letra maiúscula é uma convenção de código, não uma exigência do compilador Java.

### 8.2. Esquecer de Tratar Exceções ao Usar `Desktop.getDesktop()`

Ao utilizar `URI` e `browse()`, é necessário tratar as exceções verificadas (*checked exceptions*) que esses métodos podem lançar.

Exemplos:

- `URISyntaxException`
- `IOException`

O uso de `try-catch` permite tratar essas situações sem deixar que o erro interrompa inesperadamente o fluxo da aplicação.

---

## 9. Conteúdo Complementar e Aprofundamento

### Aprofundando a Arquitetura MVC (Model-View-Controller)

Com a criação do pacote `model`, iniciamos a estruturação de um sistema profissional dividido em camadas.

#### 1. `view` (Visão)

Contém as janelas:

- `Main.java`
- `Sobre.java`
- `FrmFornecedor.java`

Responsável pela interface visual e pela interação com o usuário.

#### 2. `model` (Modelo)

Contém a classe:

- `Fornecedor.java`

Responsável pela representação dos dados na memória.

#### 3. `database` (Persistência / DAO)

Contém a classe:

- `Database.java`

Responsável por conversar diretamente com o servidor MySQL.

#### Por que separar essas camadas?

Essa separação impede que o código de banco de dados fique misturado com os botões da tela.

Isso facilita modificações futuras e ajuda a manter a interface gráfica organizada.

---

## 10. Resumo Relâmpago

1. O método `dispose()` fecha a janela atual e libera seus recursos gráficos sem encerrar o programa inteiro.
2. O comando `setLocationRelativeTo(null)` centraliza a janela no meio da tela do monitor.
3. Eventos de botões são capturados via `ActionListener`, através do método `actionPerformed()`.
4. Eventos em componentes de texto ou imagem podem utilizar o `MouseAdapter` com o método `mouseClicked()`.
5. A classe `java.awt.Desktop` permite solicitar a abertura do navegador padrão do sistema operacional a partir de uma `URI`.
6. O botão "Sobre" na janela `Main` foi conectado para instanciar e exibir a janela `Sobre`.
7. A janela `FrmFornecedor`, que utiliza `JDialog`, foi criada para receber os dados cadastrais de fornecedores.
8. Campos de chave primária (`textID`) recebem `setEnabled(false)` porque seu valor será gerado automaticamente pelo banco de dados.
9. O pacote `model` armazena as classes JavaBeans que representam os dados das tabelas da base de dados.
10. A classe `Fornecedor.java` utiliza atributos privados com Getters e Setters para organizar o acesso e o transporte dos dados.

---

## 11. Guia Rápido de Memorização

### Abrir URL Externa no Navegador

```java
Desktop.getDesktop().browse(new URI("https://github.com/lbruss"));
```

### Fechar Janela Secundária

```java
dispose();
```

### Centralizar Janela na Tela

```java
setLocationRelativeTo(null);
```

### Capturar Clique em Botão

```java
btnOK.addActionListener(new ActionListener() {

    public void actionPerformed(ActionEvent e) {
        dispose();
    }
});
```

### Capturar Clique em um JLabel

```java
lblRepositorio.addMouseListener(new MouseAdapter() {

    @Override
    public void mouseClicked(MouseEvent e) {
        link("https://github.com/lbruss");
    }
});
```

### Desabilitar Campo de Texto

```java
textID.setEnabled(false);
```

### Criar um Objeto Fornecedor

```java
Fornecedor fornecedor = new Fornecedor();

fornecedor.setNome("Empresa X");
fornecedor.setFone("11 99999-9999");
fornecedor.setEmail("empresa@email.com");
fornecedor.setSite("https://www.empresa.com");
```

---

## 12. Resultado da Aula

Nesta aula, o projeto BL-PDV avançou em duas áreas principais: **interatividade das janelas** e **organização da estrutura de dados**.

| Funcionalidade | Resultado |
|---|---|
| **Janela Sobre** | Passou a responder aos cliques do usuário. |
| **Botão OK** | Fecha apenas a janela Sobre usando `dispose()`. |
| **Link do GitHub** | Abre o repositório no navegador padrão do sistema operacional. |
| **Integração com Main** | O botão "Sobre" instancia e exibe a janela secundária. |
| **Formulário de Fornecedores** | Foi criado com campos para ID, Nome, Fone, Email e Site. |
| **Campo ID** | Foi desabilitado para impedir a edição manual. |
| **Pacote model** | Foi criado para organizar as classes responsáveis por representar os dados. |
| **Classe Fornecedor** | Foi criada com atributos privados, Getters e Setters. |

**Conclusão:** nesta aula, aprendi a trabalhar com eventos de interface no Java Swing, integrar a aplicação aos recursos do sistema operacional e iniciar a separação das responsabilidades utilizando a arquitetura MVC. A criação da classe `Fornecedor.java` prepara o projeto para conectar o formulário de cadastro à camada de persistência do banco de dados MySQL.

---

# Validação de Campos (PlainDocument), Camada Controller (CRUD) e Inserção de Dados via JDBC (Projeto BL-PDV)

## 1. Visão Geral

Nesta aula, dei um salto fundamental na arquitetura do sistema **BL-PDV**: implementei a camada de negócio (**Controller**) e conectei o formulário de fornecedores ao banco de dados MySQL para realizar a primeira operação de um **CRUD** (*Create, Read, Update, Delete*): a **inserção de dados (Create)**.

Para garantir a integridade dos dados antes mesmo que eles cheguem ao banco, criei uma classe utilitária personalizada chamada `Validador`, que estende `PlainDocument`.

Essa classe permite:

- Limitar a quantidade máxima de caracteres.
- Restringir os tipos de dados digitados nos campos `JTextField`.
- Bloquear caracteres que não correspondem à validação configurada.

Além disso:

1. Criei a classe `FornecedorController` no pacote `controller`, utilizando `PreparedStatement` com comandos SQL parametrizados para reduzir o risco de SQL Injection.
2. Conectei a tela `FrmFornecedor` à camada Controller.
3. Adicionei validações de campos obrigatórios utilizando `isBlank()` e `requestFocus()`.
4. Configurei a janela do formulário para o modo **modal** com `setModal(true)`, bloqueando a interação com a janela principal enquanto o cadastro estiver aberto.
5. Aprimorei a experiência do usuário (UX) adicionando o cursor em formato de mãozinha (`HAND_CURSOR`) e textos de dica (`ToolTipText`) nos botões.
6. Validei a persistência dos dados realizando consultas `SELECT * FROM fornecedores;` no **MySQL Workbench**.

---

## 2. Entendendo os Conceitos

### 2.1. Validação de Entrada com `PlainDocument`

No Java Swing, o comportamento padrão de um `JTextField` permite que o usuário digite quantos caracteres quiser.

Imagine que o campo de telefone no banco de dados suporta no máximo 20 caracteres e o usuário digita 25. Isso pode causar uma exceção de estouro de limite (*Data truncation*) durante a inserção.

Para evitar esse problema, utilizamos a classe `PlainDocument`.

Ela permite interceptar a inserção de caracteres **antes de eles serem exibidos no campo de texto**.

#### Analogia da Catraca Inteligente

O `PlainDocument` funciona como uma catraca com contador e detector de metal na entrada de um evento.

- Se a catraca atingir o limite de pessoas, a entrada será bloqueada.
- Se detectar um item não permitido, a entrada também será bloqueada.

No formulário, a quantidade máxima de caracteres funciona como o contador, enquanto a expressão regular funciona como o detector de caracteres permitidos.

### 2.2. O Padrão MVC em Ação (Model-View-Controller)

Nesta aula, a arquitetura em três camadas do sistema ficou funcional para a operação de inserção de fornecedores.

```text
+---------------------+           +---------------------+           +--------------------------+
|     CAMADA VIEW     |  (Objeto) |    CAMADA MODEL     |  (Objeto) |    CAMADA CONTROLLER     |
|   (FrmFornecedor)   | --------> |    (Fornecedor)     | --------> |  (FornecedorController)  |
|  [Interface Visual] |           | [Transporte Dados]  |           |   [Regra de Negócio/SQL] |
+---------------------+           +---------------------+           +--------------------------+
                                                                                  |
                                                                                  | (PreparedStatement)
                                                                                  v
                                                                    +--------------------------+
                                                                    |     BANCO DE DADOS       |
                                                                    |     (MySQL - blpdv)      |
                                                                    +--------------------------+
```

#### Responsabilidade de cada camada

**1. View (`FrmFornecedor`)**

- Captura os dados digitados nos campos.
- Verifica se os campos obrigatórios foram preenchidos.
- Monta o objeto `Fornecedor`.
- Envia o objeto para o Controller.

**2. Model (`Fornecedor`)**

- Representa os dados do fornecedor.
- Armazena as informações por meio de atributos.
- Disponibiliza os dados utilizando Getters e Setters.

**3. Controller (`FornecedorController`)**

- Recebe o objeto Model.
- Abre a conexão com o banco de dados.
- Prepara a instrução SQL parametrizada.
- Executa a operação de inserção.

### 2.3. Segurança no Banco com `PreparedStatement`

Em vez de concatenar Strings diretamente no SQL:

```java
String sql = "INSERT INTO fornecedores VALUES ('" + nome + "')";
```

Utilizamos a interface **`PreparedStatement`**, com parâmetros representados por pontos de interrogação (`?`).

Exemplo:

```java
String sql = "INSERT INTO fornecedores (nome, fone) VALUES (?, ?)";
```

#### Analogia dos Envelopes Numerados

Imagine que a instrução SQL é uma carta enviada ao banco de dados com envelopes numerados.

Cada `?` representa um espaço reservado para receber uma informação.

O comando SQL é preparado primeiro, e depois os valores são enviados separadamente para suas posições.

Isso ajuda a impedir que dados digitados pelo usuário sejam interpretados como comandos SQL, reduzindo o risco de **SQL Injection**.

---

## 3. Conceitos Fundamentais

### 3.1. Interceptação via `insertString()`

O método:

```java
insertString(int ofs, String str, AttributeSet a)
```

Pertence à classe `PlainDocument` e é chamado quando um texto é inserido no documento.

Os parâmetros são:

| Parâmetro | Significado |
|---|---|
| `ofs` | Posição em que o texto será inserido. |
| `str` | Texto que está sendo inserido. |
| `a` | Atributos associados ao texto. |

Dentro desse método:

- `super.insertString(ofs, str, a)`: permite que o texto seja inserido normalmente.
- `return`: interrompe o método e impede a inserção naquele momento.

Isso permite verificar o conteúdo antes de aceitar a digitação.

### 3.2. Expressões Regulares (RegEx) para Filtros

Utilizamos expressões regulares no `Validador` para verificar os caracteres digitados.

| Expressão regular | O que permite |
|---|---|
| `"[0-9]+"` | Um ou mais dígitos de 0 a 9. |
| `"[0-9]*([,.][0-9]*)?"` | Dígitos com, no máximo, um ponto ou vírgula como separador decimal. |

#### Tipo `inteiro`

```java
str.matches("[0-9]+")
```

Permite somente números inteiros positivos formados por dígitos de 0 a 9.

Não permite letras, espaços ou o sinal de menos.

#### Tipo `decimal`

```java
novoTexto.matches("[0-9]*([,.][0-9]*)?")
```

Permite números com ponto ou vírgula como separador decimal.

Exemplos aceitos pela expressão:

- `10`
- `10.5`
- `10,5`
- `0,75`

### 3.3. Validação com `isBlank()` e `requestFocus()`

#### `text.getText().isBlank()`

Verifica se o campo está vazio ou contém somente espaços em branco.

Exemplo:

```java
if (textNome.getText().isBlank()) {
    // Campo vazio ou preenchido apenas com espaços
}
```

**Atenção:** `isBlank()` está disponível a partir do Java 11.

#### `text.requestFocus()`

Coloca o foco do teclado diretamente no campo informado.

Exemplo:

```java
textNome.requestFocus();
```

Isso ajuda o operador a identificar onde precisa corrigir ou preencher uma informação.

### 3.4. Janelas Modais (`setModal(true)`)

Ao definir:

```java
setModal(true);
```

Em um `JDialog`, a janela passa a bloquear a interação com outras janelas da aplicação enquanto permanecer aberta.

No projeto BL-PDV, isso significa que o usuário não consegue clicar na janela principal (`Main`) enquanto o formulário `FrmFornecedor` estiver aberto.

---

## 4. Código / Exemplos Práticos

### Arquivo 1: Classe Utilitária de Validação de Campos (`Validador.java`)

```java
package utils;

import javax.swing.text.AttributeSet;
import javax.swing.text.BadLocationException;
import javax.swing.text.PlainDocument;

/**
 * Classe utilitária para limitação de caracteres e filtro de tipos em JTextFields.
 *
 * @author Bruss Loza
 */
public class Validador extends PlainDocument {

    private static final long serialVersionUID = 1L;

    private int limite;
    private String tipo;

    /**
     * Construtor para limitação simples de caracteres.
     * O tipo padrão é texto.
     *
     * @param limite Quantidade máxima de caracteres permitidos.
     */
    public Validador(int limite) {

        super();

        this.limite = limite;
        this.tipo = "texto";
    }

    /**
     * Construtor para limitação de caracteres e tipo específico.
     *
     * @param limite Quantidade máxima de caracteres.
     * @param tipo Tipo de validação: "texto", "inteiro" ou "decimal".
     */
    public Validador(int limite, String tipo) {

        super();

        this.limite = limite;
        this.tipo = tipo;
    }

    @Override
    public void insertString(int ofs, String str, AttributeSet a)
            throws BadLocationException {

        // Se o texto inserido for nulo, encerra a execução
        if (str == null) {
            return;
        }

        // Verifica se o tamanho atual + novo texto excede o limite
        if (getLength() + str.length() > limite) {
            return;
        }

        // Validação por tipo de conteúdo
        if (tipo.equals("texto")) {

            super.insertString(ofs, str, a);

        } else if (tipo.equals("inteiro")) {

            // Aceita somente dígitos numéricos de 0 a 9
            // Não aceita números negativos
            if (str.matches("[0-9]+")) {
                super.insertString(ofs, str, a);
            }

        } else if (tipo.equals("decimal")) {

            // Monta o texto como ficaria após a inserção
            String textoAtual = getText(0, getLength());

            String novoTexto = textoAtual.substring(0, ofs)
                    + str
                    + textoAtual.substring(ofs);

            // Permite dígitos e apenas um ponto ou vírgula
            // como separador decimal
            if (novoTexto.matches("[0-9]*([,.][0-9]*)?")) {
                super.insertString(ofs, str, a);
            }
        }
    }
}
```

### Arquivo 2: Camada Controller do Fornecedor (`FornecedorController.java`)

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;

import database.Database;
import model.Fornecedor;

/**
 * Classe responsável por intermediar as regras de negócio
 * e operações CRUD de Fornecedores.
 *
 * @author Bruss Loza
 */
public class FornecedorController {

    // Instanciação da classe de banco de dados
    private Database database = new Database();

    // =========================================================================
    // MÉTODO CRUD: ADICIONAR FORNECEDOR
    // =========================================================================

    /**
     * Insere um novo registro de Fornecedor na tabela
     * 'fornecedores' do MySQL.
     *
     * @param fornecedor Objeto Model preenchido com os dados da tela.
     */
    public void adicionar(Fornecedor fornecedor) {

        // SQL com parâmetros posicionais (?) para prevenção de SQL Injection
        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site)
            VALUES (?, ?, ?, ?)
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            // Substituição dos parâmetros ? pelos valores do objeto Model
            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            // Executa o comando de inserção no banco de dados
            stmt.executeUpdate();

            // Encerra os recursos de conexão
            stmt.close();
            con.close();

        } catch (Exception e) {

            System.err.println(
                "Erro ao adicionar fornecedor no banco: " + e.getMessage()
            );

            e.printStackTrace();
        }
    }
}
```

### Arquivo 3: Formulário de Cadastro de Fornecedor (`FrmFornecedor.java`)

```java
package view;

import java.awt.Cursor;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

/**
 * Formulário Modal para Cadastro de Fornecedores.
 */
public class FrmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;

    private JLabel lblID;
    private JTextField textID;
    private JTextField textNome;
    private JLabel lblNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JLabel lblFone;
    private JLabel lblEmail;
    private JTextField textSite;
    private JLabel lblSite;
    private JButton btnAdicionar;

    /**
     * Teste de execução direta da janela.
     */
    public static void main(String[] args) {

        FlatDarkLaf.setup();

        try {

            FrmFornecedor dialog = new FrmFornecedor();

            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Construtor da tela de fornecedores.
     */
    public FrmFornecedor() {

        setModal(true); // Bloqueia a janela principal enquanto esta estiver aberta
        setResizable(false);
        setTitle("Fornecedores");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
            FrmFornecedor.class.getResource("/img/fornecedor.png")
        ));

        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);

        setLocationRelativeTo(null); // Centraliza a janela na tela

        // Instanciação dos objetos da camada MVC
        FornecedorController controller = new FornecedorController();
        Fornecedor fornecedor = new Fornecedor();

        // Componentes do Campo ID
        lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 19, 17);

        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false);
        textID.setBounds(29, 10, 96, 20);

        getContentPane().add(textID);
        textID.setColumns(10);

        // Componentes do Campo Nome + Validação
        lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 44, 48, 17);

        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);

        getContentPane().add(textNome);
        textNome.setDocument(new Validador(50, "texto"));
        // Máximo de 50 caracteres

        // Componentes do Campo Fone + Validação
        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);

        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 121, 20);

        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20));
        // Máximo de 20 caracteres

        // Componentes do Campo Email + Validação
        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);

        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);

        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50));
        // Máximo de 50 caracteres

        // Componentes do Campo Site
        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 138, 32, 17);

        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);

        getContentPane().add(textSite);

        // BOTÃO ADICIONAR E EVENTO DE SALVAMENTO
        btnAdicionar = new JButton("");

        btnAdicionar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                // Validação de campos obrigatórios
                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o nome do fornecedor."
                    );

                    textNome.requestFocus();

                } else if (textFone.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o telefone do fornecedor."
                    );

                    textFone.requestFocus();

                } else {

                    // Transferência dos dados da tela para o objeto Model
                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    // Envio do objeto Model para a camada Controller
                    controller.adicionar(fornecedor);

                    // Mensagem de confirmação
                    JOptionPane.showMessageDialog(
                        null,
                        "Fornecedor adicionado com sucesso."
                    );
                }
            }
        });

        btnAdicionar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnAdicionar.setToolTipText("Adicionar");

        btnAdicionar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/adicionar.png")
        ));

        btnAdicionar.setBounds(29, 338, 89, 73);

        getContentPane().add(btnAdicionar);
    }
}
```

### Arquivo 4: Janela Principal com Integração do Menu (`Main.java`)

```java
package view;

import java.awt.Color;
import java.awt.Cursor;
import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatLightLaf;

import database.Database;

/**
 * Tela principal conectada à abertura de formulários do sistema.
 */
public class Main extends JFrame {

    private static final long serialVersionUID = 1L;

    private JPanel contentPane;
    private JLabel lblData;
    private JButton btnSobre;

    Database db = new Database();

    public static void main(String[] args) {

        FlatLightLaf.setup();

        EventQueue.invokeLater(new Runnable() {

            public void run() {

                try {

                    Main frame = new Main();
                    frame.setVisible(true);

                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }

    public Main() {

        setTitle("BL-PDV");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
            Main.class.getResource("/img/blpvd.png")
        ));

        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);

        setContentPane(contentPane);
        contentPane.setLayout(null);

        // Painel Lateral de Navegação
        JPanel panelLateral = new JPanel();
        panelLateral.setBorder(null);
        panelLateral.setBackground(new Color(72, 61, 139));
        panelLateral.setBounds(0, 0, 196, 538);

        contentPane.add(panelLateral);
        panelLateral.setLayout(null);

        JLabel lblLogo = new JLabel("");
        lblLogo.setIcon(new ImageIcon(Main.class.getResource("/img/blpvd.png")));
        lblLogo.setBounds(10, 11, 64, 54);

        panelLateral.add(lblLogo);

        JLabel lblBLPDV = new JLabel("BL-PDV");
        lblBLPDV.setForeground(new Color(240, 248, 255));
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 25));
        lblBLPDV.setBounds(85, 23, 101, 30);

        panelLateral.add(lblBLPDV);

        // BOTÃO FORNECEDORES COM CURSOR E EVENTO DE ABERTURA
        JButton btnFornecedores = new JButton("Fornecedores");

        btnFornecedores.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                // Instancia e abre o formulário em modo modal
                FrmFornecedor fornecedor = new FrmFornecedor();
                fornecedor.setVisible(true);
            }
        });

        btnFornecedores.setToolTipText("Fornecedor");

        btnFornecedores.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnFornecedores.setBorderPainted(false);
        btnFornecedores.setForeground(Color.BLACK);
        btnFornecedores.setBackground(new Color(123, 104, 238));
        btnFornecedores.setFont(new Font("Arial", Font.BOLD, 15));

        btnFornecedores.setIcon(new ImageIcon(
            Main.class.getResource("/img/fornecedor.png")
        ));

        btnFornecedores.setBounds(10, 102, 176, 41);

        panelLateral.add(btnFornecedores);

        JLabel lblSistema = new JLabel("Sistema de PDV");
        lblSistema.setForeground(Color.WHITE);
        lblSistema.setBounds(84, 45, 100, 30);

        panelLateral.add(lblSistema);

        JLabel lblDivisor = new JLabel("-------------------------------------");
        lblDivisor.setForeground(Color.WHITE);
        lblDivisor.setBounds(18, 457, 168, 23);

        panelLateral.add(lblDivisor);

        // BOTÃO SOBRE
        btnSobre = new JButton("Sobre");

        btnSobre.setToolTipText("Sobre");

        btnSobre.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnSobre.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                Sobre sobre = new Sobre();
                sobre.setVisible(true);
            }
        });

        btnSobre.setBackground(new Color(106, 90, 205));
        btnSobre.setFont(new Font("Arial", Font.BOLD, 13));
        btnSobre.setBorderPainted(false);
        btnSobre.setHorizontalAlignment(SwingConstants.LEADING);

        btnSobre.setIcon(new ImageIcon(
            Main.class.getResource("/img/sobre.png")
        ));

        btnSobre.setBounds(10, 479, 176, 48);

        panelLateral.add(btnSobre);

        // Rodapé e Cabeçalho
        JLabel lblDataBase = new JLabel("");

        lblDataBase.setIcon(new ImageIcon(
            Main.class.getResource("/img/banco.png")
        ));

        lblDataBase.setBounds(206, 534, 20, 27);

        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");
        lblMysql.setBounds(231, 534, 130, 27);

        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(365, 534, 20, 27);

        contentPane.add(lblStatus);

        JLabel lblCalendario = new JLabel("");

        lblCalendario.setIcon(new ImageIcon(
            Main.class.getResource("/img/calendario.png")
        ));

        lblCalendario.setBounds(682, 0, 24, 36);

        contentPane.add(lblCalendario);

        lblData = new JLabel("");
        lblData.setBounds(710, 0, 70, 36);

        contentPane.add(lblData);

        if (db.testarConexao()) {

            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);

        } else {

            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);
        }

        atualizarData();
    }

    private void atualizarData() {

        DateTimeFormatter formatoData =
            DateTimeFormatter.ofPattern("dd/MM/yyyy");

        String data = LocalDate.now().format(formatoData);

        lblData.setText(data);
    }
}
```

---

## 5. Desmontando o Código

### 5.1. Desmontando o `PreparedStatement` no `FornecedorController`

Trecho principal:

```java
String sql = """
    INSERT INTO fornecedores (nome, fone, email, site)
    VALUES (?, ?, ?, ?)
    """;

PreparedStatement stmt = con.prepareStatement(sql);

stmt.setString(1, fornecedor.getNome());
stmt.setString(2, fornecedor.getFone());
stmt.setString(3, fornecedor.getEmail());
stmt.setString(4, fornecedor.getSite());

stmt.executeUpdate();
```

#### Explicação linha por linha

**1. `VALUES (?, ?, ?, ?)`**

Os pontos de interrogação representam os espaços reservados para os valores que serão enviados ao banco de dados.

**2. `stmt.setString(1, fornecedor.getNome())`**

Substitui o primeiro parâmetro `?` pelo texto retornado por `getNome()`.

**Atenção:** no JDBC, os índices dos parâmetros do `PreparedStatement` começam em **1**, e não em 0.

**3. `stmt.executeUpdate()`**

Executa comandos SQL que modificam os dados da tabela, como:

- `INSERT`
- `UPDATE`
- `DELETE`

O método retorna um número inteiro (`int`) que representa a quantidade de linhas afetadas.

**4. `stmt.close()` e `con.close()`**

Liberam os recursos utilizados pela instrução SQL e pela conexão com o banco de dados.

### 5.2. Desmontando o Evento do Botão Adicionar em `FrmFornecedor`

Trecho principal:

```java
if (textNome.getText().isBlank()) {

    JOptionPane.showMessageDialog(
        null,
        "Preencha o nome do fornecedor."
    );

    textNome.requestFocus();

} else {

    fornecedor.setNome(textNome.getText());

    // ...

    controller.adicionar(fornecedor);

    JOptionPane.showMessageDialog(
        null,
        "Fornecedor adicionado com sucesso."
    );
}
```

#### Explicação linha por linha

1. **`textNome.getText().isBlank()`**

   Garante que o usuário não tente cadastrar um fornecedor sem nome ou preenchido apenas com espaços em branco.

2. **`textNome.requestFocus()`**

   Coloca o foco do teclado diretamente no campo `textNome`.

3. **`fornecedor.setNome(textNome.getText())`**

   Lê o conteúdo do campo visual e transfere a informação para a classe Model.

4. **`controller.adicionar(fornecedor)`**

   Invoca o método da camada Controller, enviando o objeto Model preenchido.

5. **`JOptionPane.showMessageDialog(...)`**

   Exibe uma caixa de diálogo com uma mensagem para o usuário.

---

## 6. Passo a Passo: Teste Completo de Inserção e Verificação no Workbench

### Passo 1: Executar a Aplicação no Eclipse

- Abra a classe `Main.java`.
- Pressione `Ctrl + F11` para executar o projeto.

### Passo 2: Navegar até o Cadastro

- Na tela principal do PDV, passe o mouse sobre o botão **Fornecedores**.
- Observe o cursor mudando para a mãozinha (`HAND_CURSOR`).
- Clique no botão para abrir o formulário.

### Passo 3: Preencher o Formulário Modal

- Tente clicar na janela principal que fica atrás do formulário.
- Observe que a tela `FrmFornecedor` bloqueia essa interação por ser modal.
- Digite um nome de fornecedor, por exemplo: `Distribuidora Tatuapé`.
- Tente digitar um texto com mais de 50 caracteres.
- Observe que o `Validador` impede a inserção do caractere que ultrapassa o limite.
- Preencha o telefone, por exemplo: `11 2222-3333`.
- Preencha também o e-mail e o site.

### Passo 4: Confirmar o Salvamento

- Clique no botão **Adicionar**.
- Observe a mensagem de confirmação exibida pela aplicação.

### Passo 5: Validar a Persistência no MySQL Workbench

1. Abra o MySQL Workbench.
2. Conecte-se à base de dados local.
3. Digite os comandos na aba Query:

```sql
USE blpdv;

SELECT * FROM fornecedores;
```

4. Pressione `Ctrl + Shift + Enter` para executar os comandos.

#### Resultado esperado

A tabela de resultados deverá exibir o fornecedor cadastrado com o `idFornecedor` autoincrementado, por exemplo, `ID 1`.

Isso confirma a integração entre:

- View.
- Model.
- Controller.
- Banco de dados MySQL.

---

## 7. Tabelas Comparativas

### Tabela 1: Tipos de Validação Suportados pela Classe `Validador`

| Tipo Configurado | RegEx Utilizada | Comportamento no Campo de Texto |
|---|---|---|
| **`"texto"`** | Sem filtro de tipo. | Permite letras, números, símbolos e acentos até o limite de caracteres. |
| **`"inteiro"`** | `"[0-9]+"` | Permite apenas dígitos de 0 a 9. Rejeita letras, espaços e sinais de menos (`-`). |
| **`"decimal"`** | `"[0-9]*([,.][0-9]*)?"` | Permite dígitos e, no máximo, um ponto ou vírgula como separador decimal. |

### Tabela 2: `executeUpdate()` vs. `executeQuery()` em JDBC

| Método JDBC | Para quais comandos SQL serve? | O que retorna? |
|---|---|---|
| **`executeUpdate()`** | `INSERT`, `UPDATE` e `DELETE`. | Retorna um inteiro (`int`) indicando quantas linhas foram alteradas. |
| **`executeQuery()`** | `SELECT`. | Retorna um objeto `ResultSet` contendo os dados consultados no banco. |

---

## 8. Erros Comuns e Cuidados

### 8.1. Erro de Índice em `PreparedStatement`

No JDBC, a contagem dos parâmetros `?` começa em **1**, diferente dos índices de arrays e listas comuns do Java, que começam em 0.

**Incorreto:**

```java
stmt.setString(0, fornecedor.getNome());
```

O índice `0` não representa um parâmetro válido.

**Correto:**

```java
stmt.setString(1, fornecedor.getNome());
```

Esse é o primeiro parâmetro da instrução SQL.

### 8.2. Esquecer de Tratar os Erros no `catch` do Controller

Um erro comum é utilizar uma mensagem genérica ou sem utilidade dentro do bloco `catch`.

Exemplo inadequado:

```java
catch (Exception e) {
    System.out.println(2);
}
```

Esse código não informa qual foi o problema ocorrido.

**Melhor alternativa:**

```java
catch (Exception e) {

    System.err.println(
        "Erro ao adicionar fornecedor: " + e.getMessage()
    );

    e.printStackTrace();
}
```

Assim, é possível visualizar a mensagem real do erro no console do Eclipse.

### 8.3. Falha de Extensão das Imagens (`.jpg` vs. `.png`)

Ao carregar imagens com `getResource()`, o caminho precisa corresponder exatamente ao arquivo existente.

Exemplo:

```java
FrmFornecedor.class.getResource("/img/adicionar.jpg");
```

Se a imagem estiver salva como `adicionar.png`, o Java não encontrará o arquivo no caminho informado.

**Cuidado:** confira o nome e a extensão exata dos arquivos dentro da pasta `img`.

---

## 9. Conteúdo Complementar e Aprofundamento

### 9.1. Limpando os Campos da Tela Após o Cadastro

Após salvar um fornecedor com sucesso, uma boa prática de usabilidade (UX) é limpar os campos de texto e reposicionar o foco no campo `textNome`.

Assim, o operador pode começar um novo cadastro sem precisar apagar manualmente os dados anteriores.

#### Método `limparCampos()`

Adicione este método dentro da classe `FrmFornecedor.java`:

```java
private void limparCampos() {

    textID.setText("");
    textNome.setText("");
    textFone.setText("");
    textEmail.setText("");
    textSite.setText("");

    textNome.requestFocus();
}
```

#### Chamando o método após o cadastro

```java
controller.adicionar(fornecedor);

JOptionPane.showMessageDialog(
    null,
    "Fornecedor adicionado com sucesso."
);

limparCampos();
```

### 9.2. Cuidado Importante: Confirmação de Cadastro e Retorno do Controller

Na implementação apresentada, o método:

```java
public void adicionar(Fornecedor fornecedor)
```

Possui retorno `void` e trata as exceções internamente.

Isso significa que a `View` não consegue saber se a inserção realmente funcionou.

Por exemplo, se ocorrer um erro de conexão com o MySQL, o Controller imprime o erro no console, mas o código da tela continua executando e pode mostrar:

```text
Fornecedor adicionado com sucesso.
```

Isso gera uma falsa confirmação para o usuário.

#### Uma solução melhor: retornar `boolean`

O Controller pode retornar `true` quando a inserção funcionar e `false` quando ocorrer uma falha.

Exemplo de implementação melhorada:

```java
public boolean adicionar(Fornecedor fornecedor) {

    String sql = """
        INSERT INTO fornecedores (nome, fone, email, site)
        VALUES (?, ?, ?, ?)
        """;

    try (
        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql)
    ) {

        stmt.setString(1, fornecedor.getNome());
        stmt.setString(2, fornecedor.getFone());
        stmt.setString(3, fornecedor.getEmail());
        stmt.setString(4, fornecedor.getSite());

        int linhasAfetadas = stmt.executeUpdate();

        return linhasAfetadas > 0;

    } catch (Exception e) {

        System.err.println(
            "Erro ao adicionar fornecedor: " + e.getMessage()
        );

        e.printStackTrace();

        return false;
    }
}
```

Nesse exemplo, utilizamos também o **try-with-resources**.

Ele fecha automaticamente os recursos utilizados, como `Connection` e `PreparedStatement`, mesmo quando ocorre uma exceção.

#### Alterando o evento do botão Adicionar

Na classe `FrmFornecedor.java`, podemos verificar o resultado retornado pelo Controller:

```java
boolean sucesso = controller.adicionar(fornecedor);

if (sucesso) {

    JOptionPane.showMessageDialog(
        null,
        "Fornecedor adicionado com sucesso."
    );

    limparCampos();

} else {

    JOptionPane.showMessageDialog(
        null,
        "Não foi possível adicionar o fornecedor.",
        "Erro",
        JOptionPane.ERROR_MESSAGE
    );
}
```

**Resultado:** a mensagem de sucesso só aparece quando o Controller confirma que pelo menos uma linha foi inserida no banco.

### 9.3. Observação sobre a Validação de Caracteres

A classe `Validador` apresentada nesta aula verifica:

- A quantidade máxima de caracteres.
- O tipo de conteúdo permitido.
- O texto que está sendo inserido.

No formulário atual, as configurações são:

| Campo | Validador aplicado | Limite |
|---|---|---|
| `textNome` | `new Validador(50, "texto")` | 50 caracteres. |
| `textFone` | `new Validador(20)` | 20 caracteres. |
| `textEmail` | `new Validador(50)` | 50 caracteres. |
| `textSite` | Nenhum validador configurado. | Sem limite definido pela classe `Validador`. |

**Importante:** limitar os caracteres não significa validar completamente um telefone, e-mail ou endereço de site. A classe apresentada controla a entrada de texto, mas não verifica se os dados possuem um formato realmente válido.

---

## 10. Resumo Relâmpago

1. A classe `Validador` estende `PlainDocument` para limitar caracteres e filtrar tipos de dados em `JTextField`.
2. A interceptação de caracteres ocorre no método `insertString()` antes da exibição do conteúdo na tela.
3. A camada `controller.FornecedorController` contém a lógica de negócio e as operações de banco de dados relacionadas ao CRUD.
4. O uso de `PreparedStatement` com parâmetros `?` ajuda a prevenir ataques de SQL Injection.
5. Os índices dos parâmetros `?` no `PreparedStatement` começam em 1 (`stmt.setString(1, ...)`).
6. O método `stmt.executeUpdate()` é utilizado para executar comandos `INSERT`, `UPDATE` e `DELETE`.
7. O método `isBlank()` verifica se um campo está vazio ou preenchido apenas com espaços em branco.
8. O método `text.requestFocus()` posiciona o foco do teclado diretamente no campo desejado.
9. Janelas modais (`setModal(true)`) impedem a interação com outras janelas da aplicação enquanto o diálogo estiver aberto.
10. O teste no MySQL Workbench, utilizando `SELECT * FROM fornecedores;`, permite verificar se o registro foi gravado.

---

## 11. Guia Rápido de Memorização

### Inserção de Dados via JDBC (`PreparedStatement`)

```java
String sql = "INSERT INTO tabela (c1, c2) VALUES (?, ?)";

PreparedStatement stmt = con.prepareStatement(sql);

stmt.setString(1, model.getCampo1());
stmt.setString(2, model.getCampo2());

stmt.executeUpdate();

stmt.close();
```

### Aplicando Validação no `JTextField`

```java
// Limita a 50 caracteres do tipo texto
textCampo.setDocument(new Validador(50, "texto"));

// Limita a 10 dígitos inteiros
textCampo.setDocument(new Validador(10, "inteiro"));
```

### Validando Campo Obrigatório

```java
if (textNome.getText().isBlank()) {

    JOptionPane.showMessageDialog(
        null,
        "Preencha o nome."
    );

    textNome.requestFocus();
}
```

### Configurando Janela Modal

```java
setModal(true);
```

### Executando uma Consulta de Verificação no MySQL

```sql
USE blpdv;

SELECT * FROM fornecedores;
```

---

## 12. Resultado da Aula

Nesta aula, o projeto BL-PDV avançou em três áreas principais: **validação de dados, organização da arquitetura MVC e integração com o MySQL**.

| Área do Projeto | Resultado |
|---|---|
| **Validador** | Classe criada para limitar caracteres e filtrar tipos de entrada. |
| **Controller** | Classe `FornecedorController` criada para executar a inserção no banco. |
| **Model** | Classe `Fornecedor` utilizada para transportar os dados do cadastro. |
| **View** | Formulário `FrmFornecedor` conectado à camada Controller. |
| **Validação de Campos** | Nome e telefone definidos como campos obrigatórios. |
| **PreparedStatement** | Inserção parametrizada para reduzir o risco de SQL Injection. |
| **Janela Modal** | Formulário bloqueia a interação com a janela principal enquanto está aberto. |
| **Experiência do Usuário** | Cursor de mãozinha e dicas nos botões. |
| **Persistência** | Dados verificados por consulta no MySQL Workbench. |

### Próximas Etapas do CRUD

Nesta aula, foi implementada a operação **Create (Inserir)**.

O CRUD completo possui quatro operações:

| Operação | Significado | Função |
|---|---|---|
| **C — Create** | Criar | Inserir novos registros. |
| **R — Read** | Ler | Consultar registros existentes. |
| **U — Update** | Atualizar | Modificar registros existentes. |
| **D — Delete** | Excluir | Remover registros. |

As próximas etapas naturais do módulo de fornecedores serão implementar a consulta, a atualização e a exclusão de registros.

**Conclusão:** nesta aula, aprendi a validar entradas com `PlainDocument`, conectar a interface à camada Controller, transportar informações por meio do Model e realizar a primeira operação de persistência utilizando JDBC e `PreparedStatement`. Com isso, o cadastro de fornecedores passou a fazer parte efetiva do sistema BL-PDV.

---

# Operações CRUD: Pesquisa (Read), Edição (Update), Limpeza de Formulário e Exclusão (Delete) em Java Swing — Projeto BL-PDV

# PARTE 1 — Pesquisa, Edição e Limpeza de Formulário

## 1. Visão Geral

Nesta etapa, dei continuidade à construção do módulo de fornecedores do **BL-PDV**, avançando na implementação dos métodos **Read (Leitura/Busca)** e **Update (Atualização/Edição)** do ciclo CRUD.

Foram integradas as seguintes funcionalidades:

1. **Limpeza de Campos (`limparCampos()`):** implementação de um método utilitário acionado pelo botão `btnLimpar` para redefinir os componentes visuais e reabilitar o botão `btnAdicionar`.
2. **Pesquisa por Nome (`buscar()`):** consulta ao banco de dados MySQL utilizando a instrução SQL `LIKE` com os caracteres coringa `%` e a interface `ResultSet`.
3. **Preenchimento Automático:** quando um fornecedor é encontrado, seus dados são carregados no formulário e o botão `btnAdicionar` é desabilitado para evitar uma nova inserção acidental.
4. **Mapeamento da Tecla Enter (`setDefaultButton()`):** associação do botão `btnBuscar` ao acionamento da tecla Enter no formulário.
5. **Edição de Dados (`editarFornecedor()`):** execução do comando SQL `UPDATE`, filtrado pela chave primária `idFornecedor`, permitindo alterar nome, telefone, e-mail e site.

---

## 2. Entendendo os Conceitos

### 2.1. O Ciclo de Vida dos Estados do Formulário (Inserção vs. Edição)

Em formulários de cadastro comerciais, a interface precisa alternar entre dois modos de operação para evitar erros do usuário.

#### Modo Inserção (Novo Registro)

- O campo `textID` está vazio.
- O botão `btnAdicionar` está habilitado.
- O operador digita os dados e clica em "Adicionar".
- O sistema realiza a inserção de um novo registro no banco de dados.

#### Modo Edição (Registro Existente)

- O operador realiza uma busca com sucesso.
- Os dados do fornecedor são carregados na tela.
- O campo `textID` exibe o código do registro encontrado.
- O botão `btnAdicionar` fica desabilitado.
- O operador pode editar os dados existentes ou limpar o formulário para voltar ao modo de inserção.

### Representação do fluxo

```text
                   +--------------------------+
                   |  Formulário Inicializado |
                   | (btnAdicionar Habilitado)|
                   +--------------------------+
                               |
             +-----------------+-----------------+
             |                                   |
     [Clique em Buscar]                   [Clique em Limpar]
             |                                   |
             v                                   v
+-----------------------+              +---------------------+
| Fornecedor Encontrado |              |  Campos Resetados   |
| (btnAdicionar FALSE)  |              | (btnAdicionar TRUE) |
+-----------------------+              +---------------------+
```

### 2.2. Pesquisa Flexível com o Operador SQL `LIKE`

Em vez de exigir que o usuário digite o nome exato e completo do fornecedor, utilizamos o operador SQL `LIKE` com o caractere coringa `%`.

Exemplo:

```sql
SELECT * FROM fornecedores
WHERE nome LIKE '%Tatuapé%';
```

Isso permite localizar fornecedores mesmo que o operador digite apenas parte do nome.

Por exemplo, pesquisar por `"Tatuapé"` pode encontrar:

```text
Distribuidora Senac Tatuapé Ltda
```

No JDBC, utilizamos:

```java
stmt.setString(1, "%" + nome + "%");
```

Assim, o valor pesquisado é enviado ao primeiro parâmetro da instrução SQL.

### 2.3. A Interface `ResultSet` (Navegação de Resultados)

Quando executamos um `SELECT` no banco através do método:

```java
stmt.executeQuery();
```

O MySQL devolve os resultados da consulta encapsulados em um objeto `ResultSet`.

O método:

```java
rs.next();
```

Move o cursor para a próxima linha do resultado.

#### Possíveis resultados

- **Retorna `true`:** indica que existe uma linha disponível para leitura.
- **Retorna `false`:** indica que não existem mais linhas disponíveis.

Quando encontramos um registro, extraímos seus valores utilizando:

```java
rs.getInt("idFornecedor");
rs.getString("nome");
```

---

## 3. Conceitos Fundamentais

### 3.1. Associação da Tecla Enter via `getRootPane().setDefaultButton()`

Permite configurar um botão padrão para ser acionado automaticamente quando o usuário pressionar a tecla Enter em um formulário `JDialog`.

Exemplo:

```java
getRootPane().setDefaultButton(btnBuscar);
```

**Resultado:** o usuário pode digitar o nome do fornecedor e pressionar Enter para executar a busca, sem precisar clicar manualmente no botão.

### 3.2. O Método SQL `UPDATE` com Filtro `WHERE`

A instrução SQL utilizada para alterar dados é:

```sql
UPDATE fornecedores
SET nome = ?, fone = ?, email = ?, site = ?
WHERE idFornecedor = ?;
```

A cláusula `WHERE` identifica exatamente qual registro deverá ser atualizado.

**Atenção:** utilizar `UPDATE` sem `WHERE` pode modificar todos os registros da tabela.

### 3.3. Conversão de Tipos com `Integer.parseInt()` e `String.valueOf()`

Durante a comunicação entre o formulário e o banco, precisamos converter o ID entre `String` e `int`.

#### `String.valueOf(int)`

Converte um número inteiro em texto.

Exemplo:

```java
textID.setText(String.valueOf(f.getIdFornecedor()));
```

Se o ID for `1`, o campo receberá o texto `"1"`.

#### `Integer.parseInt(String)`

Converte uma String numérica em um número inteiro.

Exemplo:

```java
fornecedor.setIdFornecedor(
    Integer.parseInt(textID.getText())
);
```

Isso permite enviar o ID ao Controller como um valor inteiro.

**Atenção:** se a String estiver vazia ou possuir caracteres que não representam um número inteiro, poderá ocorrer uma `NumberFormatException`.

---

## 4. Código / Exemplos Práticos

### Arquivo 1: Camada Controller com Create, Read e Update (`FornecedorController.java`)

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import database.Database;
import model.Fornecedor;

/**
 * Controller responsável pelo processamento de regras de negócio
 * e operações CRUD de Fornecedores.
 *
 * @author Bruss Loza
 */
public class FornecedorController {

    private Database database = new Database();

    // =========================================================================
    // 1. CRUD CREATE - ADICIONAR FORNECEDOR
    // =========================================================================

    public void adicionar(Fornecedor fornecedor) {

        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site)
            VALUES (?, ?, ?, ?)
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {

            System.err.println(
                "Erro ao adicionar fornecedor: " + e.getMessage()
            );

            e.printStackTrace();
        }
    }

    // =========================================================================
    // 2. CRUD READ - BUSCAR FORNECEDOR POR NOME
    // =========================================================================

    public Fornecedor buscar(String nome) {

        String sql = """
            SELECT idFornecedor, nome, fone, email, site
            FROM fornecedores
            WHERE nome LIKE ?
            """;

        Fornecedor fornecedor = null;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            // Adiciona os caracteres coringa % para busca parcial
            stmt.setString(1, "%" + nome + "%");

            ResultSet rs = stmt.executeQuery();

            // Se encontrar ao menos um registro correspondente
            if (rs.next()) {

                fornecedor = new Fornecedor();

                fornecedor.setIdFornecedor(
                    rs.getInt("idFornecedor")
                );

                fornecedor.setNome(
                    rs.getString("nome")
                );

                fornecedor.setFone(
                    rs.getString("fone")
                );

                fornecedor.setEmail(
                    rs.getString("email")
                );

                fornecedor.setSite(
                    rs.getString("site")
                );
            }

            // Encerramento dos recursos de banco
            rs.close();
            stmt.close();
            con.close();

            return fornecedor;

        } catch (Exception e) {

            System.err.println(
                "Erro ao buscar fornecedor: " + e.getMessage()
            );

            e.printStackTrace();

            return null;
        }
    }

    // =========================================================================
    // 3. CRUD UPDATE - EDITAR FORNECEDOR EXISTENTE
    // =========================================================================

    public void editarFornecedor(Fornecedor fornecedor) {

        String sql = """
            UPDATE fornecedores
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idFornecedor = ?
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            // Preenchimento dos parâmetros ordenados (1 a 5)
            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.setInt(
                5,
                fornecedor.getIdFornecedor()
            );

            // Executa a alteração na tabela
            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {

            System.err.println(
                "Erro ao editar fornecedor: " + e.getMessage()
            );

            e.printStackTrace();
        }
    }
}
```

### Arquivo 2: Formulário Modal de Fornecedores (`FrmFornecedor.java`)

```java
package view;

import java.awt.Cursor;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

/**
 * Interface Gráfica de Cadastro, Consulta, Edição e Limpeza de Fornecedores.
 */
public class FrmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;

    private JLabel lblID;
    private JTextField textID;
    private JTextField textNome;
    private JLabel lblNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JLabel lblFone;
    private JLabel lblEmail;
    private JTextField textSite;
    private JLabel lblSite;

    // Botões de Ação
    private JButton btnAdicionar;
    private JButton btnLimpar;
    private JButton btnBuscar;
    private JButton btnEditar;

    public static void main(String[] args) {

        FlatDarkLaf.setup();

        try {

            FrmFornecedor dialog = new FrmFornecedor();

            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmFornecedor() {

        setModal(true);
        setResizable(false);
        setTitle("Fornecedores");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
            FrmFornecedor.class.getResource("/img/fornecedor.png")
        ));

        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null);

        // Instanciação da camada MVC
        FornecedorController controller = new FornecedorController();
        Fornecedor fornecedor = new Fornecedor();

        // --- CAMPOS DO FORMULÁRIO ---

        lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 19, 17);

        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false);
        textID.setBounds(29, 10, 96, 20);

        getContentPane().add(textID);
        textID.setColumns(10);

        lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 44, 48, 17);

        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);

        getContentPane().add(textNome);
        textNome.setDocument(new Validador(50, "texto"));

        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);

        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 121, 20);

        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20));

        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);

        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);

        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50));

        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 138, 32, 17);

        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);

        getContentPane().add(textSite);

        // --- BOTÃO BUSCAR (CRUD READ) ---

        btnBuscar = new JButton("Buscar");

        btnBuscar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Informe o nome do fornecedor"
                    );

                    textNome.requestFocus();

                } else {

                    String nome = textNome.getText();

                    Fornecedor f = controller.buscar(nome);

                    if (f != null) {

                        textID.setText(
                            String.valueOf(f.getIdFornecedor())
                        );

                        textNome.setText(f.getNome());
                        textFone.setText(f.getFone());
                        textEmail.setText(f.getEmail());
                        textSite.setText(f.getSite());

                        // Bloqueia adição de duplicados
                        btnAdicionar.setEnabled(false);

                    } else {

                        JOptionPane.showMessageDialog(
                            null,
                            "Fornecedor não cadastrado"
                        );

                        limparCampos();
                    }
                }
            }
        });

        btnBuscar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnBuscar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/buscar.png")
        ));

        btnBuscar.setBounds(350, 37, 126, 33);

        getContentPane().add(btnBuscar);

        // Associa a tecla Enter ao botão Buscar
        getRootPane().setDefaultButton(btnBuscar);

        // --- BOTÃO ADICIONAR (CRUD CREATE) ---

        btnAdicionar = new JButton("");

        btnAdicionar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o nome do fornecedor."
                    );

                    textNome.requestFocus();

                } else if (textFone.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o telefone do fornecedor."
                    );

                    textFone.requestFocus();

                } else {

                    // Transferência dos dados para o Model
                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    // Envio do objeto Model para o Controller
                    controller.adicionar(fornecedor);

                    JOptionPane.showMessageDialog(
                        null,
                        "Fornecedor adicionado com sucesso."
                    );

                    limparCampos();
                }
            }
        });

        btnAdicionar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnAdicionar.setToolTipText("Adicionar");

        btnAdicionar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/adicionar.png")
        ));

        btnAdicionar.setBounds(29, 338, 89, 73);

        getContentPane().add(btnAdicionar);

        // --- BOTÃO EDITAR (CRUD UPDATE) ---

        btnEditar = new JButton("");

        btnEditar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o nome do fornecedor"
                    );

                    textNome.requestFocus();

                } else if (textFone.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o telefone do fornecedor"
                    );

                    textFone.requestFocus();

                } else if (textEmail.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o email do fornecedor"
                    );

                    textEmail.requestFocus();

                } else if (textSite.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o site do fornecedor"
                    );

                    textSite.requestFocus();

                } else {

                    fornecedor.setIdFornecedor(
                        Integer.parseInt(textID.getText())
                    );

                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.editarFornecedor(fornecedor);

                    JOptionPane.showMessageDialog(
                        null,
                        "Dados do fornecedor alterados com sucesso."
                    );

                    limparCampos();
                }
            }
        });

        btnEditar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnEditar.setToolTipText("Editar");

        btnEditar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/editar.png")
        ));

        btnEditar.setBounds(135, 338, 89, 73);

        getContentPane().add(btnEditar);

        // --- BOTÃO LIMPAR CAMPOS ---

        btnLimpar = new JButton("");

        btnLimpar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {
                limparCampos();
            }
        });

        btnLimpar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnLimpar.setToolTipText("Limpar campos");

        btnLimpar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/limpar.png")
        ));

        btnLimpar.setBounds(241, 338, 89, 73);

        getContentPane().add(btnLimpar);
    }

    /**
     * Reseta todos os campos de texto do formulário
     * e reabilita o botão Adicionar.
     */
    void limparCampos() {

        textID.setText(null);
        textNome.setText(null);
        textFone.setText(null);
        textEmail.setText(null);
        textSite.setText(null);

        btnAdicionar.setEnabled(true);

        textNome.requestFocus();
    }
}
```

---

## 5. Desmontando o Código

### 5.1. Desmontando a Busca com `ResultSet` em `FornecedorController`

Trecho principal:

```java
stmt.setString(1, "%" + nome + "%");

ResultSet rs = stmt.executeQuery();

if (rs.next()) {

    fornecedor = new Fornecedor();

    fornecedor.setIdFornecedor(
        rs.getInt("idFornecedor")
    );

    fornecedor.setNome(
        rs.getString("nome")
    );

    // ...
}
```

#### Explicação

**1. `stmt.setString(1, "%" + nome + "%")`**

Adiciona os caracteres coringa `%` antes e depois do nome pesquisado.

Se o usuário pesquisar por `"Senac"`, a consulta enviada ao MySQL será equivalente a:

```sql
WHERE nome LIKE '%Senac%'
```

Isso permite encontrar qualquer registro cujo nome contenha a palavra pesquisada.

**2. `ResultSet rs = stmt.executeQuery()`**

Executa a consulta de leitura (`SELECT`) e retorna uma tabela de resultados.

**3. `if (rs.next())`**

Avança o cursor do `ResultSet` para a primeira linha disponível.

Se a busca retornar dados, instancia o objeto `Fornecedor` e preenche seus atributos utilizando os nomes das colunas da tabela SQL.

Exemplos:

```java
rs.getInt("idFornecedor");
rs.getString("nome");
```

### 5.2. Desmontando a Edição SQL (`editarFornecedor()`)

Trecho principal:

```java
String sql = """
    UPDATE fornecedores
    SET nome = ?, fone = ?, email = ?, site = ?
    WHERE idFornecedor = ?
    """;

PreparedStatement stmt = con.prepareStatement(sql);

stmt.setString(1, fornecedor.getNome());
stmt.setString(2, fornecedor.getFone());
stmt.setString(3, fornecedor.getEmail());
stmt.setString(4, fornecedor.getSite());

stmt.setInt(5, fornecedor.getIdFornecedor());

stmt.executeUpdate();
```

#### Mapeamento dos parâmetros

| Parâmetro | Campo atualizado |
|---|---|
| `1` | `nome` |
| `2` | `fone` |
| `3` | `email` |
| `4` | `site` |
| `5` | `idFornecedor` (utilizado na cláusula `WHERE`). |

O comando:

```java
stmt.setInt(5, fornecedor.getIdFornecedor());
```

Passa a chave primária inteira, recuperada do campo `textID`, para garantir que apenas o registro identificado seja atualizado.

---

## 6. Passo a Passo: Testando Busca, Edição e Limpeza

### Passo 1: Iniciar a Aplicação e Abrir o Cadastro

- Execute `Main.java` no Eclipse.
- Clique no botão **Fornecedores**.

### Passo 2: Realizar uma Busca por Nome (Read)

- No campo Nome, digite o nome de um fornecedor já cadastrado ou apenas parte dele.
- Pressione a tecla Enter para acionar o botão `btnBuscar`.
- Observe que os campos ID, Fone, Email e Site são preenchidos automaticamente.
- Observe que o botão Adicionar fica desabilitado, impedindo uma nova inserção acidental.

### Passo 3: Editar os Dados (Update)

- Altere o número de telefone no campo `textFone` ou o e-mail no campo `textEmail`.
- Clique no botão Editar (`btnEditar`).
- Observe a mensagem de confirmação.
- Note que o método `limparCampos()` é chamado automaticamente, limpando a tela e reabilitando o botão Adicionar.

### Passo 4: Confirmar as Alterações no MySQL Workbench

No MySQL Workbench, execute:

```sql
USE blpdv;

SELECT * FROM fornecedores;
```

Verifique se as alterações foram gravadas corretamente na linha correspondente ao `idFornecedor`.

---

## 7. Tabelas Comparativas

### Tabela 1: Métodos CRUD Implementados até o Momento

| Operação | Comando SQL | Método no Controller | Método JDBC | Ação na Interface |
|---|---|---|---|---|
| **Create (Criar)** | `INSERT INTO` | `adicionar(fornecedor)` | `executeUpdate()` | Botão `btnAdicionar`. |
| **Read (Ler)** | `SELECT ... WHERE` | `buscar(nome)` | `executeQuery()` | Botão `btnBuscar` / tecla Enter. |
| **Update (Editar)** | `UPDATE ... WHERE` | `editarFornecedor(fornecedor)` | `executeUpdate()` | Botão `btnEditar`. |

### Tabela 2: Controle de Interface Conforme o Estado da Busca

| Estado da Tela | `textID` | `btnAdicionar` | Botões `btnEditar` / `btnLimpar` |
|---|---|---|---|
| Inicial / Após Limpar | Vazio. | Habilitado (`true`). | Disponíveis para uso. |
| Após Busca com Sucesso | Preenchido com ID. | Desabilitado (`false`). | Prontos para editar ou limpar. |

---

## 8. Erros Comuns e Cuidados

### 8.1. Esquecer a Cláusula `WHERE` no SQL de Update

**Perigoso:**

```sql
UPDATE fornecedores
SET nome = 'Empresa X',
    fone = '11 0000-0000';
```

Esse comando pode atualizar todos os fornecedores da tabela com os mesmos dados.

**Correto:**

```sql
UPDATE fornecedores
SET nome = ?, fone = ?
WHERE idFornecedor = ?;
```

A cláusula `WHERE` é indispensável para identificar o registro que será alterado.

### 8.2. Erro de Conversão `NumberFormatException` na Edição

Se o usuário clicar no botão Editar com o formulário em branco, sem ter realizado uma busca prévia, o campo `textID` estará vazio.

Ao executar:

```java
Integer.parseInt(textID.getText());
```

O Java poderá disparar uma exceção `NumberFormatException`.

**Solução:** verificar se `textID` está preenchido antes de fazer a conversão.

Exemplo:

```java
if (textID.getText().isBlank()) {

    JOptionPane.showMessageDialog(
        null,
        "Busque um fornecedor antes de editar."
    );

    textNome.requestFocus();

    return;
}
```

### 8.3. Falha de Extensão das Imagens dos Botões

As imagens dos botões precisam ter nomes e extensões padronizados.

Exemplo de possíveis arquivos:

```text
adicionar.png
buscar.png
editar.png
limpar.png
```

**Cuidado:** se o código procurar `limpar.jpg`, mas o arquivo estiver salvo como `limpar.png`, o Java não encontrará a imagem no caminho informado.

---

## 9. Conteúdo Complementar e Aprofundamento

### 9.1. Busca com Múltiplos Resultados

O operador:

```sql
LIKE '%nome%'
```

Pode encontrar mais de um fornecedor com nomes parecidos.

Exemplo:

```text
Distribuidora A
Distribuidora B
Distribuidora Senac
```

Se o usuário pesquisar por `"Distribuidora"`, a consulta poderá retornar todos esses registros.

Entretanto, a implementação atual utiliza:

```java
if (rs.next())
```

Isso significa que apenas o primeiro registro retornado é carregado no formulário.

Em etapas futuras, essa funcionalidade poderá evoluir para uma lista de seleção ou uma tabela (`JTable`) quando a busca encontrar vários resultados.

### 9.2. Cuidado com o Retorno do Controller

Na implementação apresentada, os métodos `adicionar()` e `editarFornecedor()` possuem retorno `void`.

Isso significa que a View não consegue saber se a operação realmente foi concluída.

Por exemplo: se ocorrer uma falha de conexão com o MySQL, o Controller poderá imprimir o erro no console, mas a tela ainda poderá exibir a mensagem de sucesso.

Uma melhoria é fazer esses métodos retornarem `boolean`:

- `true`: operação realizada com sucesso.
- `false`: operação não realizada.

Também é possível utilizar `try-with-resources` para fechar automaticamente os recursos JDBC.

### 9.3. Diferença entre Limpar e Editar

As duas ações possuem finalidades diferentes:

- **Limpar:** apaga os dados da tela e retorna o formulário para o modo de inserção.
- **Editar:** utiliza o ID do fornecedor encontrado para alterar os dados do registro existente no banco.

O método `limparCampos()` não exclui nem modifica registros no MySQL. Ele apenas altera o estado visual do formulário.

---

## 10. Resumo Relâmpago — Parte 1

1. O método `limparCampos()` apaga os textos do formulário e reabilita o botão `btnAdicionar`.
2. A busca utiliza o operador SQL `LIKE` com `%` para permitir pesquisas parciais.
3. O método `stmt.executeQuery()` executa o `SELECT` e retorna um objeto `ResultSet`.
4. O método `rs.next()` avança o cursor e verifica se existem resultados na consulta.
5. O comando `getRootPane().setDefaultButton(btnBuscar)` vincula a tecla Enter ao botão Buscar.
6. Ao localizar um fornecedor, o botão `btnAdicionar` é desabilitado com `setEnabled(false)`.
7. O comando SQL `UPDATE fornecedores SET ... WHERE idFornecedor = ?` altera os dados no banco.
8. A conversão da chave primária para atualização é feita por `Integer.parseInt(textID.getText())`.
9. É obrigatório incluir a cláusula `WHERE` no `UPDATE` para evitar alterar todas as linhas da tabela.
10. O teste no MySQL Workbench, utilizando `SELECT * FROM fornecedores;`, permite verificar as alterações.

---

## 11. Guia Rápido de Memorização — Parte 1

### Consulta SQL Parcial (Read)

```java
String sql = """
    SELECT * FROM fornecedores
    WHERE nome LIKE ?
    """;

PreparedStatement stmt = con.prepareStatement(sql);

stmt.setString(1, "%" + nome + "%");

ResultSet rs = stmt.executeQuery();

if (rs.next()) {
    // Carrega os dados do fornecedor
}
```

### Alteração SQL por ID (Update)

```java
String sql = """
    UPDATE fornecedores
    SET nome = ?, fone = ?, email = ?, site = ?
    WHERE idFornecedor = ?
    """;

PreparedStatement stmt = con.prepareStatement(sql);

stmt.setString(1, f.getNome());
stmt.setString(2, f.getFone());
stmt.setString(3, f.getEmail());
stmt.setString(4, f.getSite());

stmt.setInt(5, f.getIdFornecedor());

stmt.executeUpdate();
```

### Limpar Formulário

```java
void limparCampos() {

    textID.setText(null);
    textNome.setText(null);
    textFone.setText(null);
    textEmail.setText(null);
    textSite.setText(null);

    btnAdicionar.setEnabled(true);

    textNome.requestFocus();
}
```

---

# PARTE 2 — Conclusão do CRUD: Exclusão de Registros (Delete) com Confirmação Visual em Java Swing

## 12. Visão Geral

Nesta etapa, finalizei o ciclo completo do **CRUD (Create, Read, Update, Delete)** no cadastro de fornecedores do BL-PDV ao implementar a funcionalidade de **Exclusão de Registros (Delete)**.

Com esse avanço:

1. Criei o botão de exclusão (`btnExcluir`) na interface gráfica `FrmFornecedor.java`, integrando uma caixa de diálogo de confirmação com `JOptionPane.showConfirmDialog()`.
2. Implementei o método `excluir(int idFornecedor)` na classe `FornecedorController.java`, utilizando o comando SQL `DELETE FROM fornecedores WHERE idFornecedor = ?` com `PreparedStatement`.
3. Completei o fluxo de integração entre View, Controller e banco de dados.
4. Testei a busca, a confirmação visual de exclusão, a limpeza automática da tela e a verificação final da tabela no MySQL Workbench.

---

## 13. Entendendo o Conceito

### 13.1. Operações Destrutivas e Caixas de Confirmação

No desenvolvimento de sistemas de gestão, a exclusão física de um registro da base de dados é uma ação que pode causar perda permanente de informações.

Se o operador clicar no botão "Excluir" por engano, os dados poderão ser removidos do banco.

Por esse motivo, não devemos executar um `DELETE` diretamente ao clicar no botão.

Utilizamos uma caixa de diálogo de confirmação visual com:

```java
JOptionPane.showConfirmDialog();
```

O sistema só executa a instrução no banco se o usuário clicar explicitamente na opção **Sim** (`YES_OPTION`).

#### Analogia da Lixeira do Sistema Operacional

Imagine que você selecionou um arquivo importante no computador.

Quando aperta Delete, o sistema operacional pode exibir a pergunta:

"Tem certeza de que deseja excluir este arquivo?"

A caixa `JOptionPane.showConfirmDialog()` funciona de maneira semelhante: ela solicita que o usuário confirme antes de executar a ação.

### 13.2. O Ciclo Completo do CRUD no Projeto BL-PDV

Com a funcionalidade de exclusão, o módulo de fornecedores passa a possuir as quatro operações principais do CRUD.

```text
                         +------------------------+
                         |  FORMULÁRIO (VIEW)     |
                         |   (FrmFornecedor.java) |
                         +------------------------+
                                      |
       +-------------------+----------+----------+-------------------+
       |                   |                     |                   |
  [1. CREATE]          [2. READ]             [3. UPDATE]         [4. DELETE]
  btnAdicionar         btnBuscar             btnEditar           btnExcluir
       |                   |                     |                   |
       v                   v                     v                   v
+-------------------------------------------------------------------------------------+
|                             CAMADA CONTROLLER                                      |
|                          (FornecedorController.java)                              |
+-------------------------------------------------------------------------------------+
       |                   |                     |                   |
       | INSERT INTO       | SELECT FROM         | UPDATE SET        | DELETE FROM
       v                   v                     v                   v
+-------------------------------------------------------------------------------------+
|                              BANCO DE DADOS MYSQL                                  |
|                                (Tabela fornecedores)                              |
+-------------------------------------------------------------------------------------+
```

### 13.3. `JOptionPane.showConfirmDialog()`

É um método estático do Swing responsável por exibir uma janela de confirmação.

Pode apresentar opções como:

- Sim.
- Não.
- Cancelar.

Sintaxe:

```java
JOptionPane.showConfirmDialog(
    parent,
    mensagem,
    titulo,
    tipoDeOpcao
);
```

O método retorna um valor inteiro representando a escolha do usuário.

Constantes importantes:

| Constante | Significado |
|---|---|
| `JOptionPane.YES_OPTION` | Usuário escolheu Sim. |
| `JOptionPane.NO_OPTION` | Usuário escolheu Não. |
| `JOptionPane.CANCEL_OPTION` | Usuário escolheu Cancelar, quando essa opção está disponível. |

### 13.4. `DELETE FROM` com `WHERE`

O comando SQL utilizado para remover registros é:

```sql
DELETE FROM fornecedores
WHERE idFornecedor = ?;
```

A cláusula `WHERE` identifica qual registro será removido.

**Atenção crítica:** a inclusão do filtro `WHERE idFornecedor = ?` é obrigatória para excluir somente o fornecedor selecionado.

Sem essa cláusula, o comando pode apagar todos os registros da tabela.

### 13.5. Captura do ID para Exclusão

Diferentemente da busca, que utiliza o campo de texto do nome, a exclusão deve utilizar a chave primária `idFornecedor`.

Isso garante que o sistema tente remover o registro exato que foi carregado na tela.

O ID é obtido por:

```java
int idFornecedor = Integer.parseInt(textID.getText());
```

---

## 14. Código / Exemplos Práticos — CRUD Completo

### Arquivo 1: Camada Controller com CRUD Completo (`FornecedorController.java`)

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import database.Database;
import model.Fornecedor;

/**
 * Controller responsável pelo processamento do CRUD completo
 * da tabela 'fornecedores'.
 *
 * @author Bruss Loza
 */
public class FornecedorController {

    private Database database = new Database();

    // =========================================================================
    // 1. CRUD CREATE - ADICIONAR FORNECEDOR
    // =========================================================================

    public void adicionar(Fornecedor fornecedor) {

        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site)
            VALUES (?, ?, ?, ?)
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {

            System.err.println(
                "Erro ao adicionar fornecedor: " + e.getMessage()
            );

            e.printStackTrace();
        }
    }

    // =========================================================================
    // 2. CRUD READ - BUSCAR FORNECEDOR POR NOME
    // =========================================================================

    public Fornecedor buscar(String nome) {

        String sql = """
            SELECT idFornecedor, nome, fone, email, site
            FROM fornecedores
            WHERE nome LIKE ?
            """;

        Fornecedor fornecedor = null;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, "%" + nome + "%");

            ResultSet rs = stmt.executeQuery();

            if (rs.next()) {

                fornecedor = new Fornecedor();

                fornecedor.setIdFornecedor(
                    rs.getInt("idFornecedor")
                );

                fornecedor.setNome(
                    rs.getString("nome")
                );

                fornecedor.setFone(
                    rs.getString("fone")
                );

                fornecedor.setEmail(
                    rs.getString("email")
                );

                fornecedor.setSite(
                    rs.getString("site")
                );
            }

            rs.close();
            stmt.close();
            con.close();

            return fornecedor;

        } catch (Exception e) {

            System.err.println(
                "Erro ao buscar fornecedor: " + e.getMessage()
            );

            e.printStackTrace();

            return null;
        }
    }

    // =========================================================================
    // 3. CRUD UPDATE - EDITAR FORNECEDOR EXISTENTE
    // =========================================================================

    public void editarFornecedor(Fornecedor fornecedor) {

        String sql = """
            UPDATE fornecedores
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idFornecedor = ?
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.setInt(
                5,
                fornecedor.getIdFornecedor()
            );

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {

            System.err.println(
                "Erro ao editar fornecedor: " + e.getMessage()
            );

            e.printStackTrace();
        }
    }

    // =========================================================================
    // 4. CRUD DELETE - EXCLUIR FORNECEDOR POR ID
    // =========================================================================

    public void excluir(int idFornecedor) {

        String sql = """
            DELETE FROM fornecedores
            WHERE idFornecedor = ?
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            // Define a chave primária a ser removida
            stmt.setInt(1, idFornecedor);

            // Executa a instrução DELETE no MySQL
            stmt.executeUpdate();

            // Encerra os recursos de banco de dados
            stmt.close();
            con.close();

        } catch (Exception e) {

            System.err.println(
                "Erro ao excluir fornecedor: " + e.getMessage()
            );

            e.printStackTrace();
        }
    }
}
```

### Arquivo 2: Formulário Modal com CRUD Completo (`FrmFornecedor.java`)

```java
package view;

import java.awt.Cursor;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

/**
 * Interface Gráfica com Suporte Completo ao CRUD de Fornecedores.
 */
public class FrmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;

    private JLabel lblID;
    private JTextField textID;
    private JTextField textNome;
    private JLabel lblNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JLabel lblFone;
    private JLabel lblEmail;
    private JTextField textSite;
    private JLabel lblSite;

    // Botões de Ação do CRUD
    private JButton btnAdicionar;
    private JButton btnLimpar;
    private JButton btnBuscar;
    private JButton btnEditar;
    private JButton btnExcluir;

    public static void main(String[] args) {

        FlatDarkLaf.setup();

        try {

            FrmFornecedor dialog = new FrmFornecedor();

            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmFornecedor() {

        setModal(true);
        setResizable(false);
        setTitle("Fornecedores");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
            FrmFornecedor.class.getResource("/img/fornecedor.png")
        ));

        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null);

        // Instanciação da camada de controle e modelo
        FornecedorController controller = new FornecedorController();
        Fornecedor fornecedor = new Fornecedor();

        // --- COMPONENTES VISUAIS DA TELA ---

        lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 19, 17);

        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false);
        textID.setBounds(29, 10, 96, 20);

        getContentPane().add(textID);
        textID.setColumns(10);

        lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 44, 48, 17);

        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);

        getContentPane().add(textNome);
        textNome.setDocument(new Validador(50, "texto"));

        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);

        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 121, 20);

        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20));

        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);

        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);

        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50));

        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 138, 32, 17);

        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);

        getContentPane().add(textSite);

        // --- BOTÃO BUSCAR (CRUD READ) ---

        btnBuscar = new JButton("Buscar");

        btnBuscar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Informe o nome do fornecedor"
                    );

                    textNome.requestFocus();

                } else {

                    String nome = textNome.getText();

                    Fornecedor f = controller.buscar(nome);

                    if (f != null) {

                        textID.setText(
                            String.valueOf(f.getIdFornecedor())
                        );

                        textNome.setText(f.getNome());
                        textFone.setText(f.getFone());
                        textEmail.setText(f.getEmail());
                        textSite.setText(f.getSite());

                        // Bloqueia adição de registros duplicados
                        btnAdicionar.setEnabled(false);

                    } else {

                        JOptionPane.showMessageDialog(
                            null,
                            "Fornecedor não cadastrado"
                        );

                        limparCampos();
                    }
                }
            }
        });

        getRootPane().setDefaultButton(btnBuscar);

        btnBuscar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnBuscar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/buscar.png")
        ));

        btnBuscar.setBounds(368, 37, 126, 33);

        getContentPane().add(btnBuscar);

        // --- BOTÃO ADICIONAR (CRUD CREATE) ---

        btnAdicionar = new JButton("");

        btnAdicionar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o nome do fornecedor."
                    );

                    textNome.requestFocus();

                } else if (textFone.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o telefone do fornecedor."
                    );

                    textFone.requestFocus();

                } else {

                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.adicionar(fornecedor);

                    JOptionPane.showMessageDialog(
                        null,
                        "Fornecedor adicionado com sucesso."
                    );

                    limparCampos();
                }
            }
        });

        btnAdicionar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnAdicionar.setToolTipText("Adicionar");

        btnAdicionar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/adicionar.png")
        ));

        btnAdicionar.setBounds(29, 338, 89, 73);

        getContentPane().add(btnAdicionar);

        // --- BOTÃO EDITAR (CRUD UPDATE) ---

        btnEditar = new JButton("");

        btnEditar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o nome do fornecedor"
                    );

                    textNome.requestFocus();

                } else if (textFone.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o telefone do fornecedor"
                    );

                    textFone.requestFocus();

                } else {

                    fornecedor.setIdFornecedor(
                        Integer.parseInt(textID.getText())
                    );

                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.editarFornecedor(fornecedor);

                    JOptionPane.showMessageDialog(
                        null,
                        "Dados do fornecedor alterados com sucesso."
                    );

                    limparCampos();
                }
            }
        });

        btnEditar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnEditar.setToolTipText("Editar");

        btnEditar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/editar.png")
        ));

        btnEditar.setBounds(135, 338, 89, 73);

        getContentPane().add(btnEditar);

        // --- BOTÃO EXCLUIR (CRUD DELETE) ---

        btnExcluir = new JButton("");

        btnExcluir.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                // Validação: Garante que um fornecedor foi selecionado
                if (textNome.getText().isBlank()
                        || textID.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Selecione ou busque um fornecedor para excluir."
                    );

                    textNome.requestFocus();

                } else {

                    // Resgata a chave primária
                    int idFornecedor = Integer.parseInt(
                        textID.getText()
                    );

                    // Caixa de confirmação de exclusão
                    int resposta = JOptionPane.showConfirmDialog(
                        null,
                        "Deseja realmente excluir este fornecedor?",
                        "Atenção!",
                        JOptionPane.YES_NO_OPTION,
                        JOptionPane.QUESTION_MESSAGE
                    );

                    // Executa somente se a confirmação for positiva
                    if (resposta == JOptionPane.YES_OPTION) {

                        controller.excluir(idFornecedor);

                        limparCampos();

                        JOptionPane.showMessageDialog(
                            null,
                            "Fornecedor excluído com sucesso."
                        );
                    }
                }
            }
        });

        btnExcluir.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnExcluir.setToolTipText("Excluir");

        btnExcluir.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/excluir.png")
        ));

        btnExcluir.setBounds(241, 338, 89, 73);

        getContentPane().add(btnExcluir);

        // --- BOTÃO LIMPAR CAMPOS ---

        btnLimpar = new JButton("");

        btnLimpar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {
                limparCampos();
            }
        });

        btnLimpar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnLimpar.setToolTipText("Limpar campos");

        btnLimpar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/limpar.png")
        ));

        btnLimpar.setBounds(347, 338, 89, 73);

        getContentPane().add(btnLimpar);
    }

    /**
     * Reseta os campos do formulário e restaura
     * a interface para o modo Inserção.
     */
    void limparCampos() {

        textID.setText(null);
        textNome.setText(null);
        textFone.setText(null);
        textEmail.setText(null);
        textSite.setText(null);

        btnAdicionar.setEnabled(true);

        textNome.requestFocus();
    }
}
```

---

## 15. Desmontando o Código da Exclusão

### 15.1. Desmontando o Evento de Confirmação e Exclusão (`btnExcluir`)

Trecho principal:

```java
int idFornecedor = Integer.parseInt(textID.getText());

int resposta = JOptionPane.showConfirmDialog(
    null,
    "Deseja realmente excluir este fornecedor?",
    "Atenção!",
    JOptionPane.YES_NO_OPTION
);

if (resposta == JOptionPane.YES_OPTION) {

    controller.excluir(idFornecedor);

    limparCampos();

    JOptionPane.showMessageDialog(
        null,
        "Fornecedor excluído com sucesso."
    );
}
```

#### Explicação linha por linha

**1. `Integer.parseInt(textID.getText())`**

Obtém o ID exibido no campo `textID` e converte o texto em um número inteiro.

Esse ID foi carregado anteriormente pela operação de busca.

**2. `JOptionPane.showConfirmDialog(...)`**

Exibe uma janela pop-up perguntando se o usuário realmente deseja excluir o fornecedor.

**3. `if (resposta == JOptionPane.YES_OPTION)`**

Verifica se o usuário confirmou a operação.

- Se clicar em **Sim**, a exclusão será executada.
- Se clicar em **Não**, o bloco será ignorado.
- Se fechar a janela pelo botão `X`, a exclusão também não será executada.

**4. `controller.excluir(idFornecedor)`**

Envia o ID para o método responsável pela exclusão no Controller.

**5. `limparCampos()`**

Limpa o formulário imediatamente após a exclusão.

Isso evita que o operador continue editando ou tentando excluir um registro que acabou de ser removido.

### 15.2. Desmontando a Instrução SQL de Exclusão em `FornecedorController`

Trecho principal:

```java
String sql = """
    DELETE FROM fornecedores
    WHERE idFornecedor = ?
    """;

PreparedStatement stmt = con.prepareStatement(sql);

stmt.setInt(1, idFornecedor);

stmt.executeUpdate();

stmt.close();
con.close();
```

#### Explicação

- **`DELETE FROM fornecedores WHERE idFornecedor = ?`:** instrução SQL que identifica o registro que será apagado.
- **`stmt.setInt(1, idFornecedor)`:** vincula a variável inteira ao primeiro parâmetro `?` da consulta.
- **`stmt.executeUpdate()`:** executa o comando DELETE e retorna a quantidade de linhas afetadas.
- **`stmt.close()` e `con.close()`:** encerram os recursos utilizados pela instrução e pela conexão com o banco.

O esperado é que uma linha seja removida quando o ID informado realmente existir.

---

## 16. Passo a Passo: Testando a Exclusão Completa de um Fornecedor

### Passo 1: Iniciar o Sistema

- Execute a classe `Main.java` no Eclipse.
- Utilize `Ctrl + F11`.
- Clique no botão Fornecedores.

### Passo 2: Localizar o Fornecedor a ser Excluído

- No campo Nome, digite o nome de um fornecedor de teste previamente cadastrado.
- Pressione Enter para acionar o botão `btnBuscar`.
- Confirme que os dados do fornecedor e o código numérico no campo `textID` foram carregados.

### Passo 3: Disparar a Exclusão Visual

- Clique no botão Excluir (`btnExcluir`).
- Observe a mensagem:

```text
Deseja realmente excluir este fornecedor?
```

### Passo 4: Testar o Cancelamento

- Clique no botão **Não**.
- Verifique que os dados continuam preenchidos na tela.
- Confirme que a exclusão não foi executada.

### Passo 5: Confirmar a Exclusão

- Clique novamente no botão Excluir.
- Desta vez, clique em **Sim**.
- Observe a mensagem:

```text
Fornecedor excluído com sucesso.
```

- Note que os campos da tela foram limpos.
- O botão Adicionar voltou a ficar ativo.

### Passo 6: Validação Final no MySQL Workbench

Abra o MySQL Workbench e execute:

```sql
USE blpdv;

SELECT * FROM fornecedores;
```

#### Resultado esperado

O registro correspondente ao `idFornecedor` removido não deverá mais aparecer na tabela.

Isso permite verificar se a operação Delete foi executada corretamente.

---

## 17. Tabelas Comparativas — CRUD Completo

### Tabela 1: Quadro Resumo do CRUD Completo do Projeto BL-PDV

| Operação | Método no Controller | Comando SQL Utilizado | Método JDBC | Ação Visual na View |
|---|---|---|---|---|
| **Create (Criar)** | `adicionar(fornecedor)` | `INSERT INTO fornecedores ...` | `executeUpdate()` | Botão `btnAdicionar`. |
| **Read (Ler)** | `buscar(nome)` | `SELECT ... WHERE nome LIKE ?` | `executeQuery()` | Botão `btnBuscar` / Enter. |
| **Update (Editar)** | `editarFornecedor(fornecedor)` | `UPDATE ... WHERE idFornecedor = ?` | `executeUpdate()` | Botão `btnEditar`. |
| **Delete (Excluir)** | `excluir(idFornecedor)` | `DELETE ... WHERE idFornecedor = ?` | `executeUpdate()` | Botão `btnExcluir`. |

### Tabela 2: Tipos de Caixas de Mensagem da Classe `JOptionPane`

| Método | Objetivo | Retorno |
|---|---|---|
| `showMessageDialog(...)` | Exibe um aviso informativo ou uma mensagem de erro simples. | `void`. Apenas exibe a mensagem até o usuário fechar. |
| `showConfirmDialog(...)` | Solicita uma decisão ao usuário, como Sim, Não ou Cancelar. | `int`, representando a opção selecionada. |
| `showInputDialog(...)` | Solicita a digitação de um texto por meio de uma caixa de entrada. | `String` com o texto digitado ou `null`. |

---

## 18. Erros Comuns e Cuidados

### 18.1. Executar `DELETE` sem a Cláusula `WHERE`

**Perigoso:**

```sql
DELETE FROM fornecedores;
```

Esse comando remove todos os registros da tabela.

**Correto:**

```sql
DELETE FROM fornecedores
WHERE idFornecedor = ?;
```

O filtro identifica qual fornecedor deverá ser excluído.

### 18.2. Tentar Excluir com o Campo ID Vazio

Se o usuário clicar no botão Excluir sem antes buscar um fornecedor, o campo `textID` estará vazio.

Tentar executar:

```java
Integer.parseInt(textID.getText());
```

Resultará em uma possível exceção `NumberFormatException`.

**Solução:** verificar se o campo ID está preenchido antes da conversão.

Exemplo:

```java
if (textID.getText().isBlank()) {

    JOptionPane.showMessageDialog(
        null,
        "Busque um fornecedor antes de excluir."
    );

    return;
}
```

### 18.3. Escrever `JOptionPane.YES_OPTION` de Forma Incorreta

Tratar a resposta com números fixos, como:

```java
if (resposta == 0)
```

Não é uma boa prática.

Isso deixa o código menos legível e dependente de detalhes de implementação.

**Correto:**

```java
if (resposta == JOptionPane.YES_OPTION) {
    // Executa a exclusão
}
```

Utilize sempre a constante oficial do Swing.

### 18.4. Atenção à Confirmação de Sucesso

Na implementação apresentada, o método:

```java
public void excluir(int idFornecedor)
```

Possui retorno `void` e trata as exceções internamente.

Portanto, a View não consegue confirmar se o registro realmente foi excluído.

Se houver uma falha de conexão ou outro erro SQL, a tela poderá exibir a mensagem de sucesso mesmo sem a exclusão ter acontecido.

Uma melhoria é retornar `boolean` ou a quantidade de linhas afetadas pelo Controller.

Exemplo:

```java
public boolean excluir(int idFornecedor) {

    String sql = """
        DELETE FROM fornecedores
        WHERE idFornecedor = ?
        """;

    try (
        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql)
    ) {

        stmt.setInt(1, idFornecedor);

        int linhasAfetadas = stmt.executeUpdate();

        return linhasAfetadas > 0;

    } catch (Exception e) {

        System.err.println(
            "Erro ao excluir fornecedor: " + e.getMessage()
        );

        e.printStackTrace();

        return false;
    }
}
```

Assim:

- `true`: pelo menos uma linha foi removida.
- `false`: nenhuma linha foi removida ou ocorreu uma falha.

---

## 19. Conteúdo Complementar e Aprofundamento

### 19.1. Exclusão Física (Hard Delete) vs. Exclusão Lógica (Soft Delete)

Neste módulo, implementamos a **Exclusão Física (Hard Delete)**.

Isso significa que a linha é removida da tabela do banco de dados através do comando `DELETE`.

#### Exclusão Física (Hard Delete)

Exemplo:

```sql
DELETE FROM fornecedores
WHERE idFornecedor = ?;
```

O registro é efetivamente removido da tabela.

#### Exclusão Lógica (Soft Delete)

Em sistemas corporativos, é comum utilizar a exclusão lógica.

Nesse modelo, a tabela possui uma coluna indicadora chamada `ativo`, que pode ser do tipo `TINYINT` ou `BOOLEAN`.

Em vez de apagar o registro, a aplicação altera seu estado:

```sql
UPDATE fornecedores
SET ativo = false
WHERE idFornecedor = ?;
```

Dessa forma:

- O fornecedor deixa de aparecer nas consultas normais.
- O registro continua armazenado no banco.
- O histórico pode ser preservado.
- O registro poderá ser reativado futuramente, dependendo das regras do sistema.

A exclusão lógica é especialmente útil quando a aplicação precisa preservar históricos administrativos, financeiros ou fiscais.

---

## 20. Resumo Relâmpago — Parte 2

1. O ciclo CRUD foi concluído com a implementação do método de exclusão (Delete).
2. A exclusão utiliza uma caixa de confirmação através de `JOptionPane.showConfirmDialog()`.
3. A constante `JOptionPane.YES_OPTION` verifica se o usuário confirmou a operação.
4. O método `excluir(int idFornecedor)` no Controller recebe a chave primária do fornecedor.
5. O comando SQL `DELETE FROM fornecedores WHERE idFornecedor = ?` remove o registro identificado.
6. A omissão da cláusula `WHERE` em um comando `DELETE` pode apagar todos os registros da tabela.
7. O método `stmt.executeUpdate()` executa a instrução DELETE no servidor MySQL.
8. Após a exclusão, o método `limparCampos()` redefine a interface gráfica.
9. A conversão da chave primária textual da tela para inteiro é feita via `Integer.parseInt()`.
10. A consulta `SELECT * FROM fornecedores;` no Workbench permite verificar se o registro foi removido.

---

## 21. Guia Rápido de Memorização — Parte 2

### Exclusão SQL com `PreparedStatement`

```java
String sql = """
    DELETE FROM fornecedores
    WHERE idFornecedor = ?
    """;

PreparedStatement stmt = con.prepareStatement(sql);

stmt.setInt(1, idFornecedor);

stmt.executeUpdate();

stmt.close();
```

### Caixa de Confirmação em Java Swing

```java
int resposta = JOptionPane.showConfirmDialog(
    null,
    "Deseja excluir?",
    "Atenção",
    JOptionPane.YES_NO_OPTION
);

if (resposta == JOptionPane.YES_OPTION) {

    // Executa a exclusão
}
```

---

# 22. Conclusão Geral: CRUD Completo no Projeto BL-PDV

Com as operações de Create, Read, Update e Delete, o cadastro de fornecedores passou a possuir o ciclo completo de manipulação de dados.

### Visão geral das quatro operações

| Operação | Significado | Objetivo | Botão |
|---|---|---|---|
| **C — Create** | Criar | Inserir um novo fornecedor. | `btnAdicionar` |
| **R — Read** | Ler | Pesquisar um fornecedor cadastrado. | `btnBuscar` |
| **U — Update** | Atualizar | Modificar os dados de um fornecedor existente. | `btnEditar` |
| **D — Delete** | Excluir | Remover um fornecedor cadastrado. | `btnExcluir` |

### Fluxo completo do cadastro

1. O usuário abre o formulário `FrmFornecedor`.
2. Pode cadastrar um novo fornecedor utilizando o botão Adicionar.
3. Pode pesquisar um fornecedor existente pelo nome.
4. Após encontrar um registro, o sistema carrega os dados e o ID.
5. O usuário pode alterar as informações utilizando o botão Editar.
6. Também pode excluir o registro utilizando o botão Excluir, após confirmar a operação.
7. O botão Limpar permite apagar os campos e retornar ao modo de inserção.

### Arquitetura utilizada

| Camada | Classe | Responsabilidade |
|---|---|---|
| **View** | `FrmFornecedor.java` | Interface gráfica e interação com o usuário. |
| **Model** | `Fornecedor.java` | Representação e transporte dos dados. |
| **Controller** | `FornecedorController.java` | Regras de negócio e operações CRUD. |
| **Database** | `Database.java` | Comunicação com o banco de dados MySQL. |
| **Utils** | `Validador.java` | Validação e limitação dos campos de texto. |

### Resultado Final da Aula

- Formulário de fornecedores com cadastro, pesquisa, edição e exclusão.
- Pesquisa parcial por nome utilizando `LIKE`.
- Carregamento automático dos dados encontrados.
- Controle do estado dos botões conforme a operação.
- Edição individual por meio da chave primária.
- Exclusão protegida por confirmação visual.
- Limpeza automática dos campos.
- Integração completa entre Java Swing, JDBC e MySQL.

**Conclusão:** nesta sequência de aulas, aprendi a implementar o ciclo completo CRUD em Java Swing, utilizando a arquitetura MVC para separar a interface visual, a representação dos dados e as operações de banco. Também aprendi a pesquisar registros com `LIKE`, navegar pelos resultados com `ResultSet`, atualizar informações com `UPDATE` e excluir registros com segurança por meio de `DELETE`, `PreparedStatement` e confirmação visual com `JOptionPane`.

---

# Integração Web, Geração de Relatórios PDF com OpenPDF e Início do Módulo de Produtos (Projeto BL-PDV)

## 1. Visão Geral

Nesta aula, expandi os recursos profissionais do sistema **BL-PDV**, finalizando funcionalidades avançadas no módulo de fornecedores e dando início ao módulo de gerenciamento de **Produtos**.

As principais entregas desta etapa foram:

1. **Acesso Direto ao Site do Fornecedor (`btnAcessar`):** implementei um botão de ação ao lado do campo `textSite` em `FrmFornecedor.java`. Ele utiliza a classe `java.awt.Desktop` para abrir o endereço web do fornecedor no navegador padrão do sistema operacional, com tratamento de exceções caso a URL seja inválida ou não possa ser aberta.
2. **Geração de Relatórios em PDF (`OpenPDF`):** adicionei a biblioteca externa `openpdf-2.2.5.jar` ao projeto e desenvolvi o método `gerarRelatorioFornecedores()` em `FornecedorController.java`. O sistema consulta os fornecedores em ordem alfabética e monta um documento A4 com título, data e hora de emissão, tabela formatada (`PdfPTable`) e totalizador.
3. **Atualização do Menu Principal:** adicionei o botão **Produtos** (`btnProdutos`) ao painel lateral da `Main.java`, ajustando o espaçamento entre ícone e texto com `setIconTextGap(12)`.
4. **Início do Módulo de Produtos:** criei a estrutura visual inicial da janela modal `FrmProduto.java`, utilizando `JDialog` e preparando os campos para cadastro de mercadorias, preços, estoque e vínculo com fornecedores por meio de `JComboBox`.

---

## 2. Entendendo os Conceitos

### 2.1. Integração com Aplicativos Nativos (`Desktop`) para URLs e Arquivos

A classe `java.awt.Desktop` funciona como uma ponte entre a aplicação Java e o sistema operacional do usuário.

Nesta aula, ela foi utilizada para duas finalidades:

**1. `desktop.browse(uri)`**

Aciona o navegador web padrão para abrir um endereço HTTP ou HTTPS.

Exemplo:

```java
Desktop.getDesktop().browse(new URI("https://www.google.com"));
```

**2. `desktop.open(arquivo)`**

Aciona o programa padrão do computador para abrir um arquivo local.

No projeto, é utilizado para abrir o relatório PDF recém-gerado.

Exemplo:

```java
Desktop.getDesktop().open(new File("fornecedor.pdf"));
```

### 2.2. Geração Programática de Documentos PDF com OpenPDF

A biblioteca **OpenPDF**, utilizando o pacote `com.lowagie.text`, permite criar arquivos PDF por meio de objetos Java.

Ela funciona como uma linha de montagem editorial: definimos o documento, conectamos o escritor ao arquivo e adicionamos o conteúdo.

#### Representação do funcionamento

```text
+-----------------------+      +-----------------------+      +-----------------------+
|   1. DOCUMENTO        |      |   2. ESCRITOR         |      |   3. CONTEÚDO         |
|  Document(PageSize.A4)| ---> | PdfWriter.getInstance | ---> | Paragraph & PdfPTable |
|  (Define o papel)     |      |  (Grava no arquivo)   |      | (Escreve textos/dados)|
+-----------------------+      +-----------------------+      +-----------------------+
```

#### Analogia da Gráfica

- **`Document`:** é a folha de papel A4 em branco colocada sobre a mesa.
- **`PdfWriter`:** é a impressora conectada ao arquivo `fornecedor.pdf` no disco rígido.
- **`documento.open()`:** prepara o documento para receber conteúdo.
- **`documento.add(...)`:** adiciona parágrafos e tabelas à página.
- **`documento.close()`:** finaliza a escrita e fecha o documento para que possa ser aberto.

### 2.3. Relacionamento Visual com `JComboBox`

No formulário `FrmProduto`, introduzimos o componente **`JComboBox`**, utilizado por meio da variável `cboFornecedor`.

Em bancos de dados relacionais, um produto pode estar relacionado a um fornecedor por meio de uma chave estrangeira.

Em vez de obrigar o operador a decorar o número do ID do fornecedor, a caixa de seleção permite escolher o fornecedor pelo nome em uma lista suspensa.

**Objetivo:** facilitar a seleção do fornecedor e preparar o relacionamento entre as tabelas `produtos` e `fornecedores`.

---

## 3. Conceitos Fundamentais

### 3.1. Classes Principais da Biblioteca OpenPDF (`com.lowagie.text`)

| Classe | Função na Geração do PDF | Exemplo |
|---|---|---|
| **`Document`** | Representa o documento PDF e permite definir suas dimensões e margens. | `new Document(PageSize.A4)` |
| **`PdfWriter`** | Conecta o documento a um fluxo de saída e grava os dados no arquivo. | `PdfWriter.getInstance(doc, out)` |
| **`Paragraph`** | Adiciona blocos de texto, títulos e informações. | `new Paragraph("Título", fonte)` |
| **`PdfPTable`** | Cria uma tabela organizada em linhas e colunas. | `new PdfPTable(4)` |
| **`Font`** | Define características da fonte, como família, tamanho e estilo. | `new Font(..., 16, Font.BOLD)` |
| **`PageSize`** | Disponibiliza tamanhos de página predefinidos. | `PageSize.A4` |
| **`Element`** | Disponibiliza constantes de alinhamento e outras propriedades. | `Element.ALIGN_CENTER` |

### 3.2. Espaçamento de Botões com `setIconTextGap()`

Nos botões do menu lateral (`btnFornecedores` e `btnProdutos`), utilizamos:

```java
btnFornecedores.setIconTextGap(12);
```

Esse método define o espaçamento entre o ícone e o texto do botão.

No projeto, o valor utilizado foi de **12 pixels**, melhorando o alinhamento visual do menu.

### 3.3. Tratamento de URLs Malformadas

O construtor:

```java
new URI(url);
```

Cria um objeto `URI` a partir de uma String.

Para abrir um site no navegador, precisamos fornecer um endereço com protocolo completo, como:

```text
https://www.site.com.br
```

Se o usuário digitar apenas:

```text
www.site.com
```

A String pode ser interpretada como uma URI relativa, sem um protocolo de navegação.

O método `desktop.browse(uri)` pode falhar porque não recebeu um endereço HTTP ou HTTPS apropriado.

Por isso, o projeto utiliza um bloco `try-catch` para tratar possíveis erros e alertar o usuário.

---

## 4. Código / Exemplos Práticos

### Arquivo 1: Controller com Geração de Relatório PDF (`FornecedorController.java`)

```java
package controller;

import java.awt.Desktop;
import java.io.File;
import java.io.FileOutputStream;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

import javax.swing.JOptionPane;

import com.lowagie.text.Document;
import com.lowagie.text.Element;
import com.lowagie.text.Font;
import com.lowagie.text.PageSize;
import com.lowagie.text.Paragraph;
import com.lowagie.text.pdf.PdfPTable;
import com.lowagie.text.pdf.PdfWriter;

import database.Database;
import model.Fornecedor;

/**
 * Controller responsável pelo CRUD e geração de relatórios de Fornecedores.
 *
 * @author Bruss Loza
 */
public class FornecedorController {

    private Database database = new Database();

    // =========================================================================
    // 1. CRUD CREATE - ADICIONAR FORNECEDOR
    // =========================================================================

    public void adicionar(Fornecedor fornecedor) {

        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site)
            VALUES (?, ?, ?, ?)
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 2. CRUD READ - BUSCAR FORNECEDOR POR NOME
    // =========================================================================

    public Fornecedor buscar(String nome) {

        String sql = """
            SELECT idFornecedor, nome, fone, email, site
            FROM fornecedores
            WHERE nome LIKE ?
            """;

        Fornecedor fornecedor = null;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, "%" + nome + "%");

            ResultSet rs = stmt.executeQuery();

            if (rs.next()) {

                fornecedor = new Fornecedor();

                fornecedor.setIdFornecedor(
                    rs.getInt("idFornecedor")
                );

                fornecedor.setNome(
                    rs.getString("nome")
                );

                fornecedor.setFone(
                    rs.getString("fone")
                );

                fornecedor.setEmail(
                    rs.getString("email")
                );

                fornecedor.setSite(
                    rs.getString("site")
                );
            }

            rs.close();
            stmt.close();
            con.close();

            return fornecedor;

        } catch (Exception e) {

            e.printStackTrace();

            return null;
        }
    }

    // =========================================================================
    // 3. CRUD UPDATE - EDITAR FORNECEDORES
    // =========================================================================

    public void editarFornecedor(Fornecedor fornecedor) {

        String sql = """
            UPDATE fornecedores
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idFornecedor = ?
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.setInt(
                5,
                fornecedor.getIdFornecedor()
            );

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 4. CRUD DELETE - EXCLUIR FORNECEDOR
    // =========================================================================

    public void excluir(int idFornecedor) {

        String sql = """
            DELETE FROM fornecedores
            WHERE idFornecedor = ?
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setInt(1, idFornecedor);

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // =========================================================================
    // 5. RELATÓRIO PDF - GERAR RELATÓRIO DE FORNECEDORES (OPENPDF)
    // =========================================================================

    public void gerarRelatorioFornecedores() {

        String sql = """
            SELECT nome, fone, email, site
            FROM fornecedores
            ORDER BY nome
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            ResultSet rs = stmt.executeQuery();

            // Configura o documento PDF no padrão A4
            Document documento = new Document(PageSize.A4);

            String caminho = "fornecedor.pdf";

            // Vincula o documento ao arquivo físico de saída
            PdfWriter.getInstance(
                documento,
                new FileOutputStream(caminho)
            );

            documento.open();

            // Cabeçalho: Título do Relatório
            Font fonteTitulo = new Font(
                Font.getFamilyIndex("Helvetica"),
                16,
                Font.BOLD
            );

            Paragraph titulo = new Paragraph(
                "RELATÓRIO DE FORNECEDORES",
                fonteTitulo
            );

            titulo.setAlignment(Element.ALIGN_CENTER);

            documento.add(titulo);

            // Cabeçalho: Data e Hora da Emissão
            DateTimeFormatter formatoDataHora =
                DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");

            String dataHora = LocalDateTime.now().format(
                formatoDataHora
            );

            Paragraph data = new Paragraph(
                "Data de emissão: " + dataHora
            );

            data.setAlignment(Element.ALIGN_CENTER);

            documento.add(data);

            // Espaçamento em branco
            documento.add(new Paragraph(" "));

            // Criação da Tabela com 4 colunas
            PdfPTable tabela = new PdfPTable(4);

            tabela.setWidths(
                new float[] {3.0f, 2.0f, 3.0f, 4.0f}
            );

            tabela.setWidthPercentage(100);

            // Células do Cabeçalho da Tabela
            tabela.addCell("Nome");
            tabela.addCell("Fone");
            tabela.addCell("Email");
            tabela.addCell("Site");

            // Preenchimento dinâmico com os dados do ResultSet
            int quantidade = 0;

            while (rs.next()) {

                tabela.addCell(rs.getString("nome"));
                tabela.addCell(rs.getString("fone"));
                tabela.addCell(rs.getString("email"));
                tabela.addCell(rs.getString("site"));

                quantidade++;
            }

            documento.add(tabela);

            // Rodapé: Totalizador de Registros
            documento.add(new Paragraph(" "));

            Font fonteTotal = new Font(
                Font.getFamilyIndex("Helvetica"),
                10,
                Font.BOLD
            );

            Paragraph total = new Paragraph(
                "Total de fornecedores: " + quantidade,
                fonteTotal
            );

            total.setAlignment(Element.ALIGN_RIGHT);

            documento.add(total);

            // Fecha o documento PDF e os recursos do banco
            documento.close();

            rs.close();
            stmt.close();
            con.close();

            // Abre o PDF no leitor padrão do sistema operacional
            File arquivo = new File(caminho);

            Desktop.getDesktop().open(arquivo);

        } catch (Exception e) {

            JOptionPane.showMessageDialog(
                null,
                "Erro ao gerar relatório PDF: " + e.getMessage()
            );

            e.printStackTrace();
        }
    }
}
```

### Arquivo 2: Formulário de Fornecedores Atualizado (`FrmFornecedor.java`)

```java
package view;

import java.awt.Cursor;
import java.awt.Desktop;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.net.URI;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

/**
 * Tela de Fornecedores com acesso direto ao site e emissão de relatório PDF.
 */
public class FrmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;

    private JLabel lblID;
    private JTextField textID;
    private JTextField textNome;
    private JLabel lblNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JLabel lblFone;
    private JLabel lblEmail;
    private JTextField textSite;
    private JLabel lblSite;

    private JButton btnAdicionar;
    private JButton btnLimpar;
    private JButton btnBuscar;
    private JButton btnEditar;
    private JButton btnExcluir;
    private JButton btnAcessar;
    private JButton btnRelatorio;

    public static void main(String[] args) {

        FlatDarkLaf.setup();

        try {

            FrmFornecedor dialog = new FrmFornecedor();

            dialog.setDefaultCloseOperation(
                JDialog.DISPOSE_ON_CLOSE
            );

            dialog.setVisible(true);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmFornecedor() {

        setModal(true);
        setResizable(false);
        setTitle("Fornecedores");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
            FrmFornecedor.class.getResource("/img/fornecedor.png")
        ));

        setBounds(100, 100, 680, 480);

        getContentPane().setLayout(null);

        setLocationRelativeTo(null);

        FornecedorController controller =
            new FornecedorController();

        Fornecedor fornecedor = new Fornecedor();

        // --- CAMPOS DO FORMULÁRIO ---

        lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 40, 19, 17);

        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false);
        textID.setBounds(52, 39, 96, 20);

        getContentPane().add(textID);
        textID.setColumns(10);

        lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 96, 48, 26);

        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 94, 281, 33);

        getContentPane().add(textNome);
        textNome.setDocument(new Validador(50, "texto"));

        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 156, 48, 17);

        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(56, 149, 148, 26);

        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20));

        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 211, 48, 17);

        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 207, 281, 26);

        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50));

        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 260, 32, 26);

        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 259, 281, 27);

        getContentPane().add(textSite);

        // --- BOTÕES DE CRUD ---

        btnAdicionar = new JButton("");

        btnAdicionar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o nome do fornecedor."
                    );

                    textNome.requestFocus();

                } else if (textFone.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o telefone do fornecedor."
                    );

                    textFone.requestFocus();

                } else {

                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.adicionar(fornecedor);

                    JOptionPane.showMessageDialog(
                        null,
                        "Fornecedor adicionado com sucesso."
                    );

                    limparCampos();
                }
            }
        });

        btnAdicionar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnAdicionar.setToolTipText("Adicionar");

        btnAdicionar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/adicionar.png")
        ));

        btnAdicionar.setBounds(10, 338, 89, 73);

        getContentPane().add(btnAdicionar);

        // --- BOTÃO EDITAR ---

        btnEditar = new JButton("");

        btnEditar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o nome do fornecedor"
                    );

                    textNome.requestFocus();

                } else if (textFone.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o telefone do fornecedor"
                    );

                    textFone.requestFocus();

                } else if (textEmail.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o email do fornecedor"
                    );

                    textEmail.requestFocus();

                } else if (textSite.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o site do fornecedor"
                    );

                    textSite.requestFocus();

                } else {

                    fornecedor.setIdFornecedor(
                        Integer.parseInt(textID.getText())
                    );

                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.editarFornecedor(fornecedor);

                    JOptionPane.showMessageDialog(
                        null,
                        "Dados do fornecedor alterados."
                    );

                    limparCampos();
                }
            }
        });

        btnEditar.setToolTipText("Editar");

        btnEditar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/update.png")
        ));

        btnEditar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnEditar.setBounds(109, 338, 84, 73);

        getContentPane().add(btnEditar);

        // --- BOTÃO EXCLUIR ---

        btnExcluir = new JButton("");

        btnExcluir.setToolTipText("Excluir");

        btnExcluir.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()
                        || textID.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Busque um fornecedor antes de excluir."
                    );

                    textNome.requestFocus();

                } else {

                    int idFornecedor = Integer.parseInt(
                        textID.getText()
                    );

                    int resposta = JOptionPane.showConfirmDialog(
                        null,
                        "Deseja realmente excluir este fornecedor?",
                        "Atenção!",
                        JOptionPane.YES_NO_OPTION
                    );

                    if (resposta == JOptionPane.YES_OPTION) {

                        controller.excluir(idFornecedor);

                        limparCampos();

                        JOptionPane.showMessageDialog(
                            null,
                            "Fornecedor excluído com sucesso."
                        );
                    }
                }
            }
        });

        btnExcluir.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnExcluir.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/excluir.png")
        ));

        btnExcluir.setBounds(203, 338, 89, 73);

        getContentPane().add(btnExcluir);

        // --- BOTÃO LIMPAR ---

        btnLimpar = new JButton("");

        btnLimpar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {
                limparCampos();
            }
        });

        btnLimpar.setToolTipText("Limpar campos");

        btnLimpar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnLimpar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/limpar.png")
        ));

        btnLimpar.setBounds(304, 338, 89, 73);

        getContentPane().add(btnLimpar);

        // --- BOTÃO BUSCAR ---

        btnBuscar = new JButton("Buscar");

        btnBuscar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Informe o nome do fornecedor"
                    );

                    textNome.requestFocus();

                } else {

                    String nome = textNome.getText();

                    Fornecedor f = controller.buscar(nome);

                    if (f != null) {

                        textID.setText(
                            String.valueOf(f.getIdFornecedor())
                        );

                        textNome.setText(f.getNome());
                        textFone.setText(f.getFone());
                        textEmail.setText(f.getEmail());
                        textSite.setText(f.getSite());

                        btnAdicionar.setEnabled(false);

                    } else {

                        JOptionPane.showMessageDialog(
                            null,
                            "Fornecedor não cadastrado"
                        );

                        limparCampos();
                    }
                }
            }
        });

        getRootPane().setDefaultButton(btnBuscar);

        btnBuscar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnBuscar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/buscar.png")
        ));

        btnBuscar.setBounds(368, 94, 126, 33);

        getContentPane().add(btnBuscar);

        // --- BOTÃO ACESSAR SITE NO NAVEGADOR ---

        btnAcessar = new JButton("Acessar");

        btnAcessar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                String site = textSite.getText();

                link(site);
            }
        });

        btnAcessar.setToolTipText("Acessar");

        btnAcessar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnAcessar.setBounds(368, 258, 126, 33);

        getContentPane().add(btnAcessar);

        // --- BOTÃO GERAR RELATÓRIO PDF ---

        btnRelatorio = new JButton("");

        btnRelatorio.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                controller.gerarRelatorioFornecedores();
            }
        });

        btnRelatorio.setToolTipText("Gerar relatório");

        btnRelatorio.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/pdf.png")
        ));

        btnRelatorio.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnRelatorio.setBounds(403, 338, 89, 73);

        getContentPane().add(btnRelatorio);

        // --- ILUSTRAÇÃO DECORATIVA DA TELA ---

        JLabel lblBannerFornecedor = new JLabel("");

        lblBannerFornecedor.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/fornecedor_banner.png")
        ));

        lblBannerFornecedor.setBounds(525, 30, 115, 95);

        getContentPane().add(lblBannerFornecedor);
    }

    /**
     * Limpa os campos do formulário e reabilita o botão Adicionar.
     */
    void limparCampos() {

        textID.setText(null);
        textNome.setText(null);
        textFone.setText(null);
        textEmail.setText(null);
        textSite.setText(null);

        btnAdicionar.setEnabled(true);
    }

    /**
     * Abre uma URL no navegador padrão do sistema operacional com validação.
     *
     * @param url Endereço web completo.
     */
    private void link(String url) {

        Desktop desktop = Desktop.getDesktop();

        try {

            if (url == null || url.isBlank()) {
                throw new IllegalArgumentException("URL vazia");
            }

            URI uri = new URI(url);

            desktop.browse(uri);

        } catch (Exception e) {

            JOptionPane.showMessageDialog(
                null,
                "Digite um formato válido de site\n"
                + "Exemplo: https://www.bruss.com.br"
            );

            textSite.requestFocus();
        }
    }
}
```

### Arquivo 3: Tela Principal com Botão de Produtos (`Main.java`)

```java
package view;

import java.awt.Color;
import java.awt.Cursor;
import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatLightLaf;

import database.Database;

/**
 * Janela Principal do Sistema BL-PDV com acesso a Fornecedores e Produtos.
 */
public class Main extends JFrame {

    private static final long serialVersionUID = 1L;

    private JPanel contentPane;
    private JLabel lblData;
    private JButton btnSobre;
    private JButton btnProdutos;

    Database db = new Database();

    public static void main(String[] args) {

        FlatLightLaf.setup();

        EventQueue.invokeLater(new Runnable() {

            public void run() {

                try {

                    Main frame = new Main();

                    frame.setVisible(true);

                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }

    public Main() {

        setTitle("BL-PDV");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
            Main.class.getResource("/img/blpvd.png")
        ));

        setResizable(false);

        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();

        contentPane.setForeground(Color.RED);

        setContentPane(contentPane);

        contentPane.setLayout(null);

        // Rodapé Status Banco
        JLabel lblDataBase = new JLabel("");

        lblDataBase.setIcon(new ImageIcon(
            Main.class.getResource("/img/banco.png")
        ));

        lblDataBase.setBounds(206, 534, 20, 27);

        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");

        lblMysql.setBounds(231, 534, 130, 27);

        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");

        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(365, 534, 20, 27);

        contentPane.add(lblStatus);

        // Cabeçalho Data
        JLabel lblCalendario = new JLabel("");

        lblCalendario.setIcon(new ImageIcon(
            Main.class.getResource("/img/calendario.png")
        ));

        lblCalendario.setBounds(682, 0, 24, 36);

        contentPane.add(lblCalendario);

        lblData = new JLabel("");

        lblData.setBounds(710, 0, 70, 36);

        contentPane.add(lblData);

        // Painel Lateral
        JPanel panelLateral = new JPanel();

        panelLateral.setBorder(null);
        panelLateral.setBackground(new Color(72, 61, 139));
        panelLateral.setBounds(0, 0, 196, 538);

        contentPane.add(panelLateral);

        panelLateral.setLayout(null);

        JLabel lblLogo = new JLabel("");

        lblLogo.setIcon(new ImageIcon(
            Main.class.getResource("/img/blpvd.png")
        ));

        lblLogo.setBounds(10, 11, 64, 54);

        panelLateral.add(lblLogo);

        JLabel lblBLPDV = new JLabel("BL-PDV");

        lblBLPDV.setForeground(new Color(240, 248, 255));
        lblBLPDV.setFont(new Font("Arial", Font.BOLD, 25));
        lblBLPDV.setBounds(85, 23, 101, 30);

        panelLateral.add(lblBLPDV);

        JLabel lblSistema = new JLabel("Sistema de PDV");

        lblSistema.setForeground(Color.WHITE);
        lblSistema.setBounds(84, 45, 100, 30);

        panelLateral.add(lblSistema);

        // BOTÃO FORNECEDORES
        JButton btnFornecedores = new JButton("Fornecedores");

        btnFornecedores.setIconTextGap(12);

        btnFornecedores.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                FrmFornecedor fornecedor = new FrmFornecedor();

                fornecedor.setVisible(true);
            }
        });

        btnFornecedores.setToolTipText("Fornecedor");

        btnFornecedores.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnFornecedores.setBorderPainted(false);
        btnFornecedores.setForeground(Color.BLACK);
        btnFornecedores.setBackground(new Color(123, 104, 238));
        btnFornecedores.setFont(new Font("Arial", Font.BOLD, 15));

        btnFornecedores.setIcon(new ImageIcon(
            Main.class.getResource("/img/fornecedor.png")
        ));

        btnFornecedores.setBounds(10, 102, 176, 41);

        panelLateral.add(btnFornecedores);

        // BOTÃO PRODUTOS
        btnProdutos = new JButton("Produtos");

        btnProdutos.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                FrmProduto produto = new FrmProduto();

                produto.setVisible(true);
            }
        });

        btnProdutos.setIconTextGap(12);

        btnProdutos.setToolTipText("Produtos");

        btnProdutos.setIcon(new ImageIcon(
            Main.class.getResource("/img/produtos.png")
        ));

        btnProdutos.setForeground(Color.BLACK);
        btnProdutos.setFont(new Font("Arial", Font.BOLD, 15));

        btnProdutos.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnProdutos.setBorderPainted(false);
        btnProdutos.setBackground(new Color(123, 104, 238));
        btnProdutos.setBounds(10, 154, 176, 41);

        panelLateral.add(btnProdutos);

        JLabel lblDivisor = new JLabel("-------------------------------------");

        lblDivisor.setForeground(Color.WHITE);
        lblDivisor.setBounds(18, 457, 168, 23);

        panelLateral.add(lblDivisor);

        // BOTÃO SOBRE
        btnSobre = new JButton("Sobre");

        btnSobre.setToolTipText("Sobre");

        btnSobre.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnSobre.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                Sobre sobre = new Sobre();

                sobre.setVisible(true);
            }
        });

        btnSobre.setBackground(new Color(106, 90, 205));
        btnSobre.setFont(new Font("Arial", Font.BOLD, 13));
        btnSobre.setBorderPainted(false);

        btnSobre.setHorizontalAlignment(SwingConstants.LEADING);

        btnSobre.setIcon(new ImageIcon(
            Main.class.getResource("/img/sobre.png")
        ));

        btnSobre.setBounds(10, 479, 176, 48);

        panelLateral.add(btnSobre);

        if (db.testarConexao()) {

            lblMysql.setText("MySQL Conectado");

            lblStatus.setForeground(Color.GREEN);

        } else {

            lblMysql.setText("MySQL Desconectado");

            lblStatus.setForeground(Color.RED);
        }

        atualizarData();
    }

    private void atualizarData() {

        DateTimeFormatter formatoData =
            DateTimeFormatter.ofPattern("dd/MM/yyyy");

        String data = LocalDate.now().format(formatoData);

        lblData.setText(data);
    }
}
```

### Arquivo 4: Estrutura Visual Inicial de Produtos (`FrmProduto.java`)

```java
package view;

import java.awt.Font;
import java.awt.Toolkit;

import javax.swing.JComboBox;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

/**
 * Formulário Modal para Cadastro e Gestão de Produtos.
 */
public class FrmProduto extends JDialog {

    private static final long serialVersionUID = 1L;

    private JTextField textIDProduto;
    private JTextField textDescricao;
    private JTextField textCategoria;

    private JComboBox<String> cboFornecedor;

    private JTextField textIDFornecedor;
    private JTextField textPrecoCusto;
    private JTextField textPrecoVenda;
    private JTextField textQuantidade;
    private JTextField textEstoqueMinimo;

    public static void main(String[] args) {

        FlatDarkLaf.setup();

        try {

            FrmProduto dialog = new FrmProduto();

            dialog.setDefaultCloseOperation(
                JDialog.DISPOSE_ON_CLOSE
            );

            dialog.setVisible(true);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmProduto() {

        setModal(true);
        setResizable(false);
        setTitle("Produtos");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
            FrmProduto.class.getResource("/img/produtos.png")
        ));

        setBounds(100, 100, 640, 480);

        getContentPane().setLayout(null);

        setLocationRelativeTo(null);

        // --- CAMPO ID PRODUTO ---

        JLabel lblidProduto = new JLabel("ID");

        lblidProduto.setFont(new Font("Arial", Font.BOLD, 14));
        lblidProduto.setBounds(15, 20, 25, 20);

        getContentPane().add(lblidProduto);

        textIDProduto = new JTextField();

        textIDProduto.setToolTipText("Id Produto");
        textIDProduto.setEnabled(false);
        textIDProduto.setBounds(45, 20, 80, 22);

        getContentPane().add(textIDProduto);

        textIDProduto.setColumns(10);

        // --- CAMPO DESCRIÇÃO ---

        JLabel lblDescricao = new JLabel("Descrição");

        lblDescricao.setFont(new Font("Arial", Font.BOLD, 14));
        lblDescricao.setBounds(15, 60, 75, 20);

        getContentPane().add(lblDescricao);

        textDescricao = new JTextField();

        textDescricao.setBounds(95, 60, 320, 22);

        getContentPane().add(textDescricao);

        textDescricao.setColumns(10);

        // --- CAMPO CATEGORIA ---

        JLabel lblCategoria = new JLabel("Categoria");

        lblCategoria.setFont(new Font("Arial", Font.BOLD, 14));
        lblCategoria.setBounds(15, 100, 75, 20);

        getContentPane().add(lblCategoria);

        textCategoria = new JTextField();

        textCategoria.setBounds(95, 100, 200, 22);

        getContentPane().add(textCategoria);

        textCategoria.setColumns(10);

        // --- SELEÇÃO DE FORNECEDOR (JComboBox + ID VINCULADO) ---

        JLabel lblFornecedor = new JLabel("Fornecedor");

        lblFornecedor.setFont(new Font("Arial", Font.BOLD, 14));
        lblFornecedor.setBounds(15, 140, 85, 20);

        getContentPane().add(lblFornecedor);

        cboFornecedor = new JComboBox<>();

        cboFornecedor.setBounds(105, 140, 230, 22);

        getContentPane().add(cboFornecedor);

        JLabel lblIDFornecedor = new JLabel("ID Fornecedor");

        lblIDFornecedor.setFont(new Font("Arial", Font.BOLD, 14));
        lblIDFornecedor.setBounds(355, 140, 105, 20);

        getContentPane().add(lblIDFornecedor);

        textIDFornecedor = new JTextField();

        textIDFornecedor.setEnabled(false);
        textIDFornecedor.setBounds(465, 140, 70, 22);

        getContentPane().add(textIDFornecedor);

        textIDFornecedor.setColumns(10);

        // --- CAMPOS DE PREÇO (CUSTO E VENDA) ---

        JLabel lblCusto = new JLabel("Custo");

        lblCusto.setFont(new Font("Arial", Font.BOLD, 14));
        lblCusto.setBounds(15, 185, 50, 20);

        getContentPane().add(lblCusto);

        textPrecoCusto = new JTextField();

        textPrecoCusto.setBounds(70, 185, 100, 22);

        getContentPane().add(textPrecoCusto);

        textPrecoCusto.setColumns(10);

        JLabel lblVenda = new JLabel("Venda");

        lblVenda.setFont(new Font("Arial", Font.BOLD, 14));
        lblVenda.setBounds(195, 185, 50, 20);

        getContentPane().add(lblVenda);

        textPrecoVenda = new JTextField();

        textPrecoVenda.setBounds(250, 185, 100, 22);

        getContentPane().add(textPrecoVenda);

        textPrecoVenda.setColumns(10);

        // --- CAMPOS DE ESTOQUE (QUANTIDADE E MÍNIMO) ---

        JLabel lblQuantidade = new JLabel("Quantidade");

        lblQuantidade.setFont(new Font("Arial", Font.BOLD, 14));
        lblQuantidade.setBounds(15, 230, 85, 20);

        getContentPane().add(lblQuantidade);

        textQuantidade = new JTextField();

        textQuantidade.setBounds(105, 230, 80, 22);

        getContentPane().add(textQuantidade);

        textQuantidade.setColumns(10);

        JLabel lblEstoqueMinimo = new JLabel("Estoque mínimo");

        lblEstoqueMinimo.setFont(new Font("Arial", Font.BOLD, 14));
        lblEstoqueMinimo.setBounds(205, 230, 115, 20);

        getContentPane().add(lblEstoqueMinimo);

        textEstoqueMinimo = new JTextField();

        textEstoqueMinimo.setBounds(325, 230, 80, 22);

        getContentPane().add(textEstoqueMinimo);

        textEstoqueMinimo.setColumns(10);
    }
}
```

---

## 5. Desmontando o Código

### 5.1. Desmontando a Tabela Dinâmica no OpenPDF (`PdfPTable`)

Trecho principal:

```java
PdfPTable tabela = new PdfPTable(4);

tabela.setWidths(
    new float[] {3.0f, 2.0f, 3.0f, 4.0f}
);

tabela.setWidthPercentage(100);

// Cabeçalho da tabela
tabela.addCell("Nome");
tabela.addCell("Fone");
tabela.addCell("Email");
tabela.addCell("Site");

// Preenchimento com os dados do banco
while (rs.next()) {

    tabela.addCell(rs.getString("nome"));
    tabela.addCell(rs.getString("fone"));
    tabela.addCell(rs.getString("email"));
    tabela.addCell(rs.getString("site"));

    quantidade++;
}

documento.add(tabela);
```

#### Explicação linha por linha

**1. `new PdfPTable(4)`**

Inicializa uma tabela configurada para exatamente **4 colunas**.

**2. `setWidths(new float[] {3.0f, 2.0f, 3.0f, 4.0f})`**

Define a largura relativa de cada coluna.

| Coluna | Proporção |
|---|---:|
| Nome | `3.0f` |
| Fone | `2.0f` |
| Email | `3.0f` |
| Site | `4.0f` |

A coluna Site recebe o dobro da proporção da coluna Fone.

**3. `tabela.setWidthPercentage(100)`**

Define que a tabela ocupará 100% da largura útil disponível na página.

**4. `tabela.addCell(...)`**

Adiciona uma célula à tabela.

As quatro primeiras chamadas preenchem o cabeçalho.

As chamadas seguintes, dentro do laço `while (rs.next())`, preenchem automaticamente as linhas seguintes, da esquerda para a direita.

**5. `quantidade++`**

Incrementa o contador a cada fornecedor encontrado no banco de dados.

Esse contador será utilizado para exibir o total de fornecedores no rodapé do relatório.

### 5.2. Desmontando a Abertura Automática do PDF

Trecho principal:

```java
documento.close();

// ...

File arquivo = new File(caminho);

Desktop.getDesktop().open(arquivo);
```

#### Explicação

**1. `documento.close()`**

Finaliza a escrita do documento e libera os recursos utilizados na geração do PDF.

É importante fechar o documento antes de tentar abrir o arquivo.

**2. `new File(caminho)`**

Cria uma representação do arquivo físico no sistema operacional.

**3. `Desktop.getDesktop().open(arquivo)`**

Solicita ao sistema operacional que abra o arquivo com o programa padrão associado à extensão `.pdf`.

Exemplos:

- Adobe Reader.
- Microsoft Edge.
- Google Chrome.

---

## 6. Passo a Passo

### Passo 1: Importando a Biblioteca OpenPDF no Eclipse

1. Acesse o repositório Maven Central (`central.sonatype.com`).
2. Localize e baixe a biblioteca **`openpdf-2.2.5.jar`**.
3. Arraste o arquivo `.jar` para dentro da pasta `lib` do projeto `blpdv` no Eclipse.
4. Clique com o botão direito sobre `openpdf-2.2.5.jar`.
5. Acesse **Build Path** → **Add to Build Path**.
6. Confirme que a biblioteca apareceu em **Referenced Libraries**.

### Passo 2: Testando o Relatório PDF e o Acesso Web

1. Execute a aplicação pela classe `Main.java`, utilizando `Ctrl + F11`.
2. Abra o módulo **Fornecedores**.

#### Teste do botão Acessar

1. Busque um fornecedor que possua um site cadastrado com protocolo completo.

Exemplo:

```text
https://www.google.com
```

2. Clique no botão **Acessar**.
3. O navegador padrão deverá abrir a página informada.
4. Apague o conteúdo do campo Site ou digite um endereço sem protocolo.
5. Clique novamente em **Acessar**.
6. A caixa de diálogo deverá exibir um exemplo de formato válido.

#### Teste do relatório PDF

1. Clique no ícone de PDF (`btnRelatorio`).
2. O arquivo `fornecedor.pdf` será gerado no diretório de execução da aplicação.
3. O arquivo será aberto automaticamente no leitor de PDF padrão do sistema operacional.

---

## 7. Tabelas Comparativas

### Tabela 1: Principais Classes do OpenPDF (`com.lowagie.text`)

| Classe | Papel na Geração do PDF | Exemplo de Uso |
|---|---|---|
| **`Document`** | Define o documento, seu formato e suas margens. | `new Document(PageSize.A4)` |
| **`PdfWriter`** | Conecta o documento ao destino em disco. | `PdfWriter.getInstance(doc, out)` |
| **`Paragraph`** | Adiciona blocos de texto e títulos. | `new Paragraph("Título", fonte)` |
| **`PdfPTable`** | Cria tabelas estruturadas em linhas e colunas. | `new PdfPTable(4)` |
| **`Font`** | Configura família, tamanho e estilo da fonte. | `new Font(..., 16, Font.BOLD)` |

### Tabela 2: Métodos da Classe `java.awt.Desktop`

| Método | Parâmetro | O que executa no Sistema Operacional? |
|---|---|---|
| **`browse(URI)`** | Objeto `java.net.URI`. | Abre o navegador web padrão na URL especificada. |
| **`open(File)`** | Objeto `java.io.File`. | Abre um arquivo local no programa padrão associado à sua extensão. |

### Tabela 3: Componentes do Novo Formulário de Produtos

| Componente | Identificador | Função |
|---|---|---|
| **ID do Produto** | `textIDProduto` | Exibe o código identificador do produto. |
| **Descrição** | `textDescricao` | Recebe o nome ou a descrição da mercadoria. |
| **Categoria** | `textCategoria` | Recebe a categoria do produto. |
| **Fornecedor** | `cboFornecedor` | Permite selecionar um fornecedor em uma lista suspensa. |
| **ID do Fornecedor** | `textIDFornecedor` | Exibe o identificador do fornecedor selecionado. |
| **Preço de Custo** | `textPrecoCusto` | Recebe o valor de aquisição do produto. |
| **Preço de Venda** | `textPrecoVenda` | Recebe o preço de venda do produto. |
| **Quantidade** | `textQuantidade` | Recebe a quantidade atual em estoque. |
| **Estoque Mínimo** | `textEstoqueMinimo` | Define a quantidade mínima de estoque. |

---

## 8. Erros Comuns e Cuidados

### 8.1. Abrir URL sem o Protocolo `http://` ou `https://`

Ao clicar no botão `btnAcessar`, se o campo `textSite` possuir somente:

```text
www.empresa.com.br
```

A URI poderá ser interpretada como relativa, sem um protocolo de navegação.

O sistema operacional pode não conseguir abrir esse endereço com `Desktop.browse()`.

**Cuidado:** cadastre os sites utilizando o endereço completo:

```text
https://www.empresa.com.br
```

### 8.2. `FileNotFoundException` ao Gerar Relatório com PDF Aberto

Se você gerar o relatório `fornecedor.pdf`, deixá-lo aberto no leitor de PDF e tentar gerar uma nova versão, o sistema operacional poderá bloquear a sobrescrita do arquivo.

Isso pode provocar uma exceção relacionada ao acesso ou à gravação do arquivo.

**Solução:** feche o PDF no visualizador antes de gerar uma nova versão, caso o programa utilizado mantenha o arquivo bloqueado.

### 8.3. Importar a Classe `Font` Errada no `FornecedorController`

Existem duas classes chamadas `Font` que podem ser utilizadas no projeto.

| Classe | Finalidade |
|---|---|
| `java.awt.Font` | Configuração de fontes nas telas Swing. |
| `com.lowagie.text.Font` | Configuração de fontes nos documentos PDF criados com OpenPDF. |

**Cuidado:** na classe `FornecedorController`, certifique-se de importar:

```java
import com.lowagie.text.Font;
```

Não utilize a classe `java.awt.Font` nesse código de geração do PDF.

### 8.4. Não Fechar o Documento Antes de Abrir o PDF

**Incorreto:**

```java
File arquivo = new File(caminho);

Desktop.getDesktop().open(arquivo);
```

Se o documento ainda estiver aberto para escrita, o arquivo poderá não estar finalizado.

**Correto:**

```java
documento.close();

File arquivo = new File(caminho);

Desktop.getDesktop().open(arquivo);
```

### 8.5. Conferir os Caminhos dos Arquivos de Imagem

O Java utiliza caminhos exatos para localizar os recursos carregados por `getResource()`.

Exemplo:

```java
FrmProduto.class.getResource("/img/produtos.png");
```

O arquivo precisa existir com o mesmo nome e extensão dentro da pasta `img`.

---

## 9. Conteúdo Complementar e Aprofundamento

### 9.1. Preparando a Tabela `produtos` no MySQL Workbench

Como iniciamos a interface gráfica `FrmProduto`, o próximo passo natural no banco de dados `blpdv` será criar a tabela `produtos`.

Ela será relacionada à tabela `fornecedores` por meio de uma **Chave Estrangeira (`FOREIGN KEY`)**.

#### Código SQL

```sql
USE blpdv;

CREATE TABLE produtos (
    idProduto INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(100) NOT NULL,
    categoria VARCHAR(50) NOT NULL,
    precoCusto DECIMAL(10, 2) NOT NULL,
    precoVenda DECIMAL(10, 2) NOT NULL,
    quantidade INT NOT NULL,
    estoqueMinimo INT NOT NULL,
    idFornecedor INT NOT NULL,

    -- Relacionamento com a tabela fornecedores
    CONSTRAINT fk_produto_fornecedor
    FOREIGN KEY (idFornecedor)
    REFERENCES fornecedores(idFornecedor)

) DEFAULT CHARSET = utf8;
```

#### Explicação das colunas

| Coluna | Tipo | Finalidade |
|---|---|---|
| `idProduto` | `INT AUTO_INCREMENT PRIMARY KEY` | Identificador único do produto. |
| `descricao` | `VARCHAR(100)` | Descrição da mercadoria. |
| `categoria` | `VARCHAR(50)` | Categoria do produto. |
| `precoCusto` | `DECIMAL(10,2)` | Preço de aquisição. |
| `precoVenda` | `DECIMAL(10,2)` | Preço de venda. |
| `quantidade` | `INT` | Quantidade disponível no estoque. |
| `estoqueMinimo` | `INT` | Limite mínimo de estoque. |
| `idFornecedor` | `INT` | Identificador do fornecedor relacionado. |

### 9.2. Entendendo a Chave Estrangeira (`FOREIGN KEY`)

A chave estrangeira conecta uma tabela a outra.

No projeto:

- A tabela `fornecedores` possui a chave primária `idFornecedor`.
- A tabela `produtos` possui a coluna `idFornecedor`.
- A coluna `produtos.idFornecedor` referencia `fornecedores.idFornecedor`.

Representação:

```text
+-----------------------------+
|       fornecedores          |
+-----------------------------+
| idFornecedor (PRIMARY KEY)  |
| nome                        |
| fone                        |
| email                       |
| site                        |
+-----------------------------+
               |
               | 1
               |
               | N
               v
+-----------------------------+
|         produtos            |
+-----------------------------+
| idProduto (PRIMARY KEY)     |
| descricao                   |
| categoria                   |
| precoCusto                  |
| precoVenda                  |
| quantidade                  |
| estoqueMinimo               |
| idFornecedor (FOREIGN KEY)  |
+-----------------------------+
```

**Interpretação:** um fornecedor pode estar relacionado a vários produtos, enquanto cada produto possui um fornecedor associado por meio do ID.

### 9.3. Como o `JComboBox` Será Utilizado no Módulo de Produtos

No formulário `FrmProduto`, foi criado:

```java
private JComboBox<String> cboFornecedor;
```

O componente será utilizado para exibir os fornecedores cadastrados.

O próximo passo será consultar a tabela `fornecedores` e preencher a lista com os nomes disponíveis.

Exemplo ilustrativo de preenchimento manual:

```java
cboFornecedor.addItem("Fornecedor A");
cboFornecedor.addItem("Fornecedor B");
cboFornecedor.addItem("Fornecedor C");
```

Em uma implementação conectada ao MySQL, esses valores serão carregados dinamicamente a partir do banco.

O campo `textIDFornecedor` foi criado para exibir o ID correspondente ao fornecedor selecionado.

**Importante:** nesta etapa, o `JComboBox` foi apenas criado visualmente. A consulta ao banco e o preenchimento automático da lista ainda precisam ser implementados.

---

## 10. Resumo Relâmpago

1. O botão `btnAcessar` utiliza `Desktop.getDesktop().browse(new URI(url))` para abrir o site no navegador padrão.
2. URLs abertas via `java.awt.Desktop` precisam possuir um protocolo apropriado, como `https://`.
3. A biblioteca `openpdf-2.2.5.jar` permite criar documentos PDF programaticamente em Java.
4. A classe `Document(PageSize.A4)` define o formato da folha e `PdfWriter` grava o arquivo em disco.
5. O componente `PdfPTable` organiza os registros do banco em colunas proporcionais no relatório.
6. É necessário chamar `documento.close()` antes de abrir o PDF gerado com `Desktop.getDesktop().open()`.
7. O método `setIconTextGap(12)` ajusta o espaçamento entre o ícone e o texto do botão.
8. O botão `btnProdutos` foi adicionado ao painel lateral da `Main` para abrir a tela de produtos.
9. A janela `FrmProduto`, que utiliza `JDialog`, foi criada em modo modal e com layout absoluto.
10. O componente `JComboBox` (`cboFornecedor`) será usado para vincular cada produto ao seu fornecedor.

---

## 11. Guia Rápido de Memorização

### Estrutura Básica de Geração de PDF (OpenPDF)

```java
Document doc = new Document(PageSize.A4);

PdfWriter.getInstance(
    doc,
    new FileOutputStream("relatorio.pdf")
);

doc.open();

doc.add(new Paragraph("Título do Documento"));

doc.close();

Desktop.getDesktop().open(
    new File("relatorio.pdf")
);
```

### Criar uma Tabela PDF com Quatro Colunas

```java
PdfPTable tabela = new PdfPTable(4);

tabela.addCell("Nome");
tabela.addCell("Fone");
tabela.addCell("Email");
tabela.addCell("Site");
```

### Abrir Link Externo com Tratamento de Erro

```java
try {

    Desktop.getDesktop().browse(
        new URI(textSite.getText())
    );

} catch (Exception e) {

    JOptionPane.showMessageDialog(
        null,
        "URL inválida! Use https://..."
    );
}
```

### Ajustar Espaçamento entre Ícone e Texto

```java
btnProdutos.setIconTextGap(12);
```

### Criar um `JComboBox`

```java
private JComboBox<String> cboFornecedor;

cboFornecedor = new JComboBox<>();

cboFornecedor.addItem("Fornecedor A");
cboFornecedor.addItem("Fornecedor B");
```

### Criar um Relacionamento com Chave Estrangeira

```sql
CONSTRAINT fk_produto_fornecedor
FOREIGN KEY (idFornecedor)
REFERENCES fornecedores(idFornecedor)
```

---

## 12. Resultado da Aula

Nesta aula, o projeto BL-PDV avançou em três áreas principais: **integração com o sistema operacional, geração de relatórios PDF e início do módulo de produtos**.

| Área do Projeto | Resultado |
|---|---|
| **Acesso Web** | Botão `btnAcessar` criado para abrir sites de fornecedores no navegador padrão. |
| **Validação de URL** | Tratamento de erros com `try-catch` e mensagem de orientação ao usuário. |
| **Biblioteca OpenPDF** | Biblioteca `openpdf-2.2.5.jar` adicionada ao projeto. |
| **Relatório PDF** | Método `gerarRelatorioFornecedores()` criado no Controller. |
| **Consulta de Fornecedores** | Registros recuperados do MySQL em ordem alfabética. |
| **Tabela PDF** | Dados organizados em quatro colunas com `PdfPTable`. |
| **Totalizador** | Contagem de fornecedores exibida no final do relatório. |
| **Menu Principal** | Botão Produtos adicionado à janela `Main`. |
| **Formulário de Produtos** | Estrutura visual criada com `JDialog`. |
| **Relacionamento** | `JComboBox` preparado para selecionar fornecedores. |

### Próximas Etapas do Módulo de Produtos

A estrutura visual de `FrmProduto.java` foi criada, mas ainda faltam as funcionalidades de manipulação dos dados.

As próximas etapas naturais são:

1. Criar a tabela `produtos` no MySQL.
2. Criar a classe Model `Produto.java`.
3. Criar o Controller `ProdutoController.java`.
4. Consultar os fornecedores cadastrados e preencher o `cboFornecedor`.
5. Atualizar o campo `textIDFornecedor` conforme a seleção.
6. Implementar as operações CRUD de produtos.
7. Aplicar validações aos campos de preço e estoque.

**Conclusão:** nesta aula, aprendi a integrar uma aplicação Java Swing aos recursos nativos do sistema operacional, gerar relatórios profissionais em PDF utilizando OpenPDF e ampliar a estrutura do BL-PDV com o início do módulo de produtos. A criação do `FrmProduto` e o relacionamento planejado por meio de uma chave estrangeira preparam o sistema para gerenciar mercadorias vinculadas aos seus fornecedores.

---

# Operações CRUD: Pesquisa (Read), Edição (Update), Limpeza de Formulário e Exclusão (Delete) em Java Swing — Projeto BL-PDV

# PARTE 1 — Pesquisa, Edição e Limpeza de Formulário

## 1. Visão Geral

Nesta etapa, dei continuidade à construção do módulo de fornecedores do **BL-PDV**, avançando na implementação dos métodos **Read (Leitura/Busca)** e **Update (Atualização/Edição)** do ciclo CRUD.

Foram integradas as seguintes funcionalidades:

1. **Limpeza de Campos (`limparCampos()`):** implementação de um método utilitário acionado pelo botão `btnLimpar` para redefinir os componentes visuais e reabilitar o botão `btnAdicionar`.
2. **Pesquisa por Nome (`buscar()`):** consulta ao banco de dados MySQL utilizando a instrução SQL `LIKE` com os caracteres coringa `%` e a interface `ResultSet`.
3. **Preenchimento Automático:** quando um fornecedor é encontrado, seus dados são carregados no formulário e o botão `btnAdicionar` é desabilitado para evitar uma nova inserção acidental.
4. **Mapeamento da Tecla Enter (`setDefaultButton()`):** associação do botão `btnBuscar` ao acionamento da tecla Enter no formulário.
5. **Edição de Dados (`editarFornecedor()`):** execução do comando SQL `UPDATE`, filtrado pela chave primária `idFornecedor`, permitindo alterar nome, telefone, e-mail e site.

---

## 2. Entendendo os Conceitos

### 2.1. O Ciclo de Vida dos Estados do Formulário (Inserção vs. Edição)

Em formulários de cadastro comerciais, a interface precisa alternar entre dois modos de operação para evitar erros do usuário.

#### Modo Inserção (Novo Registro)

- O campo `textID` está vazio.
- O botão `btnAdicionar` está habilitado.
- O operador digita os dados e clica em "Adicionar".
- O sistema realiza a inserção de um novo registro no banco de dados.

#### Modo Edição (Registro Existente)

- O operador realiza uma busca com sucesso.
- Os dados do fornecedor são carregados na tela.
- O campo `textID` exibe o código do registro encontrado.
- O botão `btnAdicionar` fica desabilitado.
- O operador pode editar os dados existentes ou limpar o formulário para voltar ao modo de inserção.

### Representação do fluxo

```text
                   +--------------------------+
                   |  Formulário Inicializado |
                   | (btnAdicionar Habilitado)|
                   +--------------------------+
                               |
             +-----------------+-----------------+
             |                                   |
     [Clique em Buscar]                   [Clique em Limpar]
             |                                   |
             v                                   v
+-----------------------+              +---------------------+
| Fornecedor Encontrado |              |  Campos Resetados   |
| (btnAdicionar FALSE)  |              | (btnAdicionar TRUE) |
+-----------------------+              +---------------------+
```

### 2.2. Pesquisa Flexível com o Operador SQL `LIKE`

Em vez de exigir que o usuário digite o nome exato e completo do fornecedor, utilizamos o operador SQL `LIKE` com o caractere coringa `%`.

Exemplo:

```sql
SELECT * FROM fornecedores
WHERE nome LIKE '%Tatuapé%';
```

Isso permite localizar fornecedores mesmo que o operador digite apenas parte do nome.

Por exemplo, pesquisar por `"Tatuapé"` pode encontrar:

```text
Distribuidora Senac Tatuapé Ltda
```

No JDBC, utilizamos:

```java
stmt.setString(1, "%" + nome + "%");
```

Assim, o valor pesquisado é enviado ao primeiro parâmetro da instrução SQL.

### 2.3. A Interface `ResultSet` (Navegação de Resultados)

Quando executamos um `SELECT` no banco através do método:

```java
stmt.executeQuery();
```

O MySQL devolve os resultados da consulta encapsulados em um objeto `ResultSet`.

O método:

```java
rs.next();
```

Move o cursor para a próxima linha do resultado.

#### Possíveis resultados

- **Retorna `true`:** indica que existe uma linha disponível para leitura.
- **Retorna `false`:** indica que não existem mais linhas disponíveis.

Quando encontramos um registro, extraímos seus valores utilizando:

```java
rs.getInt("idFornecedor");
rs.getString("nome");
```

---

## 3. Conceitos Fundamentais

### 3.1. Associação da Tecla Enter via `getRootPane().setDefaultButton()`

Permite configurar um botão padrão para ser acionado automaticamente quando o usuário pressionar a tecla Enter em um formulário `JDialog`.

Exemplo:

```java
getRootPane().setDefaultButton(btnBuscar);
```

**Resultado:** o usuário pode digitar o nome do fornecedor e pressionar Enter para executar a busca, sem precisar clicar manualmente no botão.

### 3.2. O Método SQL `UPDATE` com Filtro `WHERE`

A instrução SQL utilizada para alterar dados é:

```sql
UPDATE fornecedores
SET nome = ?, fone = ?, email = ?, site = ?
WHERE idFornecedor = ?;
```

A cláusula `WHERE` identifica exatamente qual registro deverá ser atualizado.

**Atenção:** utilizar `UPDATE` sem `WHERE` pode modificar todos os registros da tabela.

### 3.3. Conversão de Tipos com `Integer.parseInt()` e `String.valueOf()`

Durante a comunicação entre o formulário e o banco, precisamos converter o ID entre `String` e `int`.

#### `String.valueOf(int)`

Converte um número inteiro em texto.

Exemplo:

```java
textID.setText(String.valueOf(f.getIdFornecedor()));
```

Se o ID for `1`, o campo receberá o texto `"1"`.

#### `Integer.parseInt(String)`

Converte uma String numérica em um número inteiro.

Exemplo:

```java
fornecedor.setIdFornecedor(
    Integer.parseInt(textID.getText())
);
```

Isso permite enviar o ID ao Controller como um valor inteiro.

**Atenção:** se a String estiver vazia ou possuir caracteres que não representam um número inteiro, poderá ocorrer uma `NumberFormatException`.

---

## 4. Código / Exemplos Práticos

### Arquivo 1: Camada Controller com Create, Read e Update (`FornecedorController.java`)

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import database.Database;
import model.Fornecedor;

/**
 * Controller responsável pelo processamento de regras de negócio
 * e operações CRUD de Fornecedores.
 *
 * @author Bruss Loza
 */
public class FornecedorController {

    private Database database = new Database();

    // =========================================================================
    // 1. CRUD CREATE - ADICIONAR FORNECEDOR
    // =========================================================================

    public void adicionar(Fornecedor fornecedor) {

        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site)
            VALUES (?, ?, ?, ?)
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {

            System.err.println(
                "Erro ao adicionar fornecedor: " + e.getMessage()
            );

            e.printStackTrace();
        }
    }

    // =========================================================================
    // 2. CRUD READ - BUSCAR FORNECEDOR POR NOME
    // =========================================================================

    public Fornecedor buscar(String nome) {

        String sql = """
            SELECT idFornecedor, nome, fone, email, site
            FROM fornecedores
            WHERE nome LIKE ?
            """;

        Fornecedor fornecedor = null;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            // Adiciona os caracteres coringa % para busca parcial
            stmt.setString(1, "%" + nome + "%");

            ResultSet rs = stmt.executeQuery();

            // Se encontrar ao menos um registro correspondente
            if (rs.next()) {

                fornecedor = new Fornecedor();

                fornecedor.setIdFornecedor(
                    rs.getInt("idFornecedor")
                );

                fornecedor.setNome(
                    rs.getString("nome")
                );

                fornecedor.setFone(
                    rs.getString("fone")
                );

                fornecedor.setEmail(
                    rs.getString("email")
                );

                fornecedor.setSite(
                    rs.getString("site")
                );
            }

            // Encerramento dos recursos de banco
            rs.close();
            stmt.close();
            con.close();

            return fornecedor;

        } catch (Exception e) {

            System.err.println(
                "Erro ao buscar fornecedor: " + e.getMessage()
            );

            e.printStackTrace();

            return null;
        }
    }

    // =========================================================================
    // 3. CRUD UPDATE - EDITAR FORNECEDOR EXISTENTE
    // =========================================================================

    public void editarFornecedor(Fornecedor fornecedor) {

        String sql = """
            UPDATE fornecedores
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idFornecedor = ?
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            // Preenchimento dos parâmetros ordenados (1 a 5)
            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.setInt(
                5,
                fornecedor.getIdFornecedor()
            );

            // Executa a alteração na tabela
            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {

            System.err.println(
                "Erro ao editar fornecedor: " + e.getMessage()
            );

            e.printStackTrace();
        }
    }
}
```

### Arquivo 2: Formulário Modal de Fornecedores (`FrmFornecedor.java`)

```java
package view;

import java.awt.Cursor;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

/**
 * Interface Gráfica de Cadastro, Consulta, Edição e Limpeza de Fornecedores.
 */
public class FrmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;

    private JLabel lblID;
    private JTextField textID;
    private JTextField textNome;
    private JLabel lblNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JLabel lblFone;
    private JLabel lblEmail;
    private JTextField textSite;
    private JLabel lblSite;

    // Botões de Ação
    private JButton btnAdicionar;
    private JButton btnLimpar;
    private JButton btnBuscar;
    private JButton btnEditar;

    public static void main(String[] args) {

        FlatDarkLaf.setup();

        try {

            FrmFornecedor dialog = new FrmFornecedor();

            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmFornecedor() {

        setModal(true);
        setResizable(false);
        setTitle("Fornecedores");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
            FrmFornecedor.class.getResource("/img/fornecedor.png")
        ));

        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null);

        // Instanciação da camada MVC
        FornecedorController controller = new FornecedorController();
        Fornecedor fornecedor = new Fornecedor();

        // --- CAMPOS DO FORMULÁRIO ---

        lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 19, 17);

        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false);
        textID.setBounds(29, 10, 96, 20);

        getContentPane().add(textID);
        textID.setColumns(10);

        lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 44, 48, 17);

        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);

        getContentPane().add(textNome);
        textNome.setDocument(new Validador(50, "texto"));

        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);

        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 121, 20);

        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20));

        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);

        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);

        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50));

        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 138, 32, 17);

        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);

        getContentPane().add(textSite);

        // --- BOTÃO BUSCAR (CRUD READ) ---

        btnBuscar = new JButton("Buscar");

        btnBuscar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Informe o nome do fornecedor"
                    );

                    textNome.requestFocus();

                } else {

                    String nome = textNome.getText();

                    Fornecedor f = controller.buscar(nome);

                    if (f != null) {

                        textID.setText(
                            String.valueOf(f.getIdFornecedor())
                        );

                        textNome.setText(f.getNome());
                        textFone.setText(f.getFone());
                        textEmail.setText(f.getEmail());
                        textSite.setText(f.getSite());

                        // Bloqueia adição de duplicados
                        btnAdicionar.setEnabled(false);

                    } else {

                        JOptionPane.showMessageDialog(
                            null,
                            "Fornecedor não cadastrado"
                        );

                        limparCampos();
                    }
                }
            }
        });

        btnBuscar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnBuscar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/buscar.png")
        ));

        btnBuscar.setBounds(350, 37, 126, 33);

        getContentPane().add(btnBuscar);

        // Associa a tecla Enter ao botão Buscar
        getRootPane().setDefaultButton(btnBuscar);

        // --- BOTÃO ADICIONAR (CRUD CREATE) ---

        btnAdicionar = new JButton("");

        btnAdicionar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o nome do fornecedor."
                    );

                    textNome.requestFocus();

                } else if (textFone.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o telefone do fornecedor."
                    );

                    textFone.requestFocus();

                } else {

                    // Transferência dos dados para o Model
                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    // Envio do objeto Model para o Controller
                    controller.adicionar(fornecedor);

                    JOptionPane.showMessageDialog(
                        null,
                        "Fornecedor adicionado com sucesso."
                    );

                    limparCampos();
                }
            }
        });

        btnAdicionar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnAdicionar.setToolTipText("Adicionar");

        btnAdicionar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/adicionar.png")
        ));

        btnAdicionar.setBounds(29, 338, 89, 73);

        getContentPane().add(btnAdicionar);

        // --- BOTÃO EDITAR (CRUD UPDATE) ---

        btnEditar = new JButton("");

        btnEditar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o nome do fornecedor"
                    );

                    textNome.requestFocus();

                } else if (textFone.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o telefone do fornecedor"
                    );

                    textFone.requestFocus();

                } else if (textEmail.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o email do fornecedor"
                    );

                    textEmail.requestFocus();

                } else if (textSite.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o site do fornecedor"
                    );

                    textSite.requestFocus();

                } else {

                    fornecedor.setIdFornecedor(
                        Integer.parseInt(textID.getText())
                    );

                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.editarFornecedor(fornecedor);

                    JOptionPane.showMessageDialog(
                        null,
                        "Dados do fornecedor alterados com sucesso."
                    );

                    limparCampos();
                }
            }
        });

        btnEditar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnEditar.setToolTipText("Editar");

        btnEditar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/editar.png")
        ));

        btnEditar.setBounds(135, 338, 89, 73);

        getContentPane().add(btnEditar);

        // --- BOTÃO LIMPAR CAMPOS ---

        btnLimpar = new JButton("");

        btnLimpar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {
                limparCampos();
            }
        });

        btnLimpar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnLimpar.setToolTipText("Limpar campos");

        btnLimpar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/limpar.png")
        ));

        btnLimpar.setBounds(241, 338, 89, 73);

        getContentPane().add(btnLimpar);
    }

    /**
     * Reseta todos os campos de texto do formulário
     * e reabilita o botão Adicionar.
     */
    void limparCampos() {

        textID.setText(null);
        textNome.setText(null);
        textFone.setText(null);
        textEmail.setText(null);
        textSite.setText(null);

        btnAdicionar.setEnabled(true);

        textNome.requestFocus();
    }
}
```

---

## 5. Desmontando o Código

### 5.1. Desmontando a Busca com `ResultSet` em `FornecedorController`

Trecho principal:

```java
stmt.setString(1, "%" + nome + "%");

ResultSet rs = stmt.executeQuery();

if (rs.next()) {

    fornecedor = new Fornecedor();

    fornecedor.setIdFornecedor(
        rs.getInt("idFornecedor")
    );

    fornecedor.setNome(
        rs.getString("nome")
    );

    // ...
}
```

#### Explicação

**1. `stmt.setString(1, "%" + nome + "%")`**

Adiciona os caracteres coringa `%` antes e depois do nome pesquisado.

Se o usuário pesquisar por `"Senac"`, a consulta enviada ao MySQL será equivalente a:

```sql
WHERE nome LIKE '%Senac%'
```

Isso permite encontrar qualquer registro cujo nome contenha a palavra pesquisada.

**2. `ResultSet rs = stmt.executeQuery()`**

Executa a consulta de leitura (`SELECT`) e retorna uma tabela de resultados.

**3. `if (rs.next())`**

Avança o cursor do `ResultSet` para a primeira linha disponível.

Se a busca retornar dados, instancia o objeto `Fornecedor` e preenche seus atributos utilizando os nomes das colunas da tabela SQL.

Exemplos:

```java
rs.getInt("idFornecedor");
rs.getString("nome");
```

### 5.2. Desmontando a Edição SQL (`editarFornecedor()`)

Trecho principal:

```java
String sql = """
    UPDATE fornecedores
    SET nome = ?, fone = ?, email = ?, site = ?
    WHERE idFornecedor = ?
    """;

PreparedStatement stmt = con.prepareStatement(sql);

stmt.setString(1, fornecedor.getNome());
stmt.setString(2, fornecedor.getFone());
stmt.setString(3, fornecedor.getEmail());
stmt.setString(4, fornecedor.getSite());

stmt.setInt(5, fornecedor.getIdFornecedor());

stmt.executeUpdate();
```

#### Mapeamento dos parâmetros

| Parâmetro | Campo atualizado |
|---|---|
| `1` | `nome` |
| `2` | `fone` |
| `3` | `email` |
| `4` | `site` |
| `5` | `idFornecedor` (utilizado na cláusula `WHERE`). |

O comando:

```java
stmt.setInt(5, fornecedor.getIdFornecedor());
```

Passa a chave primária inteira, recuperada do campo `textID`, para garantir que apenas o registro identificado seja atualizado.

---

## 6. Passo a Passo: Testando Busca, Edição e Limpeza

### Passo 1: Iniciar a Aplicação e Abrir o Cadastro

- Execute `Main.java` no Eclipse.
- Clique no botão **Fornecedores**.

### Passo 2: Realizar uma Busca por Nome (Read)

- No campo Nome, digite o nome de um fornecedor já cadastrado ou apenas parte dele.
- Pressione a tecla Enter para acionar o botão `btnBuscar`.
- Observe que os campos ID, Fone, Email e Site são preenchidos automaticamente.
- Observe que o botão Adicionar fica desabilitado, impedindo uma nova inserção acidental.

### Passo 3: Editar os Dados (Update)

- Altere o número de telefone no campo `textFone` ou o e-mail no campo `textEmail`.
- Clique no botão Editar (`btnEditar`).
- Observe a mensagem de confirmação.
- Note que o método `limparCampos()` é chamado automaticamente, limpando a tela e reabilitando o botão Adicionar.

### Passo 4: Confirmar as Alterações no MySQL Workbench

No MySQL Workbench, execute:

```sql
USE blpdv;

SELECT * FROM fornecedores;
```

Verifique se as alterações foram gravadas corretamente na linha correspondente ao `idFornecedor`.

---

## 7. Tabelas Comparativas

### Tabela 1: Métodos CRUD Implementados até o Momento

| Operação | Comando SQL | Método no Controller | Método JDBC | Ação na Interface |
|---|---|---|---|---|
| **Create (Criar)** | `INSERT INTO` | `adicionar(fornecedor)` | `executeUpdate()` | Botão `btnAdicionar`. |
| **Read (Ler)** | `SELECT ... WHERE` | `buscar(nome)` | `executeQuery()` | Botão `btnBuscar` / tecla Enter. |
| **Update (Editar)** | `UPDATE ... WHERE` | `editarFornecedor(fornecedor)` | `executeUpdate()` | Botão `btnEditar`. |

### Tabela 2: Controle de Interface Conforme o Estado da Busca

| Estado da Tela | `textID` | `btnAdicionar` | Botões `btnEditar` / `btnLimpar` |
|---|---|---|---|
| Inicial / Após Limpar | Vazio. | Habilitado (`true`). | Disponíveis para uso. |
| Após Busca com Sucesso | Preenchido com ID. | Desabilitado (`false`). | Prontos para editar ou limpar. |

---

## 8. Erros Comuns e Cuidados

### 8.1. Esquecer a Cláusula `WHERE` no SQL de Update

**Perigoso:**

```sql
UPDATE fornecedores
SET nome = 'Empresa X',
    fone = '11 0000-0000';
```

Esse comando pode atualizar todos os fornecedores da tabela com os mesmos dados.

**Correto:**

```sql
UPDATE fornecedores
SET nome = ?, fone = ?
WHERE idFornecedor = ?;
```

A cláusula `WHERE` é indispensável para identificar o registro que será alterado.

### 8.2. Erro de Conversão `NumberFormatException` na Edição

Se o usuário clicar no botão Editar com o formulário em branco, sem ter realizado uma busca prévia, o campo `textID` estará vazio.

Ao executar:

```java
Integer.parseInt(textID.getText());
```

O Java poderá disparar uma exceção `NumberFormatException`.

**Solução:** verificar se `textID` está preenchido antes de fazer a conversão.

Exemplo:

```java
if (textID.getText().isBlank()) {

    JOptionPane.showMessageDialog(
        null,
        "Busque um fornecedor antes de editar."
    );

    textNome.requestFocus();

    return;
}
```

### 8.3. Falha de Extensão das Imagens dos Botões

As imagens dos botões precisam ter nomes e extensões padronizados.

Exemplo de possíveis arquivos:

```text
adicionar.png
buscar.png
editar.png
limpar.png
```

**Cuidado:** se o código procurar `limpar.jpg`, mas o arquivo estiver salvo como `limpar.png`, o Java não encontrará a imagem no caminho informado.

---

## 9. Conteúdo Complementar e Aprofundamento

### 9.1. Busca com Múltiplos Resultados

O operador:

```sql
LIKE '%nome%'
```

Pode encontrar mais de um fornecedor com nomes parecidos.

Exemplo:

```text
Distribuidora A
Distribuidora B
Distribuidora Senac
```

Se o usuário pesquisar por `"Distribuidora"`, a consulta poderá retornar todos esses registros.

Entretanto, a implementação atual utiliza:

```java
if (rs.next())
```

Isso significa que apenas o primeiro registro retornado é carregado no formulário.

Em etapas futuras, essa funcionalidade poderá evoluir para uma lista de seleção ou uma tabela (`JTable`) quando a busca encontrar vários resultados.

### 9.2. Cuidado com o Retorno do Controller

Na implementação apresentada, os métodos `adicionar()` e `editarFornecedor()` possuem retorno `void`.

Isso significa que a View não consegue saber se a operação realmente foi concluída.

Por exemplo: se ocorrer uma falha de conexão com o MySQL, o Controller poderá imprimir o erro no console, mas a tela ainda poderá exibir a mensagem de sucesso.

Uma melhoria é fazer esses métodos retornarem `boolean`:

- `true`: operação realizada com sucesso.
- `false`: operação não realizada.

Também é possível utilizar `try-with-resources` para fechar automaticamente os recursos JDBC.

### 9.3. Diferença entre Limpar e Editar

As duas ações possuem finalidades diferentes:

- **Limpar:** apaga os dados da tela e retorna o formulário para o modo de inserção.
- **Editar:** utiliza o ID do fornecedor encontrado para alterar os dados do registro existente no banco.

O método `limparCampos()` não exclui nem modifica registros no MySQL. Ele apenas altera o estado visual do formulário.

---

## 10. Resumo Relâmpago — Parte 1

1. O método `limparCampos()` apaga os textos do formulário e reabilita o botão `btnAdicionar`.
2. A busca utiliza o operador SQL `LIKE` com `%` para permitir pesquisas parciais.
3. O método `stmt.executeQuery()` executa o `SELECT` e retorna um objeto `ResultSet`.
4. O método `rs.next()` avança o cursor e verifica se existem resultados na consulta.
5. O comando `getRootPane().setDefaultButton(btnBuscar)` vincula a tecla Enter ao botão Buscar.
6. Ao localizar um fornecedor, o botão `btnAdicionar` é desabilitado com `setEnabled(false)`.
7. O comando SQL `UPDATE fornecedores SET ... WHERE idFornecedor = ?` altera os dados no banco.
8. A conversão da chave primária para atualização é feita por `Integer.parseInt(textID.getText())`.
9. É obrigatório incluir a cláusula `WHERE` no `UPDATE` para evitar alterar todas as linhas da tabela.
10. O teste no MySQL Workbench, utilizando `SELECT * FROM fornecedores;`, permite verificar as alterações.

---

## 11. Guia Rápido de Memorização — Parte 1

### Consulta SQL Parcial (Read)

```java
String sql = """
    SELECT * FROM fornecedores
    WHERE nome LIKE ?
    """;

PreparedStatement stmt = con.prepareStatement(sql);

stmt.setString(1, "%" + nome + "%");

ResultSet rs = stmt.executeQuery();

if (rs.next()) {
    // Carrega os dados do fornecedor
}
```

### Alteração SQL por ID (Update)

```java
String sql = """
    UPDATE fornecedores
    SET nome = ?, fone = ?, email = ?, site = ?
    WHERE idFornecedor = ?
    """;

PreparedStatement stmt = con.prepareStatement(sql);

stmt.setString(1, f.getNome());
stmt.setString(2, f.getFone());
stmt.setString(3, f.getEmail());
stmt.setString(4, f.getSite());

stmt.setInt(5, f.getIdFornecedor());

stmt.executeUpdate();
```

### Limpar Formulário

```java
void limparCampos() {

    textID.setText(null);
    textNome.setText(null);
    textFone.setText(null);
    textEmail.setText(null);
    textSite.setText(null);

    btnAdicionar.setEnabled(true);

    textNome.requestFocus();
}
```

---

# PARTE 2 — Conclusão do CRUD: Exclusão de Registros (Delete) com Confirmação Visual em Java Swing

## 12. Visão Geral

Nesta etapa, finalizei o ciclo completo do **CRUD (Create, Read, Update, Delete)** no cadastro de fornecedores do BL-PDV ao implementar a funcionalidade de **Exclusão de Registros (Delete)**.

Com esse avanço:

1. Criei o botão de exclusão (`btnExcluir`) na interface gráfica `FrmFornecedor.java`, integrando uma caixa de diálogo de confirmação com `JOptionPane.showConfirmDialog()`.
2. Implementei o método `excluir(int idFornecedor)` na classe `FornecedorController.java`, utilizando o comando SQL `DELETE FROM fornecedores WHERE idFornecedor = ?` com `PreparedStatement`.
3. Completei o fluxo de integração entre View, Controller e banco de dados.
4. Testei a busca, a confirmação visual de exclusão, a limpeza automática da tela e a verificação final da tabela no MySQL Workbench.

---

## 13. Entendendo o Conceito

### 13.1. Operações Destrutivas e Caixas de Confirmação

No desenvolvimento de sistemas de gestão, a exclusão física de um registro da base de dados é uma ação que pode causar perda permanente de informações.

Se o operador clicar no botão "Excluir" por engano, os dados poderão ser removidos do banco.

Por esse motivo, não devemos executar um `DELETE` diretamente ao clicar no botão.

Utilizamos uma caixa de diálogo de confirmação visual com:

```java
JOptionPane.showConfirmDialog();
```

O sistema só executa a instrução no banco se o usuário clicar explicitamente na opção **Sim** (`YES_OPTION`).

#### Analogia da Lixeira do Sistema Operacional

Imagine que você selecionou um arquivo importante no computador.

Quando aperta Delete, o sistema operacional pode exibir a pergunta:

"Tem certeza de que deseja excluir este arquivo?"

A caixa `JOptionPane.showConfirmDialog()` funciona de maneira semelhante: ela solicita que o usuário confirme antes de executar a ação.

### 13.2. O Ciclo Completo do CRUD no Projeto BL-PDV

Com a funcionalidade de exclusão, o módulo de fornecedores passa a possuir as quatro operações principais do CRUD.

```text
                         +------------------------+
                         |  FORMULÁRIO (VIEW)     |
                         |   (FrmFornecedor.java) |
                         +------------------------+
                                      |
       +-------------------+----------+----------+-------------------+
       |                   |                     |                   |
  [1. CREATE]          [2. READ]             [3. UPDATE]         [4. DELETE]
  btnAdicionar         btnBuscar             btnEditar           btnExcluir
       |                   |                     |                   |
       v                   v                     v                   v
+-------------------------------------------------------------------------------------+
|                             CAMADA CONTROLLER                                      |
|                          (FornecedorController.java)                              |
+-------------------------------------------------------------------------------------+
       |                   |                     |                   |
       | INSERT INTO       | SELECT FROM         | UPDATE SET        | DELETE FROM
       v                   v                     v                   v
+-------------------------------------------------------------------------------------+
|                              BANCO DE DADOS MYSQL                                  |
|                                (Tabela fornecedores)                              |
+-------------------------------------------------------------------------------------+
```

### 13.3. `JOptionPane.showConfirmDialog()`

É um método estático do Swing responsável por exibir uma janela de confirmação.

Pode apresentar opções como:

- Sim.
- Não.
- Cancelar.

Sintaxe:

```java
JOptionPane.showConfirmDialog(
    parent,
    mensagem,
    titulo,
    tipoDeOpcao
);
```

O método retorna um valor inteiro representando a escolha do usuário.

Constantes importantes:

| Constante | Significado |
|---|---|
| `JOptionPane.YES_OPTION` | Usuário escolheu Sim. |
| `JOptionPane.NO_OPTION` | Usuário escolheu Não. |
| `JOptionPane.CANCEL_OPTION` | Usuário escolheu Cancelar, quando essa opção está disponível. |

### 13.4. `DELETE FROM` com `WHERE`

O comando SQL utilizado para remover registros é:

```sql
DELETE FROM fornecedores
WHERE idFornecedor = ?;
```

A cláusula `WHERE` identifica qual registro será removido.

**Atenção crítica:** a inclusão do filtro `WHERE idFornecedor = ?` é obrigatória para excluir somente o fornecedor selecionado.

Sem essa cláusula, o comando pode apagar todos os registros da tabela.

### 13.5. Captura do ID para Exclusão

Diferentemente da busca, que utiliza o campo de texto do nome, a exclusão deve utilizar a chave primária `idFornecedor`.

Isso garante que o sistema tente remover o registro exato que foi carregado na tela.

O ID é obtido por:

```java
int idFornecedor = Integer.parseInt(textID.getText());
```

---

## 14. Código / Exemplos Práticos — CRUD Completo

### Arquivo 1: Camada Controller com CRUD Completo (`FornecedorController.java`)

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import database.Database;
import model.Fornecedor;

/**
 * Controller responsável pelo processamento do CRUD completo
 * da tabela 'fornecedores'.
 *
 * @author Bruss Loza
 */
public class FornecedorController {

    private Database database = new Database();

    // =========================================================================
    // 1. CRUD CREATE - ADICIONAR FORNECEDOR
    // =========================================================================

    public void adicionar(Fornecedor fornecedor) {

        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site)
            VALUES (?, ?, ?, ?)
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {

            System.err.println(
                "Erro ao adicionar fornecedor: " + e.getMessage()
            );

            e.printStackTrace();
        }
    }

    // =========================================================================
    // 2. CRUD READ - BUSCAR FORNECEDOR POR NOME
    // =========================================================================

    public Fornecedor buscar(String nome) {

        String sql = """
            SELECT idFornecedor, nome, fone, email, site
            FROM fornecedores
            WHERE nome LIKE ?
            """;

        Fornecedor fornecedor = null;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, "%" + nome + "%");

            ResultSet rs = stmt.executeQuery();

            if (rs.next()) {

                fornecedor = new Fornecedor();

                fornecedor.setIdFornecedor(
                    rs.getInt("idFornecedor")
                );

                fornecedor.setNome(
                    rs.getString("nome")
                );

                fornecedor.setFone(
                    rs.getString("fone")
                );

                fornecedor.setEmail(
                    rs.getString("email")
                );

                fornecedor.setSite(
                    rs.getString("site")
                );
            }

            rs.close();
            stmt.close();
            con.close();

            return fornecedor;

        } catch (Exception e) {

            System.err.println(
                "Erro ao buscar fornecedor: " + e.getMessage()
            );

            e.printStackTrace();

            return null;
        }
    }

    // =========================================================================
    // 3. CRUD UPDATE - EDITAR FORNECEDOR EXISTENTE
    // =========================================================================

    public void editarFornecedor(Fornecedor fornecedor) {

        String sql = """
            UPDATE fornecedores
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idFornecedor = ?
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            stmt.setInt(
                5,
                fornecedor.getIdFornecedor()
            );

            stmt.executeUpdate();

            stmt.close();
            con.close();

        } catch (Exception e) {

            System.err.println(
                "Erro ao editar fornecedor: " + e.getMessage()
            );

            e.printStackTrace();
        }
    }

    // =========================================================================
    // 4. CRUD DELETE - EXCLUIR FORNECEDOR POR ID
    // =========================================================================

    public void excluir(int idFornecedor) {

        String sql = """
            DELETE FROM fornecedores
            WHERE idFornecedor = ?
            """;

        try {

            Connection con = database.conectar();

            PreparedStatement stmt = con.prepareStatement(sql);

            // Define a chave primária a ser removida
            stmt.setInt(1, idFornecedor);

            // Executa a instrução DELETE no MySQL
            stmt.executeUpdate();

            // Encerra os recursos de banco de dados
            stmt.close();
            con.close();

        } catch (Exception e) {

            System.err.println(
                "Erro ao excluir fornecedor: " + e.getMessage()
            );

            e.printStackTrace();
        }
    }
}
```

### Arquivo 2: Formulário Modal com CRUD Completo (`FrmFornecedor.java`)

```java
package view;

import java.awt.Cursor;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

/**
 * Interface Gráfica com Suporte Completo ao CRUD de Fornecedores.
 */
public class FrmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;

    private JLabel lblID;
    private JTextField textID;
    private JTextField textNome;
    private JLabel lblNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JLabel lblFone;
    private JLabel lblEmail;
    private JTextField textSite;
    private JLabel lblSite;

    // Botões de Ação do CRUD
    private JButton btnAdicionar;
    private JButton btnLimpar;
    private JButton btnBuscar;
    private JButton btnEditar;
    private JButton btnExcluir;

    public static void main(String[] args) {

        FlatDarkLaf.setup();

        try {

            FrmFornecedor dialog = new FrmFornecedor();

            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmFornecedor() {

        setModal(true);
        setResizable(false);
        setTitle("Fornecedores");

        setIconImage(Toolkit.getDefaultToolkit().getImage(
            FrmFornecedor.class.getResource("/img/fornecedor.png")
        ));

        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null);

        // Instanciação da camada de controle e modelo
        FornecedorController controller = new FornecedorController();
        Fornecedor fornecedor = new Fornecedor();

        // --- COMPONENTES VISUAIS DA TELA ---

        lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 19, 17);

        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false);
        textID.setBounds(29, 10, 96, 20);

        getContentPane().add(textID);
        textID.setColumns(10);

        lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 44, 48, 17);

        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);

        getContentPane().add(textNome);
        textNome.setDocument(new Validador(50, "texto"));

        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);

        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 121, 20);

        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20));

        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);

        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);

        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50));

        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 138, 32, 17);

        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);

        getContentPane().add(textSite);

        // --- BOTÃO BUSCAR (CRUD READ) ---

        btnBuscar = new JButton("Buscar");

        btnBuscar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Informe o nome do fornecedor"
                    );

                    textNome.requestFocus();

                } else {

                    String nome = textNome.getText();

                    Fornecedor f = controller.buscar(nome);

                    if (f != null) {

                        textID.setText(
                            String.valueOf(f.getIdFornecedor())
                        );

                        textNome.setText(f.getNome());
                        textFone.setText(f.getFone());
                        textEmail.setText(f.getEmail());
                        textSite.setText(f.getSite());

                        // Bloqueia adição de registros duplicados
                        btnAdicionar.setEnabled(false);

                    } else {

                        JOptionPane.showMessageDialog(
                            null,
                            "Fornecedor não cadastrado"
                        );

                        limparCampos();
                    }
                }
            }
        });

        getRootPane().setDefaultButton(btnBuscar);

        btnBuscar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnBuscar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/buscar.png")
        ));

        btnBuscar.setBounds(368, 37, 126, 33);

        getContentPane().add(btnBuscar);

        // --- BOTÃO ADICIONAR (CRUD CREATE) ---

        btnAdicionar = new JButton("");

        btnAdicionar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o nome do fornecedor."
                    );

                    textNome.requestFocus();

                } else if (textFone.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o telefone do fornecedor."
                    );

                    textFone.requestFocus();

                } else {

                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.adicionar(fornecedor);

                    JOptionPane.showMessageDialog(
                        null,
                        "Fornecedor adicionado com sucesso."
                    );

                    limparCampos();
                }
            }
        });

        btnAdicionar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnAdicionar.setToolTipText("Adicionar");

        btnAdicionar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/adicionar.png")
        ));

        btnAdicionar.setBounds(29, 338, 89, 73);

        getContentPane().add(btnAdicionar);

        // --- BOTÃO EDITAR (CRUD UPDATE) ---

        btnEditar = new JButton("");

        btnEditar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                if (textNome.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o nome do fornecedor"
                    );

                    textNome.requestFocus();

                } else if (textFone.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Preencha o telefone do fornecedor"
                    );

                    textFone.requestFocus();

                } else {

                    fornecedor.setIdFornecedor(
                        Integer.parseInt(textID.getText())
                    );

                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    controller.editarFornecedor(fornecedor);

                    JOptionPane.showMessageDialog(
                        null,
                        "Dados do fornecedor alterados com sucesso."
                    );

                    limparCampos();
                }
            }
        });

        btnEditar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnEditar.setToolTipText("Editar");

        btnEditar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/editar.png")
        ));

        btnEditar.setBounds(135, 338, 89, 73);

        getContentPane().add(btnEditar);

        // --- BOTÃO EXCLUIR (CRUD DELETE) ---

        btnExcluir = new JButton("");

        btnExcluir.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {

                // Validação: Garante que um fornecedor foi selecionado
                if (textNome.getText().isBlank()
                        || textID.getText().isBlank()) {

                    JOptionPane.showMessageDialog(
                        null,
                        "Selecione ou busque um fornecedor para excluir."
                    );

                    textNome.requestFocus();

                } else {

                    // Resgata a chave primária
                    int idFornecedor = Integer.parseInt(
                        textID.getText()
                    );

                    // Caixa de confirmação de exclusão
                    int resposta = JOptionPane.showConfirmDialog(
                        null,
                        "Deseja realmente excluir este fornecedor?",
                        "Atenção!",
                        JOptionPane.YES_NO_OPTION,
                        JOptionPane.QUESTION_MESSAGE
                    );

                    // Executa somente se a confirmação for positiva
                    if (resposta == JOptionPane.YES_OPTION) {

                        controller.excluir(idFornecedor);

                        limparCampos();

                        JOptionPane.showMessageDialog(
                            null,
                            "Fornecedor excluído com sucesso."
                        );
                    }
                }
            }
        });

        btnExcluir.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnExcluir.setToolTipText("Excluir");

        btnExcluir.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/excluir.png")
        ));

        btnExcluir.setBounds(241, 338, 89, 73);

        getContentPane().add(btnExcluir);

        // --- BOTÃO LIMPAR CAMPOS ---

        btnLimpar = new JButton("");

        btnLimpar.addActionListener(new ActionListener() {

            public void actionPerformed(ActionEvent e) {
                limparCampos();
            }
        });

        btnLimpar.setCursor(
            Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
        );

        btnLimpar.setToolTipText("Limpar campos");

        btnLimpar.setIcon(new ImageIcon(
            FrmFornecedor.class.getResource("/img/limpar.png")
        ));

        btnLimpar.setBounds(347, 338, 89, 73);

        getContentPane().add(btnLimpar);
    }

    /**
     * Reseta os campos do formulário e restaura
     * a interface para o modo Inserção.
     */
    void limparCampos() {

        textID.setText(null);
        textNome.setText(null);
        textFone.setText(null);
        textEmail.setText(null);
        textSite.setText(null);

        btnAdicionar.setEnabled(true);

        textNome.requestFocus();
    }
}
```

---

## 15. Desmontando o Código da Exclusão

### 15.1. Desmontando o Evento de Confirmação e Exclusão (`btnExcluir`)

Trecho principal:

```java
int idFornecedor = Integer.parseInt(textID.getText());

int resposta = JOptionPane.showConfirmDialog(
    null,
    "Deseja realmente excluir este fornecedor?",
    "Atenção!",
    JOptionPane.YES_NO_OPTION
);

if (resposta == JOptionPane.YES_OPTION) {

    controller.excluir(idFornecedor);

    limparCampos();

    JOptionPane.showMessageDialog(
        null,
        "Fornecedor excluído com sucesso."
    );
}
```

#### Explicação linha por linha

**1. `Integer.parseInt(textID.getText())`**

Obtém o ID exibido no campo `textID` e converte o texto em um número inteiro.

Esse ID foi carregado anteriormente pela operação de busca.

**2. `JOptionPane.showConfirmDialog(...)`**

Exibe uma janela pop-up perguntando se o usuário realmente deseja excluir o fornecedor.

**3. `if (resposta == JOptionPane.YES_OPTION)`**

Verifica se o usuário confirmou a operação.

- Se clicar em **Sim**, a exclusão será executada.
- Se clicar em **Não**, o bloco será ignorado.
- Se fechar a janela pelo botão `X`, a exclusão também não será executada.

**4. `controller.excluir(idFornecedor)`**

Envia o ID para o método responsável pela exclusão no Controller.

**5. `limparCampos()`**

Limpa o formulário imediatamente após a exclusão.

Isso evita que o operador continue editando ou tentando excluir um registro que acabou de ser removido.

### 15.2. Desmontando a Instrução SQL de Exclusão em `FornecedorController`

Trecho principal:

```java
String sql = """
    DELETE FROM fornecedores
    WHERE idFornecedor = ?
    """;

PreparedStatement stmt = con.prepareStatement(sql);

stmt.setInt(1, idFornecedor);

stmt.executeUpdate();

stmt.close();
con.close();
```

#### Explicação

- **`DELETE FROM fornecedores WHERE idFornecedor = ?`:** instrução SQL que identifica o registro que será apagado.
- **`stmt.setInt(1, idFornecedor)`:** vincula a variável inteira ao primeiro parâmetro `?` da consulta.
- **`stmt.executeUpdate()`:** executa o comando DELETE e retorna a quantidade de linhas afetadas.
- **`stmt.close()` e `con.close()`:** encerram os recursos utilizados pela instrução e pela conexão com o banco.

O esperado é que uma linha seja removida quando o ID informado realmente existir.

---

## 16. Passo a Passo: Testando a Exclusão Completa de um Fornecedor

### Passo 1: Iniciar o Sistema

- Execute a classe `Main.java` no Eclipse.
- Utilize `Ctrl + F11`.
- Clique no botão Fornecedores.

### Passo 2: Localizar o Fornecedor a ser Excluído

- No campo Nome, digite o nome de um fornecedor de teste previamente cadastrado.
- Pressione Enter para acionar o botão `btnBuscar`.
- Confirme que os dados do fornecedor e o código numérico no campo `textID` foram carregados.

### Passo 3: Disparar a Exclusão Visual

- Clique no botão Excluir (`btnExcluir`).
- Observe a mensagem:

```text
Deseja realmente excluir este fornecedor?
```

### Passo 4: Testar o Cancelamento

- Clique no botão **Não**.
- Verifique que os dados continuam preenchidos na tela.
- Confirme que a exclusão não foi executada.

### Passo 5: Confirmar a Exclusão

- Clique novamente no botão Excluir.
- Desta vez, clique em **Sim**.
- Observe a mensagem:

```text
Fornecedor excluído com sucesso.
```

- Note que os campos da tela foram limpos.
- O botão Adicionar voltou a ficar ativo.

### Passo 6: Validação Final no MySQL Workbench

Abra o MySQL Workbench e execute:

```sql
USE blpdv;

SELECT * FROM fornecedores;
```

#### Resultado esperado

O registro correspondente ao `idFornecedor` removido não deverá mais aparecer na tabela.

Isso permite verificar se a operação Delete foi executada corretamente.

---

## 17. Tabelas Comparativas — CRUD Completo

### Tabela 1: Quadro Resumo do CRUD Completo do Projeto BL-PDV

| Operação | Método no Controller | Comando SQL Utilizado | Método JDBC | Ação Visual na View |
|---|---|---|---|---|
| **Create (Criar)** | `adicionar(fornecedor)` | `INSERT INTO fornecedores ...` | `executeUpdate()` | Botão `btnAdicionar`. |
| **Read (Ler)** | `buscar(nome)` | `SELECT ... WHERE nome LIKE ?` | `executeQuery()` | Botão `btnBuscar` / Enter. |
| **Update (Editar)** | `editarFornecedor(fornecedor)` | `UPDATE ... WHERE idFornecedor = ?` | `executeUpdate()` | Botão `btnEditar`. |
| **Delete (Excluir)** | `excluir(idFornecedor)` | `DELETE ... WHERE idFornecedor = ?` | `executeUpdate()` | Botão `btnExcluir`. |

### Tabela 2: Tipos de Caixas de Mensagem da Classe `JOptionPane`

| Método | Objetivo | Retorno |
|---|---|---|
| `showMessageDialog(...)` | Exibe um aviso informativo ou uma mensagem de erro simples. | `void`. Apenas exibe a mensagem até o usuário fechar. |
| `showConfirmDialog(...)` | Solicita uma decisão ao usuário, como Sim, Não ou Cancelar. | `int`, representando a opção selecionada. |
| `showInputDialog(...)` | Solicita a digitação de um texto por meio de uma caixa de entrada. | `String` com o texto digitado ou `null`. |

---

## 18. Erros Comuns e Cuidados

### 18.1. Executar `DELETE` sem a Cláusula `WHERE`

**Perigoso:**

```sql
DELETE FROM fornecedores;
```

Esse comando remove todos os registros da tabela.

**Correto:**

```sql
DELETE FROM fornecedores
WHERE idFornecedor = ?;
```

O filtro identifica qual fornecedor deverá ser excluído.

### 18.2. Tentar Excluir com o Campo ID Vazio

Se o usuário clicar no botão Excluir sem antes buscar um fornecedor, o campo `textID` estará vazio.

Tentar executar:

```java
Integer.parseInt(textID.getText());
```

Resultará em uma possível exceção `NumberFormatException`.

**Solução:** verificar se o campo ID está preenchido antes da conversão.

Exemplo:

```java
if (textID.getText().isBlank()) {

    JOptionPane.showMessageDialog(
        null,
        "Busque um fornecedor antes de excluir."
    );

    return;
}
```

### 18.3. Escrever `JOptionPane.YES_OPTION` de Forma Incorreta

Tratar a resposta com números fixos, como:

```java
if (resposta == 0)
```

Não é uma boa prática.

Isso deixa o código menos legível e dependente de detalhes de implementação.

**Correto:**

```java
if (resposta == JOptionPane.YES_OPTION) {
    // Executa a exclusão
}
```

Utilize sempre a constante oficial do Swing.

### 18.4. Atenção à Confirmação de Sucesso

Na implementação apresentada, o método:

```java
public void excluir(int idFornecedor)
```

Possui retorno `void` e trata as exceções internamente.

Portanto, a View não consegue confirmar se o registro realmente foi excluído.

Se houver uma falha de conexão ou outro erro SQL, a tela poderá exibir a mensagem de sucesso mesmo sem a exclusão ter acontecido.

Uma melhoria é retornar `boolean` ou a quantidade de linhas afetadas pelo Controller.

Exemplo:

```java
public boolean excluir(int idFornecedor) {

    String sql = """
        DELETE FROM fornecedores
        WHERE idFornecedor = ?
        """;

    try (
        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql)
    ) {

        stmt.setInt(1, idFornecedor);

        int linhasAfetadas = stmt.executeUpdate();

        return linhasAfetadas > 0;

    } catch (Exception e) {

        System.err.println(
            "Erro ao excluir fornecedor: " + e.getMessage()
        );

        e.printStackTrace();

        return false;
    }
}
```

Assim:

- `true`: pelo menos uma linha foi removida.
- `false`: nenhuma linha foi removida ou ocorreu uma falha.

---

## 19. Conteúdo Complementar e Aprofundamento

### 19.1. Exclusão Física (Hard Delete) vs. Exclusão Lógica (Soft Delete)

Neste módulo, implementamos a **Exclusão Física (Hard Delete)**.

Isso significa que a linha é removida da tabela do banco de dados através do comando `DELETE`.

#### Exclusão Física (Hard Delete)

Exemplo:

```sql
DELETE FROM fornecedores
WHERE idFornecedor = ?;
```

O registro é efetivamente removido da tabela.

#### Exclusão Lógica (Soft Delete)

Em sistemas corporativos, é comum utilizar a exclusão lógica.

Nesse modelo, a tabela possui uma coluna indicadora chamada `ativo`, que pode ser do tipo `TINYINT` ou `BOOLEAN`.

Em vez de apagar o registro, a aplicação altera seu estado:

```sql
UPDATE fornecedores
SET ativo = false
WHERE idFornecedor = ?;
```

Dessa forma:

- O fornecedor deixa de aparecer nas consultas normais.
- O registro continua armazenado no banco.
- O histórico pode ser preservado.
- O registro poderá ser reativado futuramente, dependendo das regras do sistema.

A exclusão lógica é especialmente útil quando a aplicação precisa preservar históricos administrativos, financeiros ou fiscais.

---

## 20. Resumo Relâmpago — Parte 2

1. O ciclo CRUD foi concluído com a implementação do método de exclusão (Delete).
2. A exclusão utiliza uma caixa de confirmação através de `JOptionPane.showConfirmDialog()`.
3. A constante `JOptionPane.YES_OPTION` verifica se o usuário confirmou a operação.
4. O método `excluir(int idFornecedor)` no Controller recebe a chave primária do fornecedor.
5. O comando SQL `DELETE FROM fornecedores WHERE idFornecedor = ?` remove o registro identificado.
6. A omissão da cláusula `WHERE` em um comando `DELETE` pode apagar todos os registros da tabela.
7. O método `stmt.executeUpdate()` executa a instrução DELETE no servidor MySQL.
8. Após a exclusão, o método `limparCampos()` redefine a interface gráfica.
9. A conversão da chave primária textual da tela para inteiro é feita via `Integer.parseInt()`.
10. A consulta `SELECT * FROM fornecedores;` no Workbench permite verificar se o registro foi removido.

---

## 21. Guia Rápido de Memorização — Parte 2

### Exclusão SQL com `PreparedStatement`

```java
String sql = """
    DELETE FROM fornecedores
    WHERE idFornecedor = ?
    """;

PreparedStatement stmt = con.prepareStatement(sql);

stmt.setInt(1, idFornecedor);

stmt.executeUpdate();

stmt.close();
```

### Caixa de Confirmação em Java Swing

```java
int resposta = JOptionPane.showConfirmDialog(
    null,
    "Deseja excluir?",
    "Atenção",
    JOptionPane.YES_NO_OPTION
);

if (resposta == JOptionPane.YES_OPTION) {

    // Executa a exclusão
}
```

---

# 22. Conclusão Geral: CRUD Completo no Projeto BL-PDV

Com as operações de Create, Read, Update e Delete, o cadastro de fornecedores passou a possuir o ciclo completo de manipulação de dados.

### Visão geral das quatro operações

| Operação | Significado | Objetivo | Botão |
|---|---|---|---|
| **C — Create** | Criar | Inserir um novo fornecedor. | `btnAdicionar` |
| **R — Read** | Ler | Pesquisar um fornecedor cadastrado. | `btnBuscar` |
| **U — Update** | Atualizar | Modificar os dados de um fornecedor existente. | `btnEditar` |
| **D — Delete** | Excluir | Remover um fornecedor cadastrado. | `btnExcluir` |

### Fluxo completo do cadastro

1. O usuário abre o formulário `FrmFornecedor`.
2. Pode cadastrar um novo fornecedor utilizando o botão Adicionar.
3. Pode pesquisar um fornecedor existente pelo nome.
4. Após encontrar um registro, o sistema carrega os dados e o ID.
5. O usuário pode alterar as informações utilizando o botão Editar.
6. Também pode excluir o registro utilizando o botão Excluir, após confirmar a operação.
7. O botão Limpar permite apagar os campos e retornar ao modo de inserção.

### Arquitetura utilizada

| Camada | Classe | Responsabilidade |
|---|---|---|
| **View** | `FrmFornecedor.java` | Interface gráfica e interação com o usuário. |
| **Model** | `Fornecedor.java` | Representação e transporte dos dados. |
| **Controller** | `FornecedorController.java` | Regras de negócio e operações CRUD. |
| **Database** | `Database.java` | Comunicação com o banco de dados MySQL. |
| **Utils** | `Validador.java` | Validação e limitação dos campos de texto. |

### Resultado Final da Aula

- Formulário de fornecedores com cadastro, pesquisa, edição e exclusão.
- Pesquisa parcial por nome utilizando `LIKE`.
- Carregamento automático dos dados encontrados.
- Controle do estado dos botões conforme a operação.
- Edição individual por meio da chave primária.
- Exclusão protegida por confirmação visual.
- Limpeza automática dos campos.
- Integração completa entre Java Swing, JDBC e MySQL.

**Conclusão:** nesta sequência de aulas, aprendi a implementar o ciclo completo CRUD em Java Swing, utilizando a arquitetura MVC para separar a interface visual, a representação dos dados e as operações de banco. Também aprendi a pesquisar registros com `LIKE`, navegar pelos resultados com `ResultSet`, atualizar informações com `UPDATE` e excluir registros com segurança por meio de `DELETE`, `PreparedStatement` e confirmação visual com `JOptionPane`.

---

# BL-PDV — Cadastro de Produtos e Busca pelo Código de Barras

## 1. Visão Geral da Aula

Nesta etapa do projeto **BL-PDV**, começamos a implementar as funcionalidades de cadastro e consulta de produtos utilizando:

- **Java Swing:** construção da interface gráfica.
- **JDBC:** comunicação entre Java e MySQL.
- **MySQL:** armazenamento dos produtos e fornecedores.
- **CRUD:** operações de criação e consulta de registros.
- **JOptionPane:** exibição de mensagens e janelas de confirmação.
- **JTextField:** entrada e exibição de informações.
- **JComboBox:** seleção de fornecedores.
- **KeyEvent:** captura de teclas pressionadas, como Enter.

O formulário `frmProduto` passa a permitir duas operações principais:

1. **Cadastrar produtos:** validar os campos, converter os valores para os tipos corretos e salvar os dados no MySQL.
2. **Consultar produtos pelo código de barras:** digitar ou ler o código de barras e pressionar Enter para localizar um produto já cadastrado e preencher automaticamente os campos.

Essa etapa dá continuidade à implementação do CRUD na parte de produtos.

---

## 2. Adicionando os Componentes de Código de Barras no `frmProduto`

Primeiro, abra a classe `frmProduto` no Eclipse e entre na aba **Design** do WindowBuilder.

Adicione os seguintes componentes:

| Componente | Variable | Configuração |
|---|---|---|
| `JTextField` | `textBarcode` | Campo para digitar o código de barras. |
| `JLabel` | `lblLupa` | Ícone de busca. |
| `JLabel` | `lblBarcode` | Ícone de leitor de código de barras. |

### 2.1. Adicionando as imagens

Procure imagens adequadas para representar:

- Uma lupa de busca.
- Um leitor de código de barras, preferencialmente com tamanho de 64 × 64 pixels.

Salve as imagens na pasta `img` do projeto.

Exemplo de organização:

```text
blpvd
└── src
    └── img
        ├── buscar.jpg
        ├── scanner.jpg
        ├── produtos.jpg
        ├── produtos2.jpg
        └── addproduto.jpg
```

**Atenção:** os caminhos utilizados no código precisam corresponder exatamente aos nomes e à localização dos arquivos.

---

## 3. Implementando a Validação e o Cadastro de Produtos

Agora vamos programar o botão de adicionar produto.

No Eclipse:

1. Abra `frmProduto`.
2. Entre na aba Design.
3. Dê dois cliques no botão `btnAdicionarProduto`.
4. O Eclipse criará o evento `actionPerformed`.
5. Coloque as validações dentro desse evento.

### 3.1. Validando os campos obrigatórios

Antes de cadastrar um produto, precisamos verificar se todos os campos necessários foram preenchidos.

Código:

```java
// VALIDAÇÕES DOS CAMPOS OBRIGATÓRIOS

if(textBarcode.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o código de barras");
    textBarcode.requestFocus();

}else if(textDescricao.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o nome do produto");
    textDescricao.requestFocus();

}else if(textCategoria.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha a categoria");
    textCategoria.requestFocus();

}else if(textPrecoCusto.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o preço de custo");
    textPrecoCusto.requestFocus();

}else if(textPrecoVenda.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha a venda");
    textPrecoVenda.requestFocus();

}else if(textQuantidade.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha a quantidade");
    textQuantidade.requestFocus();

}else if(textEstoqueMinimo.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o estoque mínimo");
    textEstoqueMinimo.requestFocus();

}else if(textIDFornecedor.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o fornecedor");
    cboFornecedor.requestFocus();
}
```

### 3.2. Como funciona a validação?

A estrutura `if / else if` verifica as condições em sequência.

O programa faz o seguinte:

1. Verifica se o código de barras está vazio.
2. Se estiver preenchido, verifica a descrição.
3. Depois verifica a categoria.
4. Continua verificando os preços, a quantidade e o estoque mínimo.
5. Por último, verifica o fornecedor.

Quando encontra um campo vazio, apresenta uma mensagem e direciona o cursor para esse campo.

### 3.3. Entendendo `isBlank()`

O método `isBlank()` verifica se uma String:

- Está vazia.
- Contém somente espaços em branco.

Exemplo:

```java
String nome = "   ";

if(nome.isBlank()) {
    System.out.println("Campo vazio!");
}
```

Mesmo que existam espaços, o método considera o conteúdo em branco.

### 3.4. Entendendo `requestFocus()`

O método `requestFocus()` direciona o foco do teclado para um componente.

Exemplo:

```java
textDescricao.requestFocus();
```

Isso faz com que o cursor seja colocado no campo de descrição.

### 3.5. Por que utilizar `else if`?

Porque queremos identificar o primeiro campo inválido e interromper as verificações seguintes.

Assim, o usuário corrige um problema de cada vez.

---

## 4. Transferindo os Dados para o Objeto `Produto`

Depois que todas as validações forem aprovadas, os valores digitados serão transferidos para os atributos do objeto `produto`.

Código:

```java
produto.setCodigoBarras(textBarcode.getText());
produto.setDescricao(textDescricao.getText());
produto.setCategoria(textCategoria.getText());

// CONVERTER VÍRGULA PARA PONTO
produto.setPrecoCusto(
    Double.parseDouble(textPrecoCusto.getText().replace(",", "."))
);

produto.setPrecoVenda(
    Double.parseDouble(textPrecoVenda.getText().replace(",", "."))
);

produto.setQuatidade(Integer.parseInt(textQuantidade.getText()));
produto.setEstoqueMinimo(Integer.parseInt(textEstoqueMinimo.getText()));
produto.setIdFornecedor(Integer.parseInt(textIDFornecedor.getText()));
```

### 4.1. Entendendo as conversões

Os componentes `JTextField` armazenam os valores como texto (`String`).

Entretanto, os atributos numéricos da classe `Produto` precisam receber números.

Por isso, precisamos converter os valores antes de enviá-los ao objeto.

| Método | Conversão |
|---|---|
| `getText()` | Obtém o conteúdo do campo como String. |
| `Double.parseDouble()` | Converte String para double. |
| `Integer.parseInt()` | Converte String para int. |
| `replace(",", ".")` | Substitui vírgula por ponto. |

### 4.2. Por que substituir a vírgula por ponto?

No Brasil, normalmente utilizamos vírgula para representar casas decimais.

Exemplo:

```text
15,90
```

Porém, o método `Double.parseDouble()` espera o ponto como separador decimal:

```text
15.90
```

Por isso, utilizamos:

```java
textPrecoCusto.getText().replace(",", ".")
```

O método `replace()` substitui as ocorrências da vírgula por ponto antes da conversão.

Exemplo completo:

```java
String valor = "15,90";

double preco = Double.parseDouble(valor.replace(",", "."));

System.out.println(preco);
```

Resultado:

```text
15.9
```

O valor continua representando quinze reais e noventa centavos. A diferença está apenas na forma como o número é armazenado e exibido.

### 4.3. Atenção aos valores numéricos

A validação com `isBlank()` verifica se o campo está vazio, mas não verifica se o conteúdo é realmente um número.

Por exemplo:

```text
Preço de custo: abc
```

Esse valor não está em branco, mas causará um erro ao executar `Double.parseDouble()`.

Da mesma forma, `Integer.parseInt()` causará erro se a quantidade não for um número inteiro válido.

Por isso, em uma versão mais completa, também precisamos tratar entradas numéricas inválidas com `try/catch` ou validações específicas.

---

## 5. Chamando o Método `adicionar()`

Depois de transferir os dados para o objeto `produto`, chamamos o método `adicionar()` da classe `ProdutoController`.

Código:

```java
boolean sucesso = controllerProduto.adicionar(produto);

if(sucesso == true) {

    JOptionPane.showMessageDialog(
        null,
        "Produto adicionado com sucesso!"
    );

    limparCampos();

}else {

    JOptionPane.showMessageDialog(
        null,
        "Não foi possível adicionar o produto.\nCódigo de barras duplicado"
    );

    textBarcode.setText(null);
    textBarcode.requestFocus();
}
```

### 5.1. Entendendo o retorno `boolean`

O método `adicionar()` retorna um valor do tipo `boolean`.

Ele pode retornar apenas dois resultados:

| Retorno | Significado |
|---|---|
| `true` | Operação realizada com sucesso. |
| `false` | Ocorreu algum erro durante a operação. |

A variável `sucesso` recebe o resultado do método.

Se o cadastro funcionar:

- Aparece uma mensagem de sucesso.
- O formulário é limpo por meio de `limparCampos()`.

Se ocorrer algum erro:

- Aparece uma mensagem de erro.
- O campo de código de barras é limpo.
- O cursor volta para esse campo.

**Observação importante:** o retorno `false` não significa necessariamente que o código de barras está duplicado. Pode indicar outros problemas, como falha de conexão, erro SQL ou violação de uma chave estrangeira.

A mensagem exibida na interface é simplificada neste exercício.

---

## 6. Criando o Método `limparCampos()`

Para evitar repetir comandos de limpeza em vários eventos, criamos um método específico.

Código:

```java
void limparCampos() {

    textBarcode.setText(null);
    textDescricao.setText(null);
    textCategoria.setText(null);
    textPrecoCusto.setText(null);
    textPrecoVenda.setText(null);
    textQuantidade.setText(null);
    textEstoqueMinimo.setText(null);
    textIDFornecedor.setText(null);

    cboFornecedor.setSelectedItem("Selecione");

    textBarcode.requestFocus();

    btnAdicionarProduto.setEnabled(true);
}
```

### 6.1. Explicação dos comandos

| Comando | Finalidade |
|---|---|
| `setText(null)` | Limpa o conteúdo do campo. |
| `setSelectedItem("Selecione")` | Retorna o ComboBox para a opção padrão. |
| `requestFocus()` | Posiciona o cursor no código de barras. |
| `setEnabled(true)` | Habilita novamente o botão de adicionar. |

### 6.2. Por que habilitar o botão novamente?

Quando localizamos um produto existente, o botão de adicionar será desabilitado.

Isso evita que o usuário tente cadastrar novamente o mesmo produto pela tela.

Ao limpar o formulário, precisamos habilitar o botão novamente:

```java
btnAdicionarProduto.setEnabled(true);
```

**Boa prática:** centralizar operações repetidas em métodos facilita a manutenção do código e evita duplicações.

---

## 7. Código SQL — Criando a Tabela `produtos`

Agora vamos preparar o banco de dados.

Abra o MySQL Workbench e selecione o banco de dados `blpdv`.

Execute o seguinte comando:

```sql
CREATE TABLE produtos (
    idProduto INT AUTO_INCREMENT,
    codigoBarras VARCHAR(20) UNIQUE,
    descricao VARCHAR(100) NOT NULL,
    categoria VARCHAR(50) NOT NULL,
    precoCusto DECIMAL(10, 2) NOT NULL,
    precoVenda DECIMAL(10, 2) NOT NULL,
    quantidade INT NOT NULL DEFAULT 0,
    estoqueMinimo INT NOT NULL DEFAULT 0,
    idFornecedor INT NOT NULL,

    PRIMARY KEY (idProduto),

    CONSTRAINT fk_produtos_fornecedores
    FOREIGN KEY (idFornecedor)
    REFERENCES fornecedores(idFornecedor)

) DEFAULT CHARSET = utf8;
```

### 7.1. Entendendo a estrutura da tabela

| Campo | Tipo | Finalidade |
|---|---|---|
| `idProduto` | INT | Identificador do produto. |
| `codigoBarras` | VARCHAR(20) | Código de barras do produto. |
| `descricao` | VARCHAR(100) | Nome ou descrição. |
| `categoria` | VARCHAR(50) | Categoria do produto. |
| `precoCusto` | DECIMAL(10,2) | Valor pago na aquisição. |
| `precoVenda` | DECIMAL(10,2) | Valor de venda. |
| `quantidade` | INT | Quantidade disponível. |
| `estoqueMinimo` | INT | Limite mínimo de estoque. |
| `idFornecedor` | INT | Identificador do fornecedor. |

### 7.2. Restrições importantes

#### PRIMARY KEY

```sql
PRIMARY KEY (idProduto)
```

Define `idProduto` como chave primária.

Cada produto terá um identificador único.

#### AUTO_INCREMENT

```sql
idProduto INT AUTO_INCREMENT
```

Faz o MySQL gerar automaticamente o próximo identificador quando um produto for inserido.

#### UNIQUE

```sql
codigoBarras VARCHAR(20) UNIQUE
```

Impede que dois produtos tenham o mesmo código de barras.

#### NOT NULL

Determina que o campo não pode receber `NULL`, ou seja, precisa possuir um valor.

Exemplo:

```sql
descricao VARCHAR(100) NOT NULL
```

#### DEFAULT

```sql
quantidade INT NOT NULL DEFAULT 0
```

Define zero como valor padrão quando a inserção não informa uma quantidade.

#### FOREIGN KEY

```sql
CONSTRAINT fk_produtos_fornecedores
FOREIGN KEY(idFornecedor)
REFERENCES fornecedores(idFornecedor)
```

Cria um relacionamento entre as tabelas `produtos` e `fornecedores`.

Isso significa que cada produto precisa estar associado a um fornecedor que já exista na tabela `fornecedores`.

### 7.3. Entendendo o relacionamento entre as tabelas

A relação entre essas tabelas é de um para muitos (1:N).

- Um fornecedor pode fornecer vários produtos.
- Cada produto está associado a um fornecedor.
- O campo `idFornecedor` da tabela `produtos` é uma chave estrangeira.
- Essa chave estrangeira referencia a chave primária da tabela `fornecedores`.

Representação:

```text
FORNECEDORES
-------------------------
idFornecedor (PK)
nome
endereco
        |
        | 1
        |
        | N
        |
PRODUTOS
-------------------------
idProduto (PK)
codigoBarras
descricao
categoria
precoCusto
precoVenda
quantidade
estoqueMinimo
idFornecedor (FK)
```

**PK:** chave primária (*Primary Key*).

**FK:** chave estrangeira (*Foreign Key*).

---

## 8. Implementando o `ProdutoController` — CRUD Create

Agora vamos abrir a classe `ProdutoController`.

Ela será responsável por executar as operações relacionadas aos produtos no banco de dados.

Nesta etapa, implementaremos o método de inserção.

### 8.1. Imports necessários

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

import database.Database;
import model.Produto;
```

Essas classes permitem:

| Classe | Finalidade |
|---|---|
| `Connection` | Estabelecer e representar uma conexão com o banco. |
| `PreparedStatement` | Preparar e executar comandos SQL com parâmetros. |
| `Database` | Utilizar a classe responsável pela conexão. |
| `Produto` | Acessar os dados do produto. |

### 8.2. Método `adicionar()`

Código:

```java
// ADICIONAR PRODUTO - CRUD CREATE

public boolean adicionar(Produto produto) {

    try {

        String sql = """
            INSERT INTO produtos(
                codigoBarras,
                descricao,
                categoria,
                precoCusto,
                precoVenda,
                quantidade,
                estoqueMinimo,
                idFornecedor
            )
            VALUES(?,?,?,?,?,?,?,?)
        """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        // VERIFICAR SE O CÓDIGO DE BARRAS ESTÁ VAZIO
        if(produto.getCodigoBarras().isBlank()) {

            stmt.setNull(1, java.sql.Types.VARCHAR);

        } else {

            stmt.setString(1, produto.getCodigoBarras());

        }

        stmt.setString(2, produto.getDescricao());
        stmt.setString(3, produto.getCategoria());
        stmt.setDouble(4, produto.getPrecoCusto());
        stmt.setDouble(5, produto.getPrecoVenda());
        stmt.setInt(6, produto.getQuatidade());
        stmt.setInt(7, produto.getEstoqueMinimo());
        stmt.setInt(8, produto.getIdFornecedor());

        stmt.executeUpdate();

        stmt.close();
        con.close();

        return true;

    } catch (Exception e) {

        System.out.println("Erro ao adicionar o produto: " + e);

        return false;

    }
}
```

### 8.3. Entendendo o `PreparedStatement`

Observe o comando SQL:

```sql
INSERT INTO produtos(
    codigoBarras,
    descricao,
    categoria,
    precoCusto,
    precoVenda,
    quantidade,
    estoqueMinimo,
    idFornecedor
)
VALUES(?,?,?,?,?,?,?,?)
```

Os pontos de interrogação (`?`) representam parâmetros que serão preenchidos posteriormente.

Isso permite separar o comando SQL dos valores recebidos pelo programa.

Depois, utilizamos métodos como:

- `setString()`
- `setDouble()`
- `setInt()`

Esses métodos preenchem os parâmetros do comando SQL.

### 8.4. Ordem dos parâmetros

| Posição | Método | Dado |
|---|---|---|
| 1 | `setString()` | Código de barras. |
| 2 | `setString()` | Descrição. |
| 3 | `setString()` | Categoria. |
| 4 | `setDouble()` | Preço de custo. |
| 5 | `setDouble()` | Preço de venda. |
| 6 | `setInt()` | Quantidade. |
| 7 | `setInt()` | Estoque mínimo. |
| 8 | `setInt()` | ID do fornecedor. |

**Atenção:** a numeração dos parâmetros começa em 1, não em 0.

### 8.5. Verificando o código de barras

Trecho:

```java
if(produto.getCodigoBarras().isBlank()) {

    stmt.setNull(1, java.sql.Types.VARCHAR);

} else {

    stmt.setString(1, produto.getCodigoBarras());

}
```

Esse trecho verifica se o código de barras está vazio.

Se estiver vazio:

```java
stmt.setNull(1, java.sql.Types.VARCHAR);
```

O parâmetro recebe `NULL`.

Se estiver preenchido:

```java
stmt.setString(1, produto.getCodigoBarras());
```

O parâmetro recebe o código informado.

O método `setNull()` permite enviar um valor nulo ao banco de dados.

**Observação importante:** no formulário desenvolvido nesta aula, o código de barras é obrigatório. Portanto, essa verificação funciona como uma proteção adicional no Controller.

Além disso, o campo SQL permite `NULL` porque não possui a restrição `NOT NULL`.

No MySQL, uma coluna com restrição `UNIQUE` pode aceitar mais de um `NULL`, pois os valores nulos não são tratados como códigos de barras iguais.

### 8.6. Executando a inserção

```java
stmt.executeUpdate();
```

O método `executeUpdate()` executa comandos SQL que modificam os dados do banco, como:

| Comando SQL | Finalidade |
|---|---|
| `INSERT` | Inserir registros. |
| `UPDATE` | Atualizar registros. |
| `DELETE` | Excluir registros. |

Nesse caso, ele insere um novo produto.

Se a operação terminar sem lançar uma exceção, o método retorna `true`.

Se ocorrer algum erro, o `catch` captura a exceção e retorna `false`.

---

## 9. Testando o Cadastro de Produtos

Com a tabela criada e o método `adicionar()` implementado:

1. Execute o `main` do projeto.
2. Acesse a tela de produtos.
3. Preencha o código de barras.
4. Informe a descrição e a categoria.
5. Preencha os preços de custo e venda.
6. Informe a quantidade e o estoque mínimo.
7. Selecione um fornecedor.
8. Clique no botão de adicionar.

Se tudo estiver funcionando, o sistema deverá apresentar:

```text
Produto adicionado com sucesso!
```

Depois, os campos serão limpos automaticamente.

Também é possível conferir os registros diretamente no MySQL Workbench:

```sql
SELECT * FROM produtos;
```

---

## 10. Implementando a Busca pelo Código de Barras — CRUD Read

Agora vamos implementar uma funcionalidade de consulta.

A ideia é permitir que o usuário digite o código de barras no campo `textBarcode` e pressione Enter.

O sistema pesquisará o produto no banco de dados.

Existem duas possibilidades:

**Produto encontrado:**

- Os campos serão preenchidos automaticamente.
- O fornecedor correspondente será selecionado.
- O botão de adicionar será desabilitado.

**Produto não encontrado:**

- O sistema perguntará se o usuário deseja cadastrar o produto.
- Se escolher Sim, poderá continuar o cadastro.
- Se escolher Não, o formulário será limpo.

Essa operação corresponde ao CRUD Read (leitura e consulta).

### 10.1. Criando o evento `keyPressed`

No Eclipse:

1. Abra `frmProduto` na aba Design.
2. Clique com o botão direito no campo `textBarcode`.
3. Acesse `Add`.
4. Selecione `Key`.
5. Escolha `keyPressed`.

O Eclipse criará um evento executado quando uma tecla for pressionada enquanto o campo estiver selecionado.

Adicione as importações:

```java
import java.awt.event.KeyAdapter;
import java.awt.event.KeyEvent;
```

### 10.2. Verificando se a tecla pressionada foi Enter

Código:

```java
if(e.getKeyCode() == KeyEvent.VK_ENTER) {

    // Código da consulta

}
```

Entendendo:

- `getKeyCode()`: identifica qual tecla foi pressionada.
- `KeyEvent.VK_ENTER`: representa a tecla Enter.

Portanto, o bloco só será executado quando o usuário pressionar Enter.

### 10.3. Capturando o código de barras

```java
String barcode = textBarcode.getText();

Produto produtoEncontrado =
    controllerProduto.buscarCodigoBarras(barcode);
```

Primeiro, capturamos o conteúdo do campo `textBarcode`.

Depois, enviamos esse valor para o método `buscarCodigoBarras()` do Controller.

O resultado é armazenado em uma variável do tipo `Produto`.

Essa variável poderá conter:

- Um objeto `Produto`, se o registro for encontrado.
- `null`, se nenhum produto corresponder ao código informado.

**Boa prática:** utilizar o nome `produtoEncontrado` evita confusão com um possível atributo da classe chamado `produto`.

### 10.4. Preenchendo os campos automaticamente

Se o produto existir:

```java
if(produtoEncontrado != null) {

    textIDProduto.setText(
        String.valueOf(produtoEncontrado.getIdProduto())
    );

    textDescricao.setText(produtoEncontrado.getDescricao());

    textCategoria.setText(produtoEncontrado.getCategoria());

    textPrecoCusto.setText(
        String.valueOf(produtoEncontrado.getPrecoCusto())
    );

    textPrecoVenda.setText(
        String.valueOf(produtoEncontrado.getPrecoVenda())
    );

    textQuantidade.setText(
        String.valueOf(produtoEncontrado.getQuatidade())
    );

    textEstoqueMinimo.setText(
        String.valueOf(produtoEncontrado.getEstoqueMinimo())
    );

    textIDFornecedor.setText(
        String.valueOf(produtoEncontrado.getIdFornecedor())
    );

}
```

O método `setText()` preenche os campos de texto.

Já `String.valueOf()` converte valores numéricos para String, pois o `JTextField` trabalha com texto.

Exemplo:

```java
int id = 10;

textIDProduto.setText(String.valueOf(id));
```

O número `10` é convertido para `"10"` antes de ser colocado no campo.

---

## 11. Selecionando Automaticamente o Fornecedor

Além de preencher os campos, precisamos localizar o fornecedor correspondente no `JComboBox`.

Código:

```java
for(int i = 0; i < cboFornecedor.getItemCount(); i++) {

    String item = cboFornecedor.getItemAt(i);

    if(item.startsWith(produtoEncontrado.getIdFornecedor() + " - ")) {

        cboFornecedor.setSelectedIndex(i);

    }

}
```

### 11.1. Entendendo o funcionamento

#### `getItemCount()`

Retorna a quantidade de itens existentes no ComboBox.

```java
cboFornecedor.getItemCount()
```

#### `getItemAt(i)`

Obtém o item localizado na posição indicada.

```java
cboFornecedor.getItemAt(i)
```

#### `startsWith()`

Verifica se uma String começa com determinado texto.

Exemplo:

```java
String fornecedor = "2 - Fornecedor B";

if(fornecedor.startsWith("2 - ")) {
    System.out.println("Fornecedor encontrado!");
}
```

#### `setSelectedIndex(i)`

Seleciona o item que está na posição indicada.

```java
cboFornecedor.setSelectedIndex(i);
```

### 11.2. Exemplo de itens do ComboBox

Imagine que o ComboBox esteja preenchido assim:

```text
Selecione
1 - Fornecedor A
2 - Fornecedor B
3 - Fornecedor C
```

Se o produto estiver relacionado ao fornecedor de ID 2, o código procura um item que comece com:

```text
2 -
```

Quando encontra, seleciona automaticamente:

```text
2 - Fornecedor B
```

**Importante:** esse código depende do formato utilizado nos itens do ComboBox. O texto precisa começar com o ID do fornecedor seguido de `" - "`.

---

## 12. Desabilitando o Botão de Adicionar

Quando um produto já existe, o botão de adicionar é desabilitado.

Código:

```java
btnAdicionarProduto.setEnabled(false);
```

Isso evita que o usuário tente cadastrar novamente o mesmo produto pela tela.

Para voltar a habilitá-lo, utilizamos o método `limparCampos()`:

```java
btnAdicionarProduto.setEnabled(true);
```

Assim, quando o formulário for limpo, o botão poderá ser utilizado novamente.

---

## 13. Quando o Produto Não Existe

Se a consulta retornar `null`, significa que não foi encontrado nenhum produto com aquele código de barras.

Nesse caso, usamos `JOptionPane.showConfirmDialog()`.

Código:

```java
else {

    int resposta = JOptionPane.showConfirmDialog(
        null,
        "Produto não cadastrado.\nDeseja cadastrar este produto?",
        "Aviso!",
        JOptionPane.YES_NO_OPTION
    );

    if(resposta == JOptionPane.NO_OPTION) {

        limparCampos();

    } else {

        textDescricao.requestFocus();

    }

}
```

### 13.1. Entendendo o `showConfirmDialog()`

O método `showConfirmDialog()` apresenta uma janela de confirmação com as opções Sim e Não.

O resultado é armazenado na variável `resposta`.

| Constante | Significado |
|---|---|
| `JOptionPane.NO_OPTION` | O usuário escolheu Não. |
| `JOptionPane.YES_OPTION` | O usuário escolheu Sim. |

Se escolher Não:

```java
limparCampos();
```

O formulário será limpo.

Se escolher Sim:

```java
textDescricao.requestFocus();
```

O cursor será direcionado para o campo de descrição, permitindo continuar o cadastro.

---

## 14. Exemplo Completo do Fluxo de Busca no `frmProduto`

Juntando as partes anteriores, temos uma versão organizada do evento de busca.

O código abaixo representa a lógica do evento `keyPressed` do campo `textBarcode`.

```java
private void textBarcodeKeyPressed(KeyEvent e) {

    if(e.getKeyCode() == KeyEvent.VK_ENTER) {

        String barcode = textBarcode.getText();

        Produto produtoEncontrado =
            controllerProduto.buscarCodigoBarras(barcode);

        if(produtoEncontrado != null) {

            // PREENCHER OS CAMPOS
            textIDProduto.setText(
                String.valueOf(produtoEncontrado.getIdProduto())
            );

            textDescricao.setText(produtoEncontrado.getDescricao());

            textCategoria.setText(produtoEncontrado.getCategoria());

            textPrecoCusto.setText(
                String.valueOf(produtoEncontrado.getPrecoCusto())
            );

            textPrecoVenda.setText(
                String.valueOf(produtoEncontrado.getPrecoVenda())
            );

            textQuantidade.setText(
                String.valueOf(produtoEncontrado.getQuatidade())
            );

            textEstoqueMinimo.setText(
                String.valueOf(produtoEncontrado.getEstoqueMinimo())
            );

            textIDFornecedor.setText(
                String.valueOf(produtoEncontrado.getIdFornecedor())
            );

            // LOCALIZAR O FORNECEDOR NO COMBOBOX
            for(int i = 0; i < cboFornecedor.getItemCount(); i++) {

                String item = cboFornecedor.getItemAt(i);

                if(item.startsWith(
                    produtoEncontrado.getIdFornecedor() + " - "
                )) {

                    cboFornecedor.setSelectedIndex(i);

                    break;

                }

            }

            // DESABILITAR O BOTÃO DE ADICIONAR
            btnAdicionarProduto.setEnabled(false);

        } else {

            int resposta = JOptionPane.showConfirmDialog(
                null,
                "Produto não cadastrado.\nDeseja cadastrar este produto?",
                "Aviso!",
                JOptionPane.YES_NO_OPTION
            );

            if(resposta == JOptionPane.NO_OPTION) {

                limparCampos();

            } else {

                textDescricao.requestFocus();

            }

        }

    }

}
```

**Observação:** o nome `textBarcodeKeyPressed` é ilustrativo. Utilize o nome do método de evento gerado pelo Eclipse no seu projeto.

---

## 15. Implementando o Método `buscarCodigoBarras()` no `ProdutoController`

Agora precisamos criar o método que realmente consulta o banco de dados.

Abra a classe `ProdutoController`.

### 15.1. Adicionando o import

```java
import java.sql.ResultSet;
```

O `ResultSet` representa o conjunto de resultados retornado por uma consulta SQL.

Ele permite percorrer e recuperar os registros encontrados.

### 15.2. Criando o método de consulta

Código:

```java
public Produto buscarCodigoBarras(String codigoBarras) {

    try {

        String sql = """
            SELECT idProduto, descricao, categoria, precoCusto,
                   precoVenda, quantidade, estoqueMinimo, idFornecedor
            FROM produtos
            WHERE codigoBarras = ?
        """;

        Produto produto = null;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, codigoBarras);

        ResultSet rs = stmt.executeQuery();

        // SE EXISTIR UM PRODUTO CADASTRADO
        if(rs.next()) {

            produto = new Produto();

            produto.setIdProduto(rs.getInt("idProduto"));
            produto.setDescricao(rs.getString("descricao"));
            produto.setCategoria(rs.getString("categoria"));
            produto.setPrecoCusto(rs.getDouble("precoCusto"));
            produto.setPrecoVenda(rs.getDouble("precoVenda"));
            produto.setQuatidade(rs.getInt("quantidade"));
            produto.setEstoqueMinimo(rs.getInt("estoqueMinimo"));
            produto.setIdFornecedor(rs.getInt("idFornecedor"));

        }

        rs.close();
        stmt.close();
        con.close();

        return produto;

    } catch (Exception e) {

        System.out.println("Erro ao buscar o produto: " + e);

        return null;

    }
}
```

### 15.3. Entendendo a consulta SQL

Observe o comando:

```sql
SELECT idProduto, descricao, categoria, precoCusto,
       precoVenda, quantidade, estoqueMinimo, idFornecedor
FROM produtos
WHERE codigoBarras = ?
```

Esse comando solicita ao MySQL os dados de um produto específico.

A cláusula `WHERE` filtra os registros:

```sql
WHERE codigoBarras = ?
```

O ponto de interrogação será substituído pelo código de barras informado pelo usuário.

Depois, utilizamos:

```java
stmt.setString(1, codigoBarras);
```

Assim, o banco procura um registro cujo código de barras seja igual ao valor recebido.

### 15.4. Por que não utilizamos `SELECT *`?

Porque podemos selecionar somente as colunas necessárias para a operação.

Isso deixa a consulta mais explícita e facilita a manutenção.

### 15.5. Entendendo o `ResultSet`

```java
ResultSet rs = stmt.executeQuery();
```

O método `executeQuery()` executa uma consulta SQL e retorna um `ResultSet`.

Em seguida:

```java
if(rs.next()) {
```

O método `next()` avança para o próximo registro do resultado.

Ele pode retornar:

- `true`: existe um registro.
- `false`: não existe um registro.

Como o código de barras foi definido como `UNIQUE`, a consulta deverá encontrar no máximo um produto.

### 15.6. Criando e preenchendo o objeto

```java
produto = new Produto();
```

Se o registro existir, criamos um novo objeto da classe `Produto`.

Depois, recuperamos cada coluna do banco e transferimos seu valor para o atributo correspondente.

Exemplo:

```java
produto.setDescricao(rs.getString("descricao"));
```

Nesse caso:

1. `rs.getString("descricao")` recupera a descrição do banco.
2. `setDescricao()` armazena o valor no atributo do objeto.

O mesmo processo é utilizado para os demais campos.

### 15.7. Retornando o resultado

```java
return produto;
```

Ao final, o método retorna o objeto preenchido.

Se nenhum registro for encontrado, a variável continuará com o valor inicial:

```java
Produto produto = null;
```

Portanto, retornará `null`.

Essa é a informação que permite ao formulário identificar se o produto já está cadastrado.

---

## 16. Código Completo Atualizado do `ProdutoController`

Depois das implementações, a classe `ProdutoController` ficará assim:

**Arquivo: `ProdutoController.java`**

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import database.Database;
import model.Produto;

public class ProdutoController {

    Database database = new Database();

    // ===============================
    // ADICIONAR PRODUTO - CRUD CREATE
    // ===============================

    public boolean adicionar(Produto produto) {

        try {

            String sql = """
                INSERT INTO produtos(
                    codigoBarras, descricao, categoria,
                    precoCusto, precoVenda, quantidade,
                    estoqueMinimo, idFornecedor
                )
                VALUES(?,?,?,?,?,?,?,?)
            """;

            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            // VERIFICAR SE O CÓDIGO DE BARRAS ESTÁ VAZIO
            if(produto.getCodigoBarras().isBlank()) {

                stmt.setNull(1, java.sql.Types.VARCHAR);

            } else {

                stmt.setString(1, produto.getCodigoBarras());

            }

            stmt.setString(2, produto.getDescricao());
            stmt.setString(3, produto.getCategoria());
            stmt.setDouble(4, produto.getPrecoCusto());
            stmt.setDouble(5, produto.getPrecoVenda());
            stmt.setInt(6, produto.getQuatidade());
            stmt.setInt(7, produto.getEstoqueMinimo());
            stmt.setInt(8, produto.getIdFornecedor());

            stmt.executeUpdate();

            stmt.close();
            con.close();

            return true;

        } catch (Exception e) {

            System.out.println("Erro ao adicionar o produto: " + e);

            return false;

        }

    }

    // ==================================================
    // BUSCAR PRODUTO PELO CÓDIGO DE BARRAS - CRUD READ
    // ==================================================

    public Produto buscarCodigoBarras(String codigoBarras) {

        try {

            String sql = """
                SELECT idProduto, descricao, categoria, precoCusto,
                       precoVenda, quantidade, estoqueMinimo, idFornecedor
                FROM produtos
                WHERE codigoBarras = ?
            """;

            Produto produto = null;

            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, codigoBarras);

            ResultSet rs = stmt.executeQuery();

            // SE EXISTIR UM PRODUTO CADASTRADO
            if(rs.next()) {

                produto = new Produto();

                produto.setIdProduto(rs.getInt("idProduto"));
                produto.setDescricao(rs.getString("descricao"));
                produto.setCategoria(rs.getString("categoria"));
                produto.setPrecoCusto(rs.getDouble("precoCusto"));
                produto.setPrecoVenda(rs.getDouble("precoVenda"));
                produto.setQuatidade(rs.getInt("quantidade"));
                produto.setEstoqueMinimo(rs.getInt("estoqueMinimo"));
                produto.setIdFornecedor(rs.getInt("idFornecedor"));

            }

            rs.close();
            stmt.close();
            con.close();

            return produto;

        } catch (Exception e) {

            System.out.println("Erro ao buscar o produto: " + e);

            return null;

        }

    }

}
```

---

## 17. Entendendo o Fluxo Completo da Busca e do Cadastro

Veja como as classes trabalham juntas:

```text
USUÁRIO
   |
   | Digita o código de barras e pressiona Enter
   v
frmProduto
   |
   | Chama buscarCodigoBarras(barcode)
   v
ProdutoController
   |
   | Executa SELECT no MySQL
   v
BANCO DE DADOS
   |
   | Retorna o resultado da consulta
   v
ProdutoController
   |
   | Cria e retorna um objeto Produto
   v
frmProduto
   |
   +---- Produto encontrado
   |        |
   |        v
   |    Preenche os campos automaticamente
   |    Seleciona o fornecedor
   |    Desabilita o botão Adicionar
   |
   +---- Produto não encontrado
            |
            v
         Pergunta se deseja cadastrar
            |
            +---- Sim: direciona para a descrição
            |
            +---- Não: limpa o formulário
```

### 17.1. Separação de responsabilidades

Essa separação é importante para manter o projeto organizado.

| Parte | Classe | Responsabilidade |
|---|---|---|
| View | `frmProduto` | Apresenta a interface e recebe as ações do usuário. |
| Controller | `ProdutoController` | Executa as operações e consultas no banco. |
| Model | `Produto` | Representa os dados do produto. |
| Conexão | `Database` | Estabelece a conexão com o MySQL. |

---

## 18. Testando a Busca pelo Código de Barras

Agora execute o `main` do projeto.

### Teste 1 — Produto já cadastrado

1. Abra a tela de produtos.
2. Digite o código de barras completo de um produto já cadastrado.
3. Pressione Enter.
4. Observe se os campos são preenchidos automaticamente.
5. Confira se o fornecedor correspondente também é selecionado.

**Resultado esperado:**

- Os dados do produto aparecem nos campos.
- O fornecedor correspondente é selecionado.
- O botão Adicionar fica desabilitado.

### Teste 2 — Produto não cadastrado

1. Digite um código de barras que ainda não esteja cadastrado.
2. Pressione Enter.
3. Aguarde a janela de confirmação.

**Resultado esperado:**

O sistema deverá perguntar:

```text
Produto não cadastrado.
Deseja cadastrar este produto?
```

Se escolher Sim, o cursor vai para o campo de descrição.

Se escolher Não, o formulário é limpo.

### Teste 3 — Código de barras duplicado

1. Tente cadastrar um produto utilizando um código de barras que já existe.
2. Clique em Adicionar.

**Resultado esperado:**

O MySQL deverá impedir a inserção devido à restrição `UNIQUE`.

---

## 19. Problemas que Podem Aparecer

| Problema | Possível causa |
|---|---|
| Produto não encontrado | Código de barras digitado incorretamente. |
| Erro ao inserir | Código de barras duplicado ou outro erro SQL. |
| Erro de chave estrangeira | Fornecedor inexistente. |
| Campos não preenchidos | Falha na consulta ou nos nomes das colunas. |
| ComboBox não seleciona fornecedor | ID do fornecedor não corresponde aos itens carregados. |
| Erro de conexão | MySQL desligado ou configuração incorreta no `Database.java`. |
| Erro ao converter preço | Valor digitado não é um número válido. |
| Erro ao converter quantidade | Valor informado não é um número inteiro válido. |

---

## 20. Observações Técnicas e Melhorias Importantes

### 20.1. Corrigindo a comparação do ComboBox

No código da aula aparece:

```java
if(selecionado != null && !selecionado.equals("Selecionado")) {
```

Mas a opção padrão cadastrada no ComboBox é:

```java
cboFornecedor.addItem("Selecione");
```

Portanto, a comparação correta é:

```java
if(selecionado != null && !selecionado.equals("Selecione")) {
```

Caso contrário, o programa poderá tentar interpretar `"Selecione"` como se fosse um ID de fornecedor.

### 20.2. Corrigindo o nome do método no comentário

No código da aula, o método de busca foi identificado como:

```java
// BUSCAR PRODUTO PELO CÓDIGO DE BARRAS - CRUD CREATE
```

O correto é:

```java
// BUSCAR PRODUTO PELO CÓDIGO DE BARRAS - CRUD READ
```

Isso porque:

| Operação | Significado |
|---|---|
| CREATE | Criação de registros. |
| READ | Leitura e consulta de registros. |
| UPDATE | Atualização de registros. |
| DELETE | Exclusão de registros. |

A busca é uma operação READ, não CREATE.

### 20.3. Cuidado com o objeto `Produto` dentro do evento

Na classe `frmProduto`, já existe um atributo:

```java
Produto produto = new Produto();
```

Entretanto, dentro do evento `keyPressed`, a aula declara novamente:

```java
Produto produto = controllerProduto.buscarCodigoBarras(barcode);
```

Essa segunda declaração cria uma variável local com o mesmo nome, que oculta temporariamente o atributo da classe dentro daquele bloco.

O Java permite isso em determinados escopos, mas pode gerar confusão durante a manutenção.

Uma alternativa mais clara é utilizar outro nome:

```java
Produto produtoEncontrado =
    controllerProduto.buscarCodigoBarras(barcode);
```

Assim, fica mais fácil identificar que estamos trabalhando com o produto localizado na busca.

### 20.4. Melhorando o fechamento da conexão

Na aula, os recursos são fechados manualmente:

```java
rs.close();
stmt.close();
con.close();
```

Isso funciona quando o fluxo chega normalmente até esses comandos.

Porém, se ocorrer uma exceção antes, algum recurso poderá permanecer aberto.

#### Aprofundamento — try-with-resources

Em projetos Java, uma alternativa mais segura é utilizar `try-with-resources`, que fecha automaticamente os recursos:

```java
try (
    Connection con = database.conectar();
    PreparedStatement stmt = con.prepareStatement(sql)
) {

    // Operação com o banco de dados

}
```

Quando houver um `ResultSet`, ele também poderá ser incluído nos recursos gerenciados:

```java
try (
    Connection con = database.conectar();
    PreparedStatement stmt = con.prepareStatement(sql)
) {

    stmt.setString(1, codigoBarras);

    try (ResultSet rs = stmt.executeQuery()) {

        if(rs.next()) {

            // Recuperar os dados

        }

    }

}
```

Essa melhoria pode ser aplicada posteriormente ao Controller.

### 20.5. Atenção ao tratamento de erros

O método `adicionar()` retorna `false` para qualquer exceção.

Isso significa que o formulário não consegue distinguir se houve:

- Código de barras duplicado.
- Falha de conexão.
- Violação de chave estrangeira.
- Erro de sintaxe SQL.
- Outro problema no banco.

A mensagem de código de barras duplicado é uma simplificação da aula.

Em uma versão mais completa, podemos identificar especificamente a violação da restrição `UNIQUE` e apresentar mensagens diferentes para cada situação.

### 20.6. Atenção ao campo preço

O projeto utiliza `double` para representar os preços:

```java
produto.setPrecoCusto(
    Double.parseDouble(textPrecoCusto.getText().replace(",", "."))
);
```

Para aplicações comerciais e financeiras, a recomendação é utilizar `BigDecimal`, pois ele oferece maior precisão no tratamento de valores decimais.

O MySQL já utiliza:

```sql
DECIMAL(10, 2)
```

Esse tipo é apropriado para armazenar valores monetários.

A conversão para `BigDecimal` pode ser uma melhoria futura na classe `Produto` e no Controller.

### 20.7. Atenção ao nome `getQuatidade()`

Nos códigos desta aula aparece o método:

```java
produto.getQuatidade()
```

A palavra quantidade normalmente é escrita como `getQuantidade()`.

Entretanto, se a classe `Produto` foi criada com o nome `getQuatidade()`, todas as referências precisam utilizar esse mesmo nome até que ele seja corrigido na classe Model e nos demais arquivos.

O ideal é padronizar o nome para evitar erros de escrita.

---

## 21. Tabela: Principais Métodos Utilizados

| Método | Finalidade |
|---|---|
| `isBlank()` | Verifica se uma String está vazia ou contém apenas espaços. |
| `requestFocus()` | Direciona o foco para um componente. |
| `getText()` | Obtém o texto de um campo. |
| `setText()` | Define o conteúdo de um campo. |
| `setSelectedItem()` | Seleciona um item do ComboBox. |
| `setSelectedIndex()` | Seleciona um item pela posição. |
| `setEnabled()` | Habilita ou desabilita um componente. |
| `getKeyCode()` | Identifica a tecla pressionada. |
| `KeyEvent.VK_ENTER` | Representa a tecla Enter. |
| `String.valueOf()` | Converte um valor para String. |
| `startsWith()` | Verifica se uma String começa com determinado texto. |
| `getItemCount()` | Retorna a quantidade de itens do ComboBox. |
| `getItemAt()` | Recupera um item do ComboBox pela posição. |
| `showMessageDialog()` | Exibe uma mensagem. |
| `showConfirmDialog()` | Exibe uma janela de confirmação. |
| `executeUpdate()` | Executa comandos SQL de alteração de dados. |
| `executeQuery()` | Executa uma consulta SQL. |
| `rs.next()` | Avança para o próximo registro do resultado. |
| `setNull()` | Define um parâmetro SQL como NULL. |

---

## 22. Tabela: Diferenças entre CRUD Create e Read

| Operação | Nome | Objetivo | Método utilizado |
|---|---|---|---|
| CREATE | Criar | Cadastrar um novo produto. | `adicionar()` |
| READ | Ler | Consultar um produto pelo código de barras. | `buscarCodigoBarras()` |
| UPDATE | Atualizar | Modificar os dados de um produto existente. | Ainda não implementado nesta etapa. |
| DELETE | Excluir | Remover um produto do banco de dados. | Ainda não implementado nesta etapa. |

### 22.1. Exemplo dos comandos SQL

**CREATE:**

```sql
INSERT INTO produtos(descricao, categoria)
VALUES('Mouse', 'Periféricos');
```

**READ:**

```sql
SELECT * FROM produtos;
```

**UPDATE:**

```sql
UPDATE produtos
SET descricao = 'Mouse Gamer'
WHERE idProduto = 1;
```

**DELETE:**

```sql
DELETE FROM produtos
WHERE idProduto = 1;
```

---

## 23. Resumo do Que Foi Implementado Nesta Aula

| Funcionalidade | Classe ou local | Operação |
|---|---|---|
| Validação dos campos | `frmProduto` | Verificação de dados. |
| Conversão de valores | `frmProduto` | String para números. |
| Limpeza do formulário | `frmProduto` | Reutilização de método. |
| Cadastro de produtos | `ProdutoController` | CRUD Create. |
| Criação da tabela | MySQL Workbench | Estrutura do banco. |
| Relacionamento com fornecedor | MySQL Workbench | Chave estrangeira. |
| Evento da tecla Enter | `frmProduto` | Captura de teclado. |
| Busca por código de barras | `ProdutoController` | CRUD Read. |
| Preenchimento automático | `frmProduto` | Exibição dos dados. |
| Seleção do fornecedor | `JComboBox` | L

---

# BL-PDV — Cadastro de Clientes (Última Etapa do Projeto)

## 1. Objetivo da Etapa

Nesta última etapa do projeto **BL-PDV**, será desenvolvida a janela de cadastro de clientes, utilizando como referência a janela de fornecedores (`frmFornecedor`).

A ideia é reaproveitar a estrutura e a lógica já utilizadas no cadastro de fornecedores, adaptando os campos, comandos SQL e métodos para trabalhar com os dados dos clientes.

Com essa implementação, o sistema passa a ter mais uma funcionalidade de gerenciamento de cadastros.

### 1.1. Funcionalidades da janela de clientes

A janela permitirá:

- **Adicionar:** cadastrar um novo cliente no banco de dados.
- **Buscar:** localizar um cliente pelo nome.
- **Editar:** alterar os dados de um cliente já cadastrado.
- **Excluir:** remover um cliente do banco de dados.
- **Limpar campos:** apagar as informações preenchidas na tela.
- **Acessar site:** abrir o endereço informado no navegador.
- **Gerar relatório:** criar um arquivo PDF com os clientes cadastrados.

## 2. Arquivos Criados no Eclipse

Foram criados três arquivos principais:

| **Arquivo** | **Pacote** | **Responsabilidade** |
|---|---|---|
| `frmCliente.java` | `view` | Interface gráfica e interação com o usuário. |
| `Cliente.java` | `model` | Representação dos dados de um cliente. |
| `ClienteController.java` | `controller` | Operações com o banco de dados e geração do PDF. |

Também foi necessário adicionar o comando SQL para criar a tabela `clientes` no banco de dados.

---

# 3. Criando a Tabela `clientes` no MySQL Workbench

Antes de utilizar a janela no Eclipse, é necessário criar a tabela responsável por armazenar os dados dos clientes.

No MySQL Workbench, execute o seguinte comando:

```sql
CREATE TABLE clientes (
    idCliente INT AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    fone VARCHAR(20) NOT NULL,
    email VARCHAR(50),
    site VARCHAR(100),
    PRIMARY KEY (idCliente)
) DEFAULT CHARSET = utf8;
```

## 3.1. Entendendo a estrutura da tabela

| **Campo** | **Tipo** | **Função** |
|---|---|---|
| `idCliente` | `INT AUTO_INCREMENT` | Identificador único gerado automaticamente. |
| `nome` | `VARCHAR(50)` | Armazena o nome do cliente. |
| `fone` | `VARCHAR(20)` | Armazena o telefone. |
| `email` | `VARCHAR(50)` | Armazena o e-mail. |
| `site` | `VARCHAR(100)` | Armazena o endereço do site. |

### Explicação dos principais comandos

- `CREATE TABLE clientes`: cria uma tabela chamada `clientes`.
- `INT`: define um campo que armazena números inteiros.
- `AUTO_INCREMENT`: gera automaticamente um novo número para cada cliente cadastrado.
- `VARCHAR(n)`: define um campo de texto com limite de caracteres.
- `NOT NULL`: determina que o campo é obrigatório.
- `PRIMARY KEY`: define a chave primária, que identifica cada registro.
- `DEFAULT CHARSET = utf8`: define o conjunto de caracteres utilizado pela tabela.

**Observação importante:** os campos `email` e `site` não possuem `NOT NULL`. Portanto, podem ficar sem preenchimento no banco de dados. Já `nome` e `fone` são obrigatórios.

---

# 4. Classe `Main.java` — Acesso à Janela de Clientes

A classe `Main.java`, localizada no pacote `view`, representa a janela principal do BL-PDV.

Nela, foi adicionado um botão chamado `btnClientes`, responsável por abrir a janela de cadastro de clientes.

## 4.1. Código do botão Clientes

```java
JButton btnClientes = new JButton("Clientes");

btnClientes.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        frmCliente cliente = new frmCliente();
        cliente.setVisible(true);
    }
});

btnClientes.setHorizontalAlignment(SwingConstants.LEFT);
btnClientes.setToolTipText("Clientes");
btnClientes.setIconTextGap(12);
btnClientes.setIcon(new ImageIcon(Main.class.getResource("/img/cliente.jpg")));
btnClientes.setForeground(Color.BLACK);
btnClientes.setFont(new Font("Arial", Font.BOLD, 15));
btnClientes.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
btnClientes.setBorderPainted(false);
btnClientes.setBackground(new Color(123, 104, 238));
btnClientes.setBounds(10, 206, 176, 41);

panelLateral.add(btnClientes);
```

## 4.2. Entendendo o código

1. `new JButton("Clientes")`: cria o botão com o texto Clientes.
2. `addActionListener()`: registra um evento para detectar quando o usuário clicar no botão.
3. `actionPerformed()`: executa os comandos definidos para o clique.
4. `new frmCliente()`: cria uma instância da janela de clientes.
5. `setVisible(true)`: torna a janela visível.
6. `setIcon()`: adiciona o ícone localizado em `/img/cliente.jpg`.
7. `setCursor()`: altera o cursor para o formato de mão ao passar sobre o botão.
8. `setBounds()`: define a posição e as dimensões do botão.
9. `panelLateral.add()`: adiciona o botão ao painel lateral da janela principal.

**Resultado:** ao clicar em Clientes no menu lateral do BL-PDV, a janela de cadastro será aberta.

## 4.3. Outros recursos presentes na `Main.java`

Além do botão de clientes, a classe principal também possui:

- Verificação da conexão com o MySQL por meio de `db.testarConexao()`.
- Exibição do status da conexão com o banco de dados.
- Atualização da data do sistema pelo método `atualizarData()`.
- Atualização dos indicadores do Dashboard pelo método `atualizarDashboard()`.
- Botões para acessar fornecedores, produtos, informações sobre o sistema e sair.

O Dashboard utiliza os métodos da classe `ProdutoController` para apresentar a quantidade de produtos cadastrados, produtos com estoque baixo e produtos sem estoque.

---

# 5. Classe `Cliente.java` — Modelo de Dados

A classe `Cliente.java`, localizada no pacote `model`, representa os dados de um cliente.

Ela funciona como um modelo que organiza as informações que serão utilizadas pelo restante do sistema.

## 5.1. Código completo

**Arquivo: `Cliente.java`**

```java
package model;

public class Cliente {

    // MODELO DE DADOS DA TABELA CLIENTES

    private int idCliente;
    private String nome;
    private String fone;
    private String email;
    private String site;

    public int getIdCliente() {
        return idCliente;
    }

    public void setIdCliente(int idCliente) {
        this.idCliente = idCliente;
    }

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public String getFone() {
        return fone;
    }

    public void setFone(String fone) {
        this.fone = fone;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getSite() {
        return site;
    }

    public void setSite(String site) {
        this.site = site;
    }
}
```

## 5.2. Atributos da classe

Os atributos representam as informações armazenadas na tabela `clientes`.

- `idCliente`: identificador do cliente.
- `nome`: nome do cliente.
- `fone`: telefone do cliente.
- `email`: endereço de e-mail.
- `site`: endereço do site.

Todos os atributos são `private`, ou seja, não podem ser acessados diretamente de outras classes.

Para acessar ou modificar esses valores, são utilizados os métodos Getters e Setters.

## 5.3. Getters e Setters

**Getter:** método responsável por retornar o valor de um atributo.

Exemplo:

```java
public String getNome() {
    return nome;
}
```

Esse método devolve o nome armazenado no objeto.

**Setter:** método responsável por alterar o valor de um atributo.

Exemplo:

```java
public void setNome(String nome) {
    this.nome = nome;
}
```

O parâmetro `nome` recebe o valor informado, enquanto `this.nome` representa o atributo da própria classe.

Esse mecanismo faz parte do encapsulamento, um dos princípios da Programação Orientada a Objetos.

## 5.4. Exemplo de utilização

```java
Cliente cliente = new Cliente();

cliente.setNome("Bruss Loza");
cliente.setFone("11999999999");
cliente.setEmail("bruss@email.com");
cliente.setSite("https://www.bruss.com.br");

System.out.println(cliente.getNome());
```

Nesse exemplo, criamos um objeto `Cliente`, armazenamos algumas informações nele e depois recuperamos o nome utilizando `getNome()`.

---

# 6. Classe `frmCliente.java` — Interface Gráfica

A classe `frmCliente.java`, localizada no pacote `view`, é responsável pela janela de cadastro e gerenciamento de clientes.

Ela foi desenvolvida utilizando Java Swing, com a biblioteca FlatLaf para personalizar a aparência da interface.

## 6.1. Estrutura inicial

```java
package view;

import java.awt.Cursor;
import java.awt.Desktop;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.net.URI;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.ClienteController;
import model.Cliente;
import utils.Validador;
```

Os imports disponibilizam as classes e funcionalidades utilizadas na janela.

| **Importação** | **Finalidade** |
|---|---|
| `Cursor` | Altera o formato do cursor. |
| `Desktop` | Permite abrir páginas no navegador. |
| `Font` | Configura fontes dos componentes. |
| `Toolkit` | Acessa recursos do sistema operacional. |
| `ActionEvent` | Representa eventos de ação. |
| `ActionListener` | Detecta ações, como cliques. |
| `URI` | Representa endereços de recursos na internet. |
| `ImageIcon` | Carrega imagens e ícones. |
| `JButton` | Cria botões. |
| `JDialog` | Cria janelas de diálogo. |
| `JLabel` | Exibe textos e imagens. |
| `JOptionPane` | Exibe mensagens e confirmações. |
| `JTextField` | Cria campos de texto. |
| `FlatDarkLaf` | Aplica o tema escuro do FlatLaf. |
| `ClienteController` | Permite executar operações do cadastro. |
| `Cliente` | Permite armazenar os dados do cliente em um objeto. |
| `Validador` | Controla o preenchimento dos campos. |

## 6.2. Declaração da classe e dos componentes

```java
public class frmCliente extends JDialog {

    private static final long serialVersionUID = 1L;

    private JTextField textNomeCli;
    private JTextField textFoneCli;
    private JTextField textEmailCli;
    private JTextField textSiteCli;
    private JTextField textIDCli;

    private JLabel lblIDCli;
    private JLabel lblNomeCli;
    private JLabel lblFoneCli;
    private JLabel lblEmailCli;
    private JLabel lblSiteCli;

    private JButton btnAdicionarCli;
    private JButton btnLimparCli;
    private JButton btnBuscarCli;
    private JButton btnEditarCli;
    private JButton btnAcessar2;
    private JButton btnRelatorioCli;
    private JButton btnDeletarCli;

    private JLabel lblNewLabel;
}
```

A classe herda de `JDialog`, permitindo criar uma janela de diálogo.

Os componentes são declarados como atributos da classe para que possam ser utilizados em diferentes métodos e eventos.

**Campos de texto:**

- `textIDCli`: exibe o identificador do cliente.
- `textNomeCli`: recebe o nome.
- `textFoneCli`: recebe o telefone.
- `textEmailCli`: recebe o e-mail.
- `textSiteCli`: recebe o endereço do site.

**Botões:**

- `btnAdicionarCli`: cadastra um cliente.
- `btnLimparCli`: limpa os campos.
- `btnBuscarCli`: procura um cliente.
- `btnEditarCli`: altera os dados.
- `btnAcessar2`: abre o site informado.
- `btnRelatorioCli`: gera o relatório em PDF.
- `btnDeletarCli`: exclui um cliente.

`serialVersionUID` é um identificador utilizado pelo mecanismo de serialização do Java.

## 6.3. Método `main` da janela

```java
public static void main(String[] args) {

    FlatDarkLaf.setup();

    try {

        frmCliente dialog = new frmCliente();

        dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
        dialog.setVisible(true);

    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

Esse método permite executar a janela de clientes individualmente, sem precisar iniciar o sistema inteiro pela classe `Main`.

- `FlatDarkLaf.setup()`: aplica o tema escuro.
- `new frmCliente()`: cria a janela.
- `setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE)`: fecha e libera a janela quando ela é encerrada.
- `setVisible(true)`: exibe a janela.
- `try/catch`: permite capturar e apresentar erros ocorridos durante a inicialização.

## 6.4. Construtor da janela

```java
public frmCliente() {

    setModal(true);
    setResizable(false);
    setTitle("Clientes");

    setIconImage(Toolkit.getDefaultToolkit()
        .getImage(frmCliente.class.getResource("/img/cliente.jpg")));

    setBounds(100, 100, 680, 480);
    getContentPane().setLayout(null);

    setLocationRelativeTo(null);

    ClienteController controller = new ClienteController();
    Cliente cliente = new Cliente();
}
```

O construtor configura a janela e prepara os objetos necessários para o funcionamento do cadastro.

**Configurações:**

- `setModal(true)`: impede a interação com a janela principal enquanto a janela de clientes estiver aberta.
- `setResizable(false)`: impede que o usuário altere o tamanho da janela.
- `setTitle("Clientes")`: define o título.
- `setIconImage()`: configura o ícone da janela.
- `setBounds()`: define posição e tamanho.
- `setLayout(null)`: permite posicionar os componentes manualmente.
- `setLocationRelativeTo(null)`: centraliza a janela na tela.

**Criação dos objetos:**

```java
ClienteController controller = new ClienteController();
Cliente cliente = new Cliente();
```

O primeiro objeto permite acessar os métodos da classe `ClienteController`.

O segundo representa o cliente cujos dados serão preenchidos e enviados ao controller.

---

# 7. Campos de Identificação e Cadastro

A janela possui campos para identificar e preencher os dados do cliente.

## 7.1. Campo ID

```java
lblIDCli = new JLabel("ID");
lblIDCli.setFont(new Font("Arial", Font.BOLD, 14));
lblIDCli.setEnabled(false);

textIDCli = new JTextField();
textIDCli.setEnabled(false);
textIDCli.setColumns(10);
textIDCli.setBounds(37, 31, 96, 20);

getContentPane().add(textIDCli);
```

O ID é preenchido automaticamente quando um cliente é localizado.

Por isso, o campo é desabilitado para impedir que o usuário altere manualmente o identificador.

## 7.2. Campo Nome

```java
textNomeCli = new JTextField();
textNomeCli.setColumns(10);
textNomeCli.setBounds(56, 110, 281, 33);

getContentPane().add(textNomeCli);

textNomeCli.setDocument(new Validador(50, "texto"));
```

O campo recebe o nome do cliente.

O `Validador` limita o preenchimento a 50 caracteres e utiliza a configuração `"texto"` para aplicar a validação correspondente.

## 7.3. Campo Telefone

```java
textFoneCli = new JTextField();
textFoneCli.setColumns(10);
textFoneCli.setBounds(57, 154, 148, 26);

getContentPane().add(textFoneCli);

textFoneCli.setDocument(new Validador(20));
```

Recebe o telefone do cliente e limita a quantidade de caracteres a 20.

## 7.4. Campo E-mail

```java
textEmailCli = new JTextField();
textEmailCli.setColumns(10);
textEmailCli.setBounds(57, 191, 281, 26);

getContentPane().add(textEmailCli);

textEmailCli.setDocument(new Validador(50));
```

Recebe o endereço de e-mail, permitindo até 50 caracteres.

## 7.5. Campo Site

```java
textSiteCli = new JTextField();
textSiteCli.setColumns(10);
textSiteCli.setBounds(57, 236, 281, 27);

getContentPane().add(textSiteCli);
```

Recebe o endereço do site do cliente.

**Observação:** no código apresentado, esse campo não recebeu uma configuração de `Validador`. Portanto, diferentemente dos demais campos, não existe nele um limite adicional configurado pela classe `Validador`.

---

# 8. Botão Adicionar — Cadastro de Clientes

O botão Adicionar envia os dados preenchidos na interface para o banco de dados.

## 8.1. Código do evento

```java
btnAdicionarCli = new JButton("");

btnAdicionarCli.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        if (textNomeCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Preencha o nome do cliente."
            );

            textNomeCli.requestFocus();

        } else if (textFoneCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Preencha o telefone do cliente."
            );

        } else {

            // TRANSFERIR OS DADOS DA TELA PARA O OBJETO

            cliente.setNome(textNomeCli.getText());
            cliente.setFone(textFoneCli.getText());
            cliente.setEmail(textEmailCli.getText());
            cliente.setSite(textSiteCli.getText());

            // ENVIAR O OBJETO PARA O CONTROLLER

            controller.Adicionar(cliente);

            // MENSAGEM DE CONFIRMAÇÃO

            JOptionPane.showMessageDialog(
                null,
                "Cliente adicionado com sucesso."
            );

            limparCampos();
        }
    }
});
```

## 8.2. Entendendo a validação

Antes de cadastrar, o programa verifica se os campos obrigatórios foram preenchidos.

```java
textNomeCli.getText().isBlank()
```

Verifica se o campo de nome está vazio ou contém somente espaços em branco.

Caso esteja vazio, o sistema apresenta uma mensagem e utiliza:

```java
textNomeCli.requestFocus();
```

Esse comando posiciona o cursor no campo Nome.

A mesma lógica é utilizada para verificar o telefone.

## 8.3. Transferência dos dados para o objeto

```java
cliente.setNome(textNomeCli.getText());
cliente.setFone(textFoneCli.getText());
cliente.setEmail(textEmailCli.getText());
cliente.setSite(textSiteCli.getText());
```

Aqui acontece a transferência das informações da interface gráfica para o objeto `Cliente`.

Cada `getText()` recupera o conteúdo de um campo, enquanto cada `set...()` armazena esse conteúdo no atributo correspondente do objeto.

## 8.4. Envio para o controller

```java
controller.Adicionar(cliente);
```

O objeto preenchido é enviado ao método `Adicionar()` da classe `ClienteController`, que executa o comando SQL para inserir os dados na tabela.

Após isso, o programa apresenta a mensagem de confirmação e chama:

```java
limparCampos();
```

**Observação importante:** no código apresentado, `Adicionar()` não retorna um resultado que confirme se o cadastro foi realizado. Por isso, a mensagem de sucesso aparece mesmo que ocorra algum erro no banco de dados. Em uma versão mais robusta, o método deve retornar `boolean`, e a interface deve apresentar a mensagem de sucesso somente quando a operação realmente funcionar.

## 8.5. Configurações visuais do botão

```java
btnAdicionarCli.setCursor(
    Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
);

btnAdicionarCli.setToolTipText("Adicionar");

btnAdicionarCli.setIcon(
    new ImageIcon(frmCliente.class.getResource("/img/addcliente.jpg"))
);

btnAdicionarCli.setBounds(17, 342, 89, 73);

getContentPane().add(btnAdicionarCli);
```

O botão utiliza um ícone de adição, apresenta uma dica ao passar o mouse e altera o cursor para uma mão.

---

# 9. Botão Limpar — Limpeza dos Campos

O botão Limpar apaga as informações preenchidas na janela, permitindo iniciar um novo cadastro ou uma nova busca.

## 9.1. Código do evento

```java
btnLimparCli = new JButton("");

btnLimparCli.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        limparCampos();
    }
});

btnLimparCli.setToolTipText("Limpar campos");

btnLimparCli.setIcon(
    new ImageIcon(frmCliente.class.getResource("/img/limpar.jpg"))
);

btnLimparCli.setCursor(
    Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
);

btnLimparCli.setBounds(417, 346, 89, 73);

getContentPane().add(btnLimparCli);
```

Ao clicar, o botão chama o método `limparCampos()`.

## 9.2. Método `limparCampos()`

```java
void limparCampos() {

    textIDCli.setText(null);
    textNomeCli.setText(null);
    textFoneCli.setText(null);
    textEmailCli.setText(null);
    textSiteCli.setText(null);

    btnAdicionarCli.setEnabled(true);
}
```

O método limpa os campos utilizando `setText(null)`.

Depois, habilita novamente o botão Adicionar.

**Atenção:** na versão apresentada, o método não redefine o estado dos botões Editar e Excluir. Para que a tela volte completamente ao estado inicial, também é recomendável desabilitar esses dois botões ao limpar os campos.

---

# 10. Botão Buscar — Localização de Clientes

O botão Buscar permite procurar um cliente pelo nome informado.

## 10.1. Código do evento

```java
btnBuscarCli = new JButton("Buscar");

btnBuscarCli.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        if (textNomeCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Informe o nome do cliente"
            );

            textNomeCli.requestFocus();

        } else {

            String nome = textNomeCli.getText();

            Cliente cliente = controller.buscar(nome);

            if (cliente != null) {

                textIDCli.setText(
                    String.valueOf(cliente.getIdCliente())
                );

                textNomeCli.setText(cliente.getNome());
                textFoneCli.setText(cliente.getFone());
                textEmailCli.setText(cliente.getEmail());
                textSiteCli.setText(cliente.getSite());

                btnAdicionarCli.setEnabled(false);

            } else {

                JOptionPane.showMessageDialog(
                    null,
                    "Cliente não cadastrado"
                );

                limparCampos();
            }
        }
    }
});
```

## 10.2. Funcionamento da busca

Primeiramente, o programa verifica se o campo Nome foi preenchido.

Caso esteja vazio, apresenta uma mensagem solicitando que o usuário informe o nome.

Se houver um nome, ele é armazenado na variável:

```java
String nome = textNomeCli.getText();
```

Em seguida, o controller é chamado:

```java
Cliente cliente = controller.buscar(nome);
```

O método `buscar()` consulta o banco de dados e retorna um objeto `Cliente` quando encontra um registro.

## 10.3. Verificação do resultado

```java
if (cliente != null)
```

Verifica se a busca encontrou algum cliente.

Se o objeto não for `null`, significa que os dados foram encontrados e podem ser apresentados nos campos da interface.

## 10.4. Preenchimento automático

```java
textIDCli.setText(String.valueOf(cliente.getIdCliente()));
textNomeCli.setText(cliente.getNome());
textFoneCli.setText(cliente.getFone());
textEmailCli.setText(cliente.getEmail());
textSiteCli.setText(cliente.getSite());
```

Os métodos `get...()` recuperam as informações armazenadas no objeto.

O método `String.valueOf()` converte o ID, que é um número inteiro, para texto, permitindo preencher o `JTextField`.

Depois da busca:

```java
btnAdicionarCli.setEnabled(false);
```

O botão Adicionar é desabilitado para evitar que o usuário cadastre novamente o mesmo registro enquanto está trabalhando com um cliente localizado.

**Observação importante:** o código apresentado não habilita explicitamente os botões Editar e Excluir após uma busca. Caso eles estejam desabilitados inicialmente, será necessário habilitá-los quando um cliente for encontrado.

---

# 11. Botão Editar — Alteração dos Dados

O botão Editar permite modificar as informações de um cliente já cadastrado.

## 11.1. Código do evento

```java
btnEditarCli = new JButton("");

btnEditarCli.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        if (textNomeCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Preencha o nome do cliente"
            );

            textNomeCli.requestFocus();

        } else if (textFoneCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Preencha o telefone do cliente"
            );

            textFoneCli.requestFocus();

        } else if (textEmailCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Preencha o email do cliente"
            );

            textEmailCli.requestFocus();

        } else if (textSiteCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Preencha o site do cliente"
            );

            textSiteCli.requestFocus();

        } else {

            cliente.setIdCliente(
                Integer.parseInt(textIDCli.getText())
            );

            cliente.setNome(textNomeCli.getText());
            cliente.setFone(textFoneCli.getText());
            cliente.setEmail(textEmailCli.getText());
            cliente.setSite(textSiteCli.getText());

            controller.editarCliente(cliente);

            JOptionPane.showMessageDialog(
                null,
                "Dados do cliente alterado"
            );

            limparCampos();
        }
    }
});
```

## 11.2. Funcionamento

Antes de editar, o programa verifica os campos preenchidos.

Se algum deles estiver vazio, apresenta uma mensagem solicitando a correção.

Depois, recupera o ID do cliente:

```java
cliente.setIdCliente(
    Integer.parseInt(textIDCli.getText())
);
```

O método `getText()` retorna uma String, mas o atributo `idCliente` é do tipo `int`.

Por isso, é utilizado:

```java
Integer.parseInt()
```

Esse método converte um texto numérico em um número inteiro.

Em seguida, os dados atualizados são armazenados no objeto `Cliente` e enviados ao controller:

```java
controller.editarCliente(cliente);
```

O controller executa um comando `UPDATE` no banco de dados.

Ao terminar, a interface apresenta a mensagem e limpa os campos.

**Observação importante:** embora a tabela permita que `email` e `site` fiquem vazios, a validação apresentada no botão Editar exige o preenchimento dos dois campos. Se a intenção for manter esses campos opcionais também na interface, essas duas verificações devem ser retiradas.

---

# 12. Botão Acessar — Abrir o Site do Cliente

O botão Acessar permite abrir no navegador o endereço informado no campo Site.

## 12.1. Código do evento

```java
btnAcessar2 = new JButton("Acessar");

btnAcessar2.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        String site = textSiteCli.getText();

        link(site);
    }
});
```

Primeiro, o programa recupera o conteúdo do campo Site e armazena na variável `site`.

Depois, chama o método `link()`.

## 12.2. Método `link()`

```java
private void link(String url) {

    Desktop desktop = Desktop.getDesktop();

    try {

        URI uri = new URI(url);

        desktop.browse(uri);

    } catch (Exception e) {

        JOptionPane.showMessageDialog(
            null,
            "Digite um formato válido de site\nExemplo: https://www.bruss.com.br"
        );

        textSiteCli.requestFocus();
    }
}
```

### Entendendo os comandos

- `Desktop.getDesktop()`: acessa os recursos de integração com o ambiente gráfico do sistema operacional.
- `new URI(url)`: cria um objeto URI a partir do endereço informado.
- `desktop.browse(uri)`: solicita a abertura do endereço no navegador padrão.
- `catch`: captura possíveis erros durante a criação ou abertura do endereço.
- `requestFocus()`: retorna o cursor ao campo Site.

O endereço deve ser informado em um formato válido, preferencialmente incluindo o protocolo `https://`.

**Boa prática:** em aplicações mais robustas, é recomendável verificar se o recurso Desktop está disponível antes de utilizá-lo, por meio de `Desktop.isDesktopSupported()`.

---

# 13. Botão Gerar Relatório — PDF de Clientes

O botão Relatório permite gerar um documento PDF contendo os clientes cadastrados no banco de dados.

## 13.1. Código do evento

```java
btnRelatorioCli = new JButton("");

btnRelatorioCli.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        controller.gerarRelatorioFornecedores();

    }
});
```

O botão chama um método da classe `ClienteController`.

**Correção importante:** apesar de o código apresentado chamar `gerarRelatorioFornecedores()`, o relatório é de clientes. Para manter a organização e evitar confusão, o método deve ser renomeado para:

```java
controller.gerarRelatorioClientes();
```

A alteração deve ser feita tanto na classe `ClienteController` quanto na chamada realizada pela interface.

## 13.2. Configurações visuais

```java
btnRelatorioCli.setToolTipText("Gerar relatório");

btnRelatorioCli.setIcon(
    new ImageIcon(frmCliente.class.getResource("/img/pdf.jpg"))
);

btnRelatorioCli.setCursor(
    Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)
);

btnRelatorioCli.setBounds(316, 343, 89, 73);

getContentPane().add(btnRelatorioCli);
```

O botão utiliza o ícone de PDF e apresenta a dica Gerar relatório.

---

# 14. Botão Excluir — Remoção de Clientes

O botão Excluir permite remover um cliente já cadastrado.

## 14.1. Código do evento

```java
btnDeletarCli = new JButton("");

btnDeletarCli.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {

        if (textNomeCli.getText().isBlank()) {

            JOptionPane.showMessageDialog(
                null,
                "Digite o nome do cliente"
            );

            textNomeCli.requestFocus();

        } else {

            int idCliente = Integer.parseInt(textIDCli.getText());

            int resposta = JOptionPane.showConfirmDialog(
                null,
                "Deseja realmente excluir este cliente?",
                "Atenção!",
                JOptionPane.YES_NO_OPTION
            );

            if (resposta == JOptionPane.YES_OPTION) {

                controller.excluir(idCliente);

                limparCampos();

                JOptionPane.showMessageDialog(
                    null,
                    "Cliente excluído com sucesso."
                );
            }
        }
    }
});
```

## 14.2. Funcionamento da exclusão

Primeiro, o programa verifica se o campo Nome está preenchido.

Depois, recupera o identificador do cliente:

```java
int idCliente = Integer.parseInt(textIDCli.getText());
```

O ID será utilizado para identificar exatamente qual registro deve ser removido.

## 14.3. Confirmação antes de excluir

```java
int resposta = JOptionPane.showConfirmDialog(
    null,
    "Deseja realmente excluir este cliente?",
    "Atenção!",
    JOptionPane.YES_NO_OPTION
);
```

O `showConfirmDialog()` apresenta uma caixa de diálogo solicitando a confirmação do usuário.

O resultado é armazenado na variável `resposta`.

```java
if (resposta == JOptionPane.YES_OPTION)
```

A exclusão somente acontece quando o usuário seleciona Sim.

Caso confirme, o programa chama:

```java
controller.excluir(idCliente);
```

Depois, limpa os campos e apresenta a mensagem de confirmação.

**Observação importante:** a exclusão utiliza o ID, que é mais seguro do que utilizar o nome, pois podem existir clientes diferentes com nomes iguais. Também é importante verificar se o ID está preenchido antes de executar `Integer.parseInt()`.

---

# 15. Classe `ClienteController.java` — Operações com o Banco de Dados

A classe `ClienteController.java`, localizada no pacote `controller`, é responsável por realizar as operações de cadastro, consulta, edição, exclusão e geração do relatório.

Ela faz a comunicação entre a interface gráfica e o banco de dados MySQL.

## 15.1. Importações

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import java.awt.Desktop;
import java.io.File;
import java.io.FileOutputStream;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

import database.Database;
import model.Cliente;

import com.lowagie.text.Document;
import com.lowagie.text.Element;
import com.lowagie.text.Font;
import com.lowagie.text.PageSize;
import com.lowagie.text.Paragraph;
import com.lowagie.text.pdf.PdfPTable;
import com.lowagie.text.pdf.PdfWriter;
```

Essas importações permitem trabalhar com banco de dados, arquivos, datas e geração de documentos PDF.

| **Classe** | **Finalidade** |
|---|---|
| `Connection` | Representa a conexão com o banco. |
| `PreparedStatement` | Executa comandos SQL parametrizados. |
| `ResultSet` | Armazena os resultados de uma consulta. |
| `Desktop` | Permite abrir o PDF no sistema. |
| `File` | Representa um arquivo. |
| `FileOutputStream` | Permite gravar dados em um arquivo. |
| `LocalDateTime` | Obtém data e hora. |
| `DateTimeFormatter` | Formata datas e horários. |
| `Database` | Gerencia a conexão com o MySQL. |
| `Cliente` | Representa os dados do cliente. |
| `Document` | Cria o documento PDF. |
| `Element` | Define propriedades de alinhamento. |
| `Font` | Configura fontes do PDF. |
| `PageSize` | Define o tamanho da página. |
| `Paragraph` | Adiciona parágrafos ao documento. |
| `PdfPTable` | Cria tabelas no PDF. |
| `PdfWriter` | Escreve o conteúdo no arquivo PDF. |

## 15.2. Criação do objeto Database

```java
public class ClienteController {

    Database database = new Database();
}
```

O objeto `database` permite utilizar os métodos da classe `Database`, principalmente `conectar()`, responsável por estabelecer a conexão com o MySQL.

---

# 16. Método `Adicionar()` — INSERT

O método `Adicionar()` insere um novo cliente na tabela `clientes`.

## 16.1. Código

```java
public void Adicionar(Cliente cliente) {

    try {

        String sql = """
            INSERT INTO clientes (nome, fone, email, site)
            VALUES (?, ?, ?, ?)
        """;

        Connection con = database.conectar();

        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, cliente.getNome());
        stmt.setString(2, cliente.getFone());
        stmt.setString(3, cliente.getEmail());
        stmt.setString(4, cliente.getSite());

        stmt.executeUpdate();

        stmt.close();
        con.close();

    } catch (Exception e) {

        System.out.println(e);
    }
}
```

## 16.2. Entendendo o comando SQL

```sql
INSERT INTO clientes (nome, fone, email, site)
VALUES (?, ?, ?, ?)
```

O comando `INSERT INTO` insere um novo registro na tabela.

Os pontos de interrogação representam parâmetros que serão preenchidos pelo Java.

Não é necessário informar o campo `idCliente`, pois ele é gerado automaticamente pelo `AUTO_INCREMENT`.

## 16.3. PreparedStatement

```java
PreparedStatement stmt = con.prepareStatement(sql);
```

O `PreparedStatement` prepara o comando SQL para receber os valores.

Em seguida, os parâmetros são preenchidos:

```java
stmt.setString(1, cliente.getNome());
stmt.setString(2, cliente.getFone());
stmt.setString(3, cliente.getEmail());
stmt.setString(4, cliente.getSite());
```

Cada número representa a posição de um ponto de interrogação no comando SQL.

| **Posição** | **Informação** |
|---|---|
| 1 | Nome |
| 2 | Telefone |
| 3 | E-mail |
| 4 | Site |

## 16.4. Execução

```java
stmt.executeUpdate();
```

Executa o comando de inserção no banco de dados.

O método `executeUpdate()` é utilizado em operações que modificam os dados, como `INSERT`, `UPDATE` e `DELETE`.

Por fim, são encerrados o comando e a conexão:

```java
stmt.close();
con.close();
```

---

# 17. Método `buscar()` — SELECT

O método `buscar()` consulta a tabela `clientes` e procura registros pelo nome.

## 17.1. Código

```java
public Cliente buscar(String nome) {

    try {

        String sql = """
            SELECT idCliente, nome, fone, email, site
            FROM clientes
            WHERE nome LIKE ?
        """;

        Cliente cliente = null;

        Connection con = database.conectar();

        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, "%" + nome + "%");

        ResultSet rs = stmt.executeQuery();

        if (rs.next()) {

            cliente = new Cliente();

            cliente.setIdCliente(rs.getInt("idCliente"));
            cliente.setNome(rs.getString("nome"));
            cliente.setFone(rs.getString("fone"));
            cliente.setEmail(rs.getString("email"));
            cliente.setSite(rs.getString("site"));
        }

        rs.close();
        stmt.close();
        con.close();

        return cliente;

    } catch (Exception e) {

        System.out.println(e);

        return null;
    }
}
```

## 17.2. Entendendo o SELECT

```sql
SELECT idCliente, nome, fone, email, site
FROM clientes
WHERE nome LIKE ?
```

- `SELECT`: seleciona informações.
- `FROM clientes`: indica a tabela consultada.
- `WHERE`: estabelece uma condição para filtrar os resultados.
- `LIKE`: permite realizar buscas por correspondência de texto.

## 17.3. Utilização do LIKE

```java
stmt.setString(1, "%" + nome + "%");
```

O caractere `%` representa qualquer sequência de caracteres.

Isso permite procurar parte do nome, em vez de exigir que o texto seja exatamente igual ao conteúdo armazenado.

**Exemplo:**

Se existir o cliente `Bruss Loza`, uma busca por `Bruss` poderá encontrar esse registro.

## 17.4. ResultSet

```java
ResultSet rs = stmt.executeQuery();
```

O `ResultSet` recebe os resultados da consulta.

O método:

```java
rs.next()
```

Avança para o próximo registro encontrado e retorna `true` quando existe um resultado disponível.

Se encontrar um cliente, o programa cria um objeto:

```java
cliente = new Cliente();
```

Depois, utiliza os métodos `set...()` para preencher os atributos com os valores retornados pelo banco.

## 17.5. Retorno

```java
return cliente;
```

Se encontrar um cliente, retorna o objeto preenchido.

Se não encontrar nenhum registro, o objeto continuará com valor `null`.

**Observação importante:** como a busca utiliza `LIKE`, podem existir vários resultados para o mesmo trecho de nome. O código apresentado utiliza somente o primeiro resultado encontrado, pois não percorre todos os registros. Para uma pesquisa mais completa, seria necessário apresentar uma lista de resultados ou utilizar um identificador único.

---

# 18. Método `editarCliente()` — UPDATE

O método `editarCliente()` atualiza as informações de um cliente já cadastrado.

## 18.1. Código

```java
public void editarCliente(Cliente cliente) {

    try {

        String sql = """
            UPDATE clientes
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idCliente = ?
        """;

        Connection con = database.conectar();

        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, cliente.getNome());
        stmt.setString(2, cliente.getFone());
        stmt.setString(3, cliente.getEmail());
        stmt.setString(4, cliente.getSite());

        stmt.setInt(5, cliente.getIdCliente());

        stmt.executeUpdate();

        stmt.close();
        con.close();

    } catch (Exception e) {

        System.out.println(e);
    }
}
```

## 18.2. Entendendo o UPDATE

```sql
UPDATE clientes
SET nome = ?, fone = ?, email = ?, site = ?
WHERE idCliente = ?
```

O comando `UPDATE` modifica informações de registros existentes.

- `UPDATE clientes`: informa qual tabela será atualizada.
- `SET`: define os campos que receberão novos valores.
- `WHERE idCliente = ?`: determina qual cliente será alterado.

O `WHERE` é fundamental. Sem ele, o comando poderia modificar todos os registros da tabela.

## 18.3. Preenchimento dos parâmetros

Os quatro primeiros parâmetros representam os novos dados do cliente.

O quinto parâmetro representa o ID utilizado para localizar o registro correto.

```java
stmt.setInt(5, cliente.getIdCliente());
```

Como o ID é um número inteiro, utilizamos `setInt()`.

Depois, o comando é executado por:

```java
stmt.executeUpdate();
```

---

# 19. Método `gerarRelatorioClientes()` — Relatório em PDF

O relatório permite visualizar os clientes cadastrados em um documento PDF.

O projeto utiliza a biblioteca OpenPDF para criar o arquivo.

**Atenção:** o arquivo enviado termina neste ponto, durante a apresentação do método de geração do relatório. O código completo desse método e as demais partes da aula não estão presentes no conteúdo recebido.

---

# 20. Resumo das Funcionalidades do Cadastro de Clientes

| **Funcionalidade** | **Classe ou método** | **Responsabilidade** |
|---|---|---|
| Criar a tabela | MySQL Workbench | Armazenar os dados dos clientes. |
| Abrir a janela | `Main.java` | Acessar o cadastro de clientes. |
| Modelar os dados | `Cliente.java` | Representar os atributos do cliente. |
| Interface gráfica | `frmCliente.java` | Apresentar os campos e botões. |
| Adicionar | `Adicionar()` | Inserir um cliente no banco. |
| Buscar | `buscar()` | Localizar clientes pelo nome. |
| Editar | `editarCliente()` | Atualizar os dados do cliente. |
| Excluir | `excluir()` | Remover um cliente pelo ID. |
| Limpar | `limparCampos()` | Apagar os dados da interface. |
| Acessar site | `link()` | Abrir o endereço no navegador. |
| Gerar relatório | `gerarRelatorioClientes()` | Criar um PDF dos clientes cadastrados. |

---

# 21. Relação com o CRUD

O módulo de clientes utiliza as quatro operações fundamentais do CRUD:

| **Operação** | **Significado** | **Método** | **Função** |
|---|---|---|---|
| Create | Criar | `Adicionar()` | Cadastrar cliente. |
| Read | Ler | `buscar()` | Consultar cliente. |
| Update | Atualizar | `editarCliente()` | Modificar dados do cliente. |
| Delete | Excluir | `excluir()` | Remover cliente. |

O botão Limpar é uma funcionalidade de apoio à interface.

O botão Acessar permite abrir o site informado.

O botão Gerar Relatório acrescenta uma funcionalidade de consulta e apresentação dos dados em PDF.

---

# 22. Pontos Importantes para Revisar

## 22.1. Validação dos campos

Na tabela, `nome` e `fone` são obrigatórios, enquanto `email` e `site` são opcionais.

Entretanto, no evento de edição, os quatro campos são obrigatórios.

É importante manter a regra de validação consistente com a estrutura desejada para o cadastro.

## 22.2. Confirmação das operações

O método `Adicionar()` e o método `editarCliente()` são declarados como `void`.

Isso significa que não retornam diretamente à interface uma confirmação de sucesso ou falha.

Uma melhoria é fazer esses métodos retornarem `boolean`, permitindo exibir mensagens conforme o resultado real da operação.

## 22.3. Busca pelo nome

O método `buscar()` utiliza:

```sql
WHERE nome LIKE ?
```

E:

```java
stmt.setString(1, "%" + nome + "%");
```

Isso permite pesquisar parte do nome.

Entretanto, como existe apenas um `if (rs.next())`, somente o primeiro cliente encontrado será retornado.

## 22.4. Limpeza dos campos

O método `limparCampos()` apaga os dados, mas na versão apresentada só habilita o botão Adicionar.

Para retornar completamente ao estado inicial, também é recomendável desabilitar os botões Editar e Excluir.

## 22.5. Exclusão pelo ID

A exclusão utiliza `idCliente`, que identifica um registro específico.

Antes de converter o campo com `Integer.parseInt()`, é importante verificar se o ID está preenchido.

## 22.6. Abertura de sites

A classe `Desktop` permite solicitar ao sistema operacional a abertura de um endereço no navegador padrão.

O endereço deve ser informado em um formato válido, preferencialmente com `https://`.

## 22.7. Nome do método do relatório

O evento da interface apresenta:

```java
controller.gerarRelatorioFornecedores();
```

Mas a funcionalidade pertence ao cadastro de clientes.

O nome indicado para manter a organização é:

```java
controller.gerarRelatorioClientes();
```

---

# 23. Guia Rápido de Memorização

| **Comando ou método** | **Função** |
|---|---|
| `CREATE TABLE` | Cria uma tabela no banco de dados. |
| `AUTO_INCREMENT` | Gera identificadores automaticamente. |
| `PRIMARY KEY` | Identifica cada registro de forma única. |
| `NOT NULL` | Define um campo obrigatório. |
| `VARCHAR(n)` | Armazena textos com limite de caracteres. |
| `getNome()` | Recupera o nome do cliente. |
| `setNome()` | Altera o nome do cliente. |
| `getText()` | Obtém o texto de um campo. |
| `setText()` | Define o texto de um campo. |
| `isBlank()` | Verifica se uma String está vazia ou contém apenas espaços. |
| `requestFocus()` | Direciona o cursor para um componente. |
| `setEnabled()` | Habilita ou desabilita um componente. |
| `showMessageDialog()` | Exibe uma mensagem. |
| `showConfirmDialog()` | Solicita confirmação do usuário. |
| `Integer.parseInt()` | Converte String para inteiro. |
| `String.valueOf()` | Converte um valor para String. |
| `INSERT INTO` | Insere registros. |
| `SELECT` | Consulta informações. |
| `UPDATE` | Atualiza registros. |
| `DELETE` | Exclui registros. |
| `WHERE` | Filtra os registros que serão consultados ou modificados. |
| `LIKE` | Permite pesquisar padrões de texto. |
| `PreparedStatement` | Prepara comandos SQL com parâmetros. |
| `executeUpdate()` | Executa INSERT, UPDATE e DELETE. |
| `executeQuery()` | Executa consultas SELECT. |
| `ResultSet` | Armazena resultados de consultas. |
| `rs.next()` | Avança para o próximo registro. |
| `Desktop.getDesktop()` | Acessa recursos de integração com o sistema operacional. |
| `desktop.browse()` | Solicita a abertura de um endereço no navegador. |

---

# 24. Resumo Relâmpago

1. A tabela `clientes` armazena o ID, nome, telefone, e-mail e site.
2. O `idCliente` é gerado automaticamente por meio de `AUTO_INCREMENT`.
3. A classe `Cliente` representa os dados do cliente e utiliza atributos privados.
4. Getters recuperam os valores dos atributos, enquanto Setters permitem modificá-los.
5. A classe `frmCliente` apresenta a interface gráfica e recebe as ações do usuário.
6. A classe `ClienteController` realiza as operações no banco de dados.
7. O botão Clientes da `Main.java` abre a janela `frmCliente`.
8. O botão Adicionar utiliza `INSERT` para cadastrar um cliente.
9. O botão Buscar utiliza `SELECT` e `LIKE` para localizar clientes pelo nome.
10. O botão Editar utiliza `UPDATE` para alterar as informações.
11. O botão Excluir utiliza `DELETE` e o ID do cliente para remover o registro.
12. O botão Limpar executa `limparCampos()` para apagar as informações da tela.
13. O botão Acessar utiliza `Desktop` e `URI` para abrir o site no navegador.
14. O botão Gerar Relatório utiliza a biblioteca OpenPDF para criar um documento PDF.
15. O `PreparedStatement` permite executar comandos SQL com parâmetros.
16. O `ResultSet` permite recuperar os dados retornados pelo banco de dados.
17. A interface gráfica, o Model e o Controller possuem responsabilidades diferentes.

---

# 25. O Que Preciso Saber Desta Aula?

O mais importante é entender como as partes do sistema trabalham juntas:

- **Model (`Cliente`):** representa e organiza os dados do cliente.
- **View (`frmCliente`):** apresenta a interface e recebe as ações do usuário.
- **Controller (`ClienteController`):** executa as operações com o banco de dados.
- **Database:** realiza a conexão com o MySQL.
- **JDBC:** permite que o Java converse com o banco de dados.
- **PreparedStatement:** prepara comandos SQL e recebe os parâmetros.
- **ResultSet:** permite ler os resultados das consultas.
- **JOptionPane:** apresenta mensagens e solicita confirmações.
- **Getters e Setters:** permitem acessar e modificar os atributos do objeto.
- **OpenPDF:** permite gerar documentos PDF.

**Ideia principal da aula:** o projeto BL-PDV recebe o módulo de cadastro de clientes, reaproveitando a estrutura utilizada no cadastro de fornecedores. A janela permite adicionar, buscar, editar, excluir, limpar campos e acessar o site do cliente, além de possuir um botão destinado à geração de relatórios em PDF.