# Pedro Viegas – Portfólio

Site portfólio bilíngue (português e inglês) de Pedro Viegas, engenheiro de software sênior full stack.

Feito com HTML, CSS e JavaScript puros, sem build e sem dependências.

## Estrutura

```
index.html          página do site
styles.css          estilos (cores e fontes da marca)
app.js              textos PT/EN, projetos, pastas e animação dos pontos do hero
favicon.svg         monograma PV
assets/
  titles/           títulos pixelados (Instrument Serif itálica) em SVG
  projects/         imagens dos projetos
  dots-data.js      dados da foto usada nos pontos interativos do hero
  pedro-viegas-cv-fullstack.pdf
```

## Rodar localmente

Abra o `index.html` no navegador, ou rode um servidor simples na pasta:

```
python3 -m http.server 8000
```

e acesse http://localhost:8000.

## Publicar no GitHub Pages

1. Suba estes arquivos para a raiz de um repositório no GitHub.
2. No repositório, vá em **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
4. Salve. Em cerca de um minuto o site fica disponível em `https://<seu-usuario>.github.io/<nome-do-repositorio>/`.

## Editar conteúdo

- **Textos:** objeto `T` no começo do `app.js` (português em `pt`, inglês em `en`).
- **Projetos:** objetos `PROJECT_META` (links, imagem e tags) e `PROJECTS` (textos) no `app.js`. Para mudar em quais pastas cada projeto aparece, edite `LISTS`.
- **Skills e contatos:** listas `SKILLS` e `CONTACTS` no `app.js`.
