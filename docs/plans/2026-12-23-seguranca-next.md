# Plano · fechar a vulnerabilidade crítica do Next.js

## Objetivo
Fechar a vulnerabilidade crítica do `next` 16.2.2 (execução remota de código via otimização
de imagem) e as altas que vêm junto (`sharp` 0.34.5 e `postcss` 8.5.8).
Fora de escopo: outras indiretas da auditoria e qualquer mudança de código ou página.

## Abordagem
Subir `next` e `eslint-config-next` para 16.5.3 (mesma versão principal, versão fixa como
já estava no `package.json`). `sharp` e `postcss` corrigidos vêm como dependências do Next.
Descartado: `npm audit fix` geral (escopo maior que o pedido).

## Arquivos
- `package.json`
- `package-lock.json`: além de `next`, `sharp` (0.34.5 → 0.35.6) e `postcss` (8.5.8 → 8.5.23),
  sobem os binários `@img/*` do sharp e o grupo `@babel/*` 7.29.x do `eslint-config-next`.
  Sai a cópia interna do `postcss` 8.4.31 que o Next antigo trazia. Entra
  `@next/safe-image-optimization` (dependência nova do Next) e o `zod` indireto sobe de 4.3.6 para 4.6.7.
  Todas as versões novas foram publicadas há mais de 24 h.

## Verificação (substitui TDD, não há código novo)
1. Antes: `npm audit --json` mostra `next` crítico, `sharp` e `postcss` altos. (falhou, como esperado)
2. Depois: os três somem do audit.
3. `npm run lint`, `npx tsc --noEmit`, `npx next build --webpack`.
   O build padrão (Turbopack) não roda no sandbox do agente, que bloqueia abrir porta local;
   o webpack compila as mesmas páginas.

## Riscos
- Diferenças de comportamento entre 16.2 e 16.5. O repositório não gera preview na Vercel:
  testar localmente (`next build` + `next start`) ou num deploy manual com ok do Ives.
- `sharp` sobe de minor numa linha 0.x (0.34 → 0.35). Conferir as imagens nesse teste.
- O projeto não tem testes automatizados; a verificação é build + lint + tipos.

## Pronto quando
Audit sem os três alvos, lint, tipos e build verdes.
