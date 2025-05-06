## 📌 Modelagem de Software

A modelagem de software é uma etapa essencial no desenvolvimento de sistemas, pois permite planejar, estruturar e visualizar como os componentes do projeto irão interagir. A seguir, apresentamos os principais diagramas desenvolvidos para o **Sistema de Cão-Guia para Pessoas com Deficiência Visual** 🦮🧑‍🦯📱🤖.

---

### 🧩 Diagrama de Casos de Uso

Este diagrama mostra **como os usuários interagem com o sistema**, destacando as funcionalidades disponíveis para dois perfis principais:

👤 **Usuário Aplicativo**  
- Realiza login 🔐  
- Acompanha a localização dos robôs 📍  
- Verifica o status dos robôs ⚙️

🤖 **Usuário Robô**  
- Seleciona o destino 📌  
- Solicita troca do modelo de voz 🔊  
- Confirma chegada ao destino ✅

🔽 Veja o diagrama:

![Casos de Uso](https://github.com/user-attachments/assets/bc2634ce-c1f3-4cca-b62d-e19b47a4953a))

---

### 🧱 Diagrama de Classes

O diagrama de classes detalha a **estrutura lógica do sistema**, incluindo entidades como `Conta`, `Robô`, `Sensores`, `Trajetória` e `Troca de Voz`. Ele exibe os atributos principais e os relacionamentos entre essas classes.

🔍 Destaques:
- A classe `Conta` armazena dados do usuário como RA, e-mail e senha.
- A classe `Robô` recebe informações dos sensores e calcula a trajetória.
- `Trajetória` define o ponto de partida e o destino.
- `Sensores` informam localização, velocidade e nível de bateria do robô.
- A classe `Troca de Voz` permite alternar entre diferentes modelos de fala.

🧠 Este diagrama orienta a implementação de forma clara e modular.

🔽 Veja o diagrama:

![Diagrama de Classes](https://github.com/user-attachments/assets/520f4ab9-db43-45fd-89d4-dee93708db9f)

---

### 🌐 Diagrama de Contexto

O diagrama de contexto oferece uma **visão macro do sistema**, mostrando como os elementos se conectam e se comunicam entre si.

📌 Componentes principais:
- **Sistema Central**: Responsável por integrar e processar as informações.
- **Aplicativo**: Interface com o usuário para login, status e localização dos robôs.
- **Sensores**: Enviam dados como posição, bateria e velocidade.
- **Display do Robô**: Mostra informações relevantes e recebe comandos como destino e troca de voz.

🔄 Este diagrama evidencia a troca de informações entre os componentes para garantir a funcionalidade e acessibilidade do sistema.

🔽 Veja o diagrama:

![Diagrama de Contexto](https://github.com/user-attachments/assets/4fafbc58-1e71-475d-9143-4f8e77f19964)



