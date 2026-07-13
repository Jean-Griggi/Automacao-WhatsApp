# Guia passo a passo — Atendimento com IA no n8n (WAHA)

Este guia explica como colocar pra rodar o esqueleto

O fluxo faz o seguinte:

1. Recebe a mensagem do WhatsApp (via WAHA).
2. Ignora mensagens de grupo.
3. Normaliza os dados e carrega o "prompt" da IA.
4. Verifica se está dentro do horário de atendimento.
5. Passa a conversa pro **AI Agent**, que atende, classifica (Previdenciário / Administrativo / Penal) e agenda.
6. Devolve a resposta pro WhatsApp.

---

## 0. Antes de começar (o que você precisa ter)

- **WAHA** rodando e com a sessão `default` conectada (QR já escaneado). ✅ você já tem.
- **n8n** rodando, com o webhook `waha-events` publicado. ✅ você já tem.
- Uma **chave de API do Groq** (grátis): crie em [https://console.groq.com](https://console.groq.com/) → _API Keys_. É o "cérebro" da IA.
- O arquivo **`esqueleto-atendimento-ia.json`**.

---

## 1. Importar o esqueleto no n8n

1. Abra o n8n.
2. Canto superior direito → menu **⋮** (três pontos) → **Import from File**.
3. Selecione o arquivo `esqueleto-atendimento-ia.json`.
4. O fluxo aparece com todos os nós e ligações prontos. Alguns estão marcados **"(a construir)"** — são os que vamos preencher.

> Se algum nó aparecer com um aviso amarelo, é só porque ainda falta configurar credencial ou parâmetro. Normal nesta fase.

---

## 2. Conferir o Webhook

1. Clique no nó **Webhook (WAHA)**.
2. Confirme: método **POST**, caminho **`waha-events`**.
3. Como o webhook já estava funcionando antes, não precisa mexer. Só garanta que o fluxo será **publicado** no final (botão _Publish_).

---

## 3. Nó "É grupo?" (já pronto)

Esse nó separa grupos de conversas individuais.

- Saída **true** = veio de grupo → vai pro _Ignorar grupo_ (não responde).
- Saída **false** = conversa individual → segue o atendimento.

Nada a configurar. Se um dia quiser **atender grupos também**, é só ligar a saída _true_ no resto do fluxo.

---

## 4. Nó "Instruções" (normaliza + prompt)

Esse é o nó mais importante de ajustar. Ele cria os campos que o resto do fluxo usa:

|Campo|Para que serve|
|---|---|
|`numero`|número do cliente (sem o `@c.us`)|
|`nome`|nome que aparece no WhatsApp|
|`mensagem`|o texto que a pessoa mandou|
|`chatId`|destino da resposta|
|`messageId`|id da mensagem original|
|`instrucao`|**o prompt da IA** (como ela deve se comportar)|

**O que você precisa fazer aqui:** editar o campo `instrucao`. Abra o nó, encontre esse campo e ajuste o texto. Troque o `[NOME]` pelo nome do escritório e adapte as regras. Modelo que já vem:

```
Você é o assistente virtual do escritório de advocacia [NOME]. Atenda em
português, de forma cordial e objetiva, em mensagens curtas próprias para WhatsApp.

Seu papel:
1. Cumprimentar e entender a necessidade do cliente.
2. Classificar o atendimento em: Previdenciário, Administrativo ou Penal.
3. Se o cliente quiser agendar, colete nome completo, tipo de atendimento e
   melhor dia/horário, e confirme ao final.

Regras: nunca dê orientação jurídica definitiva nem invente informações.
Se o assunto fugir do escopo, oriente a pessoa a falar com um advogado.
```

> **Dica:** quanto mais claro e específico o prompt, melhor a IA atende. Você pode incluir horários, endereço, valores de consulta, o que o escritório faz e não faz, etc.

---

## 5. Nó "Dentro do horário?"

Verifica se é dia útil (seg–sex) entre 9h e 18h, horário de Brasília.

- Saída **true** (dentro) → vai pro AI Agent.
- Saída **false** (fora) → vai pra _resposta fora de horário_.

Para mudar o expediente, abra o nó e ajuste os números na expressão:

```
DateTime.now().setZone('America/Sao_Paulo').weekday <= 5   // 1=seg ... 7=dom
&& DateTime.now().setZone('America/Sao_Paulo').hour >= 9    // abre 9h
&& DateTime.now().setZone('America/Sao_Paulo').hour < 18    // fecha 18h
... (100 linhas)
