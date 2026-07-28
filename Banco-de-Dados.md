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