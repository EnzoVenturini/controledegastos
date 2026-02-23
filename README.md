# Sistema de Controle de Gastos por Categoria

Este projeto consiste na refatoração de uma aplicação JavaScript desenvolvida anteriormente, com foco na aplicação de conceitos avançados da linguagem e boas práticas de desenvolvimento.

O objetivo principal é melhorar a organização, legibilidade e reutilização do código, utilizando Programação Orientada a Objetos, Programação Funcional e ES Modules.

---

## Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript (ES6+)

---

## Conceitos Aplicados

### Programação Orientada a Objetos (POO)
- Criação de classes para representar categorias de gastos
- Encapsulamento de dados utilizando atributos privados
- Uso de métodos para manipular e calcular valores

### Modularização com ES Modules
- Separação do código em arquivos com responsabilidades bem definidas
- Uso de `import` e `export` para organização das funcionalidades

### Programação Funcional
- Utilização de métodos de array como:
  - `find()` para localizar categorias
  - `reduce()` para calcular o total de gastos
  - `forEach()` para percorrer listas
- Criação de funções auxiliares puras no arquivo `utils.js`

### Manipulação do DOM
- Uso de `addEventListener()` para captura de eventos
- Atualização dinâmica da interface sem recarregar a página
- Uso de `preventDefault()` para controlar o envio do formulário

### Validação de Dados
- Verificação de valores inválidos antes do processamento
- Feedback ao usuário em caso de erro

---

## Estrutura do Projeto
/
├── index.html
├── styles.css
└── js/
├── classes.js
├── utils.js
└── app.js

---

## Descrição dos Arquivos

### index.html
Responsável pela estrutura da interface da aplicação.

### styles.css
Contém os estilos básicos para organização visual da aplicação.

### classes.js
Define as classes e regras de negócio da aplicação.

### utils.js
Contém funções auxiliares reutilizáveis, seguindo o conceito de funções puras.

### app.js
Arquivo principal da aplicação, responsável por integrar as classes, utilitários e a manipulação do DOM.

---

## Funcionalidades

- Cadastro de gastos por categoria
- Soma automática dos valores inseridos
- Atualização dinâmica dos totais
- Validação de valores inválidos
- Organização dos dados por categoria

---

## Objetivo Acadêmico

Projeto desenvolvido como atividade prática do módulo **Avançando com JavaScript**, com o objetivo de aplicar conceitos modernos da linguagem e boas práticas utilizadas no mercado de trabalho.

---

## Como Executar o Projeto

1. Clone o repositório
2. Abra o arquivo `index.html` em um navegador moderno
3. Utilize o formulário para adicionar valores e visualizar os totais por categoria