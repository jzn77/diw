# Guider — Home-page Responsiva

Guia digital de cidades brasileiras. Este repositório contém a home-page do projeto **Guider**, construída em HTML5 e CSS3 puros (sem frameworks), com layout responsivo para desktop e mobile.

---

## Descrição do projeto

O **Guider** é um site que apresenta destinos turísticos do Brasil — começando por Belo Horizonte, Rio de Janeiro e Ouro Preto. A home-page traz um banner principal, uma seção institucional sobre o projeto, uma vitrine de destinos em formato de cards e um rodapé com contato e redes sociais.

Esta versão (`v1.0`) é a evolução de um projeto anterior, com foco em:

- Estrutura HTML semântica (`header`, `main`, `section`, `article`, `footer`).
- Estilização modular em um único arquivo CSS comentado.
- Responsividade em CSS puro (Media Queries + Flexbox + Grid).
- Organização de pastas pronta para versionamento com Git.

---

## Tecnologias utilizadas

- **HTML5** — marcação semântica.
- **CSS3** — variáveis, Flexbox, Grid e Media Queries.
- **Git** — versionamento e controle de etapas.

> Nenhum framework CSS (Bootstrap, Tailwind, etc.) foi utilizado.

---

## Estrutura de arquivos

```
projeto/
├── home.html              # Página principal
├── css/
│   └── styles.css         # Folha de estilos comentada
├── img/
│   ├── bh.jpg
│   ├── rio.jpg
│   └── ouropreto.jpg
├── README.md              # Este arquivo
│
├── index.html             # (versão anterior do projeto)
├── detalhes.html
├── login.html
├── style.css
├── detalhes.css
└── login.css
```

---

## Explicação da responsividade

A responsividade foi construída exclusivamente em CSS puro, combinando três ferramentas:

**Flexbox** é usado no header (logo + menu de navegação alinhados horizontalmente) e no rodapé (blocos institucionais distribuídos em linha).

**CSS Grid** é usado no banner principal e na seção "Sobre" para criar layouts de duas colunas no desktop, e na vitrine de destinos com `repeat(auto-fit, minmax(280px, 1fr))` para que os cards se reorganizem sozinhos conforme a largura disponível.

**Media Queries** ajustam o layout em três pontos de quebra:

| Breakpoint        | Comportamento                                                    |
|-------------------|------------------------------------------------------------------|
| `<= 992px` tablet | Tipografia menor; bloco de destaques em uma coluna.              |
| `<= 768px` mobile | Header empilha logo e menu; banner, "Sobre" e cards em 1 coluna. |
| `<= 480px` celular| Botão CTA ocupa 100%; refinamentos de fonte e espaçamento.       |

Resultado: layout em **duas colunas no desktop** e **uma coluna no mobile**, sem nenhuma biblioteca externa.

---

## Instruções de execução

1. Clone o repositório:
   ```bash
   git clone <url-do-repositorio>
   cd projeto
   ```

2. Abra o arquivo `home.html` em qualquer navegador moderno:
   - Duplo clique no arquivo, **ou**
   - Use uma extensão como *Live Server* no VS Code para hot reload.

Não é necessário instalar nenhuma dependência.

---

## Etapas de desenvolvimento (Git)

Sequência sugerida de commits para versionar o projeto:

```bash
# 1. Estrutura inicial HTML
git add home.html img/
git commit -m "feat: cria estrutura inicial do HTML da home-page com header, main, cards e footer"

# 2. Estilização básica com CSS
git add css/styles.css
git commit -m "style: adiciona estilização base (cores, tipografia, header, cards e footer)"

# 3. Implementação da responsividade (CSS puro)
git add css/styles.css
git commit -m "feat: implementa responsividade com media queries, flexbox e grid"

# 4. Finalização e documentação
git add README.md
git commit -m "docs: adiciona README com descrição, tecnologias e instruções"
```

Criação da tag de versão:

```bash
git tag -a v1.0 -m "v1.0 - Responsividade CSS puro"
git push origin v1.0
```

---

## Prints

Espaços reservados para capturas de tela do projeto rodando.

### Desktop
<!-- Substitua pelo print real, ex.: ![Desktop](img/print-desktop.png) -->
*[adicionar print da versão desktop aqui]*

### Mobile
<!-- Substitua pelo print real, ex.: ![Mobile](img/print-mobile.png) -->
*[adicionar print da versão mobile aqui]*

---

## Autor

João — Projeto acadêmico Web (2026).
