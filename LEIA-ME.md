# Aulão Intensivo PMAL — CPPEM Concursos

## ✅ Configuração desta versão

### Datas e nomenclatura
- Nome do evento: **Aulão Intensivo PMAL** (conteúdo puro)
- Datas: **10 e 11 de junho às 19h45** (ao vivo, 2 noites)
- **Prova PMAL: 19/07** — copy com foco em urgência e reta final
- Countdown JS aponta para `2026-06-10T19:45:00-03:00`

### Identidade visual
- 🔄 Brasão da **PMAL** (fundo transparente) em: nav, selo do hero, seção "Para Quem É" e footel → `assets/img/pmal.png`
- 🔄 Banner do hero trocado para a **foto dos 3 policiais em operação** → `assets/img/policiais-pmal.jpg` (opacidade realçada para destaque, com vinheta reforçada para manter o texto legível)
- ✅ Logo CPPEM, sirene azul/vermelha e paleta preservadas

### Oferta
- **Ingresso de R$9,90**: valor simbólico que separa quem quer estudar de verdade e libera o acesso à aula ao vivo
- **Bônus gratuito ao vivo**: entregue somente para quem estiver presente na aula nos dias 10 e 11/06 (não é reenviado depois)
- Suporte/WhatsApp: `5581996246763` (mesmo número no footer e no botão flutuante)

---

## 🖼️ IMAGEM OG (compartilhamento social)
Crie uma imagem 1200x630px e salve em `assets/img/og-cover.jpg` — o HTML já aponta para ela. Sugestão de texto: "Aulão Intensivo PMAL — 10 e 11 de Junho · Prova 19/07".

## 📸 DEPOIMENTOS
Para usar fotos reais: salve em `assets/img/depoimentos/aluno-1.jpg` etc., adicione a classe `tem-foto` no `.depo-avatar` e descomente o `<img>` correspondente no `index.html`.

---

## 🚀 DEPLOY (GitHub + Vercel)
Site estático, sem build. Suba o conteúdo desta pasta direto.
- No Vercel: importe o repositório, Framework Preset = **Other**, sem build command, output = raiz.
- Estrutura:
  - `index.html`
  - `assets/css/style.css`
  - `assets/js/main.js`
  - `assets/img/` → `pmal.png`, `everton-mota.jpg`, `policiais-pmal.jpg`

Observação: no Vercel o `.htaccess` é ignorado (é específico do Apache). Não precisa removê-lo, mas não terá efeito.
