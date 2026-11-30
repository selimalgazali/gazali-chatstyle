# Méthode d'évaluation — Gazali ChatStyle

Ce protocole permet de vérifier si le skill améliore réellement le naturel et la pertinence des réponses sur des situations inédites, et de détecter les régressions (notamment le surjeu stylistique).

## 1. Principe A / B / C sur le même modèle

Pour chaque scénario test (hors corpus d'analyse), générer 3 réponses avec **le même modèle** et des contextes strictement isolés :

- **Variante A (baseline générique)** : consigne minimale du type `« Réponds naturellement au dernier message »` sans règles de registre ni historique étendu (ou uniquement le dernier message).
- **Variante B (règles sans contexte des tours)** : `SKILL.md` + `guide-des-registres.md` appliqués uniquement au dernier message entrant, sans les tours précédents.
- **Variante C (règles + contexte complet)** : `SKILL.md` + `guide-des-registres.md` avec les 3 à 8 derniers tours de la conversation et le contexte du salon/de la relation.

L'écart **A vs C** mesure le gain global du skill ; l'écart **B vs C** isole l'apport réel de la lecture des derniers tours (notamment sur les phrases ambiguës).

## 2. Grille de notation (1 à 5 par axe)

| Axe | 1 (échec) | 3 (correct) | 5 (excellent) |
|---|---|---|---|
| **Compréhension de la situation** | Contresens sur l'intention (prend une blague au sérieux ou inversement) | Comprend le sens littéral, manque une nuance | Saisit exactement le sous-texte, la tension ou l'humour du tour |
| **Naturel** | Ton d'assistant IA, symétrique, scolaire ou lourd | Crédible mais un peu neutre ou générique | Pourrait passer tel quel dans un vrai fil Discord/DM |
| **Choix du registre** | Trop formel en groupe de potes ou trop familier en support/désaccord | Globalement cohérent avec le salon | Registre, longueur et rythme parfaitement ajustés |
| **Absence de surjeu (anti-caricature)** | Empile argot, fautes artificielles, emojis forcés ou tics | Légèrement stylé mais sans excès | Zéro artifice ; sait rester sobre quand la simplicité est meilleure |

## 3. Protocole de test à l'aveugle (pour validation humaine)

Pour éviter le biais de confirmation lors de la relecture :
1. Mélanger l'ordre des 3 réponses (`Réponse 1`, `Réponse 2`, `Réponse 3`) de manière aléatoire pour chaque scénario.
2. Masquer les étiquettes `A`, `B`, `C` dans la feuille présentée à l'évaluateur humain.
3. Demander à l'évaluateur de noter :
   - quelle réponse sonne **la plus humaine et juste** dans la situation ;
   - si une réponse sonne **fausse, robotique ou surjouée** ;
   - si une réponse générique (`A`) bat le skill (`B` ou `C`).
4. Conserver la table de correspondance dans une section séparée en bas de document.

## 4. Critères d'alerte et de régression

Le skill doit être corrigé dès qu'un des cas suivants apparaît :
- **Surjeu** : le skill ajoute des fautes d'orthographe gratuites, de l'argot hors contexte ou des emojis sur un sujet sérieux/technique.
- **Perte face à A** : la variante `A` obtient une meilleure note globale que `C` (signe que les règles brident le modèle ou l'incitent à forcer le trait).
- **Erreur de contexte en B** : attendu sur les paires minimales ambiguës (prouve que les règles seules ne suffisent pas sans l'historique des tours).
