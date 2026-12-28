<p>
  <a href="README.md"><img alt="简体中文" src="https://img.shields.io/badge/简体中文-0969da"></a>
  <a href="README.zh-TW.md"><img alt="繁體中文" src="https://img.shields.io/badge/繁體中文-6f42c1"></a>
  <a href="README.en.md"><img alt="English" src="https://img.shields.io/badge/English-1f883d"></a>
  <a href="README.fr.md"><img alt="Français" src="https://img.shields.io/badge/Français-d1242f"></a>
</p>

# OneLab

Extensions de fonctionnalités One UI et adaptation d'applis aux écrans pliants pour appareils Samsung.

> Traduction française du projet [pigerzhu/OneLab](https://github.com/pigerzhu/OneLab).

OneLab est un module LSPosed pour appareils Samsung. Il donne accès à des fonctionnalités que
le système ne permet pas d'ouvrir ou de personnaliser, et améliore le comportement de certaines
applis sur l'écran déplié du Galaxy Fold, en affichage fractionné et en mode semi-plié.

De nombreuses applis Android contiennent déjà des dispositions pour grand écran, à deux volets
ou pour écran pliant, mais elles peuvent être restreintes selon le modèle, le constructeur, la
région, l'orientation ou la configuration interne de l'appli. OneLab rétablit ces capacités
natives lorsque c'est possible et ajoute des options de personnalisation.

## Fonctionnalités

### Réseau et connexion

- Délai de fermeture du portail captif personnalisable

### Performances et température

- Vitesse de traitement améliorée
- Contournement du plafond de performances SIOP
- Réglage manuel de la plage de fréquence du GPU, selon les fréquences prises en charge par l'appareil
- Réglage de la marge thermique des jeux
- Contrôles thermiques SDHMS cachés

### Interface système

- Mémorisation de la position et de la taille des fenêtres contextuelles
- Utilisation de l'écran externe complet une fois l'appareil déplié
- Fréquence de rafraîchissement par appli
- Plages de fréquence distinctes pour l'écran principal et l'écran externe
- Format d'affichage personnalisé par appli
- Proportions de l'affichage fractionné
- Contenu de l'écran externe

### Applis et écrans pliants

OneLab propose actuellement des adaptations grand écran, à volets ou semi-pliées pour 19 applis,
dont Ctrip, QQ, Bilibili, Xiaohongshu, Instagram, TikTok, NetEase Cloud Music et Lark.

- Convertit les déclarations pour écran pliant de certaines applis en règles d'affichage fractionné Samsung
- Améliore les volets natifs de QQ, ITHome, Hupu et Tongcheng Travel, et leur liaison avec les options Samsung
- Active les dispositions grand écran ou écran pliant existantes de Bilibili, Bilibili International,
  Baidu, Xiaohongshu, Kuaishou et Xiaomi Store
- Active les commentaires vidéo latéraux dans Instagram et TikTok
- Prend en charge le volet latéral en mode portrait de TikTok et évite que le panneau des lives masque la vidéo
- Transmet la position de pliage du Samsung Fold au lecteur semi-plié intégré à NetEase Cloud Music
- Permet de régler les proportions des deux volets internes de Lark
- Fournit un réglage générique des proportions pour WeChat, JD.com, Coolapk, WeCom, etc.
- Intègre les règles d'affichage fractionné existantes de Xiaohongshu à la fonction Samsung

Les options de QQ, ITHome et Hupu se gèrent dans les paramètres Samsung :

> Paramètres → Fonctions avancées → Labs → Affichage fractionné des applis (App split view)

L'option expérimentale d'affichage fractionné propre à ITHome est synchronisée avec celle de Samsung.

Ces fonctionnalités n'ont pas été retirées de OneLab. Le module assure toujours en arrière-plan la
détection du pliage, les règles, la synchronisation des états et les proportions ; seules les
options sont centralisées dans les paramètres Samsung.

L'appli doit déjà contenir la disposition grand écran ou à volets correspondante : OneLab ne peut
pas en créer une complète. Il est recommandé d'utiliser une version récente de l'appli.

### Expérimental

- Affichage de Gallery Labs (Galerie Samsung)
- Traduction facultative de Gallery Labs en chinois simplifié
- Paramètres de rejet tactile des bords de l'écran externe

La traduction de Gallery Labs ne dépend pas d'une version précise de Galerie. Les éléments existants
restent en général traduits après une mise à jour tant que leur nom ne change pas. Les nouveaux
éléments non couverts restent en anglais, sans incidence sur les autres.

## Prérequis

- Appareil Samsung sous One UI
- Android 13 ou version ultérieure
- Root
- LSPosed, API Xposed 100

Certaines fonctionnalités dépendent de services Samsung, du matériel ou de la version des applis
ciblées ; leur comportement peut donc varier d'un appareil à l'autre.

## Langue

OneLab est disponible en chinois simplifié, chinois traditionnel, anglais, coréen et français.

L'appli suit la langue du téléphone. Pour la choisir séparément, utilisez le réglage de langue par
appli d'Android 13+ : **Paramètres › Applications › OneLab › Langue**, ou l'entrée **Langue** de la
page Apparence de OneLab, qui ouvre le même écran.

## Installation

1. Compilez cette version (voir plus bas) et installez l'APK. L'APK officiel
   [OneLab 1.4](https://github.com/pigerzhu/OneLab/releases/download/v1.4/OneLab-v1.4.apk)
   ne contient pas la traduction française.
2. Activez OneLab dans LSPosed.
3. Configurez le périmètre (scope) selon les fonctionnalités réellement utilisées.
4. Redémarrez l'appli concernée ; redémarrez le téléphone si le framework système ou un service
   système Samsung est concerné.
5. Ouvrez OneLab et configurez les fonctionnalités souhaitées.

Une version compilée par vos soins n'a pas la même signature que l'APK officiel : désinstallez
d'abord ce dernier, Android refusant sinon la mise à jour.

N'activez pas en même temps des modules qui modifient les mêmes réglages ou accrochent les mêmes
méthodes. Conservez l'APK précédent avant une mise à jour afin de pouvoir revenir en arrière.

## Signaler un problème

Utilisez « Diagnostic et retours » dans les réglages de OneLab :

1. Appuyez sur « Démarrer l'enregistrement ».
2. Reproduisez le problème.
3. Appuyez sur « Arrêter l'enregistrement ».
4. Appuyez sur « Générer et partager ».

Le rapport est enregistré dans `Download/OneLab/`. Joignez également à votre issue :

- La version de OneLab
- Le modèle du téléphone et la version de One UI
- Le nom et la version de l'appli ciblée
- Le périmètre LSPosed
- Des étapes de reproduction claires
- Le résultat attendu et le résultat obtenu
- Le rapport de diagnostic

Le rapport filtre les champs sensibles courants liés aux comptes et au réseau, mais il est
conseillé d'en vérifier le contenu avant de l'envoyer.

Il contient aussi un instantané de la liste Samsung d'affichage fractionné, une comparaison de
l'éligibilité et des proportions des applis, ainsi que l'état de l'appareil.

## Compilation

Le projet utilise le Gradle Wrapper :

```sh
./gradlew :app:assembleDebug
```

Sous Windows : `.\gradlew.bat :app:assembleDebug`. L'APK est généré dans :

```text
app/build/outputs/apk/debug/
```

## Avertissement

OneLab contient des fonctionnalités système expérimentales. De mauvais réglages thermiques, de
performances ou de fenêtres peuvent provoquer une surchauffe, une consommation accrue, des plantages
ou des défauts d'affichage. Activez une option à la fois et vérifiez le résultat ; en cas de
problème, désactivez d'abord la fonctionnalité concernée, puis redémarrez l'appareil.
