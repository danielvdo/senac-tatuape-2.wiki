# Lógica de Programação e Fundamentos da Computação

---

## Ideia Principal
Antes de escrever código, é essencial entender como o computador interpreta instruções e transforma dados em resultados.

Programar é criar passos organizados e claros para resolver problemas.

---

## O que é Lógica de Programação?

É a forma de organizar o pensamento para resolver problemas usando uma sequência lógica de instruções.

Perguntas base:

- Qual problema precisa ser resolvido?
- Quais dados eu recebo?
- O que preciso fazer com esses dados?
- Qual resultado deve ser mostrado?
- Qual sequência de passos resolve isso?

---

## Exemplo simples de lógica

Problema: descobrir se uma pessoa pode votar.

Entrada:
- idade

Processamento:
- verificar se idade >= 16

Saída:
- “Pode votar” ou “Não pode votar”

---

## Analogia: Fazer Café

Um computador precisa de instruções detalhadas.

Problema: fazer café

Passos:

1. Colocar água na chaleira
2. Aquecer até ferver
3. Colocar pó no filtro
4. Posicionar o filtro no suporte
5. Despejar a água quente
6. Servir na xícara

Diferença importante:
- Humano entende “faça café”
- Computador precisa de todos os passos explícitos

---

## Desenvolvimento de Algoritmos

Algoritmo é uma sequência de passos para resolver um problema.

Definição simples:
Algoritmo = receita para resolver algo.

---

## Exemplo de algoritmo

Problema: somar dois números

Entrada:
- 5
- 7

Processamento:
- 5 + 7

Saída:
- 12

Passo a passo:

1. Receber número A
2. Receber número B
3. Somar A + B
4. Mostrar resultado

---

## Exemplo em pseudocódigo

- inicio
- leia A
- leia B
- soma = A + B
- escreva soma
- fim


---

## História da Computação

### Ábaco
:contentReference[oaicite:0]{index=0}  
Ferramenta manual para cálculos simples.

Exemplo:
- 2 centenas = 200
- 3 dezenas = 30
- 5 unidades = 5

---

### John Napier
:contentReference[oaicite:1]{index=1}  

Exemplo:
12 × 3 pode ser quebrado em:
- (10 × 3) + (2 × 3)
- 30 + 6 = 36

---

### George Boole
:contentReference[oaicite:2]{index=2}  

Exemplo lógico:

- chuva = verdadeiro → levar guarda-chuva
- chuva = falso → não levar

No computador:
- 1 = verdadeiro
- 0 = falso

---

### Hollerith
:contentReference[oaicite:3]{index=3}  

Exemplo:
Cartões perfurados:
- furo = sim
- sem furo = não

---

### Konrad Zuse
:contentReference[oaicite:4]{index=4}  

Exemplo:
Máquina executando automaticamente:
- 2 + 3 = 5
- 5 + 4 = 9
- 9 + 1 = 10

---

### ENIAC
:contentReference[oaicite:5]{index=5}  

Exemplo:
- 1000 + 2000 = 3000
- 500 × 12 = 6000
- 9000 ÷ 3 = 3000

---

### Arquitetura de Von Neumann
:contentReference[oaicite:6]{index=6}  

Exemplo:

Entrada:
- 10 e 20

Processamento:
- somar

Saída:
- 30

---

## Entrada, Processamento e Saída (IPO)

Exemplo 1:

Entrada:
- idade = 20

Processamento:
- idade >= 18

Saída:
- “Maior de idade”

---

Exemplo 2:

Entrada:
- nota = 5

Processamento:
- nota >= 6 ?

Saída:
- “Reprovado”

---

Exemplo 3:

Entrada:
- nome = “Ana”

Processamento:
- armazenar nome

Saída:
- “Olá Ana”

---

## Base Decimal

235 =
- 200 + 30 + 5

Detalhado:
- 2 × 100 = 200
- 3 × 10 = 30
- 5 × 1 = 5

---

## Sistema Binário

- usa apenas 0 e 1

Exemplo de byte:

01000001 = letra “A”

---

## Decimal para Binário

20:

- 20 ÷ 2 = 10 resto 0
- 10 ÷ 2 = 5 resto 0
- 5 ÷ 2 = 2 resto 1
- 2 ÷ 2 = 1 resto 0
- 1 ÷ 2 = 0 resto 1

Resultado:
20 = 10100₂

---

## Binário para Decimal

10110:

- 16 + 4 + 2 = 22

Resultado:
10110₂ = 22₁₀

---

## Ordem das Operações (PEMDAS)

Exemplo:

2 + 3 × 4
- 3 × 4 = 12
- 2 + 12 = 14

(2 + 3) × 4
- 5 × 4 = 20

---

## Relação com Programação

Exemplos:

- idade >= 18 → pode entrar
- senha == correta → login permitido
- nota >= 6 → aprovado

---

## Algoritmo como Receita

Exemplo:

Sanduíche:

Entrada:
- pão, queijo, presunto

Processamento:
- montar

Saída:
- sanduíche pronto

---

## Conceito Fundamental

Computadores funcionam com:

- dados em binário
- instruções organizadas
- lógica passo a passo

Programação = transformar entrada em saída.

---

## Em Resumo

- Algoritmos são sequências de passos
- Computador usa binário (0 e 1)
- Entrada → Processamento → Saída
- Bit é menor unidade de informação
- Byte = 8 bits
- Lógica é base da programação