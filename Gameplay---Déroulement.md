__# Contrôles de bases ( A compléter avec les armes et compétences définies ultérieurement )

- Utilisation d'une manette 360
- Joystick gauche = Déplacements horizontaux
- Joystick droit = visée de l'arme
- A = sauter
- RT = Utiliser équipement principal
- LT = Utiliser équipement secondaire

# Idées générales

**Prologue**

**3 grandes zones : **
- Lune : clone humain jouable -> action / plate-forme / exploration
- Planète alien : clone hybride alien jouable -> action / _à définir_
- Planètes cyborgs : clone cyborg jouable -> plate-forme / infiltration / exploration / un peu d'action

**Zone finale**

### Lune

**Ambiance / environnement**
- Lune terraformée
- Passages en extérieur et intérieurs
- Villes bourgeoises


**Mécaniques de déplacement**
- Walljump avec jet pack



### Aliens

**Ambiance / environnement**
- Glauque
- Décors vivant
- Entrailles de planète
- Passages en extérieur et intérieurs

**Mécaniques de déplacement**
- Grappin à la metroid

### Cyborgs

**Mécaniques de déplacement**
- Dash multi-directionnel ( inspiré du bash de ori and the blind forest )

# Armes

## Armes ennemis

**Fusil** : 
  - Trajectoire : linéaire
  - Cadence : 1 tirs / sec
  - Dégats : 1

**Canon boss** : 
  - Trajectoire : linéaire
  - Cadence : Tir continu pendant 3 sec
  - Dégats : 1 / sec
  - Zone : 1/5 de l'écran
 
## Equipement principal

**Fusil** : 
  - Trajectoire : linéaire
  - Cadence : 2 tirs / sec
  - Dégats : 1

## Equipement secondaire

**Grenade** : 
  - Trajectoire : cloche
  - Cadence : 1 tirs à la fois jusqu'à explosion
  - Dégats : 5

# Déroulement général du jeu

## Intro

Cinématique d'intro ( en attente de storyboard ) : 

1. Présentation du contexte ( enchaînement de plans et d'explication )
2. Champ de canabis
3. Héros fumant dans sa cabane 
4. Explosion dans son champ
5. Succession de plans rapides d'armement ( ref : Beowulf par exemple )

## Prologue

**Reste à faire/définir**
- Vitesse des projectile
- Schémas des patterns des ennemis, notamment du boss
- Schémas des hitbox = Hit box viendront avec le sprite, on les definira au pixel près
- Map détaillée

**TUTO**

- Peu de plateformes, inspiration Metal Slug
- Durée : 10 min en ligne droite
- Morts estimées : 10-15
- Ennemis : Soldat armés classiques, Drones
- Boss : Clone humain du héros dans un mécha géant

### Environnement / Décors

1. Route sur fond de champ de canab en feu ( 20m de haut )
2. Cratère géant

### Héros

- 5 pv
- Fusil
- 2 Grenades max

### Soldat

- 3 pv
- Fusil
- Se déplace sur sa plate-forme sauf lors d'une attaque
- Vise le héros lorsque affiché à l'écran

### Drone

- 2 pv
- Fusil
- Volant et fixe 
- Angle d'attaque : 100° en dessous

### Boss

**Phase 1**

- 20 pv
- 5 Canons boss ( ne tirent jamais simultanément )
- Invoque des drones lâchant une fois sur trois des grenades
- Faiblesse : cockpit ( sensible qu'à la grenade )

**Phase 2**

- 60 pv
- 6 Canons boss ( cumulable en simultané par tranche de 15 pv perdue )
- Invoque des drones lâchant une fois sur trois des grenades
- Scies géantes ( _à définir_ )
- Faiblesse : pilote

##Cutscene##

- Alliance du héros et du clone ( serrage de mains à la predator )
- Le clone va à la première grande zone du jeu
