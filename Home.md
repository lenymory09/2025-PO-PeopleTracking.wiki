# IA - Dectection de personnes 

--- 

## Introduction

---
Ce projet est une application de détection de tracking et de reconnaissance de personne multi-caméra avec IA permettant d'afficher 
le nombre de personnes qui vont devant la caméra et qui enregistre les heures de passage devant la caméra.

# installation  
⚠️**Recommandé de passé ces étapes sur le mac**⚠️
## Installation debian 12 + pilote NVIDIA (pc de test) 

1. Crée un media d'installation debian 12
2. Installation simple sans caractéristique spécial 
3. mettre a jours le system 

``` bash
sudo apt update && sudo apt upgrade 
```
4. Ajoute les dépôts (pour installée les drivers nvdia) : 
``` bash
sudo nano /etc/apt/sources.list
```
- Ajoute `contrib non-free non-free-firmware` à la fin de chaque ligne deb puis rechargée les dépots.

``` bash
sudo apt update
```

5. Installe les paquets nécessaires :

``` bash
sudo apt install linux-headers-$(uname -r) build-essential dkms
```

6.  Installer le driver NVIDIA  :

``` bash
sudo apt install nvidia-driver firmware-misc-nonfree
```
- puis redémarrée 
  
7. Vérifier que le driver est actif :

``` bash
nvidia-smi
```

## Installation de cuda 

1. Télécharge le dépôt CUDA depuis NVIDIA (trouvée sur le site de NVDIA)

```bash
wget https://developer.download.nvidia.com/compute/cuda/13.0.0/local_installers/cuda-repo-debian12-13-0-local_13.0.0-580.65.06-1_amd64.deb
sudo dpkg -i cuda-repo-debian12-13-0-local_13.0.0-580.65.06-1_amd64.deb
sudo cp /var/cuda-repo-debian12-13-0-local/cuda-*-keyring.gpg /usr/share/keyrings/
sudo apt-get update
sudo apt-get -y install cuda-toolkit-13-0
sudo apt update
```

2. install de cuda  

```bash
sudo apt install cuda
```
3. Ajoute CUDA au Chemin :

```bash
echo 'export PATH=/usr/local/cuda/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc
```

## installation de la base de données
 
1. Prend l'image docker sur Docker Hub (biensur docker doit être préinstallée)

``` bash  
 docker pull mysql:oraclelinux9
```
2. Crée le conteneurs de la db
``` bash
docker run --name mysql-porte-ouvert -p 3306:3306 -e MYSQL_ROOT_PASSWORD=Admlocal1 -d mysql:oraclelinux9
```
3. verifiée que le conteneurs tourne bien
 
``` bash
docker ps
```
⚠️** si toute ces étapes sont faites il suffit de démarrer le bon conteneur soit en ligne de commande ou via interface⚠️
# Documentation caméra réseau

## Etapes


 1. Installer windows (ubuntu non fonctionnel) sur un pc


 2. Connecter vous au bon réseau grâce au routeur que vous avez branché et allumé


 3. Installer OBS studio sur windows avec le .exe sur leur site web (https://obsproject.com/). Pour le mac il suffit de l'installer le apple.dmg


 4. Pour Installer DistroAV sur Mac il suffit de faire cette commande dans le terminale  
  ```bash
   brew install --cask distroav
```

 5. mettre à jour le Programme d'installation d'application pour pouvoir utiliser winget


 5. Installer NDI grâce au github distroav. Copier la ligne de commande pour l'installation et la lancer dans un cmd (lien du github https://github.com/DistroAV/DistroAV)


 6. Créer un auto-logon à la session grâce à l'app autologon disponible sur cette description de vidéo (https://www.youtube.com/watch?v=oIyXCEzKvE0) donnée l'utilisateur et le mdp c'est tout


 7. Lancer obs à chaque démarrage de session en apppuiant sur Win + R → tape shell:startup puis créer un raccourcie et indique ce chemin de déstination (C:\Program Files\obs-studio\bin\64bit\obs64.exe
)


8. Active le bureau à distance dans les paramètres windows 


9. Donnée des IP fixes aux différants pc pour évité les problèmes par la suite et pouvoir utiliser le bureau à distance 


10. Modifier le bouton d'alimentation dans le panneau de config (afficher par grandes icônes,option d'alimentaion, choisir l'action des boutons d'alimentation, arrêt)


11. Allez dans les paramètres d'obs et changer la résolution de sortie


12. Allez dans les outils obs et cliquez sur NDI (cochez sortie et remplissez le champs nom)


13. créer une nouvelle source de votre choix et vérifier qu'elle s'affiche bien et que tout fonctionne 


14. Il suffit plus qu'a affiché la source sur le pc récepteur avec la source NDI et choisir le bon nom 



## Problèmes 

 * En cas de problème avec obs vérifier si le réseau bloque l'envoie du flux et si nécessaire créer un réseau interne pour empêcher cela 

 * Si le flux ne s'affiche pas il faut se connecter en bureau à distance et vérifier que obs et bien lancé sur l'écran d'accueil 

## installation IA 
### install conda 

1. se rendre sur le site web de conda 

``` url 
https://anaconda.org/anaconda/conda
``` 
<img width="1907" height="946" alt="conda" src="https://github.com/user-attachments/assets/d0bb0259-53b5-421a-a2d9-d295c0a9cfb5" />

2. démarer l'application **AnaConda Prompt**
3. crée un environnement virtuel python dans anaconda Prompt (pendant la création de l'environnement il nous demande si on veux proceed on met y )

```bash  
conda create -n environnement python=3.10
``` 

4. activée l'environnement 

```bash  
conda activate environnement
``` 

### Install du projet github  
1. Cloner / Télécharger le projet. :
```bash
git clone https://github.com/lenymory09/2025-PO-PeopleTracking
cd 2025-PO-PeopleTracking
```

2. Créer un environnement conda et installer les dépendances python : 
```bash
conda create --name people_tracking python=3.10
conda activate people_tracking
pip install -r requirements.txt
```
3. Téléchargement des modèles pour la ReID et la détection.
```bash
python download_models.py
```

4. Cloner le dépot DeepSort.
```bash
cd tracking
git clone https://github.com/nwojke/deep_sort
cd ..
```

5. Créer un fichier .env à la racine avec le mdp et la db à utiliser :
```text
MYSQL_USER=root
MYSQL_PASSWORD=<mot de passe de la section>
MYSQL_DB=IA_DB
MYSQL_HOST=localhost
```

6. Installer la police `gui/fonts/ScienceGothic-Variable.ttf`

7. Modifier le fichier /Desktop/2025-PO-PeopleTracking/config.yaml pour mettre les cameras :
```yaml
video:
  max_videos: 2
  sources: [0,1] # caméras
  # sources: ["videos_exemples/MOT17-1.webm", "videos_exemples/MOT17-2.webm"] # ou des vidéos
```
- Les chiffres `[0,1]` correspondent aux caméras à utiliser.

> Le fichier **config.yaml** permet de configurée l'ia commme le modèle utilisée, le mode CPU, CUDA ou MPS(gpu)  
 
8. Lancer le projet.
```bash
python main.py sous le dossier Desktop/2025-PO-PeopleTracking
```
## Installation caméra réseau 
### Etapes


 1. Installer windows (ubuntu non fonctionnel) sur un pc


 2. Connecter vous au bon réseau grâce au routeur que vous avez branché et allumé


 3. Installer OBS studio sur windows avec le .exe sur leur site web (https://obsproject.com/). Pour le mac il suffit de l'installer le apple.dmg


 4. Pour Installer DistroAV sur Mac il suffit de faire cette commande dans le terminale  
  ```bash
   brew install --cask distroav
```

 5. mettre à jour le Programme d'installation d'application pour pouvoir utiliser winget


 5. Installer NDI grâce au github distroav. Copier la ligne de commande pour l'installation et la lancer dans un cmd (lien du github https://github.com/DistroAV/DistroAV)


 6. Créer un auto-logon à la session grâce à l'app autologon disponible sur cette description de vidéo (https://www.youtube.com/watch?v=oIyXCEzKvE0) donnée l'utilisateur et le mdp c'est tout


 7. Lancer obs à chaque démarrage de session en apppuiant sur Win + R → tape shell:startup puis créer un raccourcie et indique ce chemin de déstination (C:\Program Files\obs-studio\bin\64bit\obs64.exe
)


8. Active le bureau à distance dans les paramètres windows 


9. Donnée des IP fixes aux différants pc pour évité les problèmes par la suite et pouvoir utiliser le bureau à distance 


10. Modifier le bouton d'alimentation dans le panneau de config (afficher par grandes icônes,option d'alimentaion, choisir l'action des boutons d'alimentation, arrêt)


11. Allez dans les paramètres d'obs et changer la résolution de sortie


12. Allez dans les outils obs et cliquez sur NDI (cochez sortie et remplissez le champs nom)


13. créer une nouvelle source de votre choix et vérifier qu'elle s'affiche bien et que tout fonctionne 


14. Il suffit plus qu'a affiché la source sur le pc récepteur avec la source NDI et choisir le bon nom 



### Problèmes 

 * En cas de problème avec obs vérifier si le réseau bloque l'envoie du flux et si nécessaire créer un réseau interne pour empêcher cela 

 * Si le flux ne s'affiche pas il faut se connecter en bureau à distance et vérifier que obs et bien lancé sur l'écran d'accueil 

## Fonctionnement
## Fonctionnement
1. Lecture de l'image de la caméra.
2. YOLO détecte tous les objets dans la frame.
- On filtre pour garder uniquement la classe **person**.
- Chaque détection contient :
  - bounding box `(x1, y1, x2, y2)`
  - score de confiance
  - classe
3. Génération des features avec OSNet-AIN
- Chaque personne détectée est :
  - recadrée
  - redimensionnée
  - normalisée
- L’image est passée dans **OSNet-AIN**, qui génère un **embedding** :
  - vecteur de 512 ou 2048 valeurs
- Cet embedding représente la “signature” unique d’une personne.
4. Tracking des personnes sur l'image par rapport aux features.
Basé sur :
  - positions des bbox
  - mouvement
  - cohérence temporelle
- Donne un ID par suivi temporel.
5. 2e caméra utilisé pour le comptage des personnes qui rentre.
6. Si les personnes viennent d'arriver sur le plan alors il les réidentifie avec OSNet AIN. 
- Si l’embedding correspond à une identité existante :
- attribution du même ID global.
- Sinon :
  - création d’un **nouvel ID global**
  - ajout dans la galerie.
7. Mise à jour de la galerie de features.
8. Dessiner des boîtes pour les personnes avec leur ID sur l'image
9. Affichage de l'image dans la GUI PySide6 (Qt)
- Conversion BGR → RGB → `QImage`.
- Transformation en `QPixmap`.
- Affichage via :
  - `QLabel`
  - ou un widget Qt personnalisé.


## ressource : 

### hardware : 

- 1x mac studio
- 3x caméra (Modèle)
- 2x nuc
- Pc de test (2 carte graphique)
  - 1x NVDIA 3060
  - 1x NVDIA 3090

### Projet GitHub utilisée : 

- https://github.com/baseershah7/Multi_Camera_Surveillance_Person_Reid_Tracking
- https://github.com/nwojke/cosine_metric_learning
- https://github.com/nwojke/deepsort
- https://github.com/KaiyangZhou/deep-person-reid
- https://medium.com/@serurays/object-detection-and-tracking-using-yolov8-and-deepsort-47046fc914e9

### Apprentis  

- Chapuis Dario
- Chevalier Timéo
- Joly Mathys
- Mory Leny

### coordinatrice 

- Fallet Myriam


---

