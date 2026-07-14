# **Compilation libdrm-rockchip sur Ubuntu aarch64**

[https://gemini.google.com/app/a9daf88ade2bb0c1](https://gemini.google.com/app/a9daf88ade2bb0c1)

*User prompt: Évalues la possibilité de réussite à compiler ce dépôt github qui est un fork, https://github.com/Trak-unixbased/libdrm-rockchip avec et sous ubuntu 26.04 aarch64, processeur RK3588, indiques les prérequis et packages nécessaires et la faisabilité que cela fonctionne avec la version de python de ubuntu 26.04*

Response: La compilation de ce fork de libdrm-rockchip sur une architecture aarch64 (RK3588) sous Ubuntu 26.04 est **hautement réalisable**. Puisque tu opères directement sur l'architecture cible, l'opération s'effectue nativement, sans nécessiter de toolchain de cross-compilation.

## **Compatibilité Python 3.14 et GCC 15**

Deux éléments de l'environnement Ubuntu 26.04 LTS sont à prendre en compte pour cette compilation :

1. **Python 3.14 :** Il n'y a aucun conflit. Ubuntu 26.04 intègre Python 3.14 et applique la norme PEP 668 (qui bloque les installations pip globales). Cependant, meson (le système de build de libdrm) supporte parfaitement cette version de Python. En installant meson via les dépôts APT classiques, il fonctionnera nativement de concert avec le Python système sans exiger d'environnement virtuel (venv).  
2. **GCC 15 (Point de vigilance) :** Le compilateur par défaut d'Ubuntu 26.04 est GCC 15, qui applique des règles beaucoup plus strictes sur le standard C (C23 par défaut). Si le code de ce fork s'avère un peu ancien, la compilation pourrait échouer sur des *warnings* traités comme des erreurs. En cas de blocage de ce type, il te suffira d'assouplir le compilateur lors du setup en ajoutant l'argument \-Dc\_args=-Wno-error ou \-Dc\_args=-std=gnu11.

## **Prérequis et paquets nécessaires**

Il te faut la chaîne de compilation matérielle classique, l'outillage de build, et les en-têtes (headers) liés au Direct Rendering Manager et aux bus d'interface.

`sudo apt update`  
`sudo apt install git build-essential meson ninja-build pkg-config libpciaccess-dev libudev-dev libpthread-stubs0-dev python3`

## **Procédure de compilation**

**1Cloner le dépôt localement**

`git clone https://github.com/Trak-unixbased/libdrm-rockchip.git`  
`cd libdrm-rockchip`

**2Configurer l'environnement de build**

L'option prefix assure l'intégration de la librairie au système

`meson setup builddir --prefix=/usr` 

*Note : Ce fork active très probablement les spécificités Rockchip (RGA/VOP2) nativement. Si tu remarques qu'elles manquent, tu pourras relancer cette commande en ajoutant l'argument \-Drockchip=true.*

**3Lancer la compilation Ninja**

`ninja -C builddir`

**4Installer les binaires**

`sudo ninja -C builddir install`

---

*User prompt: Quelles sont les commandes pour vérifier que le système graphique utilise bien la version de libdrm-rockchip que je viens de compiler au lieu de celle par défaut d'Ubuntu ?*

Response: Pour valider que ton système utilise bien ta version fraîchement compilée et non celle des dépôts d'Ubuntu, la vérification doit se faire à trois niveaux : l'emplacement des fichiers, le cache de l'éditeur de liens dynamiques, et l'espace mémoire des processus actifs.

Voici les commandes étape par étape.

## **1\. Vérifier l'emplacement et l'horodatage des fichiers**

Ubuntu utilise une architecture multiarch. Les bibliothèques systèmes sont généralement dans /usr/lib/aarch64-linux-gnu/. Selon la configuration exacte du meson.build du fork, ton installation a pu se faire soit dans ce répertoire (écrasant l'ancienne), soit dans /usr/lib/ (créant un doublon).

Vérifie les dates de modification pour confirmer que les fichiers présents sont bien ceux de ta compilation (ils doivent dater de quelques minutes) :

`ls -la /usr/lib/aarch64-linux-gnu/libdrm_rockchip.so* /usr/lib/libdrm_rockchip.so* /usr/local/lib/aarch64-linux-gnu/libdrm_rockchip.so* 2>/dev/null`

**Attention au piège classique :** Si tu vois la nouvelle version dans /usr/lib/ et l'ancienne dans /usr/lib/aarch64-linux-gnu/, Ubuntu continuera de privilégier l'ancienne en raison de la priorité des chemins multiarch. Si c'est le cas, il faudra supprimer manuellement la version multiarch ou relancer l'installation avec meson setup builddir \--prefix=/usr \--libdir=lib/aarch64-linux-gnu.

## **2\. Vérifier le cache du linker (ldconfig)**

Même si les fichiers sont au bon endroit, le système se base sur le cache de ldconfig pour lier les bibliothèques. Mets à jour le cache et vérifie le chemin effectif :

`# Force la mise à jour du cache des bibliothèques partagées`  
`sudo ldconfig`

`# Interroge le cache pour voir quel chemin est retenu`  
`ldconfig -p | grep libdrm_rockchip`

La sortie doit pointer vers le chemin exact de ta nouvelle bibliothèque.

## **3\. Vérifier les processus actifs en RAM (Runtime)**

Si tu as compilé la bibliothèque depuis ton interface graphique (Mutter/Wayland, Xorg, ou Weston), le serveur d'affichage utilise toujours l'ancienne version chargée en mémoire vive.

Pour voir quelle version exacte est actuellement exploitée par les processus en cours :

`lsof | grep libdrm_rockchip.so`

Ou, pour cibler directement la cartographie mémoire de ton compositeur (par exemple, si tu utilises GNOME) :

`grep libdrm_rockchip /proc/$(pidof gnome-shell)/maps`

Si le chemin pointé est l'ancien (ou si tu as écrasé le fichier mais que le processus tourne toujours), **un redémarrage de ta session graphique ou un sudo systemctl restart gdm (ou l'équivalent de ton display manager) est impératif** pour que le système bascule sur la nouvelle librairie.

## **4\. Test fonctionnel (modetest)**

La suite libdrm inclut des outils de diagnostic. Pour t'assurer que ta nouvelle librairie communique correctement avec le module noyau (KMD) rockchip-drm du RK3588, lance un test direct sur le module :

`modetest -M rockchip`

Si la commande s'exécute avec succès et te liste la topologie du GPU/VOP2 de ton RK3588 (les CRTCs, les encodeurs et les connecteurs), ta librairie est non seulement chargée, mais elle est pleinement opérationnelle.

---

