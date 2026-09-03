<h1>fr-simplecode.conf ou les instructions dans le code  : <code>###&lt;arg>####</code> sont détaillés ici :</h1> 

<h2>Les tags décrits ici s'applique à fr-simplecode0.5 (voir spécification), fr-simplecode0.4 et fr-simplecode0.3.</h2>
<h3>(les versions précédentes ne sont pas renseignés, seul les tags de print sont potentiellement valide)</h3>

<h2>Liste :</h2>
<ul style="padding-left: 20px;">
  <li><code>###sortie:tout###</code> ou <code>###sortie:all###</code> ou <code>###output:all###</code><br>affiche les variables mise à jours.<br><strong>(cette option peut être modifiée sur les versions futurs)</strong></li>
  <li><code>###sortie:classique###</code> ou <code>###sortie:normale###</code> ou <code>###output:normal###</code><br>n'affiche pas les variables mise à jours.<br><strong>(cette option peut être modifiée sur les versions futurs)</strong></li>
  <li><code>###sortie_affiche:pasdevirgule###</code> ou <code>###output_print:notcomma###</code><br>n'affiche pas les virgules des nombres dans les <code>print()</code>.</li>
  <li><code>###sortie_affiche:virgule###</code> ou <code>###output_print:comma###</code><br>affiche les virgules des nombres dans les <code>print()</code>.</li>
  <li><code>###sortie_affiche:[/n]###</code> ou <code>###output_print:[/n]###</code><br>active le retour chariot automatique à la fin des <code>print()</code>.</li>
  <li><code>###sortie_affiche:pasde[/n]###</code> ou <code>###output_print:not[/n]###</code><br>désactive le retour chariot automatique à la fin des <code>print()</code>.</li>
  <li><code>###fonction_num:oui###</code> ou <code>###fonction_num:true###</code> ou <code>###function_num:true###</code><br>active les fonctions <code>num()</code> dans le code. (par défaut)</li>
  <li><code>###fonction_num:non###</code> ou <code>###fonction_num:false###</code> ou <code>###function_num:false###</code><br>désactive les fonctions <code>num()</code> dans le code.</li>
  <li><code>###fonction_text:oui###</code> ou <code>###fonction_text:true###</code> ou <code>###function_text:true###</code><br>active les fonctions <code>text()</code> dans le code. (par défaut)</li>
  <li><code>###fonction_text:non###</code> ou <code>###fonction_text:false###</code> ou <code>###function_text:false###</code><br>désactive les fonctions <code>text()</code> dans le code.</li>
  <li><code>###autorise/:oui###</code> ou <code>###autorise/:true###</code><br>active les / dans les strings comme objet ex: "//" devient "/" (agit aussi sur <code>num()</code> et <code>text()</code>).</li>
  <li><code>###autorise/:non###</code> ou <code>###autorise/:false###</code><br>désactive les / dans les strings comme objet ex: "//" ne devient pas "/" (n'agit pas sur <code>num()</code> et <code>text()</code>).</li>
  <li><code>###table_use_script_path:oui###</code> ou <code>###table_use_script_path:true###</code><br>active la création automatique d'une table à une valeur <code>table|frc_use_script_path|=[["&lt;path>"]]</code>, &lt;path> est le chemin du fichier sur la fonction <code>use_script()</code>.<br><strong>(cette option peut être modifiée sur les versions futurs)</strong></li>
  <li><code>###table_use_script_path:non###</code> ou <code>###table_use_script_path:false###</code><br>désactive la création automatique d'une table à une valeur <code>table|frc_use_script_path|=[["&lt;path>"]]</code>, &lt;path> est le chemin du fichier sur la fonction <code>use_script()</code>.<br><strong>(cette option peut être modifiée sur les versions futurs)</strong></li>
  <li><code>###debug_use_script:oui###</code> ou <code>###debug_use_script:true###</code><br>active le debug de la fonction <code>use_script()</code>.<br><strong>(cette option peut être modifiée sur les versions futurs)</strong></li>
  <li><code>###debug_use_script:non###</code> ou <code>###debug_use_script:false###</code><br>désactive le debug de la fonction <code>use_script()</code>.<br><strong>(cette option peut être modifiée sur les versions futurs)</strong></li>
  <li><code>###analyse_argument_dll:oui###</code> ou <code>###dll_arg_analysis:true###</code><br>active le traitement de l'argument &lt;funcarg> de la fonction de la dll comme les <code>print()</code> sur <code>dll|&lt;name>|[&lt;[optionalattribut]>&lt;funcname>(&lt;funcarg>)]</code>.</li>
  <li><code>###analyse_argument_dll:non###</code> ou <code>###dll_arg_analysis:false###</code><br>désactive le traitement de l'argument &lt;funcarg> de la fonction de la dll comme la fonction <code>execute()</code> qui prend du texte brut sans quotte <code>"</code> sur <code>dll|&lt;name>|[&lt;[optionalattribut]>&lt;funcname>(&lt;funcarg>)]</code>.<br>(<code>execute()</code> peut potentiellement évolué sur les versions supérieurs)</li>
  <li><code>###sortie_erreur:oui###</code> ou <code>###sortie_erreur:true###</code> ou <code>###output_error:true###</code><br>affiche les messages d'erreur sur le buffer <code>stderr</code>.</li>
  <li><code>###sortie_erreur:non###</code> ou <code>###sortie_erreur:false###</code> ou <code>###output_error:false###</code><br>affiche les messages d'erreur sur le buffer <code>stdout</code>.</li>
  <li><code>###stop_script_erreur:oui###</code> ou <code>###stop_script_erreur:true###</code> ou <code>###stop_script_error:true###</code><br>active l'arrêt du programme lorsqu'une exception à lieu.</li>
  <li><code>###stop_script_erreur:non###</code> ou <code>###stop_script_erreur:false###</code> ou <code>###stop_script_error:false###</code><br>désactive l'arrêt du programme lorsqu'une exception à lieu.<br><strong>(si l'exception ne force pas l'arrêt)</strong></li>
  <li><code>###mode_scientifique:oui###</code> ou <code>###mode_scientifique:true###</code> ou <code>###scientific_mode:true###</code><br>affiche les virgules si arrondi avec les fonctions de traitement des doubles (les puissances de 10 par exemple).</li>
  <li><code>###mode_scientifique:non###</code> ou <code>###mode_scientifique:false###</code> ou <code>###scientific_mode:false###</code><br>n'affiche pas les virgules si arrondi avec les fonctions de traitement des doubles (les puissances de 10 par exemple).</li>
  <li><code>###mode_virgule:oui###</code> ou <code>###mode_virgule:true###</code> ou <code>###comma_mode:true###</code><br>affiche les nombres en sortie avec une virgule avec le charactère <code>,</code>.</li>
  <li><code>###mode_virgule:non###</code> ou <code>###mode_virgule:false###</code> ou <code>###comma_mode:false###</code><br>affiche les nombres en sortie avec une virgule avec le charactère <code>.</code>.</li>
</ul>

<h2>Les lignes marqué d'un bloc "<strong>(cette option peut être modifiée sur les versions futurs)</strong>" signifie également qu'ils peuvent être complètement supprimés, les autres tags seront préservés.</h2>

<h2>Sur les versions 0.4 et inférieur, il n'existe aucun moyen de récupérer la valeur des tags définit dans le système, sauf pour <code>##state_table_use_script_path##</code> qui renvoie 1 ou 0 dans l'instruction si vrai ou faux. Cette instruction sera modifier sur les versions futur et deviendra indisponible (indisponible sur fr-simplecode0.5).</h2>

<h2>Un tag spécial est possible sur 0.4 et supérieur :</h2> 
<ul>
  <li>Cette option est globale, il ne faut pas l'utiliser dans un module</li>
  <li><code>###global_bool:none###</code> (par défaut)</li>
  <li><code>###global_bool:false###</code></li>
  <li><code>###global_bool:true###</code></li>
  <li><code>##state_global_bool##</code> renvoie <code>-1 = NONE</code> ou <code>0 = FALSE</code> ou <code>1 = TRUE</code> <strong>(cette instruction est indisponible sur fr-simplecode0.5 et supérieur)</strong>.</li>
</ul>
<br>
<h2>Spécification de fr-simplecode0.5 et supérieur :</h2>

> [!TIP] <h2>Les tag sont gérés par le fichier <code>frc_tag.h</code> disponible dans les codes sources pour plus d'information.</h2>

<h2>Il est possible de définir des tags ou de modifier l'état de l'ensemble des tags systèmes en utilisant la fonction <code>system(...)</code> avec les requêtes <code>get:tag</code> et <code>set:tag</code>.<br>Pour plus d'inforamtion, voir le wiki de fr-simplecode0.5.</h2>




