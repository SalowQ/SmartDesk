# SmartDesk — Central Inteligente de Solicitações

Sistema de automação inteligente para recebimento, classificação, direcionamento e acompanhamento de solicitações de atendimento, desenvolvido utilizando **n8n**, **Google Gemini API**, **Google Sheets** e **Gmail**.

## Sobre o projeto

O SmartDesk tem como objetivo automatizar o processo de triagem de solicitações, reduzindo atividades manuais e proporcionando maior organização no atendimento.

A solução recebe solicitações por meio de um formulário, utiliza inteligência artificial para interpretar e classificar as mensagens, registra os dados em uma planilha e envia uma confirmação automática ao solicitante.

Além do fluxo principal, possui mecanismos independentes para monitorar devoluções de e-mails e registrar erros de execução.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| n8n 2.49.8 | Orquestração dos workflows |
| Google Gemini API | Classificação inteligente das solicitações |
| Google Sheets API | Armazenamento dos registros |
| Gmail API | Envio e monitoramento de e-mails |
| JavaScript | Tratamento e transformação de dados |
| HTTP Request | Comunicação com a API do Gemini |

## Arquitetura

O projeto é composto por três workflows independentes:

### 1. SmartDesk - Central Inteligente de Solicitações

Responsável pelo fluxo principal de atendimento.

**Etapas:**

1. Recebimento dos dados pelo Form Trigger.
2. Organização dos dados e geração de protocolo.
3. Envio das informações para a API do Google Gemini.
4. Interpretação da resposta JSON da inteligência artificial.
5. Direcionamento da solicitação por categoria utilizando Switch.
6. Registro dos dados no Google Sheets.
7. Envio de confirmação pelo Gmail.
8. Atualização do status do envio na planilha.

**Categorias disponíveis:**

- Financeiro
- Técnico
- Comercial
- Outros

**Prioridades disponíveis:**

- Baixa
- Média
- Alta

### 2. SmartDesk - Monitoramento de Entrega de E-mails

Responsável por identificar notificações de devolução de e-mails.

**Etapas:**

1. Monitoramento de mensagens recebidas pelo Gmail Trigger.
2. Identificação de notificações de devolução.
3. Recuperação do conteúdo completo da mensagem.
4. Localização do e-mail original por meio do identificador da mensagem.
5. Extração do protocolo de atendimento.
6. Atualização do registro correspondente no Google Sheets.

Esse workflow permite identificar falhas de entrega que acontecem depois que o Gmail aceita a solicitação de envio.

### 3. SmartDesk - Monitoramento de Erros

Responsável por centralizar erros não tratados dos demais workflows.

**Etapas:**

1. Recebimento de falhas por meio do Error Trigger.
2. Organização das informações da execução.
3. Registro dos dados na aba `Logs` do Google Sheets.

São armazenados:

- Data e hora do erro.
- Workflow responsável.
- Identificador da execução.
- Nó em que ocorreu a falha.
- Mensagem de erro.
- URL da execução para investigação.

## Estrutura dos dados

### Aba Solicitações

A planilha principal utiliza as seguintes colunas:

| Campo | Descrição |
|---|---|
| id_solicitacao | Protocolo único da solicitação |
| nome | Nome do solicitante |
| email | E-mail do solicitante |
| assunto | Assunto informado no formulário |
| descricao | Descrição do problema |
| data_recebimento | Data e hora do recebimento |
| categoria | Categoria identificada pela IA |
| prioridade | Prioridade atribuída pela IA |
| equipe_responsavel | Equipe responsável pelo atendimento |
| resumo | Resumo da solicitação |
| justificativa | Justificativa da classificação |
| status | Situação do processamento |
| modelo_ia | Modelo utilizado na classificação |
| status_email | Situação do envio ou entrega do e-mail |

### Aba Logs

Armazena os registros de erros não tratados:

| Campo | Descrição |
|---|---|
| data_erro | Data e hora da falha |
| workflow | Workflow em que ocorreu |
| execucao_id | Identificador da execução |
| no_com_erro | Nó responsável pela falha |
| mensagem_erro | Descrição do erro |
| url_execucao | Link para consultar a execução |

## Status de envio de e-mail

O campo `status_email` diferencia as seguintes situações:

| Status | Significado |
|---|---|
| Pendente | Envio ainda não processado |
| Aceito pelo Gmail | API aceitou a solicitação de envio |
| Falha no envio | Ocorreu erro imediato durante o envio |
| Falha na entrega | O Gmail informou posteriormente que não conseguiu entregar a mensagem |

**Importante:** o status `Aceito pelo Gmail` não garante que a mensagem chegou à caixa de entrada do destinatário.

## Requisitos

Para executar o projeto, é necessário:

- Windows, Linux ou macOS.
- Node.js compatível com a versão do n8n utilizada.
- npm.
- Conta Google.
- Projeto no Google Cloud com as APIs necessárias habilitadas.
- Chave de API do Google AI Studio para utilização do Gemini.

## Instalação e execução

### 1. Instalar o n8n

Com o Node.js e npm instalados, execute:

```bash
npm install -g n8n
```

### 2. Iniciar o n8n

Execute:

```bash
n8n
```

Acesse pelo navegador:

```text
http://localhost:5678
```

### 3. Importar os workflows

Importe os três arquivos JSON dos workflows pela interface do n8n:

- `SmartDesk - Central Inteligente de Solicitações`
- `SmartDesk - Monitoramento de Entrega de E-mails`
- `SmartDesk - Monitoramento de Erros`

Os arquivos JSON devem ser exportados diretamente do ambiente em que o projeto foi desenvolvido.

## Configuração das integrações

### Google Gemini API

1. Acesse o Google AI Studio.
2. Gere uma chave de API.
3. Configure a autenticação no n8n.
4. Utilize a chave no header `x-goog-api-key` da requisição HTTP.

**Endpoint utilizado:**

```text
POST https://generativelanguage.googleapis.com/v1beta/interactions
```

**Modelo utilizado:**

```text
gemini-3.5-flash-lite
```

A requisição utiliza instruções de sistema para limitar as categorias, prioridades e equipes disponíveis, solicitando uma resposta estruturada em JSON.

### Google Sheets

1. Crie um projeto no Google Cloud.
2. Habilite a Google Sheets API.
3. Configure a tela de consentimento OAuth.
4. Crie um cliente OAuth 2.0 do tipo Web Application.
5. Configure a URL de redirecionamento disponibilizada pelo n8n.
6. Crie uma credencial Google Sheets OAuth2.
7. Autorize o acesso à conta Google.

Crie uma planilha chamada:

`SmartDesk - Solicitações`

Adicione duas abas:

- `Solicitacoes`
- `Logs`

Configure as colunas conforme a estrutura de dados descrita neste documento.

### Gmail

1. No mesmo projeto do Google Cloud, habilite a Gmail API.
2. Configure uma credencial Gmail OAuth2 no n8n.
3. Utilize o mesmo cliente OAuth 2.0 criado anteriormente.
4. Autorize o acesso à conta responsável pelos envios e monitoramento.

### Configuração do monitoramento de erros

Após importar os workflows:

1. Publique o workflow `SmartDesk - Monitoramento de Erros`.
2. Configure-o como Error Workflow nas configurações dos outros dois workflows.
3. Publique os workflows de origem.

O Error Trigger monitora falhas não tratadas durante execuções de produção.

## Testes realizados

Foram realizados testes funcionais contemplando:

- Classificação de solicitações Financeiras.
- Classificação de solicitações Técnicas.
- Classificação de solicitações Comerciais.
- Classificação de solicitações da categoria Outros.
- Identificação de prioridades.
- Direcionamento para equipes responsáveis.
- Persistência dos dados no Google Sheets.
- Envio de confirmações por e-mail.
- Identificação de devoluções de e-mail.
- Atualização do status de entrega.
- Tratamento de falhas imediatas no Gmail.
- Registro de erros não tratados na aba Logs.

## Segurança

As credenciais de autenticação devem ser armazenadas exclusivamente no gerenciador de credenciais do n8n.

Recomendações:

- Não compartilhar chaves de API, Client Secrets ou tokens OAuth.
- Não armazenar credenciais diretamente nos arquivos JSON exportados.
- Restringir o acesso às planilhas utilizadas.
- Utilizar dados fictícios durante testes e demonstrações.
- Avaliar políticas de retenção e proteção de dados antes de utilizar informações reais.
- Monitorar os limites e as cotas gratuitas das APIs.

## Limitações e melhorias futuras

O SmartDesk foi desenvolvido como uma solução acadêmica funcional, utilizando serviços com cotas gratuitas e recursos disponíveis nas plataformas integradas.

Possíveis evoluções:

- Painel administrativo para acompanhamento das solicitações.
- Histórico de interações por protocolo.
- Notificações automáticas para as equipes responsáveis.
- Integração com plataformas de gestão de chamados.
- Autenticação e controle de acesso de usuários.
- Relatórios de desempenho e indicadores de atendimento.
- Validação adicional das respostas da inteligência artificial.

## Autor

Desenvolvido como projeto acadêmico para a disciplina de automação inteligente de processos.

**Projeto:** SmartDesk — Central Inteligente de Solicitações

**Orquestração:** n8n

**Inteligência artificial:** Google Gemini

**Integrações:** Google Sheets e Gmail
