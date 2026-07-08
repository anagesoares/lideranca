# Projeto Liderança

Quiz interativo "Qual é o seu Estilo de Liderança?" (4 perfis: Diretivo, Visionário, Servidor, Coach). Feito pra Imersão Claude Project / UNIAGIL.

## O que é
- **Artefato do Claude.ai** convertido pra site standalone.
- `index.html` único e autocontido: React + Babel via CDN, **estilos inline** (não depende de Tailwind), **ícones SVG inline** (não depende do CDN lucide, que quebrava).

## Stack
- HTML estático puro (sem build, sem Next.js).
- Deploy: Vercel (projeto `uniagiloficial/lideranca`).

## URLs
- **Produção (pública):** https://lideranca-uniagiloficial.vercel.app
- **GitHub:** https://github.com/anagesoares/lideranca
- ⚠️ `lideranca.vercel.app` (sem `-uniagiloficial`) é de OUTRA conta ("Simulador de Liderança Executiva"), NÃO é este projeto.

## Deploy
```bash
git push          # versiona
vercel --prod     # publica
```

## Armadilhas já resolvidas (não repetir)
1. **Framework preset errado:** a Vercel detectou Next.js no 1º deploy e passou a rodar `next build` num site estático → todos os deploys davam `Error`. Corrigido com `vercel.json` → `{"framework": null, "buildCommand": null, "outputDirectory": "."}`.
2. **Auth wall:** o projeto tinha `ssoProtection` ligado → tudo caía em "Login – Vercel". Desativado via API (`PATCH /v9/projects/:id` com `{"ssoProtection": null}`).
3. **Ícones lucide via CDN não carregavam** → React inteiro quebrava (tela azul vazia). Trocado por SVG inline.
4. **Tailwind via CDN não renderizava** → fundo branco. Trocado por estilos inline + `font-family` sans-serif no `body`.
