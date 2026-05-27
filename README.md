# ⚖️ Calculadora Penal em Kotlin

Aplicação desenvolvida em Kotlin com o objetivo de estimar prazos relacionados à execução penal brasileira, como progressão de regime e livramento condicional, utilizando regras jurídicas baseadas na Lei nº 13.964/2019 (Pacote Anticrime).

---

# 📹 Vídeo de Demonstração

## 🎬 Preview do Projeto

[Vídeo](video/demonstracao.mp4)


---


## 📌 Descrição Geral do Projeto

O sistema foi desenvolvido como parte do projeto de extensão da disciplina **Desenvolvimento de Aplicativos com a Linguagem Kotlin** do Instituto Mauá de Tecnologia.

A proposta busca aproximar a tecnologia da sociedade por meio de uma ferramenta acessível e educativa, auxiliando familiares de apenados, estudantes de Direito e cidadãos leigos a compreenderem melhor os cálculos relacionados à execução penal.

A aplicação permite estimar:

- Progressão de regime;
- Livramento condicional;
- Datas previstas para benefícios penais;
- Aplicação automática das frações previstas na legislação brasileira.

---

## 🎯 Objetivos

- Automatizar cálculos penais de forma simples e intuitiva;
- Aplicar regras jurídicas em lógica computacional;
- Facilitar o acesso à informação sobre execução penal;
- Desenvolver uma solução tecnológica com impacto social;
- Aplicar conceitos de Kotlin em um projeto real.

---

## 🧠 Funcionalidades

### ✅ Entrada de Dados
O usuário pode informar:

- Pena total (anos, meses e dias);
- Data de início do cumprimento da pena;
- Tempo de detração;
- Tipo de crime:
    - Comum;
    - Hediondo;
    - Hediondo com resultado morte;
- Status do apenado:
    - Primário;
    - Reincidente.

---

### ⚙️ Processamento
O sistema realiza:

- Cálculo de progressão de regime;
- Cálculo de livramento condicional;
- Aplicação automática das frações previstas em lei;
- Manipulação de datas;
- Validação de entradas;
- Tratamento de exceções.

---

### 📤 Resultados Gerados
Após o cálculo, o sistema apresenta:

- Data estimada para progressão ao regime semiaberto;
- Data estimada para progressão ao regime aberto;
- Data estimada para livramento condicional;
- Informações organizadas de forma clara e objetiva.

---

## ⚖️ Regras Jurídicas Utilizadas

### Progressão de Regime

| Situação | Fração da Pena |
|---|---|
| Crime comum + primário | 16% |
| Crime comum + reincidente | 20% |
| Violência ou grave ameaça | 25% |
| Violência/grave ameaça + reincidente | 30% |
| Crime hediondo | 40% |
| Crime hediondo + reincidente | 60% |
| Hediondo com resultado morte | 50% |
| Hediondo com resultado morte + reincidente | 70% |

---

### Livramento Condicional

| Situação | Fração da Pena |
|---|---|
| Réu primário | 1/3 |
| Reincidente | 1/2 |
| Crime hediondo | 2/3 |

> Crimes hediondos com resultado morte não possuem direito ao livramento condicional.

---

## 🛠️ Tecnologias Utilizadas

- Kotlin
- Android Studio *(caso mobile)*
- Kotlin/JVM
- Manipulação de Datas
- Estruturas Condicionais
- Programação Orientada a Objetos
- Git e GitHub

---

## 🏗️ Arquitetura do Projeto

O sistema está dividido em módulos responsáveis por:

```text
📦 app
 ┣ 📂 manifests
 ┃ ┗ AndroidManifest.xml
 ┣ 📂 kotlin+java
 ┃ ┣ 📂 com.projeto.calculadorapenal
 ┃ ┃ ┣ 📂 models
 ┃ ┃ ┃ ┣ 📄 PenaData.kt
 ┃ ┃ ┃ ┣ 📄 Regime.kt
 ┃ ┃ ┃ ┣ 📄 ResultadoCalculo.kt
 ┃ ┃ ┃ ┗ 📄 TipoCrime.kt
 ┃ ┃ ┣ 📂 service
 ┃ ┃ ┃ ┗ 📄 CalculadoraPenalService.kt
 ┃ ┃ ┣ 📂 ui
 ┃ ┃ ┃ ┣ 📄 MainActivity.kt
 ┃ ┃ ┃ ┣ 📄 CalculatorActivity.kt
 ┃ ┃ ┃ ┗ 📄 ContactActivity.kt
 ┃ ┃ ┗ 📂 utils
 ┃ ┃   ┗ 📄 DateUtils.kt
 ┃ ┣ 📂 com.projeto.calculadorapenal (androidTest)
 ┃ ┃ ┗ 📄 ExampleInstrumentedTest.kt
 ┃ ┗ 📂 com.projeto.calculadorapenal (test)
 ┃   ┗ 📄 ExampleUnitTest.kt
 ┣ 📂 res
 ┃ ┣ 📂 drawable
 ┃ ┣ 📂 layout
 ┃ ┃ ┣ 📄 activity_main.xml
 ┃ ┃ ┣ 📄 activity_calculator.xml
 ┃ ┃ ┗ 📄 activity_contact.xml
 ┃ ┣ 📂 mipmap
 ┃ ┣ 📂 values
 ┃ ┃ ┣ 📂 themes
 ┃ ┃ ┃ ┣ 📄 colors.xml
 ┃ ┃ ┃ ┗ 📄strings.xml
 ┃ ┗ 📂 xml
````

## 👨‍💻 Integrantes do Grupo

| Nome | GitHub |
|---|---|
| Arthur Gama Ruiz | [GitHub](https://github.com/arthurgamaruiz) 
| Enzo Oliveira D'Onofrio | [GitHub](https://github.com/EnzoDOnofrio)
| Marcus Miyamoto | [GitHub](https://github.com/marcusmmqm)

---

# 🏗️ Arquitetura do Sistema

O projeto segue uma arquitetura modular simples, separando:

- Interface gráfica (UI);
- Modelos de dados;
- Serviços de cálculo;
- Utilitários auxiliares.

---

Usuário
   ↓
Inserção dos Dados
   ↓
Validação das Informações
   ↓
Processamento das Regras Jurídicas
   ↓
Cálculo das Frações Penais
   ↓
Manipulação de Datas
   ↓
Exibição dos Resultados

---

## 🤝 Parceria Institucional

Este projeto é desenvolvido em parceria com o escritório de advocacia **Cespedes & Lourenço Advogados**, responsável por apresentar a demanda real utilizada como base para o desenvolvimento da aplicação.

A parceria possui papel fundamental nas seguintes etapas do projeto:

- Apresentação do problema jurídico;
- Validação dos requisitos do sistema;
- Apoio técnico-conceitual;
- Avaliação da aplicabilidade real da solução desenvolvida.

O objetivo da parceria é transformar a aplicação em uma ferramenta de apoio à comunidade, facilitando o acesso à informação sobre execução penal e auxiliando cidadãos que necessitem de orientação especializada.

📞 Contato da empresa parceira:  
**+55 11 98949-8044**

---