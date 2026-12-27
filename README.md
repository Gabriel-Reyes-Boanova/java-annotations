# Java e Spring Boot: Base de Conhecimento

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=25&duration=3000&pause=1000&color=6DB33F&center=true&vCenter=true&width=650&lines=Anota%C3%A7%C3%B5es+de+Java+e+Spring+Boot;Do+Controller+ao+Spring+Security;Um+conceito+por+vez." alt="Texto animado" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white" alt="Spring" />
  <img src="https://img.shields.io/badge/Base%20de%20Conhecimento-Em%20Andamento-8250DF?style=for-the-badge&logo=bookstack&logoColor=white" alt="Base de Conhecimento em andamento" />
</p>

<p align="center">
  <b>Guias de estudo sobre o desenvolvimento de APIs REST com Java e Spring Boot.</b> <br />
  Cada tema tem explicação do conceito, código completo comentado, armadilhas comuns e boas práticas.
</p>

---

## Sobre o projeto

Este repositório reúne os guias que escrevo enquanto aprendo o ecossistema Spring. Cada arquivo trata de uma peça de uma API real, seguindo o caminho de uma requisição: o **Controller** recebe a chamada, o **DTO** define o formato dos dados, a **Entity** e o **Repository** cuidam da persistência, o **Spring Security** protege as rotas e o tratamento de **exceções** devolve respostas de erro consistentes.

A ideia é que os guias sirvam tanto como material de estudo quanto como consulta rápida na hora de montar um projeto, sem precisar reaprender o assunto a cada vez.

<p align="center">
  <img src="https://img.shields.io/badge/Aprender-Praticando-6DB33F?style=flat-square" alt="Aprender praticando" />
  <img src="https://img.shields.io/badge/Documentar-O%20Essencial-8250DF?style=flat-square" alt="Documentar o essencial" />
  <img src="https://img.shields.io/badge/Evoluir-Sempre-ED8B00?style=flat-square" alt="Evoluir sempre" />
</p>

<p align="center"><i>Aprender praticando. Documentar o que importa. Evoluir sempre.</i></p>

---

## Tecnologias abordadas

<p align="center">
  <img src="https://img.shields.io/badge/Java-17%2B-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 17 ou superior" />
  <img src="https://img.shields.io/badge/Spring%20Boot-3.x%20%7C%204.x-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot 3.x e 4.x" />
  <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" alt="Spring Security" />
  <img src="https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring Data JPA" />
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white" alt="Flyway" />
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black" alt="Swagger e OpenAPI" />
  <img src="https://img.shields.io/badge/Lombok-BC4521?style=flat-square&logoColor=white" alt="Lombok" />
</p>

---

## Conteúdo

### Camadas da aplicação

Os guias seguem o caminho percorrido por uma requisição dentro de uma API Spring Boot.

<table>
  <thead>
    <tr>
      <th align="left">Guia</th>
      <th align="left">O que cobre</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="spring/fundamentos/fundamentos-spring.md"><b>Fundamentos do Spring</b></a></td>
      <td>IoC, injeção de dependência, beans e profiles.</td>
    </tr>
    <tr>
      <td><a href="spring/controller/controller.md"><b>Controller</b></a></td>
      <td>Métodos HTTP, códigos de status, <code>ResponseEntity</code>, <code>@RestController</code>, tratamento de erros e como testar.</td>
    </tr>
    <tr>
      <td><a href="spring/controller/mecontroller.md"><b>MeController</b></a></td>
      <td>Endpoint do usuário logado, DTO de resposta com <code>record</code>, cache de respostas pessoais e variante com Resource Server.</td>
    </tr>
    <tr>
      <td><a href="spring/dto/dto.md"><b>DTO</b></a></td>
      <td>Por que não expor a entidade, tipos de DTO, mapeamento, projeções, validação, paginação e atualização com PUT e PATCH.</td>
    </tr>
    <tr>
      <td><a href="spring/entity/entidades.md"><b>Entities</b></a></td>
      <td>Anatomia de uma entidade JPA, relacionamentos, entidade base com auditoria e entidades para o Spring Security.</td>
    </tr>
    <tr>
      <td><a href="spring/repository/repository.md"><b>Repository</b></a></td>
      <td>JPA, Hibernate e Spring Data JPA, query methods, <code>@Query</code>, projeções, carregamento LAZY e EAGER e transações.</td>
    </tr>
    <tr>
      <td><a href="spring/repository/paginacao-ordenacao.md"><b>Paginação e ordenação</b></a></td>
      <td><code>Pageable</code> e <code>Sort</code>, diferença entre <code>Page</code>, <code>Slice</code> e <code>List</code>, e como devolver a página como JSON.</td>
    </tr>
    <tr>
      <td><a href="spring/spring-exceptions/spring-exceptions.md"><b>Exceções</b></a></td>
      <td>Como o Spring trata exceções por dentro, exceções próprias, erros de validação, de banco, de segurança e de APIs externas.</td>
    </tr>
  </tbody>
</table>

### Spring Security e autenticação

Do primeiro login em memória até tokens JWT e provedores de identidade, em ordem crescente de complexidade.

<table>
  <thead>
    <tr>
      <th align="left">Guia</th>
      <th align="left">O que cobre</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="spring/dependencias/security/SECURITY-RESUMO.md"><b>Fundamentos</b></a></td>
      <td>Autenticação e autorização, fluxo de segurança, componentes principais, roles e armazenamento seguro de senhas.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/security/spring-security-config-inicial.md"><b>Configuração inicial</b></a></td>
      <td><code>UserDetails</code>, <code>InMemoryUserDetailsManager</code>, <code>UserDetailsService</code>, <code>PasswordEncoder</code>, restrição de rotas e segurança por método.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/security/spring-security-config-mediano.md"><b>Autenticação com JDBC</b></a></td>
      <td><code>JdbcUserDetailsManager</code>, esquema padrão do banco, SQL para PostgreSQL e comparação entre JDBC e JPA.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/security/spring-security-atual.md"><b>Arquitetura atual</b></a></td>
      <td>Modelo próprio de usuário, <code>AuthenticationProvider</code>, <code>SecurityFilterChain</code>, method security e sessão x stateless.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/security/auth0.md"><b>JWT e Auth0</b></a></td>
      <td>JWT em profundidade, bibliotecas Auth0 e JJWT, Resource Server nativo, Auth0 como provedor de identidade e requisições com tokens.</td>
    </tr>
  </tbody>
</table>

### Dependências e integrações

<table>
  <thead>
    <tr>
      <th align="left">Guia</th>
      <th align="left">O que cobre</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="spring/dependencias/validation/VALIDATE-RESUMO.md"><b>Validation</b></a></td>
      <td>Bean Validation, diferença entre <code>@Valid</code> e <code>@Validated</code>, validação em DTOs, objetos relacionados e validações personalizadas.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/lombok/lombok.md"><b>Lombok</b></a></td>
      <td>Principais anotações, uso com JPA, comparação com <code>record</code> e armadilhas comuns.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/flyway/flyway.md"><b>Flyway</b></a></td>
      <td>Versionamento do banco com migrations, nomenclatura, baseline para bancos existentes e uso em produção.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/banco-de-dados/h2.md"><b>H2 Database</b></a></td>
      <td>Banco em memória e em arquivo, console H2 e testes com JPA.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/swagger/swagger.md"><b>Swagger e OpenAPI</b></a></td>
      <td>Documentação com springdoc, schemas, DTOs documentados e autenticação JWT na interface.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/email/spring-email.md"><b>E-mail</b></a></td>
      <td><code>JavaMailSender</code>, SMTP, mensagens HTML com anexos, templates Thymeleaf, envio assíncrono e provedores por API.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/gerando-arquivos/spring-excell.md"><b>Planilhas Excel</b></a></td>
      <td>Apache POI, estilos, arquivos grandes com <code>SXSSFWorkbook</code>, exportador genérico e importação de planilhas.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/gerando-arquivos/spring-pdf.md"><b>Geração de PDF</b></a></td>
      <td>OpenPDF, iText e JasperReports, licenças, comparativo entre as opções e entrega do arquivo pelo Controller.</td>
    </tr>
    <tr>
      <td><a href="spring/dto/mapstruct.md"><b>MapStruct</b></a></td>
      <td>Conversão entre entidade e DTO gerada na compilação.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/spring-ai/spring-ai.md"><b>Spring AI</b></a></td>
      <td>ChatClient, ferramentas, memória, RAG, MCP e agentes.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/langchain4j/langchain4j.md"><b>LangChain4j</b></a></td>
      <td>AI Services, ferramentas, RAG e agentes.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/automacao/automacao.md"><b>Automação</b></a></td>
      <td>Eventos, agendamento, Spring Batch e Quartz.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/actuator/actuator.md"><b>Actuator</b></a></td>
      <td>Monitoramento da aplicação.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/logs/spring-log.md"><b>Logs</b></a></td>
      <td>Registro de eventos da aplicação.</td>
    </tr>
    <tr>
      <td><a href="spring/dependencias/cache-redis/spring-cache-redis.md"><b>Cache com Redis</b></a></td>
      <td>Cache no Spring usando Redis.</td>
    </tr>
    <tr>
      <td><a href="spring/env/dotenv.md"><b>Variáveis de ambiente</b></a></td>
      <td>Arquivo <code>.env</code> e configuração.</td>
    </tr>
  </tbody>
</table>

### Configuração do projeto e consumo de APIs

<table>
  <thead>
    <tr>
      <th align="left">Guia</th>
      <th align="left">O que cobre</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="spring/arquivos-importantes/arquivos-resumo.md"><b>Arquivos importantes</b></a></td>
      <td><code>pom.xml</code>, wrappers, <code>application.properties</code> e <code>application.yml</code>, profiles e o que vai ou não para o GitHub.</td>
    </tr>
    <tr>
      <td><a href="spring/requisicoes/requisicoes.md"><b>Requisições em Java</b></a></td>
      <td>Consumo de APIs com o <code>HttpClient</code> nativo, conversão de JSON, tratamento de erros e requisições assíncronas.</td>
    </tr>
    <tr>
      <td><a href="spring/requisicoes/requisicoes-spring.md"><b>Requisições no Spring</b></a></td>
      <td><code>RestClient</code>, HTTP Interface, <code>WebClient</code>, interceptors, resiliência e um exemplo completo de consulta de CEP.</td>
    </tr>
  </tbody>
</table>

### Java

<table>
  <thead>
    <tr>
      <th align="left">Guia</th>
      <th align="left">O que cobre</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="java/fundamentos/poo.md"><b>POO</b></a></td>
      <td>Classes, interfaces, herança, polimorfismo, records e enums.</td>
    </tr>
    <tr>
      <td><a href="java/collections/collections.md"><b>Collections</b></a></td>
      <td>List, Set, Map e os métodos da classe Collections.</td>
    </tr>
    <tr>
      <td><a href="java/collections/comparator.md"><b>Comparator</b></a></td>
      <td>Ordenação personalizada e seus métodos.</td>
    </tr>
    <tr>
      <td><a href="java/optional/optional.md"><b>Optional</b></a></td>
      <td>Como tratar valores que podem não existir.</td>
    </tr>
    <tr>
      <td><a href="java/excecoes/excecoes.md"><b>Exceções em Java</b></a></td>
      <td>Checked, unchecked e try-with-resources.</td>
    </tr>
    <tr>
      <td><a href="java/java-intermediario/generics.md"><b>Generics</b></a></td>
      <td>Tipos parametrizados.</td>
    </tr>
    <tr>
      <td><a href="java/java-intermediario/lambdas.md"><b>Lambdas</b></a></td>
      <td>Expressões lambda.</td>
    </tr>
    <tr>
      <td><a href="java/java-intermediario/streams.md"><b>Streams</b></a></td>
      <td>API de Streams.</td>
    </tr>
    <tr>
      <td><a href="java/classes/strings/explicacao-string.md"><b>String</b></a></td>
      <td>Como a classe funciona.</td>
    </tr>
    <tr>
      <td><a href="java/classes/strings/metodos-string.md"><b>Métodos de String</b></a></td>
      <td>Referência dos métodos.</td>
    </tr>
    <tr>
      <td><a href="java/classes/strings/explicacao-stringbuilder.md"><b>StringBuilder</b></a></td>
      <td>Como a classe funciona.</td>
    </tr>
    <tr>
      <td><a href="java/classes/strings/metodos-stringbuilder.md"><b>Métodos de StringBuilder</b></a></td>
      <td>Referência dos métodos.</td>
    </tr>
    <tr>
      <td><a href="java/classes/strings/regex.md"><b>Regex</b></a></td>
      <td>Expressões regulares.</td>
    </tr>
    <tr>
      <td><a href="java/classes/wrappers/explicacao-wrappers.md"><b>Wrappers</b></a></td>
      <td>As oito classes, onde são usadas, autoboxing, cache e armadilhas.</td>
    </tr>
    <tr>
      <td><a href="java/classes/wrappers/metodos-wrappers.md"><b>Métodos dos Wrappers</b></a></td>
      <td>Referência dos métodos.</td>
    </tr>
    <tr>
      <td><a href="java/classes/datas-horas/explicacao-datas-horas.md"><b>Datas e horários</b></a></td>
      <td>API <code>java.time</code>, qual classe usar, API antiga e mapeamento com JPA.</td>
    </tr>
    <tr>
      <td><a href="java/classes/datas-horas/metodos-datas-horas.md"><b>Métodos de datas e horários</b></a></td>
      <td>Referência dos métodos.</td>
    </tr>
    <tr>
      <td><a href="java/classes/localizacao/explicacao-localizacao.md"><b>Localização</b></a></td>
      <td>Internacionalização, <code>Locale</code>, arquivos de mensagens e uso no Spring Boot.</td>
    </tr>
    <tr>
      <td><a href="java/classes/localizacao/metodos-localizacao.md"><b>Métodos de localização</b></a></td>
      <td>Referência dos métodos.</td>
    </tr>
    <tr>
      <td><a href="java/threads/resumo-threads.md"><b>Threads</b></a></td>
      <td>Resumo sobre threads.</td>
    </tr>
    <tr>
      <td><a href="java/threads/vitual-threads.md"><b>Virtual threads</b></a></td>
      <td>Threads virtuais.</td>
    </tr>
    <tr>
      <td><a href="java/fundamentos/relacionamentos.md"><b>Relacionamentos</b></a></td>
      <td>Associação, agregação e composição.</td>
    </tr>
    <tr>
      <td><a href="java/exercicios/exercicios-poo.md"><b>Exercícios de POO</b></a></td>
      <td>Desafios com dicas.</td>
    </tr>
  </tbody>
</table>

### Testes

Todas as ferramentas de teste em um só lugar.

<table>
  <thead>
    <tr>
      <th align="left">Guia</th>
      <th align="left">O que cobre</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="spring/testes/testes.md"><b>Testes</b></a></td>
      <td>JUnit, Mockito, MockMvc e Testcontainers.</td>
    </tr>
  </tbody>
</table>

### Boas práticas e arquitetura

Valem para Java e para Spring.

<table>
  <thead>
    <tr>
      <th align="left">Guia</th>
      <th align="left">O que cobre</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="boas-praticas/solid.md"><b>SOLID</b></a></td>
      <td>Os cinco princípios com exemplos.</td>
    </tr>
    <tr>
      <td><a href="boas-praticas/clean-code.md"><b>Clean Code</b></a></td>
      <td>Nomes, métodos, comentários, DRY, KISS e YAGNI.</td>
    </tr>
    <tr>
      <td><a href="boas-praticas/design-patterns.md"><b>Design Patterns</b></a></td>
      <td>Strategy, Factory, Builder e Adapter.</td>
    </tr>
    <tr>
      <td><a href="boas-praticas/arquitetura.md"><b>Arquitetura</b></a></td>
      <td>Camadas, por funcionalidade e hexagonal.</td>
    </tr>
    <tr>
      <td><a href="boas-praticas/acoplamento-coesao.md"><b>Acoplamento e coesão</b></a></td>
      <td>Como organizar dependências.</td>
    </tr>
    <tr>
      <td><a href="boas-praticas/refatoracao.md"><b>Refatoração</b></a></td>
      <td>Separando uma God Class.</td>
    </tr>
  </tbody>
</table>

---

## Por onde começar

Quem está chegando agora pode seguir esta ordem:

1. **POO**, **Wrappers**, **Collections**, **Comparator**, **Optional** e **Exceções em Java**, a base da linguagem.
2. **Lambdas**, **Streams** e **Generics**.
3. **Fundamentos do Spring** e **Arquivos importantes**.
4. **Controller**, **DTO**, **Entities** e **Repository**, o núcleo da API.
5. **Validation**, **Exceções no Spring** e **Testes**.
6. **SOLID**, **Clean Code** e **Arquitetura**.
7. **Spring Security** e as demais dependências, conforme o projeto.

---

## Organização

```text
java-annotations/
├── boas-praticas/
├── java/
│   ├── classes/
│   │   ├── datas-horas/
│   │   ├── localizacao/
│   │   ├── strings/
│   │   └── wrappers/
│   ├── collections/
│   ├── excecoes/
│   ├── exercicios/
│   ├── fundamentos/
│   ├── java-intermediario/
│   ├── optional/
│   └── threads/
├── spring/
│   ├── arquivos-importantes/
│   ├── controller/
│   ├── dependencias/
│   │   ├── actuator/
│   │   ├── automacao/
│   │   ├── banco-de-dados/
│   │   ├── cache-redis/
│   │   ├── email/
│   │   ├── flyway/
│   │   ├── gerando-arquivos/
│   │   ├── langchain4j/
│   │   ├── logs/
│   │   ├── lombok/
│   │   ├── security/
│   │   ├── spring-ai/
│   │   ├── swagger/
│   │   └── validation/
│   ├── dto/
│   ├── entity/
│   ├── env/
│   ├── fundamentos/
│   ├── repository/
│   ├── requisicoes/
│   ├── spring-exceptions/
│   └── testes/
└── README.md
```

---

## Estatísticas do GitHub

<p align="center">
  <a href="https://github.com/Gabriel-Reyes-Boanova">
    <img height="180" src="https://github-readme-stats.vercel.app/api?username=Gabriel-Reyes-Boanova&show_icons=true&theme=github_dark&hide_border=true&rank_icon=github" alt="Estatísticas do GitHub" />
  </a>
  <a href="https://github.com/Gabriel-Reyes-Boanova">
    <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Gabriel-Reyes-Boanova&layout=compact&theme=github_dark&hide_border=true" alt="Linguagens mais usadas" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/Gabriel-Reyes-Boanova?tab=repositories">
    <img src="https://img.shields.io/badge/Explorar-Meus%20Reposit%C3%B3rios-6DB33F?style=for-the-badge&logo=github&logoColor=white" alt="Explorar meus repositórios" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/Gabriel-Reyes-Boanova">
    <img src="https://img.shields.io/badge/Gabriel--Reyes--Boanova-181717?style=flat-square&logo=github&logoColor=white" alt="Gabriel-Reyes-Boanova no GitHub" />
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6DB33F,100:173D2B&height=120&section=footer" width="100%" alt="Banner de rodapé" />
</p>