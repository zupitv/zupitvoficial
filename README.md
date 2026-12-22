# ZUPI TV

Catálogo visual responsivo de entretenimento. O projeto funciona como um guia: não hospeda nem transmite vídeos.

## Conteúdo
- 200 conteúdos diferentes na página inicial: 60 em Em Alta, 60 em Séries, 70 em Canais ao Vivo e 10 em Top 10.
- As quatro fileiras da página inicial não repetem títulos entre si.
- Os cartões de canais são uma seleção/guia visual; a página não incorpora nem garante a transmissão ao vivo desses canais.
- 20 categorias organizadas no menu e nos filtros.
- Capas carregadas do TMDB quando há arte cadastrada.
- Capas gráficas próprias da ZUPI como reserva automática, evitando cartões sem imagem.
- Busca por título, categoria e ano.
- Interface responsiva para desktop e dispositivos móveis.

## Publicar no GitHub
Envie os arquivos `index.html`, `style.css`, `script.js`, a pasta `images/` e este README para o repositório. O site pode ser publicado pelo GitHub Pages selecionando a branch e a pasta raiz.

## Observação
A ZUPI TV é um catálogo independente. Marcas e conteúdos pertencem aos respectivos titulares.


Correção de capas: todo card recebe uma arte vetorial local imediatamente. Se uma imagem remota falhar, o card troca para essa arte local sem depender de outra API. As capas remotas são aprimoramento opcional; o layout não fica vazio quando há falha de rede.
