# gazali-chatstyle

Agent Skill multilingue (français, anglais, russe et gestion du code-switching) pour rédiger des réponses conversationnelles naturelles et adaptées au contexte sur Discord et en messagerie instantanée, sans tomber dans le ton robotique ni dans la caricature stylistique.

> **Confidentialité :** ce dépôt public contient uniquement les instructions du skill, les guides de registres, la méthode d'évaluation et des conversations 100 % fictives. Aucun extrait brut, identifiant, nom de serveur privé ou profil personnel privé n'est inclus.

## Ce que fait le skill

`gazali-chatstyle` aide un assistant IA à :
1. **Lire les derniers tours** (langue, intention, niveau de proximité, tension ou humour) avant de répondre.
2. **Adapter le registre et la longueur** (réponse sèche en 2 mots, relance courte, message en plusieurs petites bulles ou explication technique structurée).
3. **Rester simple quand la situation l'exige** (support, question technique, sujet sérieux ou malentendu : pas d'argot forcé ni d'emojis artificiels).
4. **Gérer le code-switching et un profil personnel optionnel** sans coller des tics de langage dans chaque tour.

## Tester tout de suite avec les exemples fictifs

Ouvrez [`skills/gazali-chatstyle/examples/conversations-fictives.md`](skills/gazali-chatstyle/examples/conversations-fictives.md) et passez l'un des scénarios à votre assistant avec le skill actif (ou en lisant `skills/gazali-chatstyle/SKILL.md`), par exemple la paire minimale sur `"t'es sérieux ?"` après une blague vs après un vrai désaccord.

Pour évaluer la progression face à un prompt générique (`A` vs `B` vs `C`), suivez [`skills/gazali-chatstyle/references/methode-evaluation.md`](skills/gazali-chatstyle/references/methode-evaluation.md).

## Installation

### 1. Via le CLI `skills` (recommandé)

D'après la [documentation officielle `vercel-labs/skills`](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) :

```bash
# Lister les skills disponibles dans le dépôt
npx skills add selimalgazali/gazali-chatstyle --list

# Installer dans le projet courant pour Codex, Claude Code et GitHub Copilot
npx skills add selimalgazali/gazali-chatstyle --skill gazali-chatstyle -a codex -a claude-code -a github-copilot

# Installation non interactive / globale (-g)
npx skills add selimalgazali/gazali-chatstyle --skill gazali-chatstyle -g -a codex -a claude-code -a github-copilot -y
```

Pour tester depuis un clone local avant publication :

```bash
npx skills add ./gazali-chatstyle --skill gazali-chatstyle -a codex -a claude-code -a github-copilot -y
```

### 2. Installation manuelle

Copiez le dossier `skills/gazali-chatstyle/` dans le répertoire attendu par votre assistant (documentation [`vercel-labs/skills` — Supported Agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)) :

| Assistant | Chemin projet | Chemin global |
|---|---|---|
| **Codex** | `.agents/skills/gazali-chatstyle/` | `~/.agents/skills/gazali-chatstyle/` (ou `~/.codex/skills/gazali-chatstyle/`) |
| **Claude Code** | `.claude/skills/gazali-chatstyle/` | `~/.claude/skills/gazali-chatstyle/` |
| **GitHub Copilot** | `.agents/skills/gazali-chatstyle/` (ou `.github/skills/gazali-chatstyle/`) | `~/.copilot/skills/gazali-chatstyle/` |

## Structure du dépôt

```text
README.md
.gitignore
skills/
  gazali-chatstyle/
    SKILL.md
    references/
      guide-des-registres.md
      methode-evaluation.md
    examples/
      conversations-fictives.md
```

## Version

- **V0.1** : règles issues d'observations multi-serveurs anonymisées (FR, EN, RU, code-switching), protocole d'évaluation A/B/C et batterie de tests fictifs.
