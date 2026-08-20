# Lógica de Programação e Fundamentos da Computação



## Ideia Principal

Programar é a arte de traduzir a resolução de problemas complexos do quotidiano em sequências de instruções lógicas, claras, finitas e ordenadas que um computador consiga executar. Para dominar a escrita de código em qualquer linguagem de alto nível, é indispensável compreender os fundamentos computacionais: como as máquinas evoluíram historicamente, como a arquitetura interna processa dados e de que forma a informação é representada digitalmente através do sistema binário e da lógica booleana.



---



## Conceitos



### 1. Lógica de Programação e Algoritmos

A lógica de programação orienta a estruturação do pensamento humano para a resolução de problemas estruturados. Antes da sintaxe de linguagens como Python, JavaScript ou C#, vem a arquitetura do pensamento.

* **Algoritmo:** Sequência passo a passo de instruções não ambíguas para cumprir uma tarefa (semelhante a uma receita de bolo, com ingredientes, modo de preparo e resultado esperado).

* **Estrutura Universal:** Todo o sistema de software baseia-se no fluxo: **Entrada** (dados recebidos via teclado, mouse, arquivos) $\rightarrow$ **Processamento** (cálculos, decisões lógicas, manipulações) $\rightarrow$ **Saída** (informações exibidas no ecrã, relatórios, sons).



### 2. Evolução Histórica da Computação

A computação moderna é o resultado de uma progressão linear de ferramentas de cálculo:

* **Ábaco:** Primeira ferramenta manual de representação posicional mecânica de valores.

* **Bastões de Napier:** Criados por John Napier, dividiam multiplicações e divisões complexas em subproblemas menores.

* **Lógica Booleana (1847):** George Boole estruturou a álgebra binária baseada em estados de **Verdadeiro (1 / Ligado / Presença de sinal)** ou **Falso (0 / Desligado / Ausência de sinal)**.

* **Máquina de Hollerith (1890):** Introduziu a automação de leitura de dados em larga escala usando cartões perfurados no censo dos EUA.

* **Konrad Zuse (1938) e ENIAC (1946):** Transição para os computadores eletrónicos digitais de uso geral, baseados em válvulas e processamento automático em alta velocidade.



### 3. Arquitetura de Von Neumann e Representação Binária

* **Arquitetura de Von Neumann:** Modelo que padronizou os computadores atuais, subdividido em: Memória (que armazena dados e as próprias instruções de execução), Unidade de Processamento (CPU), Unidade de Controle, Entrada e Saída.

* **Bit (Binary Digit):** A menor unidade de informação que um computador processa (0 ou 1).

* **Byte:** Um agrupamento fixo de 8 bits (ex: `01010101`), capaz de codificar caracteres e instruções básicas.

* **Bases Numéricas:** O ser humano opera na **Base Decimal** (10 símbolos: 0 a 9, baseados em potências de 10). O hardware computacional opera estritamente na **Base Binária** (2 símbolos: 0 e 1, baseados em potências de 2).



### 4. Paradigmas e Ecossistema de Software

* **Linguagens de Baixo Nível (Assembly):** Códigos mapeados diretamente para as instruções nativas do processador e registradores. Oferecem controle total do hardware, mas possuem alta complexidade de escrita humana.

* **Linguagens de Alto Nível (Python, Java, C#):** Sintaxes próximas da linguagem humana, abstratas e de fácil manutenção.

* **Compilador:** Traduz o código-fonte inteiro de uma só vez, gerando um arquivo binário executável independente.

* **Interpretador:** Traduz e executa o código-fonte linha por linha em tempo real de execução.

* **Sintaxe:** O conjunto rígido de regras gramaticais e ortográficas que governa a escrita correta de uma linguagem.



### 5. Variáveis, Constantes e Tipos de Dados

Uma variável é um endereço nomeado na memória RAM que reserva um espaço para armazenar um dado volátil que pode sofrer alterações. Constantes guardam valores imutáveis (ex: $\pi = 3.14159$).



| Tipo de Dado | Descrição | Exemplos Práticos |

| :--- | :--- | :--- |

| **Inteiro** | Números inteiros, sem frações, positivos ou negativos. | Idade, Quantidade de Itens, Contadores |

| **Real** | Números com precisão decimal/ponto flutuante. | Preços, Médias, Altura, Salários |

| **Caractere** | Um único símbolo alfanumérico ou caractere especial. | 'A', 'B', '7', '@' |

| **Texto (String)** | Cadeia de caracteres/frases completas. | "Daniel", "Lógica de Programação" |

| **Booleano (Lógico)** | Estados lógicos binários de tomada de decisão. | `verdadeiro`, `falso` |



* **Regras de Nomeação:** Identificadores de variáveis devem começar obrigatoriamente com letras, podem conter números e subtraços (`_`), mas nunca podem conter espaços vazios, caracteres especiais ou iniciar com dígitos numéricos.



### 6. Operadores e Precedência Matemática (PEMDAS)

* **Atribuição:** No VisualG, utiliza-se a seta `<-` para injetar o valor calculado à direita para a variável posicionada à esquerda.

* **Aritméticos:** Soma (`+`), Subtração (`-`), Multiplicação (`*`), Divisão (`/`) e Resto da Divisão Inteira (`%` ou `mod`). O operador de resto ajuda a determinar paridade (se `N % 2 = 0`, o número é par).

* **Incremento/Decremento:** Sintaxes de evolução de contadores (ex: `contador <- contador + 1`).

* **Comparação (Relacionais):** Maior (`>`), Menor (`<`), Igual (`=`), Diferente (`<>` no VisualG), Maior ou Igual (`>=`), Menor ou Igual (`<=`). Retornam sempre um resultado booleano.

* **Lógicos:** Conectivos que agrupam expressões relacionais. O operador **E** exige a validação verdadeira de todos os termos envolvidos. O operador **OU** exige que apenas um dos termos seja verdadeiro para validar toda a expressão.

* **Precedência (PEMDAS):** A execução obedece à ordem hierárquica: 1º Parênteses `()`, 2º Expoentes, 3º Multiplicação e Divisão, 4º Adição e Subtração.



### 7. Estruturas Condicionais (Tomada de Decisão)

* **Simples / Composta:** O comando `se...entao...senao...fimse` desvia o fluxo linear. Se o teste booleano for aceito, executa o primeiro bloco; caso contrário, executa obrigatoriamente a rota alternativa (`senao`).

* **Encadeada:** Estruturas aninhadas sequencialmente para avaliar múltiplas faixas de classificação. O sistema avalia de cima para baixo e interrompe a busca assim que encontra o primeiro gatilho verdadeiro.



---



## Exemplos



### Exemplo 1: Conversões de Bases Numéricas (Teoria Prática)



**Decimal para Binário (Número 20):**

Divide-se sucessivamente por 2, coletando os restos de baixo para cima:

* $20 \div 2 = 10 \rightarrow \text{Resto } 0$

* $10 \div 2 = 5 \rightarrow \text{Resto } 0$

* $5 \div 2 = 2 \rightarrow \text{Resto } 1$

* $2 \div 2 = 1 \rightarrow \text{Resto } 0$

* $1 \div 2 = 0 \rightarrow \text{Resto } 1$

* **Resultado:** $20_{10} = 10100_{2}$



**Binário para Decimal (Número $10110_2$):**

Aplica-se o somatório das potências de base 2 mapeadas nas posições ativas (1):

* Posições: $1 \cdot (2^4) + 0 \cdot (2^3) + 1 \cdot (2^2) + 1 \cdot (2^1) + 0 \cdot (2^0)$

* Cálculo: $16 + 0 + 4 + 2 + 0 = 22$

* **Resultado:** $10110_{2} = 22_{10}$



### Exemplo 2: Calculadora de Operações Básicas (Estrutura Sequencial)

```algoritmo

algoritmo "Calculadora"

var

   num1, num2, resSoma, resSub, resMult, resDiv: real

inicio

   escreval("Digite o primeiro número:")

   leia(num1)

   escreval("Digite o segundo número:")

   leia(num2)



   resSoma <- num1 + num2

   resSub  <- num1 - num2

   resMult <- num1 * num2

   resDiv  <- num1 / num2



   escreval("A soma dos dois valores é: ", resSoma)

   escreval("A subtração dos dois valores é: ", resSub)

   escreval("A multiplicação dos dois valores é: ", resMult)

   escreval("A divisão dos dois valores é: ", resDiv)

fimalgoritmo

```



### Exemplo 3: Tratamento de Percentagem (Desconto de 15%)

```algoritmo

algoritmo "DescontoCliente"

var

   valCompra, valFinal, desconto: real

   cliente: caractere

inicio

   escreval("Escreva o valor da compra:")

   leia(valCompra)

   escreval("Digite o nome do cliente:")

   leia(cliente)



   desconto <- valCompra * 15 / 100

   valFinal <- valCompra - desconto



   escreval("O cliente é: ", cliente)

   escreval("O valor da compra é: ", valCompra)

   escreval("O valor a ser descontado é: ", desconto)

   escreval("O valor final é: ", valFinal)

fimalgoritmo

```



### Exemplo 4: Consumo do Veículo com Otimização de Variáveis

```algoritmo

algoritmo "ConsumoDoVeiculo"

var

   valorCombustivel, litrosCombustivel, resultado: real

   kmPercorrido, consumo: real

inicio

   escreval("Digite o valor do combustível:")

   leia(valorCombustivel)

   escreval("Digite a quantidade de litros abastecida:")

   leia(litrosCombustivel)

   escreval("Informe quantos quilômetros foram percorridos:")

   leia(kmPercorrido)



   resultado <- valorCombustivel * litrosCombustivel

   consumo <- kmPercorrido / litrosCombustivel



   escreval("O valor a ser pago será de R$ ", resultado)

   escreval("O seu consumo será de: ", consumo, " Km/L")

fimalgoritmo

```



### Exemplo 5: Verificação de Manifesto de Carga (Operador Lógico E)

```algoritmo

algoritmo "Liberacao_de_Carga"

var

   documento: logico

   peso: real

inicio

   escreval("Possui manifesto de carga? (V/F):")

   leia(documento)

   escreval("Peso da carga (kg):")

   leia(peso)



   se (documento = verdadeiro) e (peso <= 15000) entao

      escreval("STATUS: LIBERADO")

   senao

      escreval("STATUS: RETIDO")

   fimse

fimalgoritmo

```



### Exemplo 6: Controle de Acesso Comercial (Operador Lógico OU)

```algoritmo

algoritmo "Controle_de_Acesso"

var

   cracha,访问ante: logico

inicio

   escreval("Tem crachá? (V/F):")

   leia(cracha)

   escreval("É visitante autorizado? (V/F):")

   leia(visitante)



   se (cracha = verdadeiro) ou (visitante = verdadeiro) entao

      escreval("ACESSO PERMITIDO")

   senao

      escreval("ACESSO NEGADO")

   fimse

fimalgoritmo

```



### Exemplo 7: Seleção Avançada (Uso Combinado de E e OU)

```algoritmo

algoritmo "Selecao"

var

   idade: inteiro

   formacao: caractere

   vip: logico

inicio

   escreval("Digite a idade:")

   leia(idade)

   escreval("Digite a formação (TI/OUTRA):")

   leia(formacao)

   escreval("É cliente VIP? (V/F):")

   leia(vip)



   se ((idade >= 30) e (formacao = "TI")) ou (vip = verdadeiro) entao

      escreval("APROVADO")

   senao

      escreval("NÃO APROVADO")

   fimse

fimalgoritmo

```



### Exemplo 8: Condicional Encadeada por Faixas Progressivas (Sistema de Frete)

```algoritmo

algoritmo "Frete"

var

   valorDaCompra, valorFinal: real

// Verificações encadeadas descendentes baseadas em faixas de valores

inicio

   escreval("Digite o valor da compra:")

   leia(valorDaCompra)



   se (valorDaCompra >= 300) entao

      escreval("Frete Grátis")

   senao

      se (valorDaCompra >= 200) entao

         valorFinal <- valorDaCompra + 15.50

         escreval("Frete: R$ 15,50. Total: R$ ", valorFinal)

      senao

         se (valorDaCompra >= 150) entao

            valorFinal <- valorDaCompra + 25.50

            escreval("Frete: R$ 25,50. Total: R$ ", valorFinal)

         senao

            valorFinal <- valorDaCompra + 37.50

            escreval("Frete: R$ 37,50. Total: R$ ", valorFinal)

         fimse

      fimse

   fimse

fimalgoritmo

```



### Exemplo 9: Aprovação por Média e Faltas (Múltiplas Conjunções Lógicas)

```algoritmo

algoritmo "Aprovacao"

var

   media: real

   falta: inteiro

inicio

   escreval("Digite a sua média final:")

   leia(media)

   escreval("Digite o número de faltas:")

   leia(falta)



   // Validação de intervalo numérico consistente combinada com limite de faltas

   se (media >= 5) e (media <= 10) e (falta <= 4) entao

      escreval("Aluno APROVADO")

   senao

      escreval("Aluno REPROVADO")

   fimse

fimalgoritmo

```



---



## Passo a Passo



### Como Construir, Validar e Testar um Algoritmo Estruturado

1. **Fase de Análise de Requisitos (Mapeamento):** Identifique o problema central. Separe claramente quais dados precisam ser fornecidos pelo usuário (Entrada) e quais variáveis serão criadas no bloco `var` para computar os resultados (Processamento).

2. **Definição de Tipagem Restritiva:** Atribua tipos de dados corretos às caixas de memória. Use `real` se houver divisão ou valores monetários envolvidos, e `inteiro` para contagens exatas ou idades.

3. **Escrita do Fluxo de Instruções Verbais:** Utilize comandos de ação claros. Todo comando de entrada deve ser precedido por uma orientação textual explicativa para o usuário (ex: `escreval("Digite...")` seguido de `leia(...)`).

4. **Acoplamento de Conectivos Lógicos e Parênteses:** Se houver necessidade de tomar decisões com múltiplos caminhos, aplique os operadores `e` ou `ou`. Sempre envolva os testes individuais relacionais entre parênteses próprios para evitar quebras de precedência do interpretador.

5. **Execução do Teste de Mesa Manual:** Antes de rodar o software, monte uma tabela manuscrita contendo as variáveis. Simule a execução linha por linha do algoritmo, inserindo valores fictícios e calculando os resultados parciais manualmente para caçar erros de lógica (bugs) precocemente.



---



## Conceito Fundamental

O computador opera internamente de maneira extremamente simples, processando apenas impulsos elétricos mapeados em estados binários de zero e um (lógica booleana). A programação atua como a camada intermediária abstrata que traduz problemas humanos e regras de negócios sofisticadas para essa infraestrutura elementar da máquina através de instruções sequenciais, operadores lógicos estruturados e limites rígidos de armazenamento de dados.



---



## Em Resumo

Esta unificação conceitual cobriu os alicerces fundamentais da computação e a aplicação prática da lógica em algoritmos. Compreendeu-se que o desenvolvimento de sistemas eficazes exige o domínio da arquitetura de dados (Entrada, Processamento, Saída) e o conhecimento da história e infraestrutura de hardware (de ferramentas de cálculo tradicionais como o ábaco ao modelo consolidado de Von Neumann). Aprendeu-se a estruturar variáveis respeitando tipagens rígidas (inteiro, real, caractere, texto, logico), a manipular operadores aritméticos sob as regras de precedência do PEMDAS e a gerenciar tomadas de decisões automáticas complexas através de estruturas condicionais encadeadas associadas aos conectivos lógicos de conjunção e disjunção (`E` e `OU`).



---



## Resumo Relâmpago

* **Programação Estruturada:** Consiste em ensinar o computador a solucionar desafios através de passos ordenados e finitos.

* **Modelo Von Neumann:** Determina que dados e comandos de controle compartilham a mesma memória do sistema.

* **Dados Binários:** O bit representa a menor fração de dados (0 ou 1) e o byte consolida blocos de 8 bits.

* **Conversões Numéricas:** A conversão decimal-binário utiliza divisões por 2; a inversa utiliza somatórios de potências de 2.

* **Variáveis:** Funcionam como caixas nomeadas na memória RAM com tipos definidos (`inteiro`, `real`, `caractere`, `texto`, `logico`).

---

# Dicionário de Comandos e Tipos Primitivos no VisualG

## Ideia Principal
A correta especificação dos tipos de dados e o domínio dos comandos nativos são os pilares para a construção de qualquer software estável. Compreender a diferença prática entre dados inteiros e reais, bem como catalogar as funções exatas de cada comando de controle, evita falhas de compilação e otimiza a alocação de memória no computador.

---

## Conceitos

### 1. Tipos de Dados Primitivos (Foco em Números)
No VisualG, as variáveis numéricas precisam de ser categorizadas rigorosamente antes de receberem valores.

* **`inteiro`:** Armazena números inteiros positivos ou negativos, sem qualquer componente fracionário ou decimal. É processado de forma exata pelo hardware.
  * *Casos de uso:* Contagem de ciclos, idade de uma pessoa, quantidade de itens no estoque, número de faltas.
* **`real`:** Armazena números de ponto flutuante, ou seja, valores que possuem ou podem possuir frações e casas decimais.
  * *Casos de uso:* Salários, médias escolares, peso, altura, cotações de moedas, resultados de divisões.



### 2. Catálogo de Comandos Essenciais e Suas Funções

| Comando | Função Principal | Sintaxe Comum |
| :--- | :--- | :--- |
| **`leia`** | Interrompe a execução para capturar um dado digitado pelo utilizador e guardá-lo numa variável. | `leia(nome_variavel)` |
| **`escreva`** | Exibe textos ou valores de variáveis no ecrã do console, mantendo o cursor na mesma linha. | `escreva("Texto", variavel)` |
| **`escreval`** | Exibe textos ou valores no ecrã e salta automaticamente para a linha seguinte (escreve + linha). | `escreval("Texto")` |
| **`se...entao`** | Avalia uma expressão lógica. Se for verdadeira, executa o bloco interno de instruções. | `se (condicao) entao` |
| **`senao`** | Define a rota alternativa obrigatória caso a condição do comando `se` seja falsa. | `senao` |
| **`fimse`** | Encerra obrigatoriamente o bloco de decisões iniciado pelo comando `se`. | `fimse` |
| **`escolha...caso`** | Estrutura de seleção múltipla que testa uma única variável contra vários valores fixos. | `escolha (variavel)` |
| **`fimescolha`** | Finaliza a estrutura de seleção múltipla. | `fimescolha` |
| **`enquanto...faca`**| Cria um laço de repetição baseado num pré-teste lógico. Roda enquanto a condição for verdadeira. | `enquanto (condicao) faca` |
| **`fimenquanto`** | Sinaliza o fim do bloco de repetição condicional do `enquanto`. | `fimenquanto` |

---

## Exemplos

### Exemplo 1: Diferença Prática entre `inteiro` e `real`
Este algoritmo demonstra como o tipo de dado altera o comportamento do cálculo. A divisão de um número inteiro pode gerar perda de dados se o destino não for real.

```algoritmo
algoritmo "Inteiro_vs_Real"
var
   idade, itens: inteiro
   salario, media: real
inicio
   // Atribuições do tipo inteiro (valores exatos)
   idade <- 26
   itens <- 5

   // Atribuições do tipo real (valores fracionados)
   salario <- 2500.50
   media <- 7.85

   // Demonstração de comportamento matemático
   // Se dividirmos 5 (itens) por 2, o resultado precisa de uma variável REAL
   media <- itens / 2

   escreval("Idade (Inteiro): ", idade)
   escreval("Salário (Real): R$ ", salario)
   escreval("Resultado da divisão de itens por 2 (Real): ", media)
fimalgoritmo
```

### Exemplo 2: Aplicação Prática do Catálogo de Comandos (Menu de Opções)
Uso dos comandos `escreval`, `leia`, `se`, `senao` e `fimse` operando em conjunto.

```algoritmo
algoritmo "MenuSistema"
var
   opcao: inteiro
   confirmacao: logico
inicio
   escreval("=== MENU PRINCIPAL ===")
   escreval("1 - Acessar Perfil")
   escreval("2 - Configurações")
   escreval("3 - Sair do Sistema")
   escreval("Digite a opção desejada:")
   leia(opcao)

   se (opcao = 1) entao
      escreval("Carregando perfil do usuário...")
   senao
      se (opcao = 2) entao
         escreval("Abrindo painel de configurações.")
      senao
         se (opcao = 3) entao
            escreval("Sessão encerrada.")
         senao
            escreval("ERRO: Opção inválida.")
         fimse
      fimse
     fimse
fimalgoritmo
```

---

## Passo a Passo

### Como Escolher entre Inteiro e Real ao Criar Variáveis
1. **Analise a Natureza do Dado:** Pergunte-se se o dado aceita divisões ou frações no mundo real.
   * *Exemplo:* Existe "meio aluno"? Não. Logo, a variável `quantidade_alunos` deve ser `inteiro`.
   * *Exemplo:* Existe "meio quilo"? Sim. Logo, a variável `peso_produto` deve ser `real`.
2. **Avalie as Operações Matemáticas:** Se o algoritmo realizar operações de divisão (`/`), o resultado final terá forte tendência a ser decimal. Declare a variável que receberá o resultado como `real` para evitar erros de incompatibilidade.
3. **Mapeie os Comandos de Entrada e Saída:** Para capturar o que o utilizador digita, use sempre o comando `leia`. Para exibir respostas organizadas com quebras de linha limpas, prefira o `escreval`.

---

## Conceito Fundamental
A tipagem de dados e a semântica dos comandos determinam a arquitetura de execução do programa. O computador aloca espaços físicos diferentes na memória RAM para um número `inteiro` e para um número `real`. Utilizar o comando adequado para manipular estas variáveis garante a eficiência do processamento e a ausência de comportamentos imprevistos no sistema.

---

## Em Resumo
Nesta expansão técnica, catalogamos os tipos primitivos numéricos e os comandos operacionais do VisualG. O tipo `inteiro` destina-se a contagens discretas e valores sem frações, enquanto o tipo `real` suporta a precisão de casas decimais em salários e médias. Complementarmente, a tabela de comandos serve como um guia de funções, mapeando a captura de dados com `leia`, a exibição formatada com `escreva`/`escreval` e o desvio de fluxo através das estruturas condicionais `se/entao/senao/fimse`.

---

## Resumo Relâmpago
* `inteiro` guarda apenas números sem frações (ex: idade, contadores).
* `real` suporta precisão decimal e frações (ex: preços, médias, pesos).
* O comando `leia` serve exclusivamente para capturar dados de entrada do utilizador.
* O comando `escreval` projeta dados no ecrã e avança o cursor para a linha de baixo.
* `se`, `senao` e `fimse` controlam as tomadas de decisão baseadas em testes lógicos.
* Divisões aritméticas exigem variáveis de destino do tipo `real`.
* Respeitar a sintaxe dos comandos evita travamentos do interpretador.

---

# Estruturas de Dados: Vetores e Matrizes

## Ideia Principal
As **Estruturas de Dados** são formas organizadas de armazenar e gerenciar informações na memória do computador. Em vez de declarar dezenas ou centenas de variáveis individuais (como `media1`, `media2`, `media3`), utiliza-se uma única variável indexada capaz de armazenar múltiplos valores do mesmo tipo.

---

## O que são Estruturas de Dados?

São recursos essenciais da programação que visam:
- Organizar grandes volumes de dados de forma lógica.
- Permitir acesso rápido a informações específicas via índice.
- Reduzir drasticamente a quantidade de variáveis declaradas.
- Otimizar a leitura, escrita e processamento por meio de laços de repetição.

As duas estruturas homogêneas fundamentais são:
1. **Vetores (*Arrays* Unidimensionais):** possuem apenas uma dimensão (uma linha com múltiplas posições).
2. **Matrizes (*Arrays* Bidimensionais):** possuem duas dimensões (organizadas em linhas e colunas).

---

## Vetores (Arrays Unidimensionais)

Um **vetor** é uma variável especial capaz de armazenar uma sequência de elementos do mesmo tipo de dado.



### Analogia das Gavetas
Pense em um armário de gavetas:
- O móvel completo chama-se **`ARMÁRIO`**.
- Cada gaveta individual é acessada por um número identificador (índice): `ARMÁRIO[0]`, `ARMÁRIO[1]`, `ARMÁRIO[2]`.

### Índices do Vetor
No VisualG e em linguagens profissionais (C, C++, Java, Python, C#, JavaScript), a contagem das posições (**índices**) inicia em **`0`**.
- Se um vetor tem 4 posições, seus índices serão `0`, `1`, `2` e `3`.
- O índice indica o **deslocamento** de memória a partir da posição inicial.

---

## Declaração e Acesso em VisualG

### Sintaxe de Declaração
```portugol
vet: vetor[0..2] de inteiro
```
- **`vet`:** Nome da variável.
- **`vetor[0..2]`:** Define os limites dos índices (3 posições: 0, 1 e 2).
- **`de inteiro`:** Tipo de dado armazenado em todas as posições.

---

## Manipulação de Vetores com Laços de Repetição

Acessar cada posição manualmente torna o código inviável para vetores grandes. Por isso, a estrutura **`PARA...FAÇA`** é a forma padrão para iterar e manipular vetores automaticamente.

### 1. Leitura e Exibição Sequencial
```portugol
algoritmo "Colaboradores"
var
   nome: vetor[0..4] de caractere
   i: inteiro

inicio
   // Leitura dos nomes
   para i de 0 ate 4 faca
      escreva("Digite o nome do colaborador: ")
      leia(nome[i])
   fimpara

   escreval("")

   // Exibição dos nomes
   para i de 0 ate 4 faca
      escreval("O nome dos nossos novos colaboradores é: ", nome[i])
   fimpara
fimalgoritmo
```

---

### 2. Uso de Acumuladores em Vetores (Média da Turma)
Um **acumulador** é uma variável utilizada para somar valores iterativamente ao longo das repetições (exemplo: `soma <- soma + md[i]`).

```portugol
algoritmo "MediaDaTurma"
var
   md: vetor[0..7] de real
   soma, media: real
   i: inteiro

inicio
   escreval("Digite a média da turma:")
   escreval("")

   soma <- 0
   para i de 0 ate 7 faca
      leia(md[i])
      soma <- soma + md[i] // Acumula a nota lida
   fimpara

   media <- soma / 8
   
   escreval("")
   escreval("A média da turma é de: ", media)
fimalgoritmo
```

---

### 3. Leitura, Processamento e Exibição Independente
É comum utilizar múltiplos laços `PARA` sobre o mesmo vetor: um para leitura/cálculo e outros para exibição dos dados.

```portugol
algoritmo "Soma"
var
   numero: vetor[0..4] de real
   i: inteiro
   soma: real

inicio
   soma <- 0
   para i de 0 ate 4 faca
      escreva("Digite o número ", i, ": ")
      leia(numero[i])
      soma <- soma + numero[i]
   fimpara

   escreval("")
   escreval("Números digitados:")
   para i de 0 ate 4 faca
      escreval(numero[i])
   fimpara

   escreval("")
   escreval("Soma dos números = ", soma)
fimalgoritmo
```

---

## Introdução às Matrizes (Arrays Bidimensionais)

Enquanto o vetor possui uma dimensão (linha contínua), a **matriz** trabalha em duas dimensões: **linhas** e **colunas**.



### Representação Visual (3x3)
```text
          Coluna 0   Coluna 1   Coluna 2
Linha 0    [ 0,0 ]    [ 0,1 ]    [ 0,2 ]
Linha 1    [ 1,0 ]    [ 1,1 ]    [ 1,2 ]
Linha 2    [ 2,0 ]    [ 2,1 ]    [ 2,2 ]
```

- **Acesso:** `matriz[linha][coluna]` (Exemplo: `matriz[2][1]` indica a linha 2, coluna 1).
- **Aplicações:** Tabelas, planilhas, mapas de jogos, matrizes matemáticas, processamento de imagens e telas.

---

## Comparativo: Vetor vs. Matriz

| Característica | Vetor | Matriz |
| :--- | :--- | :--- |
| **Dimensões** | 1 Dimensão (Unidimensional) | 2 Dimensões (Bidimensional) |
| **Estrutura** | Lista sequencial | Tabela (Linhas e Colunas) |
| **Acesso por Índice** | `vetor[i]` | `matriz[i][j]` |
| **Navegação Padrão** | 1 laço `PARA` | 2 laços `PARA` aninhados |

---

## Resumo Relâmpago

- **Estruturas de Dados:** Organizam múltiplos valores na memória sob um único nome.
- **Vetores:** Armazenam elementos em uma única dimensão indexada.
- **Indexação:** Começa em `0` (ex: de `0` até `N-1`).
- **Automação:** O laço `PARA...FAÇA` é a principal ferramenta para percorrer vetores.
- **Acumuladores:** Variáveis que somam ou acumulam valores a cada iteração (`soma <- soma + vet[i]`).
- **Matrizes:** Expandem os vetores para duas dimensões (linhas e colunas).

---

# Estruturas de Dados e Exercícios Práticos

## PARTE 1: Estruturas de Dados (Vetores e Matrizes)

### Ideia Principal
As **Estruturas de Dados** são formas organizadas de armazenar e gerenciar informações na memória do computador. Em vez de declarar diversas variáveis individuais (como `media1`, `media2`, `media3`), utiliza-se uma única variável indexada capaz de armazenar múltiplos valores do mesmo tipo.

### O que são Estruturas de Dados?
São recursos essenciais da programação que visam:
* **Organizar dados** de forma padronizada na memória.
* **Acessar informações rapidamente** através de índices.
* **Reduzir a quantidade de variáveis** no código.
* **Simplificar algoritmos** ao integrá-los com laços de repetição.

As duas estruturas homogêneas fundamentais são:
1. **Vetores (*Arrays* Unidimensionais):** possuem apenas uma dimensão (uma fileira de posições).
2. **Matrizes (*Arrays* Bidimensionais):** possuem duas dimensões (organizadas em linhas e colunas).

---

### Vetores (Arrays Unidimensionais)

Um **vetor** é uma variável especial capaz de armazenar uma sequência de elementos do mesmo tipo sob um único nome.



#### Analogia do Armário
* O armário inteiro possui um único nome: **`ARMÁRIO`**.
* Cada gaveta possui um número identificador chamado **índice**: `ARMÁRIO[0]`, `ARMÁRIO[1]`, `ARMÁRIO[2]`, `ARMÁRIO[3]`.
* Cada gaveta guarda uma informação individual.

#### Índices do Vetor
No VisualG e na maioria das linguagens de programação (C, C++, Java, Python, C#, JavaScript), a contagem das posições (**índices**) começa em **`0`**.
* Um vetor de 4 posições possui os índices: `0`, `1`, `2` e `3`.
* O índice representa o **deslocamento** de memória a partir da posição inicial.

#### Declaração em VisualG
```portugol
vet: vetor[0..2] de inteiro
```
* **`vet`:** Nome da variável.
* **`vetor[0..2]`:** Alcance dos índices (3 posições: `vet[0]`, `vet[1]`, `vet[2]`).
* **`de inteiro`:** Tipo de dado armazenado em todas as posições.

---

### Exemplos Práticos com Vetores

#### 1. Leitura e Exibição Sequencial com `PARA`
```portugol
algoritmo "Colaboradores"
var
   nome: vetor[0..4] de caractere
   i: inteiro

inicio
   // Cadastro dos colaboradores
   para i de 0 ate 4 faca
      escreva("Digite o nome do colaborador: ")
      leia(nome[i])
   fimpara

   escreval("")

   // Exibição dos nomes cadastrados
   para i de 0 ate 4 faca
      escreval("O nome dos nossos novos colaboradores é: ", nome[i])
   fimpara
fimalgoritmo
```

#### 2. Média da Turma e Uso de Acumuladores
Um **acumulador** é uma variável que soma valores iterativamente ao longo de um laço (`soma <- soma + md[i]`).

```portugol
algoritmo "Media da Turma"
var
   md: vetor[0..7] de real
   soma, media: real
   i: inteiro

inicio
   escreval("Digite a média da turma:")
   escreval("")

   soma <- 0
   para i de 0 ate 7 faca
      leia(md[i])
      soma <- soma + md[i] // Acumula a nota lida
   fimpara

   media <- soma / 8
   escreval("")
   escreval("A média da turma é de: ", media)
fimalgoritmo
```

#### 3. Soma de Elementos e Múltiplos Passos
```portugol
algoritmo "Soma"
var
   numero: vetor[0..4] de real
   i: inteiro
   soma: real

inicio
   soma <- 0
   // Primeiro laço: Leitura e cálculo da soma
   para i de 0 ate 4 faca
      escreva("Digite o número ", i, ": ")
      leia(numero[i])
      soma <- soma + numero[i]
   fimpara

   escreval("")
   escreval("Números digitados:")
   
   // Segundo laço: Exibição dos valores armazenados
   para i de 0 ate 4 faca
      escreval(numero[i])
   fimpara

   escreval("")
   escreval("Soma dos números = ", soma)
fimalgoritmo
```

---

### Introdução às Matrizes (Arrays Bidimensionais)

A **matriz** expande o conceito do vetor para **duas dimensões**: **linhas** e **colunas** (semelhante a uma planilha).



#### Representação Visual (Matriz 3x3)
```text
          Coluna 0   Coluna 1   Coluna 2
Linha 0    [ 0,0 ]    [ 0,1 ]    [ 0,2 ]
Linha 1    [ 1,0 ]    [ 1,1 ]    [ 1,2 ]
Linha 2    [ 2,0 ]    [ 2,1 ]    [ 2,2 ]
```

* **Acesso:** `matriz[linha][coluna]` (Exemplo: `matriz[2][1]` acessa a linha 2, coluna 1).
* **Aplicações:** Tabelas, mapas de jogos, calendários, planilhas e processamento de imagens.

---

### Tabela Comparativa: Vetor vs. Matriz

| Característica | Vetor | Matriz |
| :--- | :--- | :--- |
| **Dimensões** | 1 Dimensão (Unidimensional) | 2 Dimensões (Bidimensional) |
| **Estrutura** | Fila / Lista contínua | Tabela (Linhas x Colunas) |
| **Acesso por Índice** | `vetor[i]` | `matriz[linha][coluna]` |
| **Iteração Padrão** | 1 laço `PARA` | 2 laços `PARA` aninhados |

---

---

## PARTE 2: Exercícios Práticos Integrados

Esta seção consolida o uso de variáveis, operadores aritméticos, condicionais (`SE...SENÃO`), laços (`PARA`) e vetores.

---

### 1. Equação do 2º Grau (Fórmula de Bhaskara)

Dada a equação quadrática na forma geral:
$$ax^2 + bx + c = 0 \quad (a \neq 0)$$

O valor de Delta ($\Delta$) determina a existência de raízes reais:
$$\Delta = b^2 - 4ac$$

* **$\Delta < 0$:** Não existem raízes reais.
* **$\Delta = 0$:** Existe apenas uma raiz real ($x_1 = \frac{-b}{2a}$).
* **$\Delta > 0$:** Existem duas raízes reais distintas ($x_1 = \frac{-b + \sqrt{\Delta}}{2a}$ e $x_2 = \frac{-b - \sqrt{\Delta}}{2a}$).

```portugol
algoritmo "Equacao do 2 Grau"
var
   a, b, c, delta, x1, x2: real

inicio
   escreval("Algoritmo para Calcular a Equação do 2º Grau")
   escreval("ax² + bx + c = 0")
   escreval("")
   
   escreval("Digite o valor de a:")
   leia(a)
   escreval("Digite o valor de b:")
   leia(b)
   escreval("Digite o valor de c:")
   leia(c)

   // Validação do coeficiente 'a'
   se (a = 0) entao
      escreval("O valor de 'a' não pode ser zero.")
   senao
      delta <- (b * b) - (4 * a * c)

      se (delta < 0) entao
         escreval("Delta = ", delta:0:2)
         escreval("Não existem raízes reais.")
      senao
         se (delta = 0) entao
            x1 <- (-b) / (2 * a)
            escreval("Delta = 0")
            escreval("Raiz única: ", x1:0:2)
         senao
            x1 <- (-b + raizq(delta)) / (2 * a)
            x2 <- (-b - raizq(delta)) / (2 * a)
            escreval("Delta = ", delta:0:2)
            escreval("x1 = ", x1:0:2)
            escreval("x2 = ", x2:0:2)
         fimse
      fimse
   fimse
fimalgoritmo
```

---

### 2. Verificar Par ou Ímpar (Operador Módulo `%` / `mod`)

Um número inteiro é **par** se o resto da sua divisão por 2 for igual a zero ($numero \bmod 2 = 0$).

```portugol
algoritmo "Par ou Impar"
var
   numero: inteiro

inicio
   escreval("Digite um número:")
   leia(numero)

   se (numero % 2 = 0) entao
      escreval("O número ", numero, " é PAR")
   senao
      escreval("O número ", numero, " é ÍMPAR")
   fimse
fimalgoritmo
```

---

### 3. Encontrar Maior e Menor Valor de um Vetor

Técnica de busca de valores extremos em uma estrutura de dados:
1. Armazenam-se os dados no vetor.
2. Inicializam-se as variáveis `maior` e `menor` com o primeiro elemento (`valores[1]`).
3. Percorre-se o vetor comparando cada posição e atualizando os valores extremos e seus índices.

```portugol
algoritmo "Maior e Menor"
var
   valores: vetor[1..10] de inteiro
   i, maior, menor, posMaior, posMenor: inteiro

inicio
   // Leitura dos valores
   para i de 1 ate 10 faca
      escreval("Digite o ", i, "º número")
      leia(valores[i])
   fimpara

   // Inicialização com o primeiro elemento
   maior <- valores[1]
   menor <- valores[1]
   posMaior <- 1
   posMenor <- 1

   // Busca pelos extremos
   para i de 1 ate 10 faca
      se (valores[i] > maior) entao
         maior <- valores[i]
         posMaior <- i
      fimse

      se (valores[i] < menor) entao
         menor <- valores[i]
         posMenor <- i
      fimse
   fimpara

   // Exibição dos resultados
   escreval("Elementos do vetor:")
   para i de 1 ate 10 faca
      escreval(valores[i])
   fimpara

   escreval("")
   escreval("Maior valor: ", maior, " na posição ", posMaior)
   escreval("Menor valor: ", menor, " na posição ", posMenor)
fimalgoritmo
```

---

### 4. Cálculo do Fatorial ($n!$)

O fatorial de um número inteiro não negativo $n$ é o produto de todos os inteiros positivos menores ou iguais a $n$:
$$n! = n \times (n-1) \times (n-2) \times \dots \times 1$$

> **Notas Importantes:**
> * $0! = 1$ (definido matematicamente).
> * Não existe fatorial de números negativos no conjunto dos inteiros.
> * A variável acumuladora de multiplicação deve iniciar em **1** (elemento neutro).

```portugol
algoritmo "Fatorial"
var
   num, i, fatorial: inteiro

inicio
   escreval("Digite um número inteiro positivo:")
   leia(num)

   // Validação de entrada
   se (num < 0) entao
      escreval("Erro: não existe fatorial de número negativo.")
   senao
      fatorial <- 1 // Elemento neutro da multiplicação

      para i de 1 ate num faca
         fatorial <- fatorial * i
      fimpara

      escreval("O fatorial de ", num, " é: ", fatorial)
   fimse
fimalgoritmo
```

---

## Resumo Relâmpago

- **Vetores e Matrizes:** Agrupam múltiplos dados do mesmo tipo em uma única variável indexada.
- **Indexação Zero (`0`):** Padrão de contagem de posições na maioria das linguagens.
- **`PARA...FAÇA`:** Estrutura ideal para iterar sobre vetores e matrizes.
- **Operador Módulo (`%` ou `mod`):** Retorna o resto da divisão inteira; essencial para checar paridade (`% 2 = 0`).
- **Validação de Dados:** Importante para evitar erros de execução (ex: $a = 0$ na equação do 2º grau ou $num < 0$ no fatorial).
- **Busca de Extremos:** Inicializar variáveis `maior`/`menor` com o primeiro elemento do vetor evita falhas de comparação.

---

# Matrizes em Lógica de Programação

## Ideia Principal
Uma matriz é uma estrutura de dados bidimensional (2D) organizada em linhas e colunas. Enquanto vetores possuem apenas 1 dimensão e utilizam 1 índice (`vetor[posicao]`), matrizes exigem 2 índices para localização: `matriz[linha, coluna]`.

---

## 1. Conceito e Declaração no VisualG

* **O que é:** Estrutura capaz de armazenar múltiplos valores tabulados.
* **Declaração:** `nome: vetor[1..3, 1..3] de tipo`
* **Capacidade:** O tamanho é o produto de linhas por colunas. Um intervalo `1..3, 1..3` representa 3 linhas por 3 colunas, totalizando $3 \times 3 = 9$ posições.
* **Acesso aos Dados:** Exige especificar `matriz[i, j]`, onde `i` é a linha e `j` é a coluna.

---

## 2. Percorrendo uma Matriz (Laços Aninhados)

A varredura completa da matriz é feita com dois laços de repetição `para` encadeados.

* **Laço Externo (`i`):** Gerencia as linhas.
* **Laço Interno (`j`):** Gerencia as colunas de cada linha.

```pascal
para i de 1 ate 3 faca
    para j de 1 ate 3 faca
        // Operação no elemento [i, j]
    fimpara
fimpara
```

---

## 3. Algoritmos Práticos

### Preenchimento e Exibição
```pascal
algoritmo "Matriz"
var
   nome: vetor[1..3, 1..3] de caractere
   i, j: inteiro
inicio
   // Entrada de Dados
   para i de 1 ate 3 faca
       para j de 1 ate 3 faca
           escreval("Digite o dado para [", i, ",", j, "]: ")
           leia(nome[i,j])
       fimpara
   fimpara

   // Exibição Formatada
   para i de 1 ate 3 faca
       para j de 1 ate 3 faca
           escreva(nome[i,j], " ")
       fimpara
       escreval() // Quebra de linha ao fim de cada linha da matriz
   fimpara
fimalgoritmo
```

### Soma de Elementos (Acumulador)
```pascal
algoritmo "SomaMatriz"
var
   valor: vetor[1..3, 1..3] de inteiro
   i, j, soma: inteiro
inicio
   soma <- 0
   para i de 1 ate 3 faca
       para j de 1 ate 3 faca
           escreval("Digite o valor [", i, ",", j, "]: ")
           leia(valor[i,j])
           soma <- soma + valor[i,j]
       fimpara
   fimpara
   escreval("Soma dos valores = ", soma)
fimalgoritmo
```

### Processamento (Multiplicação por 2)
```pascal
algoritmo "MultiplicaMatriz"
var
   valor: vetor[1..3, 1..3] de inteiro
   i, j: inteiro
inicio
   // Leitura
   para i de 1 ate 3 faca
       para j de 1 ate 3 faca
           leia(valor[i,j])
       fimpara
   fimpara

   // Processamento
   para i de 1 ate 3 faca
       para j de 1 ate 3 faca
           valor[i,j] <- valor[i,j] * 2
       fimpara
   fimpara
fimalgoritmo
```

---

## 4. Comparativo: Vetor vs. Matriz

| Estrutura | Dimensões | Formato de Acesso | Casos de Uso Recomendados |
| :--- | :--- | :--- | :--- |
| **Variável Simples** | 0D | `variavel` | Valor único (ex: idade, peso). |
| **Vetor** | 1D | `vetor[i]` | Listas sequenciais (ex: lista de nomes, preços). |
| **Matriz** | 2D | `matriz[i,j]` | Tabelas, tabuleiros de jogos, planilhas e mapas de células. |

---

## Resumo Relâmpago

- **Estrutura 2D:** Dados organizados estritamente em linhas e colunas.
- **Índice Duplo:** Acesso feito sempre por `matriz[linha, coluna]`.
- **Navegação Aninhada:** O laço externo percorre linhas e o laço interno percorre colunas.
- **Escolha Estrutural:** Vetores tratam sequências simples (1D); matrizes tratam dados tabulares (2D).