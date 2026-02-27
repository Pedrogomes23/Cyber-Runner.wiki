⚡ Cyber Runner: High Speed, Low Power

>*O sucessor espiritual do "Jogo do Dinossauro", mas com a estética do futuro e foco total em economia de bateria.

O Cyber Runner é um runner infinito minimalista que roda direto no seu navegador. Inspirado na simplicidade do clássico jogo do Chrome, nossa versão traz uma atmosfera Cyberpunk otimizada para quem quer jogar sem se preocupar com a porcentagem da bateria.

---

 📑 Navegação da Wiki

1. [Mecânicas de Jogo](Mecanicas-de-Jogo) - Como jogar e pontuar.
2. [Engenharia de Bateria](Economia-de-Energia) - Por que somos tão leves?
3. [Guia de Desenvolvimento](Contribuir) - Ajude a otimizar o código.



 🎯 Proposta de Valor
Diferente de jogos complexos, o Cyber Runner usa **zero WebGL**. Ele foi construído para ser o jogo mais leve da sua aba de favoritos, garantindo diversão mesmo quando você está nos últimos **5% de carga**.

 🕹️ Mecânicas e Controles

O Cyber Runner segue a filosofia "Easy to learn, hard to master". Se você já jogou o jogo do dinossauro do Chrome, já sabe 90% do que precisa.

 🎮 Como Jogar
O objetivo é simples: corra o mais longe possível desviando dos obstáculos tecnológicos.

* Pular: Use para desviar de barreiras no chão e drones rasteiros.
* Pontuação: Diferente de outros jogos onde o tempo dá pontos, aqui a sua pontuação aumenta **cada vez que você supera um obstáculo com sucesso**. 
* Dica: Pular no momento certo é a chave para o recorde!



 ⌨️ Comandos (Teclado)
O objetivo é pular os obstáculos que surgem no caminho. Diferente de outros jogos, sua pontuação aumenta cada vez que você pula e consegue passar por um obstáculo com sucesso.

No Teclado:

Para pular, pressione a Barra de Espaço.

Para pausar ou despausar o jogo, pressione a tecla P.

No Mouse ou Touch:

Para pular, basta dar um Clique em qualquer lugar da tela.

Para pausar ou retomar a partida, use o Clique no ícone de pause localizado no canto da tela.

🖱️ Comandos (Mouse/Touch)
Para garantir acessibilidade total, você pode jogar usando apenas o mouse ou a tela touch:
* Clique na tela: Pular.
* Clique no Ícone de Pause (Canto Superior Esquerdo): Pausar e retomar a partida.


 🚫 Obstáculos
Barreiras de Neon: Obstáculos estáticos no solo.
Drones Sentinelas: Obstáculos aéreos que exigem pulos curtos ou precisos.

 🔋 Por que economizamos tanta bateria?

Nossa startup focou em três pilares para garantir que o Cyber Runner seja o jogo mais eficiente do mercado:

1.  Cálculo de Colisão Simples: Usamos a técnica de *AABB (Axis-Aligned Bounding Box)* simplificada. Isso exige menos processamento matemático da CPU por frame.
2.  Lógica Baseada em Eventos: O sistema de pontuação só é processado no momento exato em que o player ultrapassa a coordenada X do obstáculo.
3.  Gráficos Vetoriais: Renderizamos formas geométricas puras via código, evitando o carregamento e processamento de texturas pesadas na memória RAM.

> Status: Testes internos mostram que o Cyber Runner consome 85% menos CPU que um vídeo do YouTube em 1080p.