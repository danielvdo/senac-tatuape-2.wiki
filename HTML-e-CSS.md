# Fundamentos da Web, História da Internet e Serviços Web

---

## Visão Geral

Nesta aula, entendi como a infraestrutura da Internet surgiu e evoluiu até se transformar no ecossistema atual de desenvolvimento web.

Compreendi a diferença crucial entre:

- **Internet** → a rede física global de computadores interconectados.
- **World Wide Web (WWW)** → o sistema de documentos e sistemas interligados que rodam sobre essa rede.

Esse conhecimento é a base necessária para o meu desenvolvimento em **HTML, CSS e JavaScript**, pois me ajuda a entender onde essas tecnologias são executadas, como os navegadores interpretam os dados e como as aplicações web modernas se comunicam com servidores através de APIs e serviços web.

---

# Entendendo o Conceito

## A Grande Diferença: Internet vs. Web

### Internet

A **Internet** é a infraestrutura física e de rede global que conecta computadores e dispositivos ao redor do mundo.

**Analogia:** pense na Internet como uma grande rede de estradas e rodovias espalhadas pelo mundo.

### Web (WWW)

A **Web (World Wide Web)** é um serviço que utiliza essa infraestrutura para transportar e visualizar dados em forma de páginas e hipertextos.

**Analogia:** a Web são os caminhões e carros de entrega que trafegam por essas estradas levando encomendas, como documentos, vídeos e sites, de um ponto a outro.

---

## O HTML NÃO é uma Linguagem de Programação

Um ponto fundamental para entender o desenvolvimento **front-end**:

- **HTML (HyperText Markup Language)** é uma **linguagem de marcação**.
- Ele serve para estruturar e dar significado ao conteúdo de uma página.
- Pode ser utilizado para criar:
  - Títulos
  - Parágrafos
  - Imagens
  - Links
  - Formulários
  - Tabelas
  - Estruturas de conteúdo

O HTML não possui lógica de programação tradicional, como:

- `if/else`
- Laços de repetição
- Cálculos complexos
- Estruturas de decisão

A lógica de programação na Web fica principalmente a cargo do **JavaScript**.

---

# Conceitos Fundamentais

## História da Internet e da Web

### Guerra Fria e ARPANET

A Internet surgiu em um contexto relacionado à **Guerra Fria** entre Estados Unidos e União Soviética.

Após o lançamento do satélite soviético **Sputnik-1**, em 1957, o governo americano criou a **ARPA/DARPA**.

Em **29 de outubro de 1969**, surgiu a **ARPANET**, uma das principais precursoras da Internet moderna.

Inicialmente, a ARPANET conectava quatro nós:

1. UCLA
2. Stanford
3. UCSB
4. Universidade de Utah

---

## Do NCP ao TCP/IP

O primeiro protocolo utilizado na ARPANET foi o **NCP (Network Control Protocol)**.

Ele apresentava limitações para comunicação entre diferentes redes.

Posteriormente, foram desenvolvidos os protocolos que formariam a base da Internet moderna:

- **TCP (Transmission Control Protocol)** → responsável pelo controle da transmissão e pela organização dos dados.
- **IP (Internet Protocol)** → responsável pelo endereçamento e encaminhamento dos pacotes.

### Principais nomes

- **Robert (Bob) Kahn**
- **Vinton (Vint) Cerf**

A combinação **TCP/IP** tornou-se o principal conjunto de protocolos utilizado para comunicação na Internet.

### Para memorizar

> **TCP = controla a transmissão**
>
> **IP = identifica e encaminha os pacotes**

---

# A Criação da WWW e das Tecnologias Web

Entre **1989 e 1990**, no **CERN**, o cientista **Tim Berners-Lee**, com colaboração de **Robert Cailliau**, criou a **World Wide Web (WWW)**.

Tim Berners-Lee desenvolveu tecnologias fundamentais para a Web.

## Tecnologias fundamentais

### 1. HTTP

**HTTP (HyperText Transfer Protocol)**

É o protocolo utilizado para comunicação e transferência de recursos na Web.

### 2. HTML

**HTML (HyperText Markup Language)**

É a linguagem de marcação utilizada para estruturar páginas e documentos da Web.

### 3. WorldWideWeb

Foi o primeiro navegador/editor desenvolvido para visualizar e criar documentos da Web.

---

## W3C

Tim Berners-Lee também fundou o:

**W3C (World Wide Web Consortium)**

O W3C trabalha na definição e manutenção de padrões relacionados à Web.

Esses padrões ajudam a promover:

- Compatibilidade
- Interoperabilidade
- Acessibilidade
- Evolução das tecnologias Web

---

# Chegada da Internet no Brasil

As primeiras conexões acadêmicas brasileiras ocorreram em **1989**.

Uma das primeiras conexões envolveu o:

- **LNCC (Laboratório Nacional de Computação Científica)**
- **Universidade de Maryland, nos Estados Unidos**

O registro de domínios **`.br`** foi estruturado sob responsabilidade da **FAPESP**.

---

# As Eras da Web

A evolução da Web não aconteceu apenas por causa da tecnologia.

Ela também mudou a maneira como os usuários interagem com a informação.

---

## Web 1.0 — Web da Informação

**Período aproximado:** 1990 a 2000

### Características

- Páginas principalmente estáticas
- HTML simples
- Comunicação predominantemente unidirecional
- Usuário principalmente como consumidor de conteúdo
- Pouca interação

### Ideia principal

> **Web 1.0 = leitura**

---

## Web 2.0 — Web Colaborativa e Social

**Período aproximado:** 2000 a 2010

### Características

- Maior interatividade
- Leitura e escrita
- Redes sociais
- Blogs
- Fóruns
- Comentários
- Conteúdo gerado pelos usuários
- Aplicações Web mais dinâmicas

O termo **Web 2.0** foi popularizado por **Tim O'Reilly**.

### Ideia principal

> **Web 2.0 = leitura + escrita + interação**

---

## Web 3.0 — Web Semântica e Inteligente

**Período aproximado:** 2010 até o presente

O termo **Web 3.0** pode ter diferentes interpretações, mas costuma estar associado a conceitos como:

- Web Semântica
- Dados conectados
- Inteligência Artificial
- Machine Learning
- Personalização
- Aplicações descentralizadas
- Blockchain
- IoT

### Ideia principal

> **Web 3.0 = dados conectados + semântica + inteligência**

---

# Serviços Web e Arquitetura de Comunicação

Os **Web Services** são soluções que permitem a comunicação e a interoperabilidade entre diferentes sistemas.

Isso permite que aplicações desenvolvidas em linguagens diferentes consigam trocar informações.

Por exemplo:

- Um sistema desenvolvido em **Java**
- Pode conversar com uma API desenvolvida em **JavaScript**
- Que pode consultar um banco de dados
- E retornar os dados para uma aplicação mobile

---

# API

**API (Application Programming Interface)**

Uma API é uma interface que permite que diferentes softwares se comuniquem de maneira padronizada.

### Analogia

Imagine um restaurante:

- **Cliente** → aplicação
- **Garçom** → API
- **Cozinha** → servidor
- **Pedido** → requisição
- **Prato entregue** → resposta

A aplicação não precisa saber exatamente como o servidor trabalha internamente.

Ela apenas precisa saber como utilizar a API.

---

# HTTP

**HTTP (HyperText Transfer Protocol)**

É um protocolo da camada de aplicação utilizado para comunicação entre clientes e servidores na Web.

O HTTP trabalha com o modelo:

> **Cliente → Requisição → Servidor → Resposta → Cliente**

Exemplo:

1. O navegador solicita uma página.
2. O servidor recebe a requisição.
3. O servidor processa a solicitação.
4. O servidor envia uma resposta.
5. O navegador interpreta os dados.

---

# URI vs. URL

## URI

**URI (Uniform Resource Identifier)**

É um identificador utilizado para identificar um recurso.

## URL

**URL (Uniform Resource Locator)**

É um tipo específico de URI que identifica um recurso através de sua localização e de como acessá-lo.

Exemplo:

`https://site.com/pagina.html`

### Para memorizar

> **Toda URL é uma URI, mas nem toda URI precisa ser uma URL.**

---

# Formatos de Troca de Dados

## XML

**XML (Extensible Markup Language)**

É uma linguagem de marcação baseada em tags personalizadas.

Características:

- Estruturada
- Autocontida
- Extensível
- Mais verbosa
- Muito utilizada em sistemas legados e tecnologias como SOAP

---

## JSON

**JSON (JavaScript Object Notation)**

É um formato leve de representação de dados.

Utiliza principalmente a estrutura:

`"chave": valor`

É amplamente utilizado em APIs modernas.

### Exemplo

    {
      "id": 101,
      "nome": "Bruss Loza",
      "curso": "Técnico em Informática",
      "ativo": true
    }

---

# Estilos e Protocolos de Integração

## RPC

**RPC (Remote Procedure Call)**

Permite que um programa execute uma função ou procedimento em um computador remoto.

A ideia básica é:

> Programa A → chama função → Programa B

---

## SOAP

**SOAP (Simple Object Access Protocol)**

É um protocolo de comunicação baseado principalmente em mensagens XML.

Características:

- Estruturado
- Rígido
- Baseado em XML
- Utilizado em muitos sistemas corporativos e legados
- Pode utilizar HTTP como transporte

---

## REST

**REST (Representational State Transfer)**

REST é um **estilo arquitetural** utilizado para construção de serviços distribuídos.

É muito utilizado em APIs Web.

Normalmente trabalha com os métodos HTTP:

- `GET` → consultar
- `POST` → criar/enviar
- `PUT` → atualizar
- `DELETE` → remover

É comum utilizar **JSON** como formato de troca de dados.

---

# Classificação dos Websites

Os sites podem ser classificados de acordo com seu objetivo e estrutura.

## Portais Web

Agrupam conteúdos de diferentes fontes em um único lugar.

Exemplos:

- G1
- UOL

---

## Buscadores

São ferramentas utilizadas para pesquisar e localizar conteúdos na Internet.

Exemplos:

- Google
- Bing

---

## Sites Corporativos

São páginas institucionais de empresas.

Normalmente apresentam:

- História
- Produtos
- Serviços
- Contatos
- Informações institucionais

---

## Sites Educativos

São voltados para educação e ensino.

Exemplos:

- Portais escolares
- Plataformas de cursos
- Ambientes de EAD

---

## Redes Sociais

São plataformas focadas em:

- Comunicação
- Interação
- Compartilhamento
- Conteúdo gerado pelos usuários

---

## Blogs

São sites focados principalmente na publicação de artigos, textos e opiniões.

Normalmente apresentam os conteúdos em ordem cronológica.

---

## Sites da Imprensa

São versões digitais de:

- Jornais
- Revistas
- Portais de notícias

Possuem atualizações frequentes.

---

## Sites Bancários

São plataformas utilizadas para serviços financeiros.

Normalmente possuem mecanismos reforçados de:

- Autenticação
- Criptografia
- Segurança
- Controle de acesso

---

## E-commerce

São lojas virtuais utilizadas para compra e venda de:

- Produtos
- Serviços

---

## Aplicativos Web — Web Apps / SaaS

São softwares executados diretamente no navegador.

Exemplos:

- Google Docs
- Canva

A principal característica é que o usuário consegue utilizar o software através da Web, sem necessariamente precisar instalar um programa tradicional no computador.

---

## Sites Multimídia

São focados no consumo de:

- Áudio
- Vídeo
- Streaming
- Conteúdo sob demanda

Exemplos:

- YouTube
- Spotify

---

# Código / Exemplos Práticos

## Comparativo de Estruturas: XML vs. JSON

Para entender como os dados podem ser transmitidos entre cliente e servidor, podemos representar a mesma informação de um aluno em diferentes formatos.

---

## Exemplo em XML

    <?xml version="1.0" encoding="UTF-8"?>
    <aluno>
        <id>101</id>
        <nome>Bruss Loza</nome>
        <curso>Técnico em Informática</curso>
        <ativo>true</ativo>
    </aluno>

---

## Exemplo em JSON

    {
      "id": 101,
      "nome": "Bruss Loza",
      "curso": "Técnico em Informática",
      "ativo": true
    }

---

# Desmontando a Estrutura de uma URL

Uma URL completa pode ser dividida em várias partes.

Exemplo:

`https://www.exemplo.com.br:443/cursos/aula?id=15#conceito`

## 1. Protocolo

`https://`

Indica como a comunicação será realizada.

No caso do HTTPS, temos HTTP protegido por **TLS**.

---

## 2. Domínio / Host

`www.exemplo.com.br`

É o nome utilizado para localizar o servidor ou serviço.

Esse nome é associado a um endereço IP através do DNS.

---

## 3. Porta

`:443`

Indica a porta utilizada para comunicação.

Portas comuns:

- **80** → HTTP
- **443** → HTTPS

---

## 4. Caminho — Path

`/cursos/aula`

Indica o caminho do recurso solicitado.

---

## 5. Query String

`?id=15`

Representa parâmetros enviados na URL.

Nesse exemplo:

- `id` → chave
- `15` → valor

---

## 6. Fragment

`#conceito`

Indica uma parte específica do documento ou página.

---

# Análise Comparativa: XML vs. JSON

## XML

No XML, cada informação normalmente é representada utilizando tags de abertura e fechamento.

Exemplo:

`<nome>Bruss Loza</nome>`

Isso pode deixar o documento mais verboso.

---

## JSON

No JSON, os dados são representados principalmente através de pares:

`"chave": valor`

Exemplo:

`"nome": "Bruss Loza"`

Isso costuma produzir uma estrutura mais compacta e fácil de manipular em aplicações JavaScript.

---

# Passo a Passo: O Ciclo de uma Requisição Web

Quando um usuário digita uma URL no navegador e pressiona `Enter`, diversos processos acontecem.

---

## 1. Resolução de Nome — DNS

O navegador precisa descobrir qual endereço IP está associado ao domínio.

Por exemplo:

`google.com`

O **DNS (Domain Name System)** realiza a resolução do nome para um endereço IP.

### Resumindo

`google.com → endereço IP`

---

## 2. Estabelecimento da Conexão

Depois de descobrir o endereço do servidor, é estabelecida a comunicação.

Em conexões HTTPS modernas, normalmente temos:

`TCP → TLS → HTTP`

O TCP fornece uma conexão confiável e o TLS fornece criptografia e autenticação da conexão.

---

## 3. Requisição HTTP — Request

O navegador envia uma requisição para o servidor.

Um exemplo simples seria:

    GET /index.html HTTP/1.1
    Host: exemplo.com

O método `GET` indica que o cliente está solicitando um recurso.

---

## 4. Processamento no Servidor

O servidor recebe a solicitação e pode:

- Buscar um arquivo
- Consultar um banco de dados
- Executar código
- Validar informações
- Consultar outros serviços
- Preparar uma resposta

---

## 5. Resposta HTTP — Response

O servidor envia uma resposta para o navegador.

Exemplo de status:

`200 OK`

A resposta pode conter:

- HTML
- CSS
- JavaScript
- JSON
- Imagens
- Outros recursos

---

## 6. Renderização no Navegador

O navegador recebe e interpreta os arquivos.

De maneira simplificada:

1. Interpreta o HTML.
2. Constrói a estrutura da página.
3. Carrega o CSS.
4. Aplica os estilos.
5. Executa o JavaScript.
6. Carrega outros recursos.
7. Desenha a interface na tela.

---

# Fluxo Simplificado

`Usuário`

↓

`Navegador`

↓

`DNS`

↓

`Servidor`

↓

`Processamento`

↓

`Resposta HTTP`

↓

`Navegador`

↓

`HTML + CSS + JavaScript`

↓

`Página exibida`

---

# Tabelas Comparativas

## Tabela 1 — Evolução da Web

| Era | Nome Principal | Foco da Interação | Tecnologias / Características |
|---|---|---|---|
| **Web 1.0** | Web da Informação | Leitura / Estática | HTML simples, páginas estáticas |
| **Web 2.0** | Web Colaborativa | Leitura + Escrita | AJAX, redes sociais, blogs, SaaS |
| **Web 3.0** | Web Semântica / Inteligente | Dados conectados e inteligência | IA, Machine Learning, Blockchain, IoT |

---

## Tabela 2 — XML vs. JSON

| Característica | XML | JSON |
|---|---|---|
| **Sintaxe** | Baseada em tags | Baseada em pares chave/valor |
| **Peso** | Mais verboso | Mais compacto |
| **Leitura por JavaScript** | Requer análise do documento XML | Possui suporte nativo através de `JSON.parse()` |
| **Uso comum** | Sistemas legados, SOAP, documentos estruturados | APIs modernas e aplicações Web/Mobile |

---

## Tabela 3 — SOAP vs. REST

| Padrão | Tipo | Formato de Dados | Complexidade |
|---|---|---|---|
| **SOAP** | Protocolo | XML | Mais rígido |
| **REST** | Estilo arquitetural | JSON, XML, HTML, texto etc. | Mais flexível |

---

# Erros Comuns e Cuidados

## 1. Classificar HTML como linguagem de programação

### Incorreto

> "Criei uma lógica de decisão usando a linguagem de programação HTML."

### Correto

> "Estruturei os elementos do meu formulário utilizando a linguagem de marcação HTML."

---

## 2. Confundir a criação da Internet com a criação da Web

### Incorreto

> "Tim Berners-Lee criou a Internet durante a Guerra Fria em 1969."

### Correto

> "A Internet possui suas raízes em redes como a ARPANET, desenvolvida no contexto da Guerra Fria. Tim Berners-Lee criou a World Wide Web (WWW) em 1989 no CERN."

---

## 3. Confundir URI e URL

URI e URL não são conceitos opostos.

A relação correta é:

> **URL é um tipo de URI.**

Uma URL identifica um recurso através de sua localização e da forma de acessá-lo.

---

# Aprofundamento e Boas Práticas

## O Papel dos Servidores Web e Portas Padrão

Quando desenvolvemos páginas Web, os recursos podem ser disponibilizados por **servidores Web**.

Exemplos de servidores:

- Apache
- Nginx
- IIS

Esses servidores podem ficar escutando portas de rede específicas.

---

## Porta 80

A porta **80** é tradicionalmente utilizada para:

**HTTP**

Ou seja, comunicação Web sem criptografia fornecida pelo TLS.

---

## Porta 443

A porta **443** é tradicionalmente utilizada para:

**HTTPS**

HTTPS é, de forma simplificada:

`HTTP + TLS`

O TLS fornece mecanismos de criptografia e autenticação para proteger a comunicação.

---

# O Padrão W3C

O **W3C (World Wide Web Consortium)** trabalha na definição de padrões e recomendações para a Web.

Seguir padrões Web ajuda a melhorar:

- Compatibilidade
- Interoperabilidade
- Acessibilidade
- Manutenção
- Consistência entre navegadores

Um exemplo importante de padrões de acessibilidade são as **WCAG (Web Content Accessibility Guidelines)**.

---

# Guia Rápido de Memorização

## TCP/IP

> **TCP = controla a transmissão**
>
> **IP = identifica e encaminha**

É uma das principais bases da comunicação na Internet.

---

## Tim Berners-Lee

Associe Tim Berners-Lee à criação da:

- World Wide Web
- HTML
- HTTP
- Primeiro navegador/editor Web

---

## Web 1.0

> **Leitura**

Web principalmente estática.

---

## Web 2.0

> **Leitura + Escrita + Interação**

Redes sociais, blogs e conteúdo criado pelos usuários.

---

## Web 3.0

> **Semântica + Dados Conectados + Inteligência**

Associada a conceitos como Web Semântica, IA, dados conectados, Blockchain e IoT.

---

## API

> **Ponte de comunicação entre sistemas**

Permite que diferentes aplicações troquem informações de maneira organizada.

---

## JSON

> **Formato leve de dados**

Estrutura baseada em:

`"chave": valor`

---

## URL

> **Localizador de um recurso**

Exemplo:

`https://www.exemplo.com.br/cursos/aula`

---

# Resumo Relâmpago

1. A **Internet** é uma infraestrutura global de redes interconectadas.

2. A **Web (WWW)** é um sistema de documentos e aplicações que utiliza a Internet.

3. A **ARPANET** surgiu em 1969 e é uma das principais precursoras da Internet moderna.

4. **TCP/IP** tornou-se o principal conjunto de protocolos utilizado para comunicação na Internet.

5. **Bob Kahn** e **Vint Cerf** tiveram papel fundamental no desenvolvimento do TCP/IP.

6. **Tim Berners-Lee** criou a **World Wide Web** no CERN a partir de 1989.

7. Entre as tecnologias fundamentais da Web estão **HTTP** e **HTML**, além do primeiro navegador/editor Web.

8. **HTML é uma linguagem de marcação**, e não uma linguagem de programação.

9. **Web 1.0** é associada à leitura e às páginas estáticas.

10. **Web 2.0** trouxe maior interatividade, redes sociais e conteúdo gerado pelos usuários.

11. **Web 3.0** é um termo amplo associado a Web Semântica, dados conectados, IA, descentralização e outras tecnologias.

12. **APIs** permitem a comunicação entre diferentes aplicações.

13. **XML** e **JSON** são formatos utilizados para representação e troca de dados.

14. **SOAP** é um protocolo de comunicação baseado em mensagens XML.

15. **REST** é um estilo arquitetural muito utilizado para construção de APIs Web.

16. **URI** é um identificador de recurso, enquanto **URL** é um tipo de URI que identifica um recurso por sua localização.

17. **DNS** transforma nomes de domínio em informações necessárias para localizar os servidores.

18. **HTTP** utiliza requisições e respostas para realizar a comunicação entre cliente e servidor.

19. **Porta 80** é tradicionalmente associada ao HTTP.

20. **Porta 443** é tradicionalmente associada ao HTTPS.

21. O navegador interpreta **HTML**, aplica **CSS**, executa **JavaScript** e renderiza a página para o usuário.

---

# Mapa Mental Final

**INTERNET**

→ Rede global de computadores

→ ARPANET

→ TCP/IP

→ DNS

→ Servidores

→ Comunicação entre dispositivos


**WEB**

→ World Wide Web

→ Tim Berners-Lee

→ HTML

→ HTTP

→ Navegadores

→ Sites e aplicações Web


**DESENVOLVIMENTO WEB**

→ HTML = Estrutura

→ CSS = Apresentação

→ JavaScript = Comportamento e lógica


**COMUNICAÇÃO**

→ Cliente

→ Requisição HTTP

→ Servidor

→ Processamento

→ Resposta HTTP

→ Navegador


**DADOS**

→ XML

→ JSON

→ APIs

→ SOAP

→ REST


**EVOLUÇÃO**

→ Web 1.0 = Leitura

→ Web 2.0 = Interação

→ Web 3.0 = Dados + Semântica + Inteligência

----

# Introdução ao HTML: Estrutura Básica, Elementos Semânticos, Listas, Imagens e Navegação

---

## Visão Geral

HTML significa **HyperText Markup Language** (Linguagem de Marcação de HiperTexto).

O HTML é uma linguagem de marcação responsável pela **estrutura e organização do conteúdo de uma página web**.

Uma forma simples de entender:

- `<html>` → representa toda a página.
- `<head>` → contém configurações, metadados e informações da página.
- `<body>` → contém o conteúdo visível da página.
- `<footer>` → representa o rodapé de uma página ou seção.

### Analogia com uma casa

Podemos comparar as tecnologias da Web com uma casa:

- **HTML** → estrutura da casa.
- **CSS** → decoração e aparência.
- **JavaScript** → funcionalidades e comportamentos.

---

# Tags HTML

As tags HTML são comandos escritos entre os símbolos `<` e `>`.

Normalmente, um elemento HTML possui:

- Tag de abertura.
- Conteúdo.
- Tag de fechamento.

Exemplo:

    <p>Este é um parágrafo.</p>

Nesse exemplo:

- `<p>` → tag de abertura.
- `Este é um parágrafo.` → conteúdo.
- `</p>` → tag de fechamento.

---

# Atributos

Os atributos fornecem informações adicionais para um elemento HTML.

Eles normalmente são escritos dentro da tag de abertura.

Exemplo:

    <p class="introducao">Este é o conteúdo do parágrafo.</p>

Nesse exemplo:

- `p` → elemento.
- `class` → atributo.
- `"introducao"` → valor do atributo.

Outro exemplo:

    <img src="imagem.jpg" alt="Descrição da imagem">

Nesse caso:

- `src` → indica o caminho da imagem.
- `alt` → fornece uma descrição da imagem.

---

# Estrutura Básica do HTML

Todo documento HTML normalmente começa com uma estrutura semelhante a esta:

    <!DOCTYPE html>
    <html>
    <head>
        <title>Minha Página</title>
    </head>
    <body>

        Conteúdo da página.

    </body>
    </html>

### Principais elementos

- `<!DOCTYPE html>` → informa que o documento utiliza HTML5.
- `<html>` → elemento principal do documento.
- `<head>` → contém informações e configurações da página.
- `<title>` → define o título exibido na aba do navegador.
- `<body>` → contém o conteúdo visível da página.

---

# Títulos

O HTML possui seis níveis de títulos:

    <h1>Título principal</h1>
    <h2>Subtítulo</h2>
    <h3>Subtítulo menor</h3>
    <h4>Título nível 4</h4>
    <h5>Título nível 5</h5>
    <h6>Título nível 6</h6>

A hierarquia vai de:

`<h1>` → maior importância

até

`<h6>` → menor importância.

O `<h1>` normalmente representa o título principal da página.

---

# Elementos Semânticos

Elementos semânticos ajudam a identificar o significado de cada parte da página.

## `<main>`

Representa o conteúdo principal da página.

    <main>
        <h1>Conteúdo principal</h1>
        <p>Este é o conteúdo da página.</p>
    </main>

## `<section>`

Representa uma seção de conteúdo.

    <section>
        <h2>Sobre o curso</h2>
        <p>Informações sobre o curso.</p>
    </section>

## `<aside>`

Representa um conteúdo relacionado ou complementar.

    <aside>
        <p>Conteúdo complementar.</p>
    </aside>

## `<nav>`

Representa uma área de navegação.

    <nav>
        <a href="index.html">Início</a>
        <a href="contato.html">Contato</a>
    </nav>

## `<footer>`

Representa o rodapé de uma página ou seção.

    <footer>
        <p>Todos os direitos reservados.</p>
    </footer>

---

# Parágrafos

O elemento `<p>` é utilizado para criar parágrafos.

Exemplo:

    <p>
        HTML é utilizado para estruturar páginas da Web.
    </p>

---

# Formatação de Texto

## `<b>`

Deixa o texto em negrito visualmente.

    <b>Texto em negrito</b>

## `<i>`

Deixa o texto em itálico visualmente.

    <i>Texto em itálico</i>

Também existem elementos semânticos:

## `<strong>`

Indica que o conteúdo possui forte importância.

    <strong>Texto importante</strong>

## `<em>`

Indica ênfase no conteúdo.

    <em>Texto enfatizado</em>

### Diferença

`<b>` e `<i>` estão relacionados principalmente à apresentação visual.

`<strong>` e `<em>` também possuem significado semântico.

---

# Imagens

Para inserir uma imagem utilizamos o elemento `<img>`.

Exemplo:

    <img src="imagem.jpg" alt="Descrição da imagem">

Podemos utilizar atributos como:

- `src` → caminho da imagem.
- `alt` → descrição alternativa da imagem.
- `width` → largura.
- `height` → altura.

Exemplo:

    <img src="bolinFUBA.jpg" alt="Bolo de fubá" width="100" height="100">

O elemento `<img>` não precisa de uma tag de fechamento.

---

# Listas

O HTML possui diferentes tipos de listas.

## Lista não ordenada

Utiliza:

    <ul>

Cada item é criado com:

    <li>

Exemplo:

    <ul>
        <li>Farinha</li>
        <li>Açúcar</li>
        <li>Leite</li>
        <li>Ovos</li>
    </ul>

A lista normalmente aparece com marcadores.

---

# Lista ordenada

Utiliza:

    <ol>

Cada item também utiliza:

    <li>

Exemplo:

    <ol>
        <li>Misture os ingredientes.</li>
        <li>Coloque a massa em uma forma.</li>
        <li>Leve ao forno.</li>
    </ol>

A lista normalmente aparece numerada.

---

# Links

Para criar links utilizamos o elemento `<a>`.

Exemplo:

    <a href="https://www.google.com">Google</a>

O atributo:

`href`

define o destino do link.

---

# Links Internos

Também podemos criar links para partes específicas da mesma página utilizando o atributo `id`.

Exemplo:

    <h2 id="introducao">Introdução</h2>

Depois podemos criar um link para essa parte:

    <a href="#introducao">Ir para Introdução</a>

O símbolo `#` indica que estamos apontando para um `id` dentro da página.

---

# Links Entre Arquivos

Também podemos acessar uma parte específica de outro arquivo HTML.

Exemplo:

    <a href="terceiroarquivo.html#ingredientes">
        Ver ingredientes
    </a>

Nesse caso:

- `terceiroarquivo.html` → arquivo que será aberto.
- `#ingredientes` → local específico dentro desse arquivo.

No arquivo de destino precisamos ter um elemento com esse `id`:

    <h2 id="ingredientes">Ingredientes</h2>

---

# Primeiro Arquivo: primeiroarquivo.html

Exemplo de uma estrutura HTML básica:

    <!DOCTYPE html>
    <html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <title>Primeiro Arquivo</title>
    </head>
    <body>

        <h1>Minha primeira página HTML</h1>

        <p>
            Esta é uma página criada utilizando HTML.
        </p>

    </body>
    </html>

---

# Segundo Arquivo: segundoarquivo.html

Exemplo utilizando diferentes elementos semânticos:

    <!DOCTYPE html>
    <html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <title>Segundo Arquivo</title>
    </head>
    <body>

        <main>

            <section>
                <h1>Sobre a página</h1>

                <p>
                    Esta é uma seção da página.
                </p>
            </section>

            <section>
                <h2>Informações</h2>

                <p>
                    Aqui estão algumas informações adicionais.
                </p>
            </section>

        </main>

        <footer>
            <p>Rodapé da página.</p>
        </footer>

    </body>
    </html>

---

# Terceiro Arquivo: terceiroarquivo.html

Exemplo de uma página contendo uma receita de bolo de fubá:

    <!DOCTYPE html>
    <html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <title>Receita de Bolo de Fubá</title>
    </head>
    <body>

        <main>

            <h1>Receita de Bolo de Fubá</h1>

            <img
                src="bolinFUBA.jpg"
                alt="Bolo de fubá"
                width="100"
                height="100"
            >

            <h2 id="ingredientes">Ingredientes</h2>

            <ul>
                <li>2 xícaras de fubá</li>
                <li>1 xícara de farinha de trigo</li>
                <li>2 xícaras de açúcar</li>
                <li>3 ovos</li>
                <li>1 xícara de leite</li>
                <li>1 colher de fermento</li>
            </ul>

            <h2 id="mododepreparo">Modo de Preparo</h2>

            <ol>
                <li>Misture os ingredientes.</li>
                <li>Adicione os ovos e o leite.</li>
                <li>Misture bem a massa.</li>
                <li>Adicione o fermento.</li>
                <li>Coloque a massa em uma forma.</li>
                <li>Leve ao forno até assar.</li>
            </ol>

        </main>

        <footer>
            <p>Entre em contato para mais informações.</p>
        </footer>

    </body>
    </html>

---

# Quarto Arquivo: quartoarquivo.html

Exemplo utilizando `<aside>` e `<nav>` para criar uma área de navegação:

    <!DOCTYPE html>
    <html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <title>Navegação</title>
    </head>
    <body>

        <main>

            <h1>Menu de Navegação</h1>

            <aside>

                <nav>

                    <ul>
                        <li>
                            <a href="#introducao">
                                Introdução
                            </a>
                        </li>

                        <li>
                            <a href="terceiroarquivo.html#ingredientes">
                                Ingredientes
                            </a>
                        </li>

                        <li>
                            <a href="terceiroarquivo.html#mododepreparo">
                                Modo de Preparo
                            </a>
                        </li>
                    </ul>

                </nav>

            </aside>

            <section>
                <h2 id="introducao">Introdução</h2>

                <p>
                    Esta página apresenta exemplos de navegação utilizando HTML.
                </p>
            </section>

        </main>

        <footer>
            <p>Rodapé da página.</p>
        </footer>

    </body>
    </html>

---

# Entendendo os Principais Elementos

## `<!DOCTYPE html>`

Indica que o documento utiliza HTML5.

## `<html>`

É o elemento principal que envolve todo o documento HTML.

## `<head>`

Contém informações que não aparecem diretamente como conteúdo principal da página.

Pode conter:

- `<title>`
- `<meta>`
- `<link>`
- `<style>`
- outras configurações.

## `<title>`

Define o título mostrado na aba do navegador.

Exemplo:

    <title>Minha Página</title>

## `<body>`

Contém o conteúdo visível da página.

## `<h1>` até `<h6>`

Criam títulos e subtítulos.

## `<p>`

Cria parágrafos.

## `<img>`

Insere imagens.

## `<ul>`

Cria uma lista não ordenada.

## `<ol>`

Cria uma lista ordenada.

## `<li>`

Representa um item de uma lista.

## `<a>`

Cria links.

## `<nav>`

Representa uma área de navegação.

## `<aside>`

Representa conteúdo complementar.

## `<footer>`

Representa o rodapé de uma página ou seção.

---

# Atributos Importantes

| Atributo | Função |
|---|---|
| `src` | Define o caminho de uma imagem ou outro recurso |
| `alt` | Descrição alternativa de uma imagem |
| `href` | Define o destino de um link |
| `id` | Identifica um elemento dentro da página |
| `class` | Define uma classe para um ou mais elementos |
| `width` | Define a largura |
| `height` | Define a altura |

---

# Diferença Entre `<ul>` e `<ol>`

### `<ul>`

É utilizada quando a ordem dos elementos não é importante.

Exemplo:

    <ul>
        <li>Arroz</li>
        <li>Feijão</li>
        <li>Carne</li>
    </ul>

### `<ol>`

É utilizada quando a ordem dos elementos é importante.

Exemplo:

    <ol>
        <li>Primeiro passo</li>
        <li>Segundo passo</li>
        <li>Terceiro passo</li>
    </ol>

---

# Diferença Entre `<b>` e `<strong>`

### `<b>`

É utilizado principalmente para deixar o texto visualmente em negrito.

    <b>Texto em negrito</b>

### `<strong>`

Indica que o texto possui forte importância semântica.

    <strong>Texto importante</strong>

---

# Diferença Entre `<i>` e `<em>`

### `<i>`

Representa texto em itálico visualmente.

    <i>Texto em itálico</i>

### `<em>`

Representa uma ênfase semântica.

    <em>Texto enfatizado</em>

---

# Estrutura de Pastas no VS Code

Para organizar os arquivos do projeto, podemos criar uma pasta chamada:

`projetos-html`

Dentro dela podemos ter:

    projetos-html/
    |
    |-- primeiroarquivo.html
    |-- segundoarquivo.html
    |-- terceiroarquivo.html
    |-- quartoarquivo.html
    |-- bolinFUBA.jpg

Essa organização facilita o trabalho com os arquivos HTML e imagens.

---

# Configurando o Projeto no VS Code

## 1. Criar a pasta

Crie uma pasta chamada:

`projetos-html`

## 2. Abrir no VS Code

Abra essa pasta no Visual Studio Code.

## 3. Criar os arquivos

Crie:

- `primeiroarquivo.html`
- `segundoarquivo.html`
- `terceiroarquivo.html`
- `quartoarquivo.html`

## 4. Adicionar a imagem

Coloque a imagem:

`bolinFUBA.jpg`

na pasta do projeto.

## 5. Abrir no navegador

Os arquivos HTML podem ser abertos diretamente no navegador.

Também é possível utilizar uma extensão como **Live Server** para visualizar as alterações automaticamente.

---

# Caminhos de Arquivos

É importante entender como indicar o caminho de imagens e outros arquivos.

## Mesmo diretório

Se a imagem estiver na mesma pasta:

    <img src="bolinFUBA.jpg" alt="Bolo de fubá">

## Dentro de uma pasta

Se a imagem estiver dentro de uma pasta chamada `imagens`:

    <img src="imagens/bolinFUBA.jpg" alt="Bolo de fubá">

## Caminho absoluto

Também podemos utilizar uma URL:

    <img src="https://site.com/imagens/bolo.png" alt="Bolo">

---

# Acessibilidade

O HTML também é importante para tornar páginas acessíveis.

Um exemplo é utilizar o atributo `alt` nas imagens.

Exemplo:

    <img src="bolo.jpg" alt="Bolo de fubá em um prato">

O texto alternativo ajuda pessoas que utilizam leitores de tela a compreender o conteúdo da imagem.

Além disso, utilizar elementos semânticos como:

- `<main>`
- `<nav>`
- `<section>`
- `<aside>`
- `<footer>`

ajuda na organização e acessibilidade da página.

---

# Erros Comuns

## Erro 1: esquecer o espaço entre elemento e atributo

Errado:

    <imgsrc="imagem.jpg">

Correto:

    <img src="imagem.jpg">

Outro exemplo:

Errado:

    <ahref="pagina.html">

Correto:

    <a href="pagina.html">

---

## Erro 2: colocar o `<footer>` fora do `<body>`

Errado:

    <body>
        <h1>Minha página</h1>
    </body>

    <footer>
        Rodapé
    </footer>

Correto:

    <body>

        <h1>Minha página</h1>

        <footer>
            Rodapé
        </footer>

    </body>

---

## Erro 3: fechar uma tag de forma incorreta

Errado:

    <./p>

Errado:

    <p\>

Correto:

    </p>

Exemplo completo:

    <p>
        Texto do parágrafo.
    </p>

---

## Erro 4: esquecer o atributo `alt`

Embora uma imagem possa funcionar sem `alt`, o ideal é fornecer texto alternativo quando a imagem possui significado.

Exemplo:

    <img src="bolo.jpg" alt="Bolo de fubá">

Para imagens puramente decorativas, pode ser utilizado:

    <img src="decoracao.jpg" alt="">

---

# HTML Semântico

HTML semântico significa utilizar elementos de acordo com o significado do conteúdo.

Por exemplo:

    <nav>
        <a href="index.html">Início</a>
        <a href="contato.html">Contato</a>
    </nav>

É mais significativo do que simplesmente colocar todos os links dentro de uma `<div>`.

Alguns elementos semânticos importantes:

- `<main>` → conteúdo principal.
- `<section>` → seção de conteúdo.
- `<nav>` → navegação.
- `<aside>` → conteúdo complementar.
- `<footer>` → rodapé.

---

# Links com `id`

Podemos criar uma navegação dentro da própria página.

Primeiro criamos um `id`:

    <h2 id="ingredientes">Ingredientes</h2>

Depois criamos o link:

    <a href="#ingredientes">
        Ir para Ingredientes
    </a>

Quando o usuário clicar no link, o navegador irá procurar o elemento que possui:

`id="ingredientes"`

---

# Mapa Mental

## HTML

→ Estrutura da página

### Estrutura básica

→ `<!DOCTYPE html>`

→ `<html>`

→ `<head>`

→ `<body>`

### Cabeçalho e títulos

→ `<h1>`

→ `<h2>`

→ `<h3>`

→ `<h4>`

→ `<h5>`

→ `<h6>`

### Texto

→ `<p>`

→ `<b>`

→ `<i>`

→ `<strong>`

→ `<em>`

### Imagens

→ `<img>`

→ `src`

→ `alt`

→ `width`

→ `height`

### Listas

→ `<ul>`

→ `<ol>`

→ `<li>`

### Links

→ `<a>`

→ `href`

→ `id`

### Elementos semânticos

→ `<main>`

→ `<section>`

→ `<nav>`

→ `<aside>`

→ `<footer>`

---

# Guia Rápido para Memorizar

| Elemento | Função |
|---|---|
| `<!DOCTYPE html>` | Define HTML5 |
| `<html>` | Documento HTML |
| `<head>` | Configurações e metadados |
| `<title>` | Título da aba |
| `<body>` | Conteúdo visível |
| `<h1>` | Título principal |
| `<h2>` | Subtítulo |
| `<p>` | Parágrafo |
| `<img>` | Imagem |
| `<ul>` | Lista não ordenada |
| `<ol>` | Lista ordenada |
| `<li>` | Item da lista |
| `<a>` | Link |
| `<main>` | Conteúdo principal |
| `<section>` | Seção |
| `<nav>` | Navegação |
| `<aside>` | Conteúdo complementar |
| `<footer>` | Rodapé |

---

# Resumo

HTML é responsável pela **estrutura das páginas Web**.

A estrutura básica utiliza:

`<!DOCTYPE html> → <html> → <head> + <body>`

Os principais elementos estudados foram:

- Títulos com `<h1>` até `<h6>`.
- Parágrafos com `<p>`.
- Imagens com `<img>`.
- Listas com `<ul>`, `<ol>` e `<li>`.
- Links com `<a>`.
- Navegação com `<nav>`.
- Conteúdo principal com `<main>`.
- Seções com `<section>`.
- Conteúdo complementar com `<aside>`.
- Rodapé com `<footer>`.

Também aprendemos a utilizar atributos como:

- `src`
- `alt`
- `href`
- `id`
- `class`
- `width`
- `height`

Os elementos semânticos ajudam a organizar melhor o conteúdo e contribuem para a acessibilidade.

---

# HTML, CSS e JavaScript

Uma forma simples de memorizar:

**HTML** → estrutura

**CSS** → aparência

**JavaScript** → comportamento

Exemplo:

Uma página de site pode utilizar:

- HTML para criar os textos, imagens, botões e estrutura.
- CSS para definir cores, tamanhos, posições e aparência.
- JavaScript para criar interações e funcionalidades.

Assim, as três tecnologias trabalham juntas para construir páginas Web completas.

----

# Mídias na Web: Áudio, Vídeo, Imagens Responsivas e Elementos Semânticos

---

## Visão Geral

Nesta aula, aprendi como incorporar recursos de multimídia, como áudio, vídeo e imagens responsivas, diretamente em páginas HTML5.

Antes do HTML5, a reprodução de áudio e vídeo na Web dependia frequentemente de plugins externos, como o antigo Adobe Flash Player. Atualmente, os navegadores modernos oferecem suporte nativo a elementos como `<audio>` e `<video>`.

Também aprendi a utilizar imagens responsivas com o atributo `srcset` e a agrupar imagens com suas respectivas legendas utilizando os elementos semânticos `<figure>` e `<figcaption>`.

### Principais conceitos estudados

1. **Áudio (`<audio>`):** permite incorporar arquivos de áudio em páginas HTML.
2. **Vídeo (`<video>`):** permite incorporar vídeos diretamente na página.
3. **Fonte de mídia (`<source>`):** define os arquivos que podem ser reproduzidos.
4. **Imagens semânticas (`<figure>` e `<figcaption>`):** agrupam imagens e legendas.
5. **Imagens responsivas (`srcset`):** permitem oferecer diferentes versões de uma imagem para que o navegador escolha a mais adequada.

---

# Entendendo os Conceitos

## O que são Mídias Nativas?

Mídias nativas são recursos que os navegadores conseguem reproduzir diretamente, sem a necessidade de instalar plugins externos.

O HTML disponibiliza elementos específicos para isso:

- `<audio>`: reprodução de áudio.
- `<video>`: reprodução de vídeo.
- `<source>`: definição das fontes de mídia.

Os formatos compatíveis dependem do navegador e dos codecs disponíveis.

## O que são Imagens Responsivas?

Imagens responsivas permitem que uma página disponibilize diferentes versões de uma mesma imagem.

Com o atributo `srcset`, o navegador pode escolher uma versão adequada considerando fatores como a largura da tela e a densidade de pixels do dispositivo.

Isso pode ajudar a reduzir o consumo de dados e melhorar o desempenho da página.

### Analogia

Imagine um cardápio de roupas com tamanhos P, M e G.

Em vez de entregar a mesma roupa para todas as pessoas, o sistema escolhe o tamanho mais adequado para cada uma.

O `srcset` funciona de maneira semelhante: oferece diferentes versões da imagem para que o navegador selecione uma opção apropriada.

---

# Conceitos Fundamentais

## Tag de Áudio (`<audio>`)

O elemento `<audio>` permite incorporar um player de áudio à página.

### Atributo `controls`

Exibe os controles de reprodução, como:

- Reproduzir.
- Pausar.
- Controlar o volume.
- Avançar ou retroceder, dependendo do navegador.

Exemplo:

    <audio controls>
        <source src="recursos/horse.mp3" type="audio/mpeg">
        Seu navegador não suporta o elemento de áudio.
    </audio>

### Tag `<source>`

O elemento `<source>` especifica um arquivo de mídia e seu tipo.

Exemplo:

    <source src="recursos/horse.mp3" type="audio/mpeg">

Nesse caso:

- `src`: caminho do arquivo.
- `type`: tipo MIME do arquivo.

### Conteúdo Alternativo (Fallback)

O texto dentro de `<audio>` pode ser apresentado quando o navegador não oferece suporte ao elemento.

Esse conteúdo não substitui uma mensagem para falhas de carregamento em navegadores modernos que já suportam o elemento.

---

## Tag de Vídeo (`<video>`)

O elemento `<video>` permite incorporar um player de vídeo à página.

Exemplo:

    <video width="320" height="240" controls>
        <source src="recursos/movie.mp4" type="video/mp4">
        Seu navegador não suporta o elemento de vídeo.
    </video>

### Atributos importantes

- `width`: define a largura do player.
- `height`: define a altura do player.
- `controls`: exibe os controles de reprodução.
- `autoplay`: solicita a reprodução automática.
- `loop`: reinicia a reprodução ao terminar.
- `muted`: inicia a mídia sem som.
- `poster`: define uma imagem de capa para o vídeo.

Definir as dimensões do vídeo também ajuda a reservar espaço na página e pode reduzir mudanças inesperadas no layout durante o carregamento.

---

## Imagens Semânticas (`<figure>` e `<figcaption>`)

### `<figure>`

Representa um conteúdo independente, como:

- Imagens.
- Gráficos.
- Ilustrações.
- Diagramas.

### `<figcaption>`

Define uma legenda para o conteúdo da `<figure>`.

Exemplo:

    <figure>
        <img src="recursos/pizza_sm.jpg"
             alt="Pizza de tomates frescos com manjericão">
        <figcaption>
            Pizza de tomates frescos com manjericão.
        </figcaption>
    </figure>

O uso desses elementos ajuda a organizar semanticamente a imagem e sua legenda.

---

## Imagens Responsivas com `srcset`

O atributo `srcset` permite listar diferentes versões de uma imagem.

Exemplo:

    <img src="recursos/pizza_sm.jpg"
         srcset="recursos/pizza_sm.jpg 680w,
                 recursos/pizza_md.jpg 1280w,
                 recursos/pizza_lg.jpg 1920w"
         sizes="(max-width: 700px) 100vw, 700px"
         alt="Pizza de tomates frescos com manjericão">

### Entendendo os descritores

- `680w`: a imagem possui 680 pixels de largura intrínseca.
- `1280w`: a imagem possui 1280 pixels de largura intrínseca.
- `1920w`: a imagem possui 1920 pixels de largura intrínseca.

O navegador utiliza essas informações, junto com `sizes` e as características do dispositivo, para selecionar uma versão adequada.

### Diferença entre `src`, `srcset` e `sizes`

- `src`: define uma fonte de imagem padrão.
- `srcset`: lista versões alternativas da imagem.
- `sizes`: informa a largura que a imagem deverá ocupar no layout em diferentes condições de tela, ajudando o navegador a escolher o arquivo.

**Importante:** os arquivos precisam existir nos caminhos indicados para que as imagens sejam carregadas corretamente.

---

# Código / Exemplos Práticos

## Arquivo 1: `audio.html`

Exemplo de uma página com reprodução de áudio.

    <!DOCTYPE html>
    <html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Reprodução de Áudio HTML5</title>
    </head>
    <body>

        <h1>Exemplo de Reprodução de Áudio</h1>

        <audio controls>
            <source src="recursos/horse.mp3" type="audio/mpeg">
            Seu navegador não suporta o elemento de áudio.
        </audio>

    </body>
    </html>

---

## Arquivo 2: `imagens.html`

Exemplo de uma imagem com legenda e diferentes versões para telas variadas.

    <!DOCTYPE html>
    <html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Imagens Semânticas e Responsivas</title>
    </head>
    <body>

        <h1>Galeria Responsiva</h1>

        <figure>
            <img
                src="recursos/pizza_sm.jpg"
                alt="Pizza de tomates frescos com manjericão"
                srcset="recursos/pizza_sm.jpg 680w,
                        recursos/pizza_md.jpg 1280w,
                        recursos/pizza_lg.jpg 1920w"
                sizes="(max-width: 700px) 100vw, 700px"
                width="700"
                height="500"
            >

            <figcaption>
                Deliciosa pizza de tomates com manjericão.
            </figcaption>
        </figure>

    </body>
    </html>

---

## Arquivo 3: `video.html`

Exemplo de uma página com reprodução de vídeo.

    <!DOCTYPE html>
    <html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Reprodução de Vídeo HTML5</title>
    </head>
    <body>

        <h1>Exemplo de Reprodução de Vídeo</h1>

        <video width="320" height="240" controls>
            <source src="recursos/movie.mp4" type="video/mp4">
            Seu navegador não suporta o elemento de vídeo.
        </video>

    </body>
    </html>

---

# Desmontando o Código

## Análise do `audio.html`

### `<audio controls>`

Cria o player de áudio e exibe os controles de reprodução.

Sem `controls`, o navegador não apresenta os controles nativos. O áudio ainda pode ser reproduzido por outros meios, mas o usuário não terá os botões do player.

### `<source src="recursos/horse.mp3" type="audio/mpeg">`

Define o arquivo de áudio e seu tipo MIME.

O uso de `<source>` permite declarar várias fontes em formatos diferentes, aumentando as possibilidades de compatibilidade.

Exemplo:

    <audio controls>
        <source src="recursos/musica.mp3" type="audio/mpeg">
        <source src="recursos/musica.ogg" type="audio/ogg">
        Seu navegador não suporta o elemento de áudio.
    </audio>

O navegador tentará utilizar uma fonte compatível.

---

## Análise do `imagens.html`

### `<figure>` e `<figcaption>`

Agrupam uma imagem e sua legenda de forma semântica.

### `srcset`

Oferece diferentes versões da imagem.

### `sizes`

Informa ao navegador a largura esperada da imagem no layout.

### `width` e `height`

Informam as dimensões da imagem. É importante que os valores correspondam à proporção real da imagem para evitar distorções.

---

## Análise do `video.html`

### `<video width="320" height="240" controls>`

- `video`: cria o player de vídeo.
- `width`: define a largura.
- `height`: define a altura.
- `controls`: exibe os controles de reprodução.

Definir dimensões adequadas ajuda o navegador a reservar espaço para o vídeo antes de ele terminar de carregar.

---

# Passo a Passo: Organizando as Mídias no Projeto

## 1. Criar a estrutura de pastas

Crie uma pasta principal para o projeto e, dentro dela, uma pasta chamada `recursos`.

## 2. Adicionar os arquivos de mídia

Coloque os arquivos nas seguintes localizações:

- `recursos/horse.mp3`
- `recursos/pizza_sm.jpg`
- `recursos/pizza_md.jpg`
- `recursos/pizza_lg.jpg`
- `recursos/movie.mp4`

## 3. Criar os documentos HTML

Na raiz da pasta principal, crie:

- `audio.html`
- `imagens.html`
- `video.html`

## 4. Validar os caminhos

Confira se os caminhos utilizados em `src` e `srcset` correspondem aos nomes e às localizações reais dos arquivos.

### Estrutura de Pastas

    projeto-multimidia/
    |
    |-- audio.html
    |-- imagens.html
    |-- video.html
    |
    |-- recursos/
        |-- horse.mp3
        |-- pizza_sm.jpg
        |-- pizza_md.jpg
        |-- pizza_lg.jpg
        |-- movie.mp4

---

# Tabelas Comparativas

## Tabela 1: Tags de Mídia em HTML5

| Tag | Função | Requer fechamento? | Conteúdo principal |
|---|---|---|---|
| `<audio>` | Player de áudio | Sim | Fontes de mídia e conteúdo alternativo |
| `<video>` | Player de vídeo | Sim | Fontes de mídia e conteúdo alternativo |
| `<source>` | Especifica uma fonte de mídia | Não | Atributos como `src` e `type` |
| `<figure>` | Agrupa conteúdo independente | Sim | Imagens, gráficos e legendas |
| `<figcaption>` | Define uma legenda | Sim | Texto descritivo |

---

## Tabela 2: Atributos de Mídia

| Atributo | Tipo | Função |
|---|---|---|
| `controls` | Booleano | Exibe os controles nativos |
| `autoplay` | Booleano | Solicita a reprodução automática |
| `loop` | Booleano | Reinicia a mídia ao terminar |
| `muted` | Booleano | Inicia a mídia sem som |
| `poster` | URL | Define uma imagem de capa para o vídeo |
| `width` | Numérico | Define a largura |
| `height` | Numérico | Define a altura |
| `src` | URL | Define o caminho de um recurso |
| `srcset` | Lista de fontes | Disponibiliza diferentes versões de uma imagem |
| `sizes` | Lista de condições e larguras | Informa a largura esperada da imagem no layout |
| `type` | Tipo MIME | Informa o formato da mídia |

---

## Tabela 3: Formatos e Tipos MIME Comuns

| Mídia | Extensão | Valor de `type` |
|---|---|---|
| Áudio | `.mp3` | `audio/mpeg` |
| Áudio | `.ogg` | `audio/ogg` |
| Áudio | `.wav` | `audio/wav` |
| Vídeo | `.mp4` | `video/mp4` |
| Vídeo | `.webm` | `video/webm` |

A reprodução depende do formato, dos codecs e do suporte oferecido pelo navegador.

---

# Aprofundamento e Boas Práticas

## Política de Reprodução Automática (`autoplay`)

Navegadores modernos normalmente restringem a reprodução automática de mídias com som para evitar experiências desagradáveis.

Para vídeos de fundo, é comum utilizar `autoplay`, `muted` e `loop`.

Exemplo:

    <video autoplay muted loop playsinline>
        <source src="recursos/banner.mp4" type="video/mp4">
    </video>

- `autoplay`: solicita o início automático.
- `muted`: inicia sem som.
- `loop`: reinicia o vídeo ao terminar.
- `playsinline`: permite a reprodução dentro da página em navegadores que oferecem suporte.

Mesmo com esses atributos, a reprodução automática pode depender das políticas do navegador e das configurações do dispositivo.

---

## O Atributo `poster` para Vídeos

O atributo `poster` define uma imagem de capa que pode ser exibida antes da reprodução do vídeo.

Exemplo:

    <video controls poster="recursos/capa-video.jpg">
        <source src="recursos/movie.mp4" type="video/mp4">
        Seu navegador não suporta o elemento de vídeo.
    </video>

A imagem de capa ajuda o usuário a identificar o conteúdo antes de iniciar a reprodução.

---

## Acessibilidade em Mídias

Para tornar as mídias mais acessíveis, considere as seguintes práticas:

- Utilize textos alternativos descritivos nas imagens.
- Adicione legendas aos vídeos quando necessário.
- Forneça transcrições para conteúdos de áudio quando apropriado.
- Utilize controles de reprodução acessíveis.
- Evite iniciar áudios inesperadamente.

Exemplo de vídeo com arquivo de legendas:

    <video controls>
        <source src="recursos/movie.mp4" type="video/mp4">

        <track
            src="recursos/legendas.vtt"
            kind="captions"
            srclang="pt-BR"
            label="Português"
            default
        >

        Seu navegador não suporta o elemento de vídeo.
    </video>

O arquivo `legendas.vtt` deve existir no caminho indicado e seguir o formato WebVTT.

---

# Guia Rápido de Memorização

## Áudio com Controles

    <audio controls>
        <source src="som.mp3" type="audio/mpeg">
    </audio>

## Vídeo com Controles

    <video width="320" height="240" controls>
        <source src="video.mp4" type="video/mp4">
    </video>

## Imagem com Legenda

    <figure>
        <img src="foto.jpg" alt="Descrição da imagem">
        <figcaption>Legenda da imagem</figcaption>
    </figure>

## Imagem Responsiva

    <img
        src="p.jpg"
        srcset="p.jpg 680w, g.jpg 1920w"
        sizes="(max-width: 700px) 100vw, 700px"
        alt="Descrição da imagem"
    >

---

# Resumo Relâmpago

1. O HTML5 oferece suporte nativo a áudio e vídeo nos navegadores modernos.
2. A tag `<audio>` incorpora um player de áudio.
3. A tag `<video>` incorpora um player de vídeo.
4. O atributo `controls` exibe os controles de reprodução.
5. A tag `<source>` define arquivos de mídia e seus tipos.
6. O conteúdo alternativo pode ajudar usuários com navegadores que não suportam o elemento.
7. A tag `<figure>` agrupa um conteúdo independente.
8. A tag `<figcaption>` define a legenda associada ao conteúdo.
9. O atributo `srcset` disponibiliza diferentes versões de uma imagem.
10. O atributo `sizes` informa a largura esperada da imagem no layout.
11. O navegador escolhe uma imagem considerando as fontes disponíveis e características do dispositivo.
12. O atributo `poster` permite definir uma imagem de capa para vídeos.
13. Os atributos `autoplay`, `muted`, `loop` e `playsinline` podem ser utilizados em vídeos de reprodução automática.
14. A acessibilidade pode ser melhorada com textos alternativos, legendas e transcrições.

---

# Mapa Mental

## Mídias na Web

### Áudio
- `<audio>`
- `<source>`
- `controls`
- `audio/mpeg`

### Vídeo
- `<video>`
- `<source>`
- `controls`
- `autoplay`
- `muted`
- `loop`
- `poster`

### Imagens Semânticas
- `<figure>`
- `<figcaption>`
- `alt`

### Imagens Responsivas
- `src`
- `srcset`
- `sizes`
- `width`
- `height`

### Acessibilidade
- Textos alternativos
- Legendas
- Transcrições
- Controles acessíveis

---

# Conclusão

Nesta aula, aprendi a incorporar mídias em páginas HTML e a organizar imagens de maneira semântica e responsiva.

Os principais conceitos são:

**`<audio>`** → reprodução de áudio.

**`<video>`** → reprodução de vídeo.

**`<source>`** → definição das fontes de mídia.

**`<figure>`** → agrupamento de conteúdo independente.

**`<figcaption>`** → legenda associada ao conteúdo.

**`srcset`** → disponibilização de diferentes versões de uma imagem.

**`sizes`** → indicação da largura esperada da imagem no layout.

Esses recursos ajudam a criar páginas Web mais completas, organizadas, acessíveis e eficientes.

---

# Tabelas em HTML e Introdução ao CSS (Estilos Internos e Externos)

---

## Visão Geral

Nesta aula, avancei em dois pilares fundamentais do desenvolvimento web: a construção de **tabelas estruturadas** em HTML e os primeiros passos na estilização visual utilizando **CSS (Cascading Style Sheets)**.

Aprendi a criar tabelas completas organizadas semanticamente em cabeçalho (`<thead>`) e corpo (`<tbody>`), compreendendo o uso do atributo `rowspan` para mesclar linhas.

Em seguida, entrei no universo do CSS, entendendo como separar a **estrutura** (HTML) do **design** (CSS). Explorei tanto a aplicação de estilos internos na tag `<style>` quanto a criação de arquivos de estilo externos (`index.css`), utilizando seletores e pseudo-classes para criar uma lista de tarefas interativa sem precisar de JavaScript.

---

## Entendendo o Conceito

### Tabelas e CSS

- **Tabela HTML:** É uma grade bidimensional usada para exibir dados estruturados em linhas e colunas.
- **Analogia:** Funciona como uma planilha do Excel incorporada na página.
- **CSS (Cascading Style Sheets):** É a linguagem de estilos que define as cores, fontes, espaçamentos e layouts de uma página HTML.
- **Analogia:** Se o HTML é a estrutura de uma casa, o CSS é a pintura, a iluminação e a decoração dos cômodos.

### Interação do CSS com o HTML

O CSS funciona com um sistema de **Regra e Seletor**:

1. **Seletor:** Aponta para qual elemento do HTML você quer aplicar a regra.
2. **Bloco de Declaração:** Define as propriedades e valores entre chaves `{}`.

    seletor {
        propriedade: valor;
    }

---

## Conceitos Fundamentais

### Estrutura de Tabelas em HTML

- `<table>`: Container principal da tabela.
- `<thead>`: Agrupa os títulos e o cabeçalho das colunas.
- `<tbody>`: Agrupa o conteúdo principal dos dados da tabela.
- `<tr>` (*Table Row*): Cria uma linha na tabela.
- `<th>` (*Table Header*): Célula de cabeçalho.
- `<td>` (*Table Data*): Célula comum de dados.
- `rowspan`: Faz uma célula ocupar verticalmente múltiplas linhas.
- `colspan`: Faz uma célula ocupar horizontalmente múltiplas colunas.

### Formas de Incluir CSS na Página

#### 1. CSS Interno

É escrito dentro da tag `<style>` no `<head>` da própria página HTML.

É ideal para testes rápidos ou páginas únicas.

#### 2. CSS Externo

É escrito em um arquivo separado `.css` e vinculado ao HTML através da tag:

    <link rel="stylesheet" href="index.css">

É uma forma mais organizada de trabalhar, principalmente quando várias páginas utilizam os mesmos estilos.

---

## Seletores e Pseudo-classes Utilizados

### Seletor Universal (`*`)

Seleciona absolutamente todos os elementos da página.

    * {
        font-family: sans-serif;
    }

### Seletor de Classe (`.nome-da-classe`)

Aplica estilos aos elementos que possuem determinada classe.

    .destaque {
        color: #b73011;
    }

No HTML:

    <p class="destaque">Texto destacado.</p>

### Pseudo-elemento `::marker`

Estiliza diretamente os marcadores visuais de listas `<li>`.

    li::marker {
        color: #1a6868;
    }

### Pseudo-classe `:checked`

Aplica estilos aos elementos de formulário quando estão marcados.

    input[type="checkbox"]:checked {
        /* estilo */
    }

### Combinador `+`

Seleciona o elemento irmão que aparece imediatamente depois do elemento selecionado.

    input:checked + p {
        text-decoration: line-through;
    }

### Combinador `>`

Seleciona apenas os filhos diretos de um elemento.

    li > p {
        color: black;
    }

### Regra `!important`

Força uma propriedade CSS a possuir prioridade maior sobre outras regras.

    color: black !important;

O uso excessivo de `!important` não é recomendado em projetos profissionais.

---

# Código / Exemplos Práticos

## Arquivo 1: `quintoarquivo.html`

### Tabela com Mesclagem

    <!DOCTYPE html>
    <html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <title>Atividade 5 - Tabela de Músicas</title>
    </head>
    <body>
        <h1>Tabela de Músicas e Artistas</h1>

        <table border="1">
            <thead>
                <tr>
                    <th>Artista</th>
                    <th>Imagem</th>
                    <th>Título</th>
                    <th>Vídeo</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>Red Hot Chili Peppers</td>
                    <td><img src="recursos/rock_a.jpeg" alt="Red Hot Chili Peppers"></td>
                    <td>Dark Necessities</td>
                    <td>
                        <a href="https://www.youtube.com/watch?v=Q0oIoR9mLwc" target="_blank">
                            Ouça agora
                        </a>
                    </td>
                </tr>

                <tr>
                    <td rowspan="3">Alanis Morissette</td>
                    <td rowspan="3">
                        <img src="recursos/rock_b.jpeg" alt="Alanis Morissette">
                    </td>
                    <td>You Oughta Know</td>
                    <td>
                        <a href="https://www.youtube.com/watch?v=NPcyTyilmYY" target="_blank">
                            Ouça agora
                        </a>
                    </td>
                </tr>

                <tr>
                    <td>Ironic (Clipe Oficial)</td>
                    <td>
                        <a href="https://www.youtube.com/watch?v=Jne9t8sHpUc" target="_blank">
                            Ouça agora
                        </a>
                    </td>
                </tr>

                <tr>
                    <td>Ironic (Ao Vivo)</td>
                    <td>
                        <a href="https://www.youtube.com/watch?v=5w6lAUzZoh0" target="_blank">
                            Ouça agora
                        </a>
                    </td>
                </tr>

                <tr>
                    <td>Supercombo</td>
                    <td>
                        <img src="recursos/rock_c.jpeg" alt="Banda Supercombo">
                    </td>
                    <td>Piloto Automático</td>
                    <td>
                        <a href="https://www.youtube.com/watch?v=YW4-V0xQkTg" target="_blank">
                            Ouça agora
                        </a>
                    </td>
                </tr>
            </tbody>
        </table>
    </body>
    </html>

---

## Arquivo 2: `basico.html`

### Primeiros Passos com CSS Interno

    <!DOCTYPE html>
    <html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <title>Atividade HTML e CSS - Estilo Interno</title>

        <style>
            /* Bloco de CSS Interno */

            /* Definindo a classe CSS 'destaque' */
            .destaque {
                color: #b73011;
                font-family: Arial, Helvetica, sans-serif;
            }
        </style>
    </head>

    <body>
        <p>Parágrafo sem estilo.</p>

        <p class="destaque">
            Parágrafo com estilo personalizado aplicado via classe CSS.
        </p>
    </body>
    </html>

---

## Arquivo 3: `receitadebolo.html`

### Integração com CSS Externo

    <!DOCTYPE html>
    <html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <title>Receita de Bolo de Fubá Interativa</title>

        <link rel="stylesheet" href="index.css">
    </head>

    <body>
        <h1>Receita</h1>
        <h2>Bolo de Fubá</h2>

        <h3>Ingredientes</h3>

        <ul style="list-style: none;">
            <li>
                <input type="checkbox">
                <p>3 ovos inteiros</p>
            </li>

            <li>
                <input type="checkbox">
                <p>2 xícaras (chá) de açúcar</p>
            </li>

            <li>
                <input type="checkbox">
                <p>3 colheres (sopa) de farinha de trigo</p>
            </li>

            <li>
                <input type="checkbox">
                <p>1/2 copo (americano) de óleo</p>
            </li>

            <li>
                <input type="checkbox">
                <p>1 copo (americano) de leite</p>
            </li>

            <li>
                <input type="checkbox">
                <p>1 colher (sopa) de fermento em pó</p>
            </li>
        </ul>

        <h3>Modo de Preparo</h3>

        <ol>
            <li>
                <input type="checkbox">
                <p>
                    Em um liquidificador, adicione os ovos, o açúcar, o fubá,
                    a farinha de trigo, o óleo, o leite e o fermento em pó,
                    depois bata até a massa ficar lisa e homogênea.
                </p>
            </li>

            <li>
                <input type="checkbox">
                <p>
                    Despeje a massa em uma forma untada e polvilhada.
                </p>
            </li>

            <li style="color: red;">
                <input type="checkbox">
                <p>
                    Leve para assar em forno médio (180ºC) preaquecido por 40 minutos.
                </p>
            </li>
        </ol>
    </body>
    </html>

---

## Arquivo 4: `index.css`

### Estilos Externos

    /* Aplicar a mesma família de fontes para todos os elementos da página */
    * {
        font-family: sans-serif;
    }

    /* Estiliza os títulos principais */
    h1 {
        color: #12787c;
    }

    /* Estiliza os títulos h3 */
    h3 {
        color: #1a6868;
    }

    /* Customiza os marcadores de lista numerada */
    li::marker {
        color: #1a6868;
        font-weight: bold;
        font-style: italic;
    }

    /* Define o espaçamento entre linhas da lista */
    li {
        line-height: 30px;
    }

    /* Coloca checkbox e parágrafo lado a lado */
    li > input[type="checkbox"],
    li > p {
        display: inline;
    }

    /* Define a cor dos parágrafos dentro de li */
    li > p {
        color: black !important;
    }

    /* Quando o checkbox estiver marcado,
       o parágrafo seguinte recebe um risco */
    input[type="checkbox"]:checked + p {
        text-decoration: line-through;
    }

---

# Desmontando o Código

## Análise de `quintoarquivo.html`

### Mesclagem com `rowspan`

    <td rowspan="3">Alanis Morissette</td>

O atributo `rowspan="3"` faz com que essa célula ocupe verticalmente **3 linhas da tabela**.

Por causa disso, nas duas linhas seguintes não devemos criar novamente a célula do artista.

O mesmo acontece com a imagem:

    <td rowspan="3">
        <img src="recursos/rock_b.jpeg" alt="Alanis Morissette">
    </td>

A célula da imagem também ocupará as três linhas.

---

## Análise de `basico.html`

### Sintaxe da Classe CSS

    .destaque {
        color: #b73011;
        font-family: Arial, Helvetica, sans-serif;
    }

O ponto `.` antes de `destaque` indica que estamos criando um **seletor de classe**.

No HTML:

    <p class="destaque">
        Parágrafo com estilo personalizado.
    </p>

Qualquer elemento que possuir `class="destaque"` receberá essas propriedades.

---

## Análise do Conjunto `receitadebolo.html` + `index.css`

### Conexão entre HTML e CSS

    <link rel="stylesheet" href="index.css">

Essa linha faz a ligação entre o arquivo HTML e o arquivo CSS externo.

- `rel="stylesheet"` indica que o arquivo é uma folha de estilos.
- `href="index.css"` informa o caminho do arquivo CSS.

### `display: inline`

Por padrão, a tag `<p>` é um elemento de bloco.

Ao utilizar:

    li > p {
        display: inline;
    }

O parágrafo pode ficar na mesma linha do checkbox.

### `input[type="checkbox"]:checked + p`

Esse seletor possui quatro partes:

- `input[type="checkbox"]`: seleciona os inputs que são checkbox.
- `:checked`: seleciona somente quando o checkbox está marcado.
- `+`: procura o irmão que aparece imediatamente depois.
- `p`: seleciona o parágrafo.

Então:

    input[type="checkbox"]:checked + p {
        text-decoration: line-through;
    }

Quando o checkbox é marcado, o texto do `<p>` seguinte fica riscado.

---

# Passo a Passo

## Como Construir uma Tabela com Células Mescladas (`rowspan`)

### 1. Definir a estrutura padrão

Abra a tag `<table>` e coloque dentro dela o `<thead>` e o `<tbody>`.

### 2. Criar o cabeçalho

Utilize `<tr>` para criar a linha e `<th>` para os títulos das colunas.

Exemplo:

    <thead>
        <tr>
            <th>Artista</th>
            <th>Imagem</th>
            <th>Título</th>
            <th>Vídeo</th>
        </tr>
    </thead>

### 3. Criar o corpo da tabela

Utilize `<tbody>` para organizar os dados.

### 4. Identificar informações repetidas

Verifique se uma mesma informação aparece em várias linhas consecutivas.

Por exemplo:

    Alanis Morissette

aparece em três músicas diferentes.

### 5. Utilizar `rowspan`

Na primeira ocorrência, utilize:

    <td rowspan="3">Alanis Morissette</td>

### 6. Remover as células repetidas

Nas duas linhas seguintes, não coloque novamente a célula do artista.

Isso permite que a primeira célula ocupe as três linhas corretamente.

---

# Tabelas Comparativas

## Tabela 1: Tags de Estruturação de Tabelas HTML

| Tag | Nome | Função | Estilo Padrão |
|---|---|---|---|
| `<table>` | Tabela | Container da grade | Elemento de bloco |
| `<thead>` | Cabeçalho | Envolve as linhas de cabeçalho | Sem estilo visual obrigatório |
| `<tbody>` | Corpo | Envolve o conteúdo dos dados | Sem estilo visual obrigatório |
| `<tr>` | Linha (*Row*) | Define uma linha | Organiza as células horizontalmente |
| `<th>` | Célula de Cabeçalho | Identifica a coluna | Negrito e centralizado por padrão |
| `<td>` | Célula de Dados | Insere a informação | Texto normal |

---

## Tabela 2: Formas de Aplicação de CSS

| Método | Como é feito? | Vantagens | Desvantagens |
|---|---|---|---|
| **Inline** | `style="..."` na tag HTML | Prático para testes rápidos | Polui o HTML e dificulta a manutenção |
| **Interno** | `<style>` no `<head>` | Não precisa de arquivo extra | Vale apenas para aquela página |
| **Externo** | Arquivo `.css` separado via `<link>` | Reutilizável em todo o site | Requer um arquivo separado |

---

## Tabela 3: Combinadores e Seletores CSS Utilizados

| Seletor / Combinador | Exemplo | O que ele seleciona? |
|---|---|---|
| **Seletor Universal** | `*` | Todos os elementos do documento |
| **Seletor de Classe** | `.destaque` | Elementos que possuem determinada classe |
| **Seletor de Atributo** | `input[type="checkbox"]` | Inputs especificamente do tipo checkbox |
| **Filho Direto (`>`)** | `li > p` | Apenas o `<p>` que é filho direto de `<li>` |
| **Irmão Adjacente (`+`)** | `input:checked + p` | O `<p>` imediatamente após um checkbox marcado |
| **Pseudo-elemento (`::marker`)** | `li::marker` | O marcador visual da lista |
| **Pseudo-classe (`:checked`)** | `input:checked` | Elemento de formulário marcado |

---

# Erros Comuns e Cuidados

## 1. Esquecer de abrir o `<body>`

### Incorreto

    <head>
        ...
    </head>

    <table>
        ...
    </table>

### Correto

    <head>
        ...
    </head>

    <body>
        <table>
            ...
        </table>
    </body>

Todo conteúdo visível da página deve ficar dentro do `<body>`.

---

## 2. Escrever tags e atributos colados

### Incorreto

    <tdrowspan="3">

    <inputtype="checkbox">

    <ulstyle="...">

### Correto

    <td rowspan="3">

    <input type="checkbox">

    <ul style="...">

É necessário colocar um espaço entre o nome da tag e seus atributos.

---

## 3. Não compensar o `rowspan`

Se colocar:

    <td rowspan="3">Alanis Morissette</td>

essa célula ocupará três linhas.

Por isso, nas duas linhas seguintes não devemos criar novamente uma célula para o artista.

Caso isso seja feito, a tabela ficará desalinhada.

---

## 4. Uso de acentos e caracteres especiais em nomes de arquivos

É recomendado evitar acentos e caracteres especiais em nomes de arquivos.

### Evite

    básico.html

### Prefira

    basico.html

Isso ajuda a evitar problemas de compatibilidade, principalmente em servidores Linux.

---

# Aprofundamento e Boas Práticas

## O Perigo do `!important`

No arquivo `index.css`, utilizamos:

    color: black !important;

O `!important` força a declaração a possuir uma prioridade muito alta na cascata do CSS.

Em projetos profissionais, evite abusar desse recurso.

O uso excessivo pode dificultar a manutenção do código e tornar mais complicado substituir estilos posteriormente.

---

## Bordas em Tabelas via CSS

No exemplo original foi utilizado:

    <table border="1">

Essa forma é considerada antiga para estilização.

Uma abordagem moderna é utilizar CSS:

    table, th, td {
        border: 1px solid #ccc;
        border-collapse: collapse;
    }

### `border`

Define a borda dos elementos.

### `border-collapse`

Une as bordas das células, evitando espaços duplos entre elas.

---

# Guia Rápido de Memorização

- **Tabela básica:** `<table>` → `<thead>` → `<tbody>`
- **Linha:** `<tr>`
- **Cabeçalho:** `<th>`
- **Dado:** `<td>`
- **Mesclar linhas verticalmente:** `rowspan="3"`
- **Mesclar colunas horizontalmente:** `colspan="3"`
- **CSS interno:** `<style>...</style>`
- **CSS externo:** `<link rel="stylesheet" href="index.css">`
- **Seletor universal:** `*`
- **Seletor de classe:** `.nome-classe`
- **Filho direto:** `>`
- **Irmão adjacente:** `+`
- **Checkbox marcado:** `:checked`
- **Marcador da lista:** `::marker`
- **Texto riscado:** `text-decoration: line-through`
- **Elementos na mesma linha:** `display: inline`

---

# Resumo Relâmpago

1. Tabelas HTML organizam dados em linhas e colunas.
2. A tag `<table>` cria a tabela.
3. A tag `<thead>` organiza o cabeçalho.
4. A tag `<tbody>` organiza o conteúdo principal.
5. A tag `<tr>` representa uma linha.
6. A tag `<th>` representa uma célula de cabeçalho.
7. A tag `<td>` representa uma célula de dados.
8. O atributo `rowspan` permite mesclar células verticalmente.
9. O atributo `colspan` permite mesclar células horizontalmente.
10. CSS é a linguagem utilizada para definir a aparência das páginas HTML.
11. CSS interno é escrito dentro da tag `<style>`.
12. CSS externo é colocado em um arquivo `.css`.
13. A tag `<link rel="stylesheet" href="index.css">` conecta o HTML ao CSS externo.
14. O seletor universal `*` seleciona todos os elementos.
15. O seletor `.nome-classe` seleciona elementos que possuem determinada classe.
16. O pseudo-elemento `::marker` permite estilizar os marcadores das listas.
17. A pseudo-classe `:checked` identifica elementos marcados.
18. O combinador `>` seleciona filhos diretos.
19. O combinador `+` seleciona o irmão adjacente.
20. `display: inline` permite colocar elementos na mesma linha.
21. `text-decoration: line-through` cria o efeito de texto riscado.
22. `!important` aumenta a prioridade de uma regra CSS e deve ser utilizado com cuidado.
23. É recomendado utilizar CSS para estilizar tabelas em vez de atributos HTML antigos como `border="1"`.

---

# Estrutura dos Arquivos

A organização do projeto pode ficar assim:

    projeto/
    │
    ├── quintoarquivo.html
    ├── basico.html
    ├── receitadebolo.html
    ├── index.css
    │
    └── recursos/
        ├── rock_a.jpeg
        ├── rock_b.jpeg
        └── rock_c.jpeg

## Função de cada arquivo

| Arquivo | Função |
|---|---|
| `quintoarquivo.html` | Criação da tabela de músicas |
| `basico.html` | Exemplo de CSS interno |
| `receitadebolo.html` | Página da receita e lista interativa |
| `index.css` | Estilos externos da receita |
| `recursos/` | Armazena as imagens utilizadas |

---

# Sintaxe Essencial para Memorizar

    <table>                  → Cria uma tabela
    <thead>                  → Cabeçalho
    <tbody>                  → Corpo da tabela
    <tr>                     → Linha
    <th>                     → Célula de cabeçalho
    <td>                     → Célula de dados

    rowspan="3"              → Ocupa 3 linhas
    colspan="3"              → Ocupa 3 colunas

    <style>                  → CSS interno
    <link rel="stylesheet">  → CSS externo

    *                        → Todos os elementos
    .classe                  → Classe CSS
    #id                      → ID CSS
    li > p                   → Filho direto
    input + p                → Irmão adjacente
    :checked                 → Elemento marcado
    ::marker                 → Marcador da lista

    display: inline          → Coloca elementos na mesma linha
    line-through             → Texto riscado
    !important               → Aumenta a prioridade da regra

---

# Conclusão

Nesta aula, aprendi a trabalhar com **tabelas HTML** e com os fundamentos do **CSS**.

As tabelas permitem organizar informações de maneira estruturada, enquanto o CSS permite controlar a aparência dos elementos da página.

Também aprendi a diferença entre **CSS inline, interno e externo**, além de seletores, pseudo-classes e combinadores.

Os principais conceitos estudados foram:

- Tabelas HTML;
- `<table>`;
- `<thead>`;
- `<tbody>`;
- `<tr>`;
- `<th>`;
- `<td>`;
- `rowspan`;
- `colspan`;
- CSS interno;
- CSS externo;
- Seletor universal;
- Seletor de classe;
- Seletores de atributo;
- `::marker`;
- `:checked`;
- Combinador `>`;
- Combinador `+`;
- `display: inline`;
- `text-decoration: line-through`;
- `!important`.

Esses conceitos formam uma base importante para continuar estudando **HTML, CSS e desenvolvimento de páginas Web**.

---

# Layouts Responsivos com Flexbox, Containers e Galeria de Imagens

## Visão Geral
Nesta aula, evoluí a estrutura da página de receita de bolo adicionando elementos de galeria visual e aprendi a utilizar o modelo de layout **Flexbox** no CSS.

Entendi que, até então, o HTML organizava todos os elementos um abaixo do outro (comportamento padrão de elementos em bloco). Com a introdução da estrutura de **Container (Pai)** e **Box (Filhos)** combinada ao `display: flex`, consegui posicionar imagens e cartões lado a lado de forma totalmente alinhada, proporcional e elegante, sem a necessidade de usar técnicas antigas e gambiarras visuais.

---

## Entendendo o Conceito

### CSS Flexbox
* **Conceito simples:** O Flexbox funciona como uma "caixa organizadora elástica". Quando colocamos itens dentro dela, ela calcula e ajusta o espaço entre eles automaticamente, permitindo alinhar coisas lado a lado com facilidade.
* **Definição técnica:** O Flexbox (*Flexible Box Layout Module*) é um modelo de layout unidimensional do CSS3 projetado para distribuir o espaço entre itens em uma interface e alinhar elementos em linhas ou colunas, lidando dinamicamente com o tamanho dos contêineres.
* **Analogia:** Pense em uma prateleira modular. Quando você coloca 3 quadros nessa prateleira e ativa o modo "flexível", a própria prateleira empurra os quadros para que eles fiquem com o mesmo espaço entre si e não fiquem amontoados no canto.

```
┌───────────────────────── CONTAINER (.container) ─────────────────────────┐
│                                                                           │
│  ┌──────────────┐          ┌──────────────┐          ┌──────────────┐     │
│  │  BOX (.box)  │   gap    │  BOX (.box)  │   gap    │  BOX (.box)  │     │
│  │   [Imagem 1] │  (10px)  │   [Imagem 2] │  (10px)  │   [Imagem 3] │     │
│  └──────────────┘          └──────────────┘          └──────────────┘     │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## Conceitos Fundamentais

### A Relação Pai e Filho (Container e Item)
Para o Flexbox funcionar, é obrigatório entender essa hierarquia:
* **Elemento Pai (`.container`):** É a `div` que envolve os itens. É nela que aplicamos o `display: flex`. Ela dita as regras do jogo (como os filhos vão se comportar, se vão ficar em linha, qual o espaçamento entre eles).
* **Elementos Filhos (`.box`):** São os elementos diretamente dentro do pai. Eles obedecem às regras ditadas pelo pai e podem ter propriedades individuais (como ocupar o mesmo tamanho na tela).

### Novas Propriedades CSS Aprendidas
* **`background-color`:** Define a cor de fundo de um elemento (ex: `bisque` no título e `lightblue` nas caixas).
* **`display: flex`:** Liga o "modo flexível" no elemento pai. Por padrão, organiza todos os filhos diretos em uma única linha horizontal.
* **`gap`:** Define o espaço/espaçamento entre os elementos filhos sem precisar usar margens individuais (`margin-right`).
* **`justify-content`:** Controla o alinhamento horizontal dos itens ao longo do eixo principal (ex: `flex-start` alinha todos no início à esquerda).
* **`flex: 1`:** Aplicado nos elementos filhos, faz com que todas as caixas cresçam de forma igualitária para preencher todo o espaço disponível no container.
* **`padding`:** Define o espaçamento interno entre a borda do container e o seu conteúdo.
* **`text-align: center`:** Centraliza o alinhamento de textos e elementos inline dentro da caixa.

---

## Código / Exemplos Práticos

Abaixo estão os arquivos do projeto completamente corrigidos e prontos para execução na pasta nova.

### Arquivo 1: `receitabolo.html`

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Receita de Bolo de Fubá</title>
    <link rel="stylesheet" href="index.css">
</head>
<body>
    <h1>Receita</h1>
    <h2>Bolo de Fubá</h2>

    <!-- Galeria de Imagens com Flexbox -->
    <!-- Classe Pai (Container) -->
    <div class="container">
        <!-- Classes Filhas (Box) -->
        <div class="box">
            <img src="bolo1.jpg" alt="Bolo de Cenoura" width="200">
        </div>
        <div class="box">
            <img src="bolo2.jpg" alt="Bolo com Morango" width="150">
        </div>
        <div class="box">
            <img src="bolo3.jpg" alt="Bolo de Brigadeiro" width="150">
        </div>
    </div>

    <h3>Ingredientes</h3>
    <ul style="list-style: none;">
        <li>
            <input type="checkbox">
            <p>3 ovos inteiros</p>
        </li>
        <li>
            <input type="checkbox">
            <p>2 xícaras (chá) de açúcar</p>
        </li>
        <li>
            <input type="checkbox">
            <p>3 colheres (sopa) de farinha de trigo</p>
        </li>
        <li>
            <input type="checkbox">
            <p>1/2 copo (americano) de óleo</p>
        </li>
        <li>
            <input type="checkbox">
            <p>1 copo (americano) de leite</p>
        </li>
        <li>
            <input type="checkbox">
            <p>1 colher (sopa) de fermento em pó</p>
        </li>
    </ul>

    <h3>Modo de Preparo</h3>
    <ol>
        <li>
            <input type="checkbox">
            <p>Em um liquidificador, adicione os ovos, o açúcar, o fubá, a farinha de trigo, o óleo, o leite e o fermento em pó, depois bata até a massa ficar lisa e homogênea.</p>
        </li>
        <li>
            <input type="checkbox">
            <p>Despeje a massa em uma forma untada e polvilhada.</p>
        </li>
        <li style="color: red;">
            <input type="checkbox">
            <p>Leve para assar em forno médio (180ºC) preaquecido por 40 minutos.</p>
        </li>
    </ol>
</body>
</html>
```

### Arquivo 2: `index.css`

```css
/* Aplicar a mesma fonte para todos os elementos da página */
* {
    font-family: sans-serif;
}

h1 {
    color: #12787c;
    background-color: bisque; /* Fundo suave para o título principal */
}

h3 {
    color: #1a6868;
}

/* Customização dos marcadores de lista numerada */
li::marker {
    color: #1a6868;
    font-weight: bold;
    font-style: italic;
}

li {
    line-height: 30px;
}

/* Efeito de tarefa concluída ao marcar o checkbox */
input[type="checkbox"]:checked + p {
    text-decoration: line-through;
}

/* Garante que o checkbox e o texto fiquem na mesma linha */
li > input[type="checkbox"],
li > p {
    display: inline;
}

/* Força os parágrafos da lista a manterem a cor preta */
li > p {
    color: black !important;
}

/* =================================================== */
/* CONFIGURAÇÕES DO FLEXBOX (GALERIA)                 */
/* =================================================== */

/* Elemento Pai */
.container {
    display: flex;             /* Ativa o modelo Flexbox no container */
    gap: 10px;                 /* Espaço fixo de 10px entre cada div filha */
    justify-content: flex-start; /* Alinha os itens no início (à esquerda) */
}

/* Divs Filhas */
.box {
    flex: 1;                   /* Distribui o espaço igualmente entre as caixas */
    background-color: lightblue;
    padding: 10px;             /* Espaçamento interno da caixa */
    text-align: center;        /* Centraliza o conteúdo (imagens/textos) */
    border: 1px solid #333;    /* Borda fina e escura ao redor */
    width: 100px;
    height: 150px;
}

/* Boa Prática Complementar: Ajusta imagens para não vazarem do box */
.box img {
    max-width: 100%;
    height: auto;
}
```

---

## Desmontando o Código

### Análise da Estrutura HTML (`.container` e `.box`)
* `<div class="container">`: Funciona como o envelope geral da galeria. Sem ele, não ter tínhamos onde aplicar o `display: flex`.
* `<div class="box">`: São as 3 subdivisões individuais. Cada uma guarda uma imagem diferente (`bolo1.jpg`, `bolo2.jpg`, `bolo3.jpg`).

### Análise das Regras CSS de Flexbox
* **`display: flex;`**:
  * **O que faz:** Altera o contexto de renderização da `.container` de Bloco para Flex.
  * **Por que está ali:** É a chave que ativa todos os recursos de alinhamento do Flexbox.
  * **Se for removido:** As três caixas `.box` voltarão a se empilhar verticalmente, ocupando a tela toda de cima para baixo.
* **`gap: 10px;`**:
  * **O que faz:** Aplica uma distância de 10px estritamente entre as caixas filhas.
  * **Por que está ali:** Evita que as bordas das caixas colem umas nas outras.
* **`flex: 1;`**:
  * **O que faz:** É um atalho para `flex-grow: 1`. Diz para o navegador que todas as caixas `.box` têm a mesma importância e devem expandir proporcionalmente para ocupar a largura da tela.
* **`background-color: bisque;` no `h1`**:
  * **O que faz:** Preenche todo o retângulo de fundo do título `<h1>` com uma cor bege/creme clara.

---

## Passo a Passo: Montando a Galeria Flexbox no VS Code

1. **Criar a pasta do projeto:**
   * Crie uma pasta chamada `nova` no seu computador e abra-a dentro do Visual Studio Code (`File > Open Folder`).
2. **Adicionar as imagens:**
   * Baixe ou insira 3 imagens de bolo na pasta `nova` e renomeie-as para `bolo1.jpg`, `bolo2.jpg` e `bolo3.jpg`.
3. **Criar os arquivos de código:**
   * No VS Code, crie o arquivo `receitabolo.html` e o arquivo de estilos `index.css`.
4. **Vincular o CSS no HTML:**
   * Certifique-se de incluir a tag `<link rel="stylesheet" href="index.css">` no `<head>` do arquivo `receitabolo.html`.
5. **Criar a estrutura do Flexbox:**
   * No HTML, envolva as caixas de imagens dentro de `<div class="container">`.
6. **Escrever as regras Flexbox no CSS:**
   * No `index.css`, aplique `display: flex` na `.container` e as propriedades de dimensionamento (`flex: 1`, `padding`, `border`) na `.box`.

---

## Tabelas Comparativas

### Tabela 1: Propriedades do Flex Container (Pai) vs. Flex Items (Filhos)

| Onde se aplica? | Propriedade | Para que serve? | Exemplo no Código |
| :--- | :--- | :--- | :--- |
| **No Pai (`.container`)** | `display: flex` | Liga o modo flexível e coloca os filhos em linha. | `display: flex;` |
| **No Pai (`.container`)** | `gap` | Define o espaçamento entre as caixas filhas. | `gap: 10px;` |
| **No Pai (`.container`)** | `justify-content` | Alinha os filhos no eixo horizontal (início, centro, fim). | `justify-content: flex-start;` |
| **No Filho (`.box`)** | `flex` | Define a capacidade do item crescer e ocupar espaço. | `flex: 1;` |

### Tabela 2: Opções da Propriedade `justify-content`

| Valor | Comportamento Visível |
| :--- | :--- |
| **`flex-start`** | Empurra todas as caixas para o início (esquerda). |
| **`center`** | Centraliza o grupo de caixas no meio da tela. |
| **`flex-end`** | Empurra todas as caixas para o final (direita). |
| **`space-between`** | Cola a primeira caixa na esquerda, a última na direita e divide o resto igualmente. |
| **`space-around`** | Distribui espaços iguais ao redor de cada caixa. |

---

## Erros Comuns e Cuidados

1. **Confundir o nome do arquivo CSS nas anotações:**
   * ❌ **Incorreto:** Criar o código CSS dentro de um arquivo chamado `index.html`.
   * ✔️ **Correto:** O código CSS deve ser salvo no arquivo `index.css` e chamado via tag `<link>` no HTML.
2. **Escrever tags e propriedades CSS grudadas:**
   * ❌ **Incorreto:** `<divclass="container">`, `display:flex;`, `gap:10px;`
   * ✔️ **Correto:** `<div class="container">`, `display: flex;`, `gap: 10px;` (sempre inclua espaços para manter o código legível).
3. **Aplicar `display: flex` no elemento errado:**
   * Se colocar `display: flex` na `.box` (filha) em vez da `.container` (pai), o layout em colunas não funcionará como esperado.
4. **Imagens maiores que a caixa `.box`:**
   * Se as imagens tiverem alta resolução, elas podem ultrapassar os limites da `.box`. A solução é adicionar `.box img { max-width: 100%; }` no CSS.

---

## Aprofundamento e Boas Práticas

### Responsividade com `flex-wrap`
Por padrão, o Flexbox tenta espremer todos os itens em uma única linha (`flex-wrap: nowrap`). Em telas de celular muito pequenas, 3 caixas de 100px podem ficar esmagadas.

Para resolver isso de forma profissional, adicionamos a propriedade `flex-wrap: wrap;` no container. Assim, se a tela for muito estreita, as caixas que não couberem pulam automaticamente para a linha de baixo:

```css
.container {
    display: flex;
    flex-wrap: wrap; /* Permite que os itens pulem de linha em telas pequenas */
    gap: 10px;
}
```

---

## Guia Rápido de Memorização

* **Ativar Flexbox no Pai:** `.container { display: flex; }`
* **Espaço entre Caixas:** `.container { gap: 10px; }`
* **Tamanho Igual para os Filhos:** `.box { flex: 1; }`
* **Cor de Fundo:** `background-color: bisque;`
* **Centralizar Texto na Caixa:** `text-align: center;`
* **Espaçamento Interno:** `padding: 10px;`

---

## Resumo Relâmpago

1. O Flexbox é um modelo de layout unidimensional do CSS que facilita o alinhamento de elementos lado a lado.
2. O elemento pai (`.container`) recebe a regra `display: flex` para ativar o comportamento flexível nos seus filhos.
3. Elementos filhos (`.box`) posicionados dentro de um flex container ficam organizados em linha por padrão.
4. A propriedade `gap: 10px` define o espaçamento exclusivo entre os elementos filhos do container flex.
5. A propriedade `justify-content` alinha horizontalmente os itens dentro do container (ex: `flex-start`, `center`).
6. A regra `flex: 1` aplicada nos itens filhos faz com que todos dividam o espaço disponível igualmente.
7. O atributo `background-color` permite alterar a cor de fundo de cabeçalhos, divs e caixas da página.
8. A propriedade `padding` garante um espaçamento respirável entre as bordas da caixa e seu conteúdo interno.
9. Imagens dentro de caixas flexíveis devem ser limitadas para não estourarem as dimensões da div pai.
10. A vinculação correta do arquivo `index.css` via `<link>` permite estilizar a página sem poluir o código HTML.

---

# Formulários em HTML5: Campos de Entrada, Seleção, Validação e Estilização com Flexbox

---

## Visão Geral

Nesta aula, aprendi a construir e estilizar **formulários interativos em HTML5**, compreendendo a estrutura necessária para coletar dados do usuário de maneira acessível e organizada.

Entendi que os formulários são a principal porta de entrada para a interação do usuário com o sistema (cadastros, logins, pesquisas e envios de informações). Além disso, explorei o funcionamento da **meta tag viewport** para garantir que a página seja responsiva em dispositivos móveis, e utilizei o **CSS Flexbox** para alinhar rótulos (`<label>`) e campos de entrada (`<input>`, `<select>`, `<textarea>`) de forma limpa e padronizada.

---

## Entendendo o Conceito

### Formulário HTML e a Meta Viewport

- **Formulário HTML (`<form>`)**: É um contêiner que agrupa diferentes tipos de controles visuais (caixas de texto, botões de opção, listas suspensas) com o objetivo de capturar dados digitados pelo usuário e prepará-los para envio.
- **Meta Tag Viewport**: É uma instrução inserida no cabeçalho `<head>` da página que ajusta a área de exibição visível do site (*viewport*) ao tamanho real da tela do dispositivo utilizado (smartphone, tablet ou desktop).
- **Analogia**: Pense no formulário como uma **ficha de cadastro impressa em papel**. Cada `<label>` é a pergunta impressa, o `<input>` é a linha em branco para preenchimento, e a **meta viewport** garante que essa folha de papel seja ajustada perfeitamente ao tamanho da prancheta (a tela do celular) sem precisar dobrá-la para conseguir ler.

    ┌─────────────────────────────────────────────────────────┐
    │              DOAÇÃO / ADOÇÃO DE PETS                    │
    ├─────────────────────────────────────────────────────────┤
    │  Nome do doador:   [ Preencha com o nome completo     ] │  <- <input type="text">
    │  Senha de acesso:  [ ••••••                           ] │  <- <input type="password">
    │  E-mail:           [ Digite um e-mail válido          ] │  <- <input type="email">
    │  Idade do Pet:     [ 12 ] meses                         │  <- <input type="number">
    │  Vacinas:          [x] V8  [x] V10  [ ] Antirrábica     │  <- <input type="checkbox">
    │  Castrado:         (•) Sim  ( ) Não                     │  <- <input type="radio">
    │  Espécie:          [ Gato                           ▼ ] │  <- <select>
    │                                                         │
    │        [ ENVIAR FORMULÁRIO ]   [ LIMPAR FORMULÁRIO ]    │  <- <input type="submit/reset">
    └─────────────────────────────────────────────────────────┘

---

## Conceitos Fundamentais

### A Meta Tag Viewport

- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- `name="viewport"`: Avisa ao navegador que a regra se aplica à janela de visualização.
- `width=device-width`: Define que a largura do site deve se adaptar à largura física da tela do aparelho.
- `initial-scale=1.0`: Define o nível de zoom inicial como 100%, evitando renderizações encolhidas.

### Estrutura do Formulário e Rótulos Acessíveis

- `<form>`: Tag pai que envolve todos os campos.
- `<label for="ID_DO_CAMPO">`: Rotula um campo de entrada. O atributo `for` deve corresponder exatamente ao `id` do campo correspondente. Isso melhora a acessibilidade (leitores de tela) e permite que o usuário clique no texto do rótulo para ativar o campo.

### Tipos de Campos de Entrada (`<input>`)

- `type="text"`: Campo simples para texto de linha única.
- `type="password"`: Mascara os caracteres digitados por questões de privacidade.
- `type="email"`: Exige formato de e-mail válido (`usuario@dominio.com`) no momento do envio.
- `type="number"`: Aceita valores numéricos. Permite os atributos `min` (valor mínimo), `max` (valor máximo), `step` (intervalo de incremento) e `value` (valor padrão).
- `type="checkbox"`: Caixa de seleção de **múltipla escolha** (o usuário pode marcar zero, um ou vários itens).
- `type="radio"`: Botão de escolha **única** (exclusiva). Todos os botões de rádio do mesmo grupo devem possuir o mesmo atributo `name`.
- `type="submit"`: Botão que envia os dados do formulário.
- `type="reset"`: Botão que limpa todos os campos, retornando-os aos valores iniciais.

### Elementos Seletores e Caixas de Texto

- `<select>` e `<option>`: Criam uma caixa de seleção suspensa (*dropdown*).
- Atributo `multiple`: Permite selecionar mais de uma opção pressionando `Ctrl` ou `Shift`.
- Atributo `size`: Define quantas opções ficam visíveis na tela sem precisar abrir o menu.
- `<optgroup>`: Agrupa opções relacionadas sob um título descritivo dentro da lista.
- `<textarea>`: Caixa de texto de múltiplas linhas para mensagens longas ou observações.

---

## Código / Exemplos Práticos

Abaixo estão os arquivos do projeto com a sintaxe corrigida, prontos para utilização na pasta `formulario`.

### Arquivo 1: `formulario.html`

    <!DOCTYPE html>
    <html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Formulário de Doação e Adoção de Pets</title>
        <link rel="stylesheet" href="form.css">
    </head>
    <body>

        <form>
            <h1>Doação/Adoção de Pets</h1>

            <div>
                <label for="nome">Nome do doador/tutor</label>
                <input type="text" id="nome" name="nome" placeholder="Preencha com o nome completo" required>
            </div>

            <div>
                <label for="pwd">Senha de acesso</label>
                <input type="password" id="pwd" name="pwd" placeholder="Senha com 6 dígitos" required>
            </div>

            <div>
                <label for="email">E-mail</label>
                <input type="email" id="email" name="email" placeholder="Digite um e-mail válido" required>
            </div>

            <div>
                <label for="idade">Idade do Pet (Em meses)</label>
                <input type="number" id="idade" name="idade" min="0" max="54" step="6" value="0">
            </div>

            <div>
                <label>Vacinas:</label>
                <label><input type="checkbox" name="vacina" value="v8" checked> V8</label>
                <label><input type="checkbox" name="vacina" value="v10" checked> V10</label>
                <label><input type="checkbox" name="vacina" value="giardia" checked> Giárdia</label>
                <label><input type="checkbox" name="vacina" value="gripe" checked> Gripe</label>
                <label><input type="checkbox" name="vacina" value="anti-rabica" checked> Antirrábica</label>
            </div>

            <div>
                <label>Castrado:</label>
                <label><input type="radio" name="castracao" value="sim" checked> Sim</label>
                <label><input type="radio" name="castracao" value="nao"> Não</label>
            </div>

            <div>
                <label for="tipo">Tipo de solicitação</label>
                <select id="tipo" name="tipo">
                    <option value="doacao">Doação</option>
                    <option value="adocao">Adoção</option>
                </select>
            </div>

            <div>
                <label for="especie">Espécie</label>
                <select id="especie" name="especie" multiple size="4">
                    <option value="" disabled selected>-- Selecione um ou mais --</option>
                    <optgroup label="Mamíferos">
                        <option value="cao">Cão</option>
                        <option value="gato">Gato</option>
                        <option value="hamster" disabled>Hamster (Indisponível)</option>
                    </optgroup>
                </select>
            </div>

            <div>
                <label for="observacoes">Observações</label>
                <textarea id="observacoes" name="observacoes" rows="4" placeholder="Escreva aqui detalhes sobre o pet..."></textarea>
            </div>

            <div class="botoes">
                <input type="submit" value="Enviar Formulário">
                <input type="reset" value="Limpar Formulário">
            </div>
        </form>

    </body>
    </html>

---

### Arquivo 2: `form.css`

    /* Seletor Universal - aplica a família de fontes para todos os elementos */
    * {
        font-family: Arial, Helvetica, sans-serif;
        box-sizing: border-box;
    }

    /* Configuração de largura e centralização do formulário */
    form {
        width: 90%;          /* O formulário ocupa 90% da largura em telas pequenas */
        max-width: 500px;    /* Define a largura máxima em telas grandes */
        margin: 20px auto;   /* Centraliza o formulário horizontalmente na tela */
        padding: 20px;
        border: 1px solid #ccc;
        border-radius: 8px;
    }

    /* Estrutura das linhas do formulário usando Flexbox */
    div {
        margin-bottom: 20px;            /* Espaço abaixo de cada grupo de campo */
        display: flex;                   /* Ativa o Flexbox */
        justify-content: space-between;  /* Distribui os elementos nas extremidades */
        align-items: center;             /* Alinha verticalmente pelo centro */
        gap: 10px;                       /* Espaçamento interno entre rótulo e campo */
    }

    /* Padronização do tamanho de fonte de todos os controles */
    label, input, select, textarea, button {
        font-size: 14px;
        line-height: 1.5;
    }

    /* Estilização dos Rótulos (Labels) */
    label {
        text-align: right;   /* Alinha o texto do rótulo à direita */
        width: 30%;          /* O rótulo ocupa 30% da largura da linha */
        margin-right: 2%;    /* Espaço de margem entre o rótulo e o campo */
    }

    /* Os campos de entrada crescem para ocupar o restante da linha */
    input[type="text"],
    input[type="password"],
    input[type="email"],
    input[type="number"],
    select,
    textarea {
        flex: 1;             /* Ocupa o espaço restante disponível no flex container */
        padding: 6px;
    }

    /* Ajuste específico para a linha de botões no final do formulário */
    div.botoes {
        justify-content: center;
        gap: 15px;
    }

    input[type="submit"],
    input[type="reset"] {
        cursor: pointer;
        padding: 8px 16px;
    }

---

## Desmontando o Código

### Análise do `formulario.html`

- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`: Ajusta a renderização da página em telas de celular.
- `<input type="number" min="0" max="54" step="6" value="0">`:
  - `min="0"`: Define o valor mínimo como zero.
  - `max="54"`: Limita a idade máxima a 54 meses (4 anos e meio).
  - `step="6"`: Define incrementos de seis meses nas setinhas do campo.
- `<input type="radio" name="castracao" value="sim">`: O atributo `name="castracao"` compartilhado garante que apenas uma opção do grupo seja selecionada por vez.
- `<optgroup label="Mamíferos">`: Organiza as opções em categorias dentro do menu suspenso `<select>`.
- `disabled` na `<option value="hamster">`: Desabilita a opção, impedindo que o usuário a selecione.

### Análise do `form.css`

- `form { width: 90%; max-width: 500px; margin: 20px auto; }`: Técnica de **layout responsivo**. O formulário ocupa 90% da largura disponível, respeitando uma largura máxima de 500 pixels, e fica centralizado.
- `div { display: flex; justify-content: space-between; align-items: center; }`: Transforma cada grupo de campos em um contêiner flexível horizontal, permitindo posicionar rótulo e campo lado a lado.
- `flex: 1`: Faz os campos de texto expandirem para ocupar o espaço disponível no contêiner flexível.

---

## Passo a Passo: Criando o Formulário no VS Code

### 1. Criar a pasta e abrir no editor

- Crie uma pasta chamada `formulario` no computador.
- Abra-a no Visual Studio Code utilizando **File > Open Folder**.

### 2. Criar os arquivos

No painel esquerdo do VS Code, crie os arquivos:

- `formulario.html`
- `form.css`

### 3. Estruturar a tag `<head>`

- Adicione a declaração `<!DOCTYPE html>`.
- Especifique a linguagem com `<html lang="pt-BR">`.
- Insira a **meta viewport**.
- Adicione a tag `<link rel="stylesheet" href="form.css">`.

### 4. Adicionar os grupos de campos

Para cada campo de entrada, crie uma `<div>` contendo a tag `<label>` e a tag de entrada correspondente (`<input>`, `<select>` ou `<textarea>`).

### 5. Estilizar e testar

Abra o arquivo `formulario.html` no navegador e teste as validações nativas, como tentar enviar um e-mail sem o `@` ou tentar enviar o formulário sem preencher os campos `required`.

---

## Tabelas Comparativas

### Tabela 1: Tipos de Inputs e suas Aplicações

| **Tipo (`type`)** | **Descrição e Comportamento** | **Validação Nativa do Navegador** |
|---|---|---|
| `text` | Entrada de texto simples de linha única. | Nenhuma validação de formato específica. |
| `password` | Mascara os caracteres digitados. | Oculta visualmente a digitação. |
| `email` | Entrada destinada a endereços de e-mail. | Valida o formato do endereço de e-mail. |
| `number` | Entrada destinada a valores numéricos. | Permite validações com `min`, `max` e `step`. |
| `checkbox` | Caixa de seleção individual ou múltipla. | Pode usar `checked` para iniciar marcada. |
| `radio` | Botão de seleção exclusiva em um grupo. | Apenas um botão do mesmo grupo `name` pode ficar selecionado. |
| `submit` | Botão de envio dos dados do formulário. | Inicia o envio do `<form>`. |
| `reset` | Botão de restauração do formulário. | Restaura os campos aos valores iniciais. |

### Tabela 2: Checkbox vs. Radio Button

| **Característica** | **Checkbox (`type="checkbox"`)** | **Radio Button (`type="radio"`)** |
|---|---|---|
| **Tipo de Escolha** | Múltipla escolha: pode selecionar vários. | Escolha única: exclusiva dentro do grupo. |
| **Agrupamento** | O atributo `name` pode ser compartilhado entre opções. | Os botões precisam compartilhar o mesmo `name` para formar um grupo. |
| **Desmarcação** | O usuário pode clicar novamente para desmarcar. | A seleção é alterada ao escolher outro radio do mesmo grupo. |

---

## Erros Comuns e Cuidados

### 1. Sintaxe Incorreta na Meta Tag Viewport

**Incorreto:**

    <meta name="viewport" content="=width=device=width, initial-scale=1.0">

**Correto:**

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

### 2. Marcar Múltiplos Botões Radio do Mesmo Grupo com `checked`

- **Incorreto:** Colocar o atributo `checked` tanto no rádio "Sim" quanto no rádio "Não".
- **Correto:** Apenas um botão de rádio do mesmo grupo deve possuir o atributo `checked` para ser selecionado inicialmente.

### 3. Incompatibilidade de `id` no Rótulo (`<label for="...">`)

**Incorreto:**

    <label for="text">Nome</label>
    <input id="nome">

**Correto:**

    <label for="nome">Nome</label>
    <input id="nome">

O valor do atributo `for` do `<label>` precisa ser exatamente igual ao valor do `id` do campo.

### 4. Redundância de Declaração no CSS

**Incorreto:**

    button {
        margin: 50%;
        margin: 0 auto;
    }

A segunda declaração de `margin` sobrescreve a primeira.

---

## Aprofundamento e Boas Práticas

### Os Atributos `action` e `method` do `<form>`

A tag `<form>` aceita dois atributos importantes para a integração com servidores e back-end:

- `action="processa_dados.php"`: Define para qual URL ou arquivo os dados do formulário serão enviados quando o usuário clicar no botão de envio.
- `method="POST"`: Define o método HTTP utilizado para o envio.

#### GET

Anexa os dados do formulário diretamente à URL. Não é recomendado para senhas ou dados sensíveis, pois os dados podem aparecer no endereço e no histórico do navegador.

#### POST

Envia os dados no corpo da requisição HTTP. É normalmente utilizado para formulários de cadastro e login. Porém, `POST` sozinho não garante segurança; dados sensíveis também exigem HTTPS e tratamento seguro no servidor.

---

## Guia Rápido de Memorização

- **Meta Viewport:** `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- **Campo Obrigatório:** Adicionar o atributo `required` na tag do `<input>`.
- **Texto de Ajuda Interno:** `placeholder="Texto instrucional..."`
- **Grupo de Radio Buttons:** Garantir que todos tenham o mesmo atributo `name`.
- **Flexbox para Linha de Formulário:** `div { display: flex; justify-content: space-between; align-items: center; }`
- **Centralizar Formulário na Tela:** `form { max-width: 500px; margin: 0 auto; }`

---

## Resumo Relâmpago

1. O elemento `<form>` é o contêiner HTML usado para agrupar dados do usuário e prepará-los para envio.
2. A meta tag viewport configura a escala inicial e ajuda a adaptar a página às telas de celulares.
3. A tag `<label for="id">` associa um rótulo de texto a um campo específico, melhorando a acessibilidade.
4. O atributo `required` exige que o campo seja preenchido antes do envio do formulário.
5. `<input type="number">` aceita valores numéricos e pode ser controlado com `min`, `max` e `step`.
6. Checkboxes (`type="checkbox"`) permitem múltipla escolha, enquanto radio buttons (`type="radio"`) permitem escolha única por grupo.
7. Botões de rádio do mesmo grupo precisam ter o mesmo atributo `name` para funcionar com exclusividade mútua.
8. A tag `<select>` cria menus suspensos e aceita o atributo `multiple` para seleção de vários itens.
9. A tag `<textarea>` cria um campo de entrada de texto com suporte a múltiplas linhas.
10. No CSS, o uso do Flexbox permite alinhar rótulos e campos lado a lado de forma organizada e responsiva.

---

# Projeto Biblioteca Senac: Interface Web Integrada, CSS Grid para Calendários e Estrutura de Modais

## 1. Visão Geral

Nesta aula, desenvolvi a estrutura completa de front-end para a landing page da **Biblioteca Senac Tatuapé**.

O objetivo foi construir um portal moderno que agrupa recursos disponíveis, agenda de atividades interativa, sistema de recomendação de livros e agendamento de espaços.

Aprendi a utilizar o **CSS Grid** para criar layouts bidimensionais complexos, como a grade de um calendário com 7 colunas para os dias da semana, e a estruturar um **Modal (janela flutuante/sobreposta)** em HTML e CSS.

A página ficou preparada para receber a lógica dinâmica em JavaScript, que será implementada na próxima etapa.

---

## 2. Entendendo os Conceitos

### Modal e funcionamento do CSS Grid em calendários

#### Conceito simples

- **Modal:** é como uma janela pop-up interna que aparece por cima do site sem recarregar a página. Ele escurece o fundo para chamar a atenção do usuário para um detalhe específico.
- **CSS Grid:** funciona como uma tabela matemática invisível, na qual conseguimos definir exatamente quantas colunas queremos na tela. Por exemplo, 7 colunas para representar os 7 dias da semana em um calendário.

#### Definição técnica

- **Modal:** utiliza posicionamento fixo (`position: fixed`), com coordenadas cobrindo toda a janela (`top: 0`, `left: 0`, `width: 100%` e `height: 100%`) e um `z-index` elevado para se sobrepor à camada do documento.
- **CSS Grid:** habilita o modelo de layout bidimensional através de `display: grid`, organizando os elementos filhos por meio de regras de linhas e colunas, como a função `repeat(7, 1fr)`.

#### Analogia

Pense no Modal como colocar um **cartão impresso de aviso** sobre a página de um livro.

O livro continua lá embaixo, mas sua atenção fica totalmente presa ao cartão sobreposto até que você o feche.

### Representação visual da página

```text
┌─────────────────────────────────────────────────────────────────┐
│ HEADER: Logo + Título + Menu de Navegação Flexbox                │
├─────────────────────────────────────────────────────────────────┤
│ SECTION: Recursos (Lista de Livros, Jogos, Computadores)        │
├─────────────────────────────────────────────────────────────────┤
│ SECTION: Agenda (Grade CSS Grid de 7 Colunas para o Calendário)  │
│ ┌────┬────┬────┬────┬────┬────┬────┐                            │
│ │Dom │Seg │Ter │Qua │Qui │Sex │Sáb │                            │
│ ├────┼────┼────┼────┼────┼────┼────┤                            │
│ │ 01 │ 02 │ 03 │ 04 │ 05 │ 06 │ 07 │                            │
│ └────┴────┴────┴────┴────┴────┴────┘                            │
├─────────────────────────────────────────────────────────────────┤
│ MODAL SOBREPOSTO (position: fixed + z-index: 1000)               │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ [X] Título do Evento                                        │ │
│ │ Data: 15/03/2027                                            │ │
│ │ Descrição do evento detalhado aqui...                       │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Conceitos Fundamentais

### 3.1. Estrutura do Modal em HTML5

Para criar uma caixa de diálogo sobreposta, dividimos a estrutura em duas partes principais:

1. **Container de Fundo (`.modal`):** responsável por cobrir toda a tela com um fundo semitransparente escuro (`background: rgba(0, 0, 0, 0.5)`).

2. **Conteúdo do Modal (`.modal-content`):** é a caixa branca centralizada que contém os dados, o botão de fechar (`<span class="close">&times;</span>`) e os textos dinâmicos.

### 3.2. Configuração de Calendário com CSS Grid

- `display: grid`: ativa o modelo de grade de duas dimensões.
- `grid-template-columns: repeat(7, 1fr)`: cria automaticamente 7 colunas de largura igual. O valor `1fr` representa uma fração do espaço disponível.
- `gap: 5px`: define o espaçamento uniforme entre os dias do calendário.

### 3.3. Preparação para Injeção Dinâmica via JavaScript (IDs de Gancho)

Para permitir que o JavaScript insira eventos e manipule dados futuramente, foram inseridos identificadores únicos (`id`):

| ID | Função |
|---|---|
| `id="calendar"` | Local onde a grade de dias do mês será renderizada. |
| `id="modal-titulo"` | Local onde será preenchido o título do evento. |
| `id="modal-data"` | Local onde será preenchida a data do evento. |
| `id="modal-descricao"` | Local onde será preenchida a descrição do evento. |
| `id="form-indicacao"` | Identifica o formulário de indicação de livros. |
| `id="lista-indicacoes"` | Local onde serão exibidas as indicações dos usuários. |

---

## 4. Código / Exemplos Práticos

Abaixo estão os arquivos do projeto na pasta `bibliotecasenac`.

### Arquivo 1: `bibliotecasenac.html`

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Biblioteca Senac Tatuapé</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Cabeçalho Principal -->
    <header>
        <div class="logo-container">
            <img src="logo_senac.png" alt="Logo do Senac">
            <h1>Biblioteca Senac Tatuapé</h1>
        </div>

        <nav>
            <ul>
                <li><a href="#recursos">Recursos</a></li>
                <li><a href="#agenda">Agenda</a></li>
                <li><a href="#indicacoes">Indicações</a></li>
                <li><a href="#agendamento">Agendamento</a></li>
            </ul>
        </nav>
    </header>

    <main>

        <!-- Seção de Recursos -->
        <section id="recursos">
            <h2>Recursos Disponíveis</h2>

            <ul>
                <li>Livros</li>
                <li>Jogos e videogame</li>
                <li>Jogos de tabuleiro</li>
                <li>Computadores para uso dos alunos</li>
            </ul>
        </section>

        <!-- Seção de Agenda de Atividades -->
        <section id="agenda">
            <h2>Agenda de Atividades - 2027</h2>
            <div id="calendar"></div>
        </section>

        <!-- Estrutura do Modal (Janela Flutuante) -->
        <div id="modal" class="modal">
            <div class="modal-content">
                <span class="close" onclick="fecharModal()">&times;</span>

                <h2 id="modal-titulo"></h2>

                <p>
                    <strong>Data: </strong>
                    <span id="modal-data"></span>
                </p>

                <p id="modal-descricao"></p>
            </div>
        </div>

        <!-- Seção de Indicações de Livros -->
        <section id="indicacoes">
            <h2>Indique um livro</h2>

            <form id="form-indicacao">
                <label for="nome">Seu Nome:</label>
                <input type="text" id="nome" required>

                <label for="livro">Título do livro:</label>
                <input type="text" id="livro" required>

                <button type="submit">Enviar</button>
            </form>

            <h3>Indicações recebidas</h3>
            <ul id="lista-indicacoes"></ul>
        </section>

        <!-- Seção de Agendamento -->
        <section id="agendamento">
            <h2>Agendamento de Espaço</h2>

            <p>
                O espaço pode ser reservado para atividades das turmas
                da unidade Tatuapé.
            </p>

            <button onclick="alert('Entre em contato com a biblioteca!')">
                Agendar
            </button>
        </section>

    </main>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2027 Biblioteca Senac Tatuapé</p>
    </footer>

    <!-- Arquivo de Lógica JavaScript -->
    <script src="script.js"></script>

</body>
</html>
```

### Arquivo 2: `style.css`

```css
/* Configuração Global */
body {
    font-family: Arial, Helvetica, sans-serif;
    margin: 0;
    background-color: #f5f5f5;
    color: #333;
}

/* Cabeçalho da Página */
header {
    background-color: #ffffff;
    color: #004080;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 20px;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.logo-container {
    display: flex;
    align-items: center;
    gap: 15px;
}

header img {
    width: 60px;
    height: auto;
}

/* Navegação */
nav ul {
    list-style: none;
    display: flex;
    gap: 15px;
    margin: 0;
    padding: 0;
}

nav a {
    color: #004080;
    text-decoration: none;
    font-weight: bold;
}

nav a:hover {
    text-decoration: underline;
}

/* Seções Principais */
section {
    padding: 20px;
    background-color: #ffffff;
    margin: 15px;
    border-radius: 8px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

/* Botões */
button {
    background-color: #004080;
    color: #ffffff;
    border: none;
    padding: 10px 16px;
    border-radius: 6px;
    cursor: pointer;
}

button:hover {
    background-color: #002b55;
}

/* Estilização da Área do Calendário */
#calendar {
    padding: 15px;
    background-color: #eeeefd;
    border-radius: 8px;
}

.cal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10px;
}

/* Grade de 7 Colunas para os Dias da Semana */
.cal-grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 5px;
}

.cal-dia {
    padding: 10px;
    background-color: #ffffff;
    border: 1px solid #ccc;
    text-align: center;
    border-radius: 4px;
}

.cal-dia.semana {
    font-weight: bold;
    background-color: #004080;
    color: #ffffff;
}

.cal-dia.evento {
    background-color: #ffeb3b;
    font-weight: bold;
    cursor: pointer;
}

.cal-dia.vazio {
    background-color: transparent;
    border: none;
}

/* Estilização do Modal (Sobreposição) */
.modal {
    display: none;             /* Oculto por padrão até ser ativado pelo JS */
    position: fixed;           /* Fixo em relação à janela do navegador */
    z-index: 1000;              /* Garante que fique acima dos outros elementos */
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5);
    /* Fundo escuro transparente */
}

.modal-content {
    background-color: #ffffff;
    margin: 10% auto;
    padding: 20px;
    border-radius: 8px;
    width: 90%;
    max-width: 500px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.close {
    float: right;
    font-size: 24px;
    font-weight: bold;
    cursor: pointer;
}

.close:hover {
    color: red;
}

/* Rodapé */
footer {
    text-align: center;
    padding: 15px;
    background-color: #004080;
    color: #ffffff;
    margin-top: 20px;
}
```

> **Correção importante:** no código CSS original, a declaração `color: #red;` estava incorreta. O formato correto é `color: red;`, sem o símbolo `#`.

---

## 5. Desmontando o Código

### 5.1. Análise da Estrutura do Modal (`.modal` e `.modal-content`)

#### `display: none;`

- **O que faz:** oculta a janela completamente no carregamento inicial da página.
- **Por que está ali:** o modal só deve se tornar visível (`display: block`) quando o usuário clicar em uma data com evento na agenda, por meio do JavaScript.

#### `position: fixed; top: 0; left: 0; width: 100%; height: 100%;`

- **O que faz:** mantém a div de fundo fixa em relação à janela do navegador, independentemente da rolagem da página.

#### `z-index: 1000;`

- **O que faz:** define a profundidade do elemento na pilha de camadas.
- **Por que está ali:** o valor 1000 faz com que o modal fique acima de outros elementos da página, desde que não exista outro contexto de empilhamento que interfira nessa ordem.

#### `background-color: rgba(0, 0, 0, 0.5);`

- **O que faz:** cria a cortina escura ao redor da caixa branca.
- **Como funciona:** a função `rgba()` recebe quatro valores:
  - R: vermelho (`0`).
  - G: verde (`0`).
  - B: azul (`0`).
  - A: opacidade (`0.5`).

O valor `0.5` representa 50% de opacidade, permitindo que parte do conteúdo de fundo continue visível.

### 5.2. Análise do Calendário em CSS Grid (`.cal-grid`)

#### `display: grid;`

- **O que faz:** habilita o contexto de Grid no contêiner da agenda.

#### `grid-template-columns: repeat(7, 1fr);`

- **O que faz:** divide a largura disponível do calendário em **7 colunas idênticas**.
- **Por que está ali:** permite organizar os dias da semana, de domingo a sábado.

#### `gap: 5px;`

- **O que faz:** cria um espaçamento de 5 pixels entre os elementos da grade.

---

## 6. Passo a Passo: Configuração do Projeto no VS Code

### 1. Criar a pasta do projeto

- Crie a pasta `bibliotecasenac`.
- Abra essa pasta no Visual Studio Code.

### 2. Adicionar os ativos visuais

- Baixe a imagem da logo do Senac.
- Renomeie o arquivo para `logo_senac.png`.
- Salve a imagem diretamente na pasta do projeto.

### 3. Criar os arquivos de código

Crie os seguintes arquivos dentro da pasta:

- `bibliotecasenac.html`: arquivo de marcação HTML.
- `style.css`: folha de estilos CSS.
- `script.js`: arquivo em branco que receberá posteriormente o código das funções de evento e do preenchimento dinâmico.

### 4. Validar as conexões

No `<head>` de `bibliotecasenac.html`, confirme o vínculo do CSS:

```html
<link rel="stylesheet" href="style.css">
```

Antes do fechamento de `</body>`, confirme o vínculo do JavaScript:

```html
<script src="script.js"></script>
```

---

## 7. Tabelas Comparativas

### Tabela 1: Modelos de Layout no CSS (Grid vs. Flexbox)

| Critério | CSS Grid (`display: grid`) | CSS Flexbox (`display: flex`) |
|---|---|---|
| **Dimensão de Layout** | **2D (Bidimensional):** controla linhas e colunas ao mesmo tempo. | **1D (Unidimensional):** controla o alinhamento em linha ou em coluna. |
| **Direcionamento do Design** | *Grid-first:* ideal para criar a estrutura antes do conteúdo. | *Content-first:* ideal para alinhar elementos dinâmicos. |
| **Melhor Aplicação no Projeto** | Montar a grade de 7 colunas do calendário (`.cal-grid`). | Alinhar os links da barra de navegação (`nav ul`) e do cabeçalho (`header`). |

### Tabela 2: Camadas de Exibição no Front-End

| Estrutura | Propriedade CSS Chave | Posição no Documento | Função Principal |
|---|---|---|---|
| **Fluxo Normal** | `position: static` | Segue a ordem natural das tags HTML. | Exibir blocos de texto, seções e rodapés. |
| **Camada Sobreposta (Modal)** | `position: fixed` + `z-index: 1000` | Fica fixa acima dos elementos da página. | Exibir avisos e detalhes de eventos sem trocar de página. |

---

## 8. Erros Comuns e Cuidados

### 1. Confundir a propriedade `display` com o valor de alinhamento Flexbox

**Incorreto:**

```css
header {
    display: space-between;
}
```

O valor `space-between` não é um tipo válido de `display`.

**Correto:**

```css
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```

Nesse caso:

- `display: flex` ativa o Flexbox.
- `justify-content: space-between` distribui os elementos com espaço entre eles.
- `align-items: center` alinha os elementos ao centro no eixo transversal.

### 2. Utilizar o atributo incorreto em rótulos de formulário (`<label>`)

**Incorreto:**

```html
<label form="nome">Seu Nome:</label>
```

**Correto:**

```html
<label for="nome">Seu Nome:</label>
<input type="text" id="nome">
```

O atributo correto para associar o rótulo ao `id` do campo é `for`.

O valor de `for` deve ser igual ao valor de `id` do `<input>` correspondente.

### 3. Esquecer o `z-index` na declaração de Modais

Se o `.modal` não tiver um `z-index` adequado, outros elementos da página poderão aparecer acima dele.

O `z-index` ajuda a controlar a ordem das camadas, mas também depende dos contextos de empilhamento criados por outros elementos.

---

## 9. Aprofundamento e Boas Práticas

### Preparando o DOM para o JavaScript

Nesta aula, construímos a base de marcação HTML e os estilos CSS.

Para que o JavaScript funcione na próxima etapa, garantimos que os elementos possuam **IDs exclusivos** nos locais em que a manipulação do DOM acontecerá.

#### `document.getElementById('calendar')`

O JavaScript utilizará esse identificador para encontrar o contêiner do calendário e criar as `divs` dos dias por meio de um laço de repetição (*loop*).

#### `document.getElementById('modal')`

O JavaScript utilizará esse identificador para encontrar o modal e alterar sua propriedade de exibição:

- `display: none`: esconde o modal.
- `display: block`: exibe o modal.

#### `fecharModal()`

Será uma função declarada no arquivo `script.js` para fechar o modal, retornando sua exibição para `display: none`.

**Observação:** como o arquivo `script.js` ainda está em branco nesta etapa, a função `fecharModal()` ainda precisa ser implementada para que o botão de fechar funcione.

---

## 10. Guia Rápido de Memorização

### Criar um calendário de 7 colunas

```css
.grade {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 5px;
}
```

### Criar o fundo de um Modal

```css
.modal {
    display: none;
    position: fixed;
    z-index: 1000;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
}
```

### Vincular Label ao Input

```html
<label for="campo-id">Nome do campo:</label>
<input id="campo-id">
```

### Botão de fechar Modal (símbolo X)

```html
<span class="close">&times;</span>
```

### Limpar margens globais

```css
body {
    margin: 0;
    font-family: Arial, sans-serif;
}
```

---

## 11. Resumo Relâmpago

1. O projeto da Biblioteca Senac integra recursos semânticos do HTML5 com layouts modernos em CSS.
2. O CSS Grid é ativado com `display: grid` e é o modelo utilizado para organizar a estrutura bidimensional do calendário.
3. A regra `grid-template-columns: repeat(7, 1fr)` divide o contêiner em 7 colunas iguais para representar os dias da semana.
4. Um Modal é uma estrutura sobreposta usada para exibir avisos e detalhes sem redirecionar o usuário.
5. O Modal permanece oculto com `display: none` até ser exibido por uma ação do usuário ou pelo JavaScript.
6. A propriedade `position: fixed` com `z-index: 1000` posiciona o modal acima dos elementos da página.
7. A cortina escura do modal é criada usando a função de cor com transparência `rgba(0, 0, 0, 0.5)`.
8. O atributo `for` do elemento `<label>` deve ser idêntico ao `id` do `<input>` correspondente para melhorar a associação entre o rótulo e o campo.
9. A propriedade `justify-content: space-between`, no Flexbox, alinha a marca/logo de um lado e o menu do outro.
10. O HTML e o CSS fornecem a estrutura e os identificadores (`id`) que serão manipulados dinamicamente pelo JavaScript.

---

## 12. O Que Precisa Ser Implementado na Próxima Etapa?

O projeto já possui a estrutura HTML e a estilização CSS. Entretanto, algumas funcionalidades dependem do JavaScript:

| Funcionalidade | O que falta implementar |
|---|---|
| **Calendário** | Criar os dias do mês dinamicamente dentro de `#calendar`. |
| **Eventos** | Associar os eventos às datas correspondentes. |
| **Abertura do Modal** | Exibir o modal quando o usuário clicar em uma data com evento. |
| **Conteúdo do Modal** | Preencher título, data e descrição do evento. |
| **Fechamento do Modal** | Implementar a função `fecharModal()`. |
| **Indicação de Livros** | Capturar os dados do formulário e adicionar as indicações à lista. |

**Conclusão:** nesta aula, o foco foi construir a estrutura visual do projeto. O HTML organiza o conteúdo, o CSS define a aparência e o JavaScript será responsável por adicionar as interações e funcionalidades dinâmicas.

---

# JavaScript Dinâmico: Manipulação do DOM, Eventos, Calendário Interativo e Modais no Projeto Biblioteca Senac

## 1. Visão Geral

Nesta aula, dei vida à interface da **Biblioteca Senac Tatuapé**, que estruturamos em HTML e CSS nas aulas anteriores.

Utilizando o **JavaScript (JS)**, transformei elementos estáticos em uma aplicação web interativa e funcional.

Aprendi a:

- Capturar o envio de formulários sem recarregar a página.
- Manipular o **DOM (Document Object Model)** para adicionar itens dinamicamente a uma lista.
- Construir um **calendário mensal navegável**, com cálculo automático dos dias.
- Integrar **caixas de diálogo flutuantes (modais)** ativadas por cliques em eventos cadastrados.

---

## 2. Entendendo os Conceitos

### Manipulação do DOM e Manipulação de Eventos

#### Conceito simples

Se o HTML é a estrutura da página e o CSS é a pintura, o JavaScript é o motor de controle.

Ele escuta as ações do usuário, como cliques e envios de formulários, e altera textos, cores ou insere novos elementos na tela em tempo real.

#### Definição técnica

O **DOM (Document Object Model)** é uma interface de programação que representa o documento HTML como uma árvore de objetos.

O JavaScript utiliza essa estrutura para:

- Escutar eventos (`addEventListener`).
- Ler valores de campos (`value`).
- Criar novos nós (`createElement`).
- Alterar propriedades visuais.
- Modificar o conteúdo da página sem precisar recarregar o navegador.

#### Analogia

Pense no HTML e CSS como uma **maquete de papelão de uma casa**.

Sem JavaScript, a maquete é estática.

Com JavaScript, colocamos fios e um controle remoto: quando apertamos um botão no controle (evento), uma lâmpada da maquete acende ou uma porta abre (manipulação do DOM).

### Representação do fluxo de uma indicação

```text
[ Usuário digita no formulário e clica "Enviar" ]
                       │
                       ▼
         e.preventDefault() (Evita o recarregamento)
                       │
                       ▼
       document.createElement("li") (Cria item no JS)
                       │
                       ▼
       lista.appendChild(item) (Insere no HTML visível)
```

---

## 3. Conceitos Fundamentais

### 3.1. Captura e Manipulação do DOM

| Método ou propriedade | Função |
|---|---|
| `document.getElementById("id")` | Busca e seleciona um elemento HTML pelo seu identificador único (`id`). |
| `.addEventListener("submit", function(e) { ... })` | Registra um ouvinte que executa uma função quando o evento especificado acontece. |
| `e.preventDefault()` | Interrompe o comportamento padrão do navegador. |
| `document.createElement("tag")` | Cria um novo elemento HTML na memória do navegador. |
| `container.appendChild(novoElemento)` | Insere o elemento criado como último filho do contêiner selecionado. |
| `elemento.textContent` | Lê ou altera o texto interno de um elemento. |
| `elemento.innerHTML` | Lê ou altera o conteúdo HTML interno de um elemento. |

#### Entendendo `e.preventDefault()`

Quando um formulário é enviado, o comportamento padrão do navegador pode provocar o envio dos dados e o recarregamento da página.

Com `e.preventDefault()`, impedimos esse comportamento padrão para que o JavaScript possa processar os dados na própria página.

### 3.2. Manipulação de Datas em JavaScript (`Date`)

O objeto nativo `Date` permite trabalhar com datas e horários.

| Código | Função |
|---|---|
| `new Date(ano, mes)` | Cria um objeto de data referente ao primeiro dia do mês informado. |
| `new Date(ano, mes, 1).getDay()` | Retorna o dia da semana em que o mês começa. |
| `new Date(ano, mes + 1, 0).getDate()` | Retorna o último dia do mês atual. |
| `String(valor).padStart(2, "0")` | Adiciona zeros à esquerda até atingir o tamanho desejado. |

#### Atenção: os meses começam em zero

Em JavaScript, os meses são contados de **0 a 11**:

| Número | Mês |
|---|---|
| `0` | Janeiro |
| `1` | Fevereiro |
| `2` | Março |
| `3` | Abril |
| `4` | Maio |
| `5` | Junho |
| `6` | Julho |
| `7` | Agosto |
| `8` | Setembro |
| `9` | Outubro |
| `10` | Novembro |
| `11` | Dezembro |

#### Entendendo `getDay()`

O método `getDay()` retorna o dia da semana:

| Retorno | Dia |
|---|---|
| `0` | Domingo |
| `1` | Segunda-feira |
| `2` | Terça-feira |
| `3` | Quarta-feira |
| `4` | Quinta-feira |
| `5` | Sexta-feira |
| `6` | Sábado |

#### O truque do último dia do mês

```javascript
new Date(ano, mes + 1, 0).getDate()
```

O dia `0` representa o último dia do mês anterior ao informado.

Por isso, ao passar o mês seguinte e o dia `0`, o JavaScript retorna automaticamente o último dia do mês que queremos descobrir.

Exemplos:

- Fevereiro pode retornar `28` ou `29`.
- Abril retorna `30`.
- Março retorna `31`.

#### Entendendo `padStart()`

```javascript
String(5).padStart(2, "0");
```

Resultado:

```text
"05"
```

O método transforma o valor em uma string e adiciona um zero à esquerda para completar dois caracteres.

### 3.3. Iteração e Seleção de Dados em Arrays

#### Array de objetos

Um array de objetos armazena uma coleção de informações organizadas por propriedades.

Exemplo:

```javascript
const evento = {
    data: "2027-02-15",
    titulo: "Semana de Jogos de Tabuleiro",
    descricao: "Partidas abertas na biblioteca."
};
```

Nesse objeto temos três propriedades:

- `data`: guarda a data do evento.
- `titulo`: guarda o nome do evento.
- `descricao`: guarda os detalhes do evento.

#### Método `.find()`

O método `.find()` percorre um array e retorna o primeiro elemento que atende à condição de busca.

Exemplo:

```javascript
const evento = eventos2027.find(e => e.data === dataStr);
```

Nesse caso, o JavaScript procura um evento cuja propriedade `data` seja igual à data da célula atual do calendário.

---

## 4. Código / Exemplos Práticos

Abaixo está o arquivo `script.js` completo, organizado e integrado com os recursos de interatividade do projeto.

### Arquivo: `script.js`

```javascript
/* =================================================== */
/* 1. CADASTRO DE INDICAÇÕES DE LIVROS                 */
/* =================================================== */

// Escuta o envio do formulário de indicação
document.getElementById("form-indicacao").addEventListener("submit", function(e) {

    // Evita o recarregamento padrão da página ao enviar
    e.preventDefault();

    // Captura os valores digitados nos campos de texto
    const nome = document.getElementById("nome").value;
    const livro = document.getElementById("livro").value;

    // Seleciona a lista ul onde as indicações serão exibidas
    const lista = document.getElementById("lista-indicacoes");

    // Cria um novo item de lista <li> dinamicamente
    const item = document.createElement("li");

    // Define o texto que será exibido
    item.textContent = `${nome} indicou: ${livro}`;

    // Adiciona o novo <li> dentro da <ul> no HTML
    lista.appendChild(item);

    // Limpa os campos do formulário para a próxima indicação
    document.getElementById("form-indicacao").reset();
});


/* =================================================== */
/* 2. BASE DE DADOS DE EVENTOS DA BIBLIOTECA (2027)    */
/* =================================================== */

const eventos2027 = [
    {
        data: "2027-02-15",
        titulo: "Semana de Jogos de Tabuleiro",
        descricao: "Venha participar de partidas abertas de Catan, Carcassonne e xadrez na sala principal da biblioteca."
    },
    {
        data: "2027-03-10",
        titulo: "Oficina de Pesquisa Acadêmica",
        descricao: "Aprenda a utilizar bases de dados científicas e as normas ABNT para trabalhos de conclusão de curso."
    },
    {
        data: "2027-05-20",
        titulo: "Clube de Leitura - Machado de Assis",
        descricao: "Debate focado na obra 'Dom Casmurro' e no contexto do Realismo no Brasil."
    },
    {
        data: "2027-08-05",
        titulo: "Campeonato de Videogame",
        descricao: "Torneio de jogos esportivos e de luta no espaço multimídia com premiação para o top 3."
    },
    {
        data: "2027-10-12",
        titulo: "Dia das Crianças - Atividades Especiais",
        descricao: "Contação de histórias, oficinas de pintura e troca de livros infantis durante todo o dia."
    },
    {
        data: "2027-11-25",
        titulo: "Feira Literária Senac Tatuapé",
        descricao: "Exposição de projetos de alunos, presença de autores convidados e sessões de autógrafos."
    }
];


/* =================================================== */
/* 3. LÓGICA DE CONSTRUÇÃO DO CALENDÁRIO               */
/* =================================================== */

let mesAtual = 0;  // Janeiro = 0, Fevereiro = 1...
let anoAtual = 2027;

function gerarCalendario(mes, ano) {

    const calendario = document.getElementById("calendar");

    // Limpa o conteúdo anterior do calendário antes de desenhar o novo mês
    calendario.innerHTML = "";

    const data = new Date(ano, mes);

    const primeiroDia = new Date(ano, mes, 1).getDay();
    // Dia da semana do dia 1 (0-6)

    const diasNoMes = new Date(ano, mes + 1, 0).getDate();
    // Total de dias no mês selecionado

    // 3.1. Criação do Cabeçalho de Navegação (Mês/Ano e Botões)
    const header = document.createElement("div");

    header.className = "cal-header";

    header.innerHTML = `
        <button onclick="mudarMes(-1)">⇦</button>
        <span>${data.toLocaleString("pt-BR", { month: "long" }).toUpperCase()} ${ano}</span>
        <button onclick="mudarMes(1)">⇨</button>
    `;

    calendario.appendChild(header);

    // 3.2. Criação da Grade do Calendário
    const grid = document.createElement("div");

    grid.className = "cal-grid";

    // 3.3. Inserção dos Dias da Semana no Cabeçalho da Grade
    const diasSemana = ["Dom", "Seg", "Ter", "Qua", "Qui", "Sex", "Sáb"];

    diasSemana.forEach(d => {

        const dia = document.createElement("div");

        dia.className = "cal-dia semana";
        dia.textContent = d;

        grid.appendChild(dia);
    });

    // 3.4. Preenchimento de Células Vazias antes do 1º dia do Mês
    for (let i = 0; i < primeiroDia; i++) {

        const vazio = document.createElement("div");

        vazio.className = "cal-dia vazio";

        grid.appendChild(vazio);
    }

    // 3.5. Renderização dos Dias do Mês e Mapeamento de Eventos
    for (let dia = 1; dia <= diasNoMes; dia++) {

        const cell = document.createElement("div");

        cell.className = "cal-dia";
        cell.textContent = dia;

        // Formata a data atual da célula no formato YYYY-MM-DD
        const dataStr = `${ano}-${String(mes + 1).padStart(2, "0")}-${String(dia).padStart(2, "0")}`;

        // Verifica se existe um evento cadastrado para esta data exata
        const evento = eventos2027.find(e => e.data === dataStr);

        if (evento) {

            cell.classList.add("evento");
            cell.title = evento.titulo;

            // Atribui o evento de clique na célula para abrir a janela Modal
            cell.addEventListener("click", () => abrirModal(evento));
        }

        grid.appendChild(cell);
    }

    // Adiciona a grade completa ao container do calendário
    calendario.appendChild(grid);
}


// Função para avançar ou voltar os meses no calendário
function mudarMes(delta) {

    mesAtual += delta;

    if (mesAtual < 0) {

        mesAtual = 11;
        anoAtual--;

    } else if (mesAtual > 11) {

        mesAtual = 0;
        anoAtual++;
    }

    gerarCalendario(mesAtual, anoAtual);
}


/* =================================================== */
/* 4. CONTROLE DA JANELA MODAL (FLUTUANTE)             */
/* =================================================== */

// Abre a janela modal e preenche com as informações do evento clicado
function abrirModal(evento) {

    const modal = document.getElementById("modal");

    // Converte a data do formato YYYY-MM-DD para DD/MM/YYYY
    const partesData = evento.data.split("-");

    const dataFormatada = `${partesData[2]}/${partesData[1]}/${partesData[0]}`;

    document.getElementById("modal-titulo").textContent = evento.titulo;

    document.getElementById("modal-data").textContent = dataFormatada;

    document.getElementById("modal-descricao").textContent = evento.descricao;

    // Exibe o modal
    modal.style.display = "block";
}


// Esconde a janela modal
function fecharModal() {

    document.getElementById("modal").style.display = "none";
}


/* =================================================== */
/* 5. INICIALIZAÇÃO DA APLICAÇÃO                       */
/* =================================================== */

// Renderiza o calendário inicial ao carregar o arquivo JS
gerarCalendario(mesAtual, anoAtual);
```

---

## 5. Desmontando o Código

### 5.1. Análise do Cadastro de Indicações (`form-indicacao`)

#### `e.preventDefault()`

- **O que faz:** bloqueia a ação padrão do evento `submit`.
- **Por que está ali:** sem essa linha, ao clicar no botão "Enviar", o navegador executaria o comportamento padrão do formulário, podendo atualizar a tela e fazer a indicação desaparecer.

#### `document.createElement("li")` e `lista.appendChild(item)`

- **O que faz:** cria uma nova tag `<li>` no JavaScript, adiciona o texto descritivo e a insere como elemento filho da `<ul>` no HTML.
- **Resultado:** a nova indicação aparece na lista da página.

### 5.2. Análise do Gerador do Calendário (`gerarCalendario`)

#### `const primeiroDia = new Date(ano, mes, 1).getDay()`

- **O que faz:** descobre o dia da semana em que o dia 1º do mês cai.
- **Exemplo:** se o dia 1º for uma quarta-feira, `getDay()` retorna `3`.
- **Resultado:** o laço de repetição seguinte cria 3 células vazias com a classe `cal-dia vazio`, posicionando o dia 1 na coluna de quarta-feira da grade CSS Grid.

#### `const diasNoMes = new Date(ano, mes + 1, 0).getDate()`

- **O que faz:** descobre quantos dias o mês possui.
- **Como funciona:** o valor `0` representa o último dia do mês anterior ao informado.
- **Resultado:** o JavaScript identifica automaticamente se o mês possui 28, 29, 30 ou 31 dias.

#### `String(mes + 1).padStart(2, "0")`

- **O que faz:** adiciona `1` ao mês porque o JavaScript começa a contagem em zero.
- **Depois:** transforma o número em string e garante que tenha dois dígitos.
- **Exemplo:** o mês `2` vira a string `"02"`.

Isso permite combinar o mês e o dia corretamente com o padrão de data utilizado nos eventos, como `"2027-02-15"`.

#### `cell.addEventListener("click", () => abrirModal(evento))`

- **O que faz:** conecta a célula do dia do calendário à função `abrirModal`.
- **Como funciona:** quando o usuário clica na célula, o objeto do evento correspondente é enviado para a função.
- **Resultado:** o modal é aberto com os dados daquele evento.

---

## 6. Passo a Passo: Funcionamento da Renderização do Calendário

A função `gerarCalendario()` é responsável por montar o calendário na tela.

### Etapa 1: Reset do Container

```javascript
calendario.innerHTML = "";
```

Limpa o conteúdo anterior do calendário.

Isso permite substituir o mês exibido pelo novo mês, sem acumular calendários na página.

### Etapa 2: Cálculo da Data

```javascript
const data = new Date(ano, mes);
const primeiroDia = new Date(ano, mes, 1).getDay();
const diasNoMes = new Date(ano, mes + 1, 0).getDate();
```

Obtém:

- O objeto de data usado para exibir o mês e o ano.
- O dia da semana em que o mês começa.
- A quantidade total de dias do mês.

### Etapa 3: Desenho do Cabeçalho

O código cria a barra de navegação com os botões `⇦` e `⇨`.

Também exibe o nome do mês por extenso utilizando:

```javascript
data.toLocaleString("pt-BR", { month: "long" })
```

O método `toLocaleString()` formata a informação de acordo com a localização informada. Nesse caso, `pt-BR` representa o português do Brasil.

### Etapa 4: Alinhamento da Grade

O código insere as caixas vazias necessárias no início do calendário.

Essas caixas servem para alinhar corretamente os dias com os nomes da semana.

### Etapa 5: Varredura e Mapeamento

O laço `for` percorre os dias do mês:

```javascript
for (let dia = 1; dia <= diasNoMes; dia++) {
    // Código de criação das células
}
```

A cada repetição:

1. Cria uma célula para o dia.
2. Monta a data no formato `YYYY-MM-DD`.
3. Procura um evento no array `eventos2027` utilizando `.find()`.
4. Se encontrar um evento, adiciona a classe `.evento`.
5. Registra o clique para abrir o Modal.

### Etapa 6: Inserção no DOM

```javascript
calendario.appendChild(grid);
```

Adiciona a grade completa dentro da `<div id="calendar">`, tornando o calendário visível na página.

---

## 7. Tabelas Comparativas

### Tabela 1: Métodos de Manipulação do DOM

| Método | Para que serve? | Retorno / Resultado |
|---|---|---|
| `document.getElementById("id")` | Seleciona um elemento pelo atributo ID. | Retorna o objeto do elemento HTML. |
| `document.createElement("tag")` | Cria um novo nó de elemento. | Retorna um elemento que ainda não está visível na página. |
| `pai.appendChild(filho)` | Insere um nó como último filho de outro. | Adiciona o elemento à estrutura do DOM. |
| `elemento.textContent` | Altera ou lê o texto interno do elemento. | Trabalha com texto puro, sem interpretar tags HTML. |
| `elemento.innerHTML` | Altera ou lê a marcação HTML interna. | Permite inserir ou obter conteúdo HTML. |

### Tabela 2: Métodos do Objeto `Date` em JavaScript

| Método | O que retorna? | Exemplo de Retorno |
|---|---|---|
| `getDate()` | O dia do mês (1 a 31). | `15` |
| `getDay()` | O dia da semana (0 = Domingo, 6 = Sábado). | `1` (Segunda-feira) |
| `getMonth()` | O mês do ano (0 = Janeiro, 11 = Dezembro). | `1` (Fevereiro) |
| `getFullYear()` | O ano com quatro dígitos. | `2027` |
| `toLocaleString()` | Uma representação formatada conforme a localização. | `"fevereiro"` quando usado com a opção `{ month: "long" }`. |

---

## 8. Erros Comuns e Cuidados

### 1. Não utilizar `e.preventDefault()` em formulários

**Incorreto:**

Processar o formulário diretamente no evento `submit`, sem cancelar o comportamento padrão.

**Problema:** o navegador pode enviar o formulário e recarregar a página, fazendo a indicação desaparecer da lista.

**Correto:**

```javascript
document.getElementById("form-indicacao").addEventListener("submit", function(e) {

    e.preventDefault();

    // Restante do processamento do formulário
});
```

### 2. Confusão com o índice base zero dos meses em JavaScript

**Incorreto:**

Tratar Janeiro como mês `1` e Dezembro como mês `12` na criação da data.

**Correto:**

Lembrar que:

- Janeiro é `0`.
- Fevereiro é `1`.
- Dezembro é `11`.

Ao transformar o mês em uma string no formato utilizado pelos eventos, devemos somar `1`:

```javascript
mes + 1
```

### 3. Tentar ler propriedades inexistentes em objetos

**Incorreto:**

Tentar acessar:

```javascript
evento.descricao
```

quando o objeto possui apenas:

```javascript
{
    data: "2027-02-15",
    titulo: "Semana de Jogos"
}
```

**Problema:** a propriedade `descricao` não existe nesse objeto. Portanto, seu valor será `undefined`.

**Correto:**

Garantir que todos os objetos do array tenham as propriedades acessadas pela função:

```javascript
{
    data: "2027-02-15",
    titulo: "Semana de Jogos",
    descricao: "Partidas abertas na biblioteca."
}
```

### 4. Não limpar o container ao redesenhar o calendário

Se a instrução abaixo for omitida:

```javascript
calendario.innerHTML = "";
```

O novo mês será adicionado abaixo do calendário antigo, em vez de substituí-lo.

**Solução:** limpar o contêiner antes de criar o próximo calendário.

---

## 9. Aprofundamento e Boas Práticas

### 9.1. Fechando o Modal ao Clicar Fora da Caixa

Uma boa prática de UX (*User Experience*, ou Experiência do Usuário) é permitir que o usuário feche o Modal não apenas pelo botão `[X]`, mas também clicando no fundo escuro.

Podemos adicionar essa funcionalidade com o seguinte trecho:

```javascript
// Fecha o modal se o usuário clicar no fundo escuro fora do conteúdo
window.addEventListener("click", function(e) {

    const modal = document.getElementById("modal");

    if (e.target === modal) {
        fecharModal();
    }
});
```

#### Como funciona?

- `window.addEventListener("click", ...)`: escuta os cliques realizados na janela.
- `e.target`: identifica o elemento que recebeu diretamente o clique.
- `e.target === modal`: verifica se o clique aconteceu diretamente no fundo do modal.
- `fecharModal()`: executa a função responsável por esconder a janela.

**Resultado:** se o usuário clicar no fundo escuro, fora da caixa branca, o modal será fechado.

### 9.2. Template Literals (Interpolação de Strings)

Template Literals permitem criar strings utilizando crases (`` ` ``) em vez de aspas simples ou duplas.

Com esse recurso, podemos inserir variáveis diretamente no texto usando a sintaxe `${variavel}`.

Exemplo:

```javascript
const nome = "Carlos";

const mensagem = `Olá, ${nome}!`;

console.log(mensagem);
```

Resultado:

```text
Olá, Carlos!
```

Também podemos escrever código HTML em várias linhas, facilitando a leitura.

Exemplo utilizado no projeto:

```javascript
header.innerHTML = `
    <button onclick="mudarMes(-1)">⇦</button>
    <span>${data.toLocaleString("pt-BR", { month: "long" }).toUpperCase()} ${ano}</span>
    <button onclick="mudarMes(1)">⇨</button>
`;
```

**Atenção:** Template Literals utilizam uma única crase no início e outra no final da string. Não são três crases.

### 9.3. Diferença entre `textContent` e `innerHTML`

Os dois recursos permitem manipular o conteúdo de um elemento, mas funcionam de maneiras diferentes.

**`textContent`:**

Insere ou lê texto puro.

```javascript
elemento.textContent = "<strong>Olá!</strong>";
```

O navegador exibirá literalmente:

```text
<strong>Olá!</strong>
```

**`innerHTML`:**

Insere ou lê conteúdo interpretado como HTML.

```javascript
elemento.innerHTML = "<strong>Olá!</strong>";
```

O navegador interpretará a tag `<strong>` e exibirá a palavra em negrito.

**Boa prática:** quando a intenção for inserir texto fornecido pelo usuário, prefira `textContent`. Ele evita interpretar esse conteúdo como marcação HTML.

---

## 10. Guia Rápido de Memorização

| Objetivo | Código |
|---|---|
| **Cancelar o recarregamento de formulário** | `e.preventDefault()` |
| **Criar elemento em memória** | `document.createElement("tag")` |
| **Inserir filho no DOM** | `pai.appendChild(filho)` |
| **Pegar último dia do mês** | `new Date(ano, mes + 1, 0).getDate()` |
| **Formatar número com zero à esquerda** | `String(num).padStart(2, "0")` |
| **Buscar item em array** | `array.find(item => item.propriedade === valor)` |
| **Adicionar evento de clique** | `elemento.addEventListener("click", funcao)` |
| **Exibir Modal** | `modal.style.display = "block"` |
| **Ocultar Modal** | `modal.style.display = "none"` |
| **Limpar conteúdo HTML interno** | `elemento.innerHTML = ""` |
| **Inserir texto puro** | `elemento.textContent = "Texto"` |

---

## 11. Resumo Relâmpago

1. O JavaScript é a linguagem responsável por adicionar interatividade e lógica dinâmica ao HTML e CSS.
2. O método `addEventListener()` registra ouvintes de eventos, como envios de formulários e cliques do mouse.
3. O comando `e.preventDefault()` impede o comportamento padrão do navegador durante a submissão de formulários.
4. Os métodos `createElement()` e `appendChild()` criam e inserem novos elementos no DOM dinamicamente.
5. No objeto `Date` do JavaScript, os meses são indexados de `0` (Janeiro) a `11` (Dezembro).
6. O código `new Date(ano, mes + 1, 0).getDate()` retorna o número exato de dias do mês atual.
7. O método `padStart(2, "0")` padroniza números de um dígito para dois caracteres, como `"05"`.
8. O método de array `.find()` localiza o primeiro objeto que corresponde à condição de busca.
9. Janelas Modais têm sua visibilidade controlada pela propriedade `style.display`, utilizando os valores `block` e `none`.
10. O projeto conecta a estrutura HTML aos eventos JavaScript para criar um portal funcional e interativo.

---

## 12. Resultado da Aula

Nesta etapa, o projeto da Biblioteca Senac passou a ter funcionalidades dinâmicas.

| Funcionalidade | Resultado |
|---|---|
| **Indicação de livros** | O formulário recebe os dados e adiciona uma indicação à lista sem recarregar a página. |
| **Calendário mensal** | Os dias são criados automaticamente de acordo com o mês selecionado. |
| **Navegação entre meses** | Os botões permitem avançar e voltar no calendário. |
| **Identificação de eventos** | As datas cadastradas recebem a classe `.evento`. |
| **Abertura do Modal** | Clicar em uma data com evento abre a janela correspondente. |
| **Exibição dos detalhes** | O Modal apresenta título, data e descrição do evento. |

**Conclusão:** nesta aula, o JavaScript foi utilizado para conectar a estrutura HTML e a aparência CSS às ações do usuário. Com a manipulação do DOM, os eventos, os arrays e o objeto `Date`, a página da Biblioteca Senac deixou de ser apenas uma interface estática e passou a funcionar como uma aplicação web interativa.

---

# E-Commerce Multi-páginas: Estrutura HTML5, Componentes Globais, Vitrines Temáticas e Painéis de Gestão

## 1. Visão Geral

Nesta aula, avancei para o desenvolvimento de uma aplicação web completa de e-commerce multi-páginas: a **StyleStore**.

Desenvolvi a arquitetura front-end de uma loja virtual moderna, dividida em páginas públicas de navegação e áreas restritas com controle de sessão.

O projeto possui seis páginas principais:

- `index.html`: página inicial da loja.
- `feminina.html`: vitrine da coleção feminina.
- `masculina.html`: vitrine da coleção masculina.
- `infantil.html`: vitrine da coleção infantil.
- `cliente.html`: área do cliente.
- `vendedor.html`: painel administrativo do vendedor.

Compreendi como estruturar componentes reaproveitáveis, como:

- Cabeçalho global.
- Vitrine de produtos.
- Carrinho de compras flutuante.
- Modal de finalização de pedidos.
- Painéis de acesso do cliente e do vendedor.

Além disso, preparei o HTML para receber interações avançadas em JavaScript, como:

- Carrossel automatizado de banners.
- Renderização dinâmica de produtos por categoria.
- Manipulação do estado do carrinho.
- Controle de sessão.
- Exportação de relatórios em CSV, Excel e PDF.

---

## 2. Entendendo os Conceitos

### 2.1. Arquitetura de E-Commerce Multi-páginas (MPA)

#### Conceito simples

É a estrutura tradicional de uma loja online em que cada seção principal possui seu próprio arquivo HTML.

Por exemplo:

- Página inicial.
- Roupas femininas.
- Roupas masculinas.
- Área de login.

Apesar de cada seção possuir um arquivo diferente, o visual e as funcionalidades essenciais, como o carrinho de compras, continuam funcionando de maneira consistente em todas as páginas.

#### Definição técnica

Em uma aplicação multi-páginas (*Multi-Page Application - MPA*), o navegador realiza uma requisição HTTP para carregar um novo documento HTML a cada mudança de rota no menu de navegação.

Para manter a continuidade da experiência, os scripts globais (`main.js`) e as folhas de estilo universais (`style.css`) são compartilhados por todos os arquivos HTML.

Dados que precisam continuar disponíveis entre páginas, como os itens do carrinho ou o estado da sessão, podem ser armazenados no navegador por meio do `localStorage`.

#### Analogia

Pense em um **shopping center físico**.

Cada página HTML (`feminina.html`, `masculina.html`) é uma ala ou andar diferente do shopping.

O cabeçalho é a fachada do prédio, igual em todas as entradas, e o carrinho flutuante é o seu **carrinho de compras de rodinhas**, que você leva junto ao caminhar por qualquer andar do estabelecimento.

### Representação da arquitetura do projeto

```text
┌────────────────────────────────────────────────────────────────────────┐
│  HEADER GLOBAL (Style Store + Links de Navegação com Classe Active)    │
├────────────────────────────────────────────────────────────────────────┤
│  PÁGINAS DO SISTEMA:                                                   │
│  ├─ index.html     -> Carrossel Banners + Destaques da Loja             │
│  ├─ feminina.html  -> Vitrine Específica da Coleção Feminina             │
│  ├─ masculina.html -> Vitrine Específica da Coleção Masculina            │
│  ├─ infantil.html  -> Vitrine Específica da Coleção Infantil              │
│  ├─ cliente.html   -> Login + Histórico de Pedidos Pessoais               │
│  └─ vendedor.html  -> Login + Dashboard + Exportação de Relatórios       │
├────────────────────────────────────────────────────────────────────────┤
│  COMPONENTES FIXOS EM TODAS AS PÁGINAS PÚBLICAS:                         │
│  ├─ Carrinho Flutuante com Contador (#carrinho-qtd)                     │
│  └─ Modal de Checkout (#modal-carrinho)                                 │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Conceitos Fundamentais

### 3.1. Organização de Arquivos e Pastas do Projeto

Para garantir a organização e facilitar a manutenção do código, os arquivos foram divididos em diretórios dentro da pasta principal `loja/`.

| Pasta | Função |
|---|---|
| `css/` | Guarda as folhas de estilo globais, como `style.css`. |
| `js/` | Armazena a lógica de negócios, os manipuladores de eventos e as funções auxiliares, como `main.js`. |
| `img/` | Armazena os banners publicitários e as imagens dos produtos. |

### 3.2. Indicador de Página Ativa (`class="active"`)

Nos links de navegação dentro do `<header>`, utilizamos a classe `active` para indicar ao cliente exatamente em qual seção da loja ele está.

Isso melhora a usabilidade e a experiência do usuário (*UX — User Experience*).

Exemplo:

```html
<a href="feminina.html" class="active">Feminina</a>
```

A classe `active` deve ficar no link correspondente à página atual.

### 3.3. Componente de Carrossel de Banners (`onmouseenter` e `onmouseleave`)

Na página principal (`index.html`), o banner promocional possui manipuladores de eventos inline para controlar a temporização do carrossel.

#### `onmouseenter`

```html
onmouseenter="pausarCarrossel()"
```

- Detecta quando o ponteiro do mouse entra na área do banner.
- Executa a função `pausarCarrossel()`.
- A função deverá interromper a rotação automática dos slides.

#### `onmouseleave`

```html
onmouseleave="iniciarCarrosselAuto()"
```

- Detecta quando o ponteiro do mouse sai da área do banner.
- Executa a função `iniciarCarrosselAuto()`.
- A função deverá retomar a rotação automática.

**Objetivo:** permitir que o usuário leia uma promoção sem que o banner mude involuntariamente.

### 3.4. Controle de Exibição de Painéis por Autenticação

Nas páginas `cliente.html` e `vendedor.html`, os formulários de login e os painéis administrativos coexistem no mesmo arquivo HTML.

Inicialmente, os painéis recebem a classe CSS `painel-escondido`, que utiliza:

```css
.painel-escondido {
    display: none;
}
```

Após a validação das credenciais pelo JavaScript:

1. O formulário de login é ocultado.
2. O painel correspondente torna-se visível.

Os identificadores utilizados são:

| Página | Formulário de Login | Painel |
|---|---|---|
| `cliente.html` | `#box-login` | `#painel-cliente` |
| `vendedor.html` | `#box-login-vendedor` | `#painel-vendedor` |

**Atenção:** essa estrutura HTML prepara a exibição dos painéis. A validação real de credenciais e a proteção de dados precisam ser implementadas na lógica da aplicação. Apenas esconder um painel com CSS não é uma forma segura de autenticação.

### 3.5. Ciclo de Vida da Página (`DOMContentLoaded`)

Os scripts utilizam o evento `DOMContentLoaded`.

Esse evento garante que o JavaScript execute as funções de inicialização após o navegador terminar de interpretar o HTML e construir o DOM.

Exemplo:

```javascript
document.addEventListener('DOMContentLoaded', () => {
    renderizarDestaques();
});
```

**Por que isso é importante?**

Imagine que o JavaScript tente encontrar a seguinte div:

```html
<div id="grid-destaque"></div>
```

Se o elemento ainda não tiver sido criado pelo navegador, o JavaScript não conseguirá manipulá-lo corretamente.

O `DOMContentLoaded` ajuda a evitar esse problema.

---

## 4. Código / Exemplos Práticos

Abaixo estão os seis arquivos HTML que compõem a estrutura da **StyleStore**.

### Arquivo 1: `index.html` — Página Principal

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Home</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>

            <nav>
                <a href="index.html" class="active">Home</a>
                <a href="feminina.html">Feminina</a>
                <a href="masculina.html">Masculina</a>
                <a href="infantil.html">Infantil</a>
                <a href="cliente.html">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <!-- Conteúdo Principal -->
    <main class="container">

        <!-- Banner Carrossel com Imagens Promocionais -->
        <section
            class="carrossel-container"
            onmouseenter="pausarCarrossel()"
            onmouseleave="iniciarCarrosselAuto()">

            <div class="carrossel-wrapper" id="carrossel-slides">
                <!-- Slides gerados automaticamente pelo JS -->
            </div>

            <!-- Botões de Navegação Anterior/Próximo -->
            <button
                class="carrossel-btn btn-prev"
                onclick="mudarSlide(-1)"
                aria-label="Slide Anterior">
                &#10094;
            </button>

            <button
                class="carrossel-btn btn-next"
                onclick="mudarSlide(1)"
                aria-label="Próximo Slide">
                &#10095;
            </button>

            <!-- Indicadores (Bullets) -->
            <div
                class="carrossel-indicadores"
                id="carrossel-indicadores">
                <!-- Bullets gerados dinamicamente -->
            </div>

        </section>

        <!-- Vitrine de Produtos em Destaque -->
        <section>
            <h2 class="titulo-secao">Destaques da Loja</h2>
            <div id="grid-destaque" class="grid-produtos"></div>
        </section>

    </main>

    <!-- Botão Flutuante do Carrinho de Compras -->
    <div class="carrinho-flutuante" onclick="abrirModalCarrinho()">
        Carrinho <span id="carrinho-qtd">0</span>
    </div>

    <!-- Modal do Carrinho de Compras -->
    <div id="modal-carrinho" class="modal">

        <div class="modal-content">

            <div class="modal-header">
                <h2>Seu Carrinho de Compras</h2>
                <span class="fechar" onclick="fecharModalCarrinho()">
                    &times;
                </span>
            </div>

            <div id="carrinho-itens" class="carrinho-corpo"></div>

            <div class="carrinho-rodape">
                <h3>
                    Total: R$ <span id="carrinho-total">0.00</span>
                </h3>

                <button class="btn-primary" onclick="finalizarCompra()">
                    Finalizar Compra
                </button>
            </div>

        </div>
    </div>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Projeto Aula Front-End (HTML, CSS, JS)</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            iniciarCarrosselBanners();
            renderizarDestaques();
        });
    </script>

</body>
</html>
```

### Arquivo 2: `feminina.html` — Coleção Feminina

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Moda Feminina</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>

            <nav>
                <a href="index.html">Home</a>
                <a href="feminina.html" class="active">Feminina</a>
                <a href="masculina.html">Masculina</a>
                <a href="infantil.html">Infantil</a>
                <a href="cliente.html">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <h2 class="titulo-secao">Coleção Moda Feminina</h2>
        <div id="grid-feminina" class="grid-produtos"></div>
    </main>

    <!-- Botão Flutuante do Carrinho de Compras -->
    <div class="carrinho-flutuante" onclick="abrirModalCarrinho()">
        Carrinho <span id="carrinho-qtd">0</span>
    </div>

    <!-- Modal do Carrinho de Compras -->
    <div id="modal-carrinho" class="modal">

        <div class="modal-content">

            <div class="modal-header">
                <h2>Seu Carrinho de Compras</h2>
                <span class="fechar" onclick="fecharModalCarrinho()">
                    &times;
                </span>
            </div>

            <div id="carrinho-itens" class="carrinho-corpo"></div>

            <div class="carrinho-rodape">
                <h3>
                    Total: R$ <span id="carrinho-total">0.00</span>
                </h3>

                <button class="btn-primary" onclick="finalizarCompra()">
                    Finalizar Compra
                </button>
            </div>

        </div>
    </div>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Moda Feminina</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            renderizarCategoria('feminina');
        });
    </script>

</body>
</html>
```

### Arquivo 3: `masculina.html` — Coleção Masculina

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Moda Masculina</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>

            <nav>
                <a href="index.html">Home</a>
                <a href="feminina.html">Feminina</a>
                <a href="masculina.html" class="active">Masculina</a>
                <a href="infantil.html">Infantil</a>
                <a href="cliente.html">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <h2 class="titulo-secao">Coleção Moda Masculina</h2>
        <div id="grid-masculina" class="grid-produtos"></div>
    </main>

    <!-- Botão Flutuante do Carrinho de Compras -->
    <div class="carrinho-flutuante" onclick="abrirModalCarrinho()">
        Carrinho <span id="carrinho-qtd">0</span>
    </div>

    <!-- Modal do Carrinho de Compras -->
    <div id="modal-carrinho" class="modal">

        <div class="modal-content">

            <div class="modal-header">
                <h2>Seu Carrinho de Compras</h2>
                <span class="fechar" onclick="fecharModalCarrinho()">
                    &times;
                </span>
            </div>

            <div id="carrinho-itens" class="carrinho-corpo"></div>

            <div class="carrinho-rodape">
                <h3>
                    Total: R$ <span id="carrinho-total">0.00</span>
                </h3>

                <button class="btn-primary" onclick="finalizarCompra()">
                    Finalizar Compra
                </button>
            </div>

        </div>
    </div>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Moda Masculina</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            renderizarCategoria('masculina');
        });
    </script>

</body>
</html>
```

### Arquivo 4: `infantil.html` — Coleção Infantil

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Moda Infantil</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>

            <nav>
                <a href="index.html">Home</a>
                <a href="feminina.html">Feminina</a>
                <a href="masculina.html">Masculina</a>
                <a href="infantil.html" class="active">Infantil</a>
                <a href="cliente.html">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <h2 class="titulo-secao">Coleção Moda Infantil</h2>
        <div id="grid-infantil" class="grid-produtos"></div>
    </main>

    <!-- Botão Flutuante do Carrinho de Compras -->
    <div class="carrinho-flutuante" onclick="abrirModalCarrinho()">
        Carrinho <span id="carrinho-qtd">0</span>
    </div>

    <!-- Modal do Carrinho de Compras -->
    <div id="modal-carrinho" class="modal">

        <div class="modal-content">

            <div class="modal-header">
                <h2>Seu Carrinho de Compras</h2>
                <span class="fechar" onclick="fecharModalCarrinho()">
                    &times;
                </span>
            </div>

            <div id="carrinho-itens" class="carrinho-corpo"></div>

            <div class="carrinho-rodape">
                <h3>
                    Total: R$ <span id="carrinho-total">0.00</span>
                </h3>

                <button class="btn-primary" onclick="finalizarCompra()">
                    Finalizar Compra
                </button>
            </div>

        </div>
    </div>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Moda Infantil</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            renderizarCategoria('infantil');
        });
    </script>

</body>
</html>
```

### Arquivo 5: `cliente.html` — Portal do Consumidor

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Área do Cliente</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>

            <nav>
                <a href="index.html">Home</a>
                <a href="feminina.html">Feminina</a>
                <a href="masculina.html">Masculina</a>
                <a href="infantil.html">Infantil</a>
                <a href="cliente.html" class="active">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <main class="container">

        <!-- Formulário de Autenticação -->
        <div id="box-login" class="card-form">

            <h2>Login do Cliente</h2>

            <form onsubmit="realizarLoginCliente(event)">

                <div class="form-group">
                    <label for="cliente-email">E-mail:</label>
                    <input
                        type="email"
                        id="cliente-email"
                        required
                        placeholder="seuemail@exemplo.com">
                </div>

                <div class="form-group">
                    <label for="cliente-senha">Senha:</label>
                    <input
                        type="password"
                        id="cliente-senha"
                        required
                        placeholder="Digite sua senha">
                </div>

                <button type="submit" class="btn-primary btn-block">
                    Entrar
                </button>

            </form>
        </div>

        <!-- Painel de Acompanhamento (Exibido após Login) -->
        <div id="painel-cliente" class="painel-escondido">

            <div class="topo-painel">
                <h2>
                    Bem-vindo(a),
                    <span id="nome-usuario-logado">Cliente</span>!
                </h2>

                <button
                    class="btn-secundario"
                    onclick="realizarLogoutCliente()">
                    Sair
                </button>
            </div>

            <h3 class="subtitulo-painel">
                Meus Pedidos Realizados
            </h3>

            <div class="tabela-container">

                <table>
                    <thead>
                        <tr>
                            <th>Nº Pedido</th>
                            <th>Data</th>
                            <th>Item(s)</th>
                            <th>Total</th>
                            <th>Status de Acompanhamento</th>
                        </tr>
                    </thead>

                    <tbody id="tabela-pedidos-cliente"></tbody>
                </table>

            </div>
        </div>

    </main>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Área do Cliente</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            verificarSessaoCliente();
        });
    </script>

</body>
</html>
```

### Arquivo 6: `vendedor.html` — Módulo Administrativo

```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Área do Vendedor</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store - Painel Gerencial</h1>

            <nav>
                <a href="index.html">Sair do Painel</a>
            </nav>
        </div>
    </header>

    <main class="container">

        <!-- Tela de Login do Vendedor -->
        <div id="box-login-vendedor" class="card-form">

            <h2>Login do Vendedor</h2>

            <form onsubmit="realizarLoginVendedor(event)">

                <div class="form-group">
                    <label for="vendedor-user">Usuário / E-mail:</label>
                    <input
                        type="text"
                        id="vendedor-user"
                        required
                        placeholder="vendedor@loja.com">
                </div>

                <div class="form-group">
                    <label for="vendedor-pass">Senha:</label>
                    <input
                        type="password"
                        id="vendedor-pass"
                        required
                        placeholder="123456">
                </div>

                <button type="submit" class="btn-primary btn-block">
                    Acessar Painel
                </button>

            </form>
        </div>

        <!-- Dashboard Administrativo (Exibido após o Login) -->
        <div id="painel-vendedor" class="painel-escondido">

            <div class="topo-painel">
                <h2>Painel de Controle de Vendas</h2>

                <button
                    class="btn-secundario"
                    onclick="realizarLogoutVendedor()">
                    Sair
                </button>
            </div>

            <!-- Botões de Exportação de Relatórios -->
            <section class="card-relatorio">

                <h3>Gerar Relatórios de Vendas</h3>

                <p>
                    Selecione o formato desejado para exportação instantânea:
                </p>

                <div class="acoes-relatorio">

                    <button
                        class="btn-relatorio btn-csv"
                        onclick="exportarCSV()">
                        Exportar CSV
                    </button>

                    <button
                        class="btn-relatorio btn-excel"
                        onclick="exportarExcel()">
                        Exportar Excel
                    </button>

                    <button
                        class="btn-relatorio btn-pdf"
                        onclick="exportarPDF()">
                        Exportar PDF
                    </button>

                </div>
            </section>

            <!-- Tabela Geral de Vendas para Impressão e Visualização -->
            <section id="area-relatorio-impressao">

                <div class="cabecalhos-relatorio-pdf">
                    <h2>Style Store - Relatório Oficial de Vendas</h2>
                    <p>
                        Emissão:
                        <span id="data-relatorio"></span>
                    </p>
                </div>

                <h3>Histórico de Pedidos Registrados</h3>

                <div class="tabela-container">

                    <table>
                        <thead>
                            <tr>
                                <th>ID Pedido</th>
                                <th>Cliente</th>
                                <th>E-mail</th>
                                <th>Data</th>
                                <th>Total (R$)</th>
                                <th>Status</th>
                            </tr>
                        </thead>

                        <tbody id="tabela-vendas-vendedor"></tbody>
                    </table>

                </div>
            </section>

        </div>
    </main>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Módulo Administrativo</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            verificarSessaoVendedor();
        });
    </script>

</body>
</html>
```

---

## 5. Desmontando o Código

### 5.1. Análise dos Carrosséis e Eventos Inline (`index.html`)

Os eventos utilizados no carrossel são:

```html
onmouseenter="pausarCarrossel()"
onmouseleave="iniciarCarrosselAuto()"
```

#### `onmouseenter`

- **O que faz:** detecta quando o ponteiro do mouse entra na área da `<section>`.
- **Ação:** dispara a função JavaScript `pausarCarrossel()`.
- **Resultado esperado:** interrompe o temporizador responsável pela troca automática dos slides.

#### `onmouseleave`

- **O que faz:** detecta quando o ponteiro do mouse sai da área da `<section>`.
- **Ação:** dispara a função `iniciarCarrosselAuto()`.
- **Resultado esperado:** retoma a troca automática dos slides.

**Por que está ali?**

Garante uma experiência mais confortável para que o cliente consiga ler o conteúdo dos banners sem que o slide mude involuntariamente.

### 5.2. Análise da Chamada de Scripts e Funções Específicas por Página

Cada página possui uma chamada específica dentro do evento `DOMContentLoaded`.

#### `index.html`

```javascript
document.addEventListener('DOMContentLoaded', () => {
    iniciarCarrosselBanners();
    renderizarDestaques();
});
```

- `iniciarCarrosselBanners()`: inicia a construção ou exibição dos banners.
- `renderizarDestaques()`: preenche a div `#grid-destaque` com os produtos em destaque.

#### `feminina.html`

```javascript
document.addEventListener('DOMContentLoaded', () => {
    renderizarCategoria('feminina');
});
```

#### `masculina.html`

```javascript
document.addEventListener('DOMContentLoaded', () => {
    renderizarCategoria('masculina');
});
```

#### `infantil.html`

```javascript
document.addEventListener('DOMContentLoaded', () => {
    renderizarCategoria('infantil');
});
```

Nas três páginas de categoria, a função `renderizarCategoria()` recebe o nome da categoria.

Isso orienta o JavaScript a filtrar a base de dados de produtos e inserir apenas os itens correspondentes no contêiner correto:

| Página | Contêiner de produtos |
|---|---|
| `feminina.html` | `#grid-feminina` |
| `masculina.html` | `#grid-masculina` |
| `infantil.html` | `#grid-infantil` |

### 5.3. Análise da Estrutura da Área Administrativa (`vendedor.html`)

O elemento:

```html
<section id="area-relatorio-impressao">
```

Agrupa a tabela e o cabeçalho oficial de relatórios.

Essa estrutura com um ID dedicado permite que a função `exportarPDF()` selecione especificamente esse bloco da tela para gerar o documento.

Assim, a biblioteca de geração de PDF pode utilizar a área do relatório sem precisar incluir os botões de navegação e os menus do site.

---

## 6. Passo a Passo: Estruturação Inicial do Projeto no VS Code

### Passo 1: Criar a estrutura de diretórios

Crie uma pasta principal chamada `loja`.

Dentro dela, crie três subpastas:

- `css`
- `img`
- `js`

A estrutura ficará assim:

```text
loja/
│
├── index.html
├── feminina.html
├── masculina.html
├── infantil.html
├── cliente.html
├── vendedor.html
│
├── css/
│   └── style.css
│
├── img/
│   ├── banner1.jpg
│   ├── banner2.jpg
│   ├── banner3.jpg
│   ├── banner4.jpg
│   ├── banner5.jpg
│   └── banner6.jpg
│
└── js/
    └── main.js
```

### Passo 2: Adicionar os arquivos de mídia

- Baixe 6 banners promocionais em formato retangular.
- Nomeie os arquivos de `banner1.jpg` até `banner6.jpg`.
- Coloque todos dentro da pasta `img/`.

### Passo 3: Criar os arquivos de código no VS Code

Na raiz da pasta `loja`, crie os arquivos HTML:

- `index.html`
- `feminina.html`
- `masculina.html`
- `infantil.html`
- `cliente.html`
- `vendedor.html`

Na pasta `css/`, crie:

- `style.css`

Na pasta `js/`, crie:

- `main.js`

### Passo 4: Vincular os arquivos globais nos HTMLs

No `<head>` de cada arquivo HTML, insira o vínculo com o CSS:

```html
<link rel="stylesheet" href="css/style.css">
```

Antes do fechamento da tag `</body>`, insira o vínculo com o JavaScript:

```html
<script src="js/main.js"></script>
```

**Atenção:** os caminhos devem respeitar a localização dos arquivos. Como todos os HTMLs estão na raiz de `loja/`, os caminhos `css/style.css` e `js/main.js` funcionam para todas as páginas apresentadas.

---

## 7. Tabelas Comparativas

### Tabela 1: Estrutura das Páginas do E-Commerce StyleStore

| Arquivo HTML | Função Principal | Elementos-Chave | Chamadas no `DOMContentLoaded` |
|---|---|---|---|
| `index.html` | Portal de entrada e ofertas gerais. | Carrossel de banners e grid de destaques. | `iniciarCarrosselBanners()` e `renderizarDestaques()`. |
| `feminina.html` | Vitrine da coleção feminina. | Grid `#grid-feminina`. | `renderizarCategoria('feminina')`. |
| `masculina.html` | Vitrine da coleção masculina. | Grid `#grid-masculina`. | `renderizarCategoria('masculina')`. |
| `infantil.html` | Vitrine da coleção infantil. | Grid `#grid-infantil`. | `renderizarCategoria('infantil')`. |
| `cliente.html` | Autenticação e acompanhamento de compras. | Formulário de login e tabela de pedidos. | `verificarSessaoCliente()`. |
| `vendedor.html` | Dashboard gerencial e emissão de dados. | Login, tabela geral e botões CSV/Excel/PDF. | `verificarSessaoVendedor()`. |

### Tabela 2: Tipos de Formatos de Exportação do Painel do Vendedor

| Formato | Botão / Evento | Tipo de Dado Gerado | Vantagem de Uso |
|---|---|---|---|
| **CSV** | `exportarCSV()` | Arquivo de texto separado por delimitadores, geralmente vírgulas (`.csv`). | Leve e compatível com diversos bancos de dados e programas de planilhas. |
| **Excel** | `exportarExcel()` | Arquivo de planilha, por exemplo `.xls` ou `.xlsx`, dependendo da implementação. | Ideal para contabilidade e análise de vendas. |
| **PDF** | `exportarPDF()` | Documento visual com layout fixo (`.pdf`). | Adequado para apresentação e impressão de relatórios gerenciais. |

---

## 8. Erros Comuns e Cuidados

### 8.1. Erro de digitação no evento de carregamento do DOM

**Incorreto:**

```javascript
document.addEventListener('DOMAContentLoader', () => {
    // Código
});
```

O nome do evento foi escrito incorretamente.

**Correto:**

```javascript
document.addEventListener('DOMContentLoaded', () => {
    // Código
});
```

### 8.2. Navegação com a classe `active` copiada sem alteração

**Incorreto:**

Deixar o link da página inicial com a classe `active` em todas as páginas:

```html
<a href="index.html" class="active">Home</a>
```

**Correto:**

Mover a classe `active` para o link correspondente à página atual.

Exemplo em `feminina.html`:

```html
<a href="index.html">Home</a>
<a href="feminina.html" class="active">Feminina</a>
<a href="masculina.html">Masculina</a>
```

### 8.3. Erros de digitação nos nomes de funções JavaScript

**Incorreto:**

```javascript
renderizarDestaqes();
VerificarSessaoCliente();
```

**Correto:**

```javascript
renderizarDestaques();
verificarSessaoCliente();
```

É importante respeitar o padrão *camelCase* e escrever os nomes das funções exatamente como foram declarados.

### 8.4. Links para arquivos de páginas inexistentes

**Incorreto:**

Criar o arquivo físico como:

```text
femenina.html
```

E tentar acessá-lo com:

```html
<a href="feminina.html">Feminina</a>
```

**Correto:**

Garantir que o nome do arquivo físico e o caminho definido no `href` sejam exatamente iguais:

```text
feminina.html
```

```html
<a href="feminina.html">Feminina</a>
```

---

## 9. Aprofundamento e Boas Práticas

### 9.1. Persistência de Dados com `localStorage`

Em aplicações MPA (*Multi-Page Applications*), quando mudamos de página, por exemplo, de `index.html` para `feminina.html`, as variáveis JavaScript da página anterior deixam de existir.

Isso acontece porque cada documento HTML possui seu próprio contexto de execução.

Para evitar que o carrinho de compras esvazie ao trocar de página, podemos utilizar o `localStorage`.

O `localStorage` permite guardar informações no navegador para que possam ser recuperadas posteriormente, inclusive depois de navegar para outro documento do mesmo site.

#### Salvando o carrinho

```javascript
// Salvando o carrinho no navegador
localStorage.setItem(
    'carrinhoStyleStore',
    JSON.stringify(carrinho)
);
```

#### Lendo o carrinho salvo

```javascript
// Lendo o carrinho salvo ao carregar qualquer página HTML
const carrinhoSalvo = JSON.parse(
    localStorage.getItem('carrinhoStyleStore')
) || [];
```

#### Entendendo as partes do código

- `localStorage.setItem()`: salva um valor no armazenamento local do navegador.
- `'carrinhoStyleStore'`: nome da chave usada para identificar os dados.
- `JSON.stringify(carrinho)`: transforma o array ou objeto em texto JSON para permitir seu armazenamento.
- `localStorage.getItem()`: recupera o valor armazenado.
- `JSON.parse()`: transforma o texto JSON novamente em um objeto ou array JavaScript.
- `|| []`: utiliza um array vazio caso não exista nenhum carrinho salvo.

**Resultado:** o carrinho pode continuar com os mesmos produtos quando o usuário navegar entre as páginas da loja.

**Atenção:** o `localStorage` não é um banco de dados seguro. Não deve ser utilizado para guardar senhas, dados sigilosos ou informações que precisem de proteção contra alterações do usuário.

### 9.2. Acessibilidade em Botões de Controle (`aria-label`)

No carrossel da página `index.html`, os botões utilizam caracteres especiais para representar as setas.

Exemplo:

```html
<button
    onclick="mudarSlide(-1)"
    aria-label="Slide Anterior">
    &#10094;
</button>
```

O atributo `aria-label` fornece um nome acessível ao botão.

Isso permite que softwares leitores de tela consigam explicar sua função para usuários com deficiência visual, mesmo quando o botão apresenta apenas um símbolo.

Outro exemplo:

```html
<button
    onclick="mudarSlide(1)"
    aria-label="Próximo Slide">
    &#10095;
</button>
```

**Boa prática:** sempre que um controle utilizar apenas um ícone ou símbolo, forneça uma descrição acessível de sua finalidade.

### 9.3. Componentes Reaproveitáveis entre Páginas

O projeto mantém estruturas semelhantes em várias páginas.

Por exemplo, o carrinho de compras aparece em:

- `index.html`
- `feminina.html`
- `masculina.html`
- `infantil.html`

As estruturas utilizam os mesmos identificadores e as mesmas funções JavaScript.

Isso permite que o arquivo global `main.js` controle o carrinho em diferentes páginas.

**Vantagem:** a lógica centralizada evita que seja necessário criar uma implementação completamente diferente do carrinho para cada categoria.

---

## 10. Guia Rápido de Memorização

| Objetivo | Código |
|---|---|
| **Evento de carregamento seguro do DOM** | `document.addEventListener('DOMContentLoaded', () => { ... });` |
| **Vincular CSS na subpasta** | `<link rel="stylesheet" href="css/style.css">` |
| **Vincular JS na subpasta** | `<script src="js/main.js"></script>` |
| **Link ativo no menu** | `<a href="pagina.html" class="active">Texto</a>` |
| **Mudar slide para trás** | `<button onclick="mudarSlide(-1)">` |
| **Mudar slide para frente** | `<button onclick="mudarSlide(1)">` |
| **Submeter formulário sem recarregar** | `<form onsubmit="funcao(event)">` com `event.preventDefault()` no JavaScript. |
| **Ocultar painel privado via CSS** | `.painel-escondido { display: none; }` |
| **Salvar dados no navegador** | `localStorage.setItem('chave', JSON.stringify(dados));` |
| **Recuperar dados do navegador** | `JSON.parse(localStorage.getItem('chave'))` |
| **Descrever botão com ícone** | `aria-label="Descrição do botão"` |

---

## 11. Resumo Relâmpago

1. A StyleStore foi estruturada como uma aplicação web de e-commerce multi-páginas (*MPA*), organizada na pasta `loja`.
2. A separação dos arquivos em pastas (`css/`, `img/`, `js/`) melhora a organização e a manutenção dos recursos do projeto.
3. O cabeçalho e os links de navegação são compartilhados por todas as páginas para manter a consistência visual.
4. A classe `active` no menu indica visualmente a seção em que o cliente está navegando.
5. O carrossel de banners da Home utiliza os eventos `onmouseenter` e `onmouseleave` para pausar e retomar a rotação automática.
6. As páginas de categorias (`feminina`, `masculina` e `infantil`) utilizam a renderização dinâmica de produtos por categoria.
7. O botão flutuante e o modal do carrinho de compras estão presentes em todas as páginas públicas do e-commerce.
8. As telas de cliente e vendedor utilizam formulários de autenticação que controlam a exibição dos painéis privados.
9. O painel do vendedor disponibiliza botões para exportação do histórico de vendas em CSV, Excel e PDF.
10. O evento `DOMContentLoaded` garante que as funções de inicialização sejam executadas após a construção do DOM.

---

## 12. Resultado da Aula

Nesta aula, desenvolvi a estrutura HTML de uma loja virtual chamada **StyleStore**, organizando suas páginas e preparando os componentes para receber funcionalidades em JavaScript.

| Área do Projeto | O que foi estruturado |
|---|---|
| **Página Inicial** | Cabeçalho, carrossel de banners e vitrine de destaques. |
| **Categorias** | Páginas separadas para produtos femininos, masculinos e infantis. |
| **Carrinho** | Botão flutuante, contador de produtos e modal de compras. |
| **Área do Cliente** | Formulário de login e tabela de histórico de pedidos. |
| **Área do Vendedor** | Formulário de login, painel gerencial e tabela de vendas. |
| **Relatórios** | Botões preparados para exportação em CSV, Excel e PDF. |
| **Organização** | Separação dos arquivos HTML, CSS, JavaScript e imagens. |

### Funcionalidades que dependem do JavaScript

O HTML já contém os elementos e as chamadas das funções, mas a implementação dessas funções deverá estar no arquivo `js/main.js`.

| Funcionalidade | Funções necessárias |
|---|---|
| **Carrossel** | `iniciarCarrosselBanners()`, `mudarSlide()`, `pausarCarrossel()` e `iniciarCarrosselAuto()`. |
| **Vitrine de Destaques** | `renderizarDestaques()`. |
| **Vitrines por Categoria** | `renderizarCategoria()`. |
| **Carrinho de Compras** | `abrirModalCarrinho()`, `fecharModalCarrinho()` e `finalizarCompra()`. |
| **Login do Cliente** | `realizarLoginCliente()` e `verificarSessaoCliente()`. |
| **Saída do Cliente** | `realizarLogoutCliente()`. |
| **Login do Vendedor** | `realizarLoginVendedor()` e `verificarSessaoVendedor()`. |
| **Saída do Vendedor** | `realizarLogoutVendedor()`. |
| **Exportação de Relatórios** | `exportarCSV()`, `exportarExcel()` e `exportarPDF()`. |

**Observação:** esta aula apresenta a estrutura HTML e as chamadas das funções. O código completo de `style.css` e `main.js` não está incluído neste material.

**Conclusão:** nesta aula, aprendi a organizar uma aplicação web de e-commerce com múltiplas páginas, componentes globais, vitrines temáticas e painéis administrativos. A estrutura criada prepara a StyleStore para receber funcionalidades dinâmicas, controlar dados entre páginas e oferecer uma experiência de navegação mais completa.