<p align="center">
  <img src="docs/motion.gif" alt="one master." width="720">
</p>

<p align="center"><b>Un master qui sonne pro, sans chaîne à construire.</b><br>
VST3 pour Windows, VST3 et Audio Unit pour Mac, à placer sur la piste Master.</p>

![One Master, égaliseur](docs/interface-egaliseur.png)

## Nouveau dans la 0.4.2

- **Limiteur corrigé** : quand on le pousse fort, les crêtes respectent mieux le plafond choisi (Windows et Mac).

## Nouveau dans la 0.4.1

- **Assistant de mix** (à l'essai) : OneMaster sur chaque piste en « mode piste », et le master propose l'équilibre des volumes.
- **Un master qui garde le contraste** : sur un mix déjà fort, la compression suit le niveau du morceau, et le limiteur a été retouché.
- **Trois nouveaux modules** : Punch (attaques de la batterie), Grave+ (808 audible sur téléphone), Voix (avancer ou reculer la voix, de façon approximative).
- **EQ dynamique** et **EQ centre / côtés**.
- **Écoute simulée** : téléphone, voiture, enceinte Bluetooth, casque.
- **Mode album** : même volume et même couleur d'un morceau à l'autre.
- **Verrouillage** des modules quand tu changes de préréglage.
- **Mode léger** : moins de calcul pendant la composition, qualité maximale à l'export.

Avant d'exporter, laisse jouer la partie la plus forte du morceau : OneMaster apprend son niveau et le garde dans le projet.

## L'assistant de mix

1. Sur chaque piste à régler, ajoute One Master, clique sur **MIX**, puis sur **Cette fenêtre est sur une piste : mode piste**.
2. Sur le Master, clique sur **MIX**, puis sur **Écouter et proposer**, et lance la lecture.
3. Décoche ce que tu ne veux pas, puis applique. Rien ne change sans ton accord, et tu peux revenir comme avant.

L'assistant ne règle que le volume des pistes.

![One Master, assistant de mix](docs/interface-mix.png)

<p align="center"><img src="docs/interface-piste.png" alt="One Master, mode piste" width="260"></p>

## Installer sur Windows

1. Télécharge **[l'installateur Windows](https://github.com/Nalouye/one-master-releases/raw/main/OneMaster-0.4.2-Installateur.exe)** (Windows 64 bits, version 0.4.2).
   *(En cas de souci, la [version 0.4.1](anciennes-versions/OneMaster-0.4.1-Installateur.exe) reste disponible.)*
2. Ferme ton logiciel de musique, puis lance l'installateur. Il n'est pas signé : si Windows affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Dans FL Studio : **Options > Manage plugins > Find installed plugins**, puis ajoute One Master sur la piste Master.

Pour le retirer, passe par les applications installées de Windows. Le désinstallateur propose aussi de supprimer tes réglages et sauvegardes (case décochée par défaut).

## Installer sur Mac

**[Télécharger OneMaster 0.4.2 pour Mac](https://github.com/Nalouye/one-master-releases/raw/main/OneMaster-Mac-0.4.2.dmg)** (Intel et Apple Silicon)

*(En cas de souci, la [version 0.4.1](anciennes-versions/OneMaster-Mac-0.4.1.dmg) reste disponible.)*

1. Ferme ton logiciel de musique, ouvre le fichier `.dmg`, puis double-clique sur la couronne.
2. L'application n'est pas signée par un compte Apple, donc macOS la bloque la première fois : ouvre **Réglages Système > Confidentialité et sécurité**, clique sur **Ouvrir quand même**, puis saisis ton mot de passe.
3. Choisis VST3, Audio Unit ou les deux. Le plugin est installé pour ton compte seulement.
4. Relance la recherche de plugins de ton logiciel.

Pour le retirer, supprime `One Master.vst3` et `One Master.component` dans les dossiers `VST3` et `Components` de `~/Library/Audio/Plug-Ins`.

*Version Mac à l'essai : vérifiée sur les machines Mac Intel de GitHub, pas encore dans un logiciel de musique ni sur un Mac Apple Silicon.*

## En bref

- **Un gros potard Master** qui dose tout le traitement.
- **Mode AUTO** : choisis un style (Équilibré, Rap, Pop, Club, Lo-Fi, Acoustique, Rock), fais écouter 10 secondes, applique les réglages proposés.
- **Volume visé** : -14, -11, -9 LUFS ou libre, avec limiteur true peak et clipper pour les volumes forts.
- **Morceau de référence** : rapproche ton équilibre, et au besoin ton volume, d'un morceau que tu lui donnes.
- **Préréglages** par style, et 13 ambiances inspirées d'artistes.
- **Latence faible** pour composer, **qualité maximale** pour le mixage.
- **Cinq thèmes** : Noir et or, Sombre, Clair, Bleu nuit, Prune. Animation d'ouverture et lumières désactivables.

## La chaîne

| Module | Ce qu'il fait |
|---|---|
| Référence | Rapproche l'équilibre de celui d'un autre morceau |
| Égaliseur | Quatre points à la souris, EQ dynamique, centre / côtés, coupe-bas, phase linéaire en option |
| Résonances | Rabote les pics agressifs |
| Colle | Compression douce qui soude le mix |
| Multibande | Tient le grave et le reste séparément |
| Chaleur | Saturation légère de type bande |
| Punch | Renforce ou adoucit les attaques de la batterie |
| Grave+ | Ajoute des harmoniques à la basse pour les petits haut-parleurs |
| Voix | Avance ou recule la voix dans un mix déjà exporté (approximatif) |
| Largeur | Ouvre les côtés, garde le grave au centre |
| Limiteur | Monte le volume sans dépasser le plafond choisi |

![One Master, grave renforcé](docs/interface-grave.png)

![One Master, mode album](docs/interface-album.png)

![One Master, image stéréo et alerte mono](docs/interface-stereo.png)

![One Master, analyse automatique](docs/interface-auto.png)

![One Master, préréglages](docs/interface-artistes.png)

*Les préréglages « Esprit… » sont inspirés d'un univers musical. Ils ne sont ni réalisés ni approuvés par les artistes cités.*

## Aussi dans One Master

- **Avant / après à volume égal**, pour juger sans te faire avoir par le volume.
- **Écoute « comme sur Spotify »** : ton master au volume où la plateforme le diffusera, sans changer l'export.
- **Mesures** : LUFS, true peak, réduction de gain.
- **Image stéréo en direct**, avec une alerte si le mono pose problème.
- **Courbe du volume** sur tout le morceau.
- **Infobulles** sur les réglages.

## Mises à jour

One Master vérifie de temps en temps s'il existe une nouvelle version et l'annonce dans la fenêtre. Rien ne s'installe sans ton accord : ouvre l'engrenage, clique sur **Installer la mise à jour**, puis redémarre ton logiciel de musique. La version précédente est conservée à côté.

Selon l'option choisie dans l'installateur, Windows peut demander une autorisation à chaque mise à jour.

## À propos

One Master est en cours de développement. Ce dépôt sert à distribuer les mises à jour et ne contient pas le code source.

Le logo utilise la police [Comfortaa](Comfortaa-LICENSE.txt), sous licence OFL.
