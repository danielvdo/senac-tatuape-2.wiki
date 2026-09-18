# Banco de Dados (MySQL) - Guia de Estudos

## Ideia Principal
Compreender como armazenar e organizar informações de forma estruturada utilizando o MySQL. O estudo abrange o uso do XAMPP (servidor local) e do MySQL Workbench (interface para comandos SQL), além da criação de bancos de dados, tabelas, inserção de registros e aplicação de Chaves Primárias (Primary Keys) para garantir a unicidade de cada linha.

---

## O que é um Banco de Dados?
Um Banco de Dados (Database) é um sistema utilizado para armazenar informações de forma organizada, vindas de formulários, sistemas, aplicativos ou sites.

### Exemplo Prático
Um cadastro escolar coleta: Nome, Data de Nascimento, Sexo, Altura, Peso e Nacionalidade. Esses dados são armazenados de forma estruturada dentro do Banco de Dados.

### Analogias de Entendimento
1. **Arquivo de Escritório:**
   - **Armário inteiro:** Banco de Dados
   - **Gaveta:** Tabela
   - **Folha de papel:** Registro
   - **Informações na folha:** Campos da tabela

2. **Transporte Marítimo:**
   - **Navio:** Banco de Dados
   - **Container:** Tabela
   - **Carga/Pessoa:** Registro

---

## Estrutura de um Banco de Dados

A organização hierárquica dos dados segue o modelo:

```text
Banco de Dados (Schema)
│
├── Tabela Pessoas
│      ├── Registro 1
│      ├── Registro 2
│      └── Registro 3
│
├── Tabela Produtos
│
└── Tabela Funcionários
```

- **Banco de Dados:** Possui várias tabelas.
- **Tabela:** Organiza informações do mesmo tipo (colunas com tipos específicos).
- **Registro (Tupla/Linha):** Representa uma única informação cadastrada.
- **Campo (Coluna/Atributo):** Cada dado específico pertencente ao registro.

---

## Ferramentas do Ecossistema Local

### 1. XAMPP
Pacote de software que simula um servidor local (*localhost*) no computador para testes.
- **Apache:** Servidor Web que interpreta páginas (ex: PHP).
- **MySQL:** Sistema gerenciador de banco de dados.
- **Inicialização:** Abrir o painel do XAMPP e clicar em `Start` no Apache e no MySQL até que ambos indiquem funcionamento correto.

### 2. phpMyAdmin
Interface gráfica web acessada pelo navegador (botão `Admin` no XAMPP) para administrar bancos de dados, criar tabelas, inserir, alterar e excluir informações visualmente.

### 3. MySQL Workbench
Editor especializado para escrita de scripts SQL com realce de sintaxe e relatórios de erro.
- **Parâmetros de Conexão:**
  - **Connection Name:** Nome da conexão (ex: `Servidor Local`)
  - **Hostname:** `localhost` ou `127.0.0.1`
  - **Porta:** `3306`
  - **Usuário:** `root` (padrão do XAMPP)
- **Áreas Principais:**
  - **Editor SQL:** Escrita e execução de comandos.
  - **Resultado:** Painel inferior com mensagens, erros e dados retornados.
  - **Schemas:** Painel lateral com a lista de bancos de dados existentes.

---

## Tipos de Dados no MySQL

| Tipo | Descrição | Exemplo / Uso |
| :--- | :--- | :--- |
| **`VARCHAR(n)`** | Texto de tamanho variável (aloca apenas o espaço utilizado). | Nomes, e-mails (`VARCHAR(50)`). |
| **`CHAR(n)`** | Texto de tamanho fixo estrito. | Sexo (`CHAR(1)`), UF (`CHAR(2)`). |
| **`INT`** | Números inteiros. | Quantidades, identificadores (`10`, `250`). |
| **`FLOAT`** | Números decimais de precisão simples. | Medidas simples (`72.5`, `1.80`). |
| **`DECIMAL(P,D)`** | Decimais com precisão exata. | Valores monetários, peso (`DECIMAL(5,2)`). |
| **`DATE`** | Datas no formato `AAAA-MM-DD`. | Data de nascimento (`2007-05-29`). |
| **`ENUM`** | Restringe a entrada a opções predefinidas. | `ENUM('f', 'm', 'o')`. |

---

## Boas Práticas de Modelagem

1. **Armazenamento de Idade:**
   - Evite salvar a idade como valor fixo, pois ela altera anualmente.
   - **Prática Recomendada:** Armazene a Data de Nascimento (`DATE`) e calcule a idade dinamicamente na aplicação ou consulta.
2. **Configuração de Codificação (UTF-8):**
   - Utilizar `utf8_general_ci` garante suporte a acentos e caracteres especiais, além de aplicar regras de comparação *Case Insensitive* (trata `Daniel`, `DANIEL` e `daniel` como equivalentes).
3. **Uso de Precisão Decimal:**
   - Utilize `DECIMAL` em vez de `FLOAT` para valores monetários, pesos e medidas que requerem precisão exata.

---

## Importância da Chave Primária (Primary Key)

Sem uma Chave Primária, a tabela permite a inserção de registros duplicados idênticos, impedindo a identificação, alteração ou exclusão segura de uma linha específica.

- **Definição:** Campo único e obrigatório que identifica cada registro de forma exclusiva.
- **Exemplos Reais:** CPF, RG, Número de Matrícula.
- **Padrão de Mercado:** Criação de uma coluna `id` do tipo `INT` com a propriedade `AUTO_INCREMENT`.

---

## Comandos SQL Fundamentais

### 1. Criar e Selecionar o Banco de Dados
```sql
CREATE DATABASE cadastro
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;

USE cadastro;
```

### 2. Criar Tabela Estruturada
```sql
CREATE TABLE pessoas (
    id INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    nascimento DATE,
    sexo ENUM('f','m','o'),
    peso DECIMAL(5,2),
    altura DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro',
    PRIMARY KEY (id)
) DEFAULT CHARSET=utf8;
```

### 3. Inspecionar a Estrutura
```sql
DESCRIBE pessoas;
```

### 4. Inserir e Consultar Dados
```sql
INSERT INTO pessoas
(nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
('Daniel', '2006-10-29', 'm', 55-60, 1.78, 'Brasileiro');

SELECT * FROM pessoas;
```

### 5. Excluir Estruturas
```sql
DROP TABLE pessoas;
DROP DATABASE cadastro;
```

---

## Resumo Relâmpago

- **Banco de Dados:** Armazena e estrutura informações em tabelas, registros e campos.
- **Ferramentas:** XAMPP cria o ambiente local; phpMyAdmin e MySQL Workbench gerenciam os bancos.
- **Seleção do Banco:** Execute `USE nome_do_banco;` antes de manipular tabelas.
- **Modelagem:** Armazene `DATE` (data de nascimento) em vez de idade fixa.
- **Integridade:** A Chave Primária (`id`) com `AUTO_INCREMENT` garante que cada registro seja único.
- **Comandos Principais:** `CREATE DATABASE`, `USE`, `CREATE TABLE`, `INSERT INTO` e `SELECT *`.

---

# Banco de Dados (MySQL) - Chave Primária, AUTO_INCREMENT e Inserção de Registros

## Ideia Principal
Resolução do problema de duplicidade de registros através da implementação da Chave Primária (Primary Key) combinada com a funcionalidade `AUTO_INCREMENT`. O conteúdo abrange a inserção automatizada e múltipla de dados via comando `INSERT`, o uso da palavra-chave `DEFAULT`, e a criação de um projeto prático de banco de dados para gestão de vendas.

---

## Conceito de Chave Primária (Primary Key)

A **Chave Primária (PK)** é um campo ou conjunto de campos que identifica cada registro de uma tabela de forma única.

### Características Obrigatórias
* **Unicidade:** Não permite valores repetidos na mesma coluna.
* **Obrigatoriedade:** Não aceita valores nulos (`NOT NULL`).

### Problema da Ausência de Chave Primária
Sem uma Chave Primária, a tabela permite o cadastro de linhas com dados idênticos. Com isso, o sistema torna-se incapaz de diferenciar, atualizar ou excluir um registro específico com segurança.

### Analogia
Em uma escola, dois alunos podem ter o mesmo nome, mas cada um possui um número de Registro Acadêmico (RA) exclusivo. O nome pode se repetir; o identificador, não.

---

## Mecanismo AUTO_INCREMENT

O `AUTO_INCREMENT` é um recurso do MySQL que gera sequencialmente e automaticamente o próximo valor numérico inteiro para a Chave Primária a cada novo registro inserido.

* **Sequência Padrão:** 1, 2, 3, 4, etc.
* **Vantagem:** Elimina a necessidade de controlar a numeração dos identificadores manualmente.

---

## Reformulação da Tabela Pessoas

### 1. Exclusão da Tabela Sem Chave Primária
```sql
DROP TABLE pessoas;
```

### 2. Recriação Estruturada
```sql
CREATE TABLE pessoas (
    id INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    nascimento DATE,
    sexo ENUM('f','m','o'),
    peso DECIMAL(5,2),
    altura DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro',
    PRIMARY KEY (id)
) DEFAULT CHARSET=utf8;
```

### 3. Inspeção da Estrutura
```sql
DESCRIBE pessoas;
```

---

## Métodos de Inserção de Dados

### 1. Inserção com Palavra-Chave DEFAULT
Embora seja possível definir o valor do `id` manualmente, a prática recomendada em sistemas profissionais é passar `DEFAULT` para que o banco aplique a sequência automática do `AUTO_INCREMENT`.

```sql
INSERT INTO pessoas
(id, nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
(DEFAULT, 'Daniel', '2006-10-29', 'm', '58.00', '1.78', 'Brasileiro');
```

### 2. Inserção Múltipla em Comando Único
Permite cadastrar múltiplos registros em uma única execução do comando `INSERT INTO`, otimizando a comunicação com o banco de dados.

```sql
INSERT INTO pessoas
(id, nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
(DEFAULT, 'daniel vieira',   '2006-10-29', 'm', '58.00', 1.78, 'Brasileiro'),
(DEFAULT, 'João',    '2007-07-10', 'm', 78.00, 1.73, DEFAULT),
(DEFAULT, 'Douglas', '2003-09-17', 'm', 70.00, 1.35, DEFAULT),
(DEFAULT, 'Cleiton', '2001-05-13', 'm', 64.00, 1.85, DEFAULT),
(DEFAULT, 'Jones',   '2009-02-19', 'm', 69.00, 1.76, 'Espanhol'),
(DEFAULT, 'Lucas',   '2006-02-20', 'm', 86.00, 1.95, 'Estadunidense');
```

### 3. Consulta dos Registros
```sql
SELECT * FROM pessoas;
```

---

## Fluxo Completo de Execução

```sql
-- 1. Criar banco de dados
CREATE DATABASE cadastro
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;

-- 2. Selecionar o banco
USE cadastro;

-- 3. Criar tabela com Chave Primária
CREATE TABLE pessoas (
    id INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    nascimento DATE,
    sexo ENUM('f','m','o'),
    peso DECIMAL(5,2),
    altura DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro',
    PRIMARY KEY (id)
) DEFAULT CHARSET=utf8;

-- 4. Verificar estrutura
DESCRIBE pessoas;

-- 5. Inserir dados
INSERT INTO pessoas
(id, nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
(DEFAULT, 'Daniel', '2006-10-29', 'm', '58.00', '1.78', 'Brasileiro');

-- 6. Consultar dados
SELECT * FROM pessoas;
```

---

## Projeto Prático: Banco de Dados de Vendas

### 1. Criação e Seleção do Banco
```sql
CREATE DATABASE vendas
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;

USE vendas;
```

### 2. Criação da Tabela de Produtos
```sql
CREATE TABLE produtos (
    codigoProduto INT NOT NULL AUTO_INCREMENT,
    nomeProduto VARCHAR(50) NOT NULL,
    precoProduto DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (codigoProduto)
) DEFAULT CHARSET=utf8;
```

### 3. Inserção de Produtos
```sql
INSERT INTO produtos
(codigoProduto, nomeProduto, precoProduto)
VALUES
(DEFAULT, 'Arroz', 23.50),
(DEFAULT, 'Feijão', 50.00),
(DEFAULT, 'Salgadinho', 12.00),
(DEFAULT, 'Café', 70.00),
(DEFAULT, 'Chocolate', 40.00),
(DEFAULT, 'Picanha', 100.99),
(DEFAULT, 'Frango', 32.40),
(DEFAULT, 'Chiclete', 10.50),
(DEFAULT, 'Sorvete', 49.99),
(DEFAULT, 'Refrigerante', 20.78);
```

### 4. Consulta da Tabela de Produtos
```sql
SELECT * FROM produtos;
```

---

## Boas Práticas e Recomendações Técnicas

1. **Garantia de Unicidade:** Toda tabela deve conter uma Chave Primária definida.
2. **Uso do `DEFAULT`:** Utilize `DEFAULT` na coluna com `AUTO_INCREMENT` para evitar falhas por chaves duplicadas.
3. **Precisão Monetária:** Utilize o tipo `DECIMAL(P, D)` para preços e valores financeiros em vez de `FLOAT`.
4. **Sintaxe Numérica:** Valores numéricos (inteiros e decimais) em scripts SQL não devem ser delimitados por aspas.
5. **Validação Prévia:** Verifique a estrutura da tabela com `DESCRIBE` antes de realizar inserções em massa.

---

## Resumo Relâmpago

- **Chave Primária (Primary Key):** Identificador exclusivo do registro; não aceita repetições nem valores nulos.
- **`AUTO_INCREMENT`:** Gera valores numéricos sequenciais automaticamente a cada novo registro.
- **`DEFAULT`:** Instrução enviada ao MySQL para aplicar o valor padrão da coluna (como a sequência do `AUTO_INCREMENT`).
- **`DECIMAL(10,2)`:** Tipo de dado ideal para armazenar moeda e valores de precisão.
- **Inserção Múltipla:** Permite adicionar vários registros em um único comando `INSERT INTO`.
- **Valores Numéricos:** Inseridos diretamente sem aspas no SQL.

---

# Estrutura de Controle ESCOLHA...CASO (Switch Case)

## Ideia Principal
A estrutura **ESCOLHA...CASO** (equivalente ao *switch case* em diversas linguagens de programação) é uma estrutura de decisão utilizada para simplificar algoritmos que possuem múltiplas condições para uma mesma variável. Ela substitui sequências extensas de comandos `SE...SENÃO SE`, tornando o código mais limpo, organizado e legível.

---

## O que é o ESCOLHA...CASO?

Trata-se de uma estrutura condicional que avalia o valor de uma única variável e executa o bloco de código correspondente ao valor encontrado. Caso nenhum valor mapeado seja correspondente, a estrutura executa um bloco padrão de salvaguarda denominado `outrocaso`.

### Sintaxe Geral

```text
escolha variavel
   caso valor1
      // comandos a serem executados se variavel == valor1
   caso valor2
      // comandos a serem executados se variavel == valor2
   caso valor3
      // comandos a serem executados se variavel == valor3
   outrocaso
      // comandos executados se nenhum valor coincidir
fimescolha
```

### Quando Utilizar?
É recomendada para situações com opções fixas e predefinidas para uma mesma variável, tais como:
- Menus de navegação e opções.
- Caixas eletrônicos e sistemas bancários.
- Calculadoras de operações matematicas.
- Seleção de dias da semana ou meses do ano.
- Tabelas de taxas, fretes ou cadastros.

### Analogia do Elevador
Ao entrar em um elevador e pressionar um botão, o sistema avalia o número escolhido e direciona o usuário para o andar correspondente:
- **Botão 1:** Térreo
- **Botão 2:** 1º Andar
- **Botão 3:** 2º Andar
- **Botão 4:** 3º Andar

O comando `ESCOLHA` funciona da mesma maneira: avalia a opção informada e executa diretamente a instrução correspondente.

---

## Exemplos Práticos



### 1. Descobrir o Dia da Semana

**Objetivo:** Exibir o nome do dia da semana a partir de um número de 1 a 7.

```portugol
algoritmo "Escolha-Caso"
var
   diaDaSemana: inteiro

inicio
   escreval("Digite um número entre 1 e 7 para saber o dia da semana:")
   leia(diaDaSemana)

   escolha diaDaSemana
      caso 1
         escreval("Domingo")
      caso 2
         escreval("Segunda-feira")
      caso 3
         escreval("Terça-feira")
      caso 4
         escreval("Quarta-feira")
      caso 5
         escreval("Quinta-feira")
      caso 6
         escreval("Sexta-feira")
      caso 7
         escreval("Sábado")
      outrocaso
         escreval("Você digitou um valor inválido")
   fimescolha
fimalgoritmo
```

**Funcionamento:**
- O usuário insere um valor (exemplo: `4`).
- A estrutura busca a correspondência `caso 4` e executa a exibição de `"Quarta-feira"`.
- Se for digitado um valor fora do intervalo (exemplo: `15`), o bloco `outrocaso` é acionado informando valor inválido.

---

### 2. Calculadora Simples

**Objetivo:** Realizar operações matemáticas fundamentais com base na opção selecionada.

```portugol
algoritmo "Calculadora"
var
   calculo: inteiro
   valor1, valor2, result: real

inicio
   escreval("Digite o primeiro valor:")
   leia(valor1)
   escreval("Digite o segundo valor:")
   leia(valor2)

   escreval("Escolha a operação matemática:")
   escreval("1 - Adição")
   escreval("2 - Subtração")
   escreval("3 - Multiplicação")
   escreval("4 - Divisão")
   leia(calculo)

   escolha calculo
      caso 1
         result <- valor1 + valor2
         escreval("O resultado é ", result)
      caso 2
         result <- valor1 - valor2
         escreval("O resultado é ", result)
      caso 3
         result <- valor1 * valor2
         escreval("O resultado é ", result)
      caso 4
         result <- valor1 / valor2
         escreval("O resultado é ", result)
      outrocaso
         escreval("Você digitou um valor inválido.")
   fimescolha
fimalgoritmo
```

**Funcionamento:**
Apenas o bloco do `caso` correspondente à operação informada será executado. Todos os outros casos são desconsiderados pela execução, garantindo eficiência do processamento.

---

### 3. Menu de Opções de Doação

**Objetivo:** Apresentar um menu interativo com opções fixas e uma opção para valor personalizado.

```portugol
algoritmo "Doacao"
var
   valor: real
   doacao: inteiro

inicio
   escreval("Menu de Doações")
   escreval("1 - Doar R$ 10,00")
   escreval("2 - Doar R$ 25,00")
   escreval("3 - Doar R$ 50,00")
   escreval("4 - Doar outro valor")
   escreval("5 - Cancelar a doação")
   leia(doacao)

   escolha doacao
      caso 1
         escreval("Você doou R$ 10,00")
      caso 2
         escreval("Você doou R$ 25,00")
      caso 3
         escreval("Você doou R$ 50,00")
      caso 4
         escreval("Digite o valor desejado:")
         leia(valor)
         escreval("Você doou R$ ", valor)
      caso 5
         escreval("Você doou o total de R$ 0,00")
      outrocaso
         escreval("Valor inválido")
   fimescolha
fimalgoritmo
```

---

### 4. Cálculo de Frete por Região

**Objetivo:** Calcular o custo final do pedido adicionando a taxa de frete referente à região do cliente.

Tabela de Regras:

| Código | Região | Taxa de Frete |
| :--- | :--- | :--- |
| **1** | Sudeste | Grátis (R$ 0,00) |
| **2** | Sul | R$ 10,00 |
| **3** | Centro-Oeste | R$ 25,00 |
| **4** | Norte | R$ 50,00 |
| **5** | Nordeste | R$ 40,00 |

```portugol
algoritmo "Frete por Regiao"
var
   valorF, valorC: real
   frete: inteiro

inicio
   escreval("Digite o valor da compra:")
   leia(valorC)

   escreval("Digite o número da região:")
   escreval("1 - Sudeste")
   escreval("2 - Sul")
   escreval("3 - Centro-Oeste")
   escreval("4 - Norte")
   escreval("5 - Nordeste")
   leia(frete)

   escolha frete
      caso 1
         escreval("O valor da sua compra é de R$ ", valorC)
         escreval("O seu frete é grátis")
      caso 2
         valorF <- valorC + 10
         escreval("O valor do frete é de R$ 10,00")
         escreval("O valor final a ser pago é de R$ ", valorF)
      caso 3
         valorF <- valorC + 25
         escreval("O valor do frete é de R$ 25,00")
         escreval("O valor final a ser pago é de R$ ", valorF)
      caso 4
         valorF <- valorC + 50
         escreval("O valor do frete é de R$ 50,00")
         escreval("O valor final a ser pago é de R$ ", valorF)
      caso 5
         valorF <- valorC + 40
         escreval("O valor do frete é de R$ 40,00")
         escreval("O valor final a ser pago é de R$ ", valorF)
      outrocaso
         escreval("Número de região inválido")
   fimescolha
fimalgoritmo
```

---

## Vantagens de Uso

- **Legibilidade:** Elimina o aninhamento complexo de múltiplos comandos `SE...SENÃO`.
- **Manutenibilidade:** Facilita a alteração ou adição de novas opções no futuro.
- **Clareza de Propósito:** Deixa explícito que o fluxo de execução depende do valor de uma única variável.

---

## Resumo Relâmpago

- O comando **ESCOLHA...CASO** avalia o valor de uma única variável contra múltiplas opções.
- Corresponde ao comando `switch case` utilizado em linguagens como C, Java, JavaScript e C#.
- O bloco `outrocaso` funciona como opção padrão para tratar entradas não previstas.
- Apenas o bloco do `caso` que coincide com o valor testado é executado.
- Estrutura ideal para o desenvolvimento de menus, calculadoras e fluxos de controle com opções fixas.

---

# Alterando a Estrutura das Tabelas (ALTER TABLE)

## Ideia Principal
O comando `ALTER TABLE` é utilizado para modificar a estrutura de uma tabela já existente em um banco de dados. Ele permite adicionar, remover, renomear e reordenar colunas, alterar tipos de dados, definir restrições (*constraints*) e configurar Chaves Primárias sem a necessidade de apagar e recriar a tabela do zero.

---

## O que é o ALTER TABLE?

Enquanto o comando `CREATE TABLE` define a estrutura inicial de uma nova tabela, o `ALTER TABLE` aplica modificações estruturais em tabelas existentes.

### Analogia de Entendimento
Imagine que uma tabela seja uma casa:
- **`CREATE TABLE`:** Construção da casa original.
- **`ALTER TABLE`:** Reforma da casa (adicionar cômodos, derrubar paredes ou trocar portas sem demolir a estrutura inteira).

---

## Estrutura Inicial de Exemplo

Antes de executar qualquer alteração, é necessário selecionar o banco de dados de trabalho:

```sql
USE cadastro;
```

Tabela base utilizada para os exemplos:

```sql
CREATE TABLE pessoas (
    id INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    nascimento DATE,
    sexo ENUM('f','m','o'),
    peso DECIMAL(5,2),
    altura DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro',
    PRIMARY KEY (id)
) DEFAULT CHARSET=utf8;
```

---

## Manipulação de Colunas

### 1. Adicionando uma Nova Coluna
Por padrão, ao adicionar uma nova coluna sem especificar a posição, ela é inserida no final da tabela.

```sql
ALTER TABLE pessoas
ADD COLUMN profissao VARCHAR(20);
```

### 2. Reposicionando Colunas (`AFTER` e `FIRST`)
Caso uma coluna precise ser inserida em uma posição específica:

- **`AFTER <coluna>`:** Posiciona a nova coluna logo após uma coluna existente.
- **`FIRST`:** Posiciona a nova coluna na primeira posição da tabela (como a primeira coluna).

> **Observação Técnica:** No MySQL não existe a cláusula `BEFORE`. Para posicionar antes de um campo, utiliza-se `AFTER` referente ao campo anterior ou `FIRST` caso seja a primeira posição.

**Exemplo de reordenação:**

```sql
-- Removendo a coluna criada na posição incorreta
ALTER TABLE pessoas
DROP COLUMN profissao;

-- Adicionando a coluna logo após o campo 'nome'
ALTER TABLE pessoas
ADD COLUMN profissao VARCHAR(20) AFTER nome;

-- Adicionando uma coluna na primeira posição da tabela
ALTER TABLE pessoas
ADD COLUMN codigo INT FIRST;
```

### 3. Removendo Colunas
```sql
ALTER TABLE pessoas
DROP COLUMN codigo;
```

> **Atenção:** A remoção de uma coluna apaga permanentemente todos os dados armazenados nela.

---

## Modificação e Renomeação de Colunas

### 1. Alterando o Tipo e Restrições (`MODIFY COLUMN`)
O comando `MODIFY COLUMN` altera a definição de tipo, tamanho e restrições de uma coluna existente.

```sql
ALTER TABLE pessoas
MODIFY COLUMN profissao VARCHAR(30) NOT NULL DEFAULT '';
```

#### Tratamento de Avisos (*Truncation Warning*)
Ao alterar um campo para `NOT NULL` em uma tabela que já possui registros com dados vazios (`NULL`), o banco de dados gera um aviso (*warning*). Para evitar inconsistências, atribui-se um valor padrão com a cláusula `DEFAULT` (por exemplo, `DEFAULT ''` para textos).

### 2. Renomeando Colunas (`CHANGE COLUMN`)
O comando `CHANGE COLUMN` permite alterar o nome de uma coluna. Ao utilizá-lo, é obrigatório redefinir o novo nome, o tipo de dado e as restrições do campo.

```sql
-- Sintaxe: CHANGE COLUMN nome_antigo novo_nome tipo_de_dado restricoes;
ALTER TABLE pessoas
CHANGE COLUMN profissao prof VARCHAR(30) NOT NULL DEFAULT '';
```

---

## Renomeando Tabelas

Para alterar o nome de uma tabela inteira:

```sql
ALTER TABLE pessoas
RENAME TO estudantes;
```

Para verificar se a alteração foi aplicada:

```sql
DESCRIBE estudantes;
```

---

## Projeto Prático: Tabela Cursos

Criação de uma tabela de cursos utilizando definições avançadas e posterior alteração estrutural via `ALTER TABLE`.

### 1. Criação da Tabela com Cláusulas Especiais
```sql
CREATE TABLE IF NOT EXISTS cursos (
    nome VARCHAR(50) NOT NULL UNIQUE,
    descricao TEXT,
    carga INT UNSIGNED,
    totalaulas INT,
    ano YEAR DEFAULT 2026
) DEFAULT CHARSET=utf8;
```

**Explicação dos termos utilizados:**
- **`IF NOT EXISTS`:** Evita erros de execução caso a tabela já exista no banco.
- **`UNIQUE`:** Garante que não existam registros duplicados no campo (ex: dois cursos com o mesmo nome).
- **`TEXT`:** Tipo de dado voltado para textos longos.
- **`UNSIGNED`:** Restringe o campo apenas a valores inteiros positivos (sem sinal).
- **`YEAR`:** Tipo de dado específico para armazenamento de anos no formato de quatro dígitos.

### 2. Adição da Chave Primária e AUTO_INCREMENT via ALTER TABLE

```sql
-- Step 1: Adiciona a coluna idcurso na primeira posição
ALTER TABLE cursos
ADD COLUMN idcurso INT FIRST;

-- Step 2: Define idcurso como Chave Primária
ALTER TABLE cursos
ADD PRIMARY KEY (idcurso);

-- Step 3: Configura o incremento automático na Chave Primária
ALTER TABLE cursos
MODIFY COLUMN idcurso INT NOT NULL AUTO_INCREMENT;
```

### 3. Inspeção da Estrutura
```sql
DESCRIBE cursos;
```

---

## Conceito Técnico: Tupla

No modelo relacional de Banco de Dados:
- **Tupla:** Termo acadêmico/técnico para designar um **Registro** ou uma **Linha** da tabela.
- **Atributo:** Termo técnico para designar uma **Coluna** ou **Campo**.

Atualmente, o termo "registro" é o mais empregado no mercado de trabalho, sendo sinônimo direto de tupla.

---

## Tabela Resumo dos Comandos ALTER TABLE

| Comando | Função Principal |
| :--- | :--- |
| **`ADD COLUMN`** | Adiciona uma nova coluna à tabela. |
| **`DROP COLUMN`** | Exclui uma coluna e seus dados armazenados. |
| **`MODIFY COLUMN`** | Altera o tipo de dado, tamanho ou restrições de uma coluna. |
| **`CHANGE COLUMN`** | Renomeia uma coluna (requer redefinir o tipo e restrições). |
| **`RENAME TO`** | Renomeia a tabela. |
| **`FIRST`** | Posiciona a coluna criada no início da tabela. |
| **`AFTER <coluna>`** | Posiciona a coluna criada imediatamente após a coluna especificada. |
| **`ADD PRIMARY KEY`** | Define uma coluna existente como Chave Primária da tabela. |

---

## Roteiro Prático de Comandos (Passo a Passo)

```sql
-- 1. Seleção do Banco
USE cadastro;

-- 2. Adição simples de coluna
ALTER TABLE pessoas
ADD COLUMN profissao VARCHAR(20);

-- 3. Verificação
DESCRIBE pessoas;

-- 4. Remoção de coluna
ALTER TABLE pessoas
DROP COLUMN profissao;

-- 5. Adição com posicionamento específico
ALTER TABLE pessoas
ADD COLUMN profissao VARCHAR(20) AFTER nome;

-- 6. Adição na primeira posição
ALTER TABLE pessoas
ADD COLUMN codigo INT FIRST;

-- 7. Remoção da primeira coluna
ALTER TABLE pessoas
DROP COLUMN codigo;

-- 8. Alteração de tipo e adição de valor padrão
ALTER TABLE pessoas
MODIFY COLUMN profissao VARCHAR(30) NOT NULL DEFAULT '';

-- 9. Renomeação de coluna
ALTER TABLE pessoas
CHANGE COLUMN profissao prof VARCHAR(30) NOT NULL DEFAULT '';

-- 10. Renomeação de tabela
ALTER TABLE pessoas
RENAME TO estudantes;
```

---

## Boas Práticas e Recomendações

1. **Inspecione a Estrutura:** Execute `DESCRIBE` ou `DESC` após modificações estruturais para validar as alterações.
2. **Cuidado com Exclusões:** O comando `DROP COLUMN` exclui os dados da coluna permanentemente sem confirmação.
3. **Tratamento de Dados Existentes:** Ao alterar colunas para `NOT NULL`, defina um valor padrão com `DEFAULT` para evitar falhas ou avisos (*warnings*) de dados truncados.
4. **Sintaxe do `CHANGE COLUMN`:** Lembre-se de especificar o tipo de dado e as restrições novamente ao renomear um campo.
5. **Preservação de Registros:** O comando `ALTER TABLE` altera apenas o esquema da tabela. Os registros existentes são preservados (exceto em remoções de colunas).

---

## Resumo Relâmpago

- `ALTER TABLE` reforma a estrutura de uma tabela já criada.
- `ADD COLUMN` inclui campos; `DROP COLUMN` exclui campos e seus dados.
- `FIRST` posiciona no início; `AFTER` posiciona após uma coluna específica.
- `MODIFY COLUMN` altera tipos e restrições sem mudar o nome do campo.
- `CHANGE COLUMN` altera o nome do campo, exigindo a redefinição de seu tipo.
- `RENAME TO` renomeia a tabela inteira.
- `ADD PRIMARY KEY` estabelece a chave primária da tabela.
- `Tupla` é o termo formal para registro/linha da tabela.

---

# Estruturas de Controle de Repetição (Laços de Repetição)

## Ideia Principal
As estruturas de repetição (ou *loops*) permitem executar um mesmo bloco de código múltiplas vezes de forma automática. Elas eliminam a necessidade de duplicar comandos manualmente quando uma tarefa precisa ser realizada de forma sequencial ou condicional.

---

## O que são Estruturas de Repetição?

São instruções de controle de fluxo executadas iterativamente até que uma **condição de parada** seja atendida.

### Aplicações Comuns
- Processamento de listas e tabelas de dados.
- Leitura e cadastro de múltiplos registros.
- Construção de menus interativos e sistemas de navegação.
- Cálculo de tabuadas, séries e operações matemáticas.
- Algoritmos de busca, ordenação e inteligência artificial.

---

## Variável Contador

Para controlar e monitorar a quantidade de iterações executadas em um laço, utiliza-se uma **variável contador**.

* **Convenção de Nomes:** Por padrão de mercado, utilizam-se as variáveis `i` ou `j` (abreviação de *index* ou *iterator*).
* **Incremento:** A cada iteração, a variável recebe seu valor anterior somado a uma constante:
  ```portugol
  i <- i + 1
  ```

---

## Comparativo das Estruturas de Repetição

| Estrutura | Equivalente em Outras Linguagens | Avaliação da Condição | Mínimo de Execuções | Uso Recomendado |
| :--- | :--- | :--- | :--- | :--- |
| **`PARA...FAÇA`** | `for` | Automática | 0 ou N vezes | Quando o número de repetições é **conhecido**. |
| **`ENQUANTO...FAÇA`** | `while` | Antes do bloco (Pré-testado) | 0 vezes | Quando a repetição depende de uma condição prévia. |
| **`REPITA...ATÉ`** | `do...while` | Após o bloco (Pós-testado) | 1 vez | Quando o bloco precisa ser executado **ao menos uma vez**. |

---

## 1. Estrutura PARA...FAÇA (for)

Indicada para situações em que a quantidade de repetições é fixa e conhecida. O controle e o incremento da variável de repetição ocorrem de maneira automática.

### Exemplo: Multiplicação Repetitiva

```portugol
algoritmo "Estrutura-Para"
var
   x, z, i: inteiro

inicio
   escreval("Algoritmo para repetir uma ação 5 vezes")
   
   para i de 1 ate 5 faca
      leia(x)
      z <- x * 3
      escreval("O valor digitado ", x, " multiplicado por 3 é: ", z)
   fimpara
fimalgoritmo
```

---

## 2. Estrutura ENQUANTO...FAÇA (while)

Verifica a condição de parada **antes** de executar o bloco de código. Caso a condição seja falsa no primeiro teste, o bloco interno não será executado nenhuma vez.

### Exemplo 1: Leitura Única com Repetição de Processamento

```portugol
algoritmo "Estrutura-Enquanto-1"
var
   x, z, i: inteiro

inicio
   escreval("Digite um valor inteiro:")
   leia(x)

   i <- 1
   enquanto (i <= 5) faca
      z <- x * 3
      escreval(z)
      i <- i + 1
   fimenquanto
fimalgoritmo
```

### Exemplo 2: Leitura Interativa a Cada Iteração

```portugol
algoritmo "Estrutura-Enquanto-2"
var
   x, z, i: inteiro

inicio
   i <- 1
   enquanto (i <= 5) faca
      leia(x)
      z <- x * 3
      escreval(z)
      i <- i + 1
   fimenquanto
fimalgoritmo
```

> **Atenção (Laço Infinito):** Na estrutura `ENQUANTO`, o incremento da variável contador (`i <- i + 1`) deve ser feito manualmente. A omissão desta linha faz com que a condição permaneça sempre verdadeira, travando a execução do programa.

---

## 3. Estrutura REPITA...ATÉ (do...while)

Executa o bloco de código **primeiro** e avalia a condição de parada **depois**. Garante a execução do bloco ao menos uma vez.

* **Lógica de Parada:** Diferente do `ENQUANTO` (que executa enquanto a condição for *verdadeira*), o `REPITA` executa até que a expressão do `ATÉ` se torne *verdadeira* (ou seja, encerra quando atinge a condição).

### Exemplo: Cálculo de Tabuada

```portugol
algoritmo "Tabuada-Repita"
var
   numero, contagem: inteiro

inicio
   contagem <- 1
   escreva("Mostra a tabuada do número: ")
   leia(numero)

   repita
      escreval(numero, " x ", contagem, " = ", numero * contagem)
      contagem <- contagem + 1
   ate (contagem > 10)
fimalgoritmo
```

---

## Diferença de Saída: `escreva` vs `escreval`

* **`escreva(...)`:** Imprime o conteúdo na tela e mantém o cursor na mesma linha.
* **`escreval(...)`:** Imprime o conteúdo e insere uma quebra de linha ao final.

---

## Resumo Relâmpago

- **Estruturas de Repetição:** Automatizam a execução contínua de blocos de código.
- **Variável Contador (`i`, `j`):** Monitora e controla a quantidade de iterações.
- **`PARA`:** Indicado para limites fixos; atualiza o contador de forma automática.
- **`ENQUANTO`:** Testa a condição no início; exige atualização manual do contador.
- **`REPITA`:** Testa a condição no final; garante ao menos 1 execução do bloco.
- **Prevenção de Erros:** Sempre garanta que a variável de controle chegue ao critério de parada para evitar laços infinitos.

---

# Manipulação de Dados em SQL: UPDATE, DELETE, TRUNCATE e Backup

## Ideia Principal
Esta aula abrange a manipulação direta de registros dentro de tabelas e a gestão de segurança do banco de dados no MySQL:
* **UPDATE:** Altera dados existentes em um ou mais registros.
* **DELETE:** Exclui registros específicos ou todos os registros de uma tabela.
* **TRUNCATE TABLE:** Apaga todos os registros rapidamente, mantendo a estrutura da tabela intacta.
* **DROP:** Remove permanentemente a tabela ou o banco de dados inteiro.
* **Backup/Export e Import:** Cria cópias de segurança (dump) e permite a restauração completa dos dados e da estrutura via MySQL Workbench.

---

## 1. Comando UPDATE: Alterando Dados

O comando `UPDATE` é utilizado para atualizar dados que já foram gravados na tabela.

### Sintaxe Básica
```sql
UPDATE nome_da_tabela
SET coluna1 = novo_valor1, coluna2 = novo_valor2
WHERE condicao;
```

### Exemplo: Corrigindo Erro de Digitação
```sql
UPDATE cursos
SET nome = 'Algoritmos'
WHERE idcurso = 1;
```

### Alterando Múltiplas Colunas Simultaneamente
```sql
UPDATE cursos
SET nome = 'Algoritmos',
    carga = 24,
    totalaulas = 6
WHERE idcurso = 1;
```

> **ATENCAO AO WHERE:** Executar um `UPDATE` sem a cláusula `WHERE` aplicará as alterações a **TODOS** os registros da tabela. Para garantir alterações individuais precisas, utilize a **Chave Primária (PRIMARY KEY)** na condição.

---

## 2. Safe Update Mode (Modo de Atualização Segura)

O MySQL Workbench possui a proteção **Safe Updates** para impedir comandos acidentais de `UPDATE` ou `DELETE` sem restrições.

* **Desativação (quando extremamente necessário):**
  `Edit` -> `Preferences` -> `SQL Editor` -> Desmarcar `Safe Updates (reject UPDATEs and DELETEs with no restrictions)`. *Requer reconexão ao servidor.*
* **Boas Práticas:** Mantenha a opção **ativada** para evitar perda de dados em ambientes produtivos.

### Edição Direta via Interface Gráfica
1. Execute a consulta: `SELECT * FROM cursos;`.
2. Edite os valores diretamente na grade de resultados.
3. Clique em **Apply** no canto inferior.
4. Confirme o SQL gerado clicando novamente em **Apply**.

---

## 3. Comando DELETE: Excluindo Registros

O comando `DELETE` remove linhas específicas (ou todas), mas **preserva a estrutura** da tabela (colunas, tipos e restrições).

### Removendo Registro Específico
```sql
DELETE FROM cursos
WHERE idcurso = 1;
```

### Removendo Todos os Registros
```sql
DELETE FROM cursos;
```
*(A tabela continua existindo no banco de dados, porém sem nenhuma linha).*

---

## 4. Comparativo: DELETE vs TRUNCATE vs DROP

| Comando | Ação no Banco | O que resta do objeto? | Desempenho |
| :--- | :--- | :--- | :--- |
| **DELETE** | Remove linhas específicas (com `WHERE`) ou todas. | Tabela e estrutura completas | Mais lento |
| **TRUNCATE TABLE** | Esvazia a tabela e reseta o contador `AUTO_INCREMENT`. | Tabela e estrutura vazias | Muito rápido |
| **DROP TABLE** | Exclui a tabela e suas definições do sistema. | Nada | Imediato |
| **DROP DATABASE** | Exclui o banco de dados inteiro e todas as tabelas. | Nada | Imediato |

### Analogia do Caderno
* **DELETE:** Você apaga linhas específicas com uma borracha.
* **TRUNCATE:** Você apaga todo o conteúdo das páginas, mas guarda o caderno limpo.
* **DROP:** Você descarta o caderno inteiro no lixo.

---

## 5. Recriação do Banco de Dados e Tabelas

```sql
-- Criando o Banco de Dados
CREATE DATABASE cadastro
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;

USE cadastro;

-- Tabela Estudantes
CREATE TABLE estudantes (
    id INT AUTO_INCREMENT PRIMARY KEY FIRST,
    nome VARCHAR(50) NOT NULL,
    profissao VARCHAR(50) AFTER nome,
    nascimento DATE,
    sexo ENUM('f','m','o'),
    peso DECIMAL(5,2),
    altura DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro'
) DEFAULT CHARSET=utf8;

-- Tabela Cursos
CREATE TABLE IF NOT EXISTS cursos (
    idcurso INT AUTO_INCREMENT PRIMARY KEY FIRST,
    nome VARCHAR(50) NOT NULL UNIQUE,
    descricao TEXT,
    carga INT UNSIGNED,
    totalaulas INT,
    ano YEAR DEFAULT 2026
) DEFAULT CHARSET=utf8;
```

---

## 6. Inserção de Dados (INSERT INTO)

O MySQL gerencia a numeração da Chave Primária automaticamente devido ao parâmetro `AUTO_INCREMENT`.

```sql
-- Inserindo Cursos
INSERT INTO cursos (nome, descricao, carga, totalaulas, ano) VALUES
('Algoritmos', 'Lógica de programação para desenvolvimento de algoritmos e soluções computacionais.', 40, 10, 2026),
('Excel Essencial', 'Criação de planilhas, gráficos, fórmulas, funções e armazenamento em nuvem.', 40, 10, 2027),
('Excel Avançado I', 'Funções avançadas para cálculos, relatórios, gráficos e banco de dados.', 24, 6, 2028),
('Excel Avançado II', 'Recursos avançados do Excel para automação e análise de dados.', 24, 6, 2025),
('Formação Excel do Básico ao Avançado', 'Curso completo de Excel 365 do nível básico ao avançado.', 72, 18, 2026),
('Desenvolvedor Web Front-end I', 'Desenvolvimento de sites responsivos utilizando HTML e CSS.', 60, 15, 2027),
('Desenvolvedor Web Front-end II JavaScript', 'Desenvolvimento de interatividade em páginas web utilizando JavaScript.', 40, 12, 2028),
('PHP com MySQL', 'Desenvolvimento de sistemas web utilizando PHP e banco de dados MySQL.', 40, 12, 2025),
('Lógica de Programação com PHP', 'Desenvolvimento de algoritmos utilizando a linguagem PHP.', 40, 12, 2026);

-- Inserindo Estudantes
INSERT INTO estudantes (nome, profissao, nascimento, sexo, peso, altura, nacionalidade) VALUES
('Ana Beatriz Almeida Souza', 'Enfermeira', '1998-03-15', 'f', 58, 1.65, 'Brasileira'),
('Carlos Eduardo Pereira Lima', 'Engenheiro', '1995-07-22', 'm', 82, 1.78, 'Português'),
('Mariana Oliveira Santos', 'Professora', '2001-11-09', 'f', 64, 1.70, 'Brasileira'),
('João Victor Rodrigues Costa', 'Analista de Sistemas', '1997-01-30', 'm', 85, 1.80, 'Angolano'),
('Fernanda Martins Ribeiro', 'Enfermeira', '1999-05-18', 'f', 55, 1.62, 'Brasileira'),
('Lucas Henrique Alves Rocha', 'Advogado', '1996-12-03', 'm', 76, 1.75, 'Argentino'),
('Juliana Ferreira Gomes', 'Médica', '2000-08-27', 'f', 60, 1.68, 'Brasileira'),
('Pedro Henrique Barbosa Silva', 'Contador', '1994-04-14', 'm', 88, 1.82, 'Chileno'),
('Camila Dias Carvalho', 'Designer', '2002-09-06', 'f', 52, 1.60, 'Colombiana'),
('Rafael Moreira Araújo', 'Administrador', '1993-02-25', 'm', 79, 1.77, 'Brasileiro');
```

### Comandos de Verificação
* **Estrutura Técnica:** `DESC estudantes;` e `DESC cursos;`
* **Visualização de Registros:** `SELECT * FROM estudantes;` e `SELECT * FROM cursos;`

---

## 7. Procedimentos de Backup e Restauração

### Exportação (Data Export)
1. Acesse: **Server -> Data Export**.
2. Selecione o banco de dados (`cadastro`).
3. Marque a opção **Dump Structure and Data** *(exporta a estrutura DDL e os dados DML)*.
4. Escolha **Export to Self-Contained File** *(gera um único arquivo SQL)*.
5. Habilite a opção **Include Create Schema**.
6. Clique em **Start Export**.

```text
  [Banco Original] ---> Data Export ---> [Arquivo .SQL de Backup]
```

### Importação (Data Import)
1. Acesse: **Server -> Data Import**.
2. Marque **Import from Self-Contained File**.
3. Selecione o arquivo `.sql` gerado anteriormente.
4. Clique em **Start Import**.

```text
  [Arquivo .SQL de Backup] ---> Data Import ---> [Banco Restaurado]
```

---

## Resumo dos Comandos

| Comando | Tipo | Descrição |
| :--- | :--- | :--- |
| **INSERT INTO** | DML | Adiciona novos registros à tabela. |
| **UPDATE** | DML | Altera os valores de registros existentes. |
| **DELETE** | DML | Remove registros específicos ou totais. |
| **TRUNCATE TABLE** | DDL | Zera todos os dados e reseta auto incrementos rapidamente. |
| **DROP TABLE / DATABASE** | DDL | Elimina a tabela ou o banco de dados por completo. |
| **SELECT** | DQL | Realiza consultas nos dados armazenados. |
| **DESC / DESCRIBE** | DDL | Exibe detalhes estruturais das colunas da tabela. |

---

## Resumo Relâmpago

- **Validação de WHERE:** Nunca execute `UPDATE` ou `DELETE` sem validar o `WHERE` via `PRIMARY KEY`.
- **Proteção do Workbench:** O modo Safe Updates protege contra alterações e expropriações massivas acidentais.
- **Ciclo de Segurança:** Realizar um `Data Export` frequente garante que comandos destrutivos como `DROP DATABASE` possam ser revertidos via `Data Import`.
- **Tipos de Dump:** A opção `Dump Structure and Data` em um `Self-Contained File` condensa a criação de tabelas e a inserção de registros em um único arquivo `.sql`.

---

# Filtrando e Ordenando Registros em SQL

## Ideia Principal
Uma **Query** é uma consulta realizada no banco de dados para recuperar informações específicas. Além de selecionar a tabela de origem, é possível ordenar resultados, selecionar colunas específicas, aplicar filtros com condições, trabalhar com intervalos e buscar padrões de texto.

---

## 1. Ordenação e Seleção de Colunas

* **`ORDER BY`:** Organiza o resultado da consulta.
  * `ASC`: Ordem crescente (padrão se omitido).
  * `DESC`: Ordem decrescente.
* **Seleção de Colunas:** Em vez de `SELECT *` (que traz todas as colunas), especifique os campos desejados separados por vírgula (`SELECT nome, carga`).

```sql
-- Seleciona apenas nome e carga, ordenando o resultado por nome em ordem alfabética
SELECT nome, carga 
FROM cursos 
ORDER BY nome ASC;
```

---

## 2. Filtragem de Registros com `WHERE`

O comando `WHERE` aplica condições para retornar apenas os registros que satisfazem os critérios estipulados.

### Operadores de Comparação
* **Igual:** `=`
* **Diferente:** `<>`
* **Relacionais:** `>`, `<`, `>=`, `<=`

### Operadores de Intervalo e Listas
* **`BETWEEN`:** Filtra dentro de um intervalo inclusivo (ex: `BETWEEN 20 AND 30` inclui de 20 até 30).
* **`IN`:** Filtra por uma lista de valores específicos (ex: `IN (16, 24)` traz registros com valor 16 ou 24).

### Operadores Lógicos
* **`AND`:** Requer que **todas** as condições sejam verdadeiras.
* **`OR`:** Requer que **pelo menos uma** condição seja verdadeira.

```sql
-- Busca cursos do ano 2028 com carga maior que 24
SELECT nome, carga 
FROM cursos 
WHERE ano = 2028 AND carga > 24 
ORDER BY nome;
```

---

## 3. Busca de Padrões com `LIKE` e Curingas

O operador `LIKE` permite pesquisar padrões em campos de texto utilizando caracteres curinga (*wildcards*):

* **`%` (Porcentagem):** Representa **zero ou mais** caracteres.
* **`_` (Sublinhado):** Representa **exatamente um** caractere.
* **`NOT LIKE`:** Inverte a condição, excluindo os registros que correspondem ao padrão.

### Exemplos de Padrões `LIKE`

| Padrão | Significado |
| :--- | :--- |
| `LIKE 'E%'` | Começa com "E". |
| `LIKE '%E'` | Termina com "E". |
| `LIKE '%E%'` | Contém "E" em qualquer posição. |
| `LIKE 'E%L%'` | Começa com "E" e possui um "L" em algum lugar depois. |
| `LIKE 'C%_'` | Começa com "C" e possui pelo menos um caractere após o conteúdo. |
| `LIKE 'P__T%'` | Começa com "P", possui exatamente dois caracteres intermediários e depois "T". |
| `LIKE '%silva%'` | Contém "silva" em qualquer posição do texto. |

---

## 4. Estrutura Padrão de uma Consulta SQL

A ordem de escrita dos comandos principais em uma query deve seguir a sequência:

```sql
SELECT colunas_desejadas
FROM tabela_origem
WHERE condicoes_de_filtro
ORDER BY coluna_de_ordenacao;
```

*Sintaxe prática:* Textos devem ser declarados entre aspas simples (`'Algoritmos'`), enquanto números são declarados diretamente (`2028`).

---

## Resumo Relâmpago

- **`SELECT / FROM`:** Define o que mostrar e de qual tabela buscar.
- **`WHERE`:** Aplica filtros lógicos e de comparação aos registros.
- **`ORDER BY`:** Define a ordenação dos dados exibidos (`ASC` ou `DESC`).
- **`BETWEEN / IN`:** Simplificam a busca por intervalos e por listas de valores.
- **`LIKE` + `% / _`:** Permite busca textual avançada por padrões flexíveis (`%` para vários caracteres, `_` para um único caractere).

---

# DISTINCT e Funções de Agregação em SQL

## Ideia Principal
As funções de agregação e a cláusula `DISTINCT` permitem extrair estatísticas, resumos e métricas dos dados, transformando registros individuais em informações consolidadas.

---

## 1. Cláusula DISTINCT

Utilizada para eliminar valores duplicados de uma consulta, retornando apenas os valores únicos de uma coluna.

```sql
-- Retorna apenas as cargas horárias distintas existentes na tabela
SELECT DISTINCT carga 
FROM cursos 
ORDER BY carga;
```

---

## 2. Funções de Agregação

As funções de agregação processam um conjunto de valores e retornam um único resultado resumido.

### Tabela de Funções

| Função | Finalidade | Exemplo de Consulta |
| :--- | :--- | :--- |
| **`COUNT()`** | Conta a quantidade de registros ou valores | `SELECT COUNT(*) FROM cursos;` |
| **`MAX()`** | Identifica o maior valor de uma coluna | `SELECT MAX(carga) FROM cursos;` |
| **`MIN()`** | Identifica o menor valor de uma coluna | `SELECT MIN(totalaulas) FROM cursos;` |
| **`SUM()`** | Soma todos os valores numéricos de uma coluna | `SELECT SUM(carga) FROM cursos;` |
| **`AVG()`** | Calcula a média aritmética de uma coluna | `SELECT AVG(totalaulas) FROM cursos;` |

---

## 3. Comportamento do COUNT()

Existe uma diferença fundamental entre contar todas as linhas e contar os valores de uma coluna específica:

* **`COUNT(*)`:** Conta todas as linhas retornadas pela consulta, incluindo valores nulos.
* **`COUNT(nome_da_coluna)`:** Conta apenas os registros em que a coluna especificada **não é nula** (`NOT NULL`).

---

## 4. Agregação com Filtros (`WHERE`)

O banco de dados executa primeiro o filtro `WHERE` e, em seguida, aplica a função de agregação aos registros restantes.

```sql
-- Retorna a média de aulas apenas para os cursos do ano de 2028
SELECT AVG(totalaulas) 
FROM cursos 
WHERE ano = 2028;

-- Retorna a maior carga horária registrada nos cursos de 2026
SELECT MAX(carga) 
FROM cursos 
WHERE ano = 2026;
```

> **Nota:** Funções de agregação retornam um valor consolidado de métrica. Para identificar qual registro possui o valor retornado (ex: qual curso possui a carga máxima), são necessárias subconsultas ou ordenação combinada com limite.

---

## Resumo Relâmpago

- **`DISTINCT`:** Exclui repetições do conjunto de resultados.
- **`COUNT`:** Retorna o total de linhas ou de registros não nulos.
- **`MAX` / `MIN`:** Retornam, respectivamente, o maior e o menor valor do conjunto.
- **`SUM` / `AVG`:** Calculam a soma total e a média aritmética dos valores informados.
- **Ordem de Execução:** `WHERE` filtra as linhas primeiro; a função de agregação processa o resultado filtrado a seguir.

---

# GROUP BY e HAVING em SQL

## Ideia Principal
O `GROUP BY` permite agrupar registros que possuem valores idênticos em determinadas colunas, permitindo a execução de cálculos agregados (`COUNT`, `SUM`, `AVG`, `MAX`, `MIN`) sobre cada grupo individualmente. Já o `HAVING` atua como um filtro pós-agrupamento.

---

## 1. O Comando GROUP BY

Utilizado para consolidar linhas com dados idênticos em grupos.

* **Sintaxe básica:** `SELECT coluna FROM tabela GROUP BY coluna;`
* **Combinação com Agregação:** Permite calcular métricas para cada subconjunto de dados.

```sql
-- Conta a quantidade de cursos agrupados por carga horária e ordena o resultado
SELECT carga, COUNT(*) 
FROM cursos 
GROUP BY carga 
ORDER BY carga;
```

---

## 2. Diferença Essencial: WHERE vs. HAVING

* **`WHERE`:** Filtra os **registros individuais** *antes* da criação dos grupos.
* **`HAVING`:** Filtra os **grupos já formados** *depois* da agregação.

```sql
-- Exemplo de uso conjunto
SELECT ano, COUNT(*)
FROM cursos
WHERE carga >= 40       -- Filtra registros com carga >= 40 antes de agrupar
GROUP BY ano            -- Cria grupos por ano
HAVING COUNT(*) >= 2    -- Mantém apenas os anos que possuem 2 ou mais cursos
ORDER BY ano;           -- Ordena o resultado final
```

---

## 3. Ordem Lógica de Processamento da Query

A execução interna da consulta pelo banco de dados segue a seguinte sequência:

1. **`FROM`:** Seleciona a tabela de origem.
2. **`WHERE`:** Aplica filtros nos registros individuais.
3. **`GROUP BY`:** Agrupa as linhas restantes.
4. **`HAVING`:** Filtra os grupos com base em condições agregadas.
5. **`SELECT`:** Projeta as colunas e calcula as funções de agregação.
6. **`ORDER BY`:** Aplica a ordenação final aos resultados.

---

## 4. Uso de Subconsultas no HAVING

Subconsultas permitem realizar comparações com valores calculados dinamicamente no banco de dados.

```sql
-- Seleciona grupos cuja carga é superior à média geral de todos os cursos
SELECT ano, carga, COUNT(*)
FROM cursos
WHERE ano > 2026
GROUP BY carga
HAVING carga > (SELECT AVG(carga) FROM cursos);
```

> **Dica:** O uso de subconsultas dinâmicas garante que o filtro permaneça correto mesmo se os dados da tabela forem alterados ou expandidos futuramente.

---

## 5. Matriz de Comandos

| Comando / Função | Aplicação | Momento de Aplicação |
| :--- | :--- | :--- |
| **`WHERE`** | Filtra linhas individuais | Pré-agrupamento |
| **`GROUP BY`** | Categoriza linhas em grupos | Intermediário |
| **`HAVING`** | Filtra os grupos criados | Pós-agrupamento |
| **`ORDER BY`** | Classifica a exibição final | Exibição |
| **`COUNT()` / `AVG()`** | Executa cálculos por grupo | Processamento de Agregação |

---

## Resumo Relâmpago

- **`GROUP BY`:** Agrupa registros semelhantes para aplicação de funções de agregação.
- **`WHERE` vs `HAVING`:** `WHERE` filtra linhas; `HAVING` filtra os grupos gerados.
- **Dinamismo com Subconsultas:** O uso de subconsultas no `HAVING` permite comparar grupos contra estatísticas dinâmicas (como médias).
- **Sequência Interna:** `FROM` > `WHERE` > `GROUP BY` > `HAVING` > `SELECT` > `ORDER BY`.

---

# Modelo Relacional e Relacionamentos em Banco de Dados

## Visão Geral
O **Modelo Relacional** organiza dados em tabelas (relações) compostas por colunas (atributos) e linhas (tuplas/registros). Os relacionamentos conectam essas entidades mantendo a consistência dos dados.

---

## 1. Categorias da Linguagem SQL

| Categoria | Sigla | Descrição e Finalidade | Comandos Principais |
| :--- | :--- | :--- | :--- |
| **Data Definition Language** | DDL | Define e modifica a estrutura do banco | `CREATE`, `ALTER`, `DROP` |
| **Data Manipulation Language** | DML | Manipula os dados contidos nas tabelas | `INSERT`, `UPDATE`, `DELETE` |
| **Data Query Language** | DQL | Realiza consultas de informações | `SELECT` |
| **Data Control Language** | DCL | Gerencia permissões e acesso de usuários | `GRANT`, `REVOKE` |
| **Data Transaction Language** | DTL / TCL | Controla transações do sistema | `COMMIT`, `ROLLBACK` |

---

## 2. Diagrama Entidade-Relacionamento (DER)

O **DER** funciona como a planta baixa visual do banco de dados, mapeando entidades, atributos, chaves e relacionamentos.

* **Engenharia Reversa (MySQL Workbench):**
  `Database` → `Reverse Engineer` → Avançar até gerar a visualização gráfica a partir do banco estruturado.

---

## 3. Cardinalidade e Tipos de Relacionamentos

A cardinalidade define quantas ocorrências de uma entidade se conectam a outra.

### Relacionamento 1 : 1 (Um para Um)
* **Regra:** Um registro de A conecta-se a apenas um registro de B.
* **Chave:** A Chave Estrangeira (FK) pode ser inserida em qualquer um dos lados.

### Relacionamento 1 : N (Um para Muitos)
* **Regra:** Um registro de A vincula-se a vários de B, mas cada B pertence a um único A.
* **Chave:** A Chave Primária (PK) do **lado 1** vai como Chave Estrangeira (FK) para o **lado N**.

### Relacionamento N : N (Muitos para Muitos)
* **Regra:** Vários registros de A conectam-se a vários registros de B.
* **Solução:** Desdobrado em dois relacionamentos **1 : N** por meio de uma **tabela associativa**.

```sql
-- Criando uma tabela associativa com atributos específicos do relacionamento
CREATE TABLE matriculas (
    id INT AUTO_INCREMENT PRIMARY KEY,
    id_estudante INT NOT NULL,
    id_curso INT NOT NULL,
    data_matricula DATE NOT NULL,
    nota DECIMAL(4,2),
    FOREIGN KEY (id_estudante) REFERENCES estudantes(id),
    FOREIGN KEY (id_curso) REFERENCES cursos(id)
) ENGINE = InnoDB;
```

---

## 4. Chaves e Integridade Referencial

* **Primary Key (PK):** Identificador único de cada registro na tabela.
* **Foreign Key (FK):** Chave que conecta um registro ao ID de outra tabela.
* **Integridade Referencial:** Impede o cadastro de registros com chaves estrangeiras inexistentes (evita dados "órfãos").
* **Engine InnoDB:** Motor do MySQL que garante suporte nativo a FKs, integridade e transações.

---

## 5. Propriedades ACID (Transações)

Uma **transação** é um grupo de operações executado de forma unificada.

* **A — Atomicidade:** Tudo é executado com sucesso ou nada é alterado (`ROLLBACK`).
* **C — Consistência:** Mantém as regras de integridade e o estado válido do banco.
* **I — Isolamento:** Impede que transações simultâneas interferam entre si.
* **D — Durabilidade:** Após o `COMMIT`, os dados gravados resistem a falhas do servidor.

---

## Resumo Relâmpago

- **Chaves em Relacionamentos:** `1:N` coloca a FK no lado N; `N:N` exige uma tabela intermediária.
- **Transações:** `COMMIT` confirma as mudanças; `ROLLBACK` desfaz operações em caso de erro.
- **ACID:** Conjunto de garantias (Atomicidade, Consistência, Isolamento e Durabilidade) para confiabilidade total dos dados.

---

# Relacionamento Muitos-para-Muitos (N:N)

Nesta etapa, o foco é entender como funciona o relacionamento entre as tabelas **`estudantes`**, **`cursos`** e a tabela intermediária **`prefere`**, aplicando **Chaves Estrangeiras**, **JOINs** e o conceito de **Tabela Associativa**.

---

## 1. Relembrando o Relacionamento N:N

Temos duas entidades principais:
* **Estudantes**
* **Cursos**

1. Um **estudante** pode estar relacionado a vários **cursos** *(ex: Daniel pode fazer Algoritmos, Banco de Dados e JavaScript)*.
2. Um **curso** pode ter vários **estudantes** *(ex: o curso de Algoritmos pode ter Daniel, Ana, Carlos e João)*.

```text
ESTUDANTE (N) ────────────────────────── (N) CURSO
```

### O Problema do N:N
Não podemos colocar uma chave estrangeira em apenas uma das duas tabelas sem gerar repetição excessiva de dados ou violar as regras de integridade do modelo relacional. Para resolver isso, criamos uma **terceira tabela** (tabela associativa/intermediária).

---

## 2. Tabela Intermediária (`prefere`)

A tabela `prefere` funciona como uma ponte entre `estudantes` e `cursos`. Ela armazena:
* Seu próprio identificador (`idpref`);
* O ID do estudante (`idest`);
* O ID do curso (`idcurso`);
* A data do relacionamento (`datas`).

```sql
CREATE TABLE prefere (
    idpref INT AUTO_INCREMENT PRIMARY KEY,
    datas DATE,
    idest INT,
    idcurso INT,
    FOREIGN KEY (idest) REFERENCES estudantes(id),
    FOREIGN KEY (idcurso) REFERENCES cursos(idcurso)
) DEFAULT CHARSET = utf8;
```

### Detalhando os Campos:
* **`idpref INT AUTO_INCREMENT PRIMARY KEY`**: Chave primária exclusiva para cada registro de relacionamento.
* **`datas DATE`**: Armazena a data no formato `AAAA-MM-DD` (ex: `2026-08-31`).
* **`idest INT`**: Armazena o ID do estudante (`estudantes.id`).
* **`idcurso INT`**: Armazena o ID do curso (`cursos.idcurso`).

---

## 3. Chaves Estrangeiras (Foreign Keys)

As restrições de chave estrangeira garantem a **integridade referencial**:

```sql
FOREIGN KEY (idest) REFERENCES estudantes(id),
FOREIGN KEY (idcurso) REFERENCES cursos(idcurso)
```

* **`FOREIGN KEY (idest) REFERENCES estudantes(id)`**: Exige que todo valor em `prefere.idest` exista previamente em `estudantes.id`.
* **`FOREIGN KEY (idcurso) REFERENCES cursos(idcurso)`**: Exige que todo valor em `prefere.idcurso` exista previamente em `cursos.idcurso`.

---

## 4. Visualizando a Estrutura

Ao introduzir a tabela associativa, transformamos o relacionamento **N:N** em dois relacionamentos **1:N**:

```text
┌──────────────┐
│  estudantes  │
├──────────────┤
│ id           │ (PK)
│ nome         │
└──────┬───────┘
       │ 1
       │
       │ N
┌──────▼───────┐
│    prefere   │
├──────────────┤
│ idpref       │ (PK)
│ datas        │
│ idest        │ (FK -> estudantes.id)
│ idcurso      │ (FK -> cursos.idcurso)
└──────┬───────┘
       │ N
       │
       │ 1
┌──────▼───────┐
│    cursos    │
├──────────────┤
│ idcurso      │ (PK)
│ nome         │
└──────────────┘
```

---

## 5. Inserindo Dados na Tabela Intermediária

Ao preencher a tabela `prefere`, relacionamos apenas os identificadores (IDs):

```sql
INSERT INTO prefere (idpref, datas, idest, idcurso) VALUES
(DEFAULT, '2026-08-31', 1, 2),
(DEFAULT, '2026-08-28', 2, 5),
(DEFAULT, '2026-08-25', 3, 10),
(DEFAULT, '2026-08-24', 4, 25);
```

| idpref | datas | idest | idcurso |
| :--- | :--- | :--- | :--- |
| **1** | 2026-08-31 | 1 | 2 |
| **2** | 2026-08-28 | 2 | 5 |
| **3** | 2026-08-25 | 3 | 10 |
| **4** | 2026-08-24 | 4 | 25 |

> **Vantagem:** A tabela `prefere` armazena apenas referências numéricas, evitando a duplicação desnecessária de nomes e textos longos.

---

## 6. Consultando Dados com JOIN

### 6.1. Juntando `estudantes` + `prefere`
```sql
SELECT * 
FROM estudantes 
JOIN prefere ON estudantes.id = prefere.idest;
```

### 6.2. Juntando `cursos` + `prefere`
```sql
SELECT * 
FROM cursos 
JOIN prefere ON cursos.idcurso = prefere.idcurso;
```

### 6.3. Utilizando Apelidos (Aliases com `AS`)
Facilita a leitura e escrita da consulta:

```sql
SELECT e.nome, e.id, p.idest, p.datas
FROM estudantes AS e
JOIN prefere AS p ON e.id = p.idest;
```

### 6.4. Cruzando as Três Tabelas (`estudantes` + `prefere` + `cursos`)
Para descobrir o nome do estudante e o nome do curso ao qual ele está associado:

```sql
SELECT 
    estudantes.nome, 
    cursos.nome
FROM estudantes
JOIN prefere ON estudantes.id = prefere.idest
JOIN cursos ON cursos.idcurso = prefere.idcurso
ORDER BY estudantes.nome;
```

---

## 7. O Conceito de Normalização

A separação em tabelas reduz a redundância e protege o banco contra inconsistências.

### Exemplo do Problema sem a Tabela Intermediária:
* **Sem tabela associativa (Repetição de dados):**
  | id | nome | curso |
  | :--- | :--- | :--- |
  | 1 | Daniel| Algoritmos |
  | 1 | Daniel| MySQL |
  | 1 | Daniel | JavaScript |

* **Com tabela associativa (Dados Normalizados):**
  * `estudantes`: Armazena **Daniel** uma única vez.
  * `cursos`: Armazena cada **curso** uma única vez.
  * `prefere`: Armazena apenas a **ligação** entre as duas pontas.

> Se o nome de um curso for alterado, modificamos apenas **uma linha** na tabela `cursos`. Todos os relacionamentos continuam intactos.

---

## Resumo Relâmpago

- **N:N (Muitos-para-Muitos):** Resolvido através de uma **tabela intermediária** (associativa).
- **Tabela `prefere`:** Contém duas chaves estrangeiras (`idest` referenciando `estudantes.id` e `idcurso` referenciando `cursos.idcurso`).
- **Desdobramento:** Um relacionamento `N:N` torna-se dois relacionamentos `1:N`.
- **JOINs Múltiplos:** Permitem cruzar `estudantes` → `prefere` → `cursos` em uma única consulta organizada.
- **Normalização:** Evita dados duplicados, economiza espaço e previne inconsistências em alterações futuras.

---

# Biblioteca: Chaves Estrangeiras e Relacionamentos

Nesta atividade, o foco é praticar o uso de **Chaves Estrangeiras (Foreign Keys)** no banco de dados `biblioteca`. O objetivo é relacionar a tabela `livros` com a tabela `autores` e, em seguida, normalizar a estrutura criando uma tabela própria para `categoria`.

---

## 1. Selecionando o Banco de Dados

O comando `USE` especifica qual banco de dados receberá as instruções seguintes:

```sql
USE biblioteca;
```

---

## 2. Criando a Tabela `autores`

A tabela `autores` representa a entidade responsável pela autoria dos livros.

```sql
CREATE TABLE autores (
    id_autor INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    nacionalidade VARCHAR(50),
    data_nascimento DATE,
    PRIMARY KEY (id_autor)
) DEFAULT CHARSET = utf8;
```

### Estrutura da Tabela

| Campo | Tipo | Função |
| :--- | :--- | :--- |
| `id_autor` | `INT` | Identificador único do autor (`PRIMARY KEY`, `AUTO_INCREMENT`) |
| `nome` | `VARCHAR(100)` | Nome do autor (`NOT NULL`) |
| `nacionalidade` | `VARCHAR(50)` | Nacionalidade do autor |
| `data_nascimento` | `DATE` | Data de nascimento no formato `AAAA-MM-DD` |

### Verificando a Estrutura e Registros

```sql
-- Exibe a estrutura técnica da tabela
DESC autores;

-- Lista todos os registros cadastrados
SELECT * FROM autores;
```

### Inserindo Dados na Tabela `autores`

```sql
INSERT INTO autores 
(id_autor, nome, nacionalidade, data_nascimento) 
VALUES
(DEFAULT, 'J.K. Rowling', 'Britânica', '1965-07-31'),
(DEFAULT, 'Dan Brown', 'Americana', '1964-06-22'),
(DEFAULT, 'Markus Zusak', 'Australiana', '1975-06-23'),
(DEFAULT, 'Stephenie Meyer', 'Americana', '1973-12-24'),
(DEFAULT, 'Suzanne Collins', 'Americana', '1962-08-10'),
(DEFAULT, 'Rick Riordan', 'Americana', '1964-06-05'),
(DEFAULT, 'Patrick Rothfuss', 'Americana', '1973-06-06'),
(DEFAULT, 'John Green', 'Americana', '1977-08-24'),
(DEFAULT, 'R.J. Palacio', 'Americana', '1963-07-13'),
(DEFAULT, 'Carlos Ruiz Zafón', 'Espanhola', '1964-09-25');
```

---

## 3. Relacionando `livros` com `autores`

Para conectar um livro ao seu autor, adiciona-se uma nova coluna em `livros` que servirá como **Chave Estrangeira (FK)**.

### Passo 1: Adicionar a coluna

```sql
ALTER TABLE livros
ADD COLUMN id_autor INT;
```

### Passo 2: Definir a restrição de Chave Estrangeira

```sql
ALTER TABLE livros
ADD FOREIGN KEY (id_autor) REFERENCES autores(id_autor);
```

### Diagrama do Relacionamento (1:N)

```text
  AUTORES (1)                     LIVROS (N)
┌─────────────┐                 ┌─────────────┐
│ id_autor PK │ ───────────────<│ id_livro PK │
│ nome        │                 │ titulo      │
│ ...         │                 │ id_autor FK │
└─────────────┘                 └─────────────┘
```

* **Um autor** pode escrever **vários livros**.
* **Cada livro** está associado a **um autor**.

### Inserindo Livros com Referência ao Autor

```sql
INSERT INTO livros
(id_livro, titulo, editora, categoria, paginas, preco, estoque, lingua, ano, disponivel, id_autor)
VALUES
(DEFAULT, 'Inferno', 'Arqueiro', 'Suspense', 448, 54.90, 14, 'Português', 2013, DEFAULT, 2),
(DEFAULT, 'O Mar de Monstros', 'Intrínseca', 'Fantasia', 304, 42.90, 16, 'Português', 2006, DEFAULT, 6),
(DEFAULT, 'O Teorema Katherine', 'Intrínseca', 'Romance', 304, 39.90, 10, 'Português', 2006, DEFAULT, 8);
```

* `id_autor = 2` $\rightarrow$ Dan Brown (*Inferno*)
* `id_autor = 6` $\rightarrow$ Rick Riordan (*O Mar de Monstros*)
* `id_autor = 8` $\rightarrow$ John Green (*O Teorema Katherine*)

---

## 4. Criando e Relacionando a Tabela `categoria`

Para evitar redundância de dados no formato de texto livre, cria-se a entidade `categoria`.

### Passo 1: Criar a tabela `categoria`

```sql
CREATE TABLE categoria (
    id_categoria INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    descricao TEXT,
    PRIMARY KEY (id_categoria)
) DEFAULT CHARSET = utf8;
```

### Passo 2: Inserir dados em `categoria`

```sql
INSERT INTO categoria 
(id_categoria, nome, descricao) 
VALUES
(DEFAULT, 'Fantasia', 'Livros que apresentam elementos mágicos, mundos imaginários e criaturas fantásticas.'),
(DEFAULT, 'Suspense', 'Livros que apresentam mistério, tensão e situações que prendem a atenção do leitor.'),
(DEFAULT, 'Drama', 'Livros que abordam conflitos emocionais, sociais ou pessoais dos personagens.'),
(DEFAULT, 'Romance', 'Livros que têm relacionamentos amorosos e questões afetivas como parte importante da história.'),
(DEFAULT, 'Ficção Científica', 'Livros que exploram ciência, tecnologia, futuro e conceitos científicos imaginários ou especulativos.'),
(DEFAULT, 'Distopia', 'Livros que apresentam sociedades fictícias marcadas por controle, desigualdade ou condições sociais negativas.');
```

### Passo 3: Modificar a tabela `livros`

Adiciona-se o campo `id_categoria` e remove-se o antigo campo de texto `categoria`:

```sql
-- 1. Adiciona a nova coluna para a chave estrangeira
ALTER TABLE livros
ADD COLUMN id_categoria INT;

-- 2. Remove a coluna antiga de texto
ALTER TABLE livros
DROP COLUMN categoria;

-- 3. Cria a chave estrangeira nomeada (CONSTRAINT)
ALTER TABLE livros
ADD CONSTRAINT fk_livros_categorias
FOREIGN KEY (id_categoria) REFERENCES categoria(id_categoria);
```

---

## 5. Atualizando Registros Existentes (`UPDATE`)

Após alterar a estrutura, os livros pré-existentes precisam ter suas categorias vinculadas pelos respectivos IDs:

```sql
UPDATE livros 
SET id_categoria = 2 
WHERE titulo = 'Inferno';
```

*(O ID `2` corresponde à categoria **Suspense**).*

---

## 6. Estrutura Final do Banco de Dados

Ao final do processo, a tabela `livros` conecta-se tanto a `autores` quanto a `categoria`:

```text
 ┌──────────────┐                  ┌──────────────┐                  ┌──────────────┐
 │   AUTORES    │                  │    LIVROS    │                  │  CATEGORIA   │
 ├──────────────┤                  ├──────────────┤                  ├──────────────┤
 │ id_autor PK  │ ─── (1:N) ────>  │ id_livro PK  │  <─── (N:1) ───  │id_categoriaPK│
 │ nome         │                  │ titulo       │                  │ nome         │
 │ nacionalidade│                  │ id_autor FK  │                  │ descricao    │
 └──────────────┘                  │id_categoriaFK│                  └──────────────┘
                                   └──────────────┘
```

---

## Resumo dos Comandos Utilizados

| Comando | Descrição |
| :--- | :--- |
| `CREATE TABLE` | Cria uma nova tabela no banco de dados. |
| `ALTER TABLE` | Altera a estrutura de uma tabela existente. |
| `ADD COLUMN` | Adiciona uma nova coluna a uma tabela existente. |
| `DROP COLUMN` | Remove uma coluna de uma tabela existente. |
| `PRIMARY KEY` | Define a chave primária que identifica unicamente cada registro. |
| `FOREIGN KEY` | Define a chave estrangeira que estabelece a relação entre duas tabelas. |
| `CONSTRAINT` | Permite nomear a regra de restrição de integridade (ex: `fk_livros_categorias`). |
| `AUTO_INCREMENT` | Gera valores numéricos em sequência automática para novas linhas. |
| `UPDATE` | Modifica dados já armazenados em uma tabela. |

---

## Resumo Relâmpago

- **Chaves Estrangeiras (`FOREIGN KEY`)**: Garantem integridade referencial ao conectar tabelas.
- **Normalização**: Substitui textos repetidos (como nomes de categorias) por chaves numéricas apontando para tabelas próprias.
- **Vantagem**: Reduz inconsistências, diminui o consumo de espaço e facilita atualizações futuras em cascata.

---

# Tabela de Vendas, Itens da Venda, Exclusão em Cascata (ON DELETE CASCADE), Data e Hora Automática (CURRENT_TIMESTAMP) e Agregação com COUNT() no Banco JAPDV

## Visão Geral
Nesta etapa do desenvolvimento do banco de dados `japdv`, avançamos para o registro de transações comerciais completas, construindo a estrutura de Cabeçalho e Itens de Venda (relacionamento Mestre/Detalhe).

- **Objetivo:** Automatizar o registro temporal usando `DATETIME DEFAULT CURRENT_TIMESTAMP`.
- **Integridade Referencial:** Dominar a regra de remoção em cascata (`ON DELETE CASCADE`).
- **Prática:** Registrar 5 vendas completas com seus respectivos itens.
- **Estatísticas:** Introduzir consultas estatísticas utilizando a função de agregação `COUNT()`.

---

## Entendendo o Conceito

### Estrutura Mestre/Detalhe (`vendas` e `itens_venda`)
Em sistemas de PDV e e-commerce, uma venda nunca é gravada em uma única tabela. Ela é dividida em duas:
- **`vendas` (Cabeçalho/Mestre):** Guarda as informações gerais do cupom fiscal, como número da venda, data/hora e o valor total cobrado.
- **`itens_venda` (Detalhes/Itens):** Guarda cada produto individual comprado naquela venda, junto com a quantidade e o preço unitário praticado no momento da compra.

### O Carimbo de Data/Hora Automático (`CURRENT_TIMESTAMP`)
Em vez de depender da digitação manual da data pelo operador de caixa ou pela aplicação, definimos o valor padrão da coluna `dataVenda` como `CURRENT_TIMESTAMP`. O próprio MySQL consulta o relógio do servidor no momento do `INSERT` e grava a data e a hora exatas da transação.

### Exclusão em Cascata (`ON DELETE CASCADE`)
Por padrão, o MySQL bloqueia a exclusão de uma venda que possua itens cadastrados. Ao adicionar a instrução `ON DELETE CASCADE` na Chave Estrangeira de `idVenda`:
- Quando uma venda for cancelada/excluída da tabela `vendas`, o banco de dados apaga automaticamente todos os itens dessa venda na tabela `itens_venda`, mantendo o banco limpo e sem registros órfãos.

### A Função de Agregação `COUNT()`
A função `COUNT()` serve para contar a quantidade de linhas que atendem a um determinado critério na consulta, sendo essencial para levantar dados de estoque e relatórios operacionais.

### Analogia do Cotidiano
Pense em um Cupom Fiscal de Supermercado:
1. O topo do cupom (Número da Venda, Data/Hora e Total Pago) é a tabela `vendas`.
2. Cada linha de produto impresso no cupom (Ex: 2x Refrigerante R$ 5,00) é um registro na tabela `itens_venda`.
3. Se a venda for cancelada e o cupom for jogado no lixo (`DELETE FROM vendas`), todas as linhas impressas nele somem juntas (`ON DELETE CASCADE`).

---

## Conceitos Fundamentais

- **`DATETIME DEFAULT CURRENT_TIMESTAMP`:** Preenche a coluna automaticamente com a data e o horário atual do servidor.
- **`ON DELETE CASCADE`:** Regra de integridade referencial que remove automaticamente os registros filhos ao excluir o registro pai.
- **`itens_venda`:** Tabela associativa que conecta vendas e produtos, permitindo que uma venda tenha múltiplos produtos e um produto esteja em múltiplas vendas (N:N).
- **Congelamento do Preço (`precoUnitario`):** Armazena o preço do produto no momento da venda, impedindo que alterações futuras no cadastro do produto alterem o histórico de vendas passadas.
- **`COUNT(*)`:** Função de agregação que conta o total de registros retornados por uma consulta SQL.

---

## Código / Exemplos Práticos

### Script Completo de Transações, Tabelas e Consultas de Agregação

```sql
USE japdv;

-- 1. Criação da Tabela de Vendas (Cabeçalho da Transação)
CREATE TABLE vendas (
    idVenda INT NOT NULL AUTO_INCREMENT,
    dataVenda DATETIME DEFAULT CURRENT_TIMESTAMP,
    total DECIMAL(10,2) NOT NULL,
    PRIMARY KEY(idVenda)
) DEFAULT CHARSET = utf8;

-- 2. Criação da Tabela de Itens da Venda (com Exclusão em Cascata)
CREATE TABLE itens_venda (
    idItem INT NOT NULL AUTO_INCREMENT,
    idVenda INT NOT NULL,
    FOREIGN KEY (idVenda) REFERENCES vendas(idVenda) ON DELETE CASCADE,
    idProduto INT NOT NULL,
    FOREIGN KEY (idProduto) REFERENCES produtos(idProduto),
    quantidade INT NOT NULL,
    precoUnitario DECIMAL(10,2) NOT NULL,
    PRIMARY KEY(idItem)
) DEFAULT CHARSET = utf8;

-- 3. Registro das Transações de Venda (DML)

-- Venda 1
INSERT INTO vendas (total) VALUES (16.00);
INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(1, 1, 2, 3.00),
(1, 4, 1, 10.00);

-- Venda 2
INSERT INTO vendas (total) VALUES (199.90);
INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(2, 2, 1, 199.90);

-- Venda 3
INSERT INTO vendas (total) VALUES (165.70);
INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(3, 1, 2, 49.90),
(3, 4, 1, 29.90),
(3, 6, 3, 12.00);

-- Venda 4
INSERT INTO vendas (total) VALUES (139.90);
INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(4, 3, 1, 69.90),
(4, 5, 2, 35.00);

-- Venda 5
INSERT INTO vendas (total) VALUES (60.00);
INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(5, 6, 5, 12.00);

-- Validação das vendas realizadas
SELECT * FROM vendas;

-- 4. Consultas de Agregação e Estoque (DQL)

-- Total de produtos cadastrados no sistema
SELECT COUNT(*) FROM produtos;

-- Total de produtos que estão com estoque zerado
SELECT COUNT(*) FROM produtos WHERE quantidade = 0;