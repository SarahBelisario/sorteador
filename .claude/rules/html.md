# HTML

## Estrutura da página

- O site tem uma única página: `index.html`. Não crie outros arquivos HTML.
- O formulário e o resultado do sorteio são estados que trocam no mesmo lugar da página, e não páginas separadas.
- Estrutura: `<header>` com a logo, e `<main>` com duas `<section>`: a apresentação (à esquerda) e a área do sorteio (à direita).

## Títulos

- Um único `<h1>`: "Sorteador de números".
- "Quero sortear:", "Resultado do sorteio" e as perguntas da apresentação são `<h2>`.
- "Online - gratuito" é um texto de destaque, e não um título: use `<p>`.

## Formulário

- Use `<form>` com `<input type="number">` para quantidade, mínimo e máximo.
- Todo campo tem um `<label>` ligado a ele: `<label for="minimo">` com `<input id="minimo">`.
- "Não repetir número" é um `<input type="checkbox">` com label. A aparência de interruptor é feita no CSS.
- Botões usam `<button>`: "Sortear" é `type="submit"`, e "Sortear novamente" é `type="button"`.
- Os rótulos dos campos são "Números", "De" e "Até". Nas imagens de referência o terceiro aparece como "De" por erro no design: use "Até".

## Acessibilidade
- A área do resultado tem `aria-live="polite"`, para leitores de tela anunciarem os números sorteados.
- A logo tem `alt="Numbers"`. Ícones e imagens decorativas têm `alt=""`.