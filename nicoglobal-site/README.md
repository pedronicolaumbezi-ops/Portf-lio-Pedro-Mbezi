# NicoGlobal — Site institucional e portfólio

Site responsivo em HTML, CSS e JavaScript, sem dependências de instalação.

## Como abrir
1. Extrai a pasta `nicoglobal-site`.
2. Abre `index.html` no Chrome, Edge ou Firefox.
3. Para publicar, envia a pasta completa para um alojamento estático (por exemplo, GitHub Pages ou Netlify).

## Estrutura
- `index.html` — página principal.
- `project.html` — página de cada pasta/projecto.
- `assets/css/style.css` — estilos, cores e responsividade.
- `assets/js/main.js` — menu, animações e barra de progresso.
- `assets/js/project.js` — conteúdo e imagens das galerias.
- `assets/images/projects/` — pastas para as imagens reais dos trabalhos.

## Adicionar os teus trabalhos
1. Copia as imagens para a pasta do cliente correspondente dentro de `assets/images/projects/`.
2. Abre `assets/js/project.js`.
3. No projecto pretendido, preenche o array `files` com os nomes exactos dos ficheiros. Exemplo:

```js
files: ['arte-01.jpg', 'arte-02.jpg', 'mockup-01.png']
```

4. Guarda e actualiza a página do projecto.

## Fotografia e logótipo
A fotografia pessoal não foi inventada nem retirada do PDF. Se quiseres apresentar o fundador, envia a fotografia escolhida e podemos adicionar uma secção com retrato. O símbolo NG actual é tipográfico e provisório; substitui-o pelo logótipo oficial quando estiver disponível.

## Contactos
O e-mail usado é o que aparece no portfólio enviado: `pedronicolaumbezi@gmail.com`. Os links sociais devem ser confirmados e actualizados antes da publicação. O link de Instagram está configurado como `instagram.com/nicoglobal/`.

## Nota
As capas coloridas na secção de projectos são composições gráficas de demonstração, não fotografias dos trabalhos reais. Substitui-as pelas artes originais antes de divulgar o site como portfólio final.
