# Charte graphique officielle — CLEAR PLANNER
Version 1.0 — référence V148 — 13 décembre 2026

## 1. Identité
Inspiration iOS, iPadOS et macOS : minimalisme, précision, fluidité, lisibilité, symétrie et cohérence. Conserver la fonction de chaque commande. Cette charte est normative pour les évolutions ; les valeurs observées dans index.html peuvent comporter des exceptions historiques à auditer.

## 2. Couleurs
| Usage | Couleur |
|---|---|
| Accent principal | #FF3B30 |
| Surface principale | #FFFFFF |
| Fond secondaire | #F5F5F7 |
| Section | #EEEEEF |
| Contrôle | #EFEFF2 |
| Bulle | #E5E5E9 |
| Séparateur | #E5E5EA |
| Icône secondaire | #8E8E93 |
| Placeholder | #A1A1A6 |
| Texte principal | #1D1D1F |

Le bleu #007AFF et les couleurs de statut restent sémantiques ; ne pas remplacer aveuglément les couleurs historiques. Logos Abby et Accès SAP intacts.

## 3. Typographie
-apple-system, BlinkMacSystemFont, SF Pro Text, Helvetica Neue, Arial, sans-serif. Graisse normale pour contenu, moyenne pour commandes, semi-grasse pour titres. Hiérarchie stable, chiffres horaires lisibles, pas de capitales décoratives. Les vues compactes du calendrier peuvent adapter leurs tailles.

## 4. Iconographie
Style contour inspiré des SF Symbols, sans prétendre utiliser les symboles officiels. Traits et jonctions arrondis, poids optique comparable, centrage sur le dessin réel. Bulles 22 px, conteneur SVG 14 px, dessin normalisé 8 px et saisie 6,5 px pour les pictogrammes ciblés V145 ; trait 1,25 px dans ces bulles. Autres SVG compatibles : référence 1,65 sur viewBox 24. Adapter les tailles au contexte sans déformer. Date = calendrier, heure = horloge, adresse = localisation, client = personne, recherche = loupe, saisie = curseur texte, durée = réglage curseur, sélection = chevrons, photo = appareil/image, suppression = corbeille, fermeture = croix. Ne pas modifier les logos, illustrations, symboles remplis ou animations sans contrôle.

## 5. Espacements et alignement
Formulaire : 7 px entre champs, bord intérieur des groupes, libellés et contrôles ; 6 px entre bulles ; 7 px du bord droit. Réserver 32 px à gauche des champs avec icône. Titres de section : icône et texte alignés verticalement ensemble, marges symétriques entre blocs précédent et suivant, écart icône-texte 7 px. Vérifier les distances réelles calculées, pas seulement les déclarations CSS. Aucun chevauchement ni décalage d'un pixel perceptible. Appliquer partout, y compris états dynamiques. Exceptions motivées par ergonomie ou densité.

## 6. Formes
Champs 10 px (formulaire actuel), groupes 12 px, fenêtres référence 20 px, capsules 999 px, bulles circulaires. Calendrier : arrondis adaptés à la densité. Bordures fines, ombres discrètes, pas de relief excessif.

## 7. Formulaires
Groupes gris, champs blancs, libellés alignés, placeholders distincts des valeurs. Date/heure, client, notes et pièces jointes, notifications, espace client suivent la même grille. Montant HT : euro à gauche ; adresse : localisation à gauche ; durée : horloge à gauche et curseur de réglage à droite. Aucun texte sous les pictogrammes. Sélecteurs, erreurs, devis et badges doivent réserver leur place. Ne pas changer les données, validations ou comportements lors d'une refonte graphique. Éditeurs riches : titre, commandes alignées, séparateur fin, zone redimensionnable ; conserver gras, italique, souligné, barré et liste.

## 8. Planning et navigation
Grille blanche, séparateurs fins, en-tête fixe, jours et heures alignés. Aujourd'hui et heure courante clairement repérables ; rouge signature pour les repères temporels selon les règles actuelles. Événements Apple discrets, gris, capsules pour événements journée entière. Événements métier distincts ; préserver déplacement, redimensionnement, sélection et vues. Navigation précédente/suivante, création et réglages avec symboles cohérents.
Palette historique des statuts à préserver et vérifier selon la cascade effective : planifié #EAF2FF/#007AFF/#174EA6 ; attendu #FFF5E5/#E6A23C/#805515 ; confirmé #E9F7EF/#30A46C/#246B45 ; terminé #F2F2F7/#8E8E93/#55555A ; annulé #FFF0F0/#E05252/#9C3030. Ne pas communiquer un statut uniquement par couleur.

## 9. Fenêtres, photos et intégrations
Fenêtres cohérentes, fermeture accessible, actions principales distinctes des secondaires, suppression rouge avec confirmation. Galerie : images non déformées, navigation et fermeture cohérentes, état vide et chargement explicites. Devis : logos officiels, référence lisible, actions PDF distinctes, pas de chevauchement. Notifications et espace client : commandes et cases alignées, état sélectionné identifiable.

## 10. Interactions et accessibilité (exigences de qualité)
États normal, survol, focus clavier, pressé, sélectionné, désactivé, chargement, erreur et succès identifiables. Focus visible, libellés accessibles, contraste cible WCAG AA, zones tactiles cibles 44 px lorsque possible sans agrandir le dessin ; ne pas réduire les zones cliquables existantes. Animations courtes et sobres, respecter prefers-reduced-motion. Ne pas utiliser la couleur seule. Pas de mode sombre imposé sans conception et test dédiés.

## 11. Responsive
Tester 320, 350, 480, 768, 1024 et 1440 px, portrait/paysage, clavier mobile et zoom. Le code comporte des adaptations à 350 et 480 px ; les autres largeurs sont des cibles de contrôle. Aucun débordement horizontal involontaire, texte tronqué seulement lorsque nécessaire et accessible autrement, dialogues utilisables, défilement maîtrisé.

## 12. Gouvernance et validation
Centraliser les tokens et composants ; éviter les surcharges CSS successives et les valeurs arbitraires. Vérifier la cascade avant toute modification. Toute exception documentée. Contrôler chaque écran, états dynamiques, alignements optiques, contrastes, espacements, interactions et absence de régression. Comparer captures avant/après, tester navigateur et appareils. Incrémenter version, commit et fournir lien de déploiement. Ne pas déclarer une validation visuelle sans test réel.
Périmètre analysé : index.html V148 et captures utilisateur ; aucune validation exhaustive en navigateur ni audit des pages Wix externes. Les exigences d'accessibilité et de gouvernance sont des objectifs normatifs, non des certifications de conformité actuelle.

## Précisions V149
Les titres des éditeurs, leur texte de saisie et les titres de section utilisent une taille commune de 13 px. Les deux bulles des éditeurs fermés sont séparées de 6 px, sans espace fantôme de la barre d’outils masquée. Séparateur des éditeurs : trait de 1 px #D8D8DC, identique au type de notification, retrait symétrique de 7 px.
