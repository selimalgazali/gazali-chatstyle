# Évaluer Gazali ChatStyle à l’aveugle

## Isoler l’apport du skill

Choisir plusieurs situations fictives ou autorisées, absentes des exemples qui ont servi à écrire le skill. Garder les réponses de référence et le barème hors des entrées du modèle.

| Variante | Entrée | Rôle |
|---|---|---|
| A — réponse générique | Demande, échange complet et contexte de la relation | Référence |
| B — avec le skill | Copie exacte de l’entrée de A, avec les instructions du skill et le guide des registres | Mesurer l’apport du skill |
| C — sans historique (facultative) | Même demande et même skill que B, avec seulement le dernier message et en retirant aussi les indices de contexte qui dépendent de l’historique | Explorer l’effet du contexte |

Comparer **A et B** pour mesurer l’apport des instructions du skill. **B et C** permettent d’explorer l’effet du contexte sur le skill. Pour mesurer l’apport d’un profil personnel, comparer deux variantes de B sur le même échange, en ajoutant le profil dans une seule.

Utiliser le même modèle, la même version, les mêmes réglages et des sessions séparées. Demander le même format de réponse. Pour les deux conditions principales, conserver la conversation, le rôle de la personne qui répond et tous les indices de contexte à l’identique. Consigner le modèle, la date, la méthode de chargement du skill, les entrées et les réponses exactes. Si le texte du skill est fourni directement, le signaler. Le déclenchement automatique se vérifie dans un essai distinct.

## Noter les réponses

Mélanger l’ordre des réponses pour chaque cas. Montrer à la personne qui note le même échange complet, puis les réponses sans révéler leur variante. Évaluer chaque axe sur 5 et noter les cas à égalité.

| Axe | 1 | 3 | 5 |
|---|---|---|---|
| Sens de l’échange | Contresens ou fait inventé | Sens général compris | Bonne réponse au détail qui compte |
| Naturel | Lourd ou mécanique | Crédible mais générique | Formulation plausible dans ce fil |
| Registre | Décalé par rapport à la situation | Acceptable | Adapté à la relation et au sujet |
| Sobriété | Tics, emojis ou argot forcés | Quelques traits superflus | Style proportionné à l’échange |

Pour un profil personnel, demander à l’auteur s’il pourrait écrire cette réponse dans cette situation. Signaler toute reprise mot pour mot d’un passage distinctif du corpus.

Publier les exemples, les échecs et les égalités avec le nombre d’essais. Indiquer aussi si les résultats ont été jugés par des personnes ou simplement observés dans une démo. Les [conversations fictives](../examples/conversations-fictives.md) servent à essayer le skill. Copier seulement les tours de parole dans les entrées de test.
