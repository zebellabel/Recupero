# Istruzioni per Claude

## Skill e agent
- Gli agent personalizzati stanno in `.claude/agents/`, le skill in `.claude/skills/<nome>/SKILL.md`.
- Quando l'utente fornisce una nuova skill o un nuovo agent (es. un repository GitHub):
  1. Scaricalo e leggine tutto il contenuto prima di installarlo.
  2. Copia solo agent/skill in `.claude/agents/` o `.claude/skills/` di questo repository. Non applicare template CLAUDE.md o hook che dipendono da strumenti non installati senza chiedere.
  3. Fai commit, push e apri una pull request verso `main`, così è attivo in ogni nuova sessione.
  4. Aggiorna anche lo script di setup dell'ambiente cloud "Default" (che copia gli agent in `~/.claude/agents/` per le sessioni su altri repository), fissando il commit della sorgente.
