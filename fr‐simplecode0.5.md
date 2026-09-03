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
  <li><code>stack</code> : donnée sur la position de la pile de script en cours d'exécution.</li>
  <li><code>env</code> : donnée sur le script en cours d'exécution</li>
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
Affiche : 1 ou 0 selon l'état de la variable, si ###sortie:classique### -> 0.00, si ###sortie:tout### -> 1</pre>Voir <code>frc_tag.h</code> pour plus de détail sur les valeurs systèmes de retour et le fonctionnement de tag.</li>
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
</ul>

<br>
<h1>info * :</h1>
<ul>
  <li>*1 : <strong>La valeur numérique pourra être réattribué pour d'autres actions.</strong></li>
  <li>*2 : <strong>D'autres valeurs numériques pourront être attribués pour d'autres actions.</strong></li>
</ul>