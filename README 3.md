# Projeto — Especificações Técnicas Obrigatórias

## Resumo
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
