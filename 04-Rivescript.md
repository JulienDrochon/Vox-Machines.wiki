# Rivescript en français

Une documentation complète, ainsi que des cerveaux Rivescript en français existent sur ce repository : [https://github.com/aifr/aifr-docs](https://github.com/aifr/aifr-docs)

Ce projet cherche à réunir toutes les ressources francophones sur les outils AIML et RiveScript, au moyen de dépôts publics et libres, permettant à chacun d'accéder à ces ressources.

Nous pouvons trouver sur ce repository :

* une base minimale et de qualité pour réaliser des bots parlant français.
* des outils de type préprocesseurs permettant, si c'est possible, d'utiliser des bases de données de connaissances communes à AIML et RiveScript

Des ressources utiles sur la question :

*     http://crriam.over-blog.com/
*     http://www.rivescript.com/aiml
*     http://www.lisa-project.net/
*     http://www.chatbots.org/
*     http://www.multimedialab.be/cours/langages/aiml.htm
*     http://aitools.org/Free_AIML_sets
*     http://patrice.dargenton.free.fr/ia/alice/alicechatbot.html

##  « Cerveaux » existants en français

*         RiveScript : http://crriam.over-blog.com/categorie-12533619.html et http://crriam.over-blog.com/article-telechargement-rivscript-fr-116393103.html (exemples sur http://tungstene.free.fr/rivescript/eg/)
*         AIML http://aitools.org/Free_AIML_sets#French_AIML ou http://www.alicebot.org/downloads/sets.html (semblent assez anciens et perfectibles)

## Forums

        http://www.commentcamarche.net/forum/affich-5680507-editeur-aiml
        http://www.vincentabry.com/alice-chatterbot-et-aiml-de-richard-wallace-404

## Avantages de Rivescript

    RiveScript a une syntaxe épurée, en revanche AIML est très verbeux (basé sur XML). Par exemple, ce code AIML :

`<category>`
 `<pattern>BONJOUR</pattern>`
  `<template>salut</template>`
`</category>`

se traduira ainsi en RiveScript :

`+ bonjour`
`- salut toi`
