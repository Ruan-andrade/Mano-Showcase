<!-- 
DICA: Adicione no repositório a mesma imagem do banner do LinkedIn com o nome 'banner.png' 
e algumas capturas de tela do app.
-->

<div align="center">
  <img src="banner.png" alt="MANO Banner" width="100%">
  <br><br>
  
  <h1>🧠 MANO - Copiloto de Produtividade (PWA)</h1>
  
  <p><strong>Desenvolvido com foco em Neurocompatibilidade e Performance</strong></p>

  <!-- Badges -->
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Vite-B73BFE?style=for-the-badge&logo=vite&logoColor=FFD62E" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" />
  <img src="https://img.shields.io/badge/firebase-ffca28?style=for-the-badge&logo=firebase&logoColor=black" />
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white" />
  
  <br><br>
  <a href="https://mano.app.br"><b>Acessar o App Ao Vivo (mano.app.br)</b></a>
</div>

<hr>

## 🔒 Aviso sobre o Código-Fonte
**Este é um repositório de Vitrine (Showcase).**
O MANO é um produto comercial (SaaS) proprietário em plena operação. Por questões de Propriedade Intelectual e segurança de negócios, o código-fonte deste projeto é mantido em um **repositório privado**. 

Este README serve como documentação da arquitetura, das decisões técnicas e da stack utilizada no desenvolvimento do produto, demonstrando a capacidade de engenharia de software aplicada no projeto.

---

## 🎯 O Problema & A Solução
Aplicativos de foco tradicionais exigem configurações exaustivas e não se adaptam à forma como a mente humana realmente funciona — especialmente para pessoas com TDAH (Transtorno de Déficit de Atenção com Hiperatividade) ou rotinas de alta sobrecarga.

O **MANO** foi projetado para ser um "Copiloto Online". Ele não dita regras; ele entende o nível de *Bateria Mental* do usuário e adapta as recomendações de foco e descanso. 

---

## 🏗️ Arquitetura e Stack Tecnológica
A arquitetura foi desenhada para garantir máxima performance, carregamento instantâneo (PWA) e escalabilidade, utilizando uma abordagem **AI-Augmented Development** (desenvolvimento acelerado e otimizado com IA).

### Front-end
* **React.js + Vite:** Escolhidos pela velocidade de build e ecossistema robusto.
* **Tailwind CSS:** Para estilização utilitária, garantindo um "Dark Mode" premium nativo e design responsivo fluido (Glassmorphism).
* **PWA (Progressive Web App):** Configurado para instalação direta no dispositivo (iOS e Android), operando quase como um aplicativo nativo.

### Back-end & Infraestrutura (BaaS / Cloud)
* **Firebase Authentication:** Gestão segura de usuários, sessões e proteção de rotas.
* **Firebase Firestore (NoSQL):** Banco de dados em tempo real para sincronização de estados de foco e métricas do usuário.
* **Google Cloud Platform (GCP) & Firebase Hosting:** Infraestrutura de deploy contínuo, garantindo alta disponibilidade e latência mínima.

---

## ⚡ Principais Desafios Técnicos Superados

### 1. Timers Assíncronos em Background (PWA)
* **O Desafio:** Em dispositivos móveis (especialmente iOS), navegadores pausam processos quando a aba ou o PWA ficam em segundo plano para economizar bateria, quebrando o "Timer de Foco".
* **A Solução:** Implementei a gestão do estado do timer baseada em *Timestamps* absolutos salvos em cache/banco em vez de depender apenas do relógio do DOM (setInterval). Quando o usuário reabre o app, o sistema recalcula o delta de tempo, garantindo 100% de precisão.

### 2. Autenticação Cross-Domain no Safari (iOS ITP)
* **O Desafio:** O *Intelligent Tracking Prevention (ITP)* da Apple bloqueia cookies de terceiros, fazendo com que o login social via Firebase quebrasse ao retornar do redirecionamento no PWA.
* **A Solução:** Modificação na arquitetura de DNS. Configurei CNAMEs para que o `authDomain` do Firebase operasse sob o domínio principal (`mano.app.br`), transformando os cookies de autenticação em *First-Party Cookies* e resolvendo o bloqueio nativo do Safari.

### 3. Split-Screen Dinâmica (Desktop vs Mobile)
* **O Desafio:** Manter uma interface atraente de login e responsiva.
* **A Solução:** Uso avançado de CSS Grid e Flexbox com Tailwind para renderizar um layout *Split-Screen* em desktops, que colapsa de forma elegante para um *Card Modal* focado em conversão nos dispositivos móveis.

---

## 👨‍💻 Sobre o Autor
**Ruan Andrade** - Desenvolvedor Full Stack
Focado em entregar produtos que resolvem problemas reais aliando código limpo, infraestrutura sólida e design de ponta. 

[LinkedIn](https://www.linkedin.com/in/ruan-andradesantana/) • [Portfólio](https://mano.app.br)
