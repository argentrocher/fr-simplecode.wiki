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

<h1>Modification de fonction existantes :</h1>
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

<br>
<h1>info * :</h1>
<ul>
  <li>*1 : <strong>La valeur numérique pourra être réattribué pour d'autres actions.</strong></li>
  <li>*2 : <strong>D'autres valeurs numériques pourront être attribués pour d'autres actions.</strong></li>
</ul>