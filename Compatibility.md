Quelques infos a propos des site sur lesquels *Markdown Here* fonctionne, en incluant les limitations liées au langages et les solutions pour y remédier.

Si vous identifiez des nouveaux problèmes ( ou des améliorations ) ou si vous trouvez un site qui fonctionne (presque) ou si vous avez une suggestion sur la méthode de travail, s'il vous plais, editez cette page wiki ou creer une *[issue](https://github.com/adam-p/markdown-here/issues)* ou envoyez une requette à [MDH Google Group](https://groups.google.com/forum/#!forum/markdown-here).

* [Les plateforme sur lesquels cela fonctionne bien](#the-works-great-bucket)
  * [Gmail](#gmail)
  * [Inbox By Google](#inbox-by-google)
  * [Thunderbird](#thunderbird)
  * [Google Groups](#google-groups)
  * [Evernote](#evernote)
  * [Blogger](#blogger)
  * [Google Sites](#google-sites)
  * [Outlook.com/Hotmail](#hotmail)
  * [Yahoo email](#yahoo)
  * [Wordpress](#wordpress)
  * [Freshdesk](#freshdesk)
  * [Fastmail](#fastmail)
  * [ProtonMail](#protonmail)
* [Postbox](#postbox)
* [Facebook](#facebook)
* [Google Hangouts](#google-hangouts)
* [Tumblr](#tumblr)
* [Squarespace](#squarespace)
* [Blackboard Learn](#blackboard-learn)
* [Les outils d'éditions](#editor-tools)
  * [TinyMCE](#tinymce)
  * [Coller vs Taper](#pasting-vs-typing)
  * [CKEditor](#ckeditor)
  * [Aloha Editor](#aloha-editor)
  * [Redactor](#redactor)
  * [Hallo](#hallo)
  * [wysihtml5](#wysihtml5)
  * [bootstrap-wysihtml5](#bootstrap-wysihtml5)


<a name="the-works-great-bucket"/>
### Les plateforme sur lesquels cela fonctionne bien

<a name="gmail"/>
#### Gmail

Client de premier ordre. Fonctionne trés bien. Allez voir les *issue* en court [here](https://github.com/adam-p/markdown-here/labels/gmail).


<a name="thunderbird"/>
#### Thunderbird

Client de premier ordre. Fonctionne trés bien. Allez voir les *issue* en court [here](https://github.com/adam-p/markdown-here/labels/thunderbird).


<a name="inbox-by-google"/>
#### Inbox By Google

Comparable à Gmail. Exepté pour le bouton MDH qui ne permet pas de se centrer rapidement sur le *"quick compose" box* ([issue #221](https://github.com/adam-p/markdown-here/issues/221)) -- mais les raccourcis et les menus contextuels fonctionne la dessus.


<a name="google-groups"/>
#### Google Groups

*Markdown Here* fonctionne avec les posts *google groups*. Vous pouvez l'utiliser dans la *GG rich compose box* ou lorsque vous evoyez un post via email. Une mise en garde cependant : les processeurs d'email enlèvent toute les mises en forme.


<a name="evernote"/>
#### Evernote

[Un utilisateur à découvert](https://github.com/adam-p/markdown-here/issues/30#issuecomment-8119861) que *Markdown Here* fonctionne dans l'interfece Web d'[Evernote](https://www.evernote.com). Cela fonctionne car Evernote utilise une base de [TinyMCE](#tinymce).


<a name="blogger"/>
#### Blogger

Fonctionne moyennement bien.

Il y a eu un *fix* pour Blogger dans la version v2.9.0 donc soyez sur que vous ayez [réinitialisé votre feuille de CSS principale](Troubleshooting#getting-the-latest-primary-styling-css).

Il existe cependant un problème avec l’édition de brouillons qui ont été sauvegardé en forme: Il n'est plus possible de changer la mise en forme et le style à soudainement l'air *mauvais* (en vue édition). Il à été trouvé que Blogger *massacre* certains attributs -- comme le `style` et les `titres` (utilisé pour editer le *MD* original). J'ai créé une extension séparé pour traiter les problèmes : [https://github.com/adam-p/wysiwyblogger](https://github.com/adam-p/wysiwyblogger).

Les autres mises en garde :

* La syntaxe de mise en valeur sur fond noir semble ne pas s'afficher correctement. Vous pouvez voir un exemple au bas de [ce post](http://adampersand.blogspot.ca/2013/10/mdh-test-better-blogger.html).

Merci à [@lambdaalice](https://github.com/lambdalice) pour avoir initialement [rapporté](https://github.com/adam-p/markdown-here/issues/89) le fait que MDH fonctionne avec Blogger et avoir détaille les mauvais usages.

<a name="google-sites"/>
#### Google Sites

[Google Sites](https://sites.google.com) semble utiliser un éditeur similaire à Gmail et aux *Google Group*.

Vous pouvez voir quelques [pages d'exemple ici](https://sites.google.com/site/markdownheretest/).

<a name="hotmail"/>
#### Outlook.com/Hotmail

Fonctionne très bien!

Mise en garde :

* Les email reçus depuis Yahoo n'affichent pas correctement les séparations de paragraphes. (Hotmail enleve les balises `<p>` et les `<div>` et Yahoo utilise le *latter* pour les paragraphes)
* Pas d'exclusion de réponse
* Pas de détection d'oublis-de-mise-en-forme


<a name="yahoo"/>
#### Yahoo email

Fonctionne trés bien.

Mise en gardes :
* Certaines réponses excluent les problèmes.
* Pas de détection d'oublis-de-mise-en-forme.


<a name="wordpress"/>
#### Wordpress

Sur la version 2.9.0 certains problèmes ont été réglé et [Wordpress](http://wordpress.com/) fonctionne bien. Une partie du *fix* viens du chagement du style de mise en forme. Si vous avez customisé votre CSS, vous pouvez cliquer sur le bouton "Reset to default" pour reprendre le "Primary Styling CSS". Si vous avez customisé votre CSS vous pouvez [regarder le CSS par defaut](https://github.com/adam-p/markdown-here/blob/master/src/common/default.css) pour savoir quoi faire.

Mise en garde et astuces :

* Le bouton "Preview" de wordpress est votre amis! Ce que vous pouvez voir ici (mais pas tellement dans la *editing box*) est le rendus final que vous aurez.
* Après avoir cliqué sur rendus, le code en ligne apparaît en typo *non-monospace* mais en *monospace* correcte en mode "preview" et dans le rendus final.
* La section en dessous sur [coller VS tapper](#pasting-vs-typing) s'applique ici.
* Comme avec le *rich controls* de Yahoo si les boutons de mise en forme de paragraphe sont *cliqué*, le ciblage d’éléments ne fonctionne plus et l'affichage Markdown non plus. [issue #16](https://github.com/adam-p/markdown-here/issues/16).
* Dans Chrome, MDH ne fonctionne pas dans les listes déroulantes d’édition de post, ceci est dus aux restriction liées aux sources *src* des balises `iframe`. Cliquez sur le liens "Pop-out" et MDH deviendra utilisable dans une fenêtre séparé. De manière alternative, utilisez l’éditeur de l'interface *Admin* [issue #124](https://github.com/adam-p/markdown-here/issues/124).)
* Cela peut être déstabilisant lorsque vous rééditez de nouveaux (paragraphes) espaces en appuyant sur `Enter` une fois -- cela ressemble à une ligne blanche mais ça ne l'est pas, c'est un simple `Enter` pour le langage MDH. Certains utilisateurs trouve cela destabilisant et dans [cette discution](https://github.com/adam-p/markdown-here/issues/123) à propos des differentes approches de composition et de style.

Merci à [Sina Iravanian](https://plus.google.com/116422808039109985732/posts) pour avoir fait la découverte que le MDH fonctionne avec Wordpress.

Allez voir ce [test post](http://adampritch.wordpress.com/2013/10/05/markdown-here-test-post/).


<a name="freshdesk"/>
#### Freshdesk

[@rfay](https://github.com/rfay) [reports](https://github.com/adam-p/markdown-here/issues/227) que le langage *Markdown Here* / MDH fonctionne très bien avec le [Freshdesk](http://freshdesk.com/) *ticket* éditeur.


<a name="fastmail"/>
#### Fastmail

[@alexandru](https://github.com/alexandru) and [@leviwheatcroft](https://github.com/leviwheatcroft) à remarqué (en utilisant les *issues* de GitHub) que *Markdown Here* fonctionne avec le service webmail [Fastmail](https://www.fastmail.com).


Mises en garde :

* Ne fonctionne pas en version d’édition par défaut *plaintext*, passer en texte enrichis (Il est possible de passer en texte enrichis par défaut dans les paramètres)
* La signature enrichie par défaut de *Fastmail* à un séparateur de signature qui utilise `--` (tiret-tiret) au lieu de `-- ` (tiret-tiret-espace). Il est possible de modifier la signature dans les parametres de *Fastmail* à *Settings/Accounts*.


<a name="protonmail"/>
#### ProtonMail

[ProtonMail](https://protonmail.ch/) est une solution d'encryptage de mail end-to-end (d'un bout a l'autre).


[Antonio Gil reported](https://groups.google.com/forum/#!topic/markdown-here/v2UVY_RR5LY) que MDH fonctionne trés bien avec ce dernier.


<a name="postbox"/>
### Postbox

[Postbox](http://www.postbox-inc.com/) Est un client mail payant basé sur Thunderbird et l'utilisateur [markgoodson](https://github.com/markgoodson) à remarqué que *Markdown Here* [y est inclus](https://github.com/adam-p/markdown-here/issues/30). L'extension de Mozilla fontionne mais avec de serieuses recommandations :

* Pas de page d'options. Vous pouvez tout de même ouvrir le panneau "Config Editor" de la boite de dialogue des preferences et copier/coller les options depuis le panneau équivalent de Firefox ou de Thunderbir (about:config dans Firefox, "Config Editor" dans Thunderbird). *Note*: il faut tout convertir en *string*.
* "Je n'ai pas trouvé comment ouvrir nouvelle fenêtre avec la page options. Il faudrait l'aide d'une personne ayant participé au développement ou étant initié du concept". 


<a name="facebook"/>
### Facebook

Le notepad de Facebook utilise TinyMCE comme éditeur donc MDH fonctionne à peut prêt mais avec certaines recommandations :

* Le mode Aperçus ne fonctionne pas bien avec MDH. Si vous écrivez des choses, faite un rendus MDH, un aperçus puis voulez revenir en mode édition... Il n'est pas possible de revenir sur le rendus de Markdown Here. (Cela retir les elements spéciaux de MDH)
* Coller du "texte clair" (*plaintext*) à l'air de rendre les nouvelles ligne confuses. C'est souvent étrange et ennuyeux mais aide en cas de confusion [Pasting vs. Typing](#pasting-vs-typing) de TinyMCE.
* Seul les notes tapé dans la `formatting toolbar` sont prises en compte. Si vous mettez du code MDH dan la fenêtre d'edition et faitent un rendus MDH, cela aura l'air correcte dans l'editeur mais si vous faitent un aperçus puis le publiez, vous verrez que les elements ont été supprimé.
* L'italic ne fonctionne pas, que ce soit en *aperçus* comme en *publié*. Le bouton Italic ne fonctionne pas non plus. `Ctrl+I` par contre fonctionne. Il semblerai que le NotePad  n'autorise pas les balises `<em>` mais autorise les balises `<i>`.


<a name="google-hangouts"/>
### Google Hangouts

L'interface [Google Hangouts](http://www.google.com/hangouts/) prend en compte partiellement le texte enrichis MDH -- [bold, italics, and underline](https://support.google.com/hangouts/answer/3112005) *Markdown Here* permet de mettre en place **gras** et *italic* avec certaines recommendations :

* L'encadrement de balises `<p>` fait un rendus étrange lorsqu'on l'agrandis aprés le rendus. Pas d'autres problèmes liées à cela.
* Dans Chrome, la boite de dialogue doit être détaché de la fenêtre pour que MDH fonctionne correctement. Cela provient (je pense) du fait que MDH est chargé par la page Gmail et se retrouve au carrefour entre la page `mail.google.com`, `talkgadget.google.com` et une `iframe` dans laquel se trouve la boite de dialogue. [issue #124](https://github.com/adam-p/markdown-here/issues/124).)
* Firefox n'a pas ce problème. Opera par contre oui. PAs sure pour Safari.


<a name="tumblr"/>
### Tumblr

[Tumblr](http://tumblr.com) est un site / service de *blogging*.

Il semblerait que le texte de Tumblr soit en style *inline*, donc aucun des style de MDH ne s'applique. Le style de texte enrichis supporté par Tumblr proviens d'une barre d'outils et semble fonctionner correctement : *gras*, *italic*, liens, les listes ordonnée ou à puces, les blocs de texte, les images. Les blocs de code sont laissé tel que mais sans mise en valeur de syntaxe (et le code en inline est illisible). Si vous travailler en tenant comte de ces contraintes, alors c'es gérable. [Example d'un post ici](http://adam-p.tumblr.com/post/63976503036/markdown-here-paste-test). Ce n'est pas pire que les options de rendus Trumblr pour immiter le MDH, [comme on peut le voi ici](http://adam-p.tumblr.com/post/64197896520/mdh-test-using-tumblrs-md-rendering).

Trumblr fournis aussi l'option d'utiliser un editeur de text qui permet d'utiliser de l'HTML. Si le rendus MDH est inséré a l'interieur, en fait [ça rend plutôt pas mal](http://adam-p.tumblr.com/post/64198046456/mdh-test-pasted-html-into-plaintext-editor). Il y a une infinité de possibilités ([#43](https://github.com/adam-p/markdown-here/issues/43)) pour permettre de rendre le texte brut en HTML ce qui rendrait ce wrkflow possible.


<a name="squarespace"/>
### Squarespace

[Squarespace](http://squarespace.com) est un service payant de création et d'hebergements de sites.

MDH devrait fonctionner, mais avoir un rendus plutôt moche. cela reste à creuser.


<a name="blackboard-learn"/>
### Blackboard Learn

[Blackboard Learn](https://en.wikipedia.org/wiki/Blackboard_Learn) ([site officielle](http://www.blackboard.com/)) est un "environnement virtuel d'apprentissage et de cours en ligne".

MDH fonctionne trés bien dans la pluspart des endroits de ce site. Vous en trouverez le detail ici [#293](https://github.com/adam-p/markdown-here/issues/293).


<a name="editor-tools"/>
### Les outils d'editions

Il existe tout un tas d'éditeur de texte enrichis pour utiliser et travailler avec le langage Markdown Here

<a name="tinymce"/>
#### TinyMCE

[TinyMCE](http://www.tinymce.com/) est un éditeur de texte [WYSIWYG]() open source en Javascript HTML. Il sert d'editeur de texte enrichis pour ces differents site (pour le moment), [entre autres](http://www.tinymce.com/enterprise/using.php): Evernote, Wordpress, Facebook (Notes). Il semble qu'il y ai beaucoup d'options de modifications pour modifier la manière dont ce dernier fonctionne et permet le formatage de texte. Des sites individuels (à TinyMCE) d'importance raisonnable avec un fonctionnement similaire doivent tout de même avoir leur propre section dans cette doc. 

TinyMCE insert un élément `<p>` à chaque appuis sur la touche `Entrer`. En ce qui concerne le MDH V2.9.0, cela devrait faire des lignes supplémentaires blanche dans les blocs de code, couper les tableaux et probablement d'autres mauvaises choses. les elements MDH `<p>`-vs-`<br>` détecte de manière basique et règles cela. (cela pourrait paraître étrange lors de l'écriture vus qu'il y a plus d'espace entre les lignes que lorsque l'on écrit en Markdown normalement)


<a name="pasting-vs-typing"/>
##### Coller vs Taper

Une chose ennuyeuse avec TinyMCE se situe lorsque l'on colle un élément textuel enrichis, ce qui ne fera pas le même résultat que l’écrire directement. Lorsque l'on colle plusieurs lignes de texte, les retours à la lignes (`<br>`) sont inséré, lorsqu'on les tapes, les paragraphes (`<p>`) sont créés.

Cela peux provoquer des difficulté de lecture du Markdown Here lors de l'utilisation de l'aperçus. Generallement il est preferable de faire un mix intelligent entre le "copier/coller de multi-lignes" et le MDH tapé et si vous coller des choses, essayez de les rendre séparément en utilisant une sélection.


<a name="ckeditor"/>
#### CKEditor

[CKEditor](http://ckeditor.com/) à l'air d'être la même chose (pour ce que nous voulons faire) que TinyMCE -- dans tous les cas. Donc allez voir [cette section](#tinymce)


<a name="aloha-editor"/>
#### Aloha Editor

[Aloha Editor](http://www.aloha-editor.org/) est aussi un editeur de text enrichis open source. Comme TinyMCE il insert des balises `<p>` à chaque `entrer` mais a la difference qu'il ne les changes pas par de `<br>` lorsque vous collez du texte. Le rendus de Markdown Here y est plutôt pas mal.


<a name="redactor"/>
#### Redactor

[Redactor](http://imperavi.com/redactor/) est un editeur de text enrichis, comme TinyMCE (mais pas open source). Comme ce dernier il  is a rich editor, like TinyMCE (but not open source). Comme TinyMCE il insert des balises `<p>` à chaque `entrer` mais a la difference qu'il ne les changes pas par de `<br>` lorsque vous collez du texte. Le rendus de Markdown Here y est plutôt pas mal mais il y a quelques recommendations :

* Les blocs de code on une couleur de background et une bordure exterieur. Cela peut probablement être enlevé avec des règles spécifique liée au site ou `!important`. Regarder dans le style CSS par defaut pour un exemple d'utilisation avec word press.
* D'autre trucs en rapport avec le style...


<a name="hallo"/>
#### Hallo

[Hallo](http://hallojs.org/) est un simple editeur de texte enrichis. MDH à l'air de fonctionner pas trop mal avec ce dernier.


<a name="wysihtml5"/>
#### wysihtml5

[wysihtml5](https://github.com/xing/wysihtml5) est également un editeur de texte enrichis open source. Il insert des `<br>` à chaque `entrer`. MDH à l'air de fonctionner pas trop mal avec ce dernier.


<a name="bootstrap-wysihtml5"/>
##### bootstrap-wysihtml5

[bootstrap-wysihtml5](http://jhollingworth.github.io/bootstrap-wysihtml5/) à comme base wysihtml5 et utilise *Twitter Bootstrap web toolkit*. MDH fonctionne bien avec ce dernier.