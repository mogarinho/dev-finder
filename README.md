# DevFinder — Explorador de Perfis e Repositórios GitHub

Aplicação web responsiva (**Mobile First**) para buscar desenvolvedores no GitHub, visualizar métricas do perfil, filtrar/ordenar repositórios recentes e salvar perfis favoritos localmente.

## Tecnologias e Boas Práticas Aplicadas

- **HTML5 Semântico & Acessibilidade (WCAG)**: uso de `header`, `main`, `section`, `article`, `footer`, `aria-live="polite"`, `aria-pressed`, labels acessíveis e foco visível via teclado.
- **CSS3 / Tailwind CSS (Mobile First)**: layout construído primeiro para telas pequenas e adaptado progressivamente (`sm:`, `md:`) com **Flexbox** e **CSS Grid**.
- **JavaScript (ES6+) & TypeScript**: `async/await`, `Promise.all`, `AbortController`, tipagem estrita de respostas da API REST e props dos componentes.
- **React + Context API**: gerenciamento global de tema (claro/escuro) e perfis favoritos persistidos em `localStorage`, além de custom hook (`useGitHubProfile`) para isolamento da regra de busca.
- **Consumo de API REST**: integração com a API pública do GitHub (`api.github.com`) com estados de *loading* (skeleton), erro (404 / rate limit) e lista vazia.
- **Testes Unitários**: suíte com **Vitest** e **React Testing Library**.

## Como executar localmente

```bash
npm install
npm run dev
```

## Scripts disponíveis

- `npm run dev` — inicia o servidor de desenvolvimento Vite
- `npm run build` — valida tipos TypeScript (`tsc -b`) e gera o bundle de produção
- `npm run test` — executa os testes unitários com Vitest
- `npm run lint` — executa verificação estática com Oxlint
