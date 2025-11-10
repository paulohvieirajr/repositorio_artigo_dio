# 🔐 Autenticação com Assinatura Simétrica

A autenticação é uma parte essencial em qualquer aplicação que precisa garantir que a informação enviada ou recebida é realmente de uma fonte confiável.  
Uma abordagem simples e eficiente para isso é o uso de **assinatura simétrica**, onde um único segredo é usado tanto para assinar quanto para validar uma mensagem.

---

## ✅ O que é Assinatura Simétrica?

No modelo de assinatura simétrica:

- Existe **um único segredo** compartilhado entre o emissor e o receptor.
- Esse segredo é usado para **gerar uma assinatura** (um hash).
- Quem recebe a mensagem recalcula a assinatura e verifica se ela é igual.
- Se a assinatura for igual → a mensagem é autêntica e não foi alterada.

Esse modelo é baseado em **HMAC (Hash-based Message Authentication Code)**.

---

## 🧠 Onde é Usado?

- Tokens de autenticação **JWT (HS256)**
- Comunicação entre **microserviços**
- **Webhooks** (ex.: GitHub, Stripe, AWS SNS)
- APIs sem estado (**stateless**)

---

## ⚙️ Exemplo Explicado

Imagine que o cliente envia um JSON:

```json
{
  "userId": 123,
  "timestamp": 1731463200000
}``` 



