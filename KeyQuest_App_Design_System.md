# Design System — Application KeyQuest
### Système unifié · Vitrine + Réservation + Jeu (AR)
*Source de vérité unique pour l'app native et le web-app. Light par défaut, dark contextuel.*

---

## 0. Principes fondateurs

Trois décisions structurent tout le reste. Elles ne se renégocient pas écran par écran.

**1. Light par défaut, dark contextuel.**
L'app se joue dehors, souvent en plein soleil ou en lisière de forêt. Un écran sombre en extérieur lumineux devient un miroir : on voit le reflet du ciel avant l'interface. Le fond clair renvoie plus de lumière utile vers l'œil et reste lisible au soleil. Donc :
- **Light** = socle de tout ce qui se manipule dehors en jouant : carte, liste d'énigmes, navigation, réservation, catalogue.
- **Dark** = réservé à deux usages précis où on ne lit pas au soleil et où l'ambiance prime : l'**overlay AR** (le flux caméra EST l'image, l'UI s'efface dessus) et les **moments narratifs** (splash, intro de quête, cinématique, écran de victoire). Plus le dark système en option de confort.

**2. Une seule palette, pas de couleur hors-charte.**
Le prototype actuel a dérivé (jaune #F4B83E, bleu #2E6FA3, blancs cassés divers). Ce design system les remplace. La règle de la charte d'origine tient : toute couleur hors de cette liste est interdite.

**3. Système unifié.**
Vitrine, réservation et jeu partagent les mêmes tokens. Un bouton primaire est le même partout. Ce qui change selon le contexte, c'est le **mode** (light/dark), pas la marque.

---

## 1. Couleurs — tokens sémantiques

On ne raisonne plus en « vert/gris/blanc » mais en **rôles**. Chaque rôle a une valeur en light et en dark. C'est ce qui rend le système réellement bi-mode sans tout réécrire.

### 1.1 Couleurs de marque (constantes, identiques dans les deux modes)

| Token | Hex | Rôle |
|---|---|---|
| `--brand-green` | **#4BC647** | Vert digital HUE. Le SEUL accent. CTA, états actifs, sélection, focus, cercle du logo. |
| `--brand-green-press` | **#3DA538** | Vert pressé/hover (variante foncée du CTA). |
| `--brand-ink` | **#424040** | Anthracite de référence. Texte principal en light, surfaces en dark. |

> ⚠️ **Anthracite unique = #424040.** On abandonne #1D1D1B et #434141 qui traînaient dans les anciens docs. Une seule valeur, partout, pour ne plus jamais hésiter.

> ⚠️ **Pas de bleu.** Les #52B1F1 / #A1C7E1 / #2E6FA3 sont retirés du système app. Le bleu n'avait pas de rôle fonctionnel défini, seulement décoratif. Le vert porte seul l'accent.

### 1.2 Tokens sémantiques — mode LIGHT (socle)

| Token | Hex | Usage |
|---|---|---|
| `--bg` | #FFFFFF | Fond d'écran principal |
| `--bg-subtle` | #F4F4F2 | Fond secondaire, sections, cartes au repos |
| `--surface` | #FFFFFF | Surface de carte/composant élevé |
| `--surface-2` | #F7F7F5 | Surface imbriquée (carte dans carte) |
| `--border` | #E4E4E0 | Bordures, séparateurs |
| `--text` | #424040 | Texte principal (= brand-ink) |
| `--text-muted` | #666666 | Texte secondaire, légendes |
| `--text-faint` | #9A9A97 | Texte tertiaire, placeholders |
| `--accent` | #4BC647 | Accent / CTA (= brand-green) |
| `--accent-soft` | #E8F6E7 | Fond d'accent doux (badge, surbrillance sélection) |
| `--on-accent` | #FFFFFF | Texte/icône posé sur le vert |

### 1.3 Tokens sémantiques — mode DARK (contextuel : AR + narratif)

| Token | Hex | Usage |
|---|---|---|
| `--bg` | #1A1A18 | Fond d'écran sombre (légèrement chaud, dérivé de l'anthracite) |
| `--bg-subtle` | #242422 | Fond secondaire |
| `--surface` | #2A2A28 | Surface de carte sur fond sombre |
| `--surface-2` | #333331 | Surface imbriquée |
| `--border` | #3D3D3A | Bordures sur sombre |
| `--text` | #FFFFFF | Texte principal sur sombre |
| `--text-muted` | #B8B8B4 | Texte secondaire |
| `--text-faint` | #7A7A76 | Texte tertiaire |
| `--accent` | #4BC647 | Accent (inchangé — le vert tient sur sombre) |
| `--accent-soft` | rgba(75,198,71,0.16) | Fond d'accent doux sur sombre |
| `--on-accent` | #FFFFFF | Texte sur le vert |

### 1.4 Couleurs d'état (sémantique fonctionnelle, sobres)

Le vert de marque sert au succès **et** à l'accent — c'est volontaire et économe. Pour l'erreur et l'alerte, on introduit le strict minimum, en versions désaturées pour ne pas casser la marque.

| Token | Light | Dark | Usage |
|---|---|---|---|
| `--success` | #4BC647 | #4BC647 | Validation, énigme résolue, paiement confirmé |
| `--warning` | #C8922E | #E0A845 | Attention non bloquante (GPS faible, hors zone) |
| `--danger` | #C2412F | #E0594A | Erreur, échec, action destructive |

> Pas de palette d'état complète façon Material. Trois couleurs suffisent. Au-delà, on dilue la marque.

### 1.5 Overlay AR — règle spéciale

Sur l'écran AR, le flux caméra est le fond. L'UI ne pose **jamais** de surface opaque dessus, sinon elle masque le jeu. Règles :
- Texte : **#FFFFFF** avec ombre portée `0 1px 3px rgba(0,0,0,0.6)` pour rester lisible sur n'importe quel arrière-plan filmé.
- Conteneurs : `rgba(26,26,24,0.55)` + `backdrop-filter: blur(8px)` (verre dépoli sombre).
- Accent et CTA : le vert #4BC647 reste le vert, il ressort très bien sur la caméra.
- Cibles AR / points d'intérêt : cercle vert #4BC647, jamais de remplissage plein.

---

## 2. Typographie

Héritée et confirmée — c'est la partie la plus solide de l'identité existante. Trois familles, trois rôles, aucune exception.

| Famille | Rôle | Graisses app |
|---|---|---|
| **Rajdhani** | Display — titres d'écran, gros chiffres, accroches | 600 / 700 |
| **Outfit** | Body — corps de texte, descriptions, paragraphes | 300 / 400 / 600 |
| **Inter** | UI — libellés de boutons, champs, légendes, données, navigation | 400 / 600 |

### 2.1 Échelle typographique (mobile, base 16px)

| Token | Taille / interligne | Famille / graisse | Usage |
|---|---|---|---|
| `display-xl` | 40 / 1.0 | Rajdhani 700 | Titre splash, écran de victoire |
| `display-l` | 32 / 1.05 | Rajdhani 700 | Titre d'écran principal |
| `title` | 24 / 1.15 | Rajdhani 600 | Titre de section, nom d'aventure |
| `subtitle` | 20 / 1.2 | Rajdhani 600 | Sous-titre |
| `body-l` | 18 / 1.55 | Outfit 400 | Texte de lecture confortable |
| `body` | 16 / 1.55 | Outfit 400 | Corps standard |
| `body-sm` | 14 / 1.5 | Outfit 300 | Texte secondaire, descriptions |
| `label` | 14 / 1.2 | Inter 600 | Libellé de bouton, onglet |
| `caption` | 12 / 1.35 | Inter 400 | Légende, métadonnée, aide |
| `data` | 16 / 1.0 | Inter 600 | Compteur, durée, prix, distance |

> **Règle d'or :** un titre est toujours Rajdhani, un paragraphe toujours Outfit, un libellé d'UI toujours Inter. Jamais de Rajdhani dans un bouton, jamais d'Inter dans un titre.

---

## 3. Espacement, rayons, élévation

### 3.1 Espacement (échelle 4px)

`--space-1: 4px` · `--space-2: 8px` · `--space-3: 12px` · `--space-4: 16px` · `--space-5: 24px` · `--space-6: 32px` · `--space-7: 48px` · `--space-8: 64px`

Marge d'écran standard : **16px** (`--space-4`) sur mobile.

### 3.2 Rayons

`--radius-sm: 8px` (champs, petits éléments) · `--radius-md: 12px` (boutons, cartes) · `--radius-lg: 20px` (grandes cartes, feuilles) · `--radius-xl: 28px` (modales, bottom sheets) · `--radius-full: 9999px` (pastilles, FAB, avatars)

### 3.3 Élévation (ombres — light uniquement)

En dark, on n'utilise pas d'ombre : on élève par la **luminosité de surface** (`--surface` plus clair que `--bg`).

`--elev-1: 0 1px 3px rgba(0,0,0,0.08)` · `--elev-2: 0 4px 12px rgba(0,0,0,0.10)` · `--elev-3: 0 8px 28px rgba(0,0,0,0.14)`

---

## 4. Cibles tactiles & accessibilité

Non négociable pour une app utilisée dehors, en mouvement, parfois avec les doigts froids ou des gants.

- **Cible tactile minimale : 44 × 44 px** (standard iOS). Idéalement 48px pour les actions de jeu.
- **Espace entre cibles : 8px minimum.**
- **Contraste texte : 4.5:1 minimum** (corps), 3:1 pour le grand texte. Le couple #424040 sur #FFFFFF passe largement ; #666666 sur blanc est la limite basse réservée au secondaire.
- **Focus visible** : anneau vert `0 0 0 3px rgba(75,198,71,0.4)` sur tout élément focusable.
- **Zone de jeu** : les boutons d'action (valider une énigme, scanner) sont en bas de l'écran, dans le pouce, jamais en haut.
- `prefers-reduced-motion` respecté : les transitions narratives deviennent des fondus simples.

---

## 5. Composants

### 5.1 Boutons

| Variante | Light | Dark | Usage |
|---|---|---|---|
| **Primary** | fond #4BC647, texte blanc | idem | Action principale unique par écran (Réserver, Valider, Jouer) |
| **Secondary** | fond #424040, texte blanc | fond #333331, texte blanc | Action secondaire |
| **Outline** | bordure #424040, texte #424040, fond transparent | bordure #FFFFFF, texte blanc | Tertiaire |
| **Ghost** | texte #424040, pas de fond | texte blanc | Action discrète, retour |
| **Glass (AR)** | — | `rgba(26,26,24,0.55)` + blur, texte blanc | Uniquement sur overlay AR |

États : `hover/press` → vert pressé #3DA538 pour le primary ; `disabled` → opacité 0.4, pas de pointer ; `loading` → spinner + libellé inchangé.
Forme : hauteur 48px, rayon `--radius-md` (12px), libellé en Inter 600. Bouton pleine largeur sur mobile par défaut.

### 5.2 Champs de saisie

Fond `--surface`, bordure `--border` 1.5px, rayon `--radius-sm`, hauteur 48px, texte Outfit 16px. Focus → bordure verte + anneau. Erreur → bordure #C2412F + message en caption sous le champ. Le label est au-dessus, en Inter 600 14px.

### 5.3 Cartes (catalogue d'aventures)

Surface `--surface`, rayon `--radius-lg`, élévation `--elev-1`. Image en haut (ratio 4:3), titre Rajdhani 24, méta en caption, badges en bas. Au tap : élévation `--elev-2` + léger scale (0.98 au press).

### 5.4 Badges / pastilles

Rayon `--radius-full`, Inter 600 12px, padding 6×14px.

| Type | Light |
|---|---|
| Accessible PMR | fond `--accent-soft` #E8F6E7, texte #2D8129 |
| Tranche d'âge / public | fond #F0F0EE, texte #424040 |
| Durée / distance | fond transparent, bordure `--border`, texte muted |

### 5.5 Navigation principale (tab bar)

Barre basse, 4–5 onglets max, fond `--surface` + bordure haute, icône + label Inter 12px. Onglet actif en vert #4BC647, inactifs en `--text-faint`. Icônes en ligne, style géométrique cohérent avec Rajdhani.

Onglets type : **Jouer** · **Aventures** · **Carte** · **Réservations** · **Profil**.

### 5.6 Carte / géolocalisation (écran de jeu)

- Fond carte en style clair épuré (pas de carte sombre par défaut — outdoor).
- Position joueur : point vert #4BC647 avec halo `--accent-soft`.
- Points d'intérêt / énigmes : épingles vertes ; résolues = vert plein, à faire = cercle vert vide.
- Itinéraire : trait vert #4BC647, 4px.
- Bouton recentrage : FAB rond en bas à droite, surface blanche + élévation.

### 5.7 Carte d'énigme (in-game)

Bottom sheet remontant depuis le bas (rayon `--radius-xl` en haut). Titre Rajdhani, énoncé Outfit body-l (lecture confortable, important dehors). Champ de réponse + bouton Valider pleine largeur en bas (dans le pouce). Indice repliable. Compteur en `data` (Inter 600).

### 5.8 États vides & erreurs

Voix de marque : tutoiement, chaleureux, jamais d'excuse système. Un écran vide invite à agir.
- Vide catalogue : « Aucune aventure ne correspond. Élargis les filtres pour voir tout ce qui t'attend. »
- GPS faible : « On te localise mal ici. Avance de quelques pas vers le ciel dégagé. » (warning, non bloquant)
- Erreur réseau : « Connexion perdue. Tes progrès sont gardés — réessaie dans un instant. »

---

## 6. Voix dans l'interface (rappel marque)

- **Tutoiement systématique**, même en réservation/paiement (B2B inclus).
- Libellés d'action = verbe + résultat : « Réserver », « Valider », « Jouer maintenant ». Le bouton qui dit « Réserver » mène à un toast « Réservé ».
- Pas de jargon gamer en surface (« énigme », « game master » restent en coulisses). On parle **aventure, étape, parcours**.
- Pas d'angle anti-écran (l'app EST un écran — contradiction interdite).
- Magie/féérie OK dans l'habillage d'une aventure ; ton mièvre/infantilisant banni.

---

## 7. Ce qui change par rapport à l'existant (changelog)

1. **Anthracite figé à #424040** (abandon de #1D1D1B et #434141).
2. **Bleus supprimés** du système app (#52B1F1, #A1C7E1, #2E6FA3).
3. **Jaune/or #F4B83E retiré** — dérive du prototype, hors charte.
4. **Tokens sémantiques bi-mode** introduits (light socle / dark contextuel) là où l'ancien DS n'avait qu'un set web.
5. **Composants app réels ajoutés** : tab bar, carte/géoloc, overlay AR, carte d'énigme, états vides — absents de l'ancien DS purement web.
6. **Règle outdoor explicitée** : light par défaut, dark contextuel et justifié.

---

*Fin v1. Le HTML interactif accompagne ce document pour visualiser et tester light/dark en direct.*
