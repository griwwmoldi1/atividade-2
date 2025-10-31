# 🎨 Documentação de Design e Layout (Atividades 2 & 4)

Este arquivo README detalha a implementação do Design System e do Layout Responsivo, que correspondem à **Atividade 2**, e serve como a **Documentação Final (Atividade 4)** para o projeto da Plataforma Conecta ONG.

O projeto é construído sobre a Estrutura HTML da Atividade 1.

---

## 🎨 Design System e Estilização (`styles.css`)

Todo o visual do projeto foi construído sobre uma base de design padronizada, garantindo coesão e facilidade de manutenção:

* **Variáveis CSS (`:root`):** Todas as cores primárias, secundárias, fundos, tipografia e espaçamentos foram definidas como variáveis globais. Isso permite modificações rápidas em todo o site.
* **Tipografia:** Escolha de fontes legíveis e hierarquia visual clara para títulos e textos, utilizando tamanhos e pesos padronizados.
* **Elementos Reutilizáveis:** Criação de classes para botões, cards e seções para assegurar que o estilo seja aplicado de forma consistente em todas as páginas (Index, Projetos e Cadastro).

## 🖥️ Layout Responsivo (Atividade 2)

O layout foi desenvolvido com a metodologia **Mobile First** (primeiro para celular), garantindo que o site seja totalmente acessível em qualquer dispositivo:

1.  **Grid e Flexbox:** Utilização de `display: flex` para organização de elementos em linha (como o menu de navegação e os cards de projetos) e de `CSS Grid` para o layout principal de algumas seções.
2.  **Media Queries:** Uso de *Media Queries* para adaptar o layout em pontos de interrupção chave (breakpoints), garantindo que as imagens e o conteúdo se reajustem perfeitamente para tablets e desktops.

---

## 🛠️ Tecnologias de Estilização

* **HTML5:** Estrutura base.
* **CSS3:** Variáveis CSS, Flexbox, CSS Grid, Media Queries.

---

## 📝 Próximas Etapas

A próxima etapa será a implementação da interatividade (Validação de Formulário e Menu Mobile) através do arquivo `script.js` (Atividade 3).
