# 🧩 Estrutura de Arquivos e Componentes

## 📁 Estrutura de Diretórios do Projeto

```text
kit-instrutor-funcional/
├── index.html                  # Página de Vendas Principal (HTML5)
├── css/
│   └── style.css              # Design System e Estilos da Landing Page
├── js/
│   └── main.js                # Scripts de Interatividade (FAQ, Scroll)
├── images/
│   ├── hero_mockup.jpg        # Imagem principal da dobra hero
│   ├── card_samples.jpg       # Prévias dos treinos
│   ├── bonuses.jpg            # Mockup dos 4 bônus
│   ├── avatar_lucas.jpg       # Foto de perfil realista de Lucas
│   ├── avatar_mariana.jpg     # Foto de perfil realista de Mariana
│   ├── avatar_felipe.jpg      # Foto de perfil realista de Felipe
│   ├── avatar_beatriz.jpg     # Foto de perfil realista de Beatriz
│   └── google_logo.svg        # Ícone vetorizado do Google Reviews
└── planejamento/              # Documentação completa e planejamento
    ├── README.md
    ├── VISAO_GERAL_PROJETO.md
    ├── COPY_E_OFERTA.md
    ├── DESIGN_SYSTEM_E_ASSETS.md
    ├── ESTRUTURA_E_COMPONENTES.md
    └── GUIA_DE_MANUTENCAO.md
```

---

## 🏗️ Mapeamento de Componentes HTML (`index.html`)

1. `.top-bar`: Faixa vermelha fixa no topo com aviso de promoção.
2. `.hero`: Dobra principal com badge de categoria, título h1, subtítulo, mockup 3D, badge flutuante de `+150 TREINOS` e botão de compra primário.
3. `.samples-section`: Seção demonstrativa com imagem de alta resolução e 3 cards dinâmicos de fichas de treino A, B e C.
4. `.bonus-section`: Apresentação dos 4 bônus exclusivos em formato de grid responsivo com preço riscado e etiqueta `Grátis`.
5. `.testimonials-section`: Carrossel responsivo em tema escuro (`#0b0f19`) exibindo os depoimentos dos alunos com fotos de perfil realistas, selo do Google Reviews e 5 estrelas amarelas.
6. `.how-it-works`: Passo a passo em 3 etapas de fácil entendimento (Compra -> Recebimento por e-mail -> Aplicação na academia).
7. `.pricing-section` (`#planos`): Tabela comparativa dos planos **Básico** (R$ 12,90) e **Completo** (R$ 31,90 em destaque escura com selo `MAIS ESCOLHIDO`).
8. `.guarantee-section`: Card de **Risco Zero** com selo numérico de 14 dias de garantia incondicional e política de reembolso sem burocracia.
9. `.faq-section`: Lista sanfona (accordion) interativa com as 6 perguntas frequentes.
10. `.footer-section`: Rodapé com selos de segurança (`Pagamento 100% Seguro`, `Site Verificado`, `Dados Protegidos`) e copyright.

---

## ⚡ Comportamento dos Scripts (`js/main.js`)
* **Accordion do FAQ**: Adiciona o evento de clique nos botões `.faq-question`. Ao clicar em uma pergunta, abre a resposta correspondente e fecha suavemente as demais.
* **Scroll Suave**: Captura cliques em links com `href="#planos"` ou âncoras e executa `scrollIntoView({ behavior: 'smooth' })`.
