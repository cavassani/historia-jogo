````markdown
# Decisões Técnicas e Design

Esta seção consolida as decisões que moldaram a jogabilidade e a implementação técnica.

## 1. Pixel Art vs. HD
**Decisão:** Manter a estética **Pixel Art 8-bit**.
**Justificativa:** Reforça a sensação de que o herói e o mundo operam com tecnologia "em ruínas". É um limite artístico intencional que eleva o senso de nostalgia e desafio de jogabilidade.

## 2. Sistemas de Combate
**Decisão:** Combinação de sistemas de *Action RPG* (RPG de Ação) em vez de um *hack-and-slash* puro.
**Justificativa:** Isso permite que o combate seja mais taticamente profundo. O jogador não pode vencer apenas pela força bruta; ele deve usar a inteligência (CON) e o conhecimento dos arcanos tecnológicos do mundo.

## 3. Gestão de Conteúdo (Content Pipeline)
**Decisão:** Implementar um sistema de módulos de fase e NPCs semi-independentes.
**Justificativa:** Facilita a expansão futura. Em vez de reescrever o jogo, novos conteúdos (novos biomas, novos chefes, novas tecnologias) podem ser anexados ao motor central, mantendo a coerência.

## 4. Gerenciamento de Estado (State Management)
**Decisão:** Usar um sistema de *event bus* ou *event dispatcher*.
**Justificativa:** Um jogo com tantas interações complexas (combate, progressão, *lore*, automações) exige que diferentes sistemas possam se comunicar sem acoplamento direto, tornando o código mais limpo e fácil de escalar.
````