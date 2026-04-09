# Sistema de Segurança com Bloqueio (While)

**Aluno:** Leonardo A. Leão
**Sala:** 2IE-DS
**Data:** 27/02/2026

---

## 📌 Sobre o Projeto

Este projeto consiste em um **Sistema de Segurança com Bloqueio**, desenvolvido utilizando **HTML e JavaScript**, com foco no uso da estrutura de repetição `while` para controle de tentativas de acesso.

O sistema simula uma tela de login onde o usuário precisa inserir corretamente um nome de usuário e senha. Caso os dados sejam inseridos incorretamente várias vezes, o acesso é bloqueado automaticamente, garantindo uma camada básica de segurança.

---

## 🎯 Objetivo da Atividade

A atividade foi proposta para praticar conceitos importantes de lógica de programação, incluindo:

* Estrutura de repetição `while`
* Estruturas condicionais (`if` / `else`)
* Controle de tentativas de acesso
* Manipulação de elementos do HTML com JavaScript
* Simulação de sistema de login

---

## 🔐 Funcionamento do Sistema

O sistema realiza a verificação de login da seguinte forma:

1. O usuário digita um nome de usuário e senha
2. O sistema verifica se os dados correspondem aos valores cadastrados
3. Caso estejam corretos, o acesso é liberado
4. Caso estejam incorretos, o sistema permite até **3 tentativas**
5. Após exceder o limite de tentativas, o sistema bloqueia o acesso automaticamente

Usuário válido:

```
Usuário: maria
Senha: 1234
```

---

## 🖥️ Funcionalidades

* Campo para inserir usuário
* Campo para inserir senha
* Botão para verificar login
* Limite de 3 tentativas de acesso
* Bloqueio automático após exceder tentativas
* Mensagens de alerta informando o status do login

---

## 🚀 Como Executar o Projeto

1. Salve o arquivo como `index.html`
2. Abra o arquivo em um navegador
3. Digite o usuário e senha
4. Clique em **Verificar Senha**
5. O sistema informará se o acesso foi autorizado ou bloqueado

---

## 🧩 Estrutura do Projeto

```
index.html
 ├── Estrutura do formulário de login
 ├── Campos de entrada de dados
 └── Script JavaScript com lógica de verificação
```

---

## 📚 Conceitos Aplicados

* Estrutura de repetição `while`
* Contador de tentativas
* Estruturas condicionais encadeadas
* `getElementById()` para capturar valores
* `disabled` para bloquear campos após limite de tentativas
* Uso de `alert()` para feedback ao usuário

---

## ⚠️ Possíveis Melhorias Futuras

* Ocultar senha com tipo `password`
* Criar sistema com múltiplos usuários
* Interface visual com CSS
* Mensagens exibidas na página ao invés de alert
* Integração com banco de dados

---

## 👨‍💻 Autor
**Nome:** *Leonardo*
**Sala:** *2ID-DS*
---

## 📄 Licença

Uso livre para fins educacionais e prática de programação web.
