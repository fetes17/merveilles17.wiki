Discussion en cours pour spécifier un motif d’identifiants 

# [MR] 

D’abord, nous n’avons pas de système d’identifiants clairs pour nos documents. Il faudrait qu’à chaque document nous puissions associer un identifiant unique (ces identifiants seront le nom de fichier odt, puis XML/TEI, puis page internet, puis dans la base…). Une idée de la manière dont nous pouvons procéder ?

# [YD]

Pour nommer les fichiers XML, j'utilise généralement un système qui renvoie à la source sur laquelle je travaille. Par exemple, pour tel manuscrit des lettres de Bussy, ça donne : fra_par_bnf_fra_24422 (pour France, Paris, BNF, Fonds Français, cote 24422). Le seul hic, c'est qu'avec un corpus très hétérogène, comme celui du projet, on risque de ne pas trop savoir ce qu'il y a dans le tiroir (sauf si des dossiers permettent de ranger les choses). Titrer en rapport à l'événement risque d'être difficile pour les périodiques ; la date de parution ne nous aiderait pas à davantage identifier (quand on a un livret publié en 74 pour une fête de 64... bon...) ; pas souvent de noms d'auteurs...

# [FG]

Si les sources sont diverses, j’imagine que les séries constituées ont une cohérence ? une complétude ? et peut-être même un ordre ? On pourrait dire que vous êtes en train de composer des livres, dans lesquels chaque pièce prend sa place selon un ordre pertinent à la série. Les identifiants seraient alors sous votre seule autorité éditoriale. Cela pourrait être quelque chose comme :

**fetes17-{code “livre”}-{numéro séquentiel dans le “livre”}**

# [GL] 

**fetes17-(identifiant de l'événement)-(numéro du document relatif à l'événement)**

ex : fetes17-100-001 (le nombre de chiffre ou le choix de lettres est à défnir)
Ainsi nous ne sommes pas dépendants d'un titre, d'un nom ou d'une date qui peuvent changer ou encore qui n'existent pas pour certains documents.
Il faudrait faire, pour nous un tableau de concordance avec les références de chaque document et les identifiants choisis. Je peux m'en charger en modifiant le tableau excel.

# [FG] 

Pour le code de série, il vaut mieux un nom court et mémorable plutôt qu’un nombre, ce sera plus facile de se repérer dans les fichiers et ce sera bon pour les URLs (référencement dans les moteurs de recherche) ex :

**fetes17_ile-enchantee_001.xml** => **https://meshs.fr/fetes17/ile-enchantee/001**

Préfixe, **fetes17** ou **merveilles17** ?

Est-ce que le nom d’un événement est le meilleur critère qui réunit une série ? Comment faire pour une livraison de gazette qui parle de plus d’un événement ? Vous dédoublez le texte ? Ce n’est pas un drame, la base peut très s’en accommoder, mais ce sont les exceptions que produisent une telle règle. Par ailleurs, c’est une loi statistique fréquente, est-ce que vous n’aurez pas de nombreux documents qui ne parlent que d’un événement ? Est-ce que cela n’aurait pas un sens de les grouper un peu, par exemple "versailles-1785-1715" ?

**Piste —** Quand on fait l’édition complète de tous les articles d’un auteur 20e, le nom d’une revue importante (comme ici une gazette), permet de faire des premiers groupes ayant une cohérence et un ordre. Il reste ensuite beaucoup d’articles plus épars, qui sont réunis selon les critères pertinents selon l’œuvre (période historique, thématique), ici ce serait d’abord un événement important, puis un lieu ou une période pour ce qui reste à classer. On saurait alors que tout ce qui est "ile-enchantee" parle des Plaisirs de l'île Enchantée, sauf les articles de tel ou tel périodique. C’est la base qui rassemble tout ce qui concerne un événement.

Cette approche suit l’ordre de dépouillement des fonds, et permet de diviser le travail. Les littéraires et les historiens s’approprient bien cette logique éditoriale. Elle peut éviter le découragement d’une base dont on ne voit jamais la fin.

# [MR]

Notre démarche consiste à partir des documents, pas de l'évènement : je ne pense donc pas qu'il soit juste de construire des séries par évènement.

Je suis assez favorable à des séries hétérogènes, en fonction du type de dépouillement adopté.

En l'occurence, nous avons construit notre première série autour de l'année 1664, puis par type de document (imprimé/ périodique/ gravure/ estampe/ manuscrit/ archive) : est-ce que ça pourrait faire l'affaire ? 1664-imprimé-001 etc ? Mais je ne peux pas garantir que la prochaine étape fonctionne aussi à partir d'une année... Est-ce un problème ? Sinon directement par type de document.

En tous cas je préfèrerais éviter d'essentialiser l'évènement, même dans les noms de fichiers...  

# [FG]

Au fait, **fetes17** ou **merveilles17** ?

L’inventaire par année sujet (celle dont on parle, pas nécessairement l’année de publication je suppose) est un critère de classement couvrant. Pour chaque année, un numéro séquentiel au fur et à mesure des trouvailles semble fonctionnel. Par contre, on ne peut jamais être certain d’avoir fini une année. On peut ajouter le type de document comme critère second. Par exemple **fetes17_1604i_002** (i pour imprimé). Mais est-ce qu’une livraison de gazette ne risque pas de parler de deux années ? Est-ce que les saisons des spectacles fonctionnent bien en année civile ? En travaillant sur les registres de la comédies française d’Ancien-régime j’avais constaté qu’elle fonctionnait en année de Pâques avec une coupure annuelle à ce moment là. 

Le découpage par type de document fonctionne bien aussi. Côté informatique, ce sera pratique, parce que les textes, les images seules, ou les images en séquences (manuscrits), ne demandent pas le même genre d’interfaces. Par contre, cela dépende de la volumétrie que vous projetez, mais on peut avoir besoin d’un critère supplémentaire pour ne pas s’y perdre. Pour un périodique, un code pour le titre fonctionne très bien, pour le reste je ne vois pas encore.

Point à retenir, on peut tout à fait changer d’avis en cours d’exercice si une classification commençait à mal fonctionner.

# [MR]

Merveilles17 est le nom du projet : peut-être vaut-il mieux garder celui-là ? Fêtes17, c'était pour créer une organisation sur GitHub, et comme je n'ai pas bien saisi la différence entre projet et organisation... Bref, plutôt Merveilles17.

Du coup, partons sur les types de documents, en précisant : 
- périodiques : titre + date de la livraison ? Merveilles17_pGazette166405
- livres imprimés : on peut compléter avec l'éditeur et l'année (de l'édition ? de l'évènement ?) + un numéro ? Merveilles17_iBallard1664_01
- Gravures imprimées : graveur + année de l'évènement ? Merveilles17_grSylvestre1664_01
- Et pour les dessins et les documents d'archive, une côte ? 

Je peux essayer de voir ce que ça donnerait en renseignant le tableau.

# [FG]

merveilles17, c’est noté, j’essaie d’effacer l’autre de ma mémoire, d’ailleurs j’ai déjà oublié.

Au sens GitHub, l’organisation permet de couvrir plus d’un projet, cela peut désigner votre équipe, si vous pensez conduire un autre projet, mais ce n’est pas très important. l’organisation peut s’appeler merveilles17 aussi. L’ínterface fait peur avec beaucoup d’avertissements mais il n’y a rien de grave pour l’instant à changer ce nom.

Comme les identifiants deviendront des URLs, il faut vraiment éviter les majuscules et les accents. On peut dire que le tiret bas _ deviendra un / dans une url. Le tiret milieu - est librement utilisable comme séparateur. Propositions à tester

* `merveilles17_{type document}_{nom court}_{n°}`
* gazettes et autres périodiques — `merveilles17_p_{titre court du périodique}{date de livraison}_{n°}`, `merveilles17_p_gazette166405_01`
* imprimés non périodiques — `merveilles17_i_{nom court}{date de publication}_{n°}`, `merveilles17_i_baillard1664_01` ; le nom court peut être l’éditeur ou l’auteur, ce qui serait le plus proverbial, le plus mémorable.
* gravures — `merveilles17_gr_{auteur}{date de publication}_{n°}`, `merveilles17_gr_sylvestre1664_01` ; la date de l’événement représenté relève plutôt de l’indexation sujet selon votre projet, pas de l’identification du document.
* archives — `merveilles17_i_{code fonds}{cote}_{n°}` : le code de fonds peut être local au projet, il doit surtout être compris de l’équipe, la cote doit suffire à retrouver à retrouver la pièce une fois le fonds connu.

Point à retenir, ce qui s’appelle ici {nom court} n’a pas besoin d’être unique dans le monde entier, il doit juste suffire à l’équipe pour s’y retrouver et être sans doublons. Lettres et chiffres se distinguent bien, en cas de mots composés, le tiret - est nécessaire. 

# [MR]

Ça me semble parfait. Gaëlle, Yohann, Christophe, ça vous convient ?
On teste en complétant le tableau ?

# [YD]

C'est bon pour moi !
