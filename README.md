<p align="center">
  <img src="img/apple-touch-icon.png" width="110" alt="Logo Empório Saúde Verde">
</p>

<h1 align="center">🌿 Empório Saúde Verde: site com catálogo e pedido pelo WhatsApp</h1>

<p align="center">
  Protótipo de site para um empório de produtos naturais em Manaus/AM: catálogo com filtros, carrinho que monta o pedido e envia pronto pelo WhatsApp, indicador de "aberto agora" e versão para celular.
</p>

<p align="center">
  <img alt="HTML" src="https://img.shields.io/badge/HTML-CSS-JavaScript-orange">
  <img alt="Sem framework" src="https://img.shields.io/badge/sem%20framework-vanilla%20JS-success">
  <img alt="Supabase" src="https://img.shields.io/badge/banco-Supabase%20(opcional)-3ECF8E">
  <img alt="Responsivo" src="https://img.shields.io/badge/celular-responsivo-blue">
</p>

<p align="center">
  <img src="docs/desktop.png" width="720" alt="Página inicial no computador">
</p>

---

## 🔗 Demonstração

**Ver o site ao vivo:** `https://SEU-USUARIO.github.io/emporio-saude-verde/` <!-- troque depois de ativar o GitHub Pages -->

## ✨ Funcionalidades

| Recurso | Como funciona |
|---|---|
| 🛒 **Carrinho → WhatsApp** | O cliente adiciona produtos, informa peso ou quantidade nos itens a granel, escolhe retirar ou receber por app (Uber/99) e envia o pedido **já formatado** para o WhatsApp da loja |
| 🗂️ **Catálogo com filtros** | 7 categorias (Hortifrúti, Grãos e granel, Chás e ervas, Naturais e suplementos, Fitness e zero açúcar, Sabores da Amazônia, Bebidas), com fotos reais dos produtos e preço opcional |
| 🟢 **"Aberto agora"** | Calcula se a loja está aberta pelo horário de Manaus (`Intl.DateTimeFormat` com `America/Manaus`) |
| 💾 **Pedido salvo** | O carrinho e o nome do cliente ficam no `localStorage`, então ele não perde o pedido ao fechar a página |
| 🗄️ **Painel de produtos (opcional)** | Com o Supabase ligado (`config.js`), os produtos vêm do banco via REST, com tempo limite de 8 s. Se o banco falhar, o site usa a **lista reserva** embutida |
| 🗺️ **Como chegar** | Botões para Waze, Google Maps, WhatsApp, ligação e Instagram |
| 🌙 **Tema claro/escuro** | Segue o tema do aparelho (`prefers-color-scheme`) |
| ♿ **Acessibilidade** | Foco visível, `aria-label`, `aria-live` no contador, carrinho como `dialog` e fechamento com Esc |

<p align="center">
  <img src="docs/catalogo.png" width="640" alt="Catálogo com filtros">
  &nbsp;
  <img src="docs/celular.png" width="200" alt="Versão celular">
</p>

## 🧱 Decisões técnicas

- **HTML, CSS e JavaScript puros, em um único arquivo:** carrega rápido em celular simples e hospeda grátis em qualquer lugar (GitHub Pages, Netlify, Vercel).
- **Pedido pelo WhatsApp em vez de pagamento online:** lança mais rápido, sem taxa de gateway, e a loja confirma disponibilidade e valor no atendimento. É o formato que pequenos comércios de bairro já usam.
- **Dados da loja num só lugar:** o objeto `LOJA` reúne nome, WhatsApp, endereço e links, e `HORARIOS` guarda o horário por dia. Para trocar, edita-se um ponto só.
- **Banco opcional com fallback:** o site nunca fica sem produtos, mesmo com o Supabase fora do ar.
- **Imagens em WebP** com `loading="lazy"`.
- **Sem dependências:** nenhum framework nem build.

## 📁 Estrutura

```
index.html     # site completo (estrutura, estilo e lógica)
config.js      # configuração opcional do Supabase (vazio = usa a lista embutida)
img/           # logo, ícones e fotos dos produtos (WebP)
docs/          # prints usados neste README
```

## 🚀 Rodar localmente

Abra o `index.html` no navegador. Ou, para simular um servidor:
```bash
python3 -m http.server 8000
# acesse http://localhost:8000
```

## 👤 Autor

**Júnior**, estudante de Engenharia da Computação (Manaus/AM). Protótipo desenvolvido para apresentação a cliente.

---

<sub>© 2026 Júnior. Marca, logo e fotos pertencem ao Empório Saúde Verde. Código publicado para fins de portfólio.</sub>
