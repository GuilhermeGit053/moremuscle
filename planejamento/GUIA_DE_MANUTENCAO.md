# 🛠️ Guia de Manutenção e Alterações Futuras

Este guia explica como realizar alterações frequentes no código da landing page sem quebrar o layout ou a responsividade.

---

## 1. Alterar Links de Checkout dos Botões
Para vincular a página aos seus links de pagamento (Hotmart, Kiwify, Eduzz, Pepper, Braip, etc.):

1. Abra o arquivo `index.html`.
2. Busque pelos botões dos planos na seção `#planos`:
   * **Plano Básico**: Procure pela tag `<a href="#" class="cta-button pricing-btn" style="background: #334155;">` e substitua o `#` pelo link direto do checkout do Plano Básico.
   * **Plano Completo**: Procure pela tag `<a href="#" class="cta-button pricing-btn">` do card `.popular` e substitua o `#` pelo link direto do checkout do Plano Completo.
3. Altere também os demais botões CTA principais (`⚡ QUERO COMEÇAR AGORA`) alterando a âncora `href="#planos"` caso deseje direcionar direto para o checkout ou manter rolando até os planos.

---

## 2. Como Alterar Preços dos Planos
Para alterar os valores cobrados:

1. Abra `index.html`.
2. Vá até a seção `<section class="section pricing-section" id="planos">`.
3. Altere o texto nas classes:
   * `<div class="price-old">De R$ 47,00</div>` (Preço original riscado)
   * `<div class="price-main"><span>por apenas R$</span> 12,90</div>` (Preço promocional)

---

## 3. Adicionar ou Editar Perguntas Frequentes (FAQ)
Para adicionar uma nova pergunta ao FAQ:

1. Abra `index.html`.
2. Copie um bloco `.faq-item` existente dentro de `.faq-container`:
```html
<div class="faq-item">
  <button class="faq-question">
    <span>Sua pergunta aqui?</span>
    <span class="faq-icon">+</span>
  </button>
  <div class="faq-answer">
    <p>Sua resposta detalhada aqui.</p>
  </div>
</div>
```
3. O script em `js/main.js` aplicará automaticamente o efeito de sanfona para a nova pergunta sem necessidade de alterar o JavaScript.

---

## 4. Substituir Imagens e Avatares
* Para trocar o mockup principal: substitua o arquivo `images/hero_mockup.jpg` mantendo o mesmo nome ou atualize a tag `<img src="images/seu_novo_mockup.jpg">` no `index.html`.
* Para trocar a foto de perfil de um aluno nos depoimentos: substitua o arquivo correspondente em `images/avatar_lucas.jpg` (ou crie um novo arquivo de imagem JPG/PNG) e atualize o `src` no `index.html`.

---

## 5. Como Testar Localmente ou Fazer Deploy
* **Localmente**: Basta dar dois cliques no arquivo `index.html` ou abrir via extensões como Live Server no VS Code.
* **Servidor / Hosting**: Envie todos os arquivos e pastas (`index.html`, `css/`, `js/`, `images/`) para o seu servidor web (Netlify, Vercel, Hostinger, Firebase Hosting, cPanel).
