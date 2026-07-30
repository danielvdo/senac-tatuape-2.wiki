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
   - Utilizar `utf8_general_ci` garante suporte a acentos e caracteres especiais, além de aplicar regras de comparação *Case Insensitive* (trata `Bruss`, `BRUSS` e `bruss` como equivalentes).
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