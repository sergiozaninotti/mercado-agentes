# Mercado Agentes

Plataforma SaaS multi-tenant para criação, gestão e operação de agentes de IA conversacionais, com CRM, agenda e central de atendimento omnichannel integrados.

> **Projeto encerrado em out/2026.** Este repositório é uma apresentação do produto. O código-fonte é privado.

Fundado e desenvolvido por [Sergio Zaninotti](https://www.linkedin.com/in/sergio-zaninotti/), responsável por produto, backend, frontend, infraestrutura e suporte.

---

## O problema

Quem queria atender clientes com IA pelo WhatsApp precisava juntar várias ferramentas: um criador de agentes, uma central de atendimento, um CRM, uma agenda e automações ligando tudo. Cada peça tinha seu login, seus dados e seu custo, e qualquer mudança quebrava a integração.

O Mercado Agentes juntou tudo isso em uma única plataforma. O cliente montava o agente em um criador visual, e esse agente atendia, agendava e alimentava o CRM diretamente, sem ferramentas intermediárias.

## Números

| | |
|---|---|
| Tempo em produção | 9 meses |
| Clientes ativos | cerca de 40 |
| Empresas finais atendidas pelas subcontas | cerca de 80 |
| Agentes criados na plataforma | cerca de 1.000 |

## Como funcionava

### Criador visual de agentes
O cliente montava o fluxo do agente em um canvas no-code, ligando blocos de três tipos:

| Tipo | Blocos |
|---|---|
| **Ações** | mensagem gerada por IA, mensagem fixa, chamada de API externa, coleta de dado salva no CRM, envio por WhatsApp, envio de email, envio de mídia, transferência para humano |
| **Condições** | detecção de intenção, roteador por múltiplas intenções, horário, dados coletados |
| **Capacidades** | agendamento, verificação de disponibilidade, reagendamento, cancelamento, confirmação de presença, base de conhecimento, captura de lead, envio e análise de mídia (imagens e documentos), leitura de emails do Gmail, leitura de planilhas do Google Sheets |

O fluxo montado no criador era executado como um agente conversacional com **LangChain e LangGraph**, usando o LLM escolhido pelo cliente (OpenAI, Claude ou Gemini).

Outros recursos do criador:
- Assistente de IA que monta o fluxo a partir da descrição do negócio
- Humanização do atendimento, com atraso configurável e mais de 10 opções de comportamento
- Evolução de uma primeira versão do criador (1.0) para um canvas em grafo (2.0)

### Central de atendimento omnichannel
- WhatsApp, Instagram e Messenger em uma única caixa de entrada, com conversas em tempo real
- Fila de atendimento, transferência entre atendentes e status por conversa
- IA e atendimento humano na mesma conversa, com histórico completo
- CRM acessível de dentro da central

### CRM, agenda e base de clientes
- Pipelines visuais com estágios configuráveis, temperatura do lead, valor da negociação, tags, filtros e relatórios
- O agente captura, qualifica e move os leads pelo funil automaticamente
- Múltiplas agendas e tipos de atendimento, com o agente marcando horários direto e sincronização com Google Calendar
- Base de clientes com dados cadastrais e comerciais, estatísticas e fonte de aquisição

### Integrações
Google Agenda, Gmail, Google Planilhas, Google Drive, RD Station, Zapier, Make, webhooks e chamadas a APIs externas direto no fluxo do agente.

## Arquitetura de produto

### Multi-tenant com hierarquia de contas
- Conta master que gerencia várias subcontas a partir de um painel único
- Cada subconta é isolada: acesso, dados e configurações de um cliente nunca aparecem para outro
- Gestão de usuários, métricas, assinaturas e faturamento por organização

### White label
- Domínio próprio do parceiro (por exemplo `app.suamarca.com`)
- Logo, cores e emails transacionais com a identidade do parceiro
- Agências revendiam a plataforma com a própria marca e definiam o próprio preço

### Chave de API do próprio cliente (BYOK)
- Cada cliente conectava a própria chave de API do LLM e pagava o provedor direto
- Sem markup sobre tokens, o que dava previsibilidade de custo

### Planos com limites de uso
- Limites por plano de agentes publicados, contatos no CRM, agendas, instâncias de WhatsApp e mensagens por mês
- Teste grátis de 7 dias

## Desafios de engenharia

**Transformar um fluxo visual em um agente real.** O cliente final não programa. O que ele desenhava no canvas precisava virar um agente conversacional confiável, com ferramentas, condições e memória, rodando em produção para os clientes dele. Esse foi o maior desafio do projeto e foi resolvido com LangChain e LangGraph.

**Atendimento em tempo real.** A central omnichannel mostrava as conversas ao vivo para os atendentes, com IA e humano revezando na mesma conversa. A comunicação em tempo real foi feita com WebSocket.

**Envio confiável de mensagens.** O envio para os canais passava por filas de mensageria, para não perder mensagens e não travar o atendimento em picos de volume.

**Isolamento entre tenants.** Com a hierarquia master e subcontas, os dados, agentes e conversas de cada cliente precisavam ficar separados em toda a plataforma.

**Vários LLMs no mesmo fluxo.** O mesmo agente precisava funcionar em OpenAI, Claude e Gemini, usando a chave de API do próprio cliente.

## Stack

- **Backend:** Python
- **Agentes:** LangChain, LangGraph
- **LLMs:** OpenAI, Anthropic (Claude), Google Gemini
- **Frontend:** React
- **Tempo real e filas:** WebSocket, filas de mensageria

## Aprendizados

- **Suporte em tempo real ensina mais que qualquer teste.** Resolver problemas de clientes ao vivo no chat omnichannel mostrou onde o produto quebrava de verdade e quais casos de uso importavam.
- **Ferramenta no-code para agentes é um problema de engenharia, não de interface.** Deixar o usuário montar um agente sem saber programar exigiu muito mais trabalho na orquestração (LangGraph) do que na tela.
- **Produto, engenharia e suporte nas mãos de uma pessoa não escalam.** A operação foi encerrada em out/2026 por falta de capital para crescer e pela sobrecarga de um único fundador.

---

**Contato:** [LinkedIn](https://www.linkedin.com/in/sergio-zaninotti/)
