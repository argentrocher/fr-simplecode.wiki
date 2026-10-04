<h1>nouveauté de la version fr-simplecode0.5</h1>

> [!IMPORTANT] <h1> Les informations ne sont pas terminées, veuillez revenir plus tard quand fr-simplecode0.5 sera stable ...</h1>

<img src="https://argentrocher.github.io/fr-simplecode/autre/svg.html?content=Z">

<h1>Nouvelle gestion dans les calculs pris en charge :</h1>
<pre>
>> priorité haute
()                    parenthèses
!                     NON logique
^                     puissance
+ -                   priorité de signe
* / % #               multiplication division modulo division entière
+ -                   addition soustraction
&                     et mathématique
|                     ou mathématique
>> priorité basse
</pre>

<h1>Modification de fonctions existantes :</h1>
<ul>
  <li><code>random[arg1;arg2]</code> est définitivement supprimé, utilisé <code>random(arg1;arg2)</code>.</li>
  <br>
  <li><code>prompt(arg)</code> : un deuxième argument de valeurs numérique est possible,<br>si cette valeur n'est pas nul, la partie finale automatique <code>" :\n>> "</code> est désactivé. (*1, utilise 0.1)<br>Ex : <pre>prompt("hello : ";0.1)</pre></li>
  <li><code>box_error(arg)</code> ou <code>boite_erreur(arg)</code> :</li>
  <ul>
    <li><code>arg</code> si unique : string qui contient le contenu de la fenêtre MessageBox.</li>
    <li><code>arg1;arg2</code> :
      <ul>
        <li><code>arg1</code> : string qui contient le nom de la fenêtre MessageBox.</li>
        <li><code>arg2</code> : string qui contient le contenu de la fenêtre MessageBox.</li>
      </ul>
    </li>
    <li><code>arg1;arg2;arg3</code> :
      <ul>
        <li><code>arg1</code> : string qui contient le nom de la fenêtre MessageBox.</li>
        <li><code>arg2</code> : string qui contient le contenu de la fenêtre MessageBox.</li>
        <li><code>arg3</code> : valeur numérique qui spécifie le contenu de la fenêtre MessageBox. (Ex : MB_ICONERROR = 16)</li>
      </ul>
    </li>
    <li><code>result</code> de la fonction est valeur numérique de retour de MessageBox</li>
    <li>Ex : <pre>[[[{print(box_error("title";"content";17))}]]]</pre><img src="https://raw.githubusercontent.com/argentrocher/fr-simplecode/refs/heads/wiki/wiki_img1.PNG"><br>Affiche <code>1</code> si on clic sur OK, sinon <code>2</code>.<br><br>
    <pre>[[[{print(box_error("title";"content";49))}]]]</pre><img src="https://raw.githubusercontent.com/argentrocher/fr-simplecode/refs/heads/wiki/wiki_img2.PNG"><br>Affiche <code>3</code> si on clic sur Abandonner, sinon <code>4</code> si Recommencer, sinon <code>5</code> sur Ignorer.
    </li>
  </ul>
  <br>
  <li><code>speak(arg)</code> ou <code>parle(arg)</code> :</li>
  <ul>
    <li><code>arg</code> si unique : string qui contient le texte parlé avec voix par défaut.</li>
    <li><code>arg1;arg2</code> :
      <ul>
        <li><code>arg1</code> : string qui contient le texte parlé.</li>
        <li><code>arg2</code> : valeur numérique qui contient le code de la langue et le genre de la voix (male = négatif, femelle = positif).</li>
        <li><code>arg2</code> doit être une des valeurs suivantes (*2) ou les valeur en int des codes hexadécimales (exemple 0x40c = 1036 donne français femelle).<br><br><img src="https://raw.githubusercontent.com/argentrocher/fr-simplecode/refs/heads/wiki/wiki_img3.PNG"></li>
      </ul> 
    </li>
  </ul>
  <br>
  <li><code>text_eval(arg)</code> :</li>
  <ul>
    <li>La signature <code>arg1;op;arg2</code> est adapté à la logique des autres fonctions, tout en restant compatible 0.4.</li>
    <li><code>op</code> devient <code>arg</code> qui contient uniquement <code>op</code>, c'est à dire qu'il peut devenir une string entre " ".</li>
    <li>Exemple : <code>text_eval("abc";?=;"def")</code> ou <code>text_eval("abc";"?=";"def")</code> sont accèptés.</li>
    <li>Les opérateurs pris en charge restent les mêmes sur 0.5.</li>
  </ul>
  <br>
  <li><code>use_script(path)[scriptname]</code> :</li>
  <ul>
    <li>Les versions précédentes autorise <code>use_script(path;intput)[scriptname]</code>, depuis la dernière version, l'entrée <code>input</code> est obsolète, il faut utiliser <code>set_input(arg)</code>.</li>
    <li>La sortie <code>[input]</code> et sa définition sont toujours pris en charge, mais il est préférable d'utiliser les fonctions pour les arguments, use_script est réserver comme point d'entré du programme ou utilisation sans argument.</li>
    <li>Nouveau : <code>use_script(path)[scriptname]</code>, <code>path</code> peut être vide <code></code>, il prendra donc par défaut la source du fichier actuel.</li>
  </ul>
</ul>


<h1>Ajout de nouvelles fonctions :</h1>

<h2><code>system(...)</code> :</h2>
<div>
<h3><code>system(...)</code> est une fonction qui permet l'accès au variables du système, de modifier certains etat, et permet de gérer les tags.<br>
Il doit contenir un premier argument texte obligatoire appeler <strong>requête</strong>.<br>
<strong>requête</strong> est une string avec un séparateur <code>:</code>.<br>
La première partie est l'<strong>action</strong> et la deuxième partie et le <strong>paramètre</strong>.
</h3>
</div>
<h3>action :</h3>
<ul>
  <li><code>get</code> : permet de récupérer une donnée.</li>
  <li><code>set</code> : permet de définir une donnée.</li>
  <li><code>...</code> : de nouvelles actions seront ajouté lors des mises à jours.</li>
</ul>
<h3>paramètre :</h3>
<ul>
  <li><code>tag</code> : donnée sur les objets <code>###&lt;tag>###</code>.</li>
  <li><code>calc</code> : donnée sur les opérations.</li>
  <li><code>date</code> : formate une string date.</li>
  <li><code>date_delay</code> : formate une string date.</li>
  <li><code>json</code> : formate une string json (lecture de clé).</li>
  <li><code>language</code> : renvoie la langue en cour d'utilisation.</li>
  <li><code>stack</code> : donnée sur la position de la pile de script en cours d'exécution.</li>
  <li><code>env</code> : donnée sur le script en cours d'exécution.</li>
  <li><code>exit</code> : donnée sur la fin du programme.</li>
  <li><code>...</code> : de nouveaux paramètres seront ajouté lors des mises à jours.</li>
</ul>
<div>
<h3>En fonction de la requête, un nombre x d'argument peut être requit.<br>
Actuellement, l'argument 2 appeler <strong>option</strong> est requit pour toutes les actions.</h3>
</div>
<h3>Listes de l'ensemble des instructions pris en charge par <code>system(...)</code> :</h3>
<ul>
  <li>Requête <code>get:tag</code> :</li>
  <ul>
    <li>Permet de récupérer la valeur (double) d'un tag dont la clé (nom) est la valeur de option.</li>
    <li>return : <strong>(double)</strong>.</li>
    <li>Ex: <pre>Code frc : [[[{print(system("get:tag";"sortie"))}]]]
.
Affiche : 1 ou 0 selon l'état de la variable, si ###sortie:classique### -> 0.00, si ###sortie:tout### -> 1</pre>INFO: les tags sont globaux entres les différents threads, ils ont donc un seul état pour tous.<br>Voir <code>frc_tag.h</code> pour plus de détail sur les valeurs systèmes de retour et le fonctionnement de tag.</li>
  </ul>
  <li>Requête <code>set:tag</code> :</li>
  <ul>
    <li>Permet de définir la valeur (double) d'un tag dont la clé (nom) est la valeur de option, et l'on définit son état avec un troisième argument.</li>
    <li>return : <strong>(double)</strong> 0 si l'option n'existe pas (ou erreur), sinon 1.</li>
    <li>Ex: <pre>Code frc : [[[{print(system("set:tag";"sortie";"tout"))}]]]
.
Affiche : 1 si il n'y a pas d'erreur dans la définition de l'état, sinon msg d'erreur et 0.
.
Code frc équivalent : [[[{###sortie:tout###}]]]
.
Attention: différence, en utilisant set:tag, si la valeur argument 3 n'existe pas, il n'y a pas de message d'erreur.</pre></li>
  </ul>
  <li>Requête <code>get:calc</code> :</li>
  <ul>
    <li>Une seule option est prise en charge : <code>eval_is_not_number</code>.</li>
    <li><code>eval_is_not_number</code> est vrai lorsque l'on passe une opération où une chaîne qui est invalide.<br>
    Attention, elle ne revient pas à l'état faux durant l'exécution du programme, l'utilisateur doit la remettre à l'état faux si besoin.<br>
    Cette variable est locale au thread, il y en à donc une par thread.</li>
    <li>return : <strong>(double)</strong> 1 ou 0.</li>
    <li>Ex : <pre>Code frc : [[[{print(system("get:calc";"eval_is_not_number"))}]]]
.
Affiche : 1 si vrai, sinon 0.</pre></li>
  </ul>
  <li>Requête <code>set:calc</code> :</li>
  <ul>
    <li>Une seule option est prise en charge : <code>eval_is_not_number</code>.</li>
    <li>Un troisième argument texte <code>true</code> ou <code>false</code> est requit.</li>
    <li>return : <strong>(double)</strong> 1 si ok ou 0 si le troisième argument est invalide ou erreur.</li>
    <li>Ex : <pre>Code frc : [[[{print(system("set:calc";"eval_is_not_number";"true"))}]]]
.
Affiche : 1.
.
Utilisation :
Code frc : [[[{var_local|a|=system("set:calc";"eval_is_not_number";"false")}{var_local|b|=34Z}{print(system("get:calc";"eval_is_not_number"))}]]]
.
Affiche : 1, si on retire le Z affiche 0.</pre></li>
  </ul>
  <li>Requête <code>get:language</code> :</li>
  <ul>
    <li>Aucun paramètre.</li>
    <li>return : <strong>(double)</strong>.</li>
    <li><code>--fr</code> renvoie 1.</li>
    <li><code>--en</code> renvoie 0.</li>
  </ul><br>
  <li>Requête <code>get:date</code> :</li>
  <ul>
    <li>Option est le contenu d'une chaîne avec une date.</li>
    <ul>
      <li>Pris en charge : année, mois, jour, heure, minute, seconde</li>
    </ul>
    <li>Troisième argument est la chaîne de filtre.</li>
    <ul>
      <li>Caractère <code> </code> : filtre tout les espaces dans l'option jusqu'à un caractère différent.</li>
      <li>Caractère <code>-</code> : remplace n'importe quel caractère *1.</li>
      <li>Caractère <code>_</code> : filtre tout les caractères non numérique si le caractère est textuel, sinon filtre tout les caractères numérique sauf si le caractère de source est vraiment <code>_</code> et il sera simplement lu *1.</li>
      <li>Langue fr :</li>
      <ul>
        <li>Caractère <code>A</code> : un caractère de l'année.</li>
        <li>Caractère <code>J</code> : un caractère du jour.</li>
      </ul>
      <li>Langue en :</li>
      <ul>
        <li>Caractère <code>Y</code> : un caractère de l'année.</li>
        <li>Caractère <code>D</code> : un caractère du jour.</li>
      </ul>
      <li>Caractère <code>M</code> : un caractère du mois.</li>
      <li>Caractère <code>h</code> : un caractère de l'heure.</li>
      <li>Caractère <code>m</code> : un caractère de la minute.</li>
      <li>Caractère <code>s</code> : un caractère de la seconde.</li>
      <li>Autres caractères : la source doit avoir ce même caractère à cette position.</li>
    </ul>
    <li>return : <strong>(double)</strong>.</li>
    <li>Ex :<pre>(language = fr)
Code frc : [[[{print(system("get:date";"2000/01/02 12:13:14";"AAAA/MM/JJ hh:mm:ss"))}]]]
.
Affiche : 20000102121314.00
.
Code frc : [[[{print(system("get:date";"2000/01/02 12:13:14";" AAAA-MM-JJ hh-mm-ss "))}]]]
.
Affiche aussi : 20000102121314.00
</pre></li>
  </ul>
  <li>Requête <code>get:exit</code> :</li>
  <ul>
    <li>Option <code>code</code> :</li>
    <ul>
      <li>Renvoie la valeur du tampon de retour à la fin de l'exécution.</li>
      <li>Attention, la valeur n'est pas appliquer en return final, si l'appel provient du mode script par console (ou serveur).</li>
      <li>return : <strong>(double)</strong>.</li>
      <li>Ex : <pre>Code frc : [[[{print(system("get:exit";"code"))}]]]
.
Affiche : 0 si pas encore de set:exit ou la valeur définit.</pre></li>
    </ul>
  </ul>
  <li>Requête <code>set:exit</code> :</li>
  <ul>
    <li>Option <code>code</code> :</li>
    <ul>
      <li>Un troisième argument numérique est requit pour définir la valeur du code de sortie (convertit int).</li>
      <li>Renvoie une valeur non nulle si le retour sera effectué avec la valeur (Attention, cela peut être autre que 1).</li>
      <li>return : <strong>(double)</strong>.</li>
      <li>Ex : <pre>Code frc : [[[{print(system("set:exit";"code";100))}]]]
.
Affiche : 0 si en console sinon valeur non nulle.</pre></li>
    </ul>
  </ul>
  <li>Requête <code>get:stack</code> :</li>
  <ul>
    <li>return : <strong>(double)</strong>.</li>
    <li>Option <code>pos</code> :</li>
    <ul>
      <li>Renvoie la position du pointeur d'instruction.</li>
      <li>Ex : <pre>Code frc : [[[{print(system("get:stack";"pos"))}]]]
.
Affiche : 0 (car c'est le premier block {} du niveau).</pre></li>
    </ul>
    <li>Option <code>level</code>/<code>niveau</code> :</li>
    <ul>
      <li>Renvoie la position du niveau de profondeur de la pile d'instruction.</li>
      <li>Ex : <pre>Code frc : [[[{print(system("get:stack";"level"))}]]]
.
Affiche : 0 (car c'est le premier niveau. Une fonction, un if, repeat ... fait augmenter le niveau si l'instruction est dedans).</pre></li>
    </ul>
  </ul>
  <li>Requête <code>get:env</code> :</li>
  <ul>
    <li>Option <code>global</code>/<code>globale</code> :</li>
    <ul>
      <li>Renvoie une string qui contient le chemin du fichier le nom de la fonction/script selon le format interne (qui peut varier).</li>
      <li>Depuis une console, sa valeur est <code>global</code>.</li>
      <li>return : <strong>(string)</strong>.</li>
      <li>Ex : <pre>Code frc : [[[{print("text(system("get:env";"global"))")}]]]
.
Affiche (exemple non représentatif depuis use_script(testsystem.frc)[test_system]) : [test_system]+"testsystem.frc"</pre></li>
    </ul>
    <li>Option <code>file</code>/<code>fichier</code> :</li>
    <ul>
      <li>Renvoie une string qui contient le chemin du fichier.</li>
      <li>Depuis une console, sa valeur est <code>global</code>.</li>
      <li>return : <strong>(string)</strong>.</li>
      <li>Ex : <pre>Code frc : [[[{print("text(system("get:env";"file"))")}]]]
.
Affiche (exemple non représentatif depuis use_script(testsystem.frc)[test_system]) : testsystem.frc</pre></li>
    </ul>
    <li>Option <code>function</code>/<code>fonction</code> :</li>
    <ul>
      <li>Renvoie une string qui contient le nom de la fonction/du script.</li>
      <li>Depuis une console, sa valeur est <code></code> (aussi si introuvable).</li>
      <li>return : <strong>(string)</strong>.</li>
      <li>Ex : <pre>Code frc : [[[{print("text(system("get:env";"function"))")}]]]
.
Affiche (exemple non représentatif depuis use_script(testsystem.frc)[test_system]) : test_system</pre></li>
    </ul>
    <li>Option <code>optional_deep_level</code>/<code>niveau_profondeur_optionnel</code> :</li>
    <ul>
      <li>Renvoie un double ou chaine vide qui contient la valeur d'un état interne, selon la récursivité de la ressource (non détaillée).</li>
      <li>Depuis une console, sa valeur est <code></code> (aussi si introuvable).</li>
      <li>return : <strong>(double)</strong> (0 est fournit si l'on utilise pas <code>text()</code>).</li>
      <li>Ex : <pre>Code frc : [[[{print("text(system("get:env";"optional_deep_level"))")}]]]
.
Affiche (exemple non représentatif depuis use_script(testsystem.frc)[test_system]) : 
.
Affiche (exemple non représentatif depuis fonction) : 0.00 
</pre></li>
    </ul>
  </ul>
</ul>
<h3>Exemple de <code>get:env</code> globale : </h3><label><pre>Code frc : [[[{print("text(system("get:env";"global")) ; text(system("get:env";"file")) ; text(system("get:env";"function")) ; text(system("get:env";"optional_deep_level"))")}]]]
.
Affiche : global ; global ;  ;
.
Même script : 
Code frc : [[[{use_script(testcode)[test_system]}]]]
.
Affiche : [test_system]+"testcode.frc" ; testcode.frc ; test_system ;
.
Même script : 
Code frc : [[[{include(testcode.frc)(t)}{t.test_system()}]]]
.
Affiche : {0}"testcode.frc"?test_system ; testcode.frc ; test_system ; 0.00</pre></label>

<br>
<h1>Ajout de nouveaux blocks d'instruction de script :</h1>
<ul>
  <li><code>try</code>/<code>essai</code> et <code>except</code>/<code>exception</code> pour la gestion d'exception de l'app et de Windows.</li>
  <br>
  <li><code>elif</code>/<code>else_if</code>/<code>sinon_si</code> s'ajoute à <code>if</code>/<code>si</code> et <code>else</code>/<code>sinon</code> déjà pris en charge.</li>
</ul>

<br>
<h1>info * :</h1>
<ul>
  <li>*1 : <strong>La valeur numérique pourra être réattribué pour d'autres actions.</strong></li>
  <li>*2 : <strong>D'autres valeurs numériques pourront être attribués pour d'autres actions.</strong></li>
</ul>