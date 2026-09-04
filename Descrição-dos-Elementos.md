# Descrição dos Elementos

## Tela Inicial
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/8818a3df-fb60-477a-8090-382803c459d8" />
### Finalidade:
Apresentar a dupla criadora da aplicação mobile e do jogo, a professora gestora do projeto e a disciplina. Além de servir como ponto inicial para as outras páginas da aplicação.

<!--StartFragment--><html><head></head><body>
| Elemento | Widget | Atributo/Método | Fonte de Dados | Estrutura
--|---|--
| Título | Text | style, textAlign, color | textos.json | id, texto, size
| NomeMúsica| Marquee(importado) | text, style, velocity, scrollAxis, pauseAfterRound | musicas.json | id, nome, link
| BotãoSpeedRacer| ElevatedButton | OnPressed, child | botoes.json | id, texto, size
| BotãoProximaPagina| ElevatedButton | OnPressed, child | botoes.json | id, texto, size

---

## Tela sobre Speed Racer (Filme)
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/ed58a359-7b91-4575-96c5-ce0bb1e1d3c0" />

### Finalidade:
Esta tela tem como finalidade apresentar informações gerais sobre o filme Speed Racer ao usuário. Por meio dela, o usuário pode acessar conteúdos relacionados ao filme, como atores, data de lançamento e direção.
Além das informações exibidas na própria aplicação, a tela disponibiliza um botão que direciona o usuário para o site oficial relacionado ao filme, permitindo o acesso a conteúdos externos.
A interface também possui botões de navegação para retornar à página inicial ou avançar e retornar entre as informações disponíveis. Dessa forma, a tela funciona como uma área de consulta e navegação dentro do aplicativo..

<!--StartFragment--><html><head></head><body>
| Elemento | Widget | Atributo/Método | Fonte de Dados | Estrutura
-- | -- | --
| Título | Text | style, textAlign, color | textos.json | id, texto, size
| Informações | Text | style, textAlign, color | textos.json | id, texto, size
| IconCarro | Icon | icon, size, color | icones.json | icon, cor, size 
| BotãoSite | ElevatedButton | OnPressed, child | botoes.json | id, texto, size
| BotãoPaginaInicial | ElevatedButton | OnPressed, child | botoes.json | id, texto, size

---

## Tela Apresentação
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/bb859aeb-cb7d-41ea-ab88-e05fe9f221cb" />

### Finalidade:

Tela de apresentação do jogo e seus conceitos, como exibição de modelos 3d de props e cenários, além de explicar a parte técnica do jogo como mecânicas, keybindigs e propriedades do jogo. 

| Elemento | Widget | Atributo/Método | Fonte de Dados | Estrutura
|---|---|---|
| Título | Text | style, textAlign, color | textos.json | id, texto, size
| Texto | Text | style, textAlign, color | textos.json | id, texto, size
| Imagens | Image | image, width, height, fit | imagens.json | id, nome, caminho
| BotaoRetorno | IconButton | OnPressed, child, tolltip, icon | botoes.json | id, texto, size

---

## Tela Desenvolvimento
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/bb859aeb-cb7d-41ea-ab88-e05fe9f221cb" />

### Finalidade:

Uma tela que há de apresentar o processo de desenvolvimento do jogo do Speed Racer, desde a fase conceitual com concepts arts e turn arounds, até a parte prática como relatos da programação e dificuldades encaradas na confecção do projeto.

| Elemento | Widget | Atributo/Método | Fonte de Dados | Estrutura
|---|---|---|
| RoladorTela | SingleChildScrollView | scrollDirection, child | roll.json | id
| Texto | Text | style, textAlign, color | textos.json | id, texto, size
| Imagens | Image | image, width, height, fit | imagens.json | id, nome, caminho
| BotaoRetorno | IconButton | OnPressed, child, tolltip, icon | botoes.json | id, texto, size

</body></html><!--EndFragment-->
</body>
</html>