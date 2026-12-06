<p align="center"><img src="icon.png" alt="" width="128"></p>

<h1 align="center">Nexus Mod Menu</h1>

<p align="center">Éditeur gratuit de sauvegardes du mode histoire de <b>GTA VI sur PS5</b>, sans jailbreak.</p>

<p align="center">
  <a href="https://github.com/sportback57k/Nexus-Mod-Menu/releases/latest/download/NexusModMenu-macos-universal.dmg"><b>⬇ Télécharger pour Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sportback57k/Nexus-Mod-Menu/releases/latest/download/NexusModMenu-windows-x64.zip"><b>⬇ Télécharger pour Windows</b></a>
</p>

Ta PS5 envoie ta sauvegarde à ton ordinateur grâce à sa fonction **Transfert de données**, tu la modifies, puis elle
repart sur la console par le même chemin. Rien n'est installé sur la PS5.

**Tu peux modifier :** l'argent de Lucia et Jason, les armes et munitions, les stats et niveaux, le 100 % (cascades,
animaux, défis, courses, objets à collecter, carte), les 62 cheats du mode histoire, et plus encore. Tes sauvegardes
d'origine sont gardées et peuvent être remises sur la PS5 à tout moment.

---

## Ce qu'il te faut

- Une **PS5** avec GTA VI et une sauvegarde du mode histoire.
- Un **ordinateur** sur le **même réseau** (même box, Wi-Fi ou câble) que la PS5 :
  - **Mac** : macOS 11 ou plus récent, processeur Intel ou Apple (M1, M2, M3, M4…). C'est la même app pour les deux.
  - **Windows** : Windows 10 ou 11, 64 bits.

Nexus Mod Menu est une vraie app : elle s'ouvre dans sa propre fenêtre, sans navigateur, et n'a besoin de rien
d'autre (pas besoin d'installer Python). Elle doit tourner sur ton ordinateur, car ta PS5 doit la trouver sur ton réseau.

## Installer sur Mac

1. Télécharge **[NexusModMenu-macos-universal.dmg](https://github.com/sportback57k/Nexus-Mod-Menu/releases/latest/download/NexusModMenu-macos-universal.dmg)** et double-clique dessus.
2. Dans la fenêtre qui s'ouvre, glisse **Nexus Mod Menu** sur le dossier **Applications**. Tu peux ensuite éjecter le disque « Nexus Mod Menu » et supprimer le .dmg.
3. **La première fois**, macOS bloque l'app, car elle ne vient pas de l'App Store :
   - Double-clique sur l'app, puis clique sur **OK** (ou **Terminé**) dans le message.
   - Ouvre **Réglages Système → Confidentialité et sécurité**, descends tout en bas et clique sur **Ouvrir quand même**.
   - Confirme avec **Ouvrir** et ton mot de passe.
   - Sur macOS 12 à 14, tu peux aussi faire **clic droit sur l'app → Ouvrir → Ouvrir**.
4. Quand macOS demande l'accès aux **appareils du réseau local**, clique sur **Autoriser**. Sans ça, ta PS5 ne trouvera pas le Mac.
5. Nexus Mod Menu s'ouvre dans sa fenêtre. Pour quitter, ferme la fenêtre ou fais **Cmd + Q**.

<details>
<summary>macOS dit que l'app « est endommagée » ou ne propose pas « Ouvrir quand même »</summary>

Ouvre l'app **Terminal** et colle cette ligne, puis appuie sur Entrée :

```sh
xattr -dr com.apple.quarantine "/Applications/Nexus Mod Menu.app"
```

Ouvre ensuite l'app normalement.
</details>

## Installer sur Windows

1. Télécharge **[NexusModMenu-windows-x64.zip](https://github.com/sportback57k/Nexus-Mod-Menu/releases/latest/download/NexusModMenu-windows-x64.zip)**.
2. Fais **clic droit → Extraire tout…** et choisis un dossier (par exemple tes Documents). Ne lance pas l'app depuis l'intérieur du zip.
3. Dans le dossier **Nexus Mod Menu**, double-clique sur **Nexus Mod Menu.exe**.
4. Si **Windows SmartScreen** apparaît (« Windows a protégé votre ordinateur »), clique sur **Informations complémentaires**, puis **Exécuter quand même**.
5. Quand le **Pare-feu Windows** le demande, coche **Réseaux privés** et clique sur **Autoriser l'accès**. Sans ça, ta PS5 ne trouvera pas le PC.
6. Nexus Mod Menu s'ouvre dans sa fenêtre. Pour quitter, ferme la fenêtre.

> La fenêtre utilise **Microsoft Edge WebView2**, déjà présent sur Windows 10 et 11 à jour. S'il manque, l'app s'ouvre
> dans ton navigateur à la place, ou installe-le depuis [la page de Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/).

> Ton réseau doit être réglé en **Privé** dans Windows (Paramètres → Réseau et Internet → ton Wi-Fi ou Ethernet → Type de profil réseau → **Privé**).

## Utiliser Nexus Mod Menu

1. **Lance l'app** sur ton ordinateur.
2. **Récupère ta sauvegarde** : sur la PS5, va dans **Paramètres → Système → Logiciel système → Transfert de données**, puis choisis **Nexus Mod Menu** quand la PS5 cherche l'autre console. Suis ce que la page t'indique (elle te dit quand appuyer sur le bouton d'alimentation de la PS5).
3. **Modifie** ce que tu veux dans l'app, puis enregistre.
4. **Renvoie la sauvegarde** : supprime d'abord la sauvegarde GTA VI sur la PS5 (la page te montre où), puis rouvre **Transfert de données** et choisis à nouveau Nexus Mod Menu.
5. Lance GTA VI et charge la sauvegarde modifiée.

## Problèmes fréquents

<details>
<summary>La PS5 ne trouve pas Nexus Mod Menu</summary>

- Vérifie que l'ordinateur et la PS5 sont sur la **même box**, et pas sur un réseau invité ou un partage de connexion.
- Mac : **Réglages Système → Confidentialité et sécurité → Réseau local**, active **Nexus Mod Menu**.
- Windows : autorise l'app dans le pare-feu sur les **réseaux privés**, et règle ton réseau en **Privé**.
- Ferme tout autre outil qui utilise le Transfert de données, puis réessaie.
</details>

<details>
<summary>Mes modifications n'apparaissent pas dans le jeu</summary>

Le jeu démarre sur la sauvegarde **automatique**. Charge la sauvegarde que tu as modifiée, ou utilise **Copier vers d’autres sauvegardes** dans la page pour appliquer tes modifications à la sauvegarde automatique.
</details>

<details>
<summary>La sauvegarde ne se charge plus</summary>

Supprime la sauvegarde GTA VI sur la PS5, puis, à l'étape d'envoi, clique sur **Remettre les originaux** pour renvoyer tes sauvegardes d'origine.
</details>

<details>
<summary>Où sont mes sauvegardes et copies de sécurité ?</summary>

- Mac : `~/Library/Application Support/SaveGarage`
- Windows : `%LOCALAPPDATA%\SaveGarage`
</details>

---

Nexus Mod Menu est un outil fait par la communauté. Il n'est ni créé, ni approuvé, ni soutenu par Rockstar Games ou
Take-Two Interactive. Il ne concerne que le mode histoire. Modifier une sauvegarde se fait à tes risques : garde toujours
une copie de tes originaux.

Logiciel libre sous licence GNU GPL v3, basé sur [Save Garage](https://github.com/NotHGM/save-garage) de NotHGM.
