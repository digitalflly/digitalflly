# Digitalflly · Conexões e Conteúdo

Página de links (Linktree-style) da Digitalflly. É um **site estático puro** — HTML + CSS,
sem build e **sem JavaScript externo**. A página carrega instantânea, sem depender de
nenhum CDN de runtime (React/Babel/unpkg).

## Estrutura

```
index.html      → a página inteira (HTML + CSS embutido)
vercel.json     → configuração de deploy estático
```

## Rodar localmente

Não há build. Sirva os arquivos por HTTP (ou abra o `index.html` direto no navegador):

```bash
npx serve .
# ou
python3 -m http.server 3000
```

Depois acesse http://localhost:3000

## Editar conteúdo

Tudo está em `index.html`:

- **Links dos botões:** atributo `href` de cada `<a class="link-card">`. O botão Contratar leva pra aplicação da Estratégia de conteúdo no FlowDesk.
- **Textos do topo e dos botões:** são texto em código. Pra mudar um botão, edite o `<p class="texto">` dentro do `<a class="link-card">`. A parte em destaque (cor taupe, negrito) fica dentro de `<strong>`. No topo, a cor taupe fica em `<span class="destaque">`.
- **Novo botão:** copie um `<a class="link-card">` inteiro, troque o `href` e o texto.
- **Instagram / e-mail:** `href` dos `<a class="social-btn">`.
- **Cores da Digital Flly:** variáveis no `<style>`: `--cafe` `#27150D` (fundo), `--papel` `#EDE9E7` (texto) e `--taupe` `#866E56` (destaque).
- **Fontes:** Poppins (identidade da marca) e Caveat no subtítulo manuscrito.

## Deploy no Vercel (configuração recomendada)

Em **Project → Settings → Build and Deployment**:

| Configuração      | Valor                   |
| ----------------- | ----------------------- |
| Framework Preset  | **Other** (Nenhum)      |
| Build Command     | *(vazio / desligado)*   |
| Output Directory  | *(vazio — usa a raiz)*  |
| Install Command   | *(vazio / desligado)*   |
| Root Directory    | `./`                    |

O `vercel.json` já fixa `framework: null` e desliga o build, além de aplicar cache
longo nas imagens (`/assets/*`). Como **não há `package.json`**, o Vercel publica
os arquivos estáticos diretamente, sem etapa de build.
