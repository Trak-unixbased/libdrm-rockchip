Pour valider que ton système utilise bien ta version fraîchement compilée et non celle des dépôts d'Ubuntu, la vérification doit se faire à trois niveaux : l'emplacement des fichiers, le cache de l'éditeur de liens dynamiques, et l'espace mémoire des processus actifs.

Voici les commandes étape par étape.

## 1. Vérifier l'emplacement et l'horodatage des fichiers

Ubuntu utilise une architecture multiarch. Les bibliothèques systèmes sont généralement dans `/usr/lib/aarch64-linux-gnu/`. Selon la configuration exacte du `meson.build` du fork, ton installation a pu se faire soit dans ce répertoire (écrasant l'ancienne), soit dans `/usr/lib/` (créant un doublon).

Vérifie les dates de modification pour confirmer que les fichiers présents sont bien ceux de ta compilation (ils doivent dater de quelques minutes) :

```bash
ls -la /usr/lib/aarch64-linux-gnu/libdrm_rockchip.so* /usr/lib/libdrm_rockchip.so* /usr/local/lib/aarch64-linux-gnu/libdrm_rockchip.so* 2>/dev/null

```

> **Attention au piège classique :** Si tu vois la nouvelle version dans `/usr/lib/` et l'ancienne dans `/usr/lib/aarch64-linux-gnu/`, Ubuntu continuera de privilégier l'ancienne en raison de la priorité des chemins multiarch. Si c'est le cas, il faudra supprimer manuellement la version multiarch ou relancer l'installation avec `meson setup builddir --prefix=/usr --libdir=lib/aarch64-linux-gnu`.

## 2. Vérifier le cache du linker (ldconfig)

Même si les fichiers sont au bon endroit, le système se base sur le cache de `ldconfig` pour lier les bibliothèques. Mets à jour le cache et vérifie le chemin effectif :

```bash
# Force la mise à jour du cache des bibliothèques partagées
sudo ldconfig

# Interroge le cache pour voir quel chemin est retenu
ldconfig -p | grep libdrm_rockchip

```

La sortie doit pointer vers le chemin exact de ta nouvelle bibliothèque.

## 3. Vérifier les processus actifs en RAM (Runtime)

Si tu as compilé la bibliothèque depuis ton interface graphique (Mutter/Wayland, Xorg, ou Weston), le serveur d'affichage utilise toujours l'ancienne version chargée en mémoire vive.

Pour voir quelle version exacte est actuellement exploitée par les processus en cours :

```bash
lsof | grep libdrm_rockchip.so

```

Ou, pour cibler directement la cartographie mémoire de ton compositeur (par exemple, si tu utilises GNOME) :

```bash
grep libdrm_rockchip /proc/$(pidof gnome-shell)/maps

```

Si le chemin pointé est l'ancien (ou si tu as écrasé le fichier mais que le processus tourne toujours), **un redémarrage de ta session graphique ou un `sudo systemctl restart gdm` (ou l'équivalent de ton display manager) est impératif** pour que le système bascule sur la nouvelle librairie.

## 4. Test fonctionnel (modetest)

La suite `libdrm` inclut des outils de diagnostic. Pour t'assurer que ta nouvelle librairie communique correctement avec le module noyau (KMD) `rockchip-drm` du RK3588, lance un test direct sur le module :

```bash
modetest -M rockchip

```

Si la commande s'exécute avec succès et te liste la topologie du GPU/VOP2 de ton RK3588 (les CRTCs, les encodeurs et les connecteurs), ta librairie est non seulement chargée, mais elle est pleinement opérationnelle.
