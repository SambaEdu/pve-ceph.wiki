FreeNAS a été choisi pour le serveur de sauvegarde. Les pages suivantes décrivent son installation.

**Côté disque système**

Il existe deux possibilités :
- mettre une carte SD sur l'emplacement disponible dans le serveur
- mettre deux clés USB sur les emplacements disponibles dans le serveur ou en arrière du serveur

Le système d'exploitation ne prend pas beaucoup d'espace.

**Côté réseau**

Il existe deux possibilités : Agrégat LACP de lien sur le VLAN pédagogique ou Agrégat LACP de lien sur des ports rocades. Côté switch, il faut penser à configurer les ports des switchs en mode agrégats de lien LACP avec les bons VLANS tagged et untagged.

**Côté stockage**

On choisira le raidz1 qui propose le meilleur compromis entre performance et redondance des données. La perte d'un disque dur n'entraine pas la perte des données.