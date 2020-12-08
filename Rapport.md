## Point of regard

#### Le projet

Il nous a été demandé de réaliser un projet dans le cadre du cours de Traitement des signaux et données. Ce projet consiste en l'incrustation d'un marqueur sur une vidéo. Ce marqueur représente le point d'attention d'une personne préalablement enregistré et dont les données se trouvent dans un fichier texte appelé "[Test You Awareness eyes data.txt](https://github.com/AllanFontaine/Eye_Tracker/blob/main/projet/Test%20Your%20Awareness%20eyes%20data.txt)". Notre objectif est dans l'absolu de rendre l'incrustation du point la plus fidèle possible tout en lissant les possibles saccades dû au mouvement parfois erratique de l'oeil. Il nous a été demandé en parrallèle de cela, de mettre en avant les points ou l'oeil se retrouvait le plus souvent présent, par le biais par exemple d'une Heatmap.
Nous avions la liberté de choix quant à la façon de faire.

#### Outils utilisés

Pour la réalisation de ce projet nous avons utilisé plusieurs outils pour nous coordonner ainsi que pour réaliser le projet en tant que tel. 
- Pour la communication au sein de l'équipe nous avons utilisé principalement deux outils : __messenger & discord__.
  - __Messenger__ pour communiquer rapidement en cas de question ou pour planifier des réunions discord si le besoin s'en faisait ressentir.
  - __Discord__ pour pouvoir discuter de l'avancée du projet, confronter nos recherches de solutions et en tiré la ou les meilleures. Mais nous avons aussi utilisé discord comme outil collaboratif pour pouvoir travaillé ensemble de manière efficace via partage d'écran notamment.Cela nous a permis d'être plus efficace et de permettre une meilleure entraide entre les membres du groupe.
- Pour ce qui est du logiciel utilisé pour la réalisation du cas pratique en tant que tel nous avons décidé d'utiliser __matlab__, étant donné que c'est un logiciel que nous apprenons via nos cours pratique. Il nous a donc semblé logique et plus pratique d'utiliser ce dernier pour résoudre le cas pratique nous ayant été donné.

#### Fil rouge et raisonnement

Au tout départ, le projet nous apparaissait vraiment flou et nous étions perdu dans la compréhension de ce qu'il fallait faire. Une fois compris ce qu'il nous était demandé, nous avons commencé à nous attaquer au projet par l'isolation des données qui nous intéressait dans le fichier "Test Your Awareness eyes data.txt". Le fichier contenait beaucoup de données dont seulement 5 colonnes nous intéressaient : _time, l-por-x, l-por-y, r-por-x, r-por-y_.<br>Nous avons donc créé un programme permettant de récupérer ces infos pour pouvoir nous en servir par après.
En parrallèle nous travaillions sur un programme permettant de découper la vidéo en frames et sur un autre pour remettre ces frames en vidéo.
Une fois récupérer les infos nécessaires nous avons testé plusieurs manières d'ajouter un marqueur sur une image et une fois cela fait nous avons fait la même pour toutes les images de la vidéo.
La dernière étape consistait dans la détermination et l'utilisation d'un filtre, utilisé pour rendre le déplacement du marqueur moins erratique tout en recherchant en parrallèle un moyen de faire une heatmap de l'emplacement du marqueur sur toute la durée de la vidéo. Nous nous sommes séparé en deux équipe pour cette dernière étape.<br>Tout au long du projet nous nous sommes heurté à des difficultés de compréhension des informations trouvé sur le web étant donné que c'est nos premiers pas avec Matlab et dans le traitement de signal. Nous avons travaillé majoritairement tous ensemble mais nous nous séparions parfois en deux groupes pour travailler sur certains aspects du projet.

#### Explication du code

Nous avons décidé de diviser le projet en plusieurs fichiers afin de délimiter clairement les grandes parties du projet : 
- Extraction des données du fichier texte
- Extraction des frames de la vidéo 
- Application d’un filtre sur les données 
- Ajout de marqueur sur les images 
- Création de la vidéo sur base des nouvelles images
- Création d'une Heatmap reprennant les points de passages du marqueur<br>

_Extraction des données du fichier texte_

Nous avons donc commencé par exécuter le programme du fichier « text_extrait.m ». Ce programme ouvre le fichier texte et enregistre individuellement la première ligne qui contient le titre des colonnes et la troisième ligne, qui contient le début des données qui nous intéressent. 
Le but de ce programme est d’extraire toutes les données qui nous sont utiles (_time, l-por-x, l-por-y, r-por-x, r-por-y_) du fichier texte. Pour ce faire, nous avons utilisé la commande textscan. Cette dernière demande le format exact du tableau (sous la forme d’une string qui représente chaque colonne par un %s (string) ou %f (float) selon le type de donnée stockées dans la colonne). Le fichier contenant beaucoup d'infos dont seulement une partie nous intéressait, nous avons préféré automatisé le processus. 
Pour cela nous avons transformé chaque donnée de la troisième ligne par des 0 et des 1. Ensuite, grâce à « fmt », nous pouvions créer la string en précisant que 0 est une string et 1 est un float (A VERIFIER SUR MATLAB). Enfin, il ne nous restait plus qu’à récupérer les colonnes nécessaires en utilisant la commande « find » qui nous donna l’index des colonnes convoitées.<br>

_Extraction des images de la vidéo_

Pour ce qui est de l'extraction des images de la vidéo, ce fut une partie assez aisée. Cette partie se trouve dans le fichier "VidéoFrame.m". Le programme consiste en une boucle qui tourne tant que la vidéo possède des images (while hasFrame(v), v étant la vidéo que l'on veut découper). Dans cette boucle, nous enregistrons toutes les images tirées de la vidéo grâce à la fonction "imwrite" et nous écrivons ces données dans un dossier frames. Nous avons donc constaté que la vidéo contenait 1709 frames, ce qui est cohérent par rapport à sa durée (1:09) et son nombre d'image/seconde (24.78).

_Application d'un filtre sur les données_

Pour ce qui est du filtrage des données, ce dernier se trouve dans le fichier "test_interp.m".
Lors de la récupération des informations qui nous intéressait (cf extractions des données), nous avons constaté que nous avions 33 977 données de position (en x et en y) de l'oeil du sujet test mais seulement 1709 images, soit environ 19.8 données par image. Or, nous ne pouvions mettre qu'un marqueur par image. Nous devions donc trouvé un moyen de faire concordé les informations de position avec l'image de manière la plus fidèle possible. Nous avons donc commencé par essayer de représenter nos informations sous la forme d'une fonction pour pouvoir ensuite la traitée. Nous avons donc fait deux fonctions avec comme référence le temps en abscisse et les points por_x et por_y en ordonnée. Il nous fallait ensuite récupérer 1709 points à intervalle régulier sur ces fonctions. Nous avons donc utilisé la commande « spline » qui, par interpolation, nous donne le nombre de points désiré dans la fonction x par y. (INFORMER SPLINE LINESPACE). Ensuite, avec ces données, nous pouvions utiliser le filtre de notre choix. Nous avons trouvé 3 filtres intéressants et nous avons fini par n'en utiliser que deux : Median filter et Moving average filter. Le premier retourne la valeur du milieu, et va donc toujours retourner une valeur parmi celles données à la base. Le deuxième filtre, quant à lui, va calculer la moyenne par une addition des valeurs puis une division du nombre de valeurs. Dans ce cas-ci, il est donc possible d'avoir des valeur en dehors de celles comrpises danas la fonction non filtrée et donc pas représentative de ce qui a été réellement obtenu. Pour lisser le signal, nous avons donc décidé d'utiliser les deux filtres l'un dans l'autre pour retirer le meilleur des deux. Le résultat nous est satisfaisant et nous estimons que le faire à plusieurs reprises ne peut qu’améliorer le signal final.<br>

_Ajout de marqueur sur les images et recréation de la vidéo à partir des nouvelles images_

La dernière étape pour avoir la vidéo convoitée est d’intégrer les marqueurs sur les images. Le programme se trouve dans le fichier « add_marker.m ». Il suffit de montrer l’image par un « imshow » puis de mettre en attente cette commande grâce à "hold on" afin d’apporter des modifications sur cette dernière. Nous utilisons ensuite la fonction plot pour ajouter le marqueur à l'image. Nous pouvons ensuite enregister ces images dans une variable en 4D et puis utiliser les commandes "writevideo" et "videowrite" pour reconstruire la vidéo possèdant maintenant les marqueurs. Il faut ensuite définir le ratio d'image par seconde car par défaut, ce dernier est plus élevé que le ratio de la vidéo d'origine.

_Heatmap_



#### Pistes d’amélioration

Nous avons envisagé plusieurs améliorations pour notre projet sur plusieurs aspects différents:
- __Les filtres :__  Pour le ou les filtres utilisé, nous avons remarqués qu'il en existait beaucoup de différent et nous n'avons pas eu l'occasion de tous les testés. Il est donc possible que nous soyons passé à côté d'un filtre plus efficace dans notre cas. Outre cela, nous avons essayé de rester fidèle au signal d'origine qui possède quelques points qui se retouvent en 0:0. Ne sachant pas si ces derniers devaient être considérés comme des anomalies ou comme des vrais points, nous les avons laissé car ceux-ci ne nous dérangeait pas plus que ca. Nous pouvons du coup amélioré encore la qualité du signal en faisant fi des points qui semblent incohérents avec le reste des points.
- __HeatMap :__  Pour la heatmap, nous avions envisagé de faire une heatmap progressive où l'on voyait au fur et à mesure apparaître la heatmap montrant la densité de passage du marqueur sur la vidéo mais cela aurait prit trop de temps et nous avons donc opté pour la solution actuelle et qui est un histogramme représentant la heatmap à son état final.

#### Conclusions

Nous sommes dans l'ensemble très satisfait de la réalisation de notre projet. Nous nous sommes découvert un réel intérêt pour ce genre de projet tant les résultats, malgré leur difficulté d'obtention, sont satisfaisant. Nous avons eu pas mal de difficulté à nous y mettre au départ, nous seulement parce que le projet nous parraissait complexe mais aussi par la charge de travail qui nous incombe en troisième année de bachelier, surtout avec la situation pandémique actuelle. Mais nous avons persévérer et nous sommes content de l'avoir fait. 


- __Celia Hassaine :__ Je suis assez contente du travail et de mes efforts fournis. Malgré l'appréhension que j'ai eu vis-à-vis de ce projet car il me paraissait beaucoup trop dur, j'ai réussi à réellement m'y pencher. Après l'entrevue qui nous a permis à avoir plus de précisions sur le projet, je pouvais enfin visualiser clairement où on devait aller et par quel moyen. J'ai bien évidemment fait face à de nombreux moments de doutes et de flous mais l'entraide et les différents point de vue de mon groupe m'ont permis d'avancer. J'aurais aimé avoir plus de temps pour voir plus profondément certains aspects du projet que je n'ai pas pu exploré ici. Cependant, je pense que ce projet est bon; des recherches plus détaillées n'auraient été que gourmandise.
- __Allan Fontaine :__ Je suis très content du travail effectué par mon groupe et j'ai vraiment apprécié travailler sur ce projet malgré sa difficulté d'appréhension aux premiers abords. Je me suis découvert un intérêt certain pour ce genre de projet et l'analyse de signaux, malgré le fait que je ne suis pas très bon en math. J'apprécie vraiment le fait que le projet soit quelque chose de concret et qu'on puisse mettre en pratique ce qu'on a vu en cours, tout du moins partiellement. J'ai rencontré pas mal de difficulté pour réussir avec mes camarades à faire la heatmap car nous tombions souvent sur des tutoriels peu fournit en explication. J'ai trouvé la documentation de la communauté matlab pas suffisamment accessible à des novices et j'ai eu du mal à comprendre ce qui était fait la plupart du temps. Le choix des filtres ne fut pas simple non plus, nous en avons testé plusieurs avant d'en trouver un convaincant.
- Florent Theys
- Kévin Vandenede
- Emmanuel Foureau