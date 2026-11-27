---
name: proposta-preview
description: Cria a proposta comercial interativa da agência (apresentação com prévia animada do site, link na bio, perfil no Google, calculadora de retorno e planos) para um novo cliente, a partir do perfil do Instagram dele (JSON do Apify instagram-scraper) e do logo. Use sempre que o usuário pedir "preview", "proposta", "apresentação de site" ou "fazer o mesmo para o cliente X".
---

# Proposta comercial com prévia de site

Você vai montar UMA página HTML que o dono da agência apresenta ao cliente para vender um site. A referência pronta (versão Felipe Costa, corretor) está em `https://github.com/artcode-pro/Review-CorretorFelipe` → `index.html`. Se o repositório estiver anexado à sessão, LEIA esse arquivo antes de começar e reaproveite a estrutura, o CSS da moldura e o JavaScript. Não reinvente.

## 0. Antes de escrever qualquer código, confirme com o usuário

1. Nicho e nome do cliente (corretor, hotel, clínica...). NÃO assuma o nicho do cliente anterior: a conta do retorno muda por nicho.
2. Arquivo JSON do Instagram do cliente (Apify instagram-scraper) e imagem do logo.
3. Dados reais: nome do proponente, WhatsApp do proponente, WhatsApp do cliente, registro profissional do cliente (CRECI, CRM, CNPJ...). Se faltar, use marcação `00000` e AVISE no fim que precisa trocar.
4. Preços: Site + link na bio R$ 2.447 (pagamento único). Perfil no Google "de R$ 497 por R$ 297" (pagamento único, condição para quem fecha junto). Confirme se mudou.

## 1. Analisar o Instagram (JSON)

Com Python, filtre `ownerUsername` do cliente e extraia:
- total de posts, mediana e média de `likesCount` (ignore -1), post com mais curtidas e quantas vezes a mediana ele é;
- quantas legendas pedem "direct" vs "whats" vs "link" (vira o diagnóstico de abertura: "Hoje todo imóvel termina em 'chama no direct'");
- hashtags e bairros/cidades mais citados (vira a região do hero e a faixa animada);
- produtos/imóveis com legenda descritiva (vira os cards; use SÓ fatos da legenda, nunca invente metragem, preço ou bairro);
- frases do próprio cliente sobre propósito (vira citação). NUNCA invente depoimento de cliente.

## 2. Baixar fotos e vídeos reais

- As URLs (`displayUrl`, `childPosts[].displayUrl`, `videoUrl`) vencem em ~4 dias (`oe=` em hex = timestamp). Baixe logo.
- A rede da sessão costuma bloquear o CDN do Instagram (`*.cdninstagram.com`, `*.fna.fbcdn.net`). Liste os hosts exatos dos arquivos escolhidos (máx. 20, sem curinga) e peça liberação com a ferramenta de ambiente (`update_environment` → `add_allowed_hosts`). Não peça "unrestricted".
- Escolha: 4–6 imóveis/produtos (carrossel com mais curtidas e melhor fachada), 1 vídeo aéreo/ambiente para o hero, 2–3 vídeos curtos de tour, 1 vídeo + 2 fotos de entrega/resultado, 1 vídeo do próprio cliente.
- Monte contact sheets (PIL) e OLHE as fotos antes de escolher. Extraia frames dos vídeos (ffmpeg) para ver onde há legenda gravada.
- Processamento (ffmpeg/PIL), sempre sem áudio:
  - hero: `crop` para tirar texto gravado, `scale=960:-2`, `-crf 27 -preset slow -movflags +faststart -an`;
  - vídeos de card: cortar 8–14 s, `scale=540:-2`, `-crf 28`;
  - poster de cada vídeo (`-frames:v 1 -q:v 5`);
  - fotos: 1400 px na principal, 1000 px nas demais, JPEG q78 progressivo.
- Logo: recorte o ícone, fundo branco → transparente, `quantize(96)`. Em fundo escuro, coloque o logo dentro de um círculo branco (as divisões brancas do logo somem no escuro).

## 3. Estrutura da página (não mude)

```
[Abertura da proposta: tela preta, nome do cliente sobe, linha vermelha corre, painéis entram pelas laterais]
┌──────────── PALCO (preto) ────────────┬──── APRESENTAÇÃO (papel branco) ────┐
│ [Celular | Computador]  [Rever abert.]│ chips das 8 etapas + barra progresso │
│  site / bio / Google / gráfico        │ conteúdo da etapa                    │
│  "Passe o mouse para rolar"           │ [← Anterior] 1/8 [Próximo →]         │
└───────────────────────────────────────┴──────────────────────────────────────┘
```
8 etapas (cada uma escolhe o que o palco mostra): Visão geral (site) · Site (site) · Link na bio (bio) · Google (google) · Retorno (gráfico) · Autoridade (google) · Planos (site) · Próximos passos (site). Navegação por chips, botões, setas do teclado e `#hash`.

## 4. Duas identidades que NUNCA se misturam

**Moldura = marca do proponente (fixa):** preto `#000000`, branco `#FFFFFF`, vermelho `#D0021B` (hover `#9B0A1A`). Fonte: Archivo com eixo de largura (`wdth 62..125`), títulos e números `font-weight 800–900; font-stretch:125%`. Nada de fonte fina (o usuário rejeitou Bodoni por parecer frágil).

**Dentro do palco = marca do cliente:** cores tiradas do logo (amostre pixels com PIL) e aprofundadas: fundo quase preto da cor do logo, cor de destaque um pouco mais viva que a do logo, papel claro levemente tingido. Fontes diferentes das da moldura (no Felipe: Bricolage Grotesque nos títulos, Manrope no texto, Montserrat no nome, igual ao logo). Não use vermelho perto do verde do cliente.

## 5. Site do cliente (maquete dentro do palco, largura base 1280 e versão 390)

Ordem das seções:
1. Abertura com logo (overlay da altura da tela visível `--vph`): círculo branco com logo gira e cresce, nome sobe, linha cresce, frase "Realizador de sonhos" (ou slogan dele), tudo sobe e revela o site (~2,1 s).
2. Hero com vídeo de fundo + degradê escuro, menu em pílula translúcida, chip com ponto pulsando ("Entrada a partir de R$ 1.000"), título enorme em 2 linhas (2ª linha na cor de destaque), 2 botões, cartão de simulação com vidro fosco.
3. Faixa de regiões correndo (marquee).
4. Grade de produtos com FOTOS e VÍDEOS reais: 1 card grande com miniaturas + ken burns, cards com selo de condição, selo "Tour em vídeo" com ponto piscando, card escuro "Não achou o que procura?".
5. Como funciona: 4 passos numerados com número vazado e barra de progresso animada.
6. Entregas/resultados (fundo escuro): título forte, citação real do cliente, colagem com vídeo central + 2 fotos flutuando + selo.
7. Quem vai te atender: vídeo do cliente + registro profissional + 4 credenciais.
8. Faixa de chamada na cor de destaque com listras andando.
9. Dúvidas (acordeão), rodapé com nome gigante.

Botões com movimento: brilho passando sozinho a cada ~3,6 s, círculo com seta que gira -45° no hover, sobe 3 px no hover.

Celular (container query `@container site (max-width:600px)`): menu vira ícone, produtos viram carrossel deslizável (`scroll-snap`, 84% de largura) com aviso "Deslize para ver", barra fixa no rodapé "Simule seu financiamento" + ícone WhatsApp (desenhada FORA do conteúdo rolado, dentro do frame do celular). O seletor Celular/Computador abre em Celular quando a tela tem menos de 1000 px.

## 6. Link na bio (390 px)

Vídeo do cliente no topo → logo em círculo com anel na cor de destaque → nome → slogan → selo do registro → botões (principal na cor de destaque com brilho; os outros brancos com ícone e seta) → vitrine de produtos passando sozinha → bloco "Última entrega" com vídeo → Instagram. Mesma abertura com logo.

## 7. Rolagem ao passar o mouse (mecânica exata)

`.vp` (overflow hidden) > `.sizer` > `.inner` (position absolute, largura base, `transform-origin:0 0`).
`s = largura_do_frame / base`, `d = alturaConteudo*s - alturaFrame`.
Repouso: `translateY(0) scale(s)`. Hover ou clique: `translateY(-d) scale(s)` com `transition: transform var(--dur) cubic-bezier(.3,.02,.7,.98)`.
`--dur = clamp(10s, d/s/190, 40s)` (o usuário achou rápido com 700 px/s; 190 px/s ficou bom). Clique/toque alterna a rolagem. `prefers-reduced-motion`: vira rolagem normal.

## 8. O gráfico que fecha a venda (etapa Retorno)

Bloco de cima (o mais importante): "Uma venda paga o investimento" + número grande "2,1 vezes" contando de 0, e duas barras que crescem: Investimento (branca) vs Comissão de 1 venda (vermelha com brilho).
Bloco de baixo: curva da comissão acumulada esperada mês a mês: linha vermelha que se desenha (`stroke-dashoffset`), área em degradê que se revela (`clip-path`), linha tracejada do investimento, linha pontilhada "1 venda = R$ X", ponto "Se paga no mês N" com pulso, valor final, tooltip ao passar o mouse/tocar.
Calculadora (corretor): valor médio do imóvel (190.000), comissão por venda (3%), contatos/mês vindos do site e do Google (6), % que vira venda (2%), checkbox incluir Google.
`venda = valor*com; eco = contatos*conv*venda; invest = 2447 + (google?297:0); pay = invest/eco; vezes = venda/invest`.
Outros nichos: troque a fórmula (hotel = comissão de OTA economizada: diárias × diária × % via app × comissão × % que migra para direto). O argumento principal é sempre "quanto de UMA venda/cliente paga o site".
Todos os números da calculadora contam animados do valor anterior ao novo.

## 9. Movimento da apresentação (moldura)

Abertura de ~1,6 s; itens de cada etapa entram em sequência (70 ms de intervalo); números contam (curtidas, preços, total); barra de progresso vermelha; botão Próximo com brilho e seta; plano principal preto com brilho vermelho pulsando; linha vermelha cresce sob o item ao passar o mouse.

## 10. Regras de honestidade (não negociáveis)

- Perfil no Google: escreva "Nenhuma posição é garantida". O ranking local depende de relevância, distância e reputação, não do site.
- "De R$ 497 por R$ 297" só se 497 for preço real (CDC).
- Fotos ilustrativas nunca passam por reais; não invente avaliações, depoimentos, números de clientes ou preços.
- Diga ao usuário quais premissas da calculadora são suposições.
- Não afirme a identidade de pessoas em fotos/vídeos; pergunte ao usuário se a pessoa no vídeo é o cliente.

## 11. Publicação e entrega

1. Publique como Artifact (privado), com `logo` e `midia/*` em `files`. Lembre o usuário: para o cliente abrir, clicar em **Share** e liberar o link.
2. Gere a pasta do site: `index.html` com `<!doctype html>` + head próprio (og:title, og:description, og:image = poster do hero, favicon = logo), `logo-*.png`, `midia/` só com arquivos usados (apague o resto). HTML minificado fica em ~95 KB; as mídias ficam separadas.
3. Versão arquivo único (opcional): mídias em base64 (~17 MB). Serve para abrir offline; não serve para WhatsApp nem para limites de 288 KB.
4. GitHub Pages (conta `artcode-pro`):
   - Você NÃO consegue criar repositório; o usuário cria (público) em github.com/new.
   - O app do Claude precisa do repositório liberado: github.com/settings/installations → aba **Installed GitHub Apps** → Claude → Configure → Select repositories → adicionar → Save. ("Authorized GitHub Apps" é a aba errada.)
   - Envie os arquivos SOLTOS na raiz (`index.html`, logo, `midia/`, `.nojekyll`, `README.md`, `downloads/` com zip e arquivo único). O GitHub não descompacta zip.
   - O usuário ativa: Repositório → Settings → **Pages** (do repositório, não da conta; a página "Add a verified domain" é a errada) → Deploy from a branch → `main` → `/ (root)` → Save. Link: `https://artcode-pro.github.io/NOME-DO-REPO/`.
   - Você não consegue abrir `github.io` daqui: peça print para conferir.

## 12. Verificação antes de entregar

Renderize com Playwright (desktop 1440×900 e celular 390×844): abertura, site rolado, bio, gráfico depois da animação, rolagem lateral = 0, zero erros no console. Para capturar a página inteira do site, mova o `.fc` para o body sem apagar o `<style>`.

## 13. Formato da resposta ao usuário

Português, direto, sem elogio vazio. Comece pelo que está errado ou faltando. No fim: link, o que mudou em 3–5 itens, e lista numerada do que o usuário precisa trocar ou confirmar (dados `00000`, premissas, identidade de pessoas nos vídeos, validade de promoções).
