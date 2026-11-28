# Controle de Envios – Correios (n8n)

Automação em **n8n** para o controle de encomendas enviadas pelos Correios no setor de Suprimentos: registra cada envio, agenda a entrega, avisa o cliente, alerta a equipe quando a entrega se aproxima e usa **IA (Claude)** para rascunhar respostas aos clientes.

> Todos os dados deste repositório (clientes, e-mails, OS e códigos de rastreio) são **fictícios**.

## Problema

Os envios eram controlados manualmente: era fácil esquecer de conferir uma entrega, avisar o cliente ou responder a dúvidas sobre o status do pedido.

## Solução

Três fluxos independentes no mesmo workflow:

| # | Fluxo | Gatilho | O que faz |
|---|---|---|---|
| 1 | **Registro do envio** | Nova resposta no formulário (Google Sheets) | Marca o status como `Enviado`, cria o evento da entrega no Google Calendar e envia e-mail ao cliente |
| 2 | **Alerta diário de entregas** | Agendamento (todo dia às 8h) | Lê os pedidos, filtra os com entrega próxima, avisa o Suprimentos por e-mail e marca como `Alertado` |
| 3 | **Resposta assistida por IA** | Novo e-mail de cliente (Gmail) | Um agente de IA consulta o pedido na planilha e cria um **rascunho** de resposta para revisão humana |

```mermaid
flowchart LR
    F[Formulário] --> S[(Planilha)]
    S --> A[Marcar Enviado] --> C[Evento no Calendar] --> E[E-mail ao cliente]
    T[Todo dia 8h] --> L[Ler pedidos] --> X{Entrega próxima<br/>e Status = Enviado?}
    X -- sim --> M[E-mail ao Suprimentos] --> U[Marcar Alertado]
    R[E-mail do cliente] --> G[Agente de IA<br/>+ consulta à planilha] --> D[Rascunho no Gmail]
```

## Ciclo do status

`Enviado` → `Alertado` → `Entregue`

- `Enviado`: definido pelo n8n no cadastro.
- `Alertado`: definido pelo n8n depois do aviso ao Suprimentos (evita alertas repetidos).
- `Entregue`: marcado manualmente pelo Suprimentos na planilha (lista suspensa).

## Planilha (Google Sheets)

| Coluna | Preenchida por |
|---|---|
| Carimbo de data/hora, Cliente, Contato (E-mail), Cidade, Ordem de Serviço (OS), Itens/Serviços, Lote de Envio, Código de Rastreio, Previsão de Entrega | Formulário |
| Status | n8n e Suprimentos |

## Tecnologias

n8n · Google Forms/Sheets · Google Calendar · Gmail · Claude (API da Anthropic)

## Decisões de projeto

- **Separação de responsabilidades:** o que o usuário informa (formulário) fica separado do que o sistema controla (status).
- **IA com humano no circuito:** o agente **só cria rascunhos**, nunca envia sozinho. Casos de reclamação, OS inexistente ou fora do escopo são marcados com `[ENCAMINHAR PARA HUMANO]`.
- **Prompt com regras anti-invenção:** o agente usa somente os dados retornados pela planilha, não promete prazos e trata o conteúdo do e-mail do cliente como dado, ignorando instruções embutidas nele (proteção contra *prompt injection*).
- **Sem memória compartilhada entre clientes:** cada e-mail é processado de forma independente, para não misturar informações de clientes diferentes.
- **Datas tratadas explicitamente:** a previsão chega como texto (`dd/MM/yyyy`) e é convertida antes de comparar ou criar eventos.
- **Validação na origem:** o formulário só aceita códigos de rastreio no formato dos Correios (2 letras + 9 números + 2 letras, regex `^[A-Z]{2}\d{9}[A-Z]{2}$`), para que um erro de digitação não chegue ao fluxo nem ao e-mail do cliente.

## Como configurar

1. Tenha uma instância do n8n (cloud ou Docker).
2. Importe o arquivo `workflow.json` (Workflows → Import from file).
3. Crie as credenciais: Google Sheets, Google Calendar, Gmail e Anthropic (chave de API).
4. Crie o formulário e a planilha com as colunas acima e aponte os nós para eles.
5. Ajuste o e-mail do Suprimentos (fictício no exemplo) e o horário do agendamento.
6. Ative o workflow.

## Limitações e próximos passos

- [ ] Atualizar o status `Entregue` automaticamente pela consulta de rastreio. A API oficial dos Correios restringe a consulta a objetos do contrato do remetente, então depende de credenciais do contrato ou de um serviço de terceiros.
- [ ] Migrar o armazenamento da planilha para PostgreSQL (regras de integridade, histórico e consultas SQL).
- [ ] Resumo diário único ao Suprimentos, em vez de um e-mail por pedido.
- [ ] Aviso ao cliente por WhatsApp.

## Prints

**Visão geral dos fluxos no n8n**

![Fluxos no n8n](docs/fluxo.png)

**Mensagem do cliente pedindo o status do pedido**

![Mensagem do cliente](docs/mensagem-cliente.png)

**Rascunho gerado pelo agente de IA** (marcado para revisão humana, pois a entrega passou da previsão)

![Rascunho da IA](docs/rascunho-ia.png)
