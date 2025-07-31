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
    <li><code>var|nom|=valeur</code> : crée ou modifie une variable</li>
    <li><code>var|nom|</code> : rappelle la variable</li>
    <li><code>var_list()</code> : liste des variables</li>
    <li><code>var_suppr(nom)</code> : supprime une variable</li>
    <li><code>var_suppr(all)</code> : supprime toutes les variables</li>
    <li><code>in_var(recherche)</code> : vérifie si une valeur ou une variable existe</li>
  </ul>

  <h2>Temps et date</h2>
  <ul>
    <li><code>time()</code> : heure, minute, seconde</li>
    <li><code>time('h'/'m'/'s'/'ms')</code> : heure, minute, seconde, milliseconde</li>
    <li><code>date</code> : date complète</li>
    <li><code>day</code> : jour de la semaine</li>
    <li><code>num_day()</code> : numéro du jour</li>
  </ul>

  <h2>Affichage</h2>
  <ul>
    <li><code>{print(argument)}</code> ou <code>{affiche(argument)}</code> : affiche une valeur ou un texte</li>
    <li><code>output_input(true/false)</code> : active/désactive l'affichage de l'entrée utilisateur</li>
    <li><code>{###sortie_affiche:pasdevirgule###}</code> : supprime les virgules dans les affichages</li>
    <li><code>{###sortie_affiche:[/n]###}</code> : saut de ligne automatique</li>
  </ul>

  <h2>Contrôle de programme</h2>
  <ul>
    <li><code>[[[ ]]]</code> : délimite un programme</li>
    <li><code>{if||v1||condition||v2||{}}</code> : condition</li>
    <li><code>||else||</code> : condition alternative</li>
    <li><code>{repeat||n||{}}</code> : boucle répétée</li>
    <li><code>{exit}</code> : quitte le programme</li>
    <li><code>break(n)</code>, <code>pause(n)</code> : arrêt de boucle</li>
  </ul>

  <h2>Tableaux (tables)</h2>
  <ul>
    <li><code>table|nom|=[[val1;val2;...]]</code> : crée un tableau</li>
    <li><code>table|nom|[index]</code> : récupère une valeur</li>
    <li><code>table|nom|.add(val)</code> : ajoute une valeur</li>
    <li><code>table|nom|.edit(index)(val)</code> : modifie une valeur</li>
    <li><code>table|nom|.del(index)</code> : supprime une valeur</li>
    <li><code>table|nom|.len()</code> : longueur du tableau</li>
    <li><code>table_list()</code> : liste les tableaux</li>
    <li><code>table|nom|.sea(1)</code> : affiche le tableau</li>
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
    <li>Modifiables via le fichier <code>fr-simplecode.conf</code></li>
    <li>Exemples : <code>###sortie_erreur:true###</code>, <code>###stop_script_erreur:false###</code>, etc.</li>
  </ul>
