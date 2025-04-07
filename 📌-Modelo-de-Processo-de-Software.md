# 📌 Modelagem dos Processos de Negócio

## 1️⃣ Modelo de Processo de Software

### Modelo Escolhido: Scrum
O Scrum foi escolhido por sua abordagem iterativa e flexível, ideal para um projeto que envolve acessibilidade e integração entre software e hardware. Com ciclos curtos de desenvolvimento (sprints), podemos testar e ajustar funcionalidades como navegação e interação por voz com base no feedback de usuários cegos.

Além disso, o daily scrum mantém a equipe alinhada, e as revisões ao final de cada sprint garantem melhorias contínuas. Isso reduz riscos, acelera a entrega de valor e facilita adaptações conforme as necessidades dos usuários.

## 2️⃣ Stakeholders do Software 

* 🎓 **Estudantes com Deficiência Visual (Usuários Finais)**
  * Principal público-alvo do robô C.A.O., beneficiando-se de maior autonomia e segurança na mobilidade dentro do campus.
  * Serão diretamente impactados pela eficiência da navegação e acessibilidade do sistema.

* 🏫 **Instituições de Ensino (Universidades e Departamentos de Acessibilidade)**
  * Ganham um diferencial competitivo ao oferecer maior inclusão para estudantes com deficiência visual.
  * Precisam garantir a infraestrutura para suporte ao robô, como mapas do campus e pontos de recarga.

* 💻 **Desenvolvedores e Engenheiros de Software (Equipe Técnica)**
  * Responsáveis pelo desenvolvimento, manutenção e aprimoramento do sistema, garantindo precisão na navegação e interação eficiente.

* 👥 **Especialistas em Acessibilidade (Consultores e ONGs de Inclusão Social)**
  * Auxiliam na validação do sistema para garantir que atenda às necessidades reais dos usuários cegos.

* 🏛️ **Gestores e Administradores da Universidade (Tomadores de Decisão)**
  * Responsáveis por aprovar e financiar o projeto, além de integrar o robô às políticas de inclusão da instituição.

* 👨‍🏫 **Professores e Funcionários do Campus (Interação Indireta)**
  * Podem precisar se adaptar à presença do robô no ambiente e fornecer suporte aos estudantes que o utilizam.

## 3️⃣ Técnica de Coleta de Requisitos 

A técnica escolhida para coletar os requisitos do software foi a entrevista com usuários e especialistas, complementada por observação direta.

* 🗣️ **Entrevistas**: Realizadas com estudantes cegos e especialistas em acessibilidade para entender as principais dificuldades de locomoção no campus e as necessidades do sistema.

* 👁️ **Observação Direta**: Análise do ambiente universitário para identificar obstáculos e desafios na mobilidade, garantindo que o robô seja eficiente e seguro.

Essa abordagem permite coletar requisitos mais precisos e alinhados com a experiência real dos usuários, resultando em um sistema acessível e funcional.

## 4️⃣ Requisitos do Software 

### 🔧 4.1 Requisitos Funcionais

* **RF1**: O aplicativo deve possuir uma tela de login para usuários (alunos e funcionários) para acompanhamento remoto.
* **RF2**: O sistema deve permitir que o usuário selecione um destino dentro do campus e guia-lo.
* **RF3**: O sistema deve fornecer orientação por voz para guiar o usuário durante o trajeto.
* **RF4**: O sistema deve oferecer opções de personalização de voz para interação com o usuário.
* **RF5**: O usuário deve poder solicitar a exibição de um mapa com a localização dos robôs disponíveis.
* **RF6**: O sistema deve monitorar o nível de bateria do robô e alertar quando estiver baixo.

### 🛠️ 4.2 Requisitos Não Funcionais

* **RNF1**: O software deve ser acessível, garantindo usabilidade para pessoas com deficiência visual.
* **RNF2**: O sistema deve responder aos comandos do usuário em tempo real, com um tempo de resposta inferior a 2 segundos.
* **RNF3**: A comunicação entre o usuário e o robô deve ser clara e intuitiva, com feedback sonoro imediato.
* **RNF4**: O software deve ser compatível com dispositivos móveis para gerenciamento remoto.
* **RNF5**: O sistema deve estar disponível para uso durante os horários de funcionamento da faculdade.
* **RNF6**: O sistema deve garantir a proteção dos dados do usuário, utilizando criptografia para comunicações sensíveis.
* **RNF7**: O sistema deve permitir a configuração de horários de operação e manutenção.
* **RNF8**: O software deve ser desenvolvido seguindo padrões de boas práticas de programação e segurança.
* **RNF9**: O sistema deve estar em conformidade com as normas e regulamentações vigentes para acessibilidade e privacidade de dados.
* **RNF10**: O software deve garantir que as decisões de navegação do robô priorizem a segurança e o bem-estar dos usuários.
* **RNF11**: O sistema embarcado deve ser programado em Python, C e C++.
* **RNF12**: O sistema embarcado terá como base uma Nvidia Jetson Nano.

## 5️⃣ Regras de Negócio

* **RN01**: Apenas usuários (estudantes e funcionários) devidamente cadastrados no sistema acadêmico poderão utilizar o C.A.O.
* **RN02**: O C.A.O. só poderá operar dentro dos limites geográficos do campus universitário.
* **RN03**: Os usuários devem confirmar a conclusão da viagem para liberar o robô para outros usuários.
* **RN04**: Caso o robô detecte bateria abaixo de 15%, deve automaticamente retornar à estação de recarga.
* **RN05**: O sistema deve priorizar rotas acessíveis, evitando escadas e outros obstáculos permanentes.
* **RN06**: Em caso de mau funcionamento, o robô deve emitir um alerta para a equipe de suporte e para o usuário.
* **RN08**: O robô não poderá transportar objetos ou pessoas, servindo exclusivamente como guia.
* **RN10**: O sistema deve seguir normas de acessibilidade para garantir a inclusão de usuários com deficiência visual.
* **RN11**: O usuário pode personalizar a voz do robô, mas apenas entre as opções disponíveis no sistema.

## 6️⃣ Protótipos da Interface

Para o desenvolvimento da interface do sistema C.A.O., foram criados protótipos de alta fidelidade que ilustram as principais funcionalidades e a experiência do usuário. Por ser um robô, existem as telas de software que são embarcadas nele. Porém, para melhor acompanhamento e monitoramento dos locais onde os robôs estão presentes, existe um aplicativo, que possui telas próprias.

### 🗺️ Visualização de Mapa no Robô
![Visualização de Mapa](https://github.com/user-attachments/assets/4d00b8cd-5d8b-4723-b7bf-aa91b1de1a2e)

### 🎯 Seleção de Destino no Robô
![Seleção de Destino](https://github.com/user-attachments/assets/ad8e0e0d-bd97-43a7-8f18-3ee22f9ebd4c)
* Mapa da faculdade; indica o local atual (em vermelho) e os destinos possíveis de serem selecionados na lateral. Existe o botão para comando de voz. Existe o botão para personalização de voz.
Ao selecionar o destino, mostra o local de chegada dentro do Centro Universitário FEI através da trajetória em vermelho.
Além disso, indica todos os robôs guias disponíveis representados pelo ícone de celular azul.

### 🔊 Personalização de Voz no Robô
![Personalização de Voz](https://github.com/user-attachments/assets/137a8d43-4941-43cb-92b2-9f9ec94893fb))

* Ao selecionar a personalização de voz, abre a tela para a seleção de voz do aplicativo que irá guiar o aluno e estudante, onde mostra as opções disponíveis. Ao clicar em salvar configurações, a voz selecionada será utilizada.

### 🖥️ Tela de Login no aplicativo
![Tela de Login](https://github.com/user-attachments/assets/07ed4808-45fd-4b98-bd12-4d5224068d34)

* Login para acompanhamento remoto dos robôs e trajetórias pelos estudantes e funcionários. É necessário Login e Senha da faculdade, onde ambos podem ser escritos ou preenchidos por reconhecimento de voz.

### ⚙️ Painel de Administração no aplicativo
![Painel de Administração](https://github.com/user-attachments/assets/48503218-b95d-451f-a7c1-38caa44edf65)

* Status de todos os robôs atuantes no Centro Universitário FEI, podendo ser “Disponível para uso no prédio X” ou ”Em movimento ao destino”.

## 7️⃣ Histórias de Usuário

As histórias de usuário a seguir descrevem as principais funcionalidades do sistema C.A.O. do ponto de vista dos usuários, seguindo o formato "Como [papel], eu quero [funcionalidade] para que [benefício]".

### 📱 História de Usuário para RF1: Seleção de Destino

**Como** usuário, **eu quero** selecionar um destino dentro do campus, **para que** o robô possa me guiar até lá.

**Cenário: Selecionar um destino válido**
- **Dado que** o usuário está na interface do sistema
- **E** há destinos cadastrados no campus
- **Quando** ele selecionar um destino disponível
- **E** confirmar a seleção
- **Então** o sistema deve registrar a escolha e confirmar o destino

### 🔊 História de Usuário para RF3: Orientação por Voz

**Como** usuário, **eu quero** receber instruções por voz, **para que** eu possa me guiar sem precisar olhar para uma tela.

**Cenário: Fornecer instruções por voz durante a navegação**
- **Dado que** o robô iniciou a navegação para o destino selecionado
- **E** o usuário está seguindo o caminho indicado
- **Quando** o sistema processar a rota
- **E** identificar uma mudança de direção necessária
- **Então** ele deve fornecer comandos de voz indicando a nova direção

### 🎙️ História de Usuário para RF4: Personalização de Voz

**Como** usuário, **eu quero** poder personalizar a voz do assistente, **para que** a interação fique mais agradável para mim.

**Cenário: Alterar a voz do assistente**
- **Dado que** o usuário está na interface de configurações de personalização
- **E** há diferentes vozes disponíveis
- **Quando** ele selecionar uma nova voz
- **E** confirmar a escolha
- **Então** o sistema deve salvar a nova configuração e utilizar essa voz nas instruções futuras

### 🗺️ História de Usuário para RF5: Exibição do Mapa de Robôs Disponíveis

**Como** usuário, **eu quero** visualizar um mapa com a localização dos robôs disponíveis, **para** saber onde encontrá-los.

**Cenário: Exibir o mapa dos robôs disponíveis**
- **Dado que** o usuário está na interface do sistema
- **E** há robôs operando no campus
- **Quando** ele solicitar a exibição do mapa
- **E** houver dados disponíveis
- **Então** o sistema deve exibir um mapa com a localização dos robôs em tempo real

### 🔋 História de Usuário para RF6: Monitoramento da Bateria do Robô

**Como** usuário, **eu quero** ser avisado quando a bateria do robô estiver baixa, **para** evitar que ele pare de funcionar inesperadamente.

**Cenário: Alerta de bateria baixa**
- **Dado que** o robô está operando normalmente
- **E** o nível de bateria está sendo monitorado
- **Quando** o sistema detectar que a bateria atingiu um nível crítico
- **E** o robô ainda estiver em uso
- **Então** ele deve emitir um alerta informando ao usuário sobre a necessidade de recarga

### 🔐 História de Usuário para RF1: Login de Usuário

**Como** aluno ou funcionário, **eu quero** poder fazer login no aplicativo, **para** acompanhar remotamente os robôs disponíveis.

**Cenário: Login bem-sucedido**
- **Dado que** o usuário possui credenciais válidas no sistema acadêmico
- **E** está na tela de login do aplicativo
- **Quando** inserir suas credenciais corretamente
- **E** clicar no botão de login
- **Então** o sistema deve autenticar o usuário e conceder acesso às funcionalidades do aplicativo

---

📜 **Autores:**
* **Priscila Cunha Vazquez**
* **Matheus Kenji Koga Dieguez**
* **Gustavo Rodrigues Santos**

**Revisão:** Gabriela Barbarán

📅 **Data de Revisão:** */*/2025