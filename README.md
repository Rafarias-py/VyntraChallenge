# Vyntra

Protótipo acadêmico de uma plataforma de monitoramento de APIs bancárias, desenvolvido para o **Challenge Bradesco** do 1º semestre de Engenharia de Software da FIAP.

> **Importante:** este é um protótipo de interface. Todos os dados exibidos (APIs, endpoints, métricas, alertas, logs e incidentes) são **fictícios e demonstrativos**. Não há monitoramento automático nem integração com APIs reais nesta versão, e nenhuma informação representa sistemas internos do Bradesco.

## Descrição

A Vyntra reúne em um único painel informações sobre a disponibilidade e o desempenho de serviços bancários. A interface foi inspirada em ferramentas de monitoramento como Zabbix, Grafana e Uptime Kuma, com foco em um visual simples de painel administrativo.

## Problema identificado

Bancos dependem de diversas APIs (Pix, autenticação, pagamentos, transferências, consulta de saldo) funcionando ao mesmo tempo. Quando uma delas fica lenta ou indisponível, o problema precisa ser percebido rapidamente. Sem uma visão centralizada, as equipes precisam consultar várias fontes separadas (respostas HTTP, logs das aplicações), o que atrasa a identificação da causa e a resposta ao incidente.

## Objetivo

Centralizar as informações de monitoramento para permitir:

- **Identificar** situações de indisponibilidade, lentidão ou falhas nas APIs;
- **Decidir** a gravidade do problema, entendendo a possível causa e a ação recomendada;
- **Reagir** recomendando ou executando ações conforme o nível de autonomia, registrando quem autorizou e qual foi o resultado de cada incidente.

## Público-alvo

- Equipes de operação e suporte de TI;
- Equipes de infraestrutura e de desenvolvimento responsáveis pelas APIs;
- Gestores que precisam acompanhar a saúde dos serviços.

## Funcionalidades

| Página | Arquivo | Conteúdo |
|---|---|---|
| Dashboard | `index.html` | Indicadores gerais, tabela de status dos serviços, alertas recentes e resumo das etapas Identificar, Decidir e Reagir |
| Monitoramento | `monitoramento.html` | Detalhes de cada API (endpoint fictício, status, latência, disponibilidade, código HTTP, última verificação), regras de classificação e últimos logs |
| Central de alertas | `alertas.html` | Alertas com identificador, gravidade, descrição, log relacionado, possível causa, ação recomendada, nível de autonomia e status do incidente; alerta de correlação entre Pix e Pagamentos; tabela dos níveis de autonomia |
| Histórico | `historico.html` | Tabela de incidentes anteriores e atuais com gravidade, ação tomada, quem autorizou, resultado e situação, incluindo uma ação automática simulada |

## Tecnologias utilizadas

- HTML5 (elementos semânticos: `header`, `nav`, `main`, `section`, `article`, `footer`, `table`)
- CSS3 (Flexbox, CSS Grid básico e media queries)

O projeto não utiliza JavaScript, frameworks ou bibliotecas externas.

## Identidade visual

### Referências visuais

A interface se inspira em ferramentas de monitoramento como Zabbix, Grafana e Uptime Kuma, sem copiar suas telas. Dessas ferramentas foram aproveitados três padrões conhecidos por equipes de operação:

- **Painel administrativo com menu lateral:** as quatro telas ficam sempre a um clique, sem perder o contexto;
- **Indicadores em cartões no topo:** o usuário vê primeiro a quantidade de serviços com problema, antes dos detalhes;
- **Cores de status padronizadas:** verde, amarelo e vermelho são reconhecidos sem precisar ler o texto.

### Cores

| Cor | Uso | Justificativa |
|---|---|---|
| Azul principal (`#1557C8`) | Links, menu ativo, faixa do cabeçalho e cartões das etapas | Cor da marca Vyntra, retirada do logo; o azul transmite confiança e estabilidade, adequado a um serviço financeiro, e não se confunde com as cores de status |
| Azul escuro (`#062456`) | Links ao passar o mouse e endereços dos endpoints | Tom do nome no logo; dá destaque sem competir com os alertas |
| Cinza claro (`#F4F5F7`) e branco (`#FFFFFF`) | Fundo da página e dos cartões | Fundo claro e neutro deixa as cores de status em evidência e reduz o cansaço em uso prolongado |
| Cinza escuro (`#333333`) | Textos, cabeçalho das tabelas e rodapé | Alto contraste com o fundo claro, sem a dureza do preto puro |
| Verde (`#28A745`) | Operacional, resolvido | Convenção de "tudo certo" |
| Amarelo (`#FFC107`) | Atenção, gravidade média, em análise | Convenção de "acompanhar"; usado com texto escuro para manter a leitura |
| Vermelho (`#DC3545`) e vermelho escuro (`#980C23`) | Crítica, indisponível, aberto e alta gravidade | Convenção de "agir agora"; reservado para problemas, nunca para decoração |

### Tipografia

| Elemento | Fonte e tamanho | Justificativa |
|---|---|---|
| Textos gerais | Arial (alternativas Helvetica e sans-serif), 16 px | Fonte do próprio sistema: carrega sem bibliotecas externas e é legível em telas pequenas |
| Títulos | Arial em negrito: `h1` 28 px, `h2` 20 px, `h3` 16 px | Tamanhos diferentes deixam clara a hierarquia página → seção → item |
| Números dos indicadores | Arial em negrito, 36 px | O número é a informação principal do cartão e precisa ser lido de longe |
| Tabelas e etiquetas | 13 a 15 px | Mantém tabelas largas legíveis sem rolagem excessiva |
| Endpoints e logs | Courier New (monoespaçada), 14 px | Diferencia dados técnicos do texto comum, como em um terminal |

### Organização da informação

Todas as páginas seguem a mesma ordem: título e propósito da página → aviso de dados demonstrativos → indicadores resumidos → detalhes (tabelas ou cartões). Assim, o usuário vê primeiro o que está errado e depois investiga.

## Componentes e padrões de uso

Design System simplificado. Todos os componentes estão em `src/css/style.css` e são reutilizados em todas as páginas.

| Componente | Classe | Onde aparece | Padrão de uso |
|---|---|---|---|
| Cabeçalho | `.cabecalho`, `.marca` | Todas as páginas | Logo e nome da Vyntra; o logo leva ao dashboard |
| Menu | `.menu`, `.ativo` | Todas as páginas | Lateral no computador e em grade no celular; a página atual fica destacada em azul |
| Aviso | `.aviso` | Topo de cada página | Indica que os dados são demonstrativos; não é usado para alertas |
| Cartão de indicador | `.card`, `.card-numero` | Dashboard, Alertas e Histórico | Um número por cartão; a borda superior colorida (`.card-verde`, `.card-amarelo`, `.card-vermelho`) indica o tipo |
| Cartão de API | `.card-api`, `.endpoint`, `.dados` | Monitoramento | Nome e status no topo, endpoint, descrição e lista de métricas |
| Cartão de alerta | `.alerta`, `.alerta-critica`, `.alerta-media`, `.alerta-baixa` | Alertas | A borda esquerda colorida indica a gravidade; os campos seguem sempre a mesma ordem |
| Item de alerta recente | `.alerta-item` | Dashboard | Versão resumida do alerta: gravidade, API, problema e horário |
| Etiqueta de status | `.status` + cor (`verde`, `amarelo`, `vermelho`, `vinho`, `cinza`, `neutro`) | Todas as páginas | Texto curto dentro de uma pílula colorida; a cor sempre segue a tabela de cores acima |
| Tabela | `.tabela-container`, `.tabela`, `.tabela-larga` | Dashboard, Monitoramento, Alertas e Histórico | Cabeçalho escuro, linha destacada ao passar o mouse e rolagem horizontal própria; `.tabela-larga` garante largura mínima para tabelas com muitas colunas, como a do histórico |
| Rodapé | `.rodape` | Todas as páginas | Identificação do projeto e aviso de dados fictícios |

## Estrutura de pastas

```text
banking-monitor/
│
├── index.html
├── monitoramento.html
├── alertas.html
├── historico.html
├── README.md
│
└── src/
    ├── css/
    │   └── style.css
    │
    └── img/
        └── logo.png
```

## APIs monitoradas

Dados demonstrativos, iguais em todas as páginas:

| API | Latência | HTTP | Status | Indicadores acompanhados |
|---|---:|---:|---|---|
| Pix | 1850 ms | 503 | Indisponível | Disponibilidade, latência, falhas de comunicação, código HTTP |
| Autenticação | 120 ms | 200 | Operacional | Tentativas de login, falhas de autenticação, disponibilidade, tempo de resposta |
| Pagamentos | 780 ms | 200 | Lentidão | Erros de processamento, tempo de processamento, disponibilidade |
| Transferências | 210 ms | 200 | Operacional | Tempo de resposta, indisponibilidade, falhas nas operações |
| Consulta de saldo | 95 ms | 200 | Operacional | Disponibilidade, tempo de resposta, erros de comunicação |

Resumo: 5 APIs monitoradas, 3 operacionais, 1 com lentidão e 1 indisponível.

## Regras de negócio

Cada verificação de uma API é classificada da seguinte forma:

| Condição | Classificação |
|---|---|
| HTTP 200 e latência de até 500 ms | Operacional |
| HTTP 200 e latência acima de 500 ms até 1000 ms | Atenção |
| HTTP 200 e latência acima de 1000 ms | Alta gravidade |
| Erro HTTP 500 ou 503 | Crítica |
| Ausência de resposta | Indisponível |

Na interface, as classificações aparecem com cores:

| Cor | Uso |
|---|---|
| Verde (`#28A745`) | Operacional, incidente resolvido |
| Amarelo (`#FFC107`) | Atenção / lentidão, gravidade média, incidente em análise |
| Vermelho (`#DC3545`) | Crítica, indisponível, incidente aberto |
| Vermelho escuro (`#980C23`) | Alta gravidade |
| Cinza escuro (`#333333`) | Ausência de resposta |

Os alertas usam três níveis de gravidade:

- **Baixa:** sinais vindos dos logs que não afetam a disponibilidade do serviço (exemplo: aumento de falhas de autenticação);
- **Média:** classificação **Atenção** (lentidão entre 500 ms e 1000 ms);
- **Crítica:** classificações **Alta gravidade**, **Crítica** ou **Indisponível**.

### Correlação de eventos

Quando duas APIs apresentam problemas no mesmo intervalo de tempo e os logs apontam a mesma dependência, os eventos são relacionados em um único alerta de correlação, com gravidade igual à do evento mais grave.

Exemplo demonstrativo (ALT-004): o Pix fica indisponível (HTTP 503, log de falha de conexão com o banco de dados) e os pagamentos ficam lentos (780 ms) no mesmo período → os eventos são relacionados → possível degradação do banco de dados usado pelos dois serviços → recomendação de ação → registro no incidente INC-007.

### Níveis de autonomia

| Nível | O que o sistema faz | Quando é usado |
|---|---|---|
| Informar | Exibe o alerta no painel | Gravidade baixa, sem impacto na disponibilidade |
| Recomendar | Sugere uma ação; o analista decide se aplica | Gravidade média, como lentidão |
| Pedir aprovação | Prepara a ação e aguarda a aprovação do coordenador de operação | Gravidade crítica em serviços essenciais, como o Pix |
| Executar automaticamente | Executa uma ação simples e segura, como reiniciar um serviço, e registra o resultado | Ausência de resposta com solução conhecida e de baixo risco |

Nesta versão as regras são apenas representadas visualmente; elas não são executadas automaticamente.

## Fontes de informação

O monitoramento considera duas fontes, ambas simuladas nesta versão:

1. **Requisições HTTP:** código de resposta e tempo de resposta (latência) de cada API;
2. **Logs das aplicações:** mensagens de erro e de aviso que ajudam a explicar a causa do problema (exemplo: `ERROR: falha de conexão com o banco de dados`).

A combinação das duas fontes aparece na central de alertas, em que cada alerta indica o código HTTP observado e o log relacionado.

## Segurança, permissões e rastreabilidade

Nesta versão não há login. A interface já mostra, com dados simulados, como as decisões ficam registradas: cada incidente do histórico informa a ação tomada, **quem a autorizou** (analista, coordenador ou o próprio sistema, no caso de ação automática) e **qual foi o resultado**.

Para as próximas etapas, está previsto:

| Perfil | Permissões previstas |
|---|---|
| Visualizador | Consultar o dashboard, os alertas e o histórico |
| Analista de operação | Tudo do visualizador, além de aplicar ações recomendadas e registrar observações |
| Coordenador de operação | Tudo do analista, além de aprovar ações críticas e configurar os níveis de autonomia |

- Acesso com login individual, para que cada ação fique ligada a uma pessoa;
- Registro de cada evento, da decisão tomada, de quem autorizou, do horário e do resultado;
- Ações automáticas limitadas a operações de baixo risco, sempre registradas no histórico.

## Como executar o projeto

1. Baixe ou clone o repositório:

   ```bash
   git clone URL_DO_REPOSITORIO
   ```

2. Abra a pasta do projeto.
3. Abra o arquivo `index.html` em um navegador (Chrome, Edge ou Firefox).
4. Use o menu para navegar entre as páginas.

Não é necessário instalar dependências nem executar servidor.

## Planejamento do back-end

> Esta seção descreve apenas o **planejamento futuro**. Nada do que está abaixo foi implementado nesta Sprint.

### Tecnologias previstas

| Tecnologia | Uso previsto |
|---|---|
| Python | Linguagem do back-end |
| FastAPI | Criação dos endpoints que fornecerão os dados ao front-end |
| HTTPX | Envio das requisições HTTP periódicas para verificar as APIs |
| SQLite | Armazenamento das APIs cadastradas, métricas, alertas, logs e incidentes |
| JSON | Formato de troca de dados entre back-end e front-end |
| JavaScript (Fetch API) | Busca dos dados no back-end para preencher as páginas |

### Responsabilidades do back-end

1. Cadastrar as APIs a serem monitoradas;
2. Realizar requisições HTTP periódicas para cada API;
3. Calcular a latência de cada resposta;
4. Verificar os códigos HTTP retornados;
5. Coletar os logs das aplicações;
6. Identificar falhas;
7. Correlacionar as informações das requisições com os logs;
8. Classificar os incidentes conforme as regras de negócio;
9. Gerar alertas;
10. Armazenar as ocorrências;
11. Registrar as ações tomadas e as resoluções;
12. Aplicar o nível de autonomia de cada alerta e registrar quem autorizou cada ação.

### Fluxo previsto

```text
APIs bancárias ──(HTTPX)──> Back-end FastAPI ──> SQLite
Logs das aplicações ──────>       │
                                  │ JSON
                                  ▼
            Front-end (HTML + CSS + JavaScript com Fetch API)
```

### Endpoints previstos

| Método | Endpoint | Página que usará os dados |
|---|---|---|
| GET | `/api/services` | Dashboard e Monitoramento (lista de APIs e status) |
| GET | `/api/metrics` | Monitoramento (latência, disponibilidade, código HTTP) |
| GET | `/api/alerts` | Dashboard e Central de alertas |
| GET | `/api/incidents` | Histórico de incidentes |
| GET | `/api/logs` | Monitoramento e Central de alertas |

### Preparação do front-end

O front-end atual já foi organizado para facilitar essa integração:

- Cada conjunto de dados está em um bloco próprio (tabela de status, cartões de API, lista de alertas, tabela de incidentes), que poderá ser preenchido com os dados do endpoint correspondente;
- As classes de status (`verde`, `amarelo`, `vermelho`, `vinho`, `cinza`, `neutro`) são reutilizáveis e poderão ser aplicadas de acordo com a classificação retornada pelo back-end;
- Os nomes de API, códigos HTTP e identificadores de alertas e incidentes são os mesmos em todas as páginas.

Exemplo de resposta que poderá ser retornada por `GET /api/services`:

```json
[
  {
    "nome": "Pix",
    "endpoint": "https://api.banco-demo.example/v1/pix",
    "latencia_ms": 1850,
    "http": 503,
    "status": "Indisponível"
  }
]
```

## Limitações da versão atual

- Os dados são fixos no HTML e fictícios;
- Não há atualização automática das informações;
- Não há back-end, banco de dados ou integração com APIs reais;
- As regras de negócio, a correlação de eventos e os níveis de autonomia são apenas representados visualmente;
- Aprovações e ações automáticas são simuladas; nenhuma ação é executada de verdade;
- Não há autenticação de usuários, perfis de acesso nem filtros de pesquisa.

## Integrantes do grupo

| Nome | RM |
|---|---|
| Gabriel Morone | RM 575867 |
| _preencher_ | _preencher_ |
| _preencher_ | _preencher_ |
| _preencher_ | _preencher_ |
| _preencher_ | _preencher_ |

## Declaração de assistência

_Preencher conforme as regras acadêmicas da FIAP sobre uso de ferramentas de apoio no desenvolvimento do projeto._
