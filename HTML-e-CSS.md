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