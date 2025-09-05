<h1>nouveauté de la version fr-simplecode0.4</h1>
<h2>normalisation des nombres en double</h2>
<ul>
<li>les nombres/valeur numérique de programme sont désormais disponible jusqu'à 15 de manière stable (16 si on considère le signe)</li>
<li>la virgule des nombre ressort désormais automatiquement en <code>.</code> et ne varie plus en <code>,</code>, même si la lecture n'est pas bloquer pour celle-ci ; ex: 1,23 donnera <code>1.23</code> sans erreur</li>
<li>la fixation des nombres sans virgule reste à deux chiffres après la virgule de manière automatique ; ex: 12 donnera <code>12.00</code> ou 12,1 donnera <code>12.10</code></li>
</ul>