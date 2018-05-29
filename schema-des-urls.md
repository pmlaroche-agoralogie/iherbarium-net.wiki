Les url actuelles sont de la forme : 

http://www.iherbarium.fr/observation/data/Galinsoga-parviflora-Cav-17519
apres /observation/data/, seul le code final apres le tiret est utilisé
cette url affiche une synthèse de l'observation

http://www.iherbarium.fr/choix-dune-etiquette/herbier-support/?numero_observation=7465&check=456789&template=compact
affiche une etiquette à imprimer

des urls de type affichent les images avec l'auteur et la licence
http://www.iherbarium.fr/scripts/large.php?name=photo_39930_observation_17570.jpg

les appels 
http://www.iherbarium.fr/?addzoom=1&area_limitation=circle:-37.79999,145.0129,0.04
on peut aussi ecrire &area_limitation=areaname:30960
rajoutent des informations dans cookies ou variables de session (durée 24h), qui filtrent ensuite toutes les requetes

http://www.iherbarium.fr/accueil/?addzoom=1&species_limitation=species:50215111

http://www.iherbarium.fr/accueil/?remove=1&area_limitation=null
remets le filtre à zero

http://www.iherbarium.fr/carte/?no_cache=1
affiche une carte avec les dernieres observations (repondant eventuellement au filtre)


http://www.iherbarium.fr/?id=36&area_limitation=areaname:30960
montre une page d'inventaire : la carte avec des observatiosn récentes, et en dessous une synthese des observations

http://www.iherbarium.fr/?id=indicators&setid=16
montre des indicateurs