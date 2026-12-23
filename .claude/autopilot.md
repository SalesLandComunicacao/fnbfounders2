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
- O repositório no GitHub não tem integração com a Vercel: o merge não publica sozinho e PR não gera preview.
- O checkout local tem `.vercel/` (projeto ligado pela CLI); deploy é manual com `vercel`, só com ok do Ives.
- O Ives revisa o diff antes do merge.

## Ganchos pós-merge
- Nenhum automático. Se o Ives pedir deploy, conferir a URL publicada.

## Convenções do projeto
- Next.js 16 (App Router) + Tailwind 4. Ler `node_modules/next/dist/docs/` antes de escrever código (ver AGENTS.md).
