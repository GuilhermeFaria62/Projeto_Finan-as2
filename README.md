# 💰 Controle de Finanças — Render (gratuito)

Aplicação web para controle de gastos, pronta para deploy no Render.com (100% gratuito).

---

## 🚀 Deploy no Render (passo a passo)

### 1. Suba o projeto no GitHub

1. Acesse [github.com](https://github.com) e crie um repositório novo
2. Clique em **"Add file" → "Upload files"**
3. Arraste **todos os arquivos**: server.js, package.json, render.yaml, README.md e a pasta public/
4. Clique em **"Commit changes"**

---

### 2. Crie o serviço Web no Render

1. Acesse [render.com](https://render.com) e faça login com GitHub
2. Clique em **"New +"** → **"Web Service"**
3. Conecte o repositório criado
4. Preencha:
   - Name: controle-financas
   - Runtime: Node
   - Build Command: npm install
   - Start Command: npm start
   - Plan: Free
5. Clique em **"Create Web Service"**

---

### 3. Crie o banco PostgreSQL

1. No painel → **"New +"** → **"PostgreSQL"**
2. Name: financas-db | Plan: Free
3. Aguarde ficar **"Available"**
4. Copie a **"Internal Database URL"**

---

### 4. Conecte o banco ao serviço

1. Vá no Web Service → aba **"Environment"**
2. Adicione a variável:
   - Key: DATABASE_URL
   - Value: cole a Internal Database URL
3. Salve — redeploy automático

---

### 5. Ative o keep-alive

1. Na aba Environment, adicione mais uma variável:
   - Key: RENDER_EXTERNAL_URL
   - Value: sua URL pública (ex: https://controle-financas.onrender.com)
2. Salve

---

## Sobre o plano gratuito

- O serviço dorme após 15 min sem uso — o keep-alive mantém acordado enquanto você usa
- Primeira visita após longo período pode demorar ~30s para acordar
- O banco PostgreSQL gratuito expira após 90 dias — basta recriar e atualizar DATABASE_URL
