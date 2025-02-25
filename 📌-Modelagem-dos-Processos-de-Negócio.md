# 📌 Modelagem dos Processos de Negócio  

Esta página detalha os processos de negócio do **C.A.O. (Companheiro Autônomo de Orientação)**, destacando as funcionalidades essenciais para a operação do robô-guia.  

---

## 🔹 Processo 1: Seleção de Destino  

### 🛠️ Fluxo do Processo  
1. O usuário solicita uma nova trajetória.  
2. O sistema verifica os destinos disponíveis.  
3. O usuário seleciona o destino desejado.  
4. O robô calcula a rota e inicia o deslocamento.  

<p align="center">
  <img src="https://github.com/user-attachments/assets/4bf82225-d2f5-45e7-9514-34714f425717" alt="Fluxo Seleção de Destino">
</p>

### 📋 Detalhamento das Tarefas  
**1️⃣ Solicitar nova trajetória**  
- **Entrada:** Necessidade de guia.  
- **Descrição:** O usuário informa sua localização e solicita um trajeto.  
- **Saída:** Local do usuário.  

**2️⃣ Verificar destinos disponíveis**  
- **Entrada:** Local atual do robô.  
- **Descrição:** O sistema verifica os destinos acessíveis a partir da posição do robô.  
- **Saída:** Lista de destinos disponíveis.  

**3️⃣ Selecionar destino**  
- **Entrada:** Destinos disponíveis.  
- **Descrição:** O usuário escolhe um destino da lista.  
- **Saída:** Destino selecionado.  

**4️⃣ Cálculo da rota e início do robô**  
- **Entrada:** Destino selecionado.  
- **Descrição:** O sistema traça a rota e inicia o deslocamento do robô.  
- **Saída:** O robô se move.  

---

## 🔹 Processo 2: Visualização do Mapa  

### 🛠️ Fluxo do Processo  
1. O usuário solicita a visualização do mapa.  
2. O sistema identifica o robô que recebeu a solicitação.  
3. O mapa é disponibilizado com a posição do robô e pontos de referência.  

<p align="center">
  <img src="https://github.com/user-attachments/assets/8f1f075c-7cf2-4776-ac72-755d632814b6" alt="Fluxo Visualização do Mapa">
</p>

### 📋 Detalhamento das Tarefas  
**1️⃣ Solicitar verificação do mapa**  
- **Entrada:** Posição atual do robô.  
- **Descrição:** O usuário solicita o mapa informando sua posição.  
- **Saída:** Qual robô está sendo utilizado.  

**2️⃣ Identificar origem da solicitação**  
- **Entrada:** Robô utilizado.  
- **Descrição:** O sistema identifica o robô e sua posição no mapa geral.  
- **Saída:** Posição de todos os robôs.  

**3️⃣ Disponibilizar o mapa**  
- **Entrada:** Localização dos robôs.  
- **Descrição:** O sistema exibe o mapa da faculdade, indicando a posição do robô e outros pontos de referência.  
- **Saída:** Mapa atualizado.  

---

## 🔹 Processo 3: Seleção de Voz  

### 🛠️ Fluxo do Processo  
1. O usuário solicita a troca da voz do robô.  
2. O sistema apresenta os estilos de voz disponíveis.  
3. O usuário seleciona a voz desejada.  
4. O sistema aplica a nova voz ao robô.  

<p align="center">
  <img src="https://github.com/user-attachments/assets/9def11c7-1972-4f50-8e35-3edf8f2a4ccf" alt="Fluxo Seleção de Voz">
</p>

### 📋 Detalhamento das Tarefas  
**1️⃣ Solicitar troca de voz**  
- **Entrada:** Nenhuma.  
- **Descrição:** O usuário informa que deseja alterar a voz do robô.  
- **Saída:** Solicitação registrada.  

**2️⃣ Verificar estilos de vozes disponíveis**  
- **Entrada:** Nenhuma.  
- **Descrição:** O sistema exibe as opções disponíveis (masculina, feminina, sotaques).  
- **Saída:** Lista de vozes disponíveis.  

**3️⃣ Selecionar voz**  
- **Entrada:** Lista de vozes disponíveis.  
- **Descrição:** O usuário testa e escolhe a voz desejada.  
- **Saída:** Voz selecionada.  

**4️⃣ Aplicar nova voz ao robô**  
- **Entrada:** Voz selecionada.  
- **Descrição:** O sistema altera a voz do robô para as próximas interações.  
- **Saída:** Voz atualizada.  

---

📅 **Última Atualização:** 18/02/2024  
✍ **Autores:** Priscila Cunha Vazquez, Matheus Kenji Koga Dieguez  
👀 **Revisão:** Gabriela Barbarán  
