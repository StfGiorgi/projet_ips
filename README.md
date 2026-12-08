# projet_ips
Le projet IPS permet d'observer l'IPS moyen, mini et maxi des établissements du Rhône (Lycées et Collèges) *IPS : Indice de Position Sociale

## les données
ips-lycees-rhone.csv
ips-colleges-rhone.csv
source : DEPP, data.education.gouv.fr
Licence : Licence Ouverte 2.0
Fichiers à copier dans le dossier projet_ips\data

# Installer
Depuis le dossier du projet ouvert dans VS Code :

```bash
uv venv
uv pip install -r requirements.txt
```

## lancer

```bash
uv run python main.py


la sortie : 
Niveaux : 2
     niveau  etablissements  ips_moyen  ips_median  ips_min  ips_max
0  collèges             173      110.8       110.5     69.1    154.1
1    lycées             115      112.1       114.7     69.6    153.3
```

## Résultats

niveau,etablissements,ips_moyen,ips_median,ips_min,ips_max
collèges,173,110.8,110.5,69.1,154.1
lycées,115,112.1,114.7,69.6,153.3

Le niveau IPS max est équivalent dans les 2 types d'établissements alors qu'il y a moins de lycées.
Le niveau social des lycéens est supérieur aux collégiens
