# .claude/autopilot.md · padrão deste projeto

## Projeto
- Nome: fnbfounders (site Next.js da FNB Founders; não é a plataforma, que fica em fnb-founders)
- Frente: Paralelo (FNB Founders)
- Branch base: main
- Estratégia de merge: squash

## Comandos
- Instalar: `npm ci`
- Lint: `npm run lint`
- Typecheck: `npx tsc --noEmit`
- Testes: não há
- Build: `npm run build` (no sandbox do OpenBot o Turbopack não roda; usar `npx next build --webpack`)

## Testes
- Framework: nenhum ainda; verificação é lint + tipos + build
- Banco de teste: não usa banco

## Deploy
- Projeto ligado à Vercel (pasta `.vercel/`). Confirmar se o merge na main publica sozinho antes do primeiro merge.
- O Ives revisa o diff antes do merge.

## Ganchos pós-merge
- Conferir o deploy da Vercel

## Convenções do projeto
- Next.js 16 (App Router) + Tailwind 4. Ler `node_modules/next/dist/docs/` antes de escrever código (ver AGENTS.md).
