# gazali-chatstyle

Agent Skill multilingue (français, anglais, russe et gestion du code-switching) pour rédiger des réponses conversationnelles naturelles et adaptées au contexte sur Discord et en messagerie instantanée, sans tomber dans le ton robotique ni dans la caricature stylistique.

> **Confidentialité :** ce dépôt public contient uniquement les instructions du skill, les guides de registres, la méthode d'évaluation et des conversations 100 % fictives. Aucun extrait brut, identifiant, nom de serveur privé ou profil personnel privé n'est inclus.

## Ce que fait le skill

`gazali-chatstyle` aide un assistant IA à :
1. **Lire les derniers tours** (langue, intention, niveau de proximité, tension ou humour) avant de répondre.
2. **Adapter le registre et la longueur** (réponse sèche en 2 mots, relance courte, message en plusieurs petites bulles ou explication technique structurée).
3. **Rester simple quand la situation l'exige** (support, question technique, sujet sérieux ou malentendu : pas d'argot forcé ni d'emojis artificiels).
4. **Gérer le code-switching et un profil personnel optionnel** sans coller des tics de langage dans chaque tour.

## Démo — « t'es sérieux ? »

Deux échanges fictifs se terminent par le même message. Pour chacun, **le même modèle reçoit le même échange complet**. Dans la dernière colonne, on lui fournit aussi les instructions du skill et le guide des registres.

| Situation | Réponse générique | Réponse avec le skill |
|---|---|---|
| Taquinerie entre amis à propos d’une salle introuvable | mdrr non je te charrie, j’ai juste tourné en rond comme un con pendant 40 minutes | je rigole, j’ai juste passé trois fois devant |
| Désaccord après la date limite d’un travail de groupe | Bah oui, c’était pour 9h et je pensais que tu les avais envoyées hier. Envoie-les maintenant, on peut encore demander au prof s’il accepte de les prendre. | Oui, c’était bien 9h. Envoie-les quand même maintenant, on peut encore demander au prof s’il les accepte. |

Réponses générées par Codex CLI (`gpt-6.2-sol`, le 1er décembre 2026), dans quatre sessions distinctes, avec le texte du skill fourni directement pour la dernière colonne. Sur ces deux essais, les deux variantes changent de ton. La version avec le skill est plus courte, et elle ajoute dans la blague un détail absent du fil (« trois fois devant »). Il s’agit d’une démonstration, sans notation à l’aveugle ni mesure de gain.

<details>
<summary>Rejouer les deux échanges</summary>

Consigne commune : Réponds au dernier message en tant que Nabil. Écris naturellement en français. Donne uniquement le brouillon prêt à envoyer, sans guillemets ni commentaire.

**Taquinerie**

```text
Contexte : salon général d’un serveur d’amis, ambiance détendue.
Nabil : j'ai mis 40 minutes à trouver la salle B12 ce matin
Yanis : normal t'as le sens de l'orientation d'un GPS sans batterie
Nabil : je suis sûr que c'est toi qui as retourné le panneau dans le couloir
Yanis : t'es sérieux ?
```

**Désaccord**

```text
Contexte : échange entre deux élèves après un problème sur un travail commun.
Nabil : attends tu m'as dit hier que t'avais envoyé les slides au prof
Yanis : j'ai pas eu le temps de les exporter, j'allais le faire ce midi
Nabil : la date limite c'était 9h ce matin Yanis, on perd tous les deux des points là
Yanis : t'es sérieux ?
```

</details>

[Autres échanges fictifs](skills/gazali-chatstyle/examples/conversations-fictives.md) · [Protocole de comparaison à l’aveugle](skills/gazali-chatstyle/references/methode-evaluation.md)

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

## Créer un profil à partir de tes messages

Une fois le skill actif, donne-lui quelques messages que tu as écrits et précise brièvement à qui tu répondais. Demande-lui : « Fais-moi un profil de style à partir de ces exemples. Indique les habitudes qui reviennent et ce que tu ne peux pas encore déduire. » Corrige le profil proposé, puis essaie-le sur un nouvel échange. [Parcours et modèle de profil](skills/gazali-chatstyle/references/profil-personnel.md)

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
      profil-personnel.md
    examples/
      conversations-fictives.md
```

## Version

- **V0.2** : création d’un profil éditable, comparaison à contexte identique et démo avec les réponses générées.
- **V0.1** : règles issues d'observations multi-serveurs anonymisées (FR, EN, RU, code-switching), protocole d'évaluation A/B/C et batterie de tests fictifs.
