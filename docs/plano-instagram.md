# Plano de Lançamento & Crescimento — Instagram `@gfsolutions.app`

Documentação oficial da estratégia inicial, identidade visual, calendário e textos prontos para o perfil **`@gfsolutions.app`** da **GF Solutions**.

---

## 1. Diagnóstico Inicial da Conta

- **Perfil:** `@gfsolutions.app` (`BUSINESS`, ID `29443209558661907`)
- **Situação no início do plano:** `0` seguidores, `0` seguindo, `0` publicações
- **Conexão MCP (Composio):** Ativa para `@gfsolutions.app` (alias `gfsolutions-app`) e `@gean.masfer` (alias `gean-masfer`)
- **Portfólio oficial contemplado:**
  1. **Simple Mon** *(renomeado de Simple Monday para evitar conflitos de marca)* — Produtividade, tarefas diárias e controle de ponto
  2. **Placar Remoto** — Placar esportivo via Bluetooth/WearOS com narração por voz
  3. **Guardi** — Gestão de rotina, casa, carro, garantias e histórico financeiro

> **Nota técnica de domínio:** O botão do **Simple Mon** em `index.html` ainda aponta para `https://simplemonday.gfsolutions.app.br` até que o subdomínio `simplemon.gfsolutions.app.br` seja configurado no DNS/Vercel. Assim que o novo subdomínio estiver ativo, atualizar o `href` no `index.html`.

---

## 2. Otimização do Perfil (Checklist Pré-Lançamento)

1. **Nome (SEO no Instagram):**
   `GF Solutions | Apps & Tecnologia`
2. **Site na bio:**
   `https://gfsolutions.app.br`
3. **Bio (limite de 150 caracteres — escolher 1 das 3 opções):**
   - **Opção 1 (~111 caracteres):**
     ```text
     🚀 Apps inteligentes: Web, Desktop e Mobile
     📱 Simple Mon • Placar Remoto • Guardi
     👇 Conheça nossas soluções:
     ```
   - **Opção 2 (~129 caracteres):**
     ```text
     💡 Transformamos ideias em apps inteligentes
     💻 Multiplataforma: Web, Desktop e Mobile
     👇 Conheça o Simple Mon, Placar e Guardi:
     ```
   - **Opção 3 (~100 caracteres):**
     ```text
     🚀 Apps inteligentes e multiplataforma
     📱 Simple Mon | Placar Remoto | Guardi
     👇 Acesse nossos apps:
     ```
4. **Destaques (Highlights) iniciais:**
   - `Nossos Apps`
   - `Simple Mon`
   - `Placar Remoto`
   - `Guardi`

---

## 3. Guia de Identidade Visual (Alinhado ao Site)

Extraído diretamente de `style.css`:
- **Fundo principal:** `#070a13` (com grade sutil tech e orbs de brilho neon)
- **Cards (glassmorphism):** `#0c1122` / `rgba(15, 22, 42, 0.88)` com borda sutil em ciano (`rgba(0, 242, 254, 0.25)`)
- **Cores de destaque globais:** `#00f2fe` (ciano), `#4facfe` (azul), `#09f080` (verde neon)
- **Cores por aplicativo:**
  - **Simple Mon:** `#6366f1` (índigo) + `#00f2fe`
  - **Placar Remoto:** `#34d399` / `#09f080` + `#00f2fe`
  - **Guardi:** `#005bb3` / `#38bdf8` + `#09f080`
- **Tipografia:** `Plus Jakarta Sans` (títulos e corpo) + `Share Tech Mono` (badges, contadores e links)
- **Formato dos carrosséis:** `1080×1350px` (proporção 4:5), mantendo logo e título principal da capa centralizados dentro do quadrado central `1080×1080` para não cortar na grade do perfil.

---

## 4. Técnicas de Crescimento Orgânico para Perfil Novo

1. **Collab Posts com `@gean.masfer`:** Publicar os primeiros posts (especialmente o Post 1 de lançamento e o Post 3 do Placar Remoto) em colaboração com `@gean.masfer` para herdar alcance inicial de uma base já existente.
2. **CTA de Palavra-Chave nos Comentários:** Incentivar comentários diretos (`SIMPLEMON`, `PLACAR`, `GUARDI`) para receber o link na DM — gera sinal forte de engajamento logo após a publicação.
3. **Carrosséis Salváveis e Orientados a Dor → Solução:** Abrir a capa com uma situação real do dia a dia antes de apresentar o app.
4. **Build in Public (Bastidores):** Mostrar trechos rápidos do desenvolvimento em Python/Flet e integração com sensores/Bluetooth/WearOS.
5. **Próxima fase (quando houver vídeos reais):** Produzir Reels curtos (15–25s) com hook visual nos primeiros 2 segundos — começando pelo **Placar Remoto** em uso real com smartwatch + narração por voz.

---

## 5. Cronograma e Conteúdo dos 4 Carrosséis de Lançamento

| Ordem | Post | Slides | Horário Sugerido | Observação |
| :---: | :--- | :---: | :---: | :--- |
| **1º** | **Apresentação GF Solutions** | 4 | Dia 1 • Manhã ou 18h | Fixar no topo do perfil + Collab `@gean.masfer` |
| **2º** | **Simple Mon** | 3 | Dia 2 • 12h ou 18h | CTA `SIMPLEMON` nos comentários |
| **3º** | **Placar Remoto** | 3 | Dia 3 • 18h–20h | Collab `@gean.masfer` + CTA `PLACAR` |
| **4º** | **Guardi** | 3 | Dia 4 • 18h–20h | CTA `GUARDI` nos comentários |

### Post 1 — Apresentação GF Solutions (4 slides)
- **Slide 1 (Capa):** `Transformamos ideias em aplicativos inovadores` — Soluções multiplataforma para facilitar sua rotina e impulsionar seu negócio.
- **Slide 2 (O que fazemos):** `Foco Multiplataforma` (Desktop, Web e Mobile), `Recursos & Sensores` (Bluetooth, GPS, acelerômetro, wearables) e `Frameworks Modernos` (Python e Flet).
- **Slide 3 (Nosso Ecossistema):** Apresentação dos 3 apps: `Simple Mon`, `Placar Remoto` e `Guardi`.
- **Slide 4 (CTA):** `Vamos criar algo incrível juntos?` + `gfsolutions.app.br`.

**Legenda:**
```text
Chegou o perfil oficial da GF Solutions! 🚀

Transformamos ideias em aplicativos inteligentes, rápidos e multiplataforma (Desktop, Web e Mobile), unindo design moderno e integração real com sensores, Bluetooth e wearables.

Deslize para conhecer os nossos 3 aplicativos já no ar:
👉 Simple Mon — produtividade e controle de ponto
👉 Placar Remoto — placar via Bluetooth/WearOS com narração por voz
👉 Guardi — organização da casa, carro, garantias e finanças

Qual desses apps você quer testar primeiro? Comenta aqui embaixo! 👇

🔗 Acesse todos pelo link na bio: gfsolutions.app.br

#GFSolutions #DesenvolvimentoDeApps #Aplicativos #Tecnologia #Python #Flet #Multiplataforma #Inovacao
```

### Post 2 — Simple Mon (3 slides)
- **Slide 1 (Capa):** `Sua rotina profissional finalmente sob controle.` (com mini dashboard + registro de ponto `08:00`).
- **Slide 2 (Dor → Solução):** `Tarefas organizadas`, `Registro de ponto` e `Visão clara da rotina`.
- **Slide 3 (CTA):** `Organize seu trabalho com o Simple Mon` + `gfsolutions.app.br` + `Comente SIMPLEMON para receber o link na DM`.

**Legenda:**
```text
Tarefa em um app, horário de ponto em outro, e no fim do dia nada bate? 😅

O Simple Mon nasceu para juntar tudo o que importa na sua jornada de trabalho dentro de um dashboard simples, rápido e intuitivo:
✅ Gestão prática de tarefas do dia a dia
⏱️ Registro de ponto e controle de horas
📊 Visão clara da sua rotina profissional

Quer testar agora? Comente "SIMPLEMON" aqui embaixo que eu te envio o link direto na DM! 💬

🌐 gfsolutions.app.br

#SimpleMon #Produtividade #ControleDePonto #GestaoDeTarefas #HomeOffice #Organizacao #GFSolutions
```

### Post 3 — Placar Remoto (3 slides)
- **Slide 1 (Capa):** `Chega de esquecer o placar no meio do jogo.` (com widget de placar `02 : 01` + `BT WEAROS • CONECTADO` + `NARRAÇÃO POR VOZ ATIVA`).
- **Slide 2 (Diferenciais):** `Controle via Bluetooth`, `Narração por voz` e `Para qualquer partida`.
- **Slide 3 (CTA):** `Leve o Placar Remoto para o próximo jogo` + `placar.gfsolutions.app.br` + `Comente PLACAR`.

**Legenda:**
```text
"Quanto tá o jogo mesmo?" — Nunca mais passe por isso no meio da partida! 🏆

Com o Placar Remoto, você transforma qualquer pelada, treino ou campeonato com tecnologia de verdade:
📡 Controle via Bluetooth (por controle remoto ou smartwatch WearOS)
🔊 Narração automática do placar por voz em tempo real
⚽ Ideal para futebol, vôlei, beach tennis e muito mais

Marca aquele amigo que sempre erra a contagem do placar ou comenta "PLACAR" para receber o link na DM! 👇

🌐 placar.gfsolutions.app.br

#PlacarRemoto #Esportes #BeachTennis #FutebolAmador #Volei #WearOS #Bluetooth #GFSolutions
```

### Post 4 — Guardi (3 slides)
- **Slide 1 (Capa):** `Onde você guarda as garantias e os gastos da casa e do carro?` (grid `Casa`, `Carro`, `Garantias`, `Gastos`).
- **Slide 2 (Recursos):** `Casa & Carro em dia`, `Garantias sempre à mão` e `Histórico financeiro`.
- **Slide 3 (CTA):** `Proteja e organize sua rotina com o Guardi` + `guardi.gfsolutions.app.br` + `Comente GUARDI`.

**Legenda:**
```text
Quando um eletrônico dá problema ou chega a hora da revisão do carro, você sabe onde estão os registros e a garantia? 📄🔍

O Guardi organiza a sua rotina e guarda em um só lugar tudo o que você precisa proteger e acompanhar:
🏠 Registros da casa e compromissos
🚗 Manutenções e histórico do carro
🛡️ Garantias de produtos sempre à mão
💰 Histórico claro dos seus gastos

Salve este post para lembrar depois e comente "GUARDI" se quiser o link direto na DM! 👇

🌐 guardi.gfsolutions.app.br

#Guardi #OrganizacaoPessoal #ControleFinanceiro #Garantias #GestaoDomestica #GFSolutions #Aplicativos
```
