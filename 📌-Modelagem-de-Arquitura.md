# 📘 1. Objetivo do Documento

Este documento tem como objetivo apresentar a definição da arquitetura de software do sistema **C.A.O. (Companheiro Autônomo de Orientação)**, descrevendo os **padrões arquiteturais escolhidos**, os principais componentes e seus relacionamentos, além dos **requisitos não funcionais** que orientaram as decisões arquiteturais. Este documento serve como **guia para o desenvolvimento e manutenção do sistema**.

---

# 🏗️ 2. Escolha de Padrões Arquiteturais

Para a organização dos componentes do sistema C.A.O., foram adotados **dois padrões arquiteturais distintos**, considerando as diferentes naturezas dos subsistemas:

## 📱 Aplicativo (Mobile) – Arquitetura em Quatro Camadas

O aplicativo móvel segue o padrão arquitetural de **quatro camadas**:

- **🖼️ Camada de Apresentação**: Interface com o usuário, onde são exibidas informações e coletadas interações por meio de voz e comandos no app.
- **🛡️ Camada de Segurança**: Protege o aplicativo e o banco de dados contra ataques ou vazamentos de dados.
- **🧠 Camada de Lógica de Aplicação (Negócio)**: Processamento de comandos, requisições de navegação e regras específicas do usuário.
- **💾 Camada de Dados**: Responsável pela persistência de dados locais e comunicação com serviços externos, como o sistema embarcado ou um banco de dados remoto.

**🎯 Justificativa:**  
Esse padrão proporciona uma **clara separação de responsabilidades**, facilitando a manutenção, testes e evoluções futuras. É ideal para aplicações móveis com interface amigável e lógica de negócios bem definida.

---

## 🤖 Sistema Embarcado (Robô) – Arquitetura de Filtro e Duto (Pipe and Filter)

O sistema embarcado implementado no robô adota o padrão **filtro e duto**, estruturando o processamento de dados sensoriais e de controle em etapas bem definidas.

Cada **filtro** executa uma transformação sobre os dados recebidos (ex: leitura de sensores, identificação de obstáculos, cálculo de rota, geração de comandos motores), enquanto os **dutos** transportam os dados entre esses filtros.

**🎯 Justificativa:**  
Esse padrão é ideal para o **fluxo contínuo de dados em tempo real**, típico de sistemas robóticos. Proporciona uma arquitetura **modular**, com etapas independentes e encadeadas, facilitando a substituição e aprimoramento de componentes.

---

# 🧩 3. Projeto de Arquitetura

O sistema C.A.O. é composto por **dois grandes módulos interligados**:

- 📲 **Aplicativo móvel** – Responsável pela interação com o usuário  
- 🧠 **Sistema embarcado (robô)** – Responsável pela movimentação e percepção do ambiente

### 🖼️ Diagramas Arquiteturais

#### 🤖 Sistema Embarcado – Filtro e Duto

![Image](https://github.com/user-attachments/assets/60d83d07-d4d3-4ac4-a52c-e1548932ac4d)

#### 📱 Aplicativo Móvel – Quatro Camadas

![Image](https://github.com/user-attachments/assets/167e9914-d58a-4f72-8504-841d349f413b)

---

### 🔁 Relacionamento entre os Sistemas

- 📍 O aplicativo envia ao robô o destino selecionado  
- 🤖 O robô processa os dados sensoriais e executa a navegação autônoma  
- 🔊 O robô envia status de progresso ao aplicativo, que fornece feedback ao usuário  
- 🌐 Ambos os sistemas compartilham dados de mapas e configurações do usuário

---

# 📋 4. Requisitos Não Funcionais

A seguir, descrevemos como os requisitos não funcionais foram **diretamente contemplados pelas decisões arquiteturais** do sistema C.A.O., assegurando desempenho, escalabilidade, segurança e qualidade do software.

---

## ⚡ 4.1.1 RNF2: Tempo de resposta inferior a 2 segundos

- A **arquitetura de filtro e duto** no sistema embarcado permite o processamento contínuo e modular de dados sensoriais, favorecendo respostas rápidas  
- A **arquitetura em quatro camadas** do app organiza logicamente a comunicação e o processamento dos comandos, otimizando o tempo de resposta com **comunicação assíncrona** e separação de responsabilidades

---

## 🔊 4.1.2 RNF3: Comunicação clara e com feedback sonoro

- A **camada de apresentação** do aplicativo e os **filtros de saída** do sistema embarcado foram planejados para oferecer **respostas auditivas imediatas**, com baixa latência, promovendo uma experiência acessível e intuitiva

---

## 📱 4.1.3 RNF4: Compatibilidade com dispositivos móveis

- A **arquitetura em quatro camadas** foi escolhida por sua eficiência em sistemas móveis, garantindo **compatibilidade com Android/iOS** e facilitando o desenvolvimento escalável e manutenção do app

---

## 🧼 4.1.4 RNF8: Boas práticas de programação e segurança

As arquiteturas adotadas promovem boas práticas de desenvolvimento:

- ✅ Modularidade e baixo acoplamento  
- ✅ Separação clara de responsabilidades  
- ✅ Suporte a testes unitários, revisão de código e auditorias de segurança  

Essas práticas são essenciais tanto para o sistema embarcado quanto para o aplicativo móvel

---

## 🛑 4.1.5 RNF10: Decisões de navegação priorizando a segurança

- A arquitetura de **filtro e duto** permite que os módulos de percepção e navegação do robô operem de forma contínua, garantindo **ações preventivas rápidas**, como desvio de obstáculos e parada de emergência

---

## 💻 4.1.6 RNF11: Programação em Python, C e C++

- O uso de uma **arquitetura modular** no sistema embarcado permite a **integração eficiente de múltiplas linguagens**, como:  
  - Python (lógica e comunicação)  
  - C/C++ (controle de hardware e tempo real)  

Isso garante **desempenho otimizado** e organização do sistema de forma coesa
