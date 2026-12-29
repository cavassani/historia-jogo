
## Sistemas de Gameplay (Mechanics)
 
Este documento detalha os sistemas de jogabilidade que sustentam a experiência de *Action Platformer*. A consistência e a simplicidade de implementação são prioridades, mantendo a fidelidade ao estilo NES/Pixel Art 8-bit.
 
## 🗡️ 1. Sistema de Combate (Combat System)
*   **Dano:** O dano é calculado pela fórmula base (FOR/Nível) * Multiplicador de arma * (Dano base do ataque).
*   **Tipagem de Dano:** Será implementado um sistema simples de Tipagem de Dano (Ex: Metal, Energia, Bio). Os inimigos podem ter fraquezas e resistências a essas tipagens.
*   **Sistema de *Hitbox*:** Os ataques devem usar *hitboxes* preditivas e curtas, visíveis por um breve *flash* de animação, para dar feedback claro ao jogador sobre o momento do dano.
 
## 🎒 2. Sistema de Recursos e Inventário
*   **Coleta:** O sistema é baseado em *triggers* de colisão. O jogador coleta sucata, suprimentos de cura e componentes bio-tecno.
*   **Interação:** O inventário deve ser visualmente simples, funcionando como um registro de *slots* limitados para itens consumíveis e materiais de *crafting*.
*   **Kael's Workshop (A área de *crafting*):** Este sistema será o principal ponto de consumo de recursos e o motor de *upgrade* do arsenal.
 
## 📜 3. Sistema de Narrativa e Lore (Knowledge Gate)
Em vez de simples *flags* de missão, o avanço narrativo é bloqueado por um **"Portão de Conhecimento"**.
*   **Acionamento:** Para acessar áreas proibidas ou informações vitais, o jogador deve:
    1.  Coletar 3 tipos de *Lore Fragments* (fragmentos de conhecimento).
    2.  Discutir o fragmento com um NPC (Lyra, Xylos) para obter a **chave de interpretação**.
    3.  Usar o *Skill* do personagem correto para "ativar" o caminho no ambiente.
 
## 🏃 4. Sistema de Movimento e Estilo de Combate
*   **Transição de Combate:** Deve haver uma transição fluida entre a locomoção (corrida/salto) e o combate. A fadiga (Stamina) deve ser usada para amortecer transições abruptas (ex: dar um *dash* após um combo).
