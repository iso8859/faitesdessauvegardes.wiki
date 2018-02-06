La société américaine BackBlaze propose un espace de stockage sur internet.

Deux avantages face aux nombreuses offres : le coût très bas, ils ne font que cela et essayent (et réussissent) à le faire très bien. Comme Duplicati propose le cryptage vos données sont illisibles sans votre clé secrète.

Il faut donc ouvrir un compte payant chez eux et choisir l'offre B2.
[Allez sur https://www.backblaze.com/fr_FR/cloud-storage.html](https://www.backblaze.com/fr_FR/cloud-storage.html)

a) Créer un compte

![Créer](../raw/master/images/bb1.png)
![Valider](../raw/master/images/bb2.png)

b) Récupérer la clé de sécurité
![Clé1](../raw/master/images/bb3.png)
![Clé2](../raw/master/images/bb4.png)
![Clé5](../raw/master/images/bb5.png)

Copier les deux clés avec une sélection à la souris + bouton droit copier.
***
Maintenant que votre compte BackBlaze B2 est crée nous allons l'utiliser depuis le logiciel de sauvegarde Duplicati.

1) [Installer Duplicati](Duplicati)
2) Ouvrez duplicati

![Open](../raw/master/images/duplicati5.png)

3) Appuyez sur **+ Ajouter sauvegarde**
![Ajouter](../raw/master/images/disk1-1.png)
4) Donnez un nom à votre sauvegarde, par exemple "sauvegarde vers B2". Mettez une clé de cryptage que vous ne perdrez jamais car sans elle vous ne pourrez jamais relire vos sauvegardes. Mon conseil : utiliser votre adresse postale ou votre livre préféré, ou votre film...
![Nom](../raw/master/images/disk1-2.png)
5) Selectionnez comme destination Back Blaze B2. Le bucket est le nom du container destination. Un peut comme la lettre C ou D sous Windows. Utiliser le même nom pour l'ensemble de vos PC. Le chemin du dossier sera le nom de votre PC, par exemple PC-Alex ou PC-Salon. Coller vos clés de connexion à BackBlaze B2 puis cliquez sur "Tester la connexion" et répondez par l'affirmative sur la création du bucket.
![Destination](../raw/master/images/bb6.png)
7) Données source : c'est maintenant qu'il ne faut pas se tromper et oublier un dossier à sauvegarder. Si vous ne savez pas choisissez "Home" qui sauvegardera tous les dossiers essentiels (Mes documents, Mes images, Mes vidéos, Bureau...)
![Source](../raw/master/images/disk1-4.png)
8) Planification. Laissez les valeurs proposés, ainsi vous aurez une sauvegarde automatique une fois par jour.
![Planification](../raw/master/images/disk1-5.png)
9) Enfin combien de temps conserver les documents supprimés. A vous de choisir la bonne valeur.
![Options](../raw/master/images/disk1-6.png)

C'est terminé, votre sauvegarde va commencer chez BackBlaze B2.

Vous pouvez vérifier en allant voir les fichiers déposés depuis le site BackBlaze B2.