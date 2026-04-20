# flow — PWA de Controle Financeiro

App de controle financeiro pessoal como PWA (Progressive Web App). Funciona offline, instala na tela inicial do celular e não precisa de servidor.

---

## 📁 Estrutura do projeto

```
flow-pwa/
├── index.html      ← App completo (HTML + CSS + JS)
├── manifest.json   ← Configuração PWA
├── sw.js           ← Service Worker (modo offline)
├── vercel.json     ← Configuração de deploy
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

---

## 🚀 Como publicar no Vercel (passo a passo para iniciantes)

### Pré-requisitos
- Conta gratuita no GitHub: https://github.com
- Conta gratuita no Vercel: https://vercel.com

---

### Passo 1 — Criar conta no GitHub

1. Acesse https://github.com/signup
2. Crie sua conta (é grátis)
3. Confirme o e-mail

---

### Passo 2 — Criar repositório no GitHub

1. Clique no botão verde **"New"** (canto superior esquerdo)
2. Nome do repositório: `flow-pwa`
3. Deixe como **Public**
4. Clique em **"Create repository"**

---

### Passo 3 — Fazer upload dos arquivos

No repositório criado:

1. Clique em **"uploading an existing file"** (link no meio da página)
2. Arraste **todos** os arquivos desta pasta para a área de upload:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `vercel.json`
3. Para os ícones: clique em **"Add files"** novamente, crie uma pasta `icons` e faça upload de `icon-192.png` e `icon-512.png`
4. Clique em **"Commit changes"**

> **Dica:** Se preferir usar GitHub Desktop (mais fácil), baixe em https://desktop.github.com

---

### Passo 4 — Criar conta no Vercel

1. Acesse https://vercel.com/signup
2. Clique em **"Continue with GitHub"**
3. Autorize o Vercel a acessar sua conta GitHub

---

### Passo 5 — Fazer o deploy

1. No Vercel, clique em **"Add New Project"**
2. Em "Import Git Repository", selecione **flow-pwa**
3. Clique em **"Import"**
4. Na tela de configuração:
   - **Framework Preset:** deixe como `Other`
   - **Root Directory:** deixe em branco
   - **Build Command:** deixe em branco
   - **Output Directory:** deixe em branco
5. Clique em **"Deploy"**

Aguarde cerca de 30 segundos...

---

### Passo 6 — Acessar seu app!

Após o deploy, o Vercel vai te dar um link assim:
```
https://flow-pwa-seunome.vercel.app
```

Abra esse link no celular.

---

## 📲 Como instalar no celular (como app nativo)

### Android (Chrome):
1. Abra o link do app no Chrome
2. Um banner "Instalar flow" vai aparecer automaticamente
3. Toque em **Instalar**
4. O app vai aparecer na tela inicial!

### iPhone (Safari):
1. Abra o link no **Safari** (não no Chrome)
2. Toque no botão de compartilhar (quadrado com seta para cima)
3. Role para baixo e toque em **"Adicionar à Tela de Início"**
4. Confirme tocando em **"Adicionar"**

---

## 🔄 Atualizar o app

Quando quiser alterar algo:

1. Edite os arquivos no GitHub (clique no arquivo → lápis de editar)
2. Clique em **"Commit changes"**
3. O Vercel faz o deploy automaticamente em ~30 segundos!

---

## ✅ Funcionalidades

- **Dashboard** — saldo atual, quanto pode gastar por dia, alerta de risco
- **Períodos** — ciclos de pagamento (15 e 5° dia útil), fixas com controle de pagamento
- **Lançar** — teclado numérico rápido, categorias automáticas
- **Insights** — análise de gastos por categoria com sugestões inteligentes
- **Modo offline** — funciona sem internet após primeira carga
- **Instalação PWA** — banner automático de instalação

---

## 💾 Dados

Todos os dados ficam salvos **localmente no seu celular** (localStorage).  
Nada é enviado para nenhum servidor.

---

## 🛠 Personalização rápida

Para alterar sua renda ou dia de pagamento:  
→ Abra o app → Insights → "Redefinir todos os dados" → configure novamente no onboarding
