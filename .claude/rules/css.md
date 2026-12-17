# CSS

## Estrutura de pastas

```
css/
├── main.css        ← único arquivo ligado no index.html
├── base/           ← estilos gerais: reset.css e variables.css
├── components/     ← um arquivo por parte do site (ex.: button.css, form.css)
└── pages/          ← layout de cada página (ex.: home.css)
```

## Como os arquivos se conectam

- O `index.html` liga somente o `css/main.css`.
- O `main.css` contém apenas `@import`, nesta ordem: base, components, pages. Não escreva estilos direto nele.

## Nomes

- Pastas e arquivos em inglês, minúsculos, com hífen entre as palavras. Um arquivo por componente, com o nome do componente: `header.css`, `result-area.css`.
- Classes em português, com hífen, descrevendo o que o elemento é, e não sua aparência: `.botao-sortear`, e não `.botao-roxo`.

## Componentes novos

- Se a tarefa precisar de um componente que ainda não tem arquivo, me pergunte antes de criar.

## Escrita do código

- Toda cor, fonte e espaçamento deve usar uma variável de `base/variables.css`. Nunca escreva valores de cor direto no código.
- Estilize usando classes. Não use IDs nem seletores longos para estilizar, e não use `!important`.
- Estilos repetidos em mais de um elemento vão para uma classe base. Exemplo: `.botao` com o estilo comum, e cada botão acrescenta só o que muda.
- Media queries ficam no final de cada arquivo.