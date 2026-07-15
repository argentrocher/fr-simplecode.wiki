<h1>nouveauté de la version fr-simplecode0.4</h1>
<h2>normalisation des nombres en double</h2>
<ul>
<li>les nombres/valeur numérique de programme sont désormais disponible jusqu'à 15 de manière stable (16 si on considère le signe)</li>
<li>la virgule des nombre ressort désormais automatiquement en <code>.</code> et ne varie plus en <code>,</code>, même si la lecture n'est pas bloquer pour celle-ci ; ex: 1,23 donnera <code>1.23</code> sans erreur</li>
<li>pour activer l'affichage en virgule <code>,</code> partiel (hors appel par <code>num()</code>) comme la 0.3 : <code>###mode_virgule:oui###</code> ou <code>###comma_mode:true###</code>, pour remettre en <code>.</code> <code>###mode_virgule:non###</code> ou <code>###comma_mode:false###</code></li>
<li>la fixation des nombres sans virgule reste à deux chiffres après la virgule de manière automatique ; ex: 12 donnera <code>12.00</code> ou 12,1 donnera <code>12.10</code></li>
<li>si vous souhaité un affichage en puissance si la valeur est trop élevée par rapport au buffer standard, vous pouvez utilisé le mode scientifique :<ul><li>activer : <code>###mode_scientifique:oui###</code> ou <code>###scientific_mode:true###</code></li><li>désactiver : <code>###mode_scientifique:non###</code> ou <code>###scientific_mode:false###</code></li></ul></li>
<li>Les valeurs <code>infini</code>/<code>endless</code> sont désormais autoriser dans les calculs directement, ils ont la valeur de <strong>10^308</strong> qui est environs le maximum d'un double, et si l'on fait <code>infini+infini</code> cela fait 1 pour toujours ... </li>
</ul>
<h2>charactères spécifique en texte " "</h2>
<ul>
<li><code>[/n]</code>,<code>[/t]</code>,<code>[/r]</code>,<code>[/a]</code>,<code>[/b]</code>,<code>[/0]</code>,<code>[/l0]</code>,<code>[/l1]</code>,<code>[/l2]</code>,<code>[/l3]</code>,<code>[/l4]</code>,<code>[/l5]</code>,<code>[/l6]</code> sont désormais disponibles partout est sécurisé.</li>
<li>=<code>\n</code>, <code>\t</code>, <code>\r</code>, <code>\a</code>, <code>\b</code>, <code>\0</code>,   <code> </code>,   <code>\"</code>,   <code>|</code>,   <code>[</code>,   <code>]</code>,   <code>(</code>,   <code>)</code> (correspondance).</li>
<li><code>[/xHH]</code> : <code>HH</code> correspond à un code de caractère hexadécimal, remplacer automatiquement par le caractère si la valeur est correct, sinon reste tel quel.</li>
<li><code>prompt()</code> et <code>dll||[fonctionname(arg)]</code> : sortie et réponse (parsing inverse).</li>
<li><code>speak()</code> et <code>print()</code> : sortie.</li>
<li>toutes les fonction qui commence par text (ex: <code>text_eval("arg";op;"arg")</code> ou <code>text_letters("arg";index;index)</code> ...)</li>
<li><code>set_input()</code> vers le fichier input.</li>
</ul>
<h2>nouvelle fonction mathématique :</h2>
<ul>
<li><code>pow(v1;v2)</code> : permet de faire une puissance (ou une racine si <span>$v2<1$</span> et <span>$v2>0$</span>) de <code>v1</code> par <code>v2</code></li>
<li><code>hash("arg")</code> permet de hachage du texte <code>arg</code> en un nombre haché sur la partie entière de 11 chiffres maximum, et 3 à quatre décimaux donnant la longueur du texte <code>arg</code> (! le hachage d'un texte en nombre ne peut pas être reconstruit avec le nombre haché)</li>
</ul>
<h2>ajout de time :</h2>
<ul>
<li><code>time(reset)</code> vide le buffer de <code>time(info)</code> si il n'est pas à 0 (vide)
<ul>
  <li>si <code>time(reset)</code> renvoie 1 cela signifie que le timer n'est pas en cour donc qu'il a été end mais qu'il n'a pas encore été vidé avant, donc maintenant il l'est.</li>
  <li>dans tout les autres cas, <code>time(reset)</code> renvoie 0.</li>
  <li>Exemple : 
  <pre><code>
Console frc :
time(info) --> 0.00
time(reset) --> 0.00
time(start) --> 1.00
time(reset) --> 0.00 (NULL: used and not end)
time(info) --> delay since the start (in number)
time(end) --> delay since the start (in number)
time(info) --> delay equal to end (in number)
time(reset) --> 1.00
time(info) --> 0.00
time(reset) --> 0.00 (NULL: used and not start and end after)
  </code></pre>
  </li>
</ul>
</li>
<li><code>time_delay()</code> et <code>time_delay(arg)</code>:
<ul>
 <li><code>time_delay()</code> sans argument ou avec un argument de valeur null (<code>0</code>) renvoie le temps actuel sous la forme: <code>jourheureminuteseconde.milliseconde</code><br>(jour-3chiffres,heure/minute/seconde-2chiffre,milliseonde-3chiffres)</li>
 <li><code>time_delay(arg)</code> avec <code>arg</code> un argument provenant d'un ancien <code>time_delay()</code> (ou sous le même format en nombre sinon renvoie <code>-1</code>) renvoie sous le même format que time_delay() la différence de temps écoulé entre les deux.</li>
 <li>Exemple :
 <pre><code>
var_local|u| = time_delay() <strong>or</strong> var_local|u| = time_delay(0) → is a actual time
print(var_local|u|) → is a time, example : 317162117.342
sleep(250) → break of 250 ms
var_local|uu| = time_delay(var_local|u|) → is a elapsed time ~= 250 ms
print(var_local|uu|) → elapsed time, example : 0.258
.
Code frc : [[[{var_local|u|=time_delay(0)}{print(var_local|u|)}{sleep(250)}$//pause de 250ms//${var_local|uu|=time_delay(var_local|u|)}{print(var_local|uu|)}]]]
 </code></pre>
 </li>
</ul>
</li>
</ul>
<h2>les tables : modification</h2>
<ul>
<li>attention, les tables sont désormais évalué pour toutes les valeurs, pour écrire du texte, entre <code>" "</code> obligatoire, sinon le reste est évalué en nombre
<ul>
<li>fonctions concernées :</li>
<li><code>table|name|=[[6;[[2+2;4]]; ... ;"a"]]</code>, <code>table|name|.edit()()</code> et <code>table|name|.add()</code></li>
</ul>
</li>
<h5>considérer les <code>table||</code> si dessous avec un nom variable situé entre les | | précédemment appelé <code>name</code> mais peut varier selon vos choix</h5>

  <li>
    <code>table||.become("arg")</code>
    <ul>
      <li>en début d'un block uniquement, pas de réponse et avec arg entre <code>" "</code> obligatoire.</li>
      <li><code>arg</code> est une table pouvant être fournie avec la fonction <code>text()</code>.</li>
      <li>Permet de lire une table issue de la version 0.3.</li>
      <li>Les valeurs textuelles sont automatiquement entourées de guillemets <code>" "</code> par détection dans la table fournit.</li>
      <li>Aucune opération de table si dessous n’est effectuée dans cette forme.</li>
      <li>Exemple : 
      <pre><code>
var_local|a| = "[[moi;6;18;[[ok;no;999.9]];11]]"
table|a|.become("text(var_local|a|)")
Résultat table|a| → [["moi";6.00;18.00;[["ok";"no";999.90]];11.00]]
.
Code frc : [[[{var_local|a|="[[moi;6;18;[[ok;no;999.9]];11]]"}{table|a|.become("text(var_local|a|)")}{table|a|.sea()}]]]
      </code></pre>
    </ul>
  </li>

  <li>
    <code>table||=...</code>
    <ul>
      <li>Permet  désormais de combiner plusieurs tables entre elles et d’effectuer des calculs simples (voir version matricielle de cette méthode pour autres calculs si dessous).</li>
      <li>Pour reprendre une table existante, il suffit d’écrire <code>table||</code> dans le calcul (<code>table||![0]</code> le permet aussi, voir si dessous).</li>
      <li>
        <strong>Ajouter des cases :</strong>
        <ul>
          <li>Utiliser <code>+</code> avec une nouvelle table ou des valeurs directes.</li>
          <li>Exemple :
            <pre><code>
table|a| = [[3;"jhon";7]]
table|a| = table|a| + [[1;2]]
Résultat table|a| → [[3.00;"jhon";7.00;1.00;2.00]] 
.
Code frc : [[[{table|a|=[[3;"jhon";7]]}{table|a|=table|a|+[[1;2]]}{table|a|.sea()}]]]
            </code></pre>
            ajoute les cases <code>1</code> et <code>2</code> à la fin de la table a déjà existante.
          </li>
        </ul>
      </li>
      <li>
        <strong>Retirer des cases :</strong>
        <ul>
          <li>Utiliser <code>-</code> suivi d’une table contenant les valeurs à retirer.</li>
          <li>Les suppressions se font en partant de la fin, uniquement au niveau 0 (pas de sous-tables).</li>
          <li>Exemple :
            <pre><code>
table|a| = [[3;56;9;67;8;56;77;0;56;[[56;9]];18]]
table|a| = table|a| - [[56;56]]
Résultat → [[3.00;56.00;9.00;67.00;8.00;77.00;0.00;[[56.00;9.00]];18.00]]
.
Code frc : [[[{table|a|=[[3;56;9;67;8;56;77;0;56;[[56;9]];18]]}{table|a|=table|a|-[[56;56]]}{table|a|.sea()}]]]
            </code></pre>
          </li>
        </ul>
    <li><strong>les autres opérations possibles sur <code>table||=...</code> (à la fin de la commande uniquement)</strong>
    <ul>
      <li>Les opérateurs utilisables au niveau 0 (pas de sous-tables) :
        <ul>
          <li><code>+</code> : addition</li>
          <li><code>-</code> : soustraction</li>
          <li><code>*</code> : multiplication</li>
          <li><code>/</code> : division</li>
          <li><code>%</code> : modulo</li>
          <li><code>#</code> : division entière</li>
          <li><code>^</code> : puissance</li>
        </ul>
      </li>
      <li>Lorsqu’un opérateur est rencontré, toute la fin de l’expression est considérée comme un nombre (aucune sous-table après).</li>
      <li>Éviter de mélanger les opérations de table (<code>-</code>) et les calculs numériques dans une même ligne.</li>
      <li>Exemple :
        <pre><code>
table|a| = [[3;56;9;67;8;56;77;0;56;[[56;9]];18]]
table|a| = table|a| + 3
Résultat → [[6.00;59.00;12.00;70.00;11.00;59.00;80.00;3.00;59.00;[[56.00;9.00]];21.00]]
.
Code frc : [[[{table|a|=[[3;56;9;67;8;56;77;0;56;[[56;9]];18]]}{table|a|=table|a|+3}{table|a|.sea()}]]]
        </code></pre>
        donc <code>[[56;9]]</code> n'est pas impacté par le +3
      </li>
    </ul>
    </li>
    <li><strong>Remarque :</strong><br>Les <code>table||=...</code> sur des tableaux très grands sont des opérations lentes car la mémoire est allouée dynamiquement et proportionnellement aux besoins. Pour des boucles, préférez les autres fonctions si possible.</li>
    </ul>
  </li>

  <li>
    <code>table||=**...</code>
    <ul>
      <li>Effectue des <strong>opérations matricielles</strong> entre tables.</li>
      <li>Les calculs sont appliqués aux cases correspondantes des tables.</li>
      <li>Les multiplications implicites entre tables sont autorisées.</li>
      <li>Un élément non encadré par <code>[[]]</code> est traité comme une table à une seule case et appliqué à toutes les cases de la table de gauche.</li>
      <li>Les textes sont prioritaires sur les nombres et ne sont jamais modifiés.</li>
      <li>Si deux textes sont combinés, celui de gauche est conservé.</li>
      <li>Exemples :</li>
      <ul>
        <li>
          <strong>Exemple 1 :</strong>
          <pre><code>
table|a| = **[[3;45;67;[[34;"f";6]];7;[[1;4]]]] + (5+6)
Résultat → [[14.00;56.00;78.00;[[45.00;"f";17.00]];18.00;[[12.00;15.00]]]]
.
Code frc : [[[{table|a|=**[[3;45;67;[[34;"f";6]];7;[[1;4]]]]+(5+6)}{table|a|.sea()}]]]
          </code></pre>
        </li>
        <li>
          <strong>Exemple 2 :</strong>
          <pre><code>
table|a| = **[[3;45;67;[[34;6;"f"]];7;[[1;4]]]] [[1;[[2;3]]]]
Résultat → [[3.00;[[90.00;135.00]];67.00;[[68.00;18.00;"f"]];7.00;[[2.00;12.00]]]]
.
Code frc : [[[{table|a|=**[[3;45;67;[[34;6;"f"]];7;[[1;4]]]][[1;[[2;3]]]]}{table|a|.sea()}]]]
          </code></pre>
          car le <code>*</code> est implicite, cela revient à : <code>table|a|=**[[3;45;67;[[34;6;"f"]];7;[[1;4]]]]*[[1;[[2;3]]]]</code>.
        </li>
        <li>
          <strong>Exemple 3 :</strong>
          <pre><code>
table|a| = **"momo" + [[1;3;67;[[34;"f";"kkk";4;[[34]]]];17;"c"]]
Résultat → [["momo";"momo";"momo";[["momo";"momo";"momo";"momo";[["momo"]]]];"momo";"momo"]]
          </code></pre>
          car <code>"momo"</code> est prioritaire aux autres textes vu qu'il est sur la gauche.
        </li>
      </ul>
    </ul>
  </li>

  <li>
    <code>table||![]</code>
    <ul>
      <li>Permet d’accéder à des sous-tables via des index entre crochets.</li>
      <li>Les index commencent à 1 (pas de 0 sauf cas exceptionnel).</li>
      <li><code>[1]</code> → première case de la table, etc ...</li>
      <li><code>[0]</code> → renvoie toute la table, sans index supplémentaires si un seul et unique index profondeur 0.</li>
      <li>Exemple :
        <pre><code>table||![0] ⇔ table||.sea() (sans l'affichage)</code></pre>
      </li>
      <li>Différences avec <code>table||[]</code> :
        <ul>
          <li><code>table||![]</code> retire les guillemets des textes pour un affichage brut.</li>
          <li>Peut renvoyer un ensemble de sous-cases, pas seulement une valeur simple comme table||[].</li>
        </ul>
      </li>
      <li>Exemples :
        <pre><code>
table|n| = [[3;78.986;[[12;6;"word"]];"word"]]
table|n|![3] → [[12.00;6.00;word]] (sous table)
table|n|[3]  → 12.00
.
Code frc : [[[{table|n|=[[3;78.986;[[12;6;"word"]];"word"]]}{print("text(table|n|![3])")}{print("text(table|n|[3])")}]]]
        </code></pre>
      </li>
      <li><strong>Assignation autorisée :</strong>
        <pre><code>
table|n| = [[3;78.986;[[12;6;"word"]];"word"]]
table|a| = table|n|![3]
Résultat → [[12.00;6.00;"word"]]
.
Code frc : [[[{table|n|=[[3;78.986;[[12;6;"word"]];"word"]]}{table|a|=table|n|![3]}{table|a|.sea()}]]]
        </code></pre>
      </li>
      <li><strong>Si la case visé est une simple valeur, le résultat sera le même :</strong>
        <pre><code>
table|n| = [[3;78.986;[[12;6;"word"]];"word"]]
table|n|![3][2] → 6.00 
table|n|[3][2]  → 6.00
.
Code frc : [[[{table|n|=[[3;78.986;[[12;6;"word"]];"word"]]}{print("text(table|n|![3][2])")}{print("text(table|n|[3][2])")}]]]
        </code></pre>
      </li>
    </ul>
  </li>
  <li><code>table||=++</code>
    <ul>
      <li>Permet d'ajouté une case à la fin d'une table (qui existe ou non).</li>
      <li>La nouvelle case créer est automatiquement un nombre de valeur <code>0.00</code>.</li>
      <li><strong>Exemple 1 :</strong>
      <pre><code>
table|a| = [[]] --> nul
table|a| = ++
Résultat → [[0.00]]
.
Code frc : [[[{table|a|=[[]]}{table|a|=++}{table|a|.sea()}]]]
      </code></pre>
      </li>
      <li><strong>Exemple 2 :</strong>
      <pre><code>
table|a| = [[2;98;"ok";[[3;4]]]] 
table|a| = ++
Résultat → [[2.00;98.00;"ok";[[3.00;4.00]];0.00]]
.
Code frc : [[[{table|a|=[[2;98;"ok";[[3;4]]]]}{table|a|=++}{table|a|.sea()}]]]
      </code></pre>
      </li>
    </ul>
  </li>
  <li><code>table||=--</code>
    <ul>
      <li>Permet de retiré la dernière case d'une table en partant de la fin.</li>
      <li><strong>Exemple :</strong> 
      <pre><code>
table|a| = [[2;98;"ok";[[3;4]];9]] 
table|a| = --
Résultat → [[2.00;98.00;"ok";[[3;4]]]]
.
Code frc : [[[{table|a|=[[2;98;"ok";[[3;4]];9]]}{table|a|=--}{table|a|.sea()}]]]
      </code></pre>
      </li>
    </ul>
  </li>
</ul>

<h2>use_script :  nouveau moyen de définition de l'input</h2>
<ul>
  <li><code>set_input(arg)</code> avec <code>arg</code> un chaîne comme pour les fonctions <code>print()</code>/<code>return()</code> (ex: arg=<code>6+6 " = "2*6</code> revient à <code>"12 = 12"</code>),</li> 
  <li>cela permet de redéfinir la valeur de l'input même si la priorité revient à <code>use_script(chemin;input)[script]</code> si son paramètre <code>input</code> est définit dans l'appel.</li>
</ul>

<h2>dll : amélioration de la commande possible :</h2>
<ul>
  <li><code>dll|nameorpath|[functionname(arg)]</code> reste toujours valide, l'argument <code>arg</code> type C est toujours un <code>char*</code> et le renvoie est un <code>const char</code></li>
  <li><code>dll|nameorpath|[[returnfunctype;argtype]functionname(arg)]</code> permet désormais de choisir ce que fait la fonction dll pour la compatibilité (voir spécification de la dll en question)</li>
  <li><code>returnfunctype</code> et <code>argtype</code> ont les mêmes choix possibles : ils peuvent êtres : <code>char</code> pour string, <code>int</code> pour un entier, <code>double</code> pour un nombre en double, <code>float</code> pour un nombre flottant, <code>bool</code> pour un booléen (spécification C compatible int 0/1), <code>void</code>, <code>null</code> ou <code>none</code> pour pas d'argument à l'envoie ou de réponse attendu.</li>
  <li>ajout : <code>nameorpath</code> utilise désormais les chemins défini dans le path après le test dans le fichier define_dll_frc.txt si il échoue (attention, si le nom est présent dedans, il sera prioritaire et affichera l'erreur)</li>
  <li>Exemple : 
  <pre><code>

Code frc : [[[{print(dll|msvcrt.dll|[[double;double]cos(0)]))}]]] -> affiche 1.00

Code frc : [[[{print(dll|msvcrt.dll|[[bool;int]isalpha(65)])}]]] -> 65 est le code 'A' donc renvoie 1 vrai

Code frc : [[[{dll|msvcrt.dll|[[int;char]printf("a[/n]")]}]]] -> affiche a

  </code></pre>
  </li>
</ul>

<h2>execute(arg) : modification du code interne</h2>

<ul>
  <li><code>execute(arg)</code> : arg est toujours une commande du cmd (! pas de " " autour de arg, le texte est déjà en temps que commande (cela permet d'utiliser les " comme dans des commandes directement dans le cmd)).</li>
  <li>ajout du code de retour : <code>0</code> si la commande échoue dans le cmd (aussi avant si la commande est refusé mais cela provoque un blocage exception de l'interpréteur), sinon, la commande renvoie <code>1</code> après l'exécution de celle-ci.</li>
  <li>! Les commandes comprenant le mot cmd , PowerShell sont bloqué volontairement.</li>
  <li>Exemple :<pre>

Code frc : [[[{print(execute(start msedge))}]]] -> affiche 1 après avoir démarré le navigateur edge
  </pre></li>
</ul>

<h2>amélioration de threading(script) :</h2>

<ul>
  <li><code>threading(script)</code> avec <code>script</code> un script frc (pas trop long, appeler une fonction de préférence) peut désormais être utilisé avec <code>text()</code>, elle renvoie une adresse qui peut être utilisé dans les autres fonctions suivante (voir spécification technique pour plus de détail)</li>
  <li>les fonctions si dessous sont toutes des fonctions sans retour (void), et doivent être écrit en instruction seule par block.</li>
  <li><code>close_threading(arg)</code> avec <code>arg</code> vide ou de valeur numérique 0 ferme l'ensemble des threads (l'appelant aussi si un <code>threading()</code>).<br>
  Avec valeur numérique non nul, le thread est fermé immédiatement (option déconseiller car cela force le thread à ce fermé même à un emplacement critique, a utiliser uniquement en toute fin de processus, et pas sur la console).<br>
  Si c'est un contenu entre " ", cela doit être la valeur de sortie de <code>threading()</code>, le thread qui ce fermera sera donc uniquement celui en question.</li>
  <li><code>lock_threading(arg)</code> avec <code>arg</code> vide bloque tout les threads y compris l'appelant si c'est un thread, jusqu'à l'appel de la fonction si dessous.<br>
Si c'est un contenu entre " ", cela doit être la valeur de sortie de <code>threading()</code>, le thread en question sera donc en attente jusqu'à l'appel de la fonction si dessous.</li>
  <li><code>unlock_threading(arg)</code> avec <code>arg</code> vide libère tout les threads en attente.<br>
  Si c'est un contenu entre " ", cela doit être la valeur de sortie de <code>threading()</code>, le thread en question sera donc libérer et continuera sont exécution là où il c'est arrêté.</li>
  <li>Exemple :<pre>
Code frc : [[[{var_local|d|="text(threading([[[{repeat||20||{print("DDD")}}]]]))"}{var_local|e|="text(threading([[[{repeat||20||{print("EEE")}}]]]))"}{print("text(var_local|d|) et text(var_local|e|)")}{sleep(1)}{lock_threading("text(var_local|e|)")}{print("STOP E")}{sleep(200)}{print("START E")}{unlock_threading()}{sleep(100)}{print("CLOSE ALL")}{close_threading()}]]]
.
Affiche : 
00000000000001D0 et 00000000000001B0
DDD
EEE
DDD
[...]
EEE
DDD
EEE
DDD
STOP E
DDD
DDD
[...]
DDD
DDD
START E
EEE
EEE
EEE
EEE
CLOSE ALL
.
! La sortie diffère en fonction du contexte d'exécution car les threads ne sont pas exécuté de manière identique par le processeur
  </pre></li>
  <li>spécification technique : le retour de <code>threading(script)</code> est un HANDLE non fermé d'une instance d'un thread Windows standard, se qui permet si l'on développe une dll d'augmenté la priorité du thread par exemple (ce n'est pas faisable sans module dédié ou à l'aide de <strong>frc_service.dll</strong>). Le HANDLE est fermé automatiquement à la fin (ne pas fermé par dll !).</li>
  <li>Exemple avec <strong>service.frc</strong> :<pre>
Code frc : [[[{include(frc_utilitaire/service.frc)(s)}{var_local|handle|="text(threading([[[{repeat||20||{print("DDD")}}]]]))"}{threading([[[{sleep(2)}{repeat||20||{print("n")}}]]])}{s._dll_service("kernel32.dll";"SetThreadPriority";"void";"addr";"text(var_local|handle|)";int;2)}]]]
.
Affiche : 
DDD
DDD
[...]
DDD
DDD
n
n
[...]
n
Car la priorité du thread qui affiche "DDD" est plus grande (! les résultats peuvent tout de même se mélanger, et il faut que le HANDLE soit encore valide quand on définit la priorité, donc que le thread soit encore ouvert) 
  </pre></li>
</ul>

<h2>modification des appels fonctions plus souple :</h2>

<ul>
  <li>Côté fichier : <code>?func.</code> et sa structure reste la même, mais du côté de l'appelant les arguments ne sont plus obligatoire (ils sont null 0 si non fournit).</li>
  <li>Exemple :<pre> 
  IN FILE : 
?func.my_func(var_local|a|;var_local|b|;table_local|c|=[[]])[[[
{print("text(var_local|a|) text(var_local|b|)")}
{table_local|c|.sea()}
]]]
.
  IN COMMAND : 
[[[{my_func()}]]] -> affiche 0.00 0.00 puis [[]] même si les arguments ne sont pas fournit. sinon le reste est équivalent, 

pour changer une valeur avec = on utilise toujours le nom : 
[[[{my_func(;;table_local|c|=[["hello"]])}]]] -> affiche 0.00 0.00 puis [["hello"]]
  </pre></li>
  <li>Sinon, côté déclaration, l'ajout d'un <code>;</code> non suivit d'un argument redonne l'obligation de fournir tout les arguments.</li>
  <li>Exemple :<pre>
  IN FILE :
?func.my_other_func(var_local|t|;var_local|a|;) [[[
{print(var_local|t|" and "var_local|a|)}
]]]
.
  IN COMMAND :
[[[{my_other_func(2)}]]] ->  Erreur : nombre d'arguments fournis (1) != fonction (2)

[[[{my_other_func(2;8)}]]] -> 2.00 and 8.00

  </pre></li>
  <li>Les fonctions acceptent désormais dans <code>return()</code> les tableaux uniquement globaux et sans calcul, il faut faire les calculs de tableau avant l'instruction <code>return(table|name|)</code> de celui-ci. <strong>(mise à jour encore possible pour prendre en charge les calculs dans return().)</strong></li>
</ul>

<h2>Les messages d'exception système :</h2>

<ul>
  <li>Lors d'un crash de l'application, le bloc suivant apparait par défaut (pour désactiver, option <code>--noexception</code>) : <pre>
<br>
ErrCode: &lt;code>
ErrValue: &lt;textcode>
File: &lt;path>
Env: &lt;env> (pid : &lt;pid>; tid : &lt;tid>)
Instruction &lt;number> (pos : &lt;pos>; stack : &lt;stack>)
>> &lt;instructionname>
  </pre></li>

  <li><code>&lt;code></code> correspond au code erreur de windows.</li>
  <li><code>&lt;textcode></code> correspond au code erreur de windows sous forme de texte (si disponible).</li>
  <li><code>&lt;path></code> correspond au fichier qui cause l'erreur de windows si ce n'est pas l'exécutable (si disponible).</li>
  <li><code>&lt;env></code> correspond à l'environnement de l'application lors de l'exception (<code>global</code> pour script principal), il contient le nom des fonctions et du fichier (normalisé : le premier entre <code>""</code>) en train de lire lors de l'exception (un numéro int entre <code>{}</code> peut également être présent en fonction de l'état de la machine)*.</li>
  <li><code>&lt;pid></code> l'indentifiant du process donc de cette application.</li>
  <li><code>&lt;tid></code> l'indentifiant du thread qui a eut l'exception (utile si <code>threading()</code> par exemple).</li>
  <li><code>&lt;number></code> nombre d'instruction depuis le debut (correspond à <code>block_executed()</code>).</li>
  <li><code>&lt;pos></code> position int de l'instruction (relatif à la machine).</li>
  <li><code>&lt;stack></code> position int du sous script qui contient l'instruction dans la pile (relatif à la machine).</li>
  <li><code>&lt;instructionname></code>contenu de l'instruction qui a produit l'erreur.</li>
  <br>
  <li>* = attention, la structure de env peut changer entre les versions, elle n'est pas stable.</li>
  <li>Certaines erreurs peuvent ne pas être affiché sous certaines conditions, et il peut y avoir une erreur causé par la première, ce qui affichera ce message (les messages d'erreurs seront donc tronqué) : <code>Another exception occurred during the first exception</code></li>
  <br>
  <li>Ex (avec une dll qui fait une erreur division par 0 sur la fonction error) :<pre>
Code frc : [[[{use_script(func_frc_0.4)[thread_error]}]]]
.
 #thread_error[[[{print(block_executed())}{threading([[[{print("err "block_executed())}{dll|error_dll|[[void;void]error()]}]]])}{sleep(1000)}{print("ok")}]]]
.
<br>
2.00
err 1.00
<br>
ErrCode: 0xC0000094
ErrValue: EXCEPTION_INT_DIVIDE_BY_ZERO
File: C:\Users\...\error_dll.dll
Env: [thread_error]+"func_frc_0.4.frc" (pid : 10836; tid : 4984)
Instruction 2 (pos : 1; stack : 0)
>> dll|error_dll|[[void;void]error()]

  </pre></li> 
  <li>Ex de double erreur :<pre>
Code frc : [[[{???}]]] -> le code n'est pas renseigné car ce cas est peut probable et a tenté d'être corrigé
.
<br>
ErrCode: 0x000006BA
File: C:\windows\System32\KERNELBASE.dll
Env: {0}"func_frc_0.4.frc"?test?env_v (pid : 8000; tid : 22352)
Instruction 14 (pos : 4; stack : 2)
<br>
Another exception occurred during the first exception
ErrCode: 0xC0000005
ErrValue: EXCEPTION_ACCESS_VIOLATION
File: C:\windows\System32\msvcrt.dll

  </pre></li>
</ul>