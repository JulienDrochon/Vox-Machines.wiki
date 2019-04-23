# Rivescript en français
## Rivescript : build brain for chatbot
RiveScript is a simple scripting language for chatbots with a friendly, easy to learn syntax.
Create your own chatbot in Go, Java, JavaScript, Perl or Python.

RiveScript has a handful of simple rules that can be combined in powerful ways to build an impressive chatbot personality. Write triggers in a simplified regular expression format to match complex sets of word patterns in one go. 

https://www.rivescript.com/docs/tutorial

### FR
RiveScript (Artificial Intelligence Scripting Language) est un langage pour écrire des robots de discussion.

RiveScript est aussi adapté pour la langue française.
Voir : <a href="https://github.com/aifr/rivescriptfr">https://github.com/aifr</a>




Une documentation complète, ainsi que des cerveaux Rivescript en français existent sur ce repository : [https://github.com/aifr/aifr-docs](https://github.com/aifr/aifr-docs)

Ce projet cherche à réunir toutes les ressources francophones sur les outils AIML et RiveScript, au moyen de dépôts publics et libres, permettant à chacun d'accéder à ces ressources.

Nous pouvons trouver sur ce repository :

* une base minimale et de qualité pour réaliser des bots parlant français.
* des outils de type préprocesseurs permettant, si c'est possible, d'utiliser des bases de données de connaissances communes à AIML et RiveScript

Des ressources utiles sur la question :
* https://github.com/aifr/rivescriptfr
* http://crriam.over-blog.com/
* http://www.rivescript.com/aiml
* http://www.lisa-project.net/
* http://www.chatbots.org/
* http://www.multimedialab.be/cours/langages/aiml.htm
* http://aitools.org/Free_AIML_sets
* http://patrice.dargenton.free.fr/ia/alice/alicechatbot.html

## Tutoriels - commencer avec Rivescript

* https://medium.com/@awesammcoder/javascript-tutorial-simple-chatai-using-rivescript-js-4f0291e298f1
* https://www.youtube.com/watch?v=wf8w1BJb9Xc



##  « Cerveaux » existants en français
* RiveScript : http://crriam.over-blog.com/categorie-12533619.html et http://crriam.over-blog.com/article-telechargement-rivscript-fr-116393103.html (exemples sur http://tungstene.free.fr/rivescript/eg/)
* AIML http://aitools.org/Free_AIML_sets#French_AIML ou http://www.alicebot.org/downloads/sets.html (semblent assez anciens et perfectibles)

## Forums

* http://www.commentcamarche.net/forum/affich-5680507-editeur-aiml
* http://www.vincentabry.com/alice-chatterbot-et-aiml-de-richard-wallace-404

## Avantages de Rivescript

    RiveScript a une syntaxe épurée, en revanche AIML est très verbeux (basé sur XML). Par exemple, ce code AIML :

`<category>`

 `<pattern>BONJOUR</pattern>`

  `<template>salut</template>`

`</category>`

se traduira ainsi en RiveScript :

`+ bonjour`

`- salut toi`
