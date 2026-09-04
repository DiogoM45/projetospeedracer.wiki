# Descrição dos Elementos

## Tela Inicial
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/8818a3df-fb60-477a-8090-382803c459d8" />


### Finalidade

Apresentar a dupla criadora da aplicação mobile e do jogo, a professora gestora do projeto e a disciplina. Além de servir como ponto inicial para as outras páginas da aplicação.


<!--StartFragment--><html><head></head><body>
| Elemento | Widget | Atributo/Método | Fonte de Dados
|---|---|---|
| Título | Text | style, textAlign, color | titulos.json | id, texto
| NomeMúsica| Marquee(importado) | text, style, velocity, scrollAxis, pauseAfterRound | musicas.json | id, nome, link
| Botão  Speed Racer| ElevatedButton | OnPressed, child | botoes.json | id, texto
| Botão  ProximaPagina| ElevatedButton | OnPressed, child | botoes.json | id, texto

---

## Tela sobre Speed Racer (Filme)
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/ed58a359-7b91-4575-96c5-ce0bb1e1d3c0" />


### Finalidade:

Esta tela tem como finalidade apresentar informações gerais sobre o filme Speed Racer ao usuário. Por meio dela, o usuário pode acessar conteúdos relacionados ao filme, como atores, data de lançamento e direção.

Além das informações exibidas na própria aplicação, a tela disponibiliza um botão que direciona o usuário para o site oficial relacionado ao filme, permitindo o acesso a conteúdos externos.

A interface também possui botões de navegação para retornar à página inicial ou avançar e retornar entre as informações disponíveis. Dessa forma, a tela funciona como uma área de consulta e navegação dentro do aplicativo..

<!--StartFragment--><html><head></head><body>
Elemento visual | Widget | Classe/Atributo/Método
-- | -- | --
Título | Text | filme.titulo
Informações | Text | filme.atores, filme.dataLancamento, filme.diretor
Ícone de carro | Image ou Icon | filme.imagem
Botão Site Oficial | ElevatedButton | abrirSiteOficial()
Botões de navegação | IconButton | proximaPagina() e paginaAnterior()
Voltar à página inicial | ElevatedButton | Navigator.push()

---

## Tela Desenvolvimento
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/bb859aeb-cb7d-41ea-ab88-e05fe9f221cb" />

### Finalidade:

Uma tela que há de apresentar o processo de desenvolvimento do jogo do Speed Racer, desde a fase conceitual com concepts arts e turn arounds, até a parte prática como relatos da programação e dificuldades encaradas na confecção do projeto.

| Elemento | Widget | Classe/Atributo/Método |
|---|---|---|
| Lista | ListView.builder | personagens |
| Nome | Text | personagem.nome |
| Imagem | Image | personagem.imagem |
| Descrição | Text | personagem.descricao |


</body></html><!--EndFragment-->
</body>
</html>