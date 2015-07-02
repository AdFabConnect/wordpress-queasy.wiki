# Groupes
## Récupérer les groupes

`$groups = queasy_group_get_first_level(); // récupération des groupes`
`foreach ($groups as $group) {`
    `// un groupe est un objet WP_Post`
    `// récupération des sous groupes`
    `$subGroup = queasy_group_get_from_parent($group->ID);`
    `// on pourrait aussi retrouver les sous sous groupes récursivement`
`}`
 
## Filtrer par groupe parent avec un objet WP_Query
`$args = array(...);`
`$query = new WP_Query($args);`
`$parentGroup = 12345; // ici l'ID du groupe parent pour retrouver les enfants. Ou vide pour trouver les groupe de premier niveau`
`$query = queasy_group_filter_query_by_parent($query, $parentGroup);`
`// les metas sont ajoutés à la query, les posts seront filtrés en conséquence.`
 
## Pourcentage d'avancement global / d'un groupe
`// on récupère le pourcentage global d'avancement de l'utilisateur courant `
`$percentage = queasy_group_get_group_percentage();`
 
`// il est aussi possible de spécifier un ID de groupe pour avoir son état d'avancement`
`$percentage = queasy_group_get_group_percentage($groupId);`
 
`// on peut tout a fait récupérer l'état d'avancement d'un autre utilsiateur :`
`$percentage = queasy_group_get_group_percentage($groupId, $userId);`
 
`// par défaut, c'est récursif, donc ça calcule dans tous les sous groupes, si on ne le veut pas, il faut le préciser :`
`// à noter qu'il est possible de le désactiver que lorsque l'on indique un ID de groupe spécifique.`
`$percentage = queasy_group_get_group_percentage($groupId, null, false);`
 
`// cet algorithme fait une moyenne des questions répondue, puis seulement après, une moyenne des groupes.`
`// ce qui implique que quelque soit le nombre de questions d'un ou l'autre groupe, 2 groupes avancées à 25% et 75% donneront par exemple 50%.`
# Questions
## Récupérer les questions d'un groupe
`$questions = queasy_question_get_from_group($groupId);`
`foreach ($questions as $question) {`
    `// une question est un objet WP_Post`
    `...`
`}`
## Ajouter un filtre sur le groupe sur un objet WP_Query
`$args = array(...);`
`$query = new WP_Query($args);`
`$groupe = 12345; // ici l'ID du groupe pour retrouver les questions.`
`$query = queasy_question_filter_query_by_group($query, $groupe);`
`// les metas sont ajoutés à la query, les posts seront filtrés en conséquence.`
## Les réponses aux questions
`// l'utilisateur a t il répondu à cette question ?`
`if (queasy_question_is_answered($questionId)) {`
	`$answer = queasy_question_get_answer($questionId);`
    `// $answer peut être soit un tableau, soit un string, comme une question peut attendre plusieurs réponses ou non.`
    `...`
`}`
 
`// pour répondre à une question de type texte`
`queasy_question_answer($questionId, $userId, 'answer text');`
 
`// pour répondre à une question avec un choix multiple`
`queasy_question_answer($questionId, $userId, array('value1', 'value2'));`
## Logique conditionnelle
`// la question répond t elle aux conditions pour s'afficher à l'utilisateur ?`
`if (queasy_question_can_show($questionId)) {`
    `...`
`}`
## Récupérer une question
`// récupère le WP_Post de cette question`
`$question = queasy_question_get($questionId);`
 
`// par défaut, on récupère aussi les metas, il est cependant possible de ne pas les récupérer et de diviser le temps d’exécution par 2`
`$question = queasy_question_get($questionId, false);`
 
`// Si l'on a l'objet WP_Post post sans les metas, on peut aussi les demander comme ceci.`
`$question = queasy_question_get($question , false);`
 
`// affichage du tableau des metas`
`var_dump($questions->metas);`
## Rendre le html d'une question en fonction de son type (checkbox, champ texte, ...)
`// rend le Template associé dans {{theme}}/partials/business_plan/question/`
`$html = queasy_question_render_template($questionId);`
 
`// on peut lui passer directement l'objet WP_Post, ce qui évite un second chargement de la question`
`$html = queasy_question_render_template($question);`
`echo $html;`
