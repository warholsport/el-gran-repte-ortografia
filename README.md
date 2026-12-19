# El gran repte de l’ortografia

**IA generativa aplicada a l’educació · Llengua catalana · Cicle mitjà i superior de primària**

[**Juga en línia**](https://warholsport.github.io/el-gran-repte-ortografia/) · [Fitxer HTML original (Google Drive)](https://drive.google.com/file/d/1yeFInQZhH9o59Wfe726jC3U2vrQdbbr5/view?usp=sharing) · [Codi de l’aplicació](index.html)

## Context i finalitat educativa

En la meva tasca de mentor digital, acompanyo els centres educatius en la incorporació de recursos digitals a l’aula. He volgut explorar com **Gemini** pot ajudar a crear un joc interactiu per practicar l’ortografia catalana amb alumnat de cicle mitjà i superior de primària, a partir d’un document amb vocabulari associat al treball ortogràfic de **Daniel Gabarró**.

La proposta s’inspira en la dinàmica del concurs «50×15: ¿Quieres ser millonario?», amb un disseny propi, preguntes de quatre opcions i nivells successius. L’objectiu és afavorir el reconeixement i el record de la forma escrita correcta de les paraules mitjançant l’observació i la pràctica repetida. Es tracta d’un recurs complementari, no d’una reproducció completa del mètode de Gabarró ni d’un joc oficial del concurs televisiu.

## Com funciona?

- Deu nivells amb una pregunta i quatre opcions per nivell.
- Puntuació progressiva entre 100 i 50.000 punts, corresponent a l’últim nivell superat.
- En cas d’encert, reforç positiu i possibilitat d’avançar.
- En cas d’error, s’amaguen les alternatives i es mostra la paraula correcta amb el missatge «Observa com s’escriu», sense límit de temps per observar-la.
- Es pot reiniciar la partida amb la mateixa seqüència de paraules; les opcions es barregen per evitar memoritzar-ne la posició.
- El banc inicial de vocabulari conté: avui, a vegades, bonic, allí, allà, ahir, demà, això, després i feliç.

Els nivells representen la progressió de la partida; no impliquen una escala de dificultat ortogràfica validada. La puntuació és un element lúdic i no una qualificació de la competència ortogràfica.

## La indicació utilitzada amb Gemini

A continuació es recull la indicació de creació, amb petits ajustos editorials per facilitar-ne la lectura i la reutilització. La indicació descriu els requisits demanats; no constitueix per si sola una garantia que tots s’hagin complert.

<details>
<summary>Consulta la indicació completa (prompt)</summary>

### Rol

Actua com un docent expert en didàctica de l’ortografia catalana de primària i en desenvolupament d’aplicacions web educatives.

### Context

Soc mentor digital i acompanyo els centres educatius en la incorporació de recursos digitals a l’aula. Necessito crear un joc interactiu per practicar l’ortografia catalana amb alumnat de cicle mitjà i superior de primària.

Adjunto un document amb vocabulari associat al treball ortogràfic de Daniel Gabarró. Utilitza aquest document com a font de les paraules. L’objectiu és afavorir el reconeixement i el record de la forma escrita correcta mitjançant l’observació i la pràctica repetida. El joc serà un recurs complementari, sense presentar-lo com una reproducció completa del mètode.

### Tasca

Crea una aplicació web titulada «El gran repte de l’ortografia», inspirada en la dinàmica del concurs televisiu «50×15: ¿Quieres ser millonario?»: quatre opcions de resposta, una única resposta correcta i una escala de nivells amb puntuació progressiva. Utilitza un disseny propi.

### Contingut de les preguntes

Per a la primera versió, prepara deu preguntes amb aquestes paraules del document: avui, a vegades, bonic, allí, allà, ahir, demà, això, després i feliç.

Cada pregunta ha d’incloure:

- Una pista breu o una frase incompleta que permeti identificar la paraula sense revelar-ne l’escriptura.
- Quatre opcions: la forma correcta i tres formes amb errors ortogràfics plausibles.
- Una única resposta vàlida, sense opcions duplicades ni altres formes admeses que també encaixin en el context.

Exemple:

- Pista: «El dia anterior a avui era…»
- Opcions: ahir / hair / ahyr / air.
- Resposta correcta: ahir.

Utilitza frases senzilles i adequades a l’edat. Revisa especialment els accents, les dièresis, els espais i la ela geminada. Si detectes algun dubte en el document, assenyala’l en lloc d’inventar una resposta.

### Regles del joc

1. Mostra una portada amb el títol, unes instruccions breus i el botó «Comença».
2. Organitza la partida en deu nivells, amb una pregunta per nivell i quatre botons de resposta identificats amb A, B, C i D.
3. Mostra el nivell actual i aquesta escala de punts: 100, 200, 400, 800, 1.600, 3.200, 6.400, 12.800, 25.600 i 50.000.
4. La puntuació correspon al valor de l’últim nivell superat; no se sumen els valors dels nivells anteriors.
5. Quan s’encerti, destaca la paraula correcta, mostra un missatge de reforç i permet avançar amb el botó «Continua».
6. Quan hi hagi un error, oculta les alternatives i mostra la paraula correcta amb el missatge «Observa com s’escriu». Deixa que l’alumne l’observi sense límit de temps.
7. El botó «Torna a començar» reinicia la partida des del primer nivell, amb 0 punts i la mateixa seqüència de paraules, per facilitar-ne la pràctica repetida.
8. Barreja la posició de les opcions en cada intent per evitar que es memoritzi només el lloc de la resposta.
9. Bloqueja les opcions després de respondre per evitar múltiples clics.
10. En superar els deu nivells, mostra una felicitació i el botó «Torna a jugar».

### Disseny, llenguatge i accessibilitat

Crea un ambient visual de concurs amb fons blau o violeta, detalls grocs, una escala de punts i quatre botons grans.

Utilitza tipografia llegible, bon contrast i paraules preferentment en minúscula. Adapta el joc a ordinadors i tauletes i permet jugar amb ratolí, pantalla tàctil i teclat.

Escriu tots els textos en català, amb frases curtes i un to proper i motivador. Tracta l’error com una oportunitat d’aprenentatge. No incorporis límit de temps ni utilitzis només colors per comunicar encerts i errors.

### Privacitat i format

El joc no ha de demanar dades personals, comptes ni registres, ni enviar resultats a servidors.

Proporciona una aplicació funcional en un únic fitxer HTML amb CSS i JavaScript integrats, sense dependències externes. Separa el banc de preguntes de la lògica del joc perquè el pugui editar fàcilment.

### Procés de treball i revisió

Treballa en dues fases:

1. Primer, resumeix què has entès i presenta una taula amb les deu pistes, les opcions i les respostes correctes. Espera que jo validi el contingut abans de programar.
2. Després de la validació, crea l’aplicació a Canvas i proporciona el codi complet. Revisa la puntuació, els canvis de nivell, el reinici, la barreja de les opcions i el final de partida. Indica quines comprovacions has pogut executar i quines he de fer jo.

Acaba amb instruccions breus per obrir el joc i editar les preguntes.

</details>

## El resultat i la valoració

Gemini ha generat el joc en un fitxer HTML. Valoro positivament l’experiència perquè m’ha permès transformar una idea educativa concreta en un recurs interactiu que puc continuar revisant i adaptant. Concretar el context, les regles, el disseny i el format de sortida ha ajudat a orientar el resultat.

L’aportació docent és essencial: identificar la necessitat educativa, definir els objectius i els requisits, revisar les propostes generades i decidir com s’integra el recurs a l’aula. En el procés de creació no he introduït dades personals de l’alumnat.

Per facilitar-ne l’accés, he pujat el fitxer HTML a un repositori de GitHub i l’he publicat amb GitHub Pages.

## Revisió abans de l’ús a l’aula

La lectura del codi permet identificar el banc de deu preguntes, la barreja d’opcions, el càlcul de punts, el bloqueig de respostes, el reinici i la lògica de final de partida. No substitueix, però, les proves d’execució ni la validació pedagògica amb l’alumnat.

Convé revisar:

- L’adequació de les pistes, especialment quan hi ha paraules de significat proper com *allí* i *allà*.
- Que les opcions incorrectes siguin inequívocament inadequades per al context i no introdueixin confusions.
- La puntuació, els canvis de nivell i el reinici després d’un error.
- L’ús amb teclat, ratolí i pantalla tàctil, el contrast i l’accessibilitat.
- La conveniència de mostrar i recordar la paraula correcta també en els encerts, i d’acompanyar el joc amb altres activitats d’escriptura i transferència a textos.

L’aplicació no incorpora formularis de registre ni lògica d’enviament de resultats en el codi revisat. En accedir a la versió publicada, s’apliquen les condicions del servei d’allotjament corresponent.

## Com obrir i adaptar el joc

**En línia:** [https://warholsport.github.io/el-gran-repte-ortografia/](https://warholsport.github.io/el-gran-repte-ortografia/).

**Des de l’ordinador:** descarregueu el fitxer [index.html](https://raw.githubusercontent.com/warholsport/el-gran-repte-ortografia/main/index.html) o el [fitxer original de Gemini](https://drive.google.com/file/d/1yeFInQZhH9o59Wfe726jC3U2vrQdbbr5/view?usp=sharing) (segons els permisos d’accés) i obriu-lo amb un navegador web, com Chrome, Firefox o Edge.

**Per editar les preguntes:** obriu el fitxer en un editor de text i localitzeu la constant `QUESTIONS_DATA`. Cada entrada inclou el nivell, la puntuació, la pista, la resposta correcta i les quatre opcions. Mantingueu una única resposta vàlida i reviseu el funcionament després de qualsevol canvi.

## Autoria i tecnologies

**David Paredes** — concepció didàctica, disseny de la indicació, definició dels requisits i publicació del recurs, amb el suport de Gemini en la generació del codi.

Gemini · HTML · CSS · JavaScript · GitHub Pages.

[Perfil professional de David Paredes](https://github.com/warholsport)
