## 📌 Modelagem de Software

A modelagem de software deste projeto foi elaborada com foco na interação entre o **usuário do aplicativo**, o **usuário robô** e os principais componentes do sistema. O objetivo é garantir acessibilidade, eficiência e confiabilidade no uso do sistema de cão-guia robótico para pessoas com deficiência visual.

---

### 👨‍🔧 Diagrama de Casos de Uso

O diagrama de casos de uso mostra as principais funcionalidades acessadas tanto pelo usuário do aplicativo quanto pelo usuário robô.

![Casos de Uso](./WhatsApp%20Image%202025-05-06%20at%2019.29.57.jpeg)

- **Usuário Aplicativo**: realiza login, acompanha a localização e o status dos robôs.
- **Usuário Robô**: seleciona o destino, confirma chegada e solicita troca de modelo de voz.

---

### 🛠️ Diagrama de Classes

O diagrama de classes detalha a estrutura das principais entidades do sistema e como elas se relacionam.

![Diagrama de Classes](./WhatsApp%20Image%202025-05-06%20at%2019.30.44.jpeg)

- **Conta**: contém dados do usuário e acompanha os robôs.
- **Robô**: centraliza o status e se comunica com sensores, voz e trajetória.
- **Sensores**: fornecem informações como localização, velocidade e nível da bateria.
- **Troca de Voz** e **Trajetória**: são funcionalidades auxiliares diretamente ligadas ao robô.

---

### 🤖 Diagrama de Contexto

O diagrama de contexto apresenta uma visão geral do sistema, destacando a troca de informações entre os componentes principais.

![Diagrama de Contexto](./WhatsApp%20Image%202025-05-06%20at%2019.30.34.jpeg)

- O **Aplicativo** interage com o sistema fornecendo login, além de acompanhar localização e status dos robôs.
- O **Display do Robô** permite seleção de destino, voz, e fornece informações sobre localização, trajetória e bateria.
- Os **Sensores** enviam dados essenciais para o funcionamento contínuo e autônomo do robô.
