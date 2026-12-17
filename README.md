# 🎲 Sorteador de números

Um site de sorteio de números que estou construindo com ajuda de IA (Claude Code). O site é simples. O que quero praticar aqui é **usar a IA sabendo o que ela está fazendo**: eu conduzo o projeto, e ela trabalha dentro das regras que eu defino.

> 🚧 **Status:** a configuração da IA está pronta. O site ainda não começou a ser construído.

## O que o site vai fazer

Sortear números dentro de um intervalo escolhido pelo usuário, com a opção de não repetir números e o resultado exibido com animação.

## Como a IA está configurada

Antes de escrever código, criei os arquivos que dizem à IA o que é o projeto e como ela deve trabalhar:

```
├── CLAUDE.md          ← o que é o projeto, como a IA trabalha e onde estão as referências
├── TASKS.md           ← as tarefas, feitas uma por vez
└── .claude/rules/
    ├── css.md         ← como organizar e escrever o CSS
    └── html.md        ← estrutura e semântica do HTML
```

Algumas decisões:
- A IA só altera arquivos quando eu peço.
- Ela não inventa cores, botões ou ícones: segue as imagens do design e pergunta quando falta algo.
- Cada assunto tem seu próprio arquivo de regras, para que nada fique repetido ou contraditório.

## O que aprendi até agora

- **As regras são lidas no início da conversa.** No primeiro teste, a IA seguiu uma versão antiga das minhas regras porque a conversa tinha começado antes de eu salvar as mudanças.
- **A IA copia os exemplos.** Se a regra diz "nomes em inglês" e o exemplo está em português, ela segue o exemplo.

## Próximos passos

- [ ] Construir o site seguindo o `TASKS.md`
- [ ] Criar agentes especializados
- [ ] Publicar o site e registrar o que precisei ajustar nas regras

---

Projeto baseado em um desafio da [Rocketseat](https://www.rocketseat.com.br). Design por Thiele Santana, disponível no [Figma Community](https://www.figma.com/community/file/1397279380752780744/sorteador-de-numeros).
