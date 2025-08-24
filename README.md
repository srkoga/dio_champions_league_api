<h1> Desafio: API da Champions League com Node.js e Express da DIO</h1>

## 💻 Descrição do Projeto

Criar uma API que lista os jogadores e times de futebol

## Funcionalidades

* **Listagem:**
  * Lista todos os jogadores ou times de futebol.

* **Filtragem:** 
  * Filtra os jogadores por id.

## 🎇 Como Usar

**Pré-requisito:** Tenha o Node.js instalado.

**Abra o terminal:** Navegue até a pasta onde você salvou o projeto, deve ser a pasta src do projeto.

**Execute o comando:** npm rum start:dev

**Consumindo a api:** 

Acesse os endpoints usando o navegador ou um client como o postman:

  * method: *GET* - "/api/players" - para listar todos os jogadores
  * method: *GET* - "/api/players/{id}" - para filtar um jogador por id
  * method: *POST* - "/api/players" - para criar um jogador, recebendo pelo corpo da requisição em json os dados
  * method: *DELETE* - "/api/players/{id}" - para deletar um jogador por id
  * method: *PATCH* - "/api/players/{id}" - para atualizar as estatisticas de um jogador por id, recebendo pelo corpo da requisição em json os dados
  * method: *GET* - "/api/clubs" - para listar todos os times de futebol

  **Resultado:**

  Será mostrada uma lista em formato JSON com os dados.

## 🎆 Referências

[Recriando a API da Champions League com Node.js e Express (DIO Bootcamp)](https://github.com/digitalinnovationone/formacao-nodejs/tree/main/projeto-champions)

# Boa partida ... ⚽
