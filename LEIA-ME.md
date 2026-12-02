# Nossas Finanças — guia rápido

App de controle financeiro para o casal, com 3 controles: **o seu**, **o da outra pessoa** (cada um vê o próprio no seu celular) e o **Nosso** (conjunto). Você lança tudo falando com o chat, do jeito que fala no dia a dia.

Arquivos desta pasta (todos vão para o GitHub):

| Arquivo | Para quê |
|---|---|
| `index.html` | O app inteiro |
| `manifest.webmanifest`, `sw.js` | Permitem instalar o app na tela do celular e abrir sem internet |
| `icon-192.png`, `icon-512.png` | Ícone do app |

---

## 1. Publicar no GitHub Pages (grátis, uns 5 minutos)

1. Crie uma conta em **github.com** (se ainda não tiver).
2. Clique em **+** (canto superior direito) → **New repository**.
   - Nome: `financas` (ou outro nome)
   - Deixe **Public** (o GitHub Pages gratuito precisa de repositório público; o código fica visível, mas **os dados de vocês não ficam no GitHub**).
   - Clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file**, arraste **os 5 arquivos** desta pasta e clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em *Branch*, escolha **main** e a pasta **/(root)** → **Save**.
5. Espere 1–2 minutos. O endereço vai aparecer ali, algo como:
   `https://SEU-USUARIO.github.io/financas/`

Pronto: já funciona em qualquer celular. **Mas, nesse momento, cada celular guarda os próprios dados.** Para o controle "Nosso" ser o mesmo nos dois celulares, faça o passo 3.

## 2. Instalar no celular (fica com cara de aplicativo)

- **Android (Chrome):** abra o link → menu ⋮ → **Adicionar à tela inicial** / **Instalar app**.
- **iPhone (Safari):** abra o link → botão **Compartilhar** → **Adicionar à Tela de Início**.

Na primeira vez, o app pede o seu nome. **Cada um coloca o próprio nome** no seu celular — é isso que separa o seu controle do controle da outra pessoa.

## 3. Sincronizar os dois celulares (Firebase, grátis)

O GitHub só hospeda o app; ele não guarda dados. Para os dois celulares verem o mesmo controle "Nosso", usamos o **Firebase** do Google (o plano gratuito sobra para um casal).

1. Entre em **console.firebase.google.com** com uma conta Google → **Criar um projeto** (pode desativar o Google Analytics).
2. Menu **Criação → Authentication** → **Vamos começar** → aba **Método de login** → **Anônimo** → **Ativar** → Salvar.
3. Menu **Criação → Firestore Database** → **Criar banco de dados** → local `southamerica-east1 (São Paulo)` → **Iniciar no modo de produção**.
4. Ainda no Firestore, aba **Regras**: apague tudo, cole o texto abaixo e clique em **Publicar**:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /casais/{codigo}/{doc=**} {
         allow read, write: if request.auth != null && codigo.size() >= 8;
       }
     }
   }
   ```

5. Clique na engrenagem ⚙️ → **Configurações do projeto** → em *Seus apps*, clique no ícone **</>** (Web) → dê um apelido → **Registrar app**. Vai aparecer um bloco `const firebaseConfig = { ... }`. Copie só a parte entre chaves `{ ... }`.
6. Em **Authentication → Configurações → Domínios autorizados**, clique em **Adicionar domínio** e coloque `SEU-USUARIO.github.io`.
7. No GitHub, abra o arquivo `index.html` → ícone de lápis ✏️ (editar). Procure a linha:

   ```js
   const FIREBASE_CONFIG = null;
   ```

   e troque por (com os seus valores):

   ```js
   const FIREBASE_CONFIG = {
     apiKey: "AIza...",
     authDomain: "seu-projeto.firebaseapp.com",
     projectId: "seu-projeto",
     storageBucket: "seu-projeto.appspot.com",
     messagingSenderId: "123456789",
     appId: "1:123456789:web:abc123"
   };
   ```

   Clique em **Commit changes**. (Tudo bem essa chave ficar pública: no Firebase ela não é senha, quem protege são as regras do passo 4.)
8. Abra o app nos dois celulares (se já estava aberto, feche e abra de novo). Ele vai pedir o **Código do casal**:
   - Um de vocês toca em **Gerar código novo** e manda o código para o outro.
   - O outro digita **o mesmo código**.
   - Guardem esse código em segredo: quem tem o código consegue ver os dados.

No topo do app vai aparecer **☁️ Sincronizado entre os celulares**.

> Se vocês já tinham lançado coisas antes de ativar a sincronização: antes do passo 7, vá em ⚙️ → **Baixar backup** em cada celular; depois de sincronizar, ⚙️ → **Importar backup**.

---

## Como falar com o chat

Não precisa colocar data: se não disser nada, é **hoje**.

**Gastos**
- `Gastamos R$60 no lanche do Big Dog hoje` → vai para o **Nosso** (porque é "gastamos")
- `Gastei 25 no Uber ontem` → vai para o **seu** controle
- `Big Dog 60` → vai para o controle que estiver selecionado no topo
- Também entende: `anteontem`, `sexta`, `dia 28`, `05/12`, `2 mil`, `35,90`

**Guardar e receber**
- `Guardamos 200 na poupança` · `Tirei 100 da poupança`
- `Recebi 1500 de salário`

**Contas e parcelas**
- `Celular 1200 em 5x vence dia 15` → 5 parcelas de R$ 240 (o valor é o **total**)
- `Parcelamos o sofá em 6x de 250 vencendo dia 20` → 6 parcelas de R$ 250
- `Aluguel 800 todo mês dia 5` → conta fixa, lança os próximos 12 meses
- `Conta de luz 180 vence dia 10`
- `Paguei a conta de luz` → marca como paga

**Perguntas**
- `Com o que gastei esse mês?` · `Quanto gastamos em novembro?`
- `Quanto gastamos no Big Dog?` · `Onde mais gastei?`
- `Quais contas vencem esse mês?` · `Tem conta atrasada?`
- `Quanto guardamos?` · `Resumo do mês`

Errou? Diga **desfazer**, ou abra a aba **Mês**/**Contas** e toque no item para editar ou apagar. Dá também para falar pelo **microfone** 🎤.

## Observações

- O "chatbot" funciona dentro do próprio app, sem inteligência artificial paga: ele reconhece as frases pelos padrões acima. Por isso é grátis, rápido e funciona até sem internet.
- Os controles pessoais aparecem separados no app, mas ficam no mesmo banco do casal. Quem tem o código do casal poderia, tecnicamente, acessar tudo.
- Faça um backup de vez em quando (⚙️ → **Baixar backup**).
