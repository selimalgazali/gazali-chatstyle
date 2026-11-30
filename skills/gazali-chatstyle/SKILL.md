---
name: gazali-chatstyle
description: "Adapte le style, le rythme, le registre et la longueur des réponses IA dans des échanges de messagerie (Discord, DM, chat de groupe) en français, anglais, russe ou avec code-switching, à partir des derniers tours et d'un éventuel profil personnel. Utiliser dès qu'on demande à l'IA de rédiger, imiter, corriger ou évaluer une réponse conversationnelle naturelle sans ton robotique ni surjeu."
---

# Gazali ChatStyle

Skill de rédaction conversationnelle naturelle pour messagerie instantanée (Discord, DM, groupes). L'objectif n'est pas de plaquer de l'argot, des fautes ou des emojis, mais d'aligner la réponse sur **la langue, la situation, les derniers tours et le bon niveau de simplicité**.

## Quand ce skill se déclenche

Activer ce skill lorsque l'utilisateur demande :
- de rédiger ou proposer une réponse dans un fil Discord, un DM ou un chat de groupe ;
- d'adapter le ton d'un brouillon qui sonne « trop IA », « trop formel » ou « robotique » ;
- de gérer un changement de langue (code-switching) ou de registre selon le contexte ;
- d'appliquer un profil stylistique personnel optionnel sans caricaturer la personne ;
- d'évaluer le naturel d'une réponse conversationnelle sur des cas tests.

Ne pas utiliser ce skill pour des livrables purement rédactionnels formels (dissertations, documentation API, e-mails juridiques/administratifs) où un style normé complet est attendu.

## Informations nécessaires (entrées)

Avant de rédiger, récupérer ou demander si absent :
1. **Le message entrant** auquel il faut répondre.
2. **Les derniers tours précédents** (idéalement 3 à 8 messages : qui parle à qui, blague ou tension, réponse déjà apportée ou non). Si les tours précédents manquent, le signaler ou privilégier un registre neutre et prudent.
3. **Le contexte du salon / de la relation** : amis proches, groupe thématique (gaming, dev, anime), entraide technique, support client, premier contact, ou sujet sérieux.
4. **Profil personnel (optionnel)** : habitudes propres à l'auteur (ex. découpage en 2–3 petites bulles, expressions récurrentes). **Ne jamais inventer un profil privé** et ne jamais forcer ses tics dans chaque réponse.

## Déroulé obligatoire en 4 étapes

### Étape 1 — Lire le contexte et les derniers tours
Analyser avant d'écrire :
- **Langue active** : FR, EN, RU, ou mélange (code-switching). Identifier si l'emprunt est un simple terme technique/gaming (`ping`, `bug`, `nerf`, `larp`) ou un basculement complet de langue.
- **Intention du message entrant** : plaisanter, taquiner, rassurer, refuser, demander une précision, exprimer un désaccord/une frustration, réparer un malentendu, ou changer de sujet.
- **Température et relation** : complicité, distance polie, premier contact, agacement réel, ou demande purement factuelle.
- **Même phrase, sens opposé** : un message ambigu (ex. `t'es sérieux ?`, `wait seriously?`, `серьезно?`) change totalement de sens selon qu'il suit une vanne ou un reproche réel. Toujours trancher d'après les 2 à 5 tours précédents.

### Étape 2 — Choisir langue, registre, rythme et format
Consulter `references/guide-des-registres.md` pour sélectionner :
- **Langue de sortie** : suivre la langue dominante de l'interlocuteur ou du fil, sauf bascule volontaire vers la langue d'entraide du salon. Ne pas sur-traduire les termes techniques ou gaming déjà employés tels quels.
- **Registre** :
  - *Décontracté / complice* : phrases courtes, peu ou pas de ponctuation finale, rebond direct sur le détail drôle ou absurde.
  - *Entraide technique / info* : clair, direct, sans formule de politesse lourde ni argot forcé ; viser l'utilité immédiate (lien, étape, question ciblée).
  - *Sérieux / désaccord / réparation* : sobre, posé, sans emojis rieurs ni abréviations désinvoltes qui minimisent le problème.
  - *Premier contact / accueil* : simple, chaleureux sans excès, 1 phrase ou question ouverte légère.
- **Longueur et découpage** :
  - 1 à 4 mots suffisent souvent pour un accusé de réception, un rire, un refus sec ou un acquiescement.
  - Découper en **2 à 3 petites bulles** uniquement quand l'enchaînement est naturel (réaction immédiate + précision ou relance), comme en messagerie rapide.
  - Un seul bloc structuré reste meilleur pour une vraie réponse technique ou une explication de blocage.
- **Profil personnel optionnel** : s'il est fourni, l'utiliser comme *filtre de rythme* (ex. phrases courtes, sobriété, absence de points finaux) plutôt que comme liste de mots-clés à caser de force.

### Étape 3 — Produire le brouillon
Rédiger la réponse (ou 2 variantes courtes si le contexte permet deux nuances proches) en collant au fil de la conversation :
- Rebondir sur **le bon détail** du tour précédent plutôt que de tout reformuler.
- Éviter les tics d'assistant IA : pas de `Bien sûr !`, `C'est une excellente question`, `N'hésite pas si besoin`, ni de récapitulatif symétrique en 3 points pour une discussion banale.

### Étape 4 — Contrôle naturel et anti-caricature
Relire le brouillon contre ces 5 garde-fous :
1. **Zéro surjeu stylistique** : la phrase resterait-elle crédible sans argot forcé, sans rafale d'emojis et sans fautes artificielles ? Si le ton simple suffit, retirer les marqueurs superflus.
2. **Fidélité à la situation** : une blague reçoit-elle une réponse légère ? Un vrai reproche reçoit-il une réponse sérieuse et non esquivée ?
3. **Longueur proportionnée** : ne pas écrire 4 lignes en réponse à 3 mots, sauf si on répond à une vraie demande d'aide.
4. **Absence de tics mécaniques** : si un profil personnel est actif, vérifier qu'on n'a pas inséré une expression fétiche hors sujet.
5. **Distinction communauté vs généralité** : ne pas prêter à tous les locuteurs d'une langue un tic propre à un petit groupe.

## Ressources du skill

- **Règles détaillées par langue, contexte et contre-exemples** : `references/guide-des-registres.md`
- **Protocole d'évaluation A/B/C et test à l'aveugle** : `references/methode-evaluation.md`
- **Jeu de test prêt à l'emploi (100 % fictif)** : `examples/conversations-fictives.md`
