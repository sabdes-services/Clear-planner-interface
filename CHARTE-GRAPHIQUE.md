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

## Révision officielle validée le 18 décembre 2026 — V1.0 consolidée
Cette révision prévaut sur les valeurs historiques contradictoires. Lire avant toute modification.
- Accent Agenda #FF3B30, Contrats #007AFF. Fond #F5F5F7, fenêtre #F7F7F8, groupe #EEEEEF, champ #FFFFFF, bulle #E5E5E9, séparateur #D8D8DC, texte #1C1C1E, secondaire #636366, discret #8E8E93, placeholder #A1A1AA. Succès #34C759, avertissement #FF9500, danger #FF3B30, Abby #AF52DE, SAP #0040A8. Titres noirs.
- Police système, interligne 1.35; titre principal 30/700, formulaire 25/700 (mobile 20), fenêtre 17–18/600–700, section 13/400–500, champ 13/400, bouton 13/500, titre éditeur 13/600, secondaire 11–12.
- Champs 36px, gap vertical et padding groupe/champ 7px, retrait libellé 10px, gap bulles 6px, bulles 22px, SVG 14px, trait 1.4–1.6 (préserver normalisation optique historique), section icône 16px, rayons champ 10/groupe 12/fenêtre 22. Pas vertical 43px, cinq champs 222px. Aucun cumul de marges ni espace masqué.
- Champs blancs sans contour au focus souris; conserver indicateur clavier accessible. Sélecteurs personnalisés Agenda, coche accent. Date/heure saisie manuelle et sélecteur. Formats JJ/MM/AAAA, HH:MM, 01 h 30 min, 100,00 €, SIRET XXX XXX XXX XXXXX, C2026-00001, Du Lundi au Samedi de 10:00 à 20:00. Suggestion inline grise acceptée Tab/flèche droite.
- Éditeur enrichi commun Agenda: blanc rayon 10, en-tête min 36, titre 13/600, séparateur inset 7, saisie min 60, padding 7, deux bulles 22 à droite. Barre capsule grise 22 masquée initialement, ouverture horizontale sans augmentation hauteur, adaptation écran étroit. Gras, italique, souligné, barré, puces, numérotation. Redimensionnement vertical. Pas de barre indépendante.
- Boutons capsules 32px, principal accent/blanc, secondaire gris/noir, destructif rouge/blanc; actions en-tête 32x32 glyphe 20, fond #F2F2F7, gap 7. Variante mobile commune plus grande. Titres sections hors cadre, icône grise ou action accent; pas de cadres gris imbriqués.
- Pages: titre noir, ajout proche, recherche/filtres. Contrats page entière, en-tête sticky min 76px blanc translucide séparateur 1px, titre gauche/actions droite, + devient X rotation 45° même position. Desktop deux colonnes gap et marge 22px, infos/créneaux gauche, client droite, prestations et annexe pleine largeur. <=760px une colonne marge 12px. Fenêtres courtes fond assombri rayon 22, actions accessibles.
- PDF: ligne 36px, icône gauche accent trombone/étoiles/document, bulle droite upload/chevron, corbeille si joint, gap 7. Messages visibles seulement si nécessaires. Visionneuse téléchargement à gauche de croix, actions identiques 32px glyphe 20, ouvertures répétées. Abby résultats compacts, capsules sources, nom et infos secondaires.
- États normal, vide, focus, survol, désactivé, erreur (icône/message), chargement discret, sélection accent, masqué sans espace. Animations +/X 220ms, barre 250ms/opacité 200ms, retour bouton 120–150ms, fenêtre 200–250ms; respecter réduction mouvements.
- Architecture cible design-system/tokens.css, components.css, components.js, icons.js, themes.css, catalogue.html. CPField, CPSelect, CPDatePicker, CPTimePicker, CPDuration, CPRichText, CPIconButton, CPButton, CPSection, CPSectionTitle, CPDialog, CPPageHeader, CPFileAttachment, CPPdfViewer, CPAbbySearch, CPLoader, CPStatus, CPConfirm.
- Checklist obligatoire: identifier composants existants; réutiliser; respecter tokens; aucune marge arbitraire; icônes communes; vérifier états; desktop/mobile; cohérence modules; rendu réel avant validation; documenter nouvelles règles. Interdiction de recréer styles existants, cumuler correctifs contradictoires, modifier globalement sans contrôle, déclarer validation sans test.
- Migration progressive sans régression métier, catalogue permanent, futurs modules sur bibliothèque commune. Exceptions documentées et approuvées.

## Révision V1.1 — 18 décembre 2026 (Contrats V85, Agenda V168)
Ces règles prévalent sur les dispositions antérieures contradictoires.
- Sélecteurs : un seul champ visible de 36 px, menu personnalisé du logiciel, largeur intrinsèque de l’option la plus longue avec padding, alignement sur le bord gauche du champ sauf contrainte écran, ouverture haut/bas selon place. Pas de menu natif ni doublon.
- Éditeurs enrichis : barre fermée à l’ouverture, ouverture/fermeture exclusivement par la bulle réglages, jamais par focus ou clic dans le texte ni par la bulle saisie. Animation horizontale 220–250 ms, sans déplacement de la fenêtre. Gras, italique, souligné, barré et puces uniquement (pas de numérotation). Pictogramme saisie identique au Prix HT, même SVG et taille optique.
- Validation au blur et à Enregistrer : bulles rouges ! de 22 px, alignées avec les bulles grises, message précis uniquement au survol ou focus clavier. Compteur avec pictogramme rouge près d’Enregistrer, infobulle listant toutes les erreurs. Infobulles flottantes bornées à l’écran, aucun changement de taille ni d’arrondis de fenêtre.
- Formulaires : désactiver autant que possible le remplissage automatique Safari et ses pictogrammes, y compris champs dynamiques ; préserver Abby et suggestions d’adresses métier.
- Prestations : préfixes « Tous les » et « Le » hors champs, fréquence numérique en liste personnalisée, position mensuelle et jour alignés, durée par pas de 15 minutes avec curseur Agenda, description enrichie pleine largeur. Aucun chevauchement.
- Vérifier ces règles dans Safari avant validation visuelle ; les commits ne constituent pas une preuve de rendu.

## Révision V1.2 — 18 décembre 2026
- Palette de fonds neutres commune : #F5F5F7 pour surfaces secondaires et fenêtres, #EEEEEF pour groupes, #E5E5E9 pour bulles et commandes secondaires, #FFFFFF pour champs. Éviter les nuances voisines redondantes. Préserver séparateurs, textes, contrastes et couleurs sémantiques.
- Tous les éditeurs enrichis Agenda et Contrats : fond de capsule des options identique au fond neutre de la bulle réglages (#E5E5E9). Bulle active conserve l’accent du module.
- Menus de sélection Contrats : largeur intrinsèque compacte, bord droit du menu aligné au bord droit du champ, sauf contrainte de viewport. Cette règle remplace l’alignement gauche V1.1.

## Révision V1.3 — Focus et saisie automatique
- Boutons et bulles : aucun contour ni halo de focus au clic souris, y compris fenêtres ; conserver un indicateur discret au clavier.
- Tous les formulaires et champs dynamiques : désactiver autocomplete et les indicateurs natifs Safari lorsque possible, signaler les champs comme non destinés aux identifiants. Préserver les recherches métier. Les suggestions système de codes de validation peuvent rester imposées par Safari/macOS.

## Révision V1.4 — Fenêtres et notifications
- Ne pas utiliser les alertes et confirmations natives du navigateur ; utiliser les fenêtres Clear Planner, avec fond neutre, angles de 20 px, arrière-plan flouté et boutons de la charte.
- Notifications de succès : reprendre le modèle Agenda, texte vert #34C759, bulle coche 20 px, durée 5 secondes, sans fenêtre bloquante.
- Import de contrat : libellés métier neutres, « Entreprise client », « Analyse du contrat… », « Contrat PDF importé ». Les intégrations restent en arrière-plan.

## Révision V1.5 — Cartes prestations
- Métadonnées dans trois pastilles neutres #E5E5E9, texte #636366, pictogrammes 12 px, hauteur minimale 20 px, espacement 5 px. Ordre : fréquence, durée, tarif. Retour à la ligne si nécessaire.
