Implementação pronta com:
- Controle de versão (Git + GitFlow)
- Commits semânticos (Conventional Commits)
- Versionamento semântico (Semantic Release)
- Acessibilidade WCAG 2.1 AA (navegação por teclado, ARIA, contraste ≥ 4.5:1, leitores de tela, tema alto contraste e modo escuro)
- Otimização para produção (minificação de CSS/JS/HTML, compressão de imagens)
- Pipeline CI (GitHub Actions) com build, testes de acessibilidade e release automático

## Como usar (local)
1. Instalar dependências:
```bash
npm install
```
2. Desenvolvimento:
```bash
npm run dev
```
3. Build para produção:
```bash
npm run build
```
4. Testes de acessibilidade:
```bash
npm run audit:axe
npm run audit:pa11y
```

## Notas importantes
- Antes de rodar `npm run release` configure `GITHUB_TOKEN` (ou use o token padrão do Actions).
- Ajuste `repositoryUrl` em `release.config.js`.
- O projeto gerado é em HTML/CSS/JS puro (sem frameworks).
- # 🎨 Design System ONG

## 📘 Descrição do Projeto
Este projeto é um **Design System acessível e otimizado**, desenvolvido para demonstrar boas práticas de **HTML, CSS e JavaScript**.  
O foco está na **acessibilidade (WCAG 2.1 AA)**, **versionamento semântico**, **controle de versões com GitFlow**, e **otimização para produção**, garantindo qualidade, performance e inclusão digital.

---

## 🚀 Tecnologias Utilizadas
- **HTML5** — Estrutura semântica e acessível  
- **CSS3** — Estilização responsiva e design consistente  
- **JavaScript (ES6+)** — Interatividade e modo escuro  
- **Git e GitHub** — Versionamento e colaboração  
- **Vite** — Build otimizado para produção  
- **Pa11y / axe-core** — Testes automáticos de acessibilidade  
- **Imagemin** — Compressão e otimização de imagens  

---

## ♿ Acessibilidade (WCAG 2.1 Nível AA)
- Navegação completa por **teclado (Tab, Enter, Esc)**  
- **Contraste mínimo 4.5:1** garantido entre texto e fundo  
- **Modo de alto contraste e modo escuro**  
- Suporte total para **leitores de tela (NVDA, JAWS)**  
- Uso de **tags semânticas** (`header`, `main`, `footer`, `nav`, etc.)  
- Testes automatizados com **Pa11y** e **axe-core**

---

## ⚙️ Otimização para Produção
- **Minificação** de arquivos CSS, JS e HTML  
- **Compressão automática de imagens**  
- **Build otimizado** via `Vite`  
- Scripts para auditoria de acessibilidade e performance

---
## 🔀 Controle de Versão (GitFlow)
- **Branches principais:**  
  - `main` → versão estável e liberada  
  - `develop` → ambiente de desenvolvimento  
- **Branches auxiliares:**  
  - `feature/` → novas funcionalidades  
  - `hotfix/` → correções urgentes  
  - `release/` → preparação de novas versões  

- Histórico de commits **semântico e organizado**  
- **Versionamento semântico (Semantic Release)** automatizado

---

## 🧩 Estrutura de Pastas
```
design-system-ong/
│
├── src/
│   ├── index.html
│   ├── css/
│   │   └── styles.css
│   └── js/
│       └── main.js
│
├── scripts/
│   ├── axe-audit.js
│   └── optimize-images.js
│
├── .github/workflows/ci.yml
├── package.json
├── vite.config.js
├── release.config.js
├── CHANGELOG.md
└── README.md
```

---

## 🧰 Como Executar Localmente
1. **Clone o repositório:**
   ```bash
   git clone https://github.com/SEU_USUARIO/design-system-ong.git
   ```
2. **Entre na pasta:**
   ```bash
   cd design-system-ong
   ```
3. **Instale as dependências:**
   ```bash
   npm install
   ```
4. **Rode o projeto em modo desenvolvimento:**
   ```bash
   npm run dev
   ```
5. **Gere a versão final para produção:**
   ```bash
   npm run build
   ```

---
## 👩‍💻 Autora
**Eduarda Xavier Barbosa**  
Estudante de Análise e Desenvolvimento de Sistemas.  
Projeto desenvolvido como atividade prática de Design System e Acessibilidade.
