# Sofia — Automação de Qualificação de Leads (Telegram + Claude API)

Workflow do **n8n** que implementa "Sofia", um agente de IA para qualificação automática de leads via Telegram, feito para uma construtora de Steel Frame do interior de SP. O agente conduz a conversa com o cliente, coleta as informações do projeto, registra tudo em planilha e Trello, e permite handoff para atendimento humano.

> Este é o workflow de Telegram do projeto. A versão em produção também tinha uma automação equivalente para WhatsApp (via Evolution API), com a mesma lógica de negócio. Nomes de agente e empresa foram generalizados nesta versão pública.

## 🧠 O que o agente faz

1. Recebe a mensagem do cliente no Telegram
2. **Faz buffer das mensagens** por alguns segundos — se o cliente mandar várias mensagens seguidas (comum em conversas de WhatsApp/Telegram), o agente espera e junta tudo em um único contexto antes de responder, evitando respostas fragmentadas ou fora de ordem
3. Envia o histórico para a **API da Claude** (Anthropic), com um system prompt definindo a persona "Sofia" e a missão de coletar dados do projeto (nome, tipo de construção, localização, prazo, orçamento etc.)
4. Salva o progresso da conversa em uma **Data Table** do n8n (estado por cliente)
5. Registra o lead qualificado em **Google Sheets** e cria um **card no Trello** para acompanhamento comercial
6. Notifica a equipe no Telegram quando um lead novo chega
7. Permite **handoff humano**: comandos administrativos (`/liberar`, `/pendentes`) para um atendente assumir a conversa manualmente quando necessário

## 🏗️ Arquitetura do fluxo

```
Telegram Trigger
   → Filtro (ignora mensagens de grupo)
   → Buffer de mensagens (aguarda ~8s, reconfere se chegou mensagem mais nova)
   → Data Table (recupera/atualiza estado da conversa)
   → HTTP Request → Claude API (Anthropic)
   → Roteamento condicional (If/Switch):
       - Continuar coletando dados
       - Pedir compartilhamento de telefone (botão nativo do Telegram)
       - Lead qualificado → Google Sheets + Trello
       - Comando administrativo (/liberar, /pendentes) → handoff humano
   → Resposta ao cliente via Telegram
```

### Buffer de mensagens
Implementado com nós `Data Table` + `Wait` + `Code`: cada mensagem nova é concatenada a um buffer salvo por `chat_id`. Depois de um tempo de espera, o fluxo reconfere se aquele ainda é o buffer mais recente antes de processar — evita que o agente responda a uma mensagem "no meio" de uma sequência que o cliente ainda está digitando.

### Handoff humano
Um `Switch` intercepta comandos administrativos antes de chegar à IA:
- `/liberar` — libera a conversa para atendimento humano
- `/pendentes` — lista conversas aguardando atendimento

### Captura de telefone
Como o Telegram não expõe o número de telefone por padrão, o fluxo oferece um botão nativo (`request_contact`) para o cliente compartilhar o número, que é então salvo na Data Table.

## 🔌 Integrações

| Serviço | Uso |
|---|---|
| **Telegram Bot API** | Trigger de mensagens, envio de respostas, botão de compartilhar contato |
| **Claude API (Anthropic)** | Motor de conversação — modelo `claude-sonnet-5` |
| **Google Sheets** | Registro estruturado dos leads qualificados |
| **Trello** | Card por lead, para acompanhamento do time comercial |
| **n8n Data Tables** | Estado da conversa e buffer de mensagens por cliente |

## ⚙️ Como importar e configurar

1. Importe o `telegram-lead-qualifier.json` no seu n8n
2. Configure as credenciais (n8n → Credentials): Telegram API, Google Sheets OAuth2, Trello API, e um Header Auth para a Claude API (`x-api-key`)
3. Substitua os placeholders abaixo pelos seus próprios valores:

| Placeholder | Onde encontrar |
|---|---|
| `SEU_TELEGRAM_BOT_TOKEN` | [@BotFather](https://t.me/BotFather) no Telegram |
| `SEU_GOOGLE_SHEET_ID` | ID da sua planilha (na URL do Google Sheets) |
| `SEU_CHAT_ID_NOTIFICACAO_1` / `_2` | Chat IDs do Telegram que devem receber notificações internas |
| `SEU_TRELLO_LIST_ID_1/2/3` | IDs das listas do seu board no Trello |

Você também pode personalizar livremente a persona "Sofia" e o nome da empresa no `system prompt` do nó que chama a Claude API, adaptando para o seu próprio caso de uso.

> ⚠️ Nunca cole tokens ou IDs reais diretamente no JSON de um repositório público — prefira usar o sistema de credenciais do próprio n8n (como já é feito para Telegram, Google Sheets, Trello e Claude neste workflow).

## 🔒 Sobre segurança

O JSON exportado do n8n **não inclui os valores reais das credenciais** (tokens de API ficam armazenados de forma separada e criptografada no n8n) — com uma única exceção neste fluxo, corrigida nesta versão: um nó de `HTTP Request` que originalmente continha o token do bot do Telegram diretamente na URL (necessário para um recurso — botão de contato — não suportado nativamente pelo nó padrão do Telegram no momento da implementação). Esse valor foi substituído por um placeholder antes da publicação.

## 🎓 Contexto

Adaptado de um projeto freelance real, entregue ponta a ponta (levantamento de requisitos → produção) para uma construtora de Steel Frame do interior de SP. Rodava em VPS própria (Hostinger/Ubuntu) com n8n self-hosted. Nomes de agente e empresa foram generalizados nesta versão pública do repositório.

## 👤 Autor

**João Gabriel Brandão**
[LinkedIn](https://www.linkedin.com/in/joao-gabriel-brandao/) | [GitHub](https://github.com/DevilEnder)
