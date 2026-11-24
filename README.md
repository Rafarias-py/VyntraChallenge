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
- **Reagir** registrando as ações tomadas e acompanhando cada incidente até a resolução.

## Público-alvo

- Equipes de operação e suporte de TI;
- Equipes de infraestrutura e de desenvolvimento responsáveis pelas APIs;
- Gestores que precisam acompanhar a saúde dos serviços.

## Funcionalidades

| Página | Arquivo | Conteúdo |
|---|---|---|
| Dashboard | `index.html` | Indicadores gerais, tabela de status dos serviços, alertas recentes e resumo das etapas Identificar, Decidir e Reagir |
| Monitoramento | `monitoramento.html` | Detalhes de cada API (endpoint fictício, status, latência, disponibilidade, código HTTP, última verificação), regras de classificação e últimos logs |
| Central de alertas | `alertas.html` | Alertas com identificador, gravidade, descrição, log relacionado, possível causa, ação recomendada e status do incidente |
| Histórico | `historico.html` | Tabela de incidentes anteriores e atuais com gravidade, ação tomada e situação |

## Tecnologias utilizadas

- HTML5 (elementos semânticos: `header`, `nav`, `main`, `section`, `article`, `footer`, `table`)
- CSS3 (Flexbox, CSS Grid básico e media queries)

O projeto não utiliza JavaScript, frameworks ou bibliotecas externas.

## Identidade visual

As cores de destaque seguem o logo da Vyntra:

| Cor | Uso |
|---|---|
| Azul principal (`#1557C8`) | Links, menu ativo e detalhes do cabeçalho e dos cartões |
| Azul escuro (`#062456`) | Links ao passar o mouse e endereços dos endpoints |
| Cinza claro (`#F4F5F7`) e branco (`#FFFFFF`) | Fundo da página e dos cartões |
| Cinza escuro (`#333333`) | Textos, cabeçalho das tabelas e rodapé |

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

Nesta versão as regras são apenas representadas visualmente; elas não são executadas automaticamente.

## Fontes de informação

O monitoramento considera duas fontes, ambas simuladas nesta versão:

1. **Requisições HTTP:** código de resposta e tempo de resposta (latência) de cada API;
2. **Logs das aplicações:** mensagens de erro e de aviso que ajudam a explicar a causa do problema (exemplo: `ERROR: falha de conexão com o banco de dados`).

A combinação das duas fontes aparece na central de alertas, em que cada alerta indica o código HTTP observado e o log relacionado.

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
11. Registrar as ações tomadas e as resoluções.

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
- As regras de negócio são apenas representadas visualmente;
- Não há autenticação de usuários nem filtros de pesquisa.

## Integrantes do grupo

| Nome | RM |
|---|---|
| Gabriel Morne | RM 575867 |
| _preencher_ | _preencher_ |
| _preencher_ | _preencher_ |
| _preencher_ | _preencher_ |
| _preencher_ | _preencher_ |

## Declaração de assistência

_Preencher conforme as regras acadêmicas da FIAP sobre uso de ferramentas de apoio no desenvolvimento do projeto._
