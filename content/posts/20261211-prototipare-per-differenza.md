---
title: "Prototipare per differenza: il pattern che ti salva quando progetti con l'AI"
description: "Un nove disegnato male mi ha insegnato la tecnica più utile del software design nell'era AI: congelare un riferimento, istanziare varianti e rendere visibile la differenza."
date: 2026-12-11T09:00:00.000Z
tags: ["ai", "design", "prompting", "ingegneria-del-software"]
authors: ["Francesco Bianco"]
---

## Una sveglia, uno zero e un nove storto

Ho una vecchia cornice digitale Philips con la memoria interna ormai stanca. Invece di buttarla, la sto trasformando in una sveglia da tavolo. L'interfaccia della cornice è fatta in Flash, quindi con un agente AI abbiamo costruito un emulatore nel browser e una sveglia tutta nostra: sfondo nero, ore grandi a sinistra, cifre disegnate come tratti vettoriali sottili. Il progetto è pubblico su [GitHub](https://github.com/francescobianco/philips-spf4628).

La prima versione mi è piaciuta subito. Poi ho iniziato a chiedere ritocchi: *"fai la gamba del nove con la stessa curva dello zero"*, *"anche il tre"*, *"anche il due e il cinque"*.

Ogni richiesta, presa da sola, era ragionevole. Ogni risposta, presa da sola, sembrava migliore della precedente. Dopo quattro giri qualcosa non tornava: il tre era "ammaccato", il sei "deformato". E soprattutto **non riuscivo più a dire che cosa fosse cambiato**.

Il motivo l'ho capito solo dopo. Per rendere le curve "coerenti" l'agente aveva deciso che lo zero era disegnato male: le sue curve non erano archi di cerchio perfetti. Così l'ha *corretto*. Ha sostituito il mio zero con uno fatto di cerchi veri e ha ricostruito tutte le altre cifre su quel nuovo zero.

Peccato che lo zero fosse proprio **il riferimento**. Era la cifra che avevo in testa quando dicevo "la stessa curva dello zero". Modificandolo, l'agente aveva spostato il metro con cui io misuravo tutto il resto.

## La svolta: congelare, istanziare, confrontare

La soluzione non è stata un prompt più preciso, ma un cambio di metodo:

1. **Ho congelato la prima versione** e le ho dato un nome: *classic*. Non si tocca più.
2. **Ho istanziato una variante** accanto alla prima, chiamata *smooth*, invece di continuare a modificare la stessa sveglia.
3. **Ho dichiarato l'invariante**: lo zero della classic è il riferimento, e ogni curva della smooth deve essere un pezzo di quello zero.
4. **Ho reso visibile la differenza**: sopra ogni cifra da verificare l'agente disegna lo zero classic in rosso. Dove la curva coincide il rosso sparisce sotto il bianco. Dove non coincide, lo vedi a colpo d'occhio.

![Classic, smooth sbagliata e smooth rifatta, con lo zero classic in rosso sovrapposto](/images/posts/prototipare-per-differenza.png)

A sinistra la classic. Al centro la prima smooth: lo zero rosso non combacia più nemmeno con il suo zero, perché è stato "corretto". A destra la smooth rifatta: lo zero è identico, e il nove e il tre seguono esattamente il suo contorno.

Con questo confronto il problema si è sistemato in un solo giro. Si è anche scoperto un errore che nessuno dei due aveva notato: le code delle cifre, che dovevano finire "a metà curva", finivano in realtà qualche unità più in là.

## Il pattern: prototipare per differenza

Lo chiamo **prototipare per differenza**. L'idea è semplice:

> Non si migliora un prototipo sovrascrivendolo. Lo si migliora creando una variante e misurandola contro un riferimento che non cambia.

Gli ingredienti sono quattro.

- **Un riferimento congelato.** Una versione con un nome, che non viene più modificata. Non "la versione di ieri" nella cronologia di git: un'istanza viva, eseguibile, che puoi aprire accanto alla nuova.
- **Varianti istanziate, non sovrascritte.** Nel mio caso è bastato un parametro, `--style=classic|smooth`, nello script che genera la sveglia. Costa quasi nulla e tiene in vita entrambe le versioni.
- **Un invariante esplicito.** Una frase che dice che cosa *non* deve cambiare: "lo zero classic è il riferimento". Senza questa frase "migliora le curve" è un'istruzione aperta, e chi la esegue decide da solo che cosa sacrificare.
- **Uno strumento che mostra la differenza.** Una sovrapposizione, un diff, un test snapshot, un grafico. Qualcosa che trasforma "mi sembra diverso" in "qui è diverso, di tanto".

Nessuno di questi ingredienti è nuovo. Gli A/B test, il *golden master* dei test di regressione, i test visivi a snapshot, i feature flag sono tutti parenti stretti. La novità è il contesto in cui diventano indispensabili.

## Perché nell'era AI è uno skill fondamentale

Quando il codice lo scrivevamo noi, ogni modifica costava fatica. Proprio per questo era lenta e deliberata: sapevamo che cosa stavamo cambiando, perché l'avevamo cambiato a mano.

Con un agente AI la situazione si ribalta.

- **Generare costa quasi zero.** Una nuova versione arriva in secondi. Quindi tenere due varianti in vita non costa niente, e buttarne via una sbagliata nemmeno.
- **L'AI ottimizza in locale.** Ogni richiesta viene soddisfatta nel modo più coerente con *quella* richiesta, anche toccando cose che non hai nominato. Il mio "usa la curva dello zero" è diventato "rendo lo zero più coerente", che è l'esatto opposto di ciò che volevo.
- **Le derive sono silenziose.** Dopo cinque iterazioni non c'è un errore, c'è solo una sensazione: "prima mi piaceva di più". Senza un riferimento vivo non puoi nemmeno dire che cosa è peggiorato.

Il lavoro del designer si sposta: si passa da *fare* le modifiche a *scegliere che cosa resta fermo* e *come confrontare*. Si decidono gli invarianti, si costruiscono le varianti, si costruiscono gli strumenti per vederle l'una contro l'altra.

## Come si traduce nei prompt

In pratica sono quattro frasi che ormai uso di continuo.

- **"Salva questa come X e non modificarla più."** Dai un nome alla versione buona prima di andare avanti.
- **"Crea una variante Y accanto a X."** Non "modifica", ma "crea accanto".
- **"Il riferimento è X: Y deve riusare esattamente questo elemento di X."** Dichiara l'invariante con parole che non lasciano margine.
- **"Disegna/stampa X sopra Y così vedo dove differiscono."** Chiedi lo strumento di confronto prima di chiedere la correzione.

L'ultima è la più sottovalutata. Chiedere all'agente di *mostrarti la differenza* invece di *risolverla* ti rimette nel ruolo di chi decide. E molto spesso, appena la differenza è visibile, la correzione diventa ovvia per entrambi.

## In sintesi

Lavorando con l'AI la tentazione è iterare sempre sullo stesso file: "ancora un po' più così", "adesso sistemami questo". È comodo, ma ogni giro sposta un po' il riferimento, finché non sai più rispetto a che cosa stai migliorando.

Prototipare per differenza vuol dire fermarsi un attimo prima di ogni iterazione importante:

- congeli ciò che funziona;
- istanzi la variante;
- dichiari che cosa non deve cambiare;
- guardi le due versioni una sopra l'altra.

Il nove della mia sveglia adesso coincide perfettamente con lo zero. Ma la cosa che mi porto via non è il nove: è che senza la classic tenuta in vita non me ne sarei mai accorto.
