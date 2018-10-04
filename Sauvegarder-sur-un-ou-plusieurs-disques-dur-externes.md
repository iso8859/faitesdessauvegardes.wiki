D'abord préparez vos disques dur.
Créez un dossier "SauvegardeDuplicati" et créer un fichier qui se nomme disk1.txt, disk2.txt
Il faudra créer autant de profil de sauvegarde que vous avez de disques.

1) [Installer Duplicati](Duplicati)
2) Ouvrez duplicati

![Open](../raw/master/images/duplicati5.png)

3) Branchez votre disque dur externe
4) Appuyez sur **+ Ajouter sauvegarde**
![Ajouter](../raw/master/images/disk1-1.png)
5) Donnez un nom à votre sauvegarde. Mettez une clé de cryptage que vous ne perdrez jamais car sans elle vous ne pourrez jamais relire vos sauvegardes. Mon conseil : utiliser votre adresse postale ou votre livre préféré, ou votre film...
![Nom](../raw/master/images/disk1-2.png)
6) Montrez le disque dur externe que vous venez de brancher. Lettre E pour moi. Puis appuyez sur suivant.

Si vous ciblez plusieurs disques c'est ici qu'il faut mettre

--alternate-destination-marker = disk1.txt

--alternate-target-paths = *:\SauvegardeDuplicati

Comme chemin de destination mettez ce que vous voulez, à vous de créer ce dossier sur les deux disques. Sur le disque 1 vous créez un fichier disk1.txt dans le dossier SauvegardeDuplicati. Sur le disque 2 pareil mais avec le fichier disk2.txt

Sur le second profil de sauvegarde vous mettre bien entendu disk2.txt. 

Lors du fonctionnement Duplicati va remplacer *:\SauvegardeDuplicati par 
* c:\SauvegardeDuplicati
* d:\SauvegardeDuplicati
* e:\SauvegardeDuplicati
* etc... 
et va retenir le premier dossier qui contient le marker (disk1.txt ou disk2.txt)

![Destination](../raw/master/images/disk1-3.png)
7) Données source : c'est maintenant qu'il ne faut pas se tromper et oublier un dossier à sauvegarder. Si vous ne savez pas choisissez "Home" qui sauvegardera tous les dossiers essentiels (Mes documents, Mes images, Mes vidéos, Bureau...)
![Source](../raw/master/images/disk1-4.png)
8) Planification. Laissez les valeurs proposés, ainsi vous aurez une sauvegarde automatique une fois par jour.
![Planification](../raw/master/images/disk1-5.png)
9) Enfin combien de temps conserver les documents supprimés. A vous de choisir la bonne valeur.
![Options](../raw/master/images/disk1-6.png)

C'est terminé, votre sauvegarde va commencer.

L'erreur à ne pas faire est de copier la sauvegarde du disque A sur le disque B. En effet si la sauvegarde est mauvaise vous recopiez l'erreur.