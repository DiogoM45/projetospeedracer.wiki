# Descrição dos Elementos

## Tela Inicial
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/8818a3df-fb60-477a-8090-382803c459d8" />


### Finalidade

Apresentar a aplicação e permitir a navegação para as demais telas.

| Elemento | Widget | Classe/Atributo/Método |
|---|---|---|
| Título | Text |<img width="367" height="126" alt="image" src="https://github.com/user-attachments/assets/5745df5d-c18a-4b54-abb2-bc3c64f684f4" /> |
| Imagem | Image | filme.imagem |
| Botão Personagens | ElevatedButton | navegarPersonagens() |
| Botão Carros | ElevatedButton | navegarCarros() |

---

## Tela 
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/bb859aeb-cb7d-41ea-ab88-e05fe9f221cb" />


### Finalidade

Exibir o desenvolvimento do projeto

| Elemento | Widget | Classe/Atributo/Método |
|---|---|---|
| Lista | ListView.builder | personagens |
| Nome | Text | personagem.nome |
| Imagem | Image | personagem.imagem |
| Descrição | Text | personagem.descricao |

---

## Tela
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/ed58a359-7b91-4575-96c5-ce0bb1e1d3c0" />


### Finalidade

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

</body></html><!--EndFragment-->
</body>
</html>