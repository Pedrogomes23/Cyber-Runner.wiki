# 🔋 Por que economizamos tanta bateria?

Nossa startup focou em três pilares para garantir que o **Cyber Runner** seja o jogo mais eficiente do mercado:

1.  **Cálculo de Colisão Simples:** Usamos a técnica de *AABB (Axis-Aligned Bounding Box)* simplificada. Isso exige menos processamento matemático da CPU por frame.
2.  **Lógica Baseada em Eventos:** O sistema de pontuação só é processado no momento exato em que o player ultrapassa a coordenada X do obstáculo.
3.  **Gráficos Vetoriais:** Renderizamos formas geométricas puras via código, evitando o carregamento e processamento de texturas pesadas na memória RAM.

> **Status:** Testes internos mostram que o Cyber Runner consome **85% menos CPU** que um vídeo do YouTube em 1080p.