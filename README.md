# O Impostor

Jogo de papéis secretos para brincar em grupo com um celular só. Cada criança, na sua vez,
aperta o botão, vê em segredo o seu papel e passa o celular para a próxima.

## Jogar

- **Online:** https://geraugu.github.io/o-impostor/
- **No celular:** abra o link e use "Adicionar à tela de início". Depois da primeira vez, o jogo abre mesmo sem internet.
- **No computador:** é um único `index.html`, sem instalação nem build. Abra direto no navegador ou rode `python3 -m http.server 5173` e acesse http://localhost:5173.

## Como funciona

1. Escolha quantas crianças vão jogar (de 3 a 15). O número de impostores é automático: 1 até 6 jogadores, 2 até 9, 3 a partir de 10.
2. Se quiser, ligue os papéis extras:
   - 🔍 **Detetive:** sabe quem é o impostor, mas precisa guiar o grupo sem se revelar.
   - 😇 **Anjo da Guarda:** pode salvar um jogador da eliminação uma única vez.
3. Cada criança aperta o botão, vê o papel e toca em "Próximo".
4. Quando todos viram, o jogo começa: os 👨‍🚀 **tripulantes** tentam descobrir o 😈 **impostor**.

## Estrutura

```
index.html            o jogo inteiro (HTML, CSS e JS)
manifest.webmanifest  dados para instalar como app
sw.js                 guarda o jogo no aparelho para funcionar offline
icons/                ícones do app
fonts/                fontes do jogo (ficam junto, sem depender da internet)
```

Ao publicar uma versão nova, mude o valor de `CACHE` em `sw.js` para os aparelhos baixarem a atualização.
