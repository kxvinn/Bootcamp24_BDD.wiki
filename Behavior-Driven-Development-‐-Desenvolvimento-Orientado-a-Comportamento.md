# Behavior Driven Development (BDD)

O **BDD (Behavior Driven Development)** é uma metodologia ágil de desenvolvimento de software que foca no comportamento do produto. Ele foi originado a partir do TDD (Test Driven Development) e introduzido em 2003 por **Dan North**.

## Índice
1. [O que é BDD](#o-que-é-bdd)
2. [Colaboração: Os Três Amigos](#colaboração-os-três-amigos)
3. [Processo do BDD](#processo-do-bdd)
4. [BDD não é Automação de Testes](#bdd-não-é-automação-de-testes)
5. [Ferramenta Cucumber](#ferramenta-cucumber)
6. [Formato dos Cenários no BDD](#formato-dos-cenários-no-bdd)
7. [Conclusão sobre o BDD](#conclusão-sobre-o-bdd)

---

## O que é BDD

O **Behavior Driven Development (BDD)** é uma metodologia ágil de desenvolvimento de software, originada do TDD (Test Driven Development), que se concentra no comportamento do produto, ao invés de apenas sua funcionalidade técnica.

Foi criado por **Dan North** em 2003 como uma evolução do TDD, com o objetivo de oferecer uma abordagem mais colaborativa e focada nas necessidades do usuário final.

---

## Colaboração: Os Três Amigos

Um dos principais diferenciais do BDD é a colaboração entre três papéis principais no desenvolvimento de software: **desenvolvedores**, **testers** e **analistas de negócio**, formando o grupo conhecido como **"os três amigos"**.

Essa colaboração é essencial para garantir que o produto seja desenvolvido com uma visão clara de como ele deve se comportar, assegurando que ele realmente atenda às expectativas do usuário final.

---

## Processo do BDD

O BDD segue um fluxo de trabalho muito parecido com o TDD:

1. **Escrever testes que inicialmente falham**.
2. **Criar o código mínimo** para que esses testes passem.
3. **Refatorar o código continuamente** até que todos os testes passem de forma consistente.

No entanto, o foco do BDD está no **comportamento do sistema**, ou seja, em como o software deve reagir a diferentes situações, sempre alinhado às expectativas do usuário.

---

## BDD não é Automação de Testes

Uma confusão comum sobre o BDD é que ele seria uma técnica de **automação de testes**, mas isso é incorreto. O BDD é, na verdade, uma metodologia de **desenvolvimento**, com foco no comportamento do sistema e na colaboração entre equipes.

Ferramentas que suportam o BDD, como o **Cucumber**, podem facilitar a automação de testes, mas o BDD por si só não é uma técnica de automação.

---

## Ferramenta Cucumber

Uma das ferramentas mais populares para aplicar o BDD é o **Cucumber**. Ela permite a escrita de testes no formato **Gherkin**, que é uma linguagem legível por todos os envolvidos, tanto técnicos quanto não-técnicos.

O Cucumber facilita a integração dos testes no fluxo de desenvolvimento, ajudando a garantir que o comportamento do sistema esteja de acordo com as expectativas descritas nos cenários.

---

## Formato dos Cenários no BDD

Os cenários no BDD são escritos de forma clara e simples, utilizando o seguinte formato:

- **Dado** (o estado inicial do sistema)
- **Quando** (as ações que serão realizadas)
- **Então** (o resultado esperado)

Exemplo de um cenário em BDD:

```gherkin
Feature: Criação de Projetos

  Como um usuário logado no sistema
  Eu quero poder criar novos projetos
  Para que eu possa organizar minhas tarefas e objetivos

  Scenario: Usuário cria um novo projeto com sucesso
    Dado que o usuário está logado no sistema
    E está na página inicial do dashboard
    Quando ele clicar no botão "Criar Novo Projeto"
    E preencher o formulário com os detalhes do projeto
    E clicar no botão "Salvar Projeto"
    Então o sistema deve exibir uma mensagem de sucesso "Projeto criado com sucesso"
    E redirecionar o usuário para a página de visualização do projeto recém-criado



## Conclusão sobre o BDD

O **Behavior Driven Development (BDD)** é uma abordagem valiosa para o desenvolvimento de software, pois prioriza a colaboração entre diferentes papéis e o entendimento claro das expectativas dos usuários. Ao focar no comportamento do sistema em vez de apenas na implementação técnica, o BDD ajuda a garantir que o produto final atenda realmente às necessidades do usuário. Essa metodologia não apenas melhora a qualidade do software, mas também promove uma comunicação mais eficaz entre as equipes, resultando em um processo de desenvolvimento mais ágil e eficiente.

Embora o BDD ofereça muitos benefícios, é importante reconhecer que não é uma solução universal. Ele pode não ser adequado para todos os tipos de projetos, especialmente aqueles onde o escopo não está bem definido ou em projetos muito pequenos, onde a sobrecarga de documentação pode não ser justificada. Portanto, como qualquer metodologia, a aplicação do BDD deve ser considerada dentro do contexto específico do projeto e das equipes envolvidas.

