<div align="center">
<<<<<<< HEAD
  <h1>Formulário de Inscrição</h1>
=======

 
>>>>>>> 233350379aa8d82c777a212c9b5fc852b83bdc6d
  <p><strong>Programa Trilhas Inova · Desafio 02</strong></p>
  <p>Uma interface de inscrição responsiva, intuitiva e com validação de dados.</p>

  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">

  <br>
  <img src="https://img.shields.io/badge/Programa-Trilhas%20Inova-2135A6?style=flat-square" alt="Programa Trilhas Inova">
  <img src="https://img.shields.io/badge/Desafio-02-F3541C?style=flat-square" alt="Desafio 02">
  <img src="https://img.shields.io/badge/Desenvolvimento-Em%20dupla-2135A6?style=flat-square" alt="Desenvolvimento em dupla">

  <p>
    <a href="#sobre">Sobre</a> ·
    <a href="#funcionalidades">Funcionalidades</a> ·
    <a href="#tecnologias">Tecnologias</a> ·
    <a href="#como-executar">Como executar</a>
  </p>
</div>

---

## Sobre

Este projeto foi desenvolvido em dupla como parte do **segundo desafio do Programa Trilhas Inova**, com o objetivo de aplicar conhecimentos de desenvolvimento front-end na construção de um formulário de inscrição.

A aplicação segue a identidade visual do programa e o guia de estilos de referência do Figma, combinando responsividade, validação de dados e feedback visual para proporcionar uma experiência de preenchimento mais clara e intuitiva.

Além dos conhecimentos técnicos, o desafio permitiu exercitar a colaboração e o trabalho em equipe.

## Funcionalidades

- Formulário de inscrição com informações do participante.
- Máscaras automáticas para CPF e telefone.
- Validação de nome completo, CPF, e-mail e telefone.
- Verificação dos dígitos verificadores do CPF.
- Mensagens de erro personalizadas e destaque dos campos inválidos.
- Validação durante a interação com os campos e no envio do formulário.
- Foco automático no primeiro campo inválido.
- Feedback de confirmação e opção para limpar o formulário.
- Layout responsivo e recursos de acessibilidade.

### Validação de dados

| Campo | Critérios de validação |
| :--- | :--- |
| **Nome completo** | Nome e sobrenome, com letras, espaços e apóstrofos. |
| **CPF** | 11 dígitos, sem sequências repetidas e com dígitos verificadores válidos. |
| **E-mail** | Formato de endereço eletrônico válido segundo a regra local. |
| **Telefone** | 10 dígitos para fixo ou 11 para celular, com 9 após o DDD. |

As máscaras são aplicadas automaticamente durante a digitação: `000.000.000-00` para CPF e `(00) 00000-0000` ou `(00) 0000-0000` para telefone.

## Tecnologias

| Tecnologia | Aplicação no projeto |
| :--- | :--- |
| **HTML5** | Estrutura semântica e campos do formulário. |
| **CSS3** | Estilização, responsividade, Flexbox e Grid. |
| **JavaScript** | Manipulação do DOM, eventos, máscaras e validações. |
| **SVG** | Ilustração, logotipo e favicon. |
| **Poppins** | Tipografia local da interface. |

O projeto foi desenvolvido com tecnologias web nativas, sem frameworks ou dependências externas de execução.

## Como executar

O projeto utiliza HTML, CSS e JavaScript puro, permitindo sua execução diretamente no navegador, sem a necessidade de instalar dependências.

### 1. Clone o repositório

Certifique-se de que o Git esteja instalado em sua máquina. Em seguida, execute:

```bash
git clone https://github.com/USUARIO/desafio2.git
```

Acesse a pasta do projeto:

```bash
cd desafio2
```

Abra o projeto no Visual Studio Code:

```bash
code .
```

### 2. Execute o projeto

**Opção A — Diretamente no navegador**

- Localize o arquivo `index.html`.
- Abra-o no navegador de sua preferência.

**Opção B — Live Server (recomendado)**

- Instale a extensão **Live Server** no Visual Studio Code.
- Clique com o botão direito sobre o arquivo `index.html`.
- Selecione **Open with Live Server**.

A aplicação será aberta automaticamente no navegador, com atualização em tempo real ao salvar alterações nos arquivos.

> [!TIP]
> Caso não tenha o Git instalado, você também pode baixar o projeto pelo GitHub em **Code → Download ZIP** e extrair os arquivos.

> [!NOTE]
> Não é necessário instalar o Node.js, utilizar npm ou configurar um banco de dados.

### Como testar

Experimente enviar o formulário vazio, digitar dados fictícios com formatos incorretos, corrigir os campos e utilizar o botão **Cancelar**. Redimensione a janela para conferir o comportamento responsivo.

## Escopo do projeto

A aplicação funciona exclusivamente no front-end. A confirmação exibida representa a validação local dos quatro campos implementados e não o registro efetivo de uma inscrição. Não há integração com back-end ou banco de dados.

A data de nascimento, o sexo e o aceite dos termos ainda não fazem parte da rotina JavaScript de validação do envio. Os links legais são demonstrativos, e a validação não confirma a existência ou titularidade dos dados.

## Licença

A fonte Poppins é distribuída sob a [SIL Open Font License 1.1](assets/fonts/OFL.txt). O projeto não possui uma licença geral identificada no repositório fornecido.

---

<div align="center">
  <strong>Desenvolvido em dupla para o Programa Trilhas Inova.</strong>
  <br>
  <sub>Desafio 02 · Desenvolvimento Front-end</sub>
</div>
