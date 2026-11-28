<div align="center">

# API 6º Semestre - 02/2026

<a href="https://github.com/Pragma-Co/indice" target="_blank">
  <img src="https://img.shields.io/badge/Repositório-555555?style=for-the-badge&logo=github&logoColor=white">
</a>

### Parceiro Acadêmico:
**FATEC São José dos Campos - Prof. Jessen Vidal**

### Empresa Parceira:
**Akaer**

</div>

---

## Resumo do Projeto

Desenvolvimento da plataforma **Índice** para a Akaer. A solução tem como objetivo otimizar a busca e o acesso a documentos e normas técnicas da empresa, que atualmente se encontram dispersos em um sistema onde os usuários consomem muito tempo até encontrar o documento que realmente atende sua demanda — muitas vezes sendo necessário ler páginas de diversos arquivos antes de identificar o correto. Por meio do uso de Inteligência Artificial e Machine Learning, o Índice estabelece correlações entre a pesquisa do usuário e os documentos que possam corresponder ao desejado, agilizando e tornando mais precisa a localização da informação. A plataforma conta com tela de pesquisa (campo textual e filtros pré-determinados), fluxo de upload de documentos em três etapas, listagens de documentos do usuário e do sistema, visualização de detalhes com controle de permissão de acesso, fluxo de nova revisão de documentos e telas administrativas para controle de permissões e de usuários. Dessa forma, além de acelerar a consulta, o Índice garante segurança e autorização no acesso aos documentos, permitindo que perfis autorizados decidam quem pode visualizar cada documento e estabeleçam a relação entre as áreas da empresa, apoiando a gestão documental e a tomada de decisão.

---

## Problema

A Akaer possui um sistema com diversos documentos e normas que seus usuários podem acessar. O problema atual está no tempo que os clientes demoram realizando buscas até chegar aos documentos que realmente precisam — muitas vezes é necessário ler páginas de diversos documentos até descobrir se aquele é o documento que vai atender sua demanda. Além disso, hoje os documentos não possuem segurança e autorização para serem visualizados, o que pode acarretar em problemas de segurança.

---

## Solução

Utilizando IA e machine learning, o sistema **Índice** monta correlações entre a pesquisa do usuário e os documentos que possam corresponder ao desejado. A plataforma dispõe de uma **tela de pesquisa** com campo textual e filtros pré-determinados, de um **fluxo de upload de documentos** e de **login com diferentes perfis de usuário**, de forma que alguns perfis possam controlar os demais e decidir níveis de autorização (quem pode ver qual documento) e a relação entre as áreas da empresa.

---

## Tecnologias Adotadas

<p>
  <img src="https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" />
  <img src="https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white" />
  <img src="https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" />
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" />
</p>

### Tecnologias e Ferramentas Utilizadas

**Frontend**
- **Vue 3 (TypeScript):** Framework web utilizado para construir o frontend da plataforma, com foco na interatividade das telas de pesquisa, listagens e visualização de documentos.
- **Vite:** Ferramenta de build e servidor de desenvolvimento utilizada no frontend, proporcionando maior velocidade no desenvolvimento e no carregamento da aplicação.
- **Vitest:** Framework de testes utilizado no frontend para garantir a qualidade dos componentes e da lógica da interface.

**Backend**
- **Django:** Framework web em Python utilizado no backend para desenvolvimento da API, responsável pela lógica de negócio, autenticação, controle de permissões e gerenciamento dos documentos.
- **Pytest:** Framework de testes utilizado no backend para validação das regras de negócio e dos endpoints da API.
- **Swagger:** Documentação interativa da API, facilitando o entendimento e o teste dos endpoints.

**Bancos de Dados**
- **PostgreSQL:** Banco de dados relacional utilizado para armazenar os dados estruturados da plataforma, como usuários, permissões e metadados dos documentos.
- **MongoDB:** Banco de dados NoSQL utilizado para armazenar os documentos e conteúdos não estruturados, apoiando a busca e a correlação feita pela IA.

**Infraestrutura**
- **Docker:** Plataforma de containerização utilizada para padronizar o ambiente de desenvolvimento e facilitar o deploy da aplicação.

**Design e Prototipação**
- **Figma:** Ferramenta de design utilizada para prototipação e validação da interface com o cliente.

**Versionamento e Colaboração**
- **Git:** Sistema de controle de versionamento distribuído utilizado para gerenciar o código-fonte do projeto, permitindo rastreamento de alterações, trabalho em paralelo por meio de branches e colaboração entre os membros da equipe.
- **GitHub:** Plataforma de hospedagem de repositórios Git utilizada para armazenar o código-fonte do projeto, gerenciar issues, pull requests, revisões de código e a documentação do projeto na Wiki.

**Gestão Ágil**
- **Jira:** Ferramenta de gestão ágil utilizada para o quadro Scrum, rastreamento de tarefas, colunas de fluxo (Ready for Sprint, Blocked, Done) e definição de prioridades pelo PO.
---

## Metodologia

O projeto foi desenvolvido com a metodologia Scrum, em sprints de três semanas, por uma equipe de sete integrantes: um Product Owner (PO), um Scrum Master (SM) e cinco desenvolvedores. As responsabilidades de cada papel, os acordos de trabalho e os registros das sprints foram documentados na Wiki do repositório, nas seções Team Roles, Team Agreements e Sprint Documentation.

**Organização do trabalho:** as responsabilidades dos Developers, PO e SM foram definidas na documentação do projeto. Uma tarefa só podia ser iniciada após o cumprimento dos critérios de Definition of Ready (DoR) e deveria ser selecionada da coluna "Ready for Sprint", respeitando a priorização definida pelo PO. Cada integrante trabalhava em uma tarefa por vez, e as atividades de code review tinham prioridade sobre a seleção de novas tarefas. Quando havia alguma dependência que impedia o andamento de uma atividade, ela era sinalizada na coluna "Blocked".

**Cerimônias:** a equipe realizou Sprint Planning, Daily, Sprint Review e Retrospectiva. As reuniões diárias ocorriam em três momentos semanais: uma presencial e duas escritas, de forma assíncrona. A participação e a conduta dos integrantes seguiam o Acordo de Time, que estabelecia um sistema de pontuação para infrações e a aplicação progressiva de consequências.

**Rastreabilidade e qualidade:** as atividades eram registradas por meio de issues e Pull Requests (PRs) no GitHub. Os títulos seguiam um padrão que identificava o número da issue relacionada, como `feat(#57)` e `fix(#109)`, enquanto as labels `enhancement` e `bug` eram utilizadas para classificar as demandas. Todo código precisava passar por um Pull Request, com revisão e aprovação antes do merge. Ao final de cada sprint, também era criado um PR de encerramento nos repositórios, como o registro "Fim da sprint 3".

**Gestão da capacidade:** antes do início de cada sprint, os integrantes registravam a quantidade de horas semanais disponíveis para as atividades do projeto, considerando os compromissos fora do horário das aulas da Fatec. Na Sprint 1, por exemplo, a disponibilidade total registrada pela equipe foi de 183 horas. Essas informações eram utilizadas para definir o volume de atividades previsto para cada sprint.

---

## Contribuições Individuais

Atuei como **Scrum Master** da equipe Pragma ao longo do 6º semestre, no desenvolvimento do projeto Índice ([repositórios da organização](https://github.com/Pragma-Co)). Minha contribuição esteve concentrada na condução do processo ágil — estruturação de cerimônias, papéis, regras de convivência do time e acompanhamento de impedimentos —, sem contribuição de código como autor. Também atuei como revisor de código, com **6 Pull Requests revisados e aprovados** nos repositórios de backend e frontend.

---

<details>
<summary><b>Estruturação de Papéis e Processo (Team Roles)</b></summary>

Documentei e formalizei as responsabilidades de cada papel do time na Wiki do projeto: Developers, PO (Product Owner) e SM (Scrum Master). Defini as regras de fluxo de trabalho dos desenvolvedores, como só iniciar uma tarefa com o DoR completo, priorizar cards da coluna "Ready for Sprint" conforme o PO, trabalhar em uma tarefa por vez, priorizar code review antes de puxar nova tarefa, e mover para "Blocked" em caso de dependência. Defini também o papel do PO, com o acionamento de cancelamento e replanejamento de Sprint caso um card do Goal fique bloqueado e não possa ser entregue, além do meu próprio papel de SM, focado no acompanhamento de impedimentos nas tarefas da sprint atual e das próximas, atuando como ponto de apoio para garantir que o produto avançasse conforme o esperado. Levantei e registrei a capacidade do time (Team Capacity) para a Sprint 1, consolidando as horas semanais dedicadas ao projeto por cada membro fora do horário de Fatec, totalizando 183h de capacidade para a sprint.

</details>

<details>
<summary><b>Definição de Acordos de Time (Team Agreements)</b></summary>

Criei o documento de Acordo de Time, estabelecendo regras de conduta, responsabilidades e consequências para o não cumprimento de obrigações durante as Sprints, com a entrega obrigatória de tarefas como pilar central do projeto. Estruturei um sistema de pontuação por infrações em cerimônias (ausência em daily presencial ou online, Sprint Planning, Sprint Review e Retrospectiva), com pontos que resetam a cada Sprint, além dos respectivos limites e consequências (advertência verbal, advertência formal com plano de recuperação, e desligamento do grupo por quebra do acordo). Defini também a cadência de dailies do time: uma daily presencial semanal e duas dailies escritas e assíncronas, das quais fui responsável por abrir a cerimônia às 8h e encerrar às 23h59, além do processo de assembleia para casos extraordinários não previstos nas regras. Fiquei responsável pelo registro da pontuação do time em planilha/software compartilhado, com prazo de 24h após o fim de cada cerimônia para atualização da documentação.

</details>

<details>
<summary><b>Condução das Cerimônias e Gestão da Sprint</b></summary>

Conduzi as cerimônias de Sprint Planning, Daily, Sprint Review e Retrospectiva, documentei o Sprint Backlog e acompanhei o burndown ao longo das Sprints do projeto.

</details>

<details>
<summary><b>Acompanhamento de Impedimentos</b></summary>

Atuei como ponto de apoio do time para identificação e remoção de impedimentos nas tarefas da sprint atual e das próximas sprints, com foco em garantir que o desenvolvimento do produto avançasse sem bloqueios prolongados.

</details>

<details>
<summary><b>Code Review</b></summary>

Embora não tenha contribuído com código como autor, atuei como revisor nos dois repositórios do projeto, com **6 Pull Requests revisados e aprovados** entre setembro e novembro, acompanhando a evolução do produto.

**Frontend ([frontend-indice](https://github.com/Pragma-Co/frontend-indice))**

| PR | Título | Autor |
|---|---|---|
| [#3](https://github.com/Pragma-Co/frontend-indice/pull/3) | feat(#9): implement the document upload interface | ahlesk |
| [#28](https://github.com/Pragma-Co/frontend-indice/pull/28) | feat(#67): replace actions menu with new revision button | LuizHRFerreira |
| [#54](https://github.com/Pragma-Co/frontend-indice/pull/54) | Fim da sprint 3 🏁 | DaviSFS21 |

**Backend ([backend-indice](https://github.com/Pragma-Co/backend-indice))**

| PR | Título | Autor |
|---|---|---|
| [#28](https://github.com/Pragma-Co/backend-indice/pull/28) | feat(#57): endpoint of personal data | BispoJPM |
| [#31](https://github.com/Pragma-Co/backend-indice/pull/31) | feat(#54): create model and seed | augustopiatto |
| [#55](https://github.com/Pragma-Co/backend-indice/pull/55) | Fim da sprint 3 🏁 | DaviSFS21 |

</details>

---

## Funcionamento

A plataforma **Índice** possui três níveis de acesso, que determinam as funcionalidades disponíveis para cada perfil de usuário:

- **Admin:** responsável pela administração geral da plataforma.
- **Gestor:** responsável pela gestão dos documentos e colaboradores de sua área.
- **Autor:** responsável pelo envio e gerenciamento dos documentos que produz.

As seções a seguir apresentam as telas da plataforma, suas funcionalidades e os respectivos perfis de acesso.

### Tela de Início (Pesquisa Simples)

Disponível para os perfis **Gestor** e **Autor**, permite pesquisar documentos por data, área, tipo de documento e termo de busca. Para o perfil Autor, também apresenta atalhos para o envio de arquivos e a consulta dos documentos enviados.

### Fluxo de Upload

Disponível para o perfil **Autor**, permite enviar documentos nos formatos PDF, DOCX, JPEG e PNG. Após o envio, a IA sugere a disciplina, o tipo de documento e as áreas relacionadas ao arquivo. O usuário deve informar os seguintes dados:

- Projeto associado;
- Título;
- Descrição;
- Nível de confidencialidade do documento: público, confidencial ou sigiloso.

A definição da confidencialidade determina como o acesso ao documento será configurado. Para documentos **confidenciais**, o autor pode selecionar grupos de acesso que poderão visualizá-los. Nos documentos **sigilosos**, é necessário selecionar usuários específicos da base. O usuário também pode revisar e alterar as sugestões feitas pela IA antes de concluir o cadastro.

### Tela de Resultados

Disponível para os perfis **Gestor** e **Autor**, reúne filtros por tipo de documento, área, disciplina, status, data de emissão e termo de busca. Quando a pesquisa utiliza um termo, a plataforma apresenta um resumo gerado por IA com base nos resultados encontrados e nos termos pesquisados.

A exibição dos documentos considera as permissões do usuário logado, respeitando os níveis de confidencialidade público, confidencial e sigiloso. Nessa tela, também é possível:

- Favoritar documentos, que passam a ser exibidos na tela de Favoritos;
- Solicitar uma nova revisão do documento.

### Tela de Detalhes do Documento

Disponível para os perfis **Gestor** e **Autor**, apresenta as informações do documento, sua imagem e outros documentos relacionados ao mesmo projeto, disciplina ou área. Também permite consultar o histórico de versões e solicitar uma nova revisão.

Como medida de proteção dos documentos, a plataforma bloqueia a captura de tela, o download e o compartilhamento. O acesso aos detalhes também depende das permissões do usuário, considerando seu grupo de acesso e sua área de atuação. Quando não possui permissão para visualizar um documento, o usuário pode solicitar acesso ao gestor responsável. O pedido fica disponível na tela de Revisões.

### Tela de Favoritos

Disponível para os perfis **Gestor** e **Autor**, reúne os documentos que o usuário marcou como favoritos na tela de Resultados.

### Tela de Documentos

Disponível para o perfil **Autor**, apresenta a relação de documentos enviados pelo próprio usuário por meio do fluxo de upload.

### Notificações

Disponível para os perfis **Gestor** e **Autor**, fica localizada na barra de navegação e apresenta atualizações relacionadas aos documentos aos quais o usuário tem acesso. Entre elas estão notificações de novas revisões, solicitações de acesso e aprovações. Ao selecionar uma notificação, o usuário é direcionado ao documento correspondente.

### Tela de Perfil

Disponível para os perfis **Gestor** e **Autor**, apresenta os dados da conta do usuário e oferece as seguintes opções:

- Alterar nome, sobrenome e e-mail;
- Solicitar a exclusão da conta;
- Consultar o histórico de termos de adesão.

### Tela de Revisões

Disponível para o perfil **Gestor**, organiza as solicitações em três abas:

1. **Revisões técnicas pendentes:** apresenta os documentos da área sob responsabilidade do gestor que aguardam aprovação de uma alteração no arquivo.
2. **Pedidos de acesso a documentos restritos:** reúne as solicitações de acesso feitas por usuários do perfil Autor aos documentos da área do gestor.
3. **Histórico:** registra as alterações realizadas nas duas outras abas.

### Tela de Colaboradores

Disponível para o perfil **Gestor**, apresenta os autores vinculados à sua área e permite editar seus respectivos cadastros.
---

## Aprendizados Efetivos

A atuação como Scrum Master no projeto **Índice** tem proporcionado experiência prática em um ambiente corporativo real, com a parceira Akaer, envolvendo a estruturação de um processo ágil do zero para um time recém-formado. Este semestre reforçou a importância de formalizar papéis, regras de convivência e critérios de capacidade antes do início do desenvolvimento técnico, servindo como base para o alinhamento de expectativas entre PO, desenvolvedores e cliente. A criação do Acordo de Time e do sistema de pontuação por cerimônias trouxe aprendizado prático sobre como equilibrar disciplina de processo com senso de justiça e flexibilidade (por meio da assembleia para casos extraordinários), enquanto o acompanhamento de impedimentos aprofundou a visão sobre como um Scrum Master atua como facilitador, e não como gestor direto das entregas técnicas.

### Hard Skills

<table align="center">
    <tr>
      <th width="270px">Tecnologia/Metodologia</th>
      <th width="85px">Nota</th>
      <th width="200px">Classificação</th>
    </tr>
   <tr>
    <td>Scrum (papel de Scrum Master)</td>
    <td>★★★★★</td>
    <td>Sei fazer com autonomia</td>
   </tr>
   <tr>
    <td>Condução de Cerimônias Ágeis</td>
    <td>★★★★★</td>
    <td>Sei fazer com autonomia</td>
   </tr>
   <tr>
    <td>Jira (gestão de board e fluxo)</td>
    <td>★★★★☆</td>
    <td>Sei fazer com ajuda</td>
   </tr>
   <tr>
    <td>Documentação de Processo (Wiki)</td>
    <td>★★★★★</td>
    <td>Sei fazer com autonomia</td>
   </tr>
   <tr>
    <td>Git</td>
    <td>★★★★★</td>
    <td>Sei fazer com autonomia</td>
   </tr>
   <tr>
    <td>Vue.js</td>
    <td>★★★★☆</td>
    <td>Sei fazer com ajuda</td>
   </tr>
   <tr>
    <td>Django</td>
    <td>★★★★☆</td>
    <td>Sei fazer com ajuda</td>
   </tr>
   <tr>
    <td>PostgreSQL</td>
    <td>★★★★☆</td>
    <td>Sei fazer com ajuda</td>
   </tr>
   <tr>
    <td>TypeScript</td>
    <td>★★★★☆</td>
    <td>Sei fazer com ajuda</td>
   </tr>
   <tr>
    <td>Vitest</td>
    <td>★★★☆☆</td>
    <td>Entendi</td>
   </tr>
   <tr>
    <td>Pytest</td>
    <td>★★★★☆</td>
    <td>Sei fazer com ajuda</td>
   </tr>
   <tr>
    <td>Figma</td>
    <td>★★★☆☆</td>
    <td>Entendi</td>
   </tr>
   <tr>
    <td>Vite</td>
    <td>★★★☆☆</td>
    <td>Entendi</td>
   </tr>
   <tr>
    <td>MongoDB</td>
    <td>★★★☆☆</td>
    <td>Entendi</td>
   </tr>
   <tr>
    <td>Docker</td>
    <td>★★★☆☆</td>
    <td>Entendi</td>
   </tr>
   <tr>
    <td>Swagger</td>
    <td>★★★☆☆</td>
    <td>Entendi</td>
   </tr>
</table>

---

### Soft Skills

<table align="center">
    <tr>
      <th width="270px">Habilidade</th>
      <th width="280px">Descrição</th>
    </tr>
    <tr>
      <td>Facilitação e Liderança Servidora</td>
      <td>Conduzi a estruturação inicial do processo ágil do time, definindo papéis, regras e cerimônias, atuando como facilitador e não como gestor direto das entregas técnicas.</td>
    </tr>
    <tr>
      <td>Mediação de Conflitos</td>
      <td>Estruturei um sistema de pontuação por infrações com limites claros e um processo de assembleia para casos extraordinários, equilibrando disciplina de processo com senso de justiça no time.</td>
    </tr>
    <tr>
      <td>Organização e Disciplina de Processo</td>
      <td>Assumi a responsabilidade de abrir e encerrar as dailies assíncronas dentro do prazo, além de registrar e atualizar a pontuação do time em até 24h após cada cerimônia.</td>
    </tr>
    <tr>
      <td>Visão Sistêmica de Produto</td>
      <td>Acompanho impedimentos nas tarefas da sprint atual e das próximas, atuando como ponto de apoio para garantir que o produto avance conforme o esperado, mesmo sem atuação técnica direta.</td>
    </tr>
</table>

---

## Navegação entre Projetos

* [1º Semestre: Calculadora Científica](https://github.com/augustopiatto/portfolio-fatec/blob/main/projetos/API-1-semestre.md)
* [2º Semestre: Avaliador de Soft Skill](https://github.com/augustopiatto/portfolio-fatec/blob/main/projetos/API-2-semestre.md)
* [3º Semestre: Sistema de Ponto e Geração de Relatórios](https://github.com/augustopiatto/portfolio-fatec/blob/main/projetos/API-3-semestre.md)
* [4º Semestre: Monitoramento e Resposta a Incidentes](https://github.com/augustopiatto/portfolio-fatec/blob/main/projetos/API-4-semestre.md)
* [5º Semestre: Data Warehouse sobre Dados Operacionais da Empresa Parceira](https://github.com/augustopiatto/portfolio-fatec/blob/main/projetos/API-5-semestre.md)
* [6º Semestre: Sistema Inteligente de Gestão e Consulta de Documentos Técnicos](https://github.com/augustopiatto/portfolio-fatec/blob/main/projetos/API-6-semestre.md)

---

<p align="center">
  Desenvolvido durante a graduação em Banco de Dados
</p>
