<h1>nouveauté de la version fr-simplecode0.4</h1>
<h2>normalisation des nombres en double</h2>
<ul>
<li>les nombres/valeur numérique de programme sont désormais disponible jusqu'à 15 de manière stable (16 si on considère le signe)</li>
<li>la virgule des nombre ressort désormais automatiquement en <code>.</code> et ne varie plus en <code>,</code>, même si la lecture n'est pas bloquer pour celle-ci ; ex: 1,23 donnera <code>1.23</code> sans erreur</li>
<li>pour activer l'affichage en virgule <code>,</code> partiel (hors appel par <code>num()</code>) comme la 0.3 : <code>###mode_virgule:oui###</code> ou <code>###comma_mode:true###</code>, pour remettre en <code>.</code> <code>###mode_virgule:non###</code> ou <code>###comma_mode:false###</code></li>
<li>la fixation des nombres sans virgule reste à deux chiffres après la virgule de manière automatique ; ex: 12 donnera <code>12.00</code> ou 12,1 donnera <code>12.10</code></li>
<li>si vous souhaité un affichage en puissance si la valeur est trop élevée par rapport au buffer standard, vous pouvez utilisé le mode scientifique :<ul><li>activer : <code>###mode_scientifique:oui###</code> ou <code>###scientific_mode:true###</code></li><li>désactiver : <code>###mode_scientifique:non###</code> ou <code>###scientific_mode:false###</code></li></ul></li>
</ul>
<h2>charactères spécifique en texte " "</h2>
<ul>
<li><code>[/n]</code>,<code>[/0]</code>,<code>[/l0]</code>,<code>[/l1]</code>,<code>[/l2]</code>,<code>[/l3]</code>,<code>[/l4]</code>,<code>[/l5]</code>,<code>[/l6]</code> sont désormais disponibles partout est sécurisé.</li>
<li>=<code>\n</code>,  <code>\0</code>,   <code> </code>,   <code>\"</code>,   <code>|</code>,   <code>[</code>,   <code>]</code>,   <code>(</code>,   <code>)</code> (correspondance).</li>
<li><code>prompt()</code> et <code>dll||[fonctionname(arg)]</code> : sortie et réponse (parsing inverse).</li>
<li><code>speak()</code> et <code>print()</code> : sortie.</li>
<li>toutes les fonction qui commence par text (ex: <code>text_eval("arg";op;"arg")</code> ou <code>text_letters("arg";index;index)</code> ...)</li>
</ul>
<h2>nouvelle fonction mathématique :</h2>
<ul>
<li><code>pow(v1;v2)</code> : permet de faire une puissance (ou une racine si <span>$v2<1$</span> et <span>$v2>0$</span>) de <code>v1</code> par <code>v2</code></li>
<li><code>hash("arg")</code> permet de hachage du texte <code>arg</code> en un nombre haché sur la partie entière de 11 chiffres maximum, et 3 à quatre décimaux donnant la longueur du texte <code>arg</code> (! le hachage d'un texte en nombre ne peut pas être reconstruit avec le nombre haché)</li>
</ul>
<h2>ajout de time :</h2>
<ul>
<li><code>time(reset)</code> vide le buffer de time(info) si il n'est pas à 0</li>
</ul>
<h2>les tables : modification</h2>
<ul>
<li>attention, les tables sont désormais évalué pour toutes les valeurs, pour écrire du texte, entre <code>" "</code> obligatoire, sinon le reste est évalué en nombre</li>
<li>fonctions concernées :</li>
<li><code>table|name|=[[6;[[2+2;4]]; ... ;"a"]]</code>, <code>table|name|.edit()()</code> et <code>table|name|.add()</code></li>
</ul>