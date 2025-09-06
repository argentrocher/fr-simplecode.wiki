<h1>nouveauté de la version fr-simplecode0.4</h1>
<h2>normalisation des nombres en double</h2>
<ul>
<li>les nombres/valeur numérique de programme sont désormais disponible jusqu'à 15 de manière stable (16 si on considère le signe)</li>
<li>la virgule des nombre ressort désormais automatiquement en <code>.</code> et ne varie plus en <code>,</code>, même si la lecture n'est pas bloquer pour celle-ci ; ex: 1,23 donnera <code>1.23</code> sans erreur</li>
<li>pour activer l'affichage en virgule <code>,</code> partiel (hors appel par <code>num()</code>) comme la 0.3 : <code>###mode_virgule:oui###</code> ou <code>###comma_mode:true###</code>, pour remettre en <code>.</code> <code>###mode_virgule:non###</code> ou <code>###comma_mode:false###</code></li>
<li>la fixation des nombres sans virgule reste à deux chiffres après la virgule de manière automatique ; ex: 12 donnera <code>12.00</code> ou 12,1 donnera <code>12.10</code></li>
<li>si vous souhaité un affichage en puissance si la valeur est trop élevée par rapport au buffer standard, vous pouvez utilisé le mode scientifique :<ul><li>activer : <code>###mode_scientifique:oui###</code> ou <code>###scientific_mode:true###</code></li><li>désactiver : <code>###mode_scientifique:non###</code> ou <code>###scientific_mode:false###</code></li></ul></li>
</ul>
<h2>nouvelle fonction mathématique :</h2>
<ul>
<li><code>pow(v1;v2)</code> : permet de faire une puissance (ou une racine si <span>$v2<1$</span> et <span>$v2>0$</span>) de <code>v1</code> par <code>v2</code></li>
<li><code>hash("arg")</code> permet de hachage du texte <code>arg</code> en un nombre haché sur la partie entière de 11 chiffres maximum, et 3 à quatre décimaux donnant la longueur du texte <code>arg</code> (! le hachage d'un texte en nombre ne peut pas être reconstruit avec le nombre haché)</li>
</ul>