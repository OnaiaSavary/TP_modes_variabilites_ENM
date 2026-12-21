# TP : modes de variabilité interne et téléconnexions

Ce TP porte sur l'Oscillation Atlantique Nord (NAO), son lien avec le climat européen, et l'indice El Niño, à partir d'une analyse en composantes principales (ACP).

## Récupération du TP

Créez un répertoire sur votre ordinateur, ouvrez un terminal dans ce répertoire, puis suivez la section qui vous concerne.

### À l'ENM

```bash
git clone https://github.com/OnaiaSavary/TP_modes_variabilites_ENM.git
cd TP_modes_variabilites_ENM
# télécharger les données (voir plus bas), puis :
jupyternb37 notebook_students_mode_var.ipynb
```

### Chez soi

Il faut avoir installé [git](https://git-scm.com/downloads) et [Miniforge](https://conda-forge.org/download/) (qui fournit `conda`). Sous Windows, utilisez le « Miniforge Prompt ».

```bash
git clone https://github.com/OnaiaSavary/TP_modes_variabilites_ENM.git
cd TP_modes_variabilites_ENM
# télécharger les données (voir plus bas), puis :
conda env create -f environment.yml
conda activate tp_modes
jupyter notebook notebook_students_mode_var.ipynb
```

L'environnement ne se crée qu'une fois. Les fois suivantes, placez-vous dans `TP_modes_variabilites_ENM`, puis lancez les deux dernières commandes.

Gardez une connexion internet : les traits de côte des cartes sont téléchargés à la première utilisation.

## Téléchargement des gros fichiers de données

La plupart des données sont déjà dans le dossier `data/`. Il reste deux fichiers à télécharger.

**Une seule fois**, depuis le dossier `TP_modes_variabilites_ENM` et **avant de lancer le notebook**, exécutez :

```bash
curl -fL -o data/era5_tas_monmean_sstgrid.nc https://github.com/OnaiaSavary/TP_modes_variabilites_ENM/releases/download/donnees/era5_tas_monmean_sstgrid.nc
curl -fL -o data/SST_anom.nc https://github.com/OnaiaSavary/TP_modes_variabilites_ENM/releases/download/donnees/SST_anom.nc
```

## Rendu

Renommez votre notebook `notebook_VOTRE_NOM.ipynb` et envoyez-le au prof

## Contact

Onaïa Savary (onaia.savary@meteo.fr)
