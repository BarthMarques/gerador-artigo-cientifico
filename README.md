# Gerador de Artigo Científico

App para montar o esqueleto de artigos científicos nas normas de periódicos internacionais e atualizar referências bibliográficas de um texto-base dentro de um período informado.

100% front-end: um único arquivo (`index.html`), sem backend, sem build, sem dependências. Os dados do usuário (projetos, histórico) ficam salvos apenas no navegador, via `localStorage`.

## Como usar localmente

Basta abrir o `index.html` direto no navegador (duplo clique) — não precisa de servidor nem de instalação.

## Como publicar no GitHub

```bash
git init
git add .
git commit -m "Primeira versão do Gerador de Artigo Científico"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/NOME-DO-REPO.git
git push -u origin main
```

## Como publicar na Vercel

**Opção 1 — pelo site (mais simples):**
1. Suba esta pasta para um repositório no GitHub (passo acima).
2. Entre em [vercel.com](https://vercel.com), clique em "Add New… → Project".
3. Selecione o repositório. A Vercel detecta automaticamente que é um site estático (por causa do `index.html` na raiz) — não é preciso configurar build command nem output directory.
4. Clique em "Deploy". Em cerca de um minuto o app estará no ar com uma URL pública.

**Opção 2 — pelo terminal (Vercel CLI):**
```bash
npm i -g vercel
vercel
```
Siga as perguntas no terminal (login, nome do projeto) e confirme o deploy.

## Funcionalidades

- **Modo A — Gerar do zero**: informe tema, periódico-alvo e palavras-chave; o app monta a estrutura (IMRaD) já formatada nas normas do periódico escolhido, com marcações `[DESENVOLVER]` para o conteúdo intelectual que só o autor pode escrever.
- **Modo B — Atualizar referências**: cole um texto-base e o período desejado; o app classifica as referências existentes como dentro/fora do período e sugere atualizações, sempre com revisão e aprovação do usuário.
- Estilos de citação pré-configurados: ABNT, APA 7, Vancouver, IEEE, ISO 690, Chicago.
- Busca de referências reais via Crossref/OpenAlex quando há internet; nunca inventa referência, DOI ou dado — o que não pode confirmar aparece marcado `[VERIFICAR]`.
- Exportação em `.txt`/`.doc` e histórico de projetos salvo no navegador.

Guia de uso completo em [`COMO-USAR.md`](./COMO-USAR.md).

## Aviso importante

Este app monta estrutura e formata referências — não substitui a redação, a revisão crítica e a checagem de normas específicas de cada periódico feitas pelo autor. Toda referência ou trecho marcado `[VERIFICAR]` deve ser conferido antes da submissão.
