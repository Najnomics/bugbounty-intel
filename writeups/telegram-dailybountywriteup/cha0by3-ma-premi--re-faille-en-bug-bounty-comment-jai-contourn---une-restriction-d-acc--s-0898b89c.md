# Ma première faille en Bug Bounty

- **Source URL:** https://medium.com/@cha0by3/ma-premi%C3%A8re-faille-en-bug-bounty-comment-jai-contourn%C3%A9-une-restriction-d-acc%C3%A8s-sur-apache-c8efe0e9eebd
- **Fetched from:** https://medium.com/feed/@cha0by3
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15043 (id 15043)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
La première faille reste toujours un souvenir précieux , Aujourd’hui je vais vous présenter ma première découverte.

C’était un programme privée sur YesWeHack et a part découvrir des fichier sensible et quelque paylaod xss j’en savais pas plus sur comment attaquer une cible, mais j’ai acquis une habitude qui etait de toujours faire du fuzzing en premier puis tenter l’ adresse ip privée du serveur sur *sécuritytrails*. Et je faisais des test de paylaod xss sur les barre de recherche.

Voila ma manière de chasser au debut, Et juste avec ces connaissance j’ai reussi a contourner une restriction d’accès sur un server apache comme quoi tout est possible dans le bug bounty si en a l’envie.

Passons a l’exploitation sur *sécuritytrails* j’ai trouver une adress ip qui pointer vers le serveur appache mes qui était rattaché a ma cible. Ah se moment la je test l’adresse ip mes dans la requête je laisse le host de la cible, et la sa m’affiche le site en pur html sans css sans js.

curl https://0.0.0.0/fr/bonnes-affaires/ -H Host:exemple.exemple.fr

j’enlève */fr/bonnes-affaires/* pour voir se qu’il se passe toujours en gardent en host la cible.

curl https://0.0.0.0/ -H Host:exemple.exemple.fr

Puis sa m’affiche la page web par defaut de Apache, A ce moment la je me suis dit que je suis arrivé sur une adresse ip oublié qui est encore en production. Donc j’ai directement commencer a faire du fuzzing sur cette adresse ip en gardant en Host la cible, Le seul résultat concret etait un 403 sur:

https://0.0.0.0/server-status

Je n’en savais pas plus que sa sur les erreur 403 mais je savais qu’il existait plusieurs bypass pour avoir un résultat positive, J’ai donc fait mes rechercher et j’ai tester plusieurs bypass et un mas donner une réponse avec sucées

curl https://0.0.0.0/server-status -H Host:exemple.exemple.fr -i -K -H "True-Client-IP:127.0.0.1

Cela me donne 2OO OK, a ce stade le /server-status ne me donner des url du site dont j’avais pas accès et le traffic et des adresse ip , J’ai compris que j’avais réussi mon bypass j’ai donc naturellement encore fait du fuzzing avec se bypass mais rien a était trouvé, Avec du recule je me rend compte que j’aurais pu largement chainer avec plusieurs autres failles mais je n’avais pas encore ces compétence la. Pour moi a se moment j’avais trouver une faille énorme ses pourquoi je me suis donc précipiter a écrire le rapport

et puis 2 semaine après j’ai eu ma premiere réponse qui confirme mon bypass et 3 jour après j’ai reçu ma première prime a 3 chiffres.

Sa reste un souvenir incroyable car ses la première fois qu’on te paye pour se que t’aime faire et la satisfaction et sans limite, même si ses pas une faille qui vaut le millions ses une faille que j’ai trouver sur le terrain avec une experience minime, Je vous souhaite a tous et a toute de découvrir cette satisfaction, et d’exceller un maximum dans dans votre domaine et de kiffer le parcours car ses pas la fin qui compte ses le chemin la clé.
