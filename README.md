# Essentials
Nada de mais, apenas um site criado para compartilhar alguns projetos e etc.

## Atualizar um item

Os detalhes de cada item ficam em `data/items/<item>.json`. Para deixar um item visível, mas indicar que não está disponível, use `"available": false`. Omitir esse campo (ou usar `true`) mantém o item disponível. O catálogo mostra o estado no card e esconde os links de download enquanto ele estiver indisponível.

O arquivo `data/items/index.js` é o índice usado pelo catálogo; depois de alterar itens, execute `python build.py` na pasta do builder para regenerá-lo e atualizar sua versão de cache. Não edite o índice à mão.