<h1>Module frc_service.frc du dossier frc_utilitaire</h1>

<h2>INFO : Cette Lib est à supprimé si vous utilisez fr-simplecode sur internet car elle peut effectué la plupart des opérations possibles sur la machine en fonction des droits sur lequel vous avez accès (supprimé le fichier frc_service.dll suffit), mais elle est utilisé par la majorité des modules proposés.</h2>

<h2>Liste des fonctions de la librairy<br>(qui sont proposés dans frc_service.frc, pour les autres fonctions de la dll, voir après) :</h2>
<ul>
  <li><code>_view(int)</code> avec int argument optionel, cette fonction affiche les tampons d'adresse des registres. (n'est pas nécessaire pour un utilisateur normal)</li>
  <li><code>_dll_service(...)</code> et <code>_dll_service_mem(...)</code><br> arguments : <code>var_local|dll|;var_local|fonction|;var_local|return|;var_local|type1|;var_local|arg1|;var_local|type2|;var_local|arg2|;var_local|type3|;var_local|arg3|;var_local|type4|;var_local|arg4|;var_local|type5|;var_local|arg5|;var_local|type6|;var_local|arg6|;var_local|type7|;var_local|arg7|;var_local|type8|;var_local|arg8|;var_local|type9|;var_local|arg9|;var_local|type10|;var_local|arg10|</code><br>Donc jusqu'à 10 arguments maximum.</li>
  <ul>
  <ul>
    <li><code>_dll_service(...)</code> libère la dll après l'instruction.</li>
    <li><code>_dll_service_mem(...)</code>ne libère pas la dll après l'instruction, elle doit être libérée avec <code>_free_dll_mem()</code>.</li>
  </ul>
  <li><code>var_local|dll|</code> = nom de la dll à appeler.</li>
  <li><code>var_local|fonction|</code> = nom de la fonction dans la dll à appeler.</li>
  <li><code>var_local|return|</code> = type de retour de la fonction<br>(<code>pointor</code>/ <code>char</code>, <code>addr</code>, <code>hex</code>, <code>double</code>. Autre valeurs sur tampon standard = pas de traitement comme <code>int</code> ou <code>void</code>)<br>On peut joindre <code>pointor</code> à un autre, <code>pointor</code> signifie qu'il n'y a pas de fonction mais seulement un contenu d'une variable, <code>char</code> ou autre. On écrit alors <code>pointorchar</code> par exemple.
  <br><code>hex</code> doit être suivit d'un nombre entier, qui permet de récupérer un nombre d'octet.<br>Ex : <code>hex100</code> copie les 100 octets et les renvoient en texte en sortie de fonction (Si pas de nombre, par défaut 0 donc pas de réponse).</li>
  <li><code>var_local|typeX|</code> = type de l'argument suivant<br>
  (<code>void</code>, <code>char</code>, <code>addr</code>, <code>hex</code>, <code>double</code>, <code>int</code>, <code>bool</code> actuellement disponible).</li>
  <li><code>var_local|argX|</code> = contenu de l'argument (pour <code>bool</code>, si un nombre non null, vrai, sinon faux. Peut aussi être <code>true</code> ou <code>false</code>).</li>
  </ul>
  <li><code>_free_dll_mem(arg)</code>, <code>arg</code> peut être soit le nom de la dll à libérer, soit un nombre qui correspond au nombre de dll déjà mise dedans (maximum 50).<br>La valeur 0 signifie libérer tout. Retourne 1 si ok, sinon 0.</li>
</ul>

<h2>Autres fonctions prise en charge par frc_service.dll pas encore disponible dans frc_service.frc<br>
utilisez <code>dll|frc_service.dll|[[;]()]</code></h2>

<ul>
  <li><code>null()</code> ne fait rien, mais déplace l'argument source vers le retour.</li>
  <li><code>verify_dll_mem()</code> -> int, renvoie un nombre entre 0 et 50 qui définit le nombre de <code>dll_service_mem()</code> qui seront mem. Si 0 avant l'appel, la dll ne sera pas sauvegardé.</li>
  <li><code>dll_return(char)</code> renvoie le contenu de la réponse de la fonction en fonction du type spécifié en argument char (les même que <code>var_local|return|</code>).</li>
</ul>

<h2>Les structures ne sont pas encore prise en charge, à venir dans les versions supérieurs.</h2>

<h2>Exemple :</h2>

<ul>
  <li>MessageBoxA:<pre>

#MessageBoxA[[[
{var_local|title|="title"}
{var_local|object|="object"}
{var_local|option|=1}
{include(frc_utilitaire/service)(s)} $//importation de la lib//$
{var_local|r|=s._dll_service("user32.dll";"MessageBoxA";"int";"int";0;"char";"text(var_local|object|)";"char";"text(var_local|title|)";"int";var_local|option|)}
{print("result : "var_local|r|)}
$//pour l'exemple//$
{if||var_local|r|||?=||2||{print("annuler")}}
{if||var_local|r|||?=||1||{print("ok")}}
]]]
  </pre></li>

  <li>snprintf :<pre>

#snprintf[[[
{var_local|i|=12}
{var_local|c|="MA CHAINE AVEC UN NOMBRE : %d !"}
{var_local|lenc|=text_len("text(var_local|c|)")+20} $//longueur de la chaine c et du nombre i//$ 
{include(frc_utilitaire/service)(s)} $//importation de la lib//$
{var_local|r|="text(s._dll_service("msvcrt.dll";"malloc";"addr";"int";var_local|lenc|))"}
{if?||text_eval("text(var_local|r|)";?=;"0000000000000000")||
  {print("malloc a échouer !")}
  {exit}
}
{print("text(var_local|r|)")} $//-> 00000000007AEB60 par exemple//$
{var_local|o|=s._dll_service("msvcrt.dll";"_snprintf";"int";"addr";"text(var_local|r|)";"int";var_local|lenc|;"char";"text(var_local|c|)";"int";var_local|i|)}
{print(var_local|o|)} $//-> longueur de la chaine//$
{var_local|resu|="text(s._dll_service("frc_service.dll";"null";"char";"addr";"text(var_local|r|)"))"}
$//reponse de snprintf dans resu//$
{s._dll_service("msvcrt.dll";"free";"void";"addr";"text(var_local|r|)")} $//libérer le tampon reponse//$
{print("text(var_local|resu|)")} $//-> affiche avec les valeurs c et i par défaut : 'MA CHAINE AVEC UN NOMBRE : 12 !'//$
]]]
  </pre></li>
</ul> 