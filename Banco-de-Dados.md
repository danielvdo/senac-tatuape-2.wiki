# Banco de Dados (MySQL)

## Ideia Principal

Nesta aula iniciei os estudos sobre **Banco de Dados**, compreendendo como armazenar informações de forma organizada utilizando o **MySQL**.

Também aprendi a utilizar duas ferramentas fundamentais durante o desenvolvimento:

- **XAMPP**, responsável por criar um servidor local.
- **MySQL Workbench**, utilizado para escrever e executar comandos SQL.

Além disso, aprendi a:

- Criar bancos de dados;
- Criar tabelas;
- Inserir registros;
- Consultar informações;
- Compreender a importância da **Chave Primária (Primary Key)** para identificar cada registro de forma única.

---

# O que é um Banco de Dados?

Um **Banco de Dados (Database)** é um sistema utilizado para armazenar informações de forma organizada.

Essas informações normalmente são enviadas por:

- Formulários;
- Sistemas;
- Aplicativos;
- Sites.

O banco de dados permite armazenar esses dados de maneira estruturada para que possam ser consultados, alterados e organizados sempre que necessário.

---

# Exemplo

Imagine um sistema escolar.

Cada aluno preenche um formulário contendo:

- Nome;
- Data de nascimento;
- Sexo;
- Altura;
- Peso;
- Nacionalidade.

Todas essas informações precisam ser armazenadas em algum lugar.

Esse lugar é o **Banco de Dados**.

---

# Analogia

Imagine um grande arquivo de escritório.

- O armário representa o **Banco de Dados**.
- Cada gaveta representa uma **Tabela**.
- Cada folha representa um **Registro**.
- Cada informação escrita na folha representa um **Campo**.

Assim fica mais fácil visualizar como os dados são organizados.

---

# Estrutura de um Banco de Dados

A organização normalmente segue esta estrutura:

```text
Banco de Dados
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

Em outras palavras:

- Um banco possui várias tabelas.
- Cada tabela possui vários registros.
- Cada registro possui vários campos.

---

# O que é uma Tabela?

Uma tabela organiza informações do mesmo tipo.

Exemplo:

| Nome | Nascimento | Sexo | Peso |
|------|------------|------|------|

Cada coluna representa um campo com um tipo específico de dado.

---

# O que é um Registro?

Um registro corresponde a uma única linha da tabela.

Exemplo:

| Nome | Nascimento | Sexo |
|------|------------|------|
| Daniel | 29/10/2006 | M |

Toda essa linha representa um único registro.

---

# XAMPP

## O que é?

O **XAMPP** é um pacote de programas utilizado para criar um **servidor local**.

Servidor local significa que todo o sistema funciona apenas dentro do próprio computador.

É muito utilizado durante o desenvolvimento de sites e sistemas.

---

## Por que utilizar um servidor local?

Antes de publicar um sistema na internet, é importante testá-lo.

O XAMPP permite realizar esses testes sem contratar uma hospedagem.

É como possuir uma pequena internet funcionando apenas no computador.

---

# Componentes utilizados

Durante a aula foram utilizados dois serviços principais.

## Apache

Responsável pelo servidor web.

Ele interpreta aplicações PHP e disponibiliza o sistema.

## MySQL

Responsável pelo Banco de Dados.

É ele quem armazena todas as informações cadastradas.

---

# Iniciando o XAMPP

Após abrir o XAMPP:

1. Clique em **Start** no **Apache**.
2. Clique em **Start** no **MySQL**.

Quando ambos ficarem verdes significa que estão funcionando corretamente.

---

# phpMyAdmin

## O que é?

Após iniciar o MySQL, basta clicar em **Admin**.

Será aberto automaticamente o navegador com o **phpMyAdmin**.

O phpMyAdmin é uma interface gráfica utilizada para administrar bancos de dados.

Com ele é possível:

- Criar bancos;
- Criar tabelas;
- Inserir registros;
- Alterar estruturas;
- Excluir informações.

Tudo isso sem precisar escrever comandos SQL manualmente.

---

# Criando um Banco de Dados pelo phpMyAdmin

Passos:

1. Clique em **Novo**.
2. Escolha um nome para o banco.
3. Clique em **Criar**.

Logo após, o sistema abrirá a tela para criação da primeira tabela.

---

# MySQL Workbench

## O que é?

O **MySQL Workbench** é um ambiente utilizado para escrever comandos SQL.

Ele facilita bastante o desenvolvimento porque oferece:

- Destaque de sintaxe;
- Organização dos comandos;
- Execução rápida;
- Identificação de erros.

Na prática, funciona como um editor especializado em SQL.

---

# Criando uma Conexão

Ao abrir o Workbench:

1. Clique em **+**.
2. Preencha:

- **Connection Name:** qualquer nome.
- **Hostname:** `localhost` ou `127.0.0.1`.
- **Port:** `3306`.
- **Username:** `root`.

Depois clique em **OK**.

---

# Área do Workbench

O Workbench possui três áreas principais.

## Editor SQL

Local onde os comandos são escritos.

## Resultado

Apresenta:

- Mensagens;
- Erros;
- Resultado das consultas.

## Schemas

Mostra todos os bancos existentes no servidor.

---

# Criando um Banco pelo Workbench

Também é possível criar um banco diretamente pelo Workbench.

Passos:

1. Clique com o botão direito em **Schemas**.
2. Selecione **Create Schema...**.
3. Informe o nome.
4. Clique em:

- Apply;
- Apply;
- Finish.

---

# Conceito Importante

Sempre lembrar da seguinte estrutura:

```text
Banco de Dados
        ↓
     Tabelas
        ↓
    Registros
```

Analogia:

Banco:

Navio

↓

Tabela:

Container

↓

Registro:

Pessoa cadastrada.

---

# Criando um Banco via SQL

```sql
CREATE DATABASE cadastro;
```

Para executar:

- **Ctrl + Enter**

ou

- Botão do raio.

---

# Criando uma Tabela

```sql
CREATE TABLE pessoas (
    nome VARCHAR(30),
    idade INT,
    sexo CHAR(1),
    peso FLOAT,
    altura FLOAT,
    nacionalidade VARCHAR(30)
);
```

---

# Explicação Linha por Linha

## CREATE TABLE

Cria uma nova tabela.

---

## pessoas

Nome da tabela.

---

## nome VARCHAR(30)

Campo destinado a armazenar textos com até 30 caracteres.

---

## idade INT

Armazena números inteiros.

**Observação:** apesar de algumas anotações utilizarem `INT(11)`, esse número não define o tamanho máximo do valor armazenado.

---

## sexo CHAR(1)

Armazena apenas um caractere.

Exemplos:

- M
- F
- O

---

## peso FLOAT

Armazena números com casas decimais.

---

## altura FLOAT

Também armazena números decimais.

---

## nacionalidade VARCHAR(30)

Armazena textos com até 30 caracteres.

---

# Por que ocorreu erro?

Ao executar o comando de criação da tabela, ocorreu um erro.

Isso aconteceu porque o MySQL ainda não sabia em qual banco deveria criar essa tabela.

Antes é necessário selecionar o banco desejado.

---

# Selecionando o Banco

```sql
USE cadastro;
```

Esse comando informa ao MySQL que todos os próximos comandos serão executados dentro do banco chamado **cadastro**.

Depois disso:

```sql
CREATE TABLE pessoas (...);
```

funcionará normalmente.

---

# Atualizando os Schemas

Após criar a tabela, basta atualizar a lista de **Schemas**.

A nova tabela aparecerá dentro do banco selecionado.

---

# Principais Tipos de Dados

## VARCHAR

Armazena textos de tamanho variável.

Exemplos:

- João
- Maria
- Alexandre

Ocupa apenas o espaço necessário.

---

## CHAR

Armazena textos de tamanho fixo.

Muito utilizado para:

- Sexo;
- UF;
- Siglas.

---

## INT

Armazena números inteiros.

Exemplos:

- 10
- 250
- 5000

---

## FLOAT

Armazena números decimais.

Exemplos:

- 72.5
- 1.80

---

## DECIMAL

Também armazena números decimais, porém com maior precisão.

É recomendado para:

- Dinheiro;
- Peso;
- Medidas.

---

## DATE

Armazena datas.

Formato:

```text
AAAA-MM-DD
```

Exemplo:

```text
2007-05-29
```

---

# Visualizando a Estrutura da Tabela

```sql
DESCRIBE pessoas;
```

ou

```sql
DESC pessoas;
```

O MySQL exibirá:

- Campos;
- Tipos;
- Restrições;
- Chaves.

---

# Melhorando a Modelagem

Durante a aula foi feita uma observação importante.

## Por que não armazenar a idade?

A idade muda todos os anos.

Isso obrigaria atualizar constantemente todos os registros.

Por isso, a melhor prática é armazenar a **data de nascimento**.

Sempre que necessário, a idade pode ser calculada automaticamente.

Essa abordagem é utilizada em sistemas profissionais.

---

# Chave Primária (Primary Key)

## O que é?

A **Chave Primária** identifica cada registro de forma única.

Nenhum valor pode se repetir.

Ela impede ambiguidades e facilita a identificação dos registros.

---

## Exemplos

- CPF;
- RG;
- Matrícula;
- Código do funcionário;
- ID automático.

Na maioria dos sistemas utiliza-se um campo chamado:

```text
id
```

com incremento automático.

---

# Excluindo uma Tabela

```sql
DROP TABLE pessoas;
```

Remove permanentemente a tabela.

---

# Excluindo um Banco

```sql
DROP DATABASE cadastro;
```

Remove o banco e todas as tabelas existentes.

Esse comando deve ser utilizado com bastante cuidado.

---

# Criando um Banco Configurado para UTF-8

```sql
CREATE DATABASE cadastro
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;
```

---

# Explicação

## DEFAULT CHARACTER SET utf8

Define a codificação padrão do banco.

Permite armazenar corretamente:

- Acentos;
- Cedilha;
- Caracteres especiais.

---

## DEFAULT COLLATE utf8_general_ci

Define como os textos serão comparados.

O sufixo **ci** significa:

**Case Insensitive**

Ou seja:

- Daniel
- DANIEL
- daniel

podem ser considerados equivalentes em determinadas comparações.

---

# Criando a Tabela (Versão Melhorada)

```sql
USE cadastro;

CREATE TABLE pessoas (
    nome VARCHAR(50) NOT NULL,
    nascimento DATE,
    sexo ENUM('f','m','o'),
    peso DECIMAL(5,2),
    altura DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro'
) DEFAULT CHARSET=utf8;
```

---

# Melhorias Aplicadas

- **NOT NULL** impede que o nome fique vazio.
- **DATE** substitui a idade.
- **ENUM** limita os valores aceitos para o sexo.
- **DECIMAL** oferece maior precisão que **FLOAT**.
- **DEFAULT** define um valor padrão quando nenhum é informado.

---

# Inserindo um Registro

```sql
INSERT INTO pessoas
(nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
('Daniel','2006-10-29','m',55-60,1.78,'Brasileiro');
```

Esse comando adiciona uma nova linha na tabela.

Cada valor corresponde ao campo informado.

---

# Consultando os Dados

```sql
SELECT * FROM pessoas;
```

## Explicação

- **SELECT** → seleciona dados.
- **\*** → todas as colunas.
- **FROM pessoas** → da tabela pessoas.

O resultado será a lista completa de registros cadastrados.

---

# Problema Encontrado

Mesmo inserindo um registro corretamente, ainda existe um problema.

Nada impede que a mesma pessoa seja cadastrada várias vezes.

Isso acontece porque a tabela ainda não possui uma **Chave Primária**.

Por esse motivo, o banco foi removido para ser recriado posteriormente com uma estrutura mais adequada.

---

# Dicas Importantes

- Sempre execute `USE nome_do_banco;` antes de criar tabelas.
- Prefira armazenar **data de nascimento** em vez de idade.
- Utilize **DECIMAL** para valores que exigem precisão, como dinheiro, peso e medidas.
- Toda tabela deve possuir uma **Chave Primária**.
- Utilize `SELECT * FROM tabela;` para verificar os dados gravados.

---

# Conceito Fundamental

Um Banco de Dados organiza informações de forma estruturada através de **bancos**, **tabelas**, **campos** e **registros**.

O MySQL fornece comandos para criar, modificar, consultar e remover esses dados, enquanto o XAMPP e o MySQL Workbench facilitam o desenvolvimento e os testes em ambiente local.

Além disso, uma boa modelagem é essencial para garantir organização, integridade e evitar problemas como registros duplicados.

---

# Em Resumo

Nesta aula aprendi os conceitos fundamentais de Banco de Dados utilizando o MySQL. Configurei um servidor local com o XAMPP, utilizei o phpMyAdmin e o MySQL Workbench para criar bancos e tabelas, conheci os principais tipos de dados disponíveis e executei comandos como `CREATE DATABASE`, `CREATE TABLE`, `INSERT INTO` e `SELECT`. Também compreendi a importância da Chave Primária para identificar registros de forma única e por que armazenar a data de nascimento é uma prática mais adequada do que armazenar a idade.

---

# Resumo Relâmpago

- Banco de Dados organiza informações em tabelas.
- O XAMPP cria um servidor local utilizando Apache e MySQL.
- O phpMyAdmin permite administrar bancos por interface gráfica.
- O MySQL Workbench facilita a escrita e execução de comandos SQL.
- `CREATE DATABASE` cria um banco de dados.
- `USE nome_do_banco` seleciona o banco ativo.
- `CREATE TABLE` cria tabelas.
- `INSERT INTO` adiciona registros.
- `SELECT * FROM tabela` consulta todos os registros.
- `DESC tabela` exibe a estrutura da tabela.
- `DATE` é preferível a armazenar idade.
- `DECIMAL` oferece maior precisão para valores numéricos.
- Toda tabela deve possuir uma **Chave Primária (Primary Key)** para identificar cada registro de forma única.