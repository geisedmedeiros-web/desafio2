# Desafio 2 — Formulário de Inscrição | Programa Trilhas Inova

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

## Sobre o projeto

Este projeto foi desenvolvido em dupla como parte do segundo desafio do **Programa Trilhas Inova**. O objetivo foi desenvolver uma interface de inscrição responsiva, utilizando HTML, CSS e JavaScript puro, colocando em prática os conhecimentos de desenvolvimento front-end e trabalho colaborativo.

A aplicação permite preencher informações do participante, aplicar máscaras de CPF e telefone e validar os dados diretamente no navegador. A interface utiliza a identidade visual do Programa Trilhas Inova e segue os estilos do protótipo de referência no Figma, conforme indicado no código CSS.

## Funcionalidades

- Formulário com nome completo, data de nascimento, CPF, sexo, e-mail e telefone.
- Máscaras automáticas para CPF e telefone durante a digitação.
- Validação de nome completo, CPF, e-mail e telefone.
- Verificação dos dois dígitos verificadores do CPF.
- Mensagens de erro individuais e destaque visual dos campos inválidos.
- Revalidação de campos com erro durante a digitação.
- Validação de campos preenchidos ao perderem o foco.
- Foco automático no primeiro campo inválido ao tentar enviar o formulário.
- Mensagem de confirmação após a validação dos quatro campos.
- Botão de cancelamento que limpa os campos e as mensagens.
- Interface responsiva para computadores, tablets e celulares.
- Recursos de acessibilidade, como rótulos associados aos campos, indicadores de foco e mensagens com atributos ARIA.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
| --- | --- |
| HTML5 | Estrutura semântica da página e do formulário. |
| CSS3 | Estilização, responsividade, Flexbox, Grid e estados visuais. |
| JavaScript | Manipulação do DOM, eventos, máscaras e validação dos campos. |
| SVG | Ilustração, logotipo e favicon. |
| Poppins | Tipografia armazenada localmente em formato WOFF2. |

O projeto não utiliza frameworks, bibliotecas JavaScript externas ou gerenciadores de dependências.

## Regras de validação

| Campo | Regras implementadas |
| --- | --- |
| Nome completo | Obrigatório, pelo menos dois nomes, com letras, espaços e apóstrofos. |
| CPF | Obrigatório, 11 dígitos, sem sequências de números idênticos e com dígitos verificadores válidos. |
| E-mail | Obrigatório e com formato básico válido. |
| Telefone | Obrigatório, com DDD e 10 dígitos para telefone fixo ou 11 dígitos para celular, começando com 9 após o DDD. |

### Máscaras de entrada

- CPF: `000.000.000-00`
- Telefone fixo: `(00) 0000-0000`
- Celular: `(00) 00000-0000`

## Como executar o projeto

### Pré-requisitos

- Um navegador atualizado.
- Um editor de código, como o Visual Studio Code, caso deseje modificar o projeto.

### Execução direta

1. Baixe e extraia os arquivos do projeto.
2. Abra a pasta `desafio2-main`.
3. Abra o arquivo `index.html` no navegador.

Não é necessário instalar dependências ou configurar um servidor para utilizar a aplicação.

### Execução com Live Server (opcional)

1. Abra a pasta do projeto no Visual Studio Code.
2. Instale a extensão **Live Server**, caso ainda não esteja instalada.
3. Clique com o botão direito sobre `index.html`.
4. Selecione **Open with Live Server**.

## Como testar

1. Clique em **Fazer inscrição** sem preencher os campos para visualizar as mensagens de erro.
2. Preencha os quatro campos validados com dados fictícios adequados e verifique a aplicação das máscaras.
3. Insira um CPF com dígitos verificadores incorretos ou um e-mail sem formato válido para verificar os avisos.
4. Corrija os dados e clique novamente em **Fazer inscrição** para visualizar a mensagem de sucesso.
5. Clique em **Cancelar** para limpar o formulário.
6. Redimensione a janela do navegador para verificar a responsividade.

## Limitações atuais

O projeto funciona exclusivamente no front-end. A mensagem de sucesso indica apenas que os quatro campos validados passaram nas regras locais; nenhuma inscrição é enviada, armazenada ou registrada em um banco de dados.

A data de nascimento, o campo sexo e o aceite dos termos ainda não são verificados pela rotina JavaScript de envio. Os links de Termos e Condições e Política de Privacidade são demonstrativos. A validação de CPF, e-mail e telefone não confirma a existência ou titularidade desses dados.

## Licença

A fonte Poppins é distribuída sob a SIL Open Font License 1.1, disponível em [`assets/fonts/OFL.txt`](assets/fonts/OFL.txt). Não foi identificada uma licença geral para o projeto no código original.
