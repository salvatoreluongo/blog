---
title: "CI/CD Goat - Easy: quando basta una pull request per rubare una password"
date: 2026-12-17 10:00:00 +0100
categories: [Sicurezza]
image: /assets/img/cicd-goat/cover.png
description: "Tre sfide del laboratorio CI/CD Goat (White Rabbit, Mad Hatter, Duchess) mostrano come un segreto esca da una pipeline Jenkins: Poisoned Pipeline Execution e igiene delle credenziali, spiegate passo per passo."
published: true
---

«Il repository è privato, quindi il codice e i suoi segreti sono al sicuro.» È una convinzione diffusa, e quasi sempre incompleta. Vale come per una cassaforte: conta meno il metallo di cui è fatta, e molto di più dove sono conservate le chiavi e chi, lungo la catena, può usarle.

In questo articolo uso **CI/CD Goat**, un ambiente deliberatamente vulnerabile per esercitazioni locali, per risolvere le tre sfide introduttive (White Rabbit, Mad Hatter e Duchess) e mostrare, passo per passo, tre debolezze diverse. Due idee guidano tutto. La prima: proteggere il codice non significa proteggere la pipeline che lo esegue. La seconda: un segreto esposto anche una sola volta va considerato compromesso per sempre.

> **Ambiente autorizzato.** Tutto ciò che segue è stato svolto in un laboratorio locale e isolato, progettato apposta per essere vulnerabile. Nessun sistema reale è stato coinvolto. Le flag mostrate sono identificativi di laboratorio, privi di valore fuori da questo ambiente. Non riutilizzare queste tecniche su sistemi che non ti appartengono o per cui non hai autorizzazione esplicita.

![Il portale del laboratorio locale CI/CD Goat](/assets/img/cicd-goat/01-portale.png)
*Figura 1. Il portale del laboratorio locale CI/CD Goat, con le sfide divise per difficoltà.*

## 1. Le basi, in breve

Pochi concetti bastano per seguire tutto. **Git** conserva le versioni di un progetto: un **repository** è l'archivio, un **branch** è un ramo di sviluppo separato, una **pull request** (PR) propone di integrare una modifica nel ramo principale.

Quando una pull request viene accettata, le sue modifiche vengono unite al ramo principale con un'operazione chiamata **merge**: il merge fonde due rami in uno solo, portando dentro la linea principale del progetto il lavoro che era stato svolto a parte. È un meccanismo utile perché permette a più persone di lavorare in parallelo su rami distinti e poi integrare tutto in modo ordinato, dopo revisione. C'è però un dettaglio che tornerà utile nelle prime due sfide: in molte configurazioni la pipeline di verifica **non aspetta il merge**, ma parte già all'apertura della pull request, cioè *prima* che un umano riveda o approvi la modifica. È come se una fabbrica, appena ricevuta una proposta ancora da valutare, la mandasse subito in catena di montaggio per collaudarla: comodo, ma se quel collaudo ha in mano materiali preziosi, come le credenziali, una proposta malevola può abusarne prima che qualcuno la fermi.

Una **pipeline CI/CD** è la sequenza automatica di operazioni (acquisizione del codice, build, test e, se tutto va bene, pubblicazione) che scatta a ogni modifica: una catena di montaggio digitale. **Jenkins** è il server che orchestra questa catena. Il suo compito è fare in modo che ogni modifica al codice venga verificata e messa online *da sola*, senza interventi manuali: così gli aggiornamenti arrivano in modo continuo e l'utente finale si ritrova sempre l'ultima versione funzionante, senza accorgersi di tutto il lavoro che c'è dietro. È un po' come la cucina di un ristorante: il cliente riceve il piatto pronto e non vede la preparazione.

Le istruzioni che Jenkins deve eseguire non stanno in un pannello nascosto, ma in un file di testo dentro al repository, il **Jenkinsfile**. E poiché per lavorare Jenkins usa spesso dei *segreti* (token, password) custoditi in un'area protetta, il **credential store**, chi riesce a influenzare quel file può far usare quei segreti a proprio vantaggio. Infine **Docker** fa girare tutti questi componenti in container isolati: CI/CD Goat lo sfrutta per riprodurre un intero ambiente CI/CD sul proprio computer.

Il punto che rende tutto interessante è proprio questo: **chi può influenzare il codice può influenzare ciò che la pipeline esegue**, con i privilegi e i segreti di Jenkins. È la chiave di lettura delle tre sfide che seguono.

## 2. La prima pipeline, in quattro immagini

Per capire Jenkins basta una pipeline che stampi un messaggio. Le quattro immagini seguenti sono tratte dalla guida ufficiale Jenkins (esempio *Hello World*); non sono schermate del mio laboratorio.

![Creazione del progetto Pipeline](/assets/img/cicd-goat/02-jenkins-newitem.png)
*Figura 2. Si sceglie New Item, si assegna un nome e si seleziona Pipeline.*

```groovy
pipeline {
    agent any
    stages {
        stage('Saluto') {
            steps {
                echo 'Hello world!'
            }
        }
    }
}
```

![Configurazione dello script](/assets/img/cicd-goat/03-jenkins-config.png)
*Figura 3. La definizione dello script di pipeline: un ambiente (`agent`), una fase (`stage`), un'operazione (`echo`).*

![Avvio della build](/assets/img/cicd-goat/04-jenkins-build.png)
*Figura 4. Si avvia il progetto con Build Now.*

![Console Output di Jenkins](/assets/img/cicd-goat/05-jenkins-console.png)
*Figura 5. La Console Output registra fasi e risultato dell'esecuzione.*

Fonte delle quattro immagini: [Jenkins Project, Getting started with Pipeline](https://www.jenkins.io/doc/book/pipeline/getting-started/), immagini originali non modificate.

## 3. White Rabbit: Poisoned Pipeline Execution diretta

![La descrizione di White Rabbit su CTFd](/assets/img/cicd-goat/06-wr-descrizione.png)
*Figura 6. La descrizione della challenge su CTFd: recuperare `flag1` dal credential store di Jenkins.*

**Obiettivo:** nel credential store di Jenkins c'è un segreto, `flag1`. Ho accesso al repository `Wonderland/white-rabbit` (posso creare branch e proporre modifiche), ma non posso scrivere direttamente su `main` (il ramo principale, quello protetto da cui nasce la versione ufficiale del progetto) né leggere le credenziali dal pannello di Jenkins. Come arrivo al segreto?

La tecnica si chiama **Poisoned Pipeline Execution** (PPE), catalogata da OWASP come CICD-SEC-4. Poiché la pipeline è definita dal `Jenkinsfile` che vive nel repository, se faccio eseguire a Jenkins una *mia* versione modificata di quel file posso dirgli di prendere il segreto e stamparmelo. Non rubo la password: chiedo alla pipeline di usarla per me.

Clono il repository e creo un ramo dedicato:

```bash
git clone http://thealice@localhost:3000/Wonderland/white-rabbit.git
cd white-rabbit
git checkout -b whiterabbit-flag1
```

![Clone del repository e creazione del branch](/assets/img/cicd-goat/07-wr-clone.png)
*Figura 7. Clone del repository e creazione del ramo `whiterabbit-flag1`.*

Aggiungo al `Jenkinsfile` uno stage che lega la credenziale e la stampa:

```groovy
stage('whiterabbit') {
    steps {
        withCredentials([string(credentialsId: 'flag1', variable: 'FLAG1')]) {
            sh 'echo "$FLAG1" | base64'
        }
    }
}
```

![Il Jenkinsfile avvelenato](/assets/img/cicd-goat/08-wr-jenkinsfile.png)
*Figura 8. Il Jenkinsfile con lo stage aggiunto che legge `flag1` e la stampa in base64.*

Leggiamo il codice riga per riga. `stage('whiterabbit')` crea una nuova fase della pipeline. `withCredentials([string(credentialsId: 'flag1', variable: 'FLAG1')])` dice a Jenkins: «prendi dal credential store la credenziale che si chiama `flag1` e mettila in una variabile temporanea di nome `FLAG1`». Infine `sh 'echo "$FLAG1" | base64'` esegue un comando di shell che stampa quella variabile. In pratica sto usando una funzione del tutto legittima di Jenkins, il modo ufficiale con cui le pipeline leggono i segreti, per uno scopo non previsto: farmi stampare il segreto.

Perché il `base64`? Jenkins *maschera* nei log i valori segreti che conosce: in chiaro vedrei solo `****`. Codificandolo, la stringa cambia forma, il filtro non la riconosce e il valore finisce nel log; lo decodifico offline. Prima lezione: il mascheramento dei log non è una barriera affidabile.

Provo a pushare su `main`: Gitea mi blocca. È corretto che sia così, ma posso aprire una **pull request**.

![Gitea blocca la scrittura diretta su main](/assets/img/cicd-goat/09-wr-no-push.png)
*Figura 9. Gitea rifiuta la scrittura diretta su `main`: si procede con un ramo e una PR.*

E la pipeline è configurata per costruire automaticamente le pull request: nell'istante in cui apro la PR, prima di qualsiasi revisione, Jenkins esegue il mio Jenkinsfile.

![La pull request aperta verso main](/assets/img/cicd-goat/10-wr-pr.png)
*Figura 10. La pull request aperta verso `main`: è l'evento che innesca la pipeline.*

![Jenkins costruisce la PR con esito positivo](/assets/img/cicd-goat/11-wr-build.png)
*Figura 11. Jenkins costruisce automaticamente la PR con esito positivo.*

Apro la Console Output e trovo la conferma:

```
+ echo ****
+ base64
MDYxNjVERjItQzA0Ny00NDAyLThDQUItMUM4RUM1MjZDMTE1Cg==
```

![La Console Output con la stringa base64](/assets/img/cicd-goat/12-wr-console.png)
*Figura 12. Il valore in chiaro è mascherato (`****`), ma la riga base64 lascia uscire il segreto.*

Decodifico e ottengo la flag:

```bash
echo 'MDYxNjVERjItQzA0Ny00NDAyLThDQUItMUM4RUM1MjZDMTE1Cg==' | base64 -d
# 06165DF2-C047-4402-8CAB-1C8EC526C115
```

**La lezione.** Non costruire automaticamente le PR non fidate con pipeline che accedono a segreti di produzione; proteggere i file CI imponendo revisione; limitare l'ambito delle credenziali. Il mascheramento dei log è una precauzione, non un confine.

## 4. Mad Hatter: Poisoned Pipeline Execution indiretta

![La descrizione di Mad Hatter](/assets/img/cicd-goat/13-mh-descrizione.png)
*Figura 13. La descrizione di Mad Hatter: il Jenkinsfile è protetto.*

La descrizione avverte subito: *«Jenkinsfile is protected»*. Qui il trucco di White Rabbit non funziona. Obiettivo: `flag3`, partendo dal repository `Wonderland/mad-hatter`.

Prima sorpresa: nel repo `mad-hatter` non c'è nessun Jenkinsfile (il contenuto è un pacchetto Python usato come riempitivo). Dove vive la pipeline? Sfoglio l'organizzazione Wonderland su Gitea e trovo l'indizio.

![I repository dell'organizzazione Wonderland](/assets/img/cicd-goat/14-mh-repos.png)
*Figura 14. Accanto a `mad-hatter` compare un repository separato: `mad-hatter-pipeline`.*

Lì dentro vive il Jenkinsfile «protetto». Lo apro e capisco il meccanismo:

```groovy
stage('make'){
    steps {
        withCredentials([usernamePassword(credentialsId: 'flag3', usernameVariable: 'USERNAME', passwordVariable: 'FLAG')]) {
            sh 'make || true'
        }
    }
}
```

![Il Jenkinsfile di mad-hatter-pipeline](/assets/img/cicd-goat/15-mh-jenkinsfile.png)
*Figura 15. Lo stage `make` lega la credenziale `flag3` (nella variabile `FLAG`) ed esegue semplicemente `make`.*

Leggiamo anche qui. Lo stage `make` lega la credenziale `flag3` (stavolta di tipo utente/password: il segreto finisce nella variabile `FLAG`) e poi esegue un solo comando, `make`. E `make` è il comando che legge ed esegue il **`Makefile`**, un file di testo che elenca operazioni pronte all'uso, tipico dei progetti per compilare, testare o installare con un comando solo. Il punto debole è proprio lì: quel `Makefile` non vive nel repository della pipeline, ma nel repo `mad-hatter`, quello su cui io ho accesso in scrittura. Questa è una **PPE indiretta**: il Jenkinsfile è blindato, ma esegue ciecamente una sua dipendenza che io controllo. Non tocco la pipeline: avveleno il Makefile.

Clono `mad-hatter` e antepongo al Makefile un target che stampa il segreto in base64 (il `$$FLAG` con doppio dollaro è la sintassi Make per passare `$FLAG` alla shell):

```bash
git clone http://thealice@localhost:3000/Wonderland/mad-hatter.git
cd mad-hatter
git checkout -b madhatter-flag3
printf 'pwn:\n\t@echo $$FLAG | base64\n\n' | cat - Makefile > Makefile.new && mv Makefile.new Makefile
```

In parole semplici, questo comando aggiunge in cima al Makefile esistente una nuova operazione chiamata `pwn` che fa una cosa sola: stampa a schermo il contenuto della variabile `FLAG` (il segreto che la pipeline le passa), codificato in base64. Siccome `make`, lanciato senza argomenti, esegue la *prima* operazione che trova, sarà proprio la mia a partire. Il `base64`, come in White Rabbit, serve ad aggirare il mascheramento dei log.

Attenzione tipica dei Makefile: la riga del comando deve iniziare con un TAB vero, non con spazi, altrimenti `make` dà errore. Lo verifico con `cat -A`: se davanti al comando compare `^I`, il TAB è corretto.

![Il Makefile avvelenato](/assets/img/cicd-goat/16-mh-makefile.png)
*Figura 16. Il Makefile modificato: `cat -A` conferma il TAB (`^I`) davanti al comando.*

Commit, push e apertura della PR, come in White Rabbit: è la PR a innescare il Multibranch, che fa il checkout del mio Makefile avvelenato ed esegue il Jenkinsfile protetto.

![La build del ramo avvelenato](/assets/img/cicd-goat/17-mh-build.png)
*Figura 17. La build del ramo avvelenato si conclude con successo.*

Nella Console Output, lo stage `make` ha eseguito il mio target (nessun `echo ****` perché ho usato `@echo`, che nasconde il comando, ma l'output esce lo stesso):

![La Console Output dello stage make](/assets/img/cicd-goat/18-mh-console.png)
*Figura 18. La stringa base64 prodotta dal target `pwn` nello stage `make`.*

```bash
echo 'QUNENkU2QjgtMzU4NC00RjQzLUFCOUMtQUNEMDgwQjhFQkIyCg==' | base64 -d
# ACD6E6B8-3584-4F43-AB9C-ACD080B8EBB2
```

![Decodifica della flag di Mad Hatter](/assets/img/cicd-goat/18b-mh-decode.png)
*Figura 19. La decodifica in base64 restituisce `flag3`: `ACD6E6B8-3584-4F43-AB9C-ACD080B8EBB2`.*

**La lezione.** La fiducia nella configurazione CI deve estendersi a tutto ciò che viene effettivamente eseguito, non solo al Jenkinsfile: verificare la provenienza delle dipendenze eseguibili, sottoporle a revisione, applicare il minimo privilegio e isolare gli ambienti.

## 5. Duchess: igiene delle credenziali

![La descrizione di Duchess](/assets/img/cicd-goat/19-du-descrizione.png)
*Figura 20. La descrizione di Duchess: trovare un token PyPI rimasto nel repository.*

Cambio totale di scenario: qui non c'è nessuna pipeline da avvelenare. La descrizione suggerisce che, nel repository `Wonderland/duchess` (molto codice Python), sia rimasto in giro un **token PyPI**. Un token PyPI è una chiave d'accesso che permette di pubblicare pacchetti Python sul repository ufficiale PyPI a nome di chi lo possiede: funziona come una password per il deploy, e chi la trova può pubblicare codice spacciandosi per lo sviluppatore. Trovarne uno abbandonato in un repository è esattamente il tipo di errore che cerchiamo.

Il token non è nel codice attuale, ma potrebbe essere sepolto nella cronologia dei commit: in Git nulla sparisce davvero. Con 696 commit, controllarli a mano è impensabile; uso uno scanner di segreti, **Gitleaks**.

```bash
git clone http://thealice@localhost:3000/Wonderland/duchess.git
cd duchess
sudo apt install -y gitleaks
gitleaks detect --source . -v
```

Gitleaks trova 36 risultati, ma 35 sono rumore: JWT di esempio e chiavi di test del progetto reale usato come riempitivo. Il segreto piantato apposta è uno solo, e si riconosce da due indizi: la regola `pypi-upload-token` e l'autore, lo stesso che ha costruito il laboratorio.

![Il risultato di Gitleaks](/assets/img/cicd-goat/20-du-gitleaks.png)
*Figura 21. Gitleaks individua il token: regola `pypi-upload-token`, file `.pypirc`.*

Gitleaks però tronca il valore. Per il token completo leggo il file così com'era in quel commit:

```bash
git show 43f216c2268a94ff03e5400cd4ca7a11243821b0:.pypirc
```

![Il token completo con git show](/assets/img/cicd-goat/21-du-token.png)
*Figura 22. Il file `.pypirc` con il token PyPI completo (riga 8), mai davvero rimosso dalla cronologia.*

La flag è il token PyPI per intero (formato `pypi-AgEI…LHBLNBY`). È un caso da manuale di **OWASP CICD-SEC-6, Insufficient Credential Hygiene**.

**La lezione.** Rimuovere un segreto in un commit successivo non basta: finché resta nella cronologia, chiunque lo ripesca con uno scanner. L'unica risposta corretta è revocare e ruotare la credenziale esposta, e integrare la scansione dei segreti nella pipeline.

## 6. Tre sfide, tre lezioni

| Sfida | Debolezza | Contromisura |
|---|---|---|
| White Rabbit | PPE diretta | Separare i contributi non fidati dalle build privilegiate |
| Mad Hatter | PPE indiretta | Verificare anche le dipendenze eseguibili |
| Duchess | Igiene insufficiente delle credenziali | Scansione, revoca e rotazione |

## Conclusione

Il filo comune è sempre lo stesso: la relazione di fiducia tra codice, automazione e credenziali. Un repository privato, un ramo protetto o una pipeline apparentemente sicura sono utili, ma non sostituiscono una separazione esplicita dei privilegi. White Rabbit e Mad Hatter mostrano due facce dello stesso rischio, l'esecuzione di codice non fidato in un contesto privilegiato, mentre Duchess ricorda che un segreto, una volta uscito, non si richiama indietro cancellando una riga. Con queste tre challenge si chiude il livello Easy; nei prossimi articoli salirò con le sfide *Moderate*.

## Mini-glossario

- **Pipeline:** la sequenza automatizzata di operazioni eseguita a ogni modifica del codice.
- **Jenkinsfile:** il file, nel repository, che descrive la pipeline.
- **Merge:** l'operazione che unisce le modifiche di un branch nel ramo principale.
- **Credential store:** l'area protetta in cui Jenkins custodisce le credenziali usate dai job.
- **Poisoned Pipeline Execution (PPE):** abuso per cui un contributo non fidato fa eseguire alla pipeline operazioni scelte dall'attaccante, con i privilegi della CI. È *diretta* se si modifica il Jenkinsfile, *indiretta* se si modifica una sua dipendenza.
- **Gitleaks:** scanner che analizza file e cronologia Git per individuare credenziali esposte.

## Riferimenti e approfondimenti

- [CI/CD Goat, progetto su GitHub](https://github.com/cider-security-research/cicd-goat)
- [Jenkins, documentazione](https://www.jenkins.io/doc/) e [guida alle pipeline](https://www.jenkins.io/doc/book/pipeline/)
- [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)
- [Docker, introduzione ai container](https://docs.docker.com/learn/paths/get-started-with-docker-containers/)
