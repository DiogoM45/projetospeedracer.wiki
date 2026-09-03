# Descrição dos Elementos

## Tela Inicial

### Finalidade

Apresentar a aplicação e permitir a navegação para as demais telas.

| Elemento | Widget | Classe/Atributo/Método |
|---|---|---|
| Título | Text | filme.titulo |
| Imagem | Image | filme.imagem |
| Botão Personagens | ElevatedButton | navegarPersonagens() |
| Botão Carros | ElevatedButton | navegarCarros() |

---

## Tela de Personagens

### Finalidade

Exibir os personagens disponíveis na aplicação.

| Elemento | Widget | Classe/Atributo/Método |
|---|---|---|
| Lista | ListView.builder | personagens |
| Nome | Text | personagem.nome |
| Imagem | Image | personagem.imagem |
| Descrição | Text | personagem.descricao |

---

## Tela de Carros

### Finalidade

Exibir os veículos disponíveis.

| Elemento | Widget | Classe/Atributo/Método |
|---|---|---|
| Lista | ListView.builder | carros |
| Nome | Text | carro.nome |
| Imagem | Image | carro.imagem |
| Velocidade | Text | carro.velocidade |