# Dimensionnement initial du réseau

Avant tout il faut commencer par là un cluster ne fonctionnera pas sans une conf réseau pensée pour *avant* la mise en place !

Les serveurs comportent 6 ports Gb + 1 port iLo. l'objectif est de trouver la configuration optimale en terme de perfs et de fiabilité.

En théorie il faudrait faire 4 réseaux physiques distincts : 
- reseau NET : services
- reseau SN : synchro des disques
- réseau SYNC : syncro du cluster
- réseau ILO : administration du hardware

Les réseaux SYNC et SN doivent impérativment être redondants, car sinon une coupure va tout planter.

## bande passante
### SN
l'acès aux données situées sur les autres noeuds et la répartition des données entre les noeuds se fait sur ce réseau. La pire situation est la panne d'un disque, obligeant sa reconstruction depuis un miroir. Le temps de reconstruction est : la taille du disque en Mo / le débit en Mo/s. Pour un disque de 1,2To on a `1200000/120=10000 s̀ . Soit 3H environ. Durant tout ce temps le cluster sera ralenti, et la redondance moins forte. 
En mettant 3 ou 4 liens aggrégés on tombe sous 1h, ce qui est acceptable. afin d'avoir de la redondance, il est préférable répartir les liens sur 2 switches indépendants. Si les switches ne permettent pas le LACP multi-switches, on utilise le mode 5 ou 6, qui dans notre cas d'une topologie fixe seront aussi performants et ne demandent pas de configuration des switches.
### SYNC
Ce sont les boucles de synchronisation Corosync. les noeuds échangent des infos en multicast, et s'autocontrôlent entre eux. Il est impératif que la communication passe avec une latence très faible, sinon les noeuds se désynchronisent et le cluster se bloque. Il faut absolument avoir deux boucles sur 2 switches différents. Il est déconseillé de partager physiquement les interfaces SN, en revanche sur NET cela peut marcher...
Mon expérience sur les clusters en prod que j'ai monté est que le problème vient toujours de ce lien. On n'a pas assez d'interfaces, on ne veut pas sacrifier la bande passant pour un truc qui ne srt à rien, donc on partage, et puis un jour, généralement avec une très forte charge cela se met à déconner, des noeuds se déconnectent, les vm sont figées, et là bon courage... Mieux vaut sacrifier une interface et être tranquille. 
### NET
Le réseau de service, la redondance n'est pas obligatoire, mais faire un bond avec 2 liens permettra de mieux répartir la charge. On fait du LACP et donc il faut également le configurer sur le switch (trunk sur hp/aruba, etherchannel sur cisco). On met tous les vlans utiles pour les vm dans ce lien en mode tagged. Les interfaces sur le proxmox seront donc du type bond0.x, x étant le numéro du vlan.
### iLo
soit on utilise le port dédié, soit on partage une interface de NET. Les 2 fonctionnent, le mode dédié a l'avantage de permettre de gérer de façon globale les 3 serveurs, mais il faut trois prises en plus sur un switch... En revanche ce n'est pas forcément un switch de tête de réseau. 

## proposition de config
la numérotation correspond à la numérotation iLo 
- 1 : iLo untagged vlan 1 -> SW1
- 2,3 : NET Bond mode 4 lacp tagged vlan x,y,z -> SW1
- 4,5,6 : SN Bond mode 6 -> 2 sur SW8-1 et 1 sur SW8-2
- 7 : SYNC -> SW8-2

L'ip sur serveur sera sur bond.x, qui correspond au vlan PEDA 

### Par exemple, ljoly propose :


- 4 ports du haut de gauche à droite :
-- Eno52 : sync
-- Eno51 : bond0
-- Eno50 : bond0
-- Eno49 : bond0

avec Bond0 : réseau SN pour ceph

- 3 Ports du bas de gauche à droite :
-- Port iLO
-- Eno1 : bond1
-- Eno2 : bond1
avec Bond1 : agrégat LACP vers le routeur du lycée 



### Voir la page pour la conf des switchs

### Pour la mise à jour des firmware des switchs Aruba HP-2530-8G-PoEP : 
https://h10145.www1.hpe.com/support/SupportLookUp.aspx  (mais est-ce nécessaire de les flasher ??)

# conf initiale ilo
## accès
Brancher un cable sur le port 2 et le connecter à un réseau qui fournit du DHCP, iLo doit obtenir une adresse dhcp... à laquelle on peut accéder à l'interface web avec les mdp sur les étiquettes du serveur.

Les licences sont pré saisies. Mais si reset =  effacé la licence.

Pour accéder à la console il faut utiliser soit l'applet java (n'a jamais voulu fonctionner chez moi sous linux!), soit l'appli .net à télécharger qui fonctionne très bien sur Windows, soit l'appli android très bien aussi, sauf pour le clavier !

On peut commencer par l'ajout d'un utilisateur iLo pour avoir un accès plus simple.


## configuration iLo
- on peut basculer ilo sur l'inteface 1, afin d'éviter de se tirer une balle dans le pied en configurant les switches pour NET ensuite.
- depuis le bios, accéder au controleur 440 et le passer en mode HBA
- un truc sympa : on peut définir un cdrom virtuel à partir d'une url : par exemple copier l'iso proxmox dans /var/www sur se3 et donner comme adresse `http://se3/proxmox-ve_5.2-1.iso` au boot le serveur bootera direct cette iso.


# installation de proxmox
Booter le cdrom virtuel... on installera le systmèe sur la carte sd interne de 32 GO. A ce stade ne pas s'occuper les disques.

## config spécifique HPE
Pour pouvoir accéder à la baie il faut des outils spécifiques
### installation des dépôts HPE

```
apt install curl
echo "deb http://downloads.linux.hpe.com/SDR/repo/mcp/ stretch/current non-free">/etc/apt/sources.list.d/hpe.list
curl http://downloads.linux.hpe.com/SDR/hpePublicKey2048_key1.pub | apt-key add -
apt update
apt install hponcfg hp-ams
```
### affectation des disques sur la baie
A faire une fois qu'un  des serveurs est installé, car il faut disposer des outils HPE sur le serveur.

Pour récupérer la configuration actuelle de la baie, créer un ficiher read.xml avec : 
```
<RIBCL VERSION="2.23">
<LOGIN USER_LOGIN="administrator" PASSWORD="password">
<HARD_DRIVE_ZONE MODE="read">
<READ_ZONE_TABLE/>
</HARD_DRIVE_ZONE>
</LOGIN>
</RIBCL>
```
Exécuter ensuite la commande `hponcfg -f read.xml`

Pour modifier la configuration de la baie, créer un fichier write.xml de cette forme: 
```
<RIBCL VERSION="2.23">
<LOGIN USER_LOGIN="administrator" PASSWORD="xxxxx">
<HARD_DRIVE_ZONE MODE="write">
<WRITE_ZONE_TABLE>
<TYPE_ID value="1"/>
<SEP_NODE_ID value="4"/>
<HOST_PORT value="1"/>
<BAY value="1"/>
<BAY value="2"/>
<BAY value="3"/>
<BAY value="4"/>
<BAY value="5"/>
<BAY value="6"/>
<BAY value="7"/>
<BAY value="8"/>
<HOST_PORT value="2"/>
<BAY value="9"/>
<BAY value="10"/>
<BAY value="11"/>
<BAY value="12"/>
<BAY value="13"/>
<BAY value="14"/>
<BAY value="15"/>
<BAY value="16"/>
<HOST_PORT value="3"/>
<BAY value="17"/>
<BAY value="18"/>
<BAY value="19"/>
<BAY value="20"/>
<BAY value="21"/>
<BAY value="22"/>
<BAY value="23"/>
<BAY value="24"/>
<HOST_PORT value="4"/>
<HOST_PORT value="UNASSIGNED"/>
</WRITE_ZONE_TABLE>
</HARD_DRIVE_ZONE>
</LOGIN>
</RIBCL>
```
Exécuter ensuite la commande `hponcfg -f write.xml`

## config diverses
Modifier le fichier `/etc/apt/sources.list.d/pve-enterprise.list` en mettant le dépôt pve : 
```
deb http://download.proxmox.com/debian/pve stretch pve-no-subscription
```

## config du cluster

Pour créer un cluster, il faut d'abord définir l'adresse ip et le masque réseau de l'interface réseau eno52. Redémarrer le serveur pour appliquer les modifications.

Dans datacenter, créer un nouveau cluster en précisant l'adresse ip de l'interface eno52 pour le ring0. En cliquant sur join information, vous aurez les informations nécessaires pour ajouter un noeud au cluster créé. Pour l'ajout de chaque noeud, pensez à mettre l'ip de l'interface eno52.


## config de ceph

Ajouter les dépôts ceph : 
```
pveceph install --version luminous
```
# migration des données du se3 (physique)

Méthode simple et efficace pour provisionner les données *AVANT* de migrer le serveur : 

- créer une vm sur proxmox, avec 1 disque pour /home 
- booter cette vm en pxe sur sysrcd64, passer en shell
- partitionner et formater /dev/vda1 en xfs
- mount /dev/vda1 /mnt/custom && cd /mnt/custom
- rsync -a --progress root@se3:/home/ .

et attendre... répéter  pour chaque partage à copier  (création d'un disque, partitionnement/formatage, montage du disque, copie des données distantes)

On récupérera ensuite ces disques pour se4fs lors de la migration. Il suffira alors de refaire un rsync pour synchroniser les différences éventuelles avant d'éteindre le se3.

Etant donné que Ceph a des liens de parenté avec xfs, j'ai choisi de formater les disques se3 en xfs, mais on peut faire du ext4.

# transfert d'une machine virtuelle sur un disque partagé vers ceph


Si on veut copier les disques, on clone : 

- migrer la vm vers un serveur ayant à la fois le disques iscsi et ceph (si une machine a ses disques sur un SAN iscsi, on peut la migrer à chaud vers un noeud appolo. )
- eteindre la vm (pas obligé, mais garantit la cohérence du disque lors du snapshot)
- dans l'interface choisir 'clone', et lui dire de mettre la copie sur ceph
- démarrer la nouvelle
- c'est tout ! 

# transfert d'une machine virtuelle sans disques partagés. 

dans ce cas il faut installer le client ceph sur le proxmox et le connecter au pool appolo.
Ensuite la procédure est la même que dans le cas précedent : on clone