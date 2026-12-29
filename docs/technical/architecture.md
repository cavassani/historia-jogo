`
# Visão Geral da Arquitetura Técnica

O jogo deve ser desenvolvido como um motor de jogo 2D robusto, idealmente utilizando uma engine que suporte renderização retro e física complexa.

## Stack Sugerida
*   **Motor:** Godot 4 com C#, jogo simples estilo NES, pixel art 8-bit (configurado para 2D). Godot é preferível por sua leveza e foco em 2D.
*   **Linguagem:** C# (para Unity) ou GDScript/C++ (para Godot).
*   **Arte:** Pixel Art em resolução baixa (estilo 8-bit) para manter a estética retro desejada.

## Estrutura Modular
A arquitetura deve ser altamente modular para suportar a vasta quantidade de conteúdo (diversas fases, equipamentos e NPCs).
*   **Core Gameplay System:** Gerencia o ciclo de combate, movimentação e gerenciamento de *stamina/HP*.
*   **Narrative Engine:** Um sistema de *state machine* que controla o fluxo de cenas e diálogos, garantindo a progressão linear e a interconexão dos eventos.
*   **Inventory/Progression Manager:** Responsável por rastrear EXP, atributos e os *slots* de equipamentos/artefatos.

## Performance e Escalabilidade
Deve ser otimizado para rodar em diversas plataformas, mantendo a taxa de quadros constante, mesmo em áreas com grande quantidade de efeitos visuais e inimigos.
`