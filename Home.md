# IA - Dectection de personnes 

--- 

## Introduction

---
Ce projet est une application de détection de tracking et de reconnaissance de personne multi-caméra avec IA permettant d'afficher 
le nombre de personnes qui vont devant la caméra et qui enregistre les heures de passage devant la caméra.

# installation  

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

7. Modifier le config.yaml pour mettre les cameras :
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
python main.py
```
## Installation caméra réseau 
CAM-RESEAU/Doc-camera-reseau.md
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

### cordinateur 

- Fallet Myriam


---

