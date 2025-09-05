<h1>Bienvenue sur le wiki fr-simplecode !</h1>

<img width="140" height="140" alt="frc" src="https://github.com/user-attachments/assets/21ca6589-60b2-4518-92fc-54bec67e5ad4" />

<h3>fr-simplecode est un language de code informatique consu sur la base d'une interface de calculatrice (première version en c et python pour une interface tkinter sur le référenciel calculatrice-windows.exe : <a href="https://github.com/argentrocher/calculatrice-windows.exe">https://github.com/argentrocher/calculatrice-windows.exe</a> sous le nom de principal_calculatrice.exe)</h3>

 <h3>dernière version stable fr-simplecode0.3 inclu : </h3>

 <h2>Fonctions de base</h2>
  <ul>
    <li>Calculs : addition, soustraction, multiplication, division (utilisez le point <code>.</code> pour les décimales)</li>
    <li><code>rep</code> : reprend le résultat précédent</li>
    <li><code>m</code> : sauvegarde le résultat précédent</li>
    <li><code>m+</code> : importe le résultat sauvegardé dans <code>rep</code></li>
    <li><code>local(val)</code> et <code>inlocal()</code> est un buffer de mémoire locale (vive), <code>local(val)</code> stocke la valeur de <code>val</code> et <code>inlocal()</code> la remet dans <code>rep</code></li>
  </ul>

  <h2>Fonctions mathématiques</h2>
  <ul>
    <li><code>sqrt(x)</code> : racine carrée</li>
    <li><code>cbrt(x)</code> : racine cubique</li>
    <li><code>modulo(x;y)</code> : modulo (reste de la division)</li>
    <li><code>triangle(x;y)</code> : aire d'un triangle (base x hauteur)</li>
    <li><code>cercle(rayon)</code> : aire d'un cercle</li>
    <li>Fonctions avancées : <code>exp()</code>, <code>log()</code>, <code>tan()</code>, <code>arctan()</code>, <code>sin()</code>, <code>arcsin()</code>, <code>cos()</code>, <code>arccos()</code></li>
  </ul>

  <h2>Aléatoire</h2>
  <ul>
    <li><code>random[nombre1,nombre2]</code> : entier aléatoire entre deux valeurs</li>
    <li><code>random(nombre1;nombre2)</code> : version à virgule, plus performante (avec graine)</li>
  </ul>

  <h2>Gestion de variables</h2>
  <ul>
    <h3>(<code>nom</code> est le nom de la variable choisi)<h3>
    <li><code>var|nom|=valeur</code> : crée ou modifie une variable, elle peut être de texte grâce à "" ou numérique</li>
    <li><code>var|nom|=++</code> ajoute 1 à la variable <code>nom</code> et <code>var|nom|=--</code> retire 1 à la variable <code>nom</code></li> 
    <li><code>var|nom|</code> : rappelle la variable</li>
    <li><code>var_list()</code> : liste des variables</li>
    <li><code>var_suppr(nom)</code> : supprime une variable</li>
    <li><code>var_suppr(all)</code> : supprime toutes les variables</li>
    <li><code>in_var(recherche)</code> : vérifie si une valeur ou une variable existe</li>
  </ul>

  <h2>Temps et date</h2>
  <ul>
    <li><code>time()</code> : heure, minute, seconde</li>
    <li><code>time(param)</code> : <code>param</code> peut être <code>h</code>=heure, <code>m</code>=minute, <code>s</code>=seconde, <code>ms</code>=milliseconde, <code>date</code>=date complète, <code>day</code>=numéro du jour dans le mois</li>
    <li><code>num_day()</code> : numéro du jour de la semaine de 1 à 7</li>
  </ul>

  <h2>Contrôle de programme</h2>
  <ul>
    <li><code>[[[ ]]]</code> : délimite un programme composé de bloc simple formé par <code>{</code> et finit par <code>}</code></li>
    <li><code>$//</code> puis <code>//$</code> permettent d'écrire des commentaires de façon sûr (car il est parfois possible d'écrire du texte sans qu'il ne provoque pas d'erreur)</li>
    <li><code>v1</code> et <code>v2</code> sont des valeurs numériques. <code>condition</code> est un signe d'évaluation, il peut être <code>?=</code> = , <code>!=</code>, <code><=</code>, <code>>=</code>, <code><</code> ou <code>></code>.</li>
    <li><code>if||v1||condition||v2||</code> est une condition de script il se trouve dans un bloc et inclus des blocs interne <code>{}</code> qui seront exécuté ou non en fonction de la condition</li>
    <li><code>||else||</code> : condition alternative incluse dans le bloc if</li>
    <li>info : <code>if</code> peut être remplacé par <code>si</code> et <code>else</code> par <code>sinon</code></li>
    <li>info avancé : <code>if||v1||condition||v2||</code> peut inclure une case <code>[[nbloc]]</code> avec <code>nbloc</code> la valeur du nombre de bloc à exécuté si la condition est vrai et est prioritaire par rapport à <code>||else||</code> et plus rapide</li>
    <li>exemple de condition simple : <code>[[[{var|a|=1}{if||var|a|||?=||1||{print("a est égal à 1")}||else||{print("a n'est pas égal à 1")}{print("ok")}}]]]</code></li>
    <li>exemple de condition avancée : <code>[[[{var|a|=1}{if||var|a|||?=||1||[[1]]{print("a est égal à 1")}{print("a n'est pas égal à 1")}{print("ok")}}]]]</code></li>
    <li><code>if?||v||</code> et <code>if!||v||</code> sont comme des <code>if||v||!=||0||</code> pour <code>?</code> et <code>if||v||?=||0||</code> pour <code>!</code></li>
    <li>exemple : <code>[[[{var_local|me|=0}{if!||var_local|me|||{print("a")}||else||{print("b")}}]]]</code> affiche <code>a</code></li>
    <li><code>if(arg)</code> : avec <code>arg</code> une série de <code>|| ||</code> qu'il soit simple ou avec <code>!|| ||</code>, des parenthèses imbriqué <code>()</code> et des <code>and</code> et <code>or</code></li>
    <li>exemple : <code>[[[{var_local|me|=12}{si(?||var_local|me||| and ||modulo(var_local|me|;3)||?=||0|| and ||modulo(var_local|me|;6)||?=||0||)[[1]]{print("a")}{print("b")}}]]]</code> renvoie <code>a</code> temps que la variable local <code>me</code> n'est pas null et est un multiple de 6</li>
    <li><code>n</code> est une valeur numérique</li>
    <li><code>repeat||n||</code> : boucle répétée un nombre de fois indiqué, <code>n</code> peut être <code>endless</code> ou <code>infini</code> pour dire que la boucle sera répété indéfiniment ! inclure une sortie avec <code>break()</code> ou <code>exit</code></li>
    <li>exemple de boucle classique: <code>[[[{var|rr|=10}{repeat||var|rr|+1||{print("hello !")}}{print("fin")}]]]</code> va afficher <code>hello !</code> 11 fois (var rr est à 10, +1=11) puis <code>fin</code></li>
    <li>exemple de boucle infini (pas infini) : <code>[[[{var|c|=0}{repeat||endless||{print("Hello ! (num(var|c|+1))")}{if||var|c|||?=||10||{break(1)}||else||{var|c|=++}}}{print("fin")}]]]</code> va afficher <code>hello ! (1...)</code> puis fin la 12 ème fois</li>
    <li><code>exit</code> : quitte le programme</li>
    <li><code>break(n)</code>, <code>pause(n)</code> : arrêt de boucle, <code>n</code> est le nombre d'arrêt de boucle, ! il compte les if aussi si pas en boucle infini !</li>
    <br>
    <li>les bloc de script peuvent être affiché lors de l'exécution grâce à : <code>###sortie:tout###</code>, <code>###sortie:all###</code> ou <code>###output:all###</code></li>
    <li>pour ne plus les affichés lors de l'exécution : <code>###sortie:normale###</code>, <code>###sortie:classique###</code> ou <code>###output:normal###</code></li>
  </ul>

  <h2>Affichage</h2>
  <ul>
    <li><code>print(arg)</code> ou <code>affiche(arg)</code> : affiche une valeur ou un texte <code>arg</code>, si il est entre "..." pas évalué en nombre, sinon évalué. Dans des "" sur print :<br><code>[/n]</code> permet de faire un saut de ligne.<br><code>[/0]</code> arrête la chaîne immédiatement.<br><code>[/l'index']</code> avec <code>'index'</code> permet de faire un charactère interdit : <code>0</code>=<code> </code>, <code>1</code>=<code>"</code>, <code>2</code>=<code>|</code>, <code>3</code>=<code>[</code>, <code>4</code>=<code>]</code>, <code>5</code>=<code>(</code>, <code>6</code>=<code>)</code></li>
    <li><code>output_input(true/false)</code> : active/désactive l'affichage de la saisie de texte de l'utilisateur hors script lancé (soit <code>true</code> soit <code>false</code>)</li>
    <li>peut aussi être en français : <code>sortir_entrée(vrai/faux)</code></li>
    <li><code>###sortie_affiche:pasdevirgule###</code> ou <code>###output_print:notcomma###</code> : supprime les virgules dans les affichages print</li>
    <li><code>###sortie_affiche:virgule###</code> ou <code>###output_print:comma###</code> : laisse les virgules dans les affichages print</li>
    <li><code>###sortie_affiche:[/n]###</code> ou <code>###output_print:[/n]###</code> : saut de ligne automatique entre chaque print</li>
    <li><code>###sortie_affiche:pasde[/n]###</code> ou <code>###output_print:not[/n]###</code> : ne fait pas de saut de ligne automatique entre chaque print</li>
  </ul>

  <h2>Tableaux (tables)</h2>
  <ul>
    <li><code>table|nom|=[[val1;val2;...]]</code> : crée un tableau composé de valeur numérique (sauf si entouré de text())</li>
    <li><code>table|nom|[index]</code> : récupère une valeur du tableau</li>
    <li><code>table|nom|.add(val)</code> : ajoute une valeur au tableau</li>
    <li><code>table|nom|.edit(index)(val)</code> : modifie une valeur du tableau</li>
    <li><code>table|nom|.del(index)</code> : supprime une valeur du tableau</li>
    <li><code>table|nom|.len()</code> : longueur du tableau</li>
    <li><code>table_list()</code> : liste les tableaux existants</li>
    <li><code>table|nom|=suppr()</code> : supprime le tableau</li>
    <li><code>table|nom|=join(table|nom|;table|nom|)</code> : rassemble 2 tableau déjà existant en 1 seul</li>
    <li><code>table|nom|.sea(param)</code> : affiche le tableau complet (<code>param</code> peut être 0 ou 1, 1 pas de retour ligne, 0 retour ligne)</li>
    <br>
    <li>avancée : les index peuvent être multiples car on peu imbriqué des tableaux dans des tableaux (! ne pas dépassé 3 tableaux imbriqués les uns dans les autres sinon risque d'erreur):</li>
    <li>les index peuvent donc ce collé entre eux : <code>[index1][index2]</code></li>
    <li>exemple 1: <code>[[[{table|multi|=[[1;2;[[3;4;[[5;6;7;8;9]]]];10]]}{print(table|multi|[1])}{print(table|multi|[2])}{print(table|multi|[3][1])}{print(table|multi|[3][2])}{print(table|multi|[3][3][1])}{print(table|multi|[3][3][2])}{print(table|multi|[3][3][3])}{print(table|multi|[3][3][4])}{print(table|multi|[3][3][5])}{print(table|multi|[4])}]]]</code> affiche 1 jusqu'à 10</li>
    <li>exemple 2: <code>[[[{table|multi|=[[1;2;[[3;4;[[5;6;7;8;9]]]];10]]}{print(table|multi|.len())}{print(table|multi|.len([3]))}{print(table|multi|.len([3][3]))}]]]</code>affiche 4 3 et 5</li>
  <li>exemple 3: <code>[[[{table|multi|=[[1;2;[[3;4;[[5;6;7;8;9]]]];10]]}{table|multi|.del([4])}{table|multi|.sea()}{table|multi|.del([3][3][5])}{table|multi|.sea()}{table|multi|.del([3][3][4])}{table|multi|.sea()}{table|multi|.del([3][3][3])}{table|multi|.sea()}{table|multi|.del([3][3][2])}{table|multi|.sea()}{table|multi|.del([3][3][1])}{table|multi|.sea()}{table|multi|.del([3][3])}{table|multi|.sea()}{table|multi|.del([3][2])}{table|multi|.sea()}{table|multi|.del([3][1])}{table|multi|.sea()}{table|multi|.del([3])}{table|multi|.sea()}{table|multi|.del([2])}{table|multi|.sea()}{table|multi|.del([1])}{table|multi|.sea()}]]]</code> détruit toute la table progressivement</li>
   <li>exemple 4 : <code>[[[{var_local|p1|=0}{var_local|p2|=0}{var_local|p3|=0}{var_local|p4|=0}{table|b|=[[[[[[[[1.1;3;2.1]];6]];780]];87665]]}{repeat||table|b|.len()||{var_local|p1|=++}{if||table|b|.len([var_local|p1|])||!=||0||{repeat||table|b|.len([var_local|p1|])||{var_local|p2|=++}{if||table|b|.len([var_local|p1|][var_local|p2|])||!=||0||{repeat||table|b|.len([var_local|p1|][var_local|p2|])||{var_local|p3|=++}{if||table|b|.len([var_local|p1|][var_local|p2|][var_local|p3|])||!=||0||{repeat||table|b|.len([var_local|p1|][var_local|p2|][var_local|p3|])||{var_local|p4|=++}{print("text(table|b|[var_local|p1|][var_local|p2|][var_local|p3|][var_local|p4|])")}}||else||{print("text(table|b|[var_local|p1|][var_local|p2|][var_local|p3|])")}}}||else||{print("text(table|b|[var_local|p1|][var_local|p2|])")}}}||else||{print("text(table|b|[var_local|p1|])")}}}]]]</code> li n'importe quel valeur de n'importe quel table dans l'ordre jusqu'à la profondeur 4 (peu être augmenter à l'infini téhoriquement), sortie : 1.1 3 2.1 6 780 87665</li>
  </ul>

  <h2>Variables (var et var_local)</h2>
  <ul>
    <li><code>var|nom|=value</code> est une variable global (stocker dans un fichier donc permanent), <code>nom</code> est le nom de la variable, <code>value</code> est la valeurs que l'on lui donne, si elle est entre <code>" "</code> elle sera en texte, sinon, elle sera numérique</li>
    <li><code>var|nom|</code> sans égale récupère la valeur sur <code>nom</code> de la variable globale</li>
    <li><code>var|nom|=++</code> et <code>var|nom|=--</code> permettent d'incrémenté la variable de + ou - 1 par rapport à sa valeur précédente</li>
    <li><code>var_local|nom|</code> fonctionne exactement pareil que <code>var|nom|</code> hormis qu'elle est locale, donc dans des script (avec <code>use_script</code> voir plus loin) elle peut être réassigné différemment</li>
    <li><code>var_list()</code> affiche le contenu des variables du fichier var.txt (sur la console pas en script)</li>
    <li><code>var_local_list()</code> affiche le contenu des variables de tout les environnements existants (sur la console pas en script)</li>
    <li><code>var_suppr(nom)</code> supprime la variable <code>nom</code> du fichier var.txt (si elle existe)</li>
    <li><code>var_local_suppr(nom)</code> supprime la variable <code>nom</code> dans l'environnement actuel (si elle existe)</li>
    <br>
    <li>spécification :</li>
    <li><code>in_var(recherche)</code> (pour <b>var</b>) cherche dans le fichier var.txt <code>recherche</code> que se soit une valeur ou un nom de variable (recherche au sens propre directement dans le fichier sans traitement, écrire = avant ou après la recherche pour un nom ou une valeur), elle renvoie <code>1</code> si trouvé, sinon <code>0</code>.</li>
    <li><code>var_local_env()</code> (pour <b>var_local</b>) affiche l'environnement dans lequel on se trouve au moment de l'exécution de la commande (pour débug avec affichage automatique uniquement)</li>
    <li><code>clear_var_local_env()</code> et <code>efface_var_local_env()</code> (pour <b>var_local</b>) efface tout les environnements et variables autre que global (le principal est automatiquement global) si son exécution se fait dans global (sinon erreur)</li>
    <li><code>free_var_local()</code> et <code>libère_var_local()</code> (pour <b>var_local</b>) efface toutes les variables de l'environnement actuel (mais pas l'environnement)</li>
  </ul>

  <h2>Autres fonctions utiles</h2>
  <ul>
    <li><code>prompt(arg)</code> : affiche un message comme un print sur <code>arg</code> et attend une entrée qui remplacera <code>prompt(arg)</code> par la valeur de l'utilisateur</li>
    <li><code>execute(arg)</code> : exécute une commande système sur le cmd sur <code>arg</code> (! depuis la 0.3, certaines commandes sont volontairement bloqué)</li>
    <li><code>speak(arg)</code> / <code>parle(arg)</code> : synthèse vocale sur <code>arg</code> comme un print (pas de <code>[/n]</code> ou autre, seulement print)</li>
    <li><code>screen_size(x)</code> et <code>screen_size(y)</code> : taille de vôtre écran en <code>x</code> pixels et <code>y</code> pixels</li>
    <li><code>sleep(val)</code> : pause en millisecondes sur <code>val</code></li>
    <li><code>threading(script)</code>, <code>close_threading()</code> : exécution parallèle, <code>script</code> est un programme sous la forme habituelle <code>[[[ ]]]</code> et <code>close_threading()</code> ferme tout les programmes parallèles en cour d'exécution</li>
  </ul>

  <h2>Exécution de script</h2>
  <ul>
    <li><code>use_script(chemin;input)[scriptname]</code> permet d'exécuté un fichier .frc (ou .txt, c'est du texte) les scripts doivent commencé par <code>#vôtrenomdescript[[[</code> et finir par <code>]]]</code><br><code>chemin</code> est l'emplacement de vôtre fichier, <code>input</code> (pas obligatoire) est récupéré par le script avec <code>[input]</code> n'importe où, <code>scriptname</code> (pas obligatoire mais ne pas écrire [] si pas utile et lancera le script <code>#init[[[</code>), si <code>scriptname</code> est <code>0</code> cela lance le script <code>#init[[[</code> aussi, sinon, cela lance le script qui à le même nom si il existe dans le fichier</li>
   <li>avec <code>use_script(chemin;input)[scriptname]</code> si vous souhaité lancé un script dans le même fichier, vous pouvez utilisé la <code>table|frc_use_script_path|[1]</code> qui contient le chemin du fichier</li>
  </ul>
  
  <h2>DLL</h2>
  <ul>
    <li><code>dll|nom|[fonction(arg)]</code> : exécute une fonction DLL de <code>nom</code> qui est un chemin ou déjà définit, <code>fonction</code> est le nom de la fonction sur la dll à exécuter (const char avec un arg en char), <code>arg</code> est l'argument unique en char passé à la dll</li>
    <li><code>define_dll(nom)(chemin)</code> : définit le chemin de la DLL en <code>nom</code> avec un chemin de dll  valide sur <code>chemin</code></li>
    <li><code>free_dll()</code> : libère les buffers contenant les dll (pour des dll qui exécute des threads ! <code>__declspec(dllexport) volatile int frc_interrupted_dll = 0;</code> passe à <code>1</code> 200ms avant que la dll soit libéré sinon fr-simplecode plante)</li>
    <li>Analyse les arguments de la dll comme les print avec <code>###dll_arg_analysis:true###</code> sinon <code>###dll_arg_analysis:false###</code> laisse les arguments brut passé sans évaluations à la dll</li>
  </ul>

  <h2>Texte</h2>
  <ul>
    <li><code>text(arg)</code>, <code>num(arg)</code> : typage explicite sur <code>arg</code> (pour les table, pas besoin de guillemet pour le texte, utilisé <code>text()</code> dans les [[ ; ]]</code> attention <code>text()</code> depuis la mise à jour, ne prend qu'un objet à éditer en texte à la fois et non plus, écrivé le pour chaque objet</li>
    <li>ex de mise à jour de <code>text()</code> : <code>[[[{var_local|name|="text(prompt("rentre ton nom"))"}{var_local|surname|="text(prompt("rentre ton prenom"))"}{print("text(text_uppercase("nom : text(var_local|name|)")) text(text_lowercase("prénom : text(var_local|surname|)"))")}]]]</code></li>
    <li>les fonctions <code>text_replace()</code>, <code>text_cut()</code>, <code>text_letter()</code>, <code>text_uppercase()</code>, <code>text_lowercase()</code>  et <code>text_word()</code> si dessous ne fonctionne que depuis <code>text()</code> (ex: <code>[[[{print("text(text_replace("moi";"m";"t"))")}]]]</code> affiche <code>toi</code>) :</li>
    <li><code>text_replace("chaîne";"recherche";"remplace")</code> : remplacement de texte de <code>chaîne</code> qui est le texte global sur lequel <code>recherche</code> sera remplacé par <code>remplace</code></li>
    <li><code>text_cut("arg";index1;index2)</code> : <code>arg</code> est la chaîne de caractère qui va être coupé, entre les positions : <code>index1</code> et <code>index2</code>, les index peuvent être positifs ou négatif, pour définir dans quelle sens on compte, du début ou de la fin de la chaîne, si il sont plus grand que </code>arg</code> ou null, message d'erreur. Le texte qui sera supprimé sera entre les deux index en position réel déduite.</li>
    <li><code>text_letter("arg";index)</code> : <code>arg</code> est le texte dont on va récupérer la lettre (le charactère) pointé par <code>index</code> qui peut être positif ou négatif</li>
    <li><code>text_uppercase("arg")</code> : <code>arg</code> est modifié est passe ses charactères minuscule en majuscule</li>
    <li><code>text_lowercase("arg")</code> : <code>arg</code> est modifié est passe ses charactères majuscule en minuscule</li>
    <li><code>text_word("arg";index)</code> : <code>arg</code> est modifié et renvoie uniquement le mot visé par <code>index</code> (grâce au espaces), si il est positif, compte depuis le début, sinon, depuis la fin</li>
    <li><code>text_len("chaîne")</code> : renvoie la longueur de la <code>chaîne</code> qui est en argument</li>
    <li><code>text_count("arg1";"arg2")</code> : compte le nombre de fois que <code>arg2</code> est présent dans <code>arg1</code></li>
    <li><code>text_find("arg1";"arg2";index)</code> : cherche <code>arg2</code> dans <code>arg1</code> et cherche la position voulu par <code>index</code> qui définit dans <code>arg1</code> lequel on veut, la fonction renvoie en nombre la position du premier charactère voulu sinon 0 si il n'existe pas de <code>arg2</code> dans <code>arg1</code> ou pas assez de <code>arg2</code> dans <code>arg1</code> à cause de <code>index</code></li>
    <li><code>text_eval("arg1";op;"arg2")</code> : comparaison texte avec <code>arg1</code> le texte principal et <code>arg2</code> le texte de comparaison<br>
    <code>op</code> est le type de recherche, il peut être <code>?=</code> =, <code>!=</code> !=, <code>/=</code> commence par, <code>\=</code> fini par, <code>#=</code> contient, et <code>!#=</code> ne contient pas, la fonction <code>text_eval("arg1";op;"arg2")</code> renvoie alors <code>1</code> ou <code>0</code> si vrai ou faux</li>
    <li>exemple de code avec <code>text()</code> qui inverse les lettres saisie par l'utilisateur : <code>[[[{var_local|textd|="text(prompt("vôtre texte à inversé"))"}{var_local|textf|=""}{var_local|indexx|=0}{var_local|alphabet|="abcdefghijklmnopqrstuvwxyz"}{repeat||text_len("text(var_local|textd|)")||{var_local|indexx|=++}{var_local|letter|="text(text_letter("text(var_local|textd|)";var_local|indexx|))"}{var_local|index|="num(text_find("text(var_local|alphabet|)";"text(var_local|letter|)";1)*-1)"}{if||var_local|index|||!=||0||{var_local|letter|="text(text_letter("text(var_local|alphabet|)";var_local|index|))"}}{var_local|textf|="text(var_local|textf|)text(var_local|letter|)"}}{print("text(var_local|textf|)")}]]]
</code></li>
  </ul>

  <h2>Charactère interdit dans du texte</h2>
  <ul>
  <li>les charactères interdits dans le texte pour des raisons de bon fonctionnement du code sont :<br><code>" | ( ) { } [ ]</code><br>leurs utilisations peux provoqué des erreurs surtout en cas de non équité des éléments, par exemple, il faut toujours fermé une parenthèse ouverte ...</li>
  <li>L'utilisation de ces charactères dans les noms de variables et autre est donc interdite et provoque un message d'erreur</li>
  </ul>

  <h2>Paramètres système</h2>
  <ul>
    <li>Modifiables via le fichier <code>fr-simplecode.conf</code> avec la commande <code>CONF</code> (<code>CONF</code> contient la majorité des paramètres sur 1 état lors du premier lancement de l'application)</li>
    <li>Exemples : <code>###sortie_erreur:true###</code>, <code>###stop_script_erreur:false###</code>, etc.</li>
    <li>+ les paramètres système de vôtre fr-simplecode sont dans <code>info</code></li>
  </ul>
  <h2>Autre info</h2>
  <ul>
   <li>la fonction <code>info</code> contient toute la doc de manière différente et montre d'autre choix non expliqué ici, et peut varier en fonction de vôtre version exacte</li>
   <li>utiliser <code>licence</code> pour avoir la licence de fr-simplecode</li>
   <li><code>version()</code> renvoie la version de l'app en nombre depuis la 0.3 (renvoie <code>0.3</code> si la version est 0.3 ...)</li>
  </ul>
<h2>merci d'avoir choisi fr-simplecode</h2>
<img width="142" height="154" alt="calcullogo" src="https://github.com/user-attachments/assets/a43b8844-1804-4935-a6b2-10611018558d" />
