<h1>Bienvenue sur le wiki fr-simplecode !</h1>


<h3>fr-simplecode est un language de code informatique consu sur la base d'une interface de calculatrice (première version en c et python pour une interface tkinter sur le référenciel calculatrice-windows.exe : https://github.com/argentrocher/calculatrice-windows.exe sous le nom de principal_calculatrice.exe)</h3>

<img width="142" height="154" alt="calcullogo" src="https://github.com/user-attachments/assets/a43b8844-1804-4935-a6b2-10611018558d" />

 <h3>dernière version de fr-simplecode0.3 inclu : </h3>

 <h2>Fonctions de base</h2>
  <ul>
    <li>Calculs : addition, soustraction, multiplication, division (utilisez le point <code>.</code> pour les décimales)</li>
    <li><code>rep</code> : reprend le résultat précédent</li>
    <li><code>m</code> : sauvegarde le résultat précédent</li>
    <li><code>m+</code> : importe le résultat sauvegardé dans <code>rep</code></li>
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
    <li><code>v1</code> et <code>v2</code> sont des valeurs numériques. <code>condition</code> est un signe d'évaluation, il peut être <code>?=</code> = , <code>!=</code>, <code><=</code>, <code>>=</code>, <code><</code> ou <code>></code>.</li>
    <li><code>if||v1||condition||v2||</code> est une condition de script il se trouve dans un bloc et inclus des blocs interne <code>{}</code> qui seront exécuté ou non en fonction de la condition</li>
    <li><code>||else||</code> : condition alternative incluse dans le bloc if</li>
    <li>info : <code>if</code> peut être remplacé par <code>si</code> et <code>else</code> par <code>sinon</code></li>
    <li>info avancé : <code>if||v1||condition||v2||</code> peut inclure une case <code>[[nbloc]]</code> avec <code>nbloc</code> la valeur du nombre de bloc à exécuté si la condition est vrai et est prioritaire par rapport à <code>||else||</code> et plus rapide</li>
    <li>exemple de condition simple : <code>[[[{var|a|=1}{if||var|a|||?=||1||{print("a est égal à 1")}||else||{print("a n'est pas égal à 1")}{print("ok")}}]]]</code></li>
    <li>exemple de condition avancée : <code>[[[{var|a|=1}{if||var|a|||?=||1||[[1]]{print("a est égal à 1")}{print("a n'est pas égal à 1")}{print("ok")}}]]]</code></li>
    <li><code>n</code> est une valeur numérique</li>
    <li><code>repeat||n||</code> : boucle répétée un nombre de fois indiqué, <code>n</code> peut être <code>endless</code> ou <code>infini</code> pour dire que la boucle sera répété indéfiniment ! inclure une sortie avec <code>break()</code> ou <code>exit</code></li>
    <li>exemple de boucle classique: <code>[[[{var|rr|=10}{repeat||var|rr|+1||{print("hello !")}}{print("fin")}]]]</code> va afficher <code>hello !</code> 11 fois (var rr est à 10, +1=11) puis <code>fin</code></li>
    <li>exemple de boucle infini (pas infini) : <code>[[[{var|c|=0}{repeat||endless||{print("Hello ! ("var|c|+1")")}{if||var|c|||?=||10||{break(1)}||else||{var|c|=++}}}{print("fin")}]]]</code> va afficher <code>hello ! (1...)</code> puis fin la 12 ème fois</li>
    <li><code>exit</code> : quitte le programme</li>
    <li><code>break(n)</code>, <code>pause(n)</code> : arrêt de boucle, <code>n</code> est le nombre d'arrêt de boucle, ! il compte les if aussi si pas en boucle infini !</li>
    <br>
    <li>les bloc de script peuvent être affiché lors de l'exécution grâce à : <code>###sortie:tout###</code>, <code>###sortie:all###</code> ou <code>###output:all###</code></li>
    <li>pour ne plus les affichés lors de l'exécution : <code>###sortie:normale###</code>, <code>###sortie:classique###</code> ou <code>###output:normal###</code></li>
  </ul>

  <h2>Affichage</h2>
  <ul>
    <li><code>print(arg)</code> ou <code>affiche(arg)</code> : affiche une valeur ou un texte <code>arg</code>, si il est entre "..." pas évalué en nombre, sinon évalué. <code>[/n]</code> dans des "" sur print permet de faire un saut de ligne.</li>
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
    <li><code>table|nom|[index]</code> : récupère une valeur</li>
    <li><code>table|nom|.add(val)</code> : ajoute une valeur</li>
    <li><code>table|nom|.edit(index)(val)</code> : modifie une valeur</li>
    <li><code>table|nom|.del(index)</code> : supprime une valeur</li>
    <li><code>table|nom|.len()</code> : longueur du tableau</li>
    <li><code>table_list()</code> : liste les tableaux</li>
    <li><code>table|nom|.sea(param)</code> : affiche le tableau complet (<code>param</code> peut être 0 ou 1, 1 pas de retour ligne, 0 retour ligne)</li>
    <br>
    <li>avancée : les index peuvent être multiples car on peu imbriqué des tableaux dans des tableaux :</li>
    <li>les index peuvent donc ce collé entre eux : <code>[index1][index2]</code></li>
    <li>exemple 1: <code>[[[{table|multi|=[[1;2;[[3;4;[[5;6;7;8;9]]]];10]]}{print(table|multi|[1])}{print(table|multi|[2])}{print(table|multi|[3][1])}{print(table|multi|[3][2])}{print(table|multi|[3][3][1])}{print(table|multi|[3][3][2])}{print(table|multi|[3][3][3])}{print(table|multi|[3][3][4])}{print(table|multi|[3][3][5])}{print(table|multi|[4])}]]]</code> affiche 1 jusqu'à 10</li>
    <li>exemple 2: <code>[[[{table|multi|=[[1;2;[[3;4;[[5;6;7;8;9]]]];10]]}{print(table|multi|.len())}{print(table|multi|.len([3]))}{print(table|multi|.len([3][3]))}]]]</code>affiche 4 3 et 5 (! actuellement un erreur est lors d'une triple table sur .len([3][3]) mais pour exemple)</li>
  <li>exemple 3: <code>[[[{table|multi|=[[1;2;[[3;4;[[5;6;7;8;9]]]];10]]}{table|multi|.del([4])}{table|multi|.sea()}{table|multi|.del([3][3][5])}{table|multi|.sea()}{table|multi|.del([3][3][4])}{table|multi|.sea()}{table|multi|.del([3][3][3])}{table|multi|.sea()}{table|multi|.del([3][3][2])}{table|multi|.sea()}{table|multi|.del([3][3][1])}{table|multi|.sea()}{table|multi|.del([3][3])}{table|multi|.sea()}{table|multi|.del([3][2])}{table|multi|.sea()}{table|multi|.del([3][1])}{table|multi|.sea()}{table|multi|.del([3])}{table|multi|.sea()}{table|multi|.del([2])}{table|multi|.sea()}{table|multi|.del([1])}{table|multi|.sea()}]]]</code> détruit toute la table progressivement</li>
  </ul>

  <h2>Autres fonctions utiles</h2>
  <ul>
    <li><code>prompt(arg)</code> : affiche un message et attend une entrée</li>
    <li><code>execute()</code> : exécute une commande système</li>
    <li><code>local(valeur)</code> / <code>inlocal()</code> : mémoire locale (vive)</li>
    <li><code>speak(arg)</code> / <code>parle(arg)</code> : synthèse vocale</li>
    <li><code>screen_size(x/y)</code> : taille de l'écran</li>
    <li><code>sleep(ms)</code> : pause en millisecondes</li>
    <li><code>threading(script)</code>, <code>close_threading()</code> : exécution parallèle</li>
  </ul>

  <h2>DLL</h2>
  <ul>
    <li><code>dll|nom|[fonction(arg)]</code> : exécute une fonction DLL</li>
    <li><code>define_dll(nom)(chemin)</code> : définit le chemin de la DLL</li>
    <li><code>free_dll()</code> : libère les buffers</li>
    <li>Analyse d'arguments avec <code>###dll_arg_analysis:true/false###</code></li>
  </ul>

  <h2>Texte</h2>
  <ul>
    <li><code>text(arg)</code>, <code>num(arg)</code> : typage explicite</li>
    <li><code>text_replace("chaîne";"recherche";"remplace")</code> : remplacement de texte</li>
    <li><code>text_eval("arg1";op;"arg2")</code> : comparaison texte</li>
  </ul>

  <h2>Paramètres système</h2>
  <ul>
    <li>Modifiables via le fichier <code>fr-simplecode.conf</code> avec la commande <code>CONF</code></li>
    <li>Exemples : <code>###sortie_erreur:true###</code>, <code>###stop_script_erreur:false###</code>, etc.</li>
  </ul>
