---
title: DESIGN.md — Ferramentas do Sam
author: José Samuel Silva
version: 1.0
updated: 2026-12-03
applies_to: [Demandas (Android/WebView + PWA iPhone), Consulta CNPJ, Preencher CNAB240, novas ferramentas HTML]
---

# DESIGN.md — Ferramentas do Sam

Guia visual único para todas as ferramentas internas de trabalho (agência 2947).
**Antes de criar ou mexer em qualquer tela, siga este arquivo.** Se uma regra aqui
conflitar com o código existente, o código deve ser ajustado para este guia.

## 1. Direção

- **Estilo:** Flat, limpo, utilitário. Ferramenta de trabalho, não site vitrine.
- **Prioridade:** rapidez no atendimento > beleza. Uma ação principal por tela.
- **Uso real:** celular na mão, na agência ou em visita a cliente, às vezes com sol.
  Tudo tem que funcionar com uma mão e com internet ruim.
- **Identidade:** vermelho como cor de destaque, superfícies neutras (cinza/branco),
  sem gradientes chamativos, sem sombras pesadas.
- **Claro e escuro:** sempre os dois, seguindo `prefers-color-scheme`.

## 2. Cores (tokens)

Nunca use hex solto nos componentes: use sempre as variáveis abaixo.
Todos os pares de texto foram conferidos (contraste mínimo 4.5:1).

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--bg` | `#f5f5f7` | `#0e0e10` | Fundo da página |
| `--card` | `#ffffff` | `#1c1c1e` | Cartões, folhas, modais |
| `--card2` | `#f7f7f9` | `#26262a` | Cartão dentro de cartão, linhas alternadas |
| `--input` | `#ffffff` | `#2a2a2e` | Campos de formulário |
| `--line` | `#e5e5ea` | `#2e2e32` | Bordas e divisórias |
| `--text` | `#1d1d1f` | `#f2f2f7` | Texto principal |
| `--text2` | `#3a3a3c` | `#d1d1d6` | Texto secundário forte |
| `--muted` | `#6e6e73` | `#9a9aa1` | Legendas, datas, dicas |
| `--red` | `#cc092f` | `#cc092f` | Fundo de botão principal, cabeçalho, ícone ativo |
| `--red-text` | `#cc092f` | `#ff6b84` | Texto/link vermelho (no escuro precisa clarear) |
| `--red-strong` | `#a50726` | `#a50726` | Botão principal pressionado |
| `--red-soft` | `#fff5f6` | `#2b1317` | Fundo de alerta/atrasado |
| `--on-red` | `#ffffff` | `#ffffff` | Texto sobre vermelho |
| `--ok` | `#11823b` | `#4cc26b` | Concluído, aprovado, sem restrição |
| `--ok-soft` | `#e7f6ec` | `#14301e` | Fundo de sucesso |
| `--warn` | `#b45309` | `#f5a524` | Pendente, aguardando (ex.: aguardando FIRP) |
| `--warn-soft` | `#fff7e6` | `#33240a` | Fundo de pendência |
| `--info` | `#1d4ed8` | `#60a5fa` | Informação neutra, links comuns |

**Correções em relação ao que existe hoje:**
- O verde `#1f9d55` do Demandas não passa contraste como texto no fundo branco (3.5:1).
  Troque por `--ok` (`#11823b`).
- Texto vermelho `#cc092f` no tema escuro fica ilegível (3.3:1). Use `--red-text`.
- Unifique os nomes: o Consulta CNPJ usa `--fg/--mut/--r1`, e o Demandas usa
  `--text/--muted/--red`. O padrão daqui pra frente é o desta tabela.

**Regra de status:** nunca indique status só pela cor. Sempre cor + texto ou ícone
(ex.: "✓ Aberta", "Aguardando FIRP"). Muita gente não distingue vermelho de verde.

## 3. Tipografia

Fonte do sistema: carrega instantaneamente, funciona offline e no WebView.
Não use Google Fonts nas ferramentas de trabalho.

```css
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
```

| Papel | Tamanho | Peso | Altura de linha |
|---|---|---|---|
| Título da tela | 22px | 700 | 1.25 |
| Título de cartão/seção | 17px | 600 | 1.3 |
| Corpo | 16px | 400 | 1.5 |
| Secundário | 14px | 400 | 1.45 |
| Legenda/etiqueta | 12px | 600 | 1.3 |

- Nunca use corpo abaixo de 16px em campos de input: o iPhone dá zoom sozinho.
- Números (CNPJ, CPF, conta, valores): `font-variant-numeric: tabular-nums;`, para alinhar.
- CNPJ e CPF sempre formatados (`00.000.000/0000-00`, `000.000.000-00`).
- Valores em real: `R$ 1.234,56` (use `toLocaleString('pt-BR', {style:'currency', currency:'BRL'})`).

## 4. Espaçamento e forma

Escala de 4px: `4 · 8 · 12 · 16 · 20 · 24 · 32`.

| Token | Valor | Uso |
|---|---|---|
| `--sp-1` | 4px | Ícone ↔ texto |
| `--sp-2` | 8px | Entre itens de uma lista compacta |
| `--sp-3` | 12px | Padding interno de chip/etiqueta |
| `--sp-4` | 16px | Padding de cartão, margem lateral da tela |
| `--sp-6` | 24px | Entre seções |
| `--r-sm` | 10px | Inputs, botões |
| `--r-md` | 14px | Cartões, modais |
| `--r-pill` | 999px | Chips, etiquetas de status, abas |

Sombras: só uma, leve, para elementos flutuantes (modal, botão flutuante):
`--shadow: 0 4px 16px rgba(0,0,0,.08);` (no escuro: `rgba(0,0,0,.4)`).
Cartões comuns usam borda `1px solid var(--line)`, sem sombra.

## 5. Componentes

**Botões**
- Altura mínima **44px**, área de toque mínima 44×44px, 8px de distância entre botões.
- Principal: fundo `--red`, texto `--on-red`, peso 600. Só **um** por tela.
- Secundário: fundo `--card`, borda `--line`, texto `--text`.
- Perigo (excluir, cancelar conta): texto `--red-text`, sempre com confirmação.
- Ao enviar: desativa o botão e mostra "Enviando…" (evita clique duplo).

**Campos de formulário**
- Label **visível acima** do campo. Placeholder não substitui label.
- Use o teclado certo: `inputmode="numeric"` para CNPJ/CPF/conta, `type="tel"` para telefone,
  `type="email"` para e-mail.
- Valide ao sair do campo (CNPJ com dígito verificador), com o erro **embaixo do campo**,
  em `--red-text`, dizendo como corrigir ("CNPJ inválido: confira os 2 últimos dígitos").
- Botão de colar/limpar ao lado de CNPJ, porque o uso real é copiar do sistema.

**Cartões de cliente/demanda**
- Linha 1: nome da empresa (17px/600) + etiqueta de status (pill) à direita.
- Linha 2: CNPJ formatado + responsável/carteira em `--muted`.
- Ações rápidas (WhatsApp, ligar, copiar) como ícones de 44px **com `aria-label`**.
- Atrasado: borda esquerda de 3px `--red` + fundo `--red-soft`.

**Etiquetas de status (pills)**
| Status | Fundo | Texto |
|---|---|---|
| Concluído / Aberta | `--ok-soft` | `--ok` |
| Pendente / Aguardando | `--warn-soft` | `--warn` |
| Atrasado / Restrição | `--red-soft` | `--red-text` |
| Neutro / Info | `--card2` | `--text2` |

**Navegação**
- Barra inferior com no máximo 5 abas, ícone + texto, aba ativa em `--red-text`.
- Cabeçalho fixo simples: título da tela à esquerda, no máximo 2 ações à direita.
- O botão Voltar do Android sempre fecha o modal ou volta a aba, nunca sai do app sem querer.

**Feedback**
- Toast embaixo, 3 segundos, para ações concluídas ("Copiado", "Salvo").
- Carregamento acima de 300ms: skeleton ou spinner no próprio botão.
- Estado vazio: frase curta + ação ("Nenhuma demanda hoje. + Nova demanda").
- Sem internet: faixa discreta no topo, "Offline: as alterações serão enviadas depois".

## 6. Ícones

- Use SVG em linha (estilo Lucide: traço de 2px, cantos arredondados), tamanho 20–24px.
- **Não use emoji como ícone de botão ou navegação.** Emoji só em textos de mensagem
  para cliente, se fizer sentido.
- Ícone sozinho precisa de `aria-label` ("Abrir WhatsApp", "Copiar CNPJ").

## 7. Movimento

- Transições de 150–200ms, `ease-out`. Saída mais rápida que entrada.
- Anime só `opacity` e `transform`, nunca `width/height`.
- Respeite `@media (prefers-reduced-motion: reduce)` e desligue animações nesse caso.
- Nada de animação decorativa: movimento só para mostrar o que mudou.

## 8. Layout

- Mobile primeiro. Largura de referência de 375px. Sem rolagem horizontal, nunca.
- Conteúdo em coluna única no celular. A partir de 768px, conteúdo com máximo de 720px
  centralizado (ou 2 colunas em listas).
- Respeite as áreas seguras: `padding-bottom: env(safe-area-inset-bottom)` na barra inferior
  (iPhone com PWA).
- Meta viewport: `width=device-width, initial-scale=1, viewport-fit=cover`.
  **Não** bloqueie o zoom.

## 9. Textos e tom

- Português do Brasil, frases curtas, verbo no começo do botão ("Salvar", "Enviar no WhatsApp").
- Mensagens para cliente: seguir o tom das regras de comunicação do Bradesco
  (cordial, direto, assinatura "Samuel, Gerente Assistente do Bradesco").
- Nunca mostrar dado de cliente em ferramenta publicada no GitHub Pages sem login.

## 10. CSS base (copiar e colar)

```css
:root{
  --bg:#f5f5f7; --card:#ffffff; --card2:#f7f7f9; --input:#ffffff; --line:#e5e5ea;
  --text:#1d1d1f; --text2:#3a3a3c; --muted:#6e6e73;
  --red:#cc092f; --red-text:#cc092f; --red-strong:#a50726; --red-soft:#fff5f6; --on-red:#ffffff;
  --ok:#11823b; --ok-soft:#e7f6ec; --warn:#b45309; --warn-soft:#fff7e6; --info:#1d4ed8;
  --sp-1:4px; --sp-2:8px; --sp-3:12px; --sp-4:16px; --sp-6:24px;
  --r-sm:10px; --r-md:14px; --r-pill:999px;
  --shadow:0 4px 16px rgba(0,0,0,.08);
  --font:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Arial,sans-serif;
  color-scheme:light dark;
}
@media (prefers-color-scheme:dark){
  :root{
    --bg:#0e0e10; --card:#1c1c1e; --card2:#26262a; --input:#2a2a2e; --line:#2e2e32;
    --text:#f2f2f7; --text2:#d1d1d6; --muted:#9a9aa1;
    --red-text:#ff6b84; --red-soft:#2b1317;
    --ok:#4cc26b; --ok-soft:#14301e; --warn:#f5a524; --warn-soft:#33240a; --info:#60a5fa;
    --shadow:0 4px 16px rgba(0,0,0,.4);
  }
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:16px/1.5 var(--font);
  -webkit-font-smoothing:antialiased}
.card{background:var(--card);border:1px solid var(--line);border-radius:var(--r-md);padding:var(--sp-4)}
.btn{min-height:44px;padding:0 var(--sp-4);border-radius:var(--r-sm);border:1px solid var(--line);
  background:var(--card);color:var(--text);font:600 16px var(--font);cursor:pointer;
  transition:background .15s ease-out,transform .15s ease-out}
.btn:active{transform:scale(.98)}
.btn-primary{background:var(--red);border-color:var(--red);color:var(--on-red)}
.btn-primary:active{background:var(--red-strong)}
.btn:focus-visible,input:focus-visible,select:focus-visible{outline:2px solid var(--red-text);outline-offset:2px}
.pill{display:inline-flex;align-items:center;gap:4px;padding:2px 10px;border-radius:var(--r-pill);
  font:600 12px/1.6 var(--font)}
.pill-ok{background:var(--ok-soft);color:var(--ok)}
.pill-warn{background:var(--warn-soft);color:var(--warn)}
.pill-late{background:var(--red-soft);color:var(--red-text)}
.num{font-variant-numeric:tabular-nums}
@media (prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}
```

## 11. Checklist antes de entregar

- [ ] Só variáveis do item 2, nenhum hex solto
- [ ] Testado no claro **e** no escuro
- [ ] Botões e ícones com pelo menos 44×44px
- [ ] Todo campo com label visível e teclado certo
- [ ] Status com cor + texto/ícone
- [ ] Nenhum emoji como ícone de botão
- [ ] Sem rolagem horizontal em 375px
- [ ] Botão Voltar do Android se comporta direito
- [ ] Funciona sem internet (ou avisa que está offline)
- [ ] Nenhum dado de cliente exposto em página pública
