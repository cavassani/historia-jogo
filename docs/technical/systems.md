````markdown
# Sistemas e Subsistemas

Detalha os componentes funcionais internos do jogo.

## 1. Sistema de Combate (Combat System)
*   **Detecção de Colisão:** Deve ser robusta para diferenciar ataques de *crowd control* e ataques a distância.
*   **Hit Detection:** Utilizar animações e *hitboxes* bem definidas para garantir que o dano seja visualmente satisfatório e consistente com a ficha de atributos.
*   **Interação:** Implementar *grazing damage* (dano menor por roçar), incentivando o combate próximo.

## 2. Sistema de Progressão (Leveling System)
*   **EXP Curva:** A curva de EXP deve ser desafiadora no início, mas recompensadora.
*   **Atributos:** Os pontos distribuíveis (VIG, FOR, AGI, CON) devem ter efeitos quantificáveis e imediatos, proporcionando a sensação clara de poder crescer.
*   **Mecânica de *Limit Break*:** Poder especial que pode ser ativado temporariamente com um atributo específico alto (ex: se AGI estiver alto, desbloqueia um modo de combate ultra-rápido por 10 segundos).

## 3. Sistema de Descoberta (Lore & Environment)
*   **Registros:** Itens colecionáveis em forma de dados ou páginas de diário que, ao serem lidos, desbloqueiam *lore* (conteúdo de história) e ocasionalmente pistas sobre a localização de artefatos.
*   **Mapa Dinâmico:** O mapa deve ser revelado gradualmente. Áreas de alta periculosidade (ex: o domínio dos Guardiões) podem ser visualmente mais opressoras e limitadas.
````