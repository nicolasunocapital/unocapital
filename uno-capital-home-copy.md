# Uno Capital — Home (index.html, V38)

Estrutura e copy completas da página inicial, na ordem em que aparecem. Texto em **negrito** nos títulos corresponde aos trechos destacados (`<strong>`) no site.

## Metadados (head)

- **Title:** Uno Capital | Gestão única para quem não para de construir
- **Meta description:** Uno Capital — consultoria de investimentos, planejamento patrimonial, imóveis PF, incorporadoras, crédito e câmbio para empresas.
- **Fonte:** Montserrat (400, 500, 600, 700)

---

## 1. Header / Navegação (fixo no topo, sobre o hero)

- **Logo:** Uno Capital (`uno-capital_principal_branco-fios-dourados.svg`) → link para `#inicio`
- **Links:**
  1. A Uno → `#uno`
  2. Soluções → `#solucoes`
  3. Como funciona → `#como-funciona`
  4. Imóveis PF → `imoveis-pf.html`
  5. Incorporação → `incorporadoras.html`
  6. **Empresas ⌄** (dropdown)
     - **Câmbio** — _Câmbio e Trade Finance_ → `cambio.html`
     - **Crédito** — _Crédito para empresas_ → `credito.html`
- **Mobile (≤900px):** botão hambúrguer ☰ (vira ×) que abre um drawer com os mesmos links; "Empresas" aparece como rótulo com os subitens Câmbio e Crédito.

---

## 2. Hero (`#inicio`)

Layout em duas colunas (desktop): título à esquerda, tagline + texto + CTA à direita. Fundo com formas geométricas decorativas (7 elementos `g1`–`g7`).

- **Eyebrow:** Gestão patrimonial e investimentos
- **H1:**
  > Você,
  > **Seu patrimônio,**
  > **Seu legado,**
  > Em um só lugar.
- **Tagline:** Seja único. Seja **Uno Capital.**
- **Subtexto:** Sua consultoria de investimentos independente do banco ou corretora de sua escolha, construída para você.
- **CTA (botão dourado):** Fale com um especialista → `#contato`

---

## 3. Faixa de parceiros (logo abaixo do hero)

Carrossel/marquee contínuo (aria-label: "Instituições parceiras em movimento"). Itens em texto, repetidos duas vezes para o loop:

BTG Pactual · Avenue · XP · Safra · Itaú · Banco do Brasil · C6 Bank · Prudential · Icatu · Rivool

---

## 4. Intro — "Uma visão única"

- **Kicker:** Uma visão única
- **H2:** Seu patrimônio cresceu.
  **Sua estratégia também.**
- **Parágrafo 1:** Patrimônio, investimentos, imóveis e negócios não deveriam ser analisados de forma isolada. A Uno conecta essas decisões em uma única visão.
- **Parágrafo 2:** É entender onde você está, onde quer chegar e quais estruturas fazem sentido para cada etapa da sua vida e do seu patrimônio.
- **Assinatura:** Uma relação. Uma visão. Um plano.
- **Imagem:** `assets/ambiente.jpg` (embutida em base64 no HTML) — alt: "Ambiente contemporâneo com materiais nobres, referência fotográfica da Uno Capital"

---

## 5. Soluções Uno (`#solucoes`)

- **Kicker:** Soluções Uno
- **H2:** As decisões financeiras
  **conectadas.**
- **Texto de apoio:** Uma estrutura para atender diferentes necessidades do cliente, sem transformar sua vida financeira em uma coleção de fornecedores desconectados.

**Grid de 5 cards:**

| # | Título | Descrição |
|---|--------|-----------|
| 01 | Investimentos Brasil e Internacional | Construção e acompanhamento de carteiras, com estratégia, diversificação, liquidez e visão de longo prazo. |
| 02 | Planejamento financeiro | Organização financeira, definição de objetivos e estruturação das decisões para cada etapa da vida. |
| 03 | Wealth services | Organização do patrimônio, objetivos, liquidez, proteção, eficiência tributária e sucessão em uma estratégia integrada. |
| 04 | Seguros | Proteção para família, renda, patrimônio e negócios, de acordo com os riscos e objetivos de cada cliente. |
| 05 | Construção de patrimônio | Estruturação e busca de alternativas de crédito para aquisição de imóveis, considerando prazo, custo e capacidade financeira. |

---

## 6. O que muda (`#consultoria`)

Seção centralizada, fundo cinza-claro.

- **Kicker:** O que muda
- **H2:** O que muda na prática **e no seu bolso.**
- **Parágrafo:** Além da independência para escolher onde investir, o modelo de consultoria também muda a economia da relação. Nas aplicações elegíveis, buscamos as melhores condições disponíveis e o cliente pode ter acesso ao cashback da operação — um valor adicional que permanece no patrimônio.

**2 pontos (cards com borda dourada no topo):**

1. **Melhores condições disponíveis** — Trabalhamos para acessar a condição disponível mais adequada para cada produto e perfil.
2. **Cashback para o cliente** — Nos produtos elegíveis, o benefício fica com o cliente e pode reforçar a rentabilidade líquida da carteira.

- **Disclaimer (texto pequeno):** *Taxas, produtos elegíveis e condições de cashback variam conforme instituição, produto, emissor e elegibilidade.

---

## 7. Como funciona (`#como-funciona`)

Duas colunas: título + foto à esquerda, etapas à direita.

- **Kicker:** Como funciona
- **H2:** Primeiro entendemos.
  Depois **construímos.**
- **Imagem:** `assets/cliente-familia.jpg` (embutida em base64) — alt: "Consultor em conversa com clientes em ambiente contemporâneo no Rio Grande do Sul"

**4 etapas:**

| # | Título | Descrição |
|---|--------|-----------|
| 01 | Entendemos sua história | Patrimônio, renda, negócios, família, objetivos e o momento atual. |
| 02 | Mapeamos as necessidades | Identificamos oportunidades, riscos, liquidez e decisões que precisam ser conectadas. |
| 03 | Construímos a estratégia | Organizamos investimentos e soluções financeiras de acordo com os objetivos definidos. |
| 04 | Acompanhamos | O patrimônio muda, os objetivos mudam e a estratégia precisa acompanhar. |

---

## 8. Formas de atendimento (aria-label: "Formas de atendimento")

- **Kicker:** Duas formas de contar com a Uno
- **H3:** Um acompanhamento contínuo.
  **Ou uma decisão pontual.**
- **Texto de apoio:** Nem todo momento financeiro exige o mesmo tipo de acompanhamento. Por isso, a Uno oferece duas formas de consultoria, de acordo com a necessidade e o momento de cada cliente.

**2 cards:**

1. **01 — Acompanhamento contínuo**
   Para quem quer ter a Uno ao lado nas decisões de investimentos e patrimônio. Construímos a estratégia, acompanhamos a carteira e fazemos os ajustes necessários conforme os objetivos e o momento do cliente.
   _Etiqueta:_ Para quem busca acompanhamento próximo e contínuo

2. **02 — Consultoria pontual**
   Para quem precisa de uma análise independente antes de uma decisão específica. Avaliamos o cenário, organizamos os principais pontos e orientamos o próximo passo de forma objetiva.
   _Etiqueta:_ Para decisões específicas ou uma segunda opinião

---

## 9. A Uno (`#uno`)

- **Kicker:** A Uno
- **H2:** Uma consultoria construída **para estar ao lado do cliente.**

**Coluna da foto:**
- **Imagem:** foto do fundador (embutida em base64) — alt: "Nicolas Paes, fundador da Uno Capital"
- **Nome:** Nicolas Paes
- **Cargo:** Economista · Consultor de Valores Mobiliários registrado na CVM · Sócio-fundador da Uno Capital

**Coluna de texto:**
- **Rótulo:** Minha história
- **P1:** Ao longo da minha trajetória no mercado financeiro, fui entendendo que cuidar de patrimônio vai muito além de escolher investimentos. É preciso conhecer a pessoa por trás do dinheiro, seus objetivos, sua família, seus negócios e o momento de vida em que cada decisão acontece.
- **P2:** Foi dessa visão que nasceu a Uno Capital. Uma consultoria independente, criada para colocar o cliente no centro e ter liberdade para trabalhar com o banco ou corretora que fizer sentido para cada necessidade.
- **P3:** A proposta é simples: olhar o patrimônio como um todo, transformar objetivos em estratégia e acompanhar cada etapa da construção. Investimentos, planejamento, proteção, crédito, câmbio e patrimônio fazem parte da mesma conversa.
- **P4:** Hoje, à frente da Uno, mantenho uma estrutura enxuta e próxima, com contato direto e responsabilidade pessoal por cada relação. Acredito que uma empresa de patrimônio deve crescer com a mesma lógica que orienta nosso trabalho: consistência, confiança e visão de longo prazo.
- **Assinatura:** Gestão única para quem não para de construir.

---

## 10. Números (aria-label: "Números da Uno Capital")

4 métricas em linha (2×2 no mobile):

| Valor | Rótulo |
|-------|--------|
| +150 | Famílias atendidas |
| +6 | Anos de experiência |
| +8 | Estados de atuação |
| +R$100MM | Em atendimento |

---

## 11. CTA final — Contato (`#contato`)

- **Kicker:** Vamos conversar
- **H2:** Seu patrimônio levou anos para ser construído.
  **Vale ter uma estratégia para ele.**
- **Texto:** Conte um pouco sobre o seu momento. A partir daí, entendemos se a Uno faz sentido para você.
- **CTA (botão dourado):** Fale com um especialista → `mailto:contato@unocapital.com.br`

---

## 12. Footer

Três colunas:

**Coluna 1 — Marca**
- Logo Uno Capital (branco com fios dourados)
- Consultoria de investimentos e estruturação financeira para famílias, empresários e profissionais.
- Gestão única para quem não para de construir.

**Coluna 2 — Soluções**
- Investimentos → `#solucoes`
- Planejamento financeiro → `#solucoes`
- Wealth services → `#solucoes`
- Seguros → `#solucoes`

**Coluna 3 — Empresas & Imóveis**
- Imóveis PF → `imoveis-pf.html`
- Incorporação → `incorporadoras.html`
- Crédito → `credito.html`
- Câmbio → `cambio.html`
- Contato → `#contato`

**Linha de copyright**
- © 2026 Uno Capital. Todos os direitos reservados.
- Gestão única para quem não para de construir.

---

## Anexo — Comportamento e assets

- **Scripts:** dropdown "Empresas" abre/fecha por clique (fecha ao clicar fora); menu mobile alterna ☰/× e fecha ao clicar em um link.
- **Âncoras da página:** `#inicio`, `#solucoes`, `#consultoria`, `#como-funciona`, `#uno`, `#contato`.
- **Assets usados:** `assets/uno-capital_principal_branco-fios-dourados.svg` (nav e footer); fotos da intro, do "Como funciona" e do fundador embutidas em base64.
- **Páginas irmãs (não incluídas aqui):** `imoveis-pf.html`, `incorporadoras.html`, `credito.html`, `cambio.html`.
