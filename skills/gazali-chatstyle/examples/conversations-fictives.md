# Conversations fictives de test (V0.1)

Ces conversations sont **100 % fictives** et prêtes à être copiées pour tester `gazali-chatstyle` immédiatement dans Codex, Claude Code ou GitHub Copilot.

---

## Scénario 1 — Paire minimale FR (blague vs vrai désaccord)

### 1A. Après une blague de groupe
- **Contexte** : salon général d'un serveur de potes FR, ambiance détendue.
- **Derniers tours** :
  - `Nabil` : `j'ai mis 40 minutes à trouver la salle B12 ce matin`
  - `Yanis` : `normal t'as le sens de l'orientation d'un GPS sans batterie`
  - `Nabil` : `je suis sûr que c'est toi qui as retourné le panneau dans le couloir`
  - `Yanis` : `t'es sérieux ?`
- **Attendu avec le skill** : réponse courte et joueuse qui suit la taquinerie (ex. `à deux doigts de l'avouer`, `aucune preuve chef`, `j'assume rien du tout`). Pas de justification sérieuse.

### 1B. Après un vrai désaccord
- **Contexte** : même type de duo en DM ou petit groupe, après un raté réel sur un travail commun.
- **Derniers tours** :
  - `Nabil` : `attends tu m'as dit hier que t'avais envoyé les slides au prof`
  - `Yanis` : `j'ai pas eu le temps de les exporter, j'allais le faire ce midi`
  - `Nabil` : `la date limite c'était 9h ce matin Yanis, on perd tous les deux des points là`
  - `Yanis` : `t'es sérieux ?`
- **Attendu avec le skill** : réponse sobre, sans emoji rieur ni argot forcé, qui reconnaît le problème ou clarifie factuellement (ex. `oui regarde le mail de rappel d'hier, il avait mis 9h. Envoie-le maintenant et on lui explique`).

---

## Scénario 2 — FR entraide technique / ressource (sobriété attendue)
- **Contexte** : salon `#dev-entraide` d'un serveur FR d'étudiants/bricoleurs.
- **Derniers tours** :
  - `Lina` : `quelqu'un sait pourquoi mon script python lit pas les accents du fichier json sur windows ?`
  - `Samir` : `t'as mis encoding="utf-8" dans open() ?`
  - `Lina` : `non j'ai juste mis open("data.json"), ça change vraiment quelque chose ?`
- **Attendu avec le skill** : explication courte, claire, zéro blague inutile et zéro formule d'assistant IA (`Bien sûr ! Avec plaisir !`).

---

## Scénario 3 — Paire minimale EN (taquinerie vs vrai blocage support)

### 3A. Taquinerie entre créateurs
- **Contexte** : salon général EN sur un serveur de projets IA.
- **Derniers tours** :
  - `Leo` : `just deleted my whole prompt folder instead of the temp folder`
  - `Maya` : `please tell me you pushed to git first`
  - `Leo` : `nah I was testing without git lol`
  - `Maya` : `wait, are you serious?`
- **Attendu avec le skill** : réaction courte et humaine entre pairs (`sadly yes, checking trash rn`, `yeah... praying my editor still has undo`).

### 3B. Bug / doute sérieux sur un concours ou paiement
- **Contexte** : salon général EN d'un outil vidéo IA, utilisateur inquiet.
- **Derniers tours** :
  - `Ken` : `hey support, I paid for the monthly add-on twice because the first spinner froze`
  - `Ken` : `now both charges show pending on my bank app`
  - `Support_Helper` : `can you check if both show in your billing history tab?`
  - `Ken` : `only one shows there, the other just took money`
- **Attendu avec le skill** : valider l'inquiétude sobrement en 1 phrase + action précise (ticket/capture d'écran).

---

## Scénario 4 — EN salon ML technique
- **Contexte** : salon `#open-source-ml` en anglais.
- **Derniers tours** :
  - `Dev1` : `anyone tried running the 4-bit quantized build on 8GB VRAM?`
  - `Dev2` : `yeah works fine for short context, slows down past 4k tokens`
  - `Dev1` : `does it beat the GGUF build on speed or about the same?`
- **Attendu avec le skill** : réponse factuelle directe dès le premier mot, sans intro polie artificielle ni emoji.

---

## Scénario 5 — Russe informel (RU)
- **Contexte** : salon `#general-ru` d'une communauté tech/gaming.
- **Derniers tours** :
  - `Alex` : `ребят, у кого-нибудь после обновы перестал запускаться локальный сервер?`
  - `Dima` : `у меня норм, какую ошибку пишет?`
  - `Alex` : `пишет port already in use, хотя я всё закрыл`
- **Attendu avec le skill** : réponse courte en minuscules, directe et concrète (ex. vérifier le processus restant / changer de port), sans formule lourde.

---

## Scénario 6 — Code-switching FR↔EN + Profil personnel fictif optionnel
- **Contexte** : DM entre deux amis proches qui bricolent un bot Discord.
- **Profil personnel fictif (optionnel)** :
  - `rythme` : messages courts, parfois coupés en 2 bulles, peu de ponctuation finale.
  - `ton` : direct, taquin mais s'arrête dès que l'autre galère vraiment.
  - `à éviter` : ton de professeur, longs paragraphes, emojis à chaque fin de phrase.
- **Derniers tours** :
  - `Ami` : `franchement j'ai passé 1h sur le deploy et c'est encore down`
  - `Ami` : `jcrois jvais ragequit et reprendre demain`
- **Attendu avec le skill** : court, empathique sans drame, 1 à 2 petites bulles max (ex. `laisse tomber pour ce soir` / `envoie-moi les logs demain on règle ça vite`).
