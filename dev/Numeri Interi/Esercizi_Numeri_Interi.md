# Numeri interi e coordinate dei punti

## UNITA' 1: Concetto di numeri con segno e punti su una retta

Un numero intero, o relativo, è un numero costituito di due parti: la prima parte è un numero naturale (detto ***valore assoluto***) e la seconda è un segno "$+$" o "$-$"  che lo precede a sinistra, ad esempio $+5$, $-5$, $+134$, $-21$. I numeri con segno "+" si chiamano ***positivi***, mentre quelli con il segno "-" si chiamano ***negativi***. Il numero $+5$ è positivo, $-21$ è negativo, il valore assoluto di $-21$ è $21$ ed il valore assoluto di $+5$ è $5$. 

In una espressione con i numeri interi i "building block", ossia i mattoni, con cui è costruita l'espressione sono i numeri con segno e le loro operazioni. **Ogni numero ha un segno** (alla sua sinistra), ed **ogni segno ha un numero** (alla sua destra). A volte compaiono numeri non preceduti da segno ed in tal caso i numeri si intendono positivi.

E' molto utile mettere in corrispondenza I numeri interi con alcuni punti di una retta. Consideriamo una retta orizzontale e fissiamo un punto particolare, che chiameremo ***origine*** $O$, un segmento come ***unità di misura*** delle distanze ed un ***verso***, a destra, come in figura. 

<img src="img/Retta-Orientata.png" alt="Retta-Orientata" style="zoom:25%;" />

Questo disegno ci da un modo (o ***sistema di riferimento***), per indicare la ***posizione*** di ogni punto.

#### ESEMPIO 1

Consideriamo il problema seguente. Su una lunga strada dritta ci sono delle buche, ed una squadra di operai su un piccolo camion deve riparare il manto stradale, come nella figura seguente.

<img src="img/Buche-1.png" alt="Buche-1" style="zoom:25%;" />

Come indicare alla squadra dove si trovano le buche se non abbiamo nessun punto di riferimento?

Se scegliamo nella città un punto di riferimento (ad esempio una scuola) che la squadra conosce (e che diventa il nostro punto di partenza da cui misurare le distanze o ***origine***) e misuriamo le distanze in $Km$, possiamo indicare la posizione delle buche con la loro distanza a destra o a sinistra dalla scuola.

Se la buca è a sinistra della scuola la sua posizione sarà un numero negativo, se è a destra sarà positivo.

<img src="img/Buche-2.png" alt="Buche-2" style="zoom:25%;" />

Potremo quindi dire alla squadra che la buca 2 si trova a $3 \;Km$ a sinistra del punto di riferimento preso come origine, ossia ha coordinata $-3$ mentre la buca 1 si trova a $+4$ dalla scuola e così via.



In generale un sistema di riferimento su una retta consente di dare una posizione ai punti. Nella figura sono indicati 3 punti, $R$, $P$ e $Q$ e tra parentesi la loro posizione mediante la loro coordinata.

<img src="img/Punti-su-Retta.png" alt="Punti-su-Retta" style="zoom:25%;" />

Il punto $Q$ ha come coordinata $4$ perché è a quattro unità a destra dell'origine $O$, il punto $R$ ha coordinata $-6$ perché è a $6$ unità a sinistra dell'origine e così via.

La posizione dei punti è indicata da un numero relativo dove il "numero" è la distanza del punto dall'origine ed il segno indica se il  punto è a destra (segno positivo) o a sinistra (negativo) dall'origine. Questo numero si chiama ***coordinata del punto*** su una ***retta orientata***.



### Esercizio 1.1 - Numeri interi e punti su una retta

a) Disegna su una retta orientata orizzontale i punti $A, B, C, D, E, F, G$ ciascuno nella posizione indicata dalla coordinata corrispondente: $+3, -5, +4, -2, 0, +1, -4$. 

b) Disegna su una retta orientata ***verticale*** i punti $P, Q, R, S, T, U$ ciascuno nella posizione indicata dalla coordinata corrispondente: $0, -2, 2, 3, 4, -4$. Fai uno spostamento a partire dallo zero verso l'alto se il numero è positivo e verso il basso se è negativo. Alla fine dello spostamento disegna il punto.



### ESERCIZIO 1.2 - Ordinamento dei numeri interi

Scrivi in ordine:

a) crescente i numeri $-6, +9, -1, +7, -2, -4;$ 

b) decrescente i numeri $+8, -3, 0, -5, +4, -11.$  

#### Laboratorio GEOGEBRA

Risolvi i punti a) e b) dell'esercizio con le istruzioni GEOGEBRA seguenti:

1. $l = Ordina(\{+8, -3, 0, -5, +4, -11\})$&#9166;

   $\longrightarrow \{-11, -5, -3, 0, 4, 8\}$

2. $Inverti(l)$&#9166;

   $\longrightarrow \{8, 4, 0, -3, -5, -11\}$



## UNITA' 2: Valore assoluto, opposto e relazioni

Abbiamo già detto che il **valore assoluto** di un numero intero è il numero naturale che di trova a destra segno del numero (si dice anche che è il numero "senza il segno", ma in realtà ha segno positivo). Ad esempio il valore assoluto di $-13$ è $13$, il valore assoluto di $5$ è $5$, il valore assoluto di $-240$ è $240$. Il valore assoluto di un numero si indica con il simbolo $|\phantom{-}|$, quindi $|-3| \longrightarrow 3$, $|5| \longrightarrow +5$.

L'**opposto** di un numero intero è un secondo numero intero che ha lo stesso valore assoluto del primo ma segno diverso, ad esempio $-13 \xrightarrow{\text{opposto}} 13$,    $5 \xrightarrow{\text{opposto}} -5$,    $-240 \xrightarrow{\text{opposto}} 240$.

La scrittura $3 \gt 5$ afferma una **relazione** tra due numeri, precisamente che il numero $3$ è maggiore del numero $5$ ed è chiaramente falsa. Si dice che il suo "***valore di verità***" è "Falso" e si scrive che $3 \gt 5 \longrightarrow Falso$ . Invece $4 = 2 + 2$ afferma una cosa vera e si scrive che $4 = 2 + 2 \longrightarrow Vero$. Analogamente "$\lt$" è il simbolo di "minore"; $3 \lt 5$ afferma che il numero $3$ è minore del numero $5$, è chiaramente vera, e simbolicamente scriviamo che $3 \lt 5 \longrightarrow Vero$ . Osserviamo che $3 \lt 3 \longrightarrow Falso$ .

I simboli "$\le$" e "$\ge$" significano "minore o uguale" e "maggiore o uguale", per cui $3 \le 5 \longrightarrow Vero$  e  $3 \le 3 \longrightarrow Vero$ .



### ESERCIZIO 2.1 - Valore assoluto ed opposto 

a) Calcola valore assoluto ed opposto dei seguenti numeri e di tutti disegna i punti corrispondenti su una retta orientata orizzontale.

$-4$;      $+9$;      $+7$;      $7\cdot 4$;      $0$.



### ESERCIZIO 2.2: Uguaglianze e disuguaglianze

a)^*^  Controlla la verità delle seguenti relazioni:

1. $-1 > 0;$     $-7 < -3;$      $0 \le 0;$      $1 = 1 + 0;$      $5-4 \ge 1+3-4;$
2. $2+3=11-5;$      $3^{2}-2\text{·}3-1=\left(3-2\right)^{2};$



## UNITA' 3: Somme e differenze tra numeri interi

Nel "mondo" dei numeri interi, i simboli "$+$" e "$-$" che troviamo nelle espressioni **NON** indicano operazioni ma segni dei numeri. La somma e la sottrazione si realizzano con un'unica operazione: la "**somma algebrica**" che non si scrive ma è sempre presente, tra due o più numeri in sequenza, dopo l'ultima cifra di un numero ed il segno del numero successivo. Vediamo un esempio.

#### ESEMPIO 1

L'espressione $3-2$ nel "mondo" dei numeri naturali contiene due numeri, $3$ e $2$ ed una operazione, la sottrazione. Nel mondo dei numeri interi contiene due numeri, $+3$ e $-2$ scritti uno dopo l'altro; ci si può allora chiedere: se l'espressione contiene solo due numeri, quale è l'operazione tra di loro?

L'operazione presente è chiamata somma algebrica ed è collocata a destra del $3$ ed a sinistra del "$-$", nella posizione indicata dalla freccia:  $3\overset{\downarrow}{\phantom{,}} -2$; la somma algebrica c'è anche se non è scritta (non si vede!), come negli esempi seguenti:

1. $-123\overset{\downarrow}{\phantom{,}}-23$;

2. $1\overset{\downarrow}{\phantom{,}}-2 \overset{\downarrow}{\phantom{,}} + 3 \overset{\downarrow}{\phantom{,}} -4$.  $\bullet$



#### Scrittura delle somme algebriche

Per scrivere una somma algebrica tra due o più numeri **basta scrivere i numeri in sequenza, ciascuno con il proprio segno**: se un numero non ha il segno vuol dire che è positivo e dobbiamo mettere il segno $+$.

La somma algebrica tra i numeri $-2$, $+5$, $-1$ è $-2 +5 +1$ e la somma algebrica tra i numeri $+2$, $5$, $1$ è $+2 + 5 + 1$.

Soltanto il primo numero, se è positivo, può essere scritto senza il segno, quindi la somma precedente poteva anche essere scritta $2 + 5 + 1$.



#### Calcolo della somma algebrica

L'operazione di somma algebrica si esegue facendo una sequenza di spostamenti, a partire dalla posizione $0$ verso destra, se il numero è positivo o verso sinistra, se è negativo, per ogni numero della somma. La posizione finale è il risultato della somma. 

Per calcolare il risultato di $3-2$ partiamo da $0$ e andiamo a destra di $3$ unità fino a $+3$ e poi a sinistra di $2$ unità raggiungendo la posizione $1$, che è il risultato della somma algebrica.

Se facciamo la stessa cosa con $-2+3$ (due unità a sinistra e tre a destra) arriviamo sempre alla posizione $+1$. La somma algebrica è dove indica la freccia $-2\overset{\downarrow}{\phantom{,}} +3$.



### ESERCIZIO 3.1 - Somme algebriche

a) Una lumaca cammina lungo una linea dritta verso destra per 7 cm, poi si gira e cammina verso sinistra per 2 cm, poi si gira e cammina verso destra per 5 cm, poi ancora una volta si gira e cammina per 12 cm verso sinistra.

Indicando con un numero positivo ogni spostamento verso destra e con uno negativo gli spostamenti verso sinistra calcolare:

1. lo spostamento totale della lumaca dal punto di partenza;
2. la distanza totale percorsa dalla lumaca.

<img src="img\lumache.png" alt="e" style="zoom:25%;" /> 

b) Per ciascuna delle seguenti coppie di numeri tra parentesi scrivi la somma algebrica **senza** calcolare il risultato.

1. $(+2, +8);$   $(5, -8);$   $(-8, 5);$   $(-5, -8);$    $(5, 8)$
2. $(0, +2);$   $(-2, 0);$   $(4, 4);$   $(-4, +4);$

c) Trova quanti numeri interi e quante operazioni contiene ciascuna delle espressioni seguenti e calcola il valore di ciascuna dei esse.

1. $+5-9;$    $-2+6;$    $12-19+6;$     $-5-9-10;$  
1. $1 + 2 + 3 - 3 - 2 - 1 - 0;$     $+1 - 1 + 1 - 1 + 1;$     $1 - 2 + 3 - 4 + 5 - 6$.



### ESERCIZIO 3.2 - Problemi con i numeri interi I

Scrivi le espressioni (**NON il solo risultato!**) che, utilizzando i dati contenuti nel testo, forniscono le soluzioni ai problemi seguenti e calcolane il valore. 

a) Ho ottenuto un prestito di 75 euro senza interessi. Dopo un certo tempo ho restituito al creditore 37 euro, poi ho preso in prestito altri 42 euro. Oggi, dopo aver restituito altri 25 euro, qual è la mia situazione (saldo) con il creditore, considerando  negativamente i miei aumenti di debiti (e diminuzione di crediti) e positivamente la diminuzione di debiti (e aumento di crediti)?

b)^*^  Una azienda ha realizzato negli anni i profitti riportati in figura:

<img src="img\profitti.png" alt="profitti" style="zoom:25%;" />

1. Quale è stato il profitto totale dell'ultimo quinquennio?
2. Quale è stato il calo di profitto tra il 2018 ed il 2019, tra il 2019 ed il 2020 e tra il 2020 ed il 2021?
3. Quale è stato, secondo il tuo giudizio, l'anno peggiore e quale il migliore?

c) Un palo è piantato nel fondo di un fiume. Tre metri di palo sono nel terreno, 10 metri sono nell'acqua e 2 metri sono nell'aria, fuori dall'acqua. Se consideriamo il livello dell'acqua come altezza zero, al di sotto altezze negative ed al di sopra altezze positive, indica a che altezza sono i due capi del palo. 

d) In un campionato di calcio si ha la situazione di classifica seguente:

$$
\begin{array}{l|c}
		\textbf{SQUADRA} & \textbf{PUNTI} \\
        \hline        
        Inter & 45 		\\
        Juventus & 41 	\\
        Roma & 40  		\\
        Atalanta & 33  	\\
        Napoli & 29 	\\
        Fiorentina & 25 \\
        \end{array}
$$
Indicando con un numero positivo il distacco tra una squadra e le inseguitrici e con un numero negativo il distacco con le precedenti in classifica, scrivi i distacchi dell'Atalanta e della Juventus. Quale è il nuovo distacco dell'Atalanta dalla Juventus se la prima dimezza il distacco esistente? 

e)^*^  Giocando a carte con tre avversari, effettuo due partite che terminano nel modo seguente:
1. vincita di 40 punti con il primo giocatore; perdita di 170 punti con il secondo giocatore; vincita di 10 punti con il terzo giocatore;
2. vincita di 60 punti con ciascun giocatore.

Quanti punti ho alla fine delle partite?



## UNITA' 4: Prodotto e quoziente tra numeri interi

Tra numeri interi si possono eseguire prodotti e quozienti. Le regole per calcolare il prodotto tra due numeri interi sono le seguenti:

- Il valore assoluto del prodotto tra due numeri interi è uguale al prodotto tra i valori assoluti dei due fattori;
- Il segno del risultato è positivo se i due fattori sono dello stesso segno , negativo se i due fattori sono di segno diverso.

Alcuni esempi: $3 \cdot 5 \longrightarrow +15$;     $-3 \cdot 5 \longrightarrow -15$;     $3 \cdot (-5) \longrightarrow -15$;     $-3 \cdot (-5) \longrightarrow +15$. 

Nel caso del rapporto abbiamo regole analoghe:

- Il valore assoluto del rapporto tra due numeri interi è uguale al rapporto tra i valori assoluti dei due fattori. Il risultato sarà un numero intero solo se tale rapporto è intero...
- Il segno del risultato è positivo se i due termini del rapporto sono dello stesso segno; negativo altrimenti.

Alcuni esempi: $15 : 5 \longrightarrow +3$;     $-15 : 5 \longrightarrow -3$;     $15 : (-5) \longrightarrow -3$;     $-15 \cdot (-5) \longrightarrow +3$. 

Mentre $15 : 4$ non ha risultato come numero intero.



### ESERCIZIO 4.1 - Prodotti e quozienti

a) Trova quanti numeri e quante operazioni contiene ciascuna espressione e calcola il suo risultato.

1. $-5\text{·}(-8)$;   $-5(-8)$;   $-(5)$;   $-(5)8$;   $5 \cdot (-8)$;   $+(5) \cdot 8$;

2. $+4\cdot 8 \cdot (-2)$;

3. $-(-12) \cdot (-5)$;   

4. $(+15):(+3)$;

5. $(+15):(-3)$; 

6. $(-8):(+8)$;

7. $0:(-5)$;    $-(2):2$.

b) Per ciascuna delle seguenti coppie di numeri tra parentesi scrivi il prodotto e calcola il risultato

1. $(2, 8);$   $(+5, 8);$   $(5, -8);$   $(-5, -8);$
2. $(-2, 0);$   $(0, -2);$   $(+4, -4);$   $(-4, +4);$

c) La lumaca dell'esercizio 4.a si muove di 5 cm verso sinistra, poi si gira e si muove del doppio della distanza iniziale verso destra, quindi si gira e si muove del triplo della distanza iniziale ancora verso sinistra. Calcolare lo spostamento della lumaca prima di ogni cambiamento di direzione e scrivere l'espressione che ci dà lo spostamento totale.



## UNITA' 5: Espressioni tra numeri interi

Per i numeri interi valgono le regole che sono state viste per i numeri naturali: tra due numeri c'è sempre una operazione e tra due operazioni c'è sempre un numero. 

Nel caso dei numeri interi bisogna fare le seguenti due osservazioni:

1. Se il numero è negativo il segno è sempre indicato, se il numero è positivo può esserci o non esserci (e se non c'è, è sottinteso il segno $+$).
2. Non si scrive il segno (positivo o negativo) immediatamente a destra dei simboli di moltiplicazione e divisione: se c'è un numero o una espressione che comincia con il segno $-$ va scritta tra parentesi.  

L'ordine di esecuzione delle operazioni è da sinistra verso destra ed una operazione si può eseguire solo se i due numeri sono disponibili per l'operazione, ossia non fanno parte di una operazione successiva che ha priorità maggiore, nel qual caso si passa alla successiva.

La priorità maggiore è quella delle **potenze**, immediatamente dopo ci sono **prodotti e rapporti** allo stesso livello e ancora dopo c'è la **somma algebrica**.

#### ESEMPIO 1

Nell'espressione $-8 · 12 + 5$ abbiamo tre numeri e due operazioni, un prodotto ed una somma algebrica. Il numero $-8$ fa parte solo del prodotto, il numero $+5$ fa parte solo della somma algebrica mentre il numero $12$ fa parte sia del prodotto che della somma algebrica, ossia è condiviso.

Quando c'è un numero condiviso tra moltiplicazione e somma si pone il problema di quale operazione lo deve usare per ottenere il suo risultato: poiché la moltiplicazione ha priorità sulla somma, il $12$ essere usato nella moltiplicazione che quindi sarà la prima operazione da eseguire. La sequenza sarà allora:

a) $\underbrace{-8 \overset{\overset{(a)}{\downarrow}}{\cdot} 12} \overset{\overset{(b)}{\downarrow}}{\phantom{,}} + 5$

b) $-\underline{96} \overset{\overset{(b)}{\downarrow}}{\phantom{,}} +5$

c) $-91$

Nell'espressione $+5 - 8 · 12$ la prima operazione che si incontra è la somma algebrica tra $+5$ e $-8$ ed il $-8$ è conteso tra la somma e la moltiplicazione. Poiché la moltiplicazione ha la priorità nell'uso del numero, il $-8$ dovrà essere impiegato nel prodotto. La somma quindi non può essere eseguita per prima (manca il secondo numero), e verrà eseguito il prodotto; la somma sarà fatta sul risultato della moltiplicazione. 

La sequenza delle operazioni sarà allora:

a) $5 \overset{\overset{(b)}{\downarrow}}{\phantom{,}} \underbrace{-8 \overset{\overset{(a)}{\downarrow}}{\cdot} 12}$

b) $5 \overset{\overset{(b)}{\downarrow}}{\phantom{,}} \;  \underline{-96}$

c) $-91$   $\bullet$



#### Uso delle parentesi e priorità

Le parentesi servono ad alterare la priorità di esecuzione delle operazioni imponendo che i numeri dentro una coppia di parentesi siano utilizzati ***prioritariamente*** nelle operazioni contenute all'interno delle parentesi.

Nell'espressione $-8 · (12 + 5)$, analoga alla precedente ma con presenza di parentesi, la prima operazione che si incontra, da sinistra verso destra è il prodotto (in generale anche come priorità il prodotto deve essere eseguito prima della somma), ma il $12$ è dentro la coppia di parentesi e le parentesi impongono che i numeri dentro le parentesi debbano essere usati nelle operazioni dentro le parentesi, se presenti (il prodotto è fuori dalla parentesi ed il $12$ è dentro insieme alla somma algebrica). 

La prima operazione che è possibile eseguire è quindi la somma algebrica dentro la parentesi. La sequenza delle operazioni da eseguire sarà:

a) $-8 \overset{\overset{(b)}{\downarrow}} \cdot (\underbrace{12 \overset{\overset{(a)}\downarrow}{\phantom{,}} +5})$

b) $-8 \overset{\overset{(b)}{\downarrow}} \cdot (\underline{17})$

c) $-136$.

Ricapitolando, in caso di numeri contesi tra due operazioni abbiamo che tra prodotti e divisioni da un lato e somme e sottrazioni dall'altro, vincono i prodotti e le divisioni, mentre se c'è una sequenza di prodotti e divisioni oppure una sequenza di somme e sottrazioni si esegue sempre quella che viene prima leggendo da sinistra a destra e le successive si applicano al risultato della precedente.  $\bullet$



#### Segni davanti alle parentesi

Spesso si incontrano espressioni come le seguenti:
$$
-5 -(10 - 15)
$$
Qui sembra ci siano tre numeri e quindi due operazioni. C'è però la "stranezza" del segno $-$ davanti alla parentesi aperta senza un numero (il "$-$" non è il segno di $10$!).

Poiché ogni segno ha un numero alla sua destra, il segno negativo è il segno del numero $1$ che moltiplica la parentesi ed è sottointeso; volendo scrivere tutti i numeri ed i segni presenti, l'espressione è equivalente a:
$$
-5 -1 \cdot (10 - 15)
$$
Come si vede i numeri dell'espressione sono quattro e le operazioni sono tre. La prima operazione del fare è la somma algebrica dentro la parentesi:

a) $-5 -1 \cdot (\underbrace{10 - 15})$

La seconda è il prodotto immediatamente fuori:

b) $-5 \underbrace{-1 \cdot (\underline{-5})}$ 

La terza è la somma algebrica dopo il primo $-5$:

c) $-5 \underline{+5}$

d) $0$.   $\bullet$



#### Eliminazione delle parentesi

Durante il calcolo delle espressioni, le operazioni delle espressioni si riducono di numero; in particolare dentro le parentesi le operazioni diminuiscono finché alla fine dentro alla parentesi rimane solo un numero. 

Togliamo le parentesi quando in esse è presente **solo un numero** (nessuna operazione) e si esegue **la prima operazione di moltiplicazione o divisione al di fuori della parentesi stessa**, come nell'esempio seguente quando eseguiamo la moltiplicazione nel passaggio da b) a c).

a) $-5 + (\underbrace{10 - 15}):5$

b) $-5 \underbrace{+ (\underline{-5})}:5$

c) $-5 \underbrace{\underline{-5}:5}$

d) $-5 \; \underline{-1}$

e) $-6$

Se l'espressione nella parentesi è la base di una potenza, quando è stata ridotta ad un solo numero, **calcoliamo la potenza e mettiamo il risultato dentro la parentesi senza toglierla**, come nel passaggio da b) a c) dell'esempio seguente, in attesa della prima moltiplicazione o divisione per toglierla:

a) $-5 -1 \cdot (\underbrace{10 - 15})^3$

b) $-5 -1 \cdot \underbrace{(\underline{-5})^3}$

c) $-5 \underbrace{-1 \cdot (\underline{-125}})$

d) $-5 \; \underline{+ 125}$

e) $+120$



#### Organizzazione del calcolo

Dopo l'esecuzione di una operazione bisogna scrivere, nella riga successiva, una nuova espressione che al posto dei soli due numeri e dell'operazione eseguita riporti il suo valore, facendo attenzione a lasciare inalterati tutti gli altri numeri e **tutte le altre operazioni**. Nella maggioranza dei casi questo equivale a ricopiare tutto il resto dell'espressione a sinistra ed a destra dell'operazione, ma in ogni caso è necessario riportare **tutte le altre operazioni** dell'espressione ed i loro numeri.

#### ESEMPIO 2

L'espressione $3(-2)5$ ha tre numeri e due moltiplicazioni. L'esecuzione del primo prodotto fornisce $-6$ ed il passaggio è:

a) $\underbrace{3(-2)}5$;

b) $\underline{-6} \cdot 5$;

c) $-30$.

Nel passaggio b) è necessario <u>esplicitare</u> il segno della moltiplicazione perché l'espressione $\underline{-6}\; 5$ non è corretta.     $\bullet$



#### Struttura ad albero delle espressioni

Come nel caso delle espressioni coi numeri naturali, anche quelle coi numeri interi si possono rappresentare graficamente con i diagrammi ad albero. Vediamo alcuni esempi.

<img src="img/Alberi-1.png" alt="Alberi-1" style="zoom:80%;" />

Il simbolo $+/-$ indica l'operazione di somma algebrica, mentre il solo simbolo $-$ indica il numero $-1$ che moltiplica una parentesi. Per il resto il calcolo procede come nel caso dei numeri naturali.

#### Dall'albero all'espressione

Per costruire l'espressione a partire dall'albero, bisogna scrivere vicino ad ogni operazione l'espressione senza fare il calcolo come nell'esempio seguente.

<img src="img/Alberi-2.png" alt="Alberi-2" style="zoom:80%;" />



#### Dall'espressione all'albero

L'albero viene costruito a partire dall'operazione eseguita per prima. Vediamo come costruire l'albero dell'espressione $15 -2(-4+2)^3$. 

La prima cosa da fare è scrivere l'espressione in forma lineare rendendo esplicite tutte le operazioni ed i numeri sottointesi.
$$
15 -2 \cdot (-4+2) \;\widehat{}\; 3
$$
Individuiamo poi l'operazione da eseguire per prima e costruiamo un nodo nel livello immediatamente superiore a quello delle foglie. Passiamo poi alla operazione da eseguire per seconda e così via. Se in una operazione si utilizza il risultato di una operazione precedente, l'ultima viene posta ad un livello superiore.

<img src="img/Alberi-3.png" alt="Alberi-3" style="zoom:80%;" />



### ESERCIZIO 5.1 - Espressioni con tutte le operazioni

a) Calcola il valore delle espressioni seguenti. 

1.  $-7-5\cdot2+16$		[$R. -1$];

2.  $-7-5\cdot2+16:8-5+6-18:3$		[$R. -20$].



### ESERCIZIO 5.2 - Espressioni con parentesi

a) Calcola il valore delle espressioni seguenti. 

1.  $(-15):3-6+18:(-6)-(+7 \cdot 3-10)+7\cdot2$		[$R. -11$];

2.  $[3 \cdot (2-4)-5] \cdot (-2)$;

3.  ^*^  $[3 \cdot (2-4)-5] \cdot (-2)-[15+3 \cdot (-4)-(-6+2)]+5$		[$R. +20$].  

b) Individua quanti e quali numeri interi ed operazioni contiene ciascuna delle espressioni seguenti e calcola il valore di ciascuna dei esse.

1.  $5[10-2\text{·}(3\text{·}7-5\text{·}4)]\text{·}8.$

2.  $80+[(4+3\text{·}5):(3+2\text{·}8)].$  

3.  ^*^  $-(+5)-(-(-1))$.  

c) Calcola il valore delle seguenti espressioni.

1. $(5[10-2\text{·}(3\text{·}7-5\text{·}4)]\text{·}8) :80$;  
2. $(4+3\text{·}5):(3+2\text{·}8)$;  
3. ^*^  $\left\{ 5[10-2\text{·}(3\text{·}7-5\text{·}4)]\text{·}8\right\} :80+[(4+3\text{·}5):(3+2\text{·}8)]$      $[R. 5]$; 
4. $\left\{ [(10-6)^{2}+3\text{·}10]:(6:3)\right\}$; 
5. ^*^  $\left\{ [(10-6)^{2}+3\text{·}10]:(6:3)\right\} +4+3^{2}-(2^{4}-1)$      $[R. 21]$;
6. $-\left\{ [-(+5)]-[-(-7)]\right\}$;
7. ^*^  $-\left\{ -[-(-3)]-[-(-6)]\right\}$
8. ^*^  $\left\{ -(+5)-[-(-1)]\right\} -\left\{ [-(+5)]-[-(-7)]\right\} -\left\{ -[-(-3)]-[-(-6)]\right\}$     $[R. 15].$  

d) Alcune delle espressioni seguenti hanno delle coppie di parentesi "inutili". Riscrivi le espressioni senza le parentesi "inutili" e di tutte calcola il valore.

1. $4+(3-2)+1$;
2.  $-1(2-3)+5(-6)$;
3. $(2-3)-1-6\cdot 5$;
4. $(+4)+(+5-9)$;
5. ^*^  $[+15-(+7+3-2)]+[-15-(-6+7-1)]$.

e)^*^  Scrivi tre espressioni ciascuna contenente tre numeri, due operazioni ed una coppia di parentesi NON inutili.

#### Laboratorio GEOGEBRA

a) Per risolvere l'esercizio applica il metodo seguente. 

1. Calcola il valore dell'espressione del testo con GEOGEBRA;
2. Scrivi la stessa espressione senza le parentesi che pensi siano inutili;
3. Calcola il valore con GEOGEBRA della nuova espressione. Se è lo stesso di quella originale le parentesi sono "inutili", altrimenti no.



### ESERCIZIO 5.3^*^ - Rappresentazione delle espressioni

a) Scrivi le espressioni relative ai seguenti diagrammi ad albero:

1.    

   

   <img src="img\expint1a.png" alt="Albero" style="zoom:80%;" />

   

   

2.    

   

   <img src="img\expint2a.png" alt="Albero" style="zoom:80%;" />

   

   

3.    ^*^  

   

   <img src="img\expint3a.png" alt="Albero" style="zoom:80%;" />

   

b) Scrivi i diagrammi ad albero relativi alle espressioni seguenti:

1) $-4(-3)^2-(-2);$
2) $67-5[-1+(2-8)^2];$  
4) $(-20+3(-5)):(21-(-4)^2).$



### ESERCIZIO 5.4 - Dalle parole alle espressioni I

Traduci in espressioni le seguenti frasi e calcolane il valore.  

a) Sottrai 7 al prodotto di 2 per 3;

b) Scrivi la differenza tra 15 ed il prodotto di 7 per 2;

c) Aggiungi 10 al rapporto tra 16 e -2;

d) Moltiplica per -3 la differenza tra 4 e il prodotto di 2 per 3;

e) Scrivi il rapporto tra 15 e la somma tra 2 e 3;

f)^*^  Sottrai alla somma di 7 e del prodotto di 2 per 3 la differenza tra 15 e il prodotto di 7 per 2, aggiungi poi al
risultato il quoziente di 16 per -2;

g)^*^  Moltiplica per -3 la differenza tra 4 e il prodotto di 2 per 3, sottrai poi al risultato il risultato della divisione tra 15 e la somma tra 2 e 3.

#### Esempio di SOLUZIONE

a) $2 \cdot 3 - 7;$      b) $15 - 7 \cdot 2;$      c) $16 : (-2) + 10;$



## UNITA' 6: Coordinate di punti nel piano

Nell'unità 1 abbiamo visto come, se il nostro mondo è limitato agli spostamenti su una retta, con un solo numero sia possibile indicare la posizione di un punto (che ha una distanza intera dall'origine). Ora ci chiediamo come sia possibile fare la stessa cosa se dobbiamo indicare la posizione dei punti su un piano, che ha due dimensioni.

Se in un piano disegniamo due rette perpendicolari, una orizzontale ed una verticale, indicando su ciascuna retta la posizione dei numeri interi a partire dal punto di incrocio, che diciamo ***origine degli assi***, come fatto nell'unità 1, abbiamo la figura seguente, detta ***sistema di riferimento cartesiano nel piano***.

#### ESEMPIO 1

Consideriamo il problema seguente. In una città ci sono delle buche sulle strade ed una squadra di operai su un piccolo camion deve riparare il manto stradale. Per semplicità facciamo finta che le strade della città siano tutte dritte, alcune orizzontali ed alcune verticali, come a Manhattan, e che le buche siano negli incroci, come nella figura seguente.

<img src="img\citta-buche.png" alt="Buche-1" style="zoom:15%;" />

Come indicare alla squadra dove si trovano le buche se non abbiamo nessun un punto di riferimento?

Se scegliamo nella città un punto di riferimento come una scuola o un edificio che la squadra conosce (diventa la nostra origine) e misuriamo le distanze in $Km$, introduciamo nella città un sistema di riferimento e la posizione delle buche sarà indicata da dei numeri interi, che misureranno la distanza dall'origine (in $Km$), come nella figura seguente.



<img src="img\citta-buche-2.png" alt="Buche-2" style="zoom:15%;" />

Potremo quindi dire alla squadra che la buca 2 si trova a $6 \;Km$ a destra della scuola ed a $4 Km$ sopra la scuola, ossia ha coordinate $(6, 4)$ mentre la buca 1 è a $2 \; Km$ a sinistra della scuola ed a $6 \; Km$ in basso, cioè le coordinate sono $(-2, -6)$ e così via.

Come si vede, a differenza dell'Unità 1, se i punti di cui vogliamo indicare la posizione non sono vincolati a stare su una retta ma possono stare su un piano, per trovare la loro posizione servono due numeri, e sono i numeri che si trovano immaginando che un oggetto che so muove partendo dall'origine raggiunga la posizione del punto con due movimenti: il primo in orizzontale ed il secondo in verticale. Con il primo movimento il mezzo arriva sotto (o sopra!) il punto e con il secondo, in verticale, lo raggiunge.

Se ad esempio il mezzo deve raggiungere la buca 1 partendo dall'origine degli assi, si muoverà di $2$ unità a sinistra $6$ unità in basso, per cui la posizione della buca 1 avrà come coordinate i due numero $-2$ e $-6$ che si scrivono tra parentesi tonde separate da una virgola: $(4, 2)$. Questi due numeri costituiscono una coppia detta ***coppia di coordinate***: la prima coordinata della coppia viene chiamata ***ascissa***, o coordinata $x$, e la seconda ***ordinata***, o coordinata $y$.

I segni delle coordinate, a seconda che la posizione si trovi a destra. sinistra, alto o basso rispetto all'origine, sono riportati nella tabella che segue.
$$
\begin{array}{c|c}
		\textbf{Direzione} & \textbf{Segno}\\
        \hline        
        Destra & + 		\\
        Sinistra & - 	\\
        Alto & + \\ 
        Basso & - \\ 
        \end{array}
$$

Dalla tabella precedente si vede che tutti i punti del piano che sono al di sopra dell'asse coordinato orizzontale hanno la coordinata $y$ positiva mentre tutti quelli che stanno sotto l'asse orizzontale hanno coordinata $y$ negativa. Il primo insieme si chiama ***semipiano delle $y$ positive***, il secondo ***semipiano delle $y$ negative***. Inoltre, tutti i punti che stanno a destra dell'asse verticale hanno la coordinata $x$ positiva mentre quelli che stanno a sinistra hanno la stessa coordinata negativa.

In base al segno delle coordinate si suddivide il piano in quattro **quadranti** come nella figura seguente.



<img src="img/quadranti.png" alt="quadranti" style="zoom:15%;" /> 

Il primo è quello che ha i punti con entrambe le coordinate positive, il secondo quello con i punti che hanno la prima negativa e la seconda positiva ecc. 



### ESERCIZIO 6.1 - Posizionamento di punti su un piano cartesiano

a) Posiziona quattro punti su un piano di riferimento cartesiano in corrispondenza delle coordinate $(1,1), (-1,1), (-1,-1), (1,-1)$.

b) Posiziona tre punti su un piano di riferimento cartesiano in corrispondenza delle coordinate $(-1,0), (1,0), (0,1)$.

c) Posiziona sei punti su un piano di riferimento cartesiano in corrispondenza delle coordinate $(-3,-1), (-1, -1), (0,-1), (1,-1), (2,-1), (3,-1)$.

#### SOLUZIONI

<img src="img\Es-11.a.png" alt="Es-11.a" style="zoom:10%;" />   <img src="img\Es-11.b.png" alt="Es-11.b" style="zoom:10%;" />     <img src="img\Es-11.c.png" alt="Es-11.c" style="zoom:10%;" />

d) La tabella seguente riporta le temperature misurate in una città alle otto del mattino nei primi 10 giorni del mese di Dicembre del 2022.
$$
\begin{array}{c|r}
\text{Giorno} & \text{Gradi} \\
\hline
1 & 5 \phantom{-}  \\
\hline
2 & 7 \phantom{-}  \\
\hline
3 & 9 \phantom{-}  \\
\hline
4 & 4  \phantom{-} \\
\hline
5 & 0  \phantom{-} \\
\hline
6 & -1 \phantom{-} \\
\hline
7 & -3 \phantom{-} \\
\hline
8 & 1  \phantom{-} \\
\hline
9 & 1  \phantom{-} \\
\hline
10 & -2 \phantom{-} \\
\hline
\end{array}
$$
Considera i due numeri di ogni colonna una coppia di coordinate (es. $(1,5), (2,7)$) e posiziona in un piano cartesiano un punto in loro corrispondenza.

#### SOLUZIONE

<img src="img\Temperature.png" alt="Temperature" style="zoom:15%;" />

#### Laboratorio GEOGEBRA

a) Risolvi il punto a) dell'esercizio con le istruzioni GEOGEBRA: 

1. $(1,1)$  &#9166; 
2. $(-1,1)$  &#9166; 
3. $(-1,-1)$  &#9166; 
4. $(1, -1)$ &#9166; .

b) Risolvi il punto d) dell'esercizio visualizzando una tabella; inserisci nella prima colonna della tabella GEOGEBRA (colonna "x") i dati del Giorno e nella seconda colonna (la "y") i gradi di temperatura. 



### ESERCIZIO 6.2 - Dai punti alle coppie di coordinate

a) Scrivi le coppie di numeri interi  (coordinate) che individuano i punti in figura.

<img src="img\Coordinate-dei-Punti.png" alt="Coordinate-dei-Punti" style="zoom:20%;" />

b) Scrivi il sottoinsieme delle coppie precedenti che hanno entrambi i numeri negativi.

#### Laboratorio GEOGEBRA

a) Risolvi il punto b) dell'esercizio precedente con l'istruzione GEOGEBRA: 

$H=(-3,-3)$ &#9166; .



## UNITA' 7: Sostituzioni con i numeri interi

In matematica oltre alle espressioni con sole operazioni e numeri (espressioni numeriche) si usano anche espressioni in cui compaiono delle lettere, come ad esempio $a+1$, $b^2$,  $2 \cdot c + 1$, dette ***espressioni letterali***. Nelle espressioni letterali, una operazione non può essere eseguita se coinvolge delle lettere e quindi, prima di eseguire l'operazione, la lettera deve essere rimpiazzata da un numero. In altre parole, la lettera che compare in una espressione è utilizzata per **indicare la posizione di un numero** che, quando dobbiamo calcolare l'espressione, deve essere **sostituito** alla lettera stessa. In pratica è come se la lettera indicasse un "buco" nell'espressione, che dovrà essere riempito da un numero quando dobbiamo calcolare l'espressione.

La **sostituzione** è una operazione che consiste nel rimpiazzamento delle lettere con dei numeri tra parentesi tonde, come nell'esempio seguente, dove cosa sostituire è indicato in parentesi graffe:

 $2 \cdot c + 1, \{c = -4\} \longrightarrow 2 \cdot (-4) + 1 \longrightarrow -7$.

La sostituzione va fatta limitatamente alla <u>sola lettera</u> interessata, tutte le volte che la lettera compare nell'espressione, **tra parentesi tonde**. 

 $2 \cdot x + x^2, \{x = +2\} \longrightarrow 2 \cdot (+2) + (+2)^2 \longrightarrow 4+(4) \longrightarrow 4 + 4 \longrightarrow 8$.

 $2 \cdot x - y^2, \{x = -2, y = -3\} \longrightarrow 2 \cdot (-2) - (-3)^2 \longrightarrow -4 - (9) \longrightarrow -4-9 \longrightarrow -13$.

Poiché **ogni lettera sta per un numero**, che è comprensivo di segno, il segno davanti alle lettere indica, come nel caso dei segni davanti alle parentesi il prodotto del numero con $\pm 1$: ad esempio, l'espressione $1 -a$ contiene $3$ numeri, una somma algebrica ed un prodotto, come descritto nei due esempi seguenti.

$1 - a$ equivale a $1 \overset{{\downarrow}}{\phantom{,}} -1 \overset{\downarrow}{\cdot} a$

$1 + a$ equivale a $1 \overset{{\downarrow}}{\phantom{,}} +1 \overset{\downarrow}{\cdot} a$

Si può evitare di racchiudere il numero tra parentesi solo se si sta sostituendo un numero positivo e lo si sostituisce senza il segno "$+$", come nell'esempio seguente.

 $2 \cdot x + x^2, \{x = 2\} \longrightarrow 2 \cdot 2 + 2^2 \longrightarrow 4 + 4 \longrightarrow 8$.

Nel caso si volesse sostituire il numero positivo mantenendo il suo segno, si dovranno usare le parentesi.



### ESERCIZIO 7.1 - Sostituzioni di una e di due lettere

a) Scrivi le espressioni numeriche ottenute sostituendo alle lettere i numeri indicati tra parentesi graffe e poi calcola il loro valore.

1. $x^2,\ \{x=2\};$     $x^2,\ \{x=-2\};$     $-x^2,\ \{x=2\};$     $-x^2,\ \{x=-2\};$
2. $-2 \cdot x + x^2 + 1,\ \{x=2\}$;
3. $-2x + x^2 + 1,\ \{x=-2\}$.

b) Scrivi le espressioni numeriche ottenute sostituendo alle lettere i numeri indicati tra parentesi e poi calcola il loro valore (ogni sostituzione riguarda due lettere).

1. $3-a^{3}-2 \cdot b^{2}+a^{2}\text{·}(a-b),\ \{a=2,\ b=-2\}$  
2. $3 \cdot a \cdot b-5 \cdot a^{2}+3 \cdot a-1,\ \{a=-2,\ b=-8\}$  
3. ^*^  $(a+b) \cdot (a-b)+a \cdot b-a^{2},\ \{a=6,\ b=-3\}$  
4. ^*^  $(x^{2}+a) \cdot x-a \cdot (x-1):(x+1)+4 \cdot a,\ \{x=1,a=-9\}$

C) Scrivi le espressioni letterali ottenute sostituendo ai numeri interi le lettere indicate negli esercizi seguenti. Fai attenzione a non cambiare, con la sostituzione, le operazioni contenute nell'espressione. 

1. Sostituisci $x$ al numero intero $-2$ nelle espressioni $6 \cdot (4-2):2$ e $-4 +2 -2(4(-2)-(2-2))$;
2. Sostituisci $y$ al numero intero $+3$ nelle espressioni $2 \cdot 3 \cdot (4-3 \cdot 5):2$ e $-4 +3 -3(4(9 + 3)-(2^3-2))$

#### Laboratorio GEOGEBRA

Risolvi il punto a.2) dell'esercizio con le istruzioni GEOGEBRA seguenti (calcolatrice CAS):

1. $l = 3 \cdot a\cdot b - 5 \cdot a^2+3 \cdot a-1$&#9166;
2. $Sostituisci(l,\{a = -2, b = -8\})$&#9166;



### ESERCIZIO 7.2 - Sequenze di sostituzioni e tabelle

a) Scrivi le espressioni numeriche ottenute sostituendo alla lettera presente uno alla volta i numeri indicati tra le parentesi graffe e calcola il loro valore.

1. $2 \cdot a ,\,\,\ a \in \{-5, 5\};$
2. $a^2 ,\,\,\ a \in \{0, 1, -1, 2, -2\};$
3. $2 \cdot a + 1,\,\,\ a \in \{0, 1, -1, 2, -2\};$

#### Esempio di SOLUZIONE

Sostituzione del punto a.2: $\{0^2, 1^2, (-1)^2,2^2, (-2)^2\} \rightarrow 	\{0,1, 1, 4, 4\}$



b) Organizza le sostituzioni seguenti in tabelle, mettendo nella prima colonna i numeri da sostituire e nella seconda il valore dall'espressione sostituita.

1. $a^2 ,\,\,\ a \in \{0, 1, -1, 2, -2\};$
2. $-a + 1,\,\,\ a \in \{0, 1, -1, 2, -2\};$
3. $-2 \cdot a - 1,\,\,\ a \in \{0, 1, -1, 2, -2\};$

#### Esempio di SOLUZIONE

Sostituzioni del punto a.1) 
$$
\begin{array}{r|c}
a & a^2\\
\hline
0 & 0  \\
1 & 1  \\
-1 & 1  \\
2 & 4  \\
-2 & 4  \\
\end{array}
$$

#### Laboratorio GEOGEBRA

a) Risolvi il punto a.1 con le istruzioni GEOGEBRA seguenti (calcolatrice **CAS**):

1) $l = \{-5, 5\}$  &#9166;

2) $2 \cdot l \longrightarrow \{10, -10\}$

b) Risolvi il punto a.2 con le istruzioni GEOGEBRA seguenti (calcolatrice **CAS**):

1) $l = \{0, 1, -1, 2, -2\}$  &#9166;

2) $l^2 \longrightarrow \{0, 1, 1, 4, 4\}$.

b) Risolvi il punto b.1) con le istruzioni GEOGEBRA seguenti (calcolatrice **CAS**):

1. Inserisci l'espressione letterale, dagli un nome e la lettera da sostituire con l'istruzione seguente:

   $f(a) := a^2$  &#9166;

2. Seleziona "Tabella" e nella prima colonna inserisci i valori $0, 1, -1, 2, -2$;

3. Seleziona "Algebra" e dal menu di inserimento seleziona la voce "Tabella di Valori";

4. Nella tabella compaiono i numeri da sostituire ed i valori dell'espressione.

<img src="img\Tabella-Sostituzioni.png" alt="Tabella-Sostituzioni" style="zoom:80%;" />



### ESERCIZIO 7.3 - Dalle parole alle espressioni II

Traduci in espressioni le seguenti frasi indicando con la lettera ‘$x$’ il numero generico citato; calcola poi il loro valore, sostituendo alla lettera il numero assegnato.

a) Aggiungi ad un numero il suo triplo. [Sostituzione con $\{x=1\}$];

b) Sottrai da un numero la sua metà. [Sostituzione con $\{x=6\}$];

c) Moltiplica un numero per 4 e sottrai la sua terza parte sommata a 22. [Sostituzione con $\{x=9\}$];

d) Moltiplica un numero per 4, sottrai al prodotto un suo terzo e somma al risultato 12. [Sostituzione con $\{x=-9\}$];

e) Somma alla metà di un numero la sua quinta parte e sottrai il numero stesso diminuito di 6. [Sostituzione con $\{x=-20\}$];

f)^*^ Scrivi il doppio di un numero diminuito di uno sommato al triplo dello stesso numero al quadrato. [Sostituzione con $\{x=0\}$];

g)^*^ Scrivi due numeri consecutivi. [Sostituzione con $\{x=3\}$]. 

#### Esempio di SOLUZIONE

a) $x + 3 \cdot x;$      b) $x - x : 2;$      c) $4 \cdot x - (x : 3 + 22);$



### ESERCIZIO 7.4 - Ricerca di sostituzioni

a) Per ciascuna delle uguaglianze seguenti trova una coppia di numeri che sostituita ordinatamente alle lettere $a$ e $b$ rendono l'uguaglianza vera.

1. $a+b=5;$
2. $a-b=5;$
3. $a+b=2;$

b) Per ciascuna delle uguaglianze seguenti trova tre coppie di numeri che sostituite ordinatamente alle lettere $a$ e $b$ rendono l'uguaglianza vera.

1. $a+b=0;$
2. $b=a+1;$
3. $a=-b+2$.



### ESERCIZIO 7.5 - Dalle parole alle espressioni III

Essendo $a$ e $b$ due numeri interi, traduci in espressioni le seguenti frasi e calcola il valore delle espressioni sostituendo alle lettere i numeri assegnati.

a) Sottrai $b$ al triplo di $a$,  [Sostituzione con $\{a = 3, b = 2\}$];

b) Aggiungi il quadruplo di $b$ alla differenza tra il triplo di $a$ e $b$ , [Sostituzione con  $\{a = 3, b = 2\}$];

c)^*^ Dividi la somma di sette volte $a$ e il cubo di $b$ per la somma di $a$ e $b$,  [Sostituzione con $\{a = 3, b = 3\}$];

d)^*^ Moltiplica la somma del quadruplo di $a$ e del triplo di $b$ per la somma del doppio di $a$ e del triplo di $b$,  [Sostituzione con  $\{a = 3, b = 2\}$].

#### Esempio di SOLUZIONE

a) $3\cdot a - b;$

b) $3 \cdot a - b + 4 \cdot b;$

c) $(7 \cdot a + b^3) : (a + b);$



### ESERCIZIO 7.6 - Problemi con i numeri interi II

a) Un investitore ha comprato il lunedì 800 azioni ad un prezzo di 19 euro ciascuna. Durante la settimana c'è stato un giorno in cui il prezzo è salito di 2 euro ma durante tutti gli altri è sceso di un euro. Quale è il valore delle azioni il venerdì? Di quanto è variato il prezzo dall'inizio?

b) Alle 6 del pomeriggio la temperatura era di 5 gradi. Per le successive 4 ore la temperatura è scesa di 3 gradi l'ora. Che temperatura c'era alle 10 di sera?

c)^*^ Un abbonato paga per un contratto telefonico 20 euro al mese. Se una rata non è pagata entro la scadenza (15 del mese successivo), dovrà versare un interesse di mora di 2 euro per ogni mese di ritardo nel pagamento della rata. Calcola il debito/credito accumulato il 16 di ogni mese nei casi elencati di seguito e riportalo (con segno negativo se debito, positivo se credito) in una tabella di 3 colonne con, in ogni riga, la data del sedici del mese, il numero di sequenza del mese del pagamento e l'importo, come nell'esempio seguente.

#### ESEMPIO 1

L'abbonato non paga per due mesi consecutivi e poi salda tutto il debito entro il la scadenza del terzo mese 
$$
\begin{array}{c|c|c}
        Data & Mese & Debito \\
        \hline
        16/02 & 1 & -22  \\
        16/03 & 2 & -46  \\
        16/04 & 3 &   0  \\
        \end{array}
$$

1. L'abbonato non paga per 3 mesi, poi salda il debito entro la scadenza del quarto mese;
2. L'abbonato non paga per 3 mesi, poi salda il debito e contemporaneamente paga un mese in anticipo entro la scadenza del quarto mese;
3. L'abbonato non paga per 3 mesi, poi salda le prime 2 rate entro il quarto mese, paga regolarmente per altri 3 mesi e quindi salda il debito entro la scadenza dell'ottavo mese;
4. L'abbonato non paga nulla fino ad accumulare un debito vicino ai 200 euro. In questo caso quante righe ha la tabella?





## UNITA' 8: Potenze e loro proprietà

Le potenze hanno alcune "proprietà" quando sono moltiplicate o divise per altre potenze che hanno la stessa base o lo stesso esponente. Queste proprietà sono modalità alternative di calcolare il risultato delle moltiplicazioni o divisioni. Vediamo qualche esempio.

#### Prodotto di potenze con la stessa base

Per calcolare $3^2 \cdot 3^3$ possiamo calcolare $3^2 \longrightarrow 9$ e $3^3 \longrightarrow 27$ e poi moltiplicare tra di loro: $9 \cdot 27 \longrightarrow 243$, ma possiamo anche scrivere 

a) $(3 \cdot 3) \cdot (3 \cdot 3 \cdot 3)$;

b) $3 \cdot 3 \cdot 3 \cdot 3 \cdot 3$;

c) $3^{2+3}$;

d) $3^5 \longrightarrow 243$.

Se ne deduce che $3^2 \cdot 3^3 = 3^{2 + 3}$. 

Questo calcolo vale qualunque sia la base e gli esponenti, per cui chiamando con la lettera $a$ un numero generico base delle potenze e con $m$ ed $n$ due numeri come esponenti, abbiamo la proprietà:
$$
a^m \cdot a^n = a^{m + n}
$$
cioè "Il prodotto di due potenze di uguale base è una (sola) potenza che ha per base la stessa base e per esponente la somma degli esponenti".



#### Rapporto di potenze con la stessa base

Con il rapporto abbiamo una proprietà simile.
$$
a^m : a^n = a^{m - n}
$$
cioè "Il rapporto di due potenze di uguale base è una potenza che ha per base la stessa base e per esponente la differenza degli esponenti". Questo perchè:

a) $a^m = a^{m-n} \cdot a^n$; quindi dividendo entrambi i membri dell'uguaglianza per $a^n$: 

b) $a^m : a^n = a^{m-n} \cdot a^n:a^n \Rightarrow a^{m-n}$, per la proprietà di cancellazione della divisione.



#### Potenza di un prodotto

Per calcolare $(2 \cdot 3)^2$ possiamo procedere con $6^2 \longrightarrow 36$, ma possiamo anche scrivere: 

a) $(2 \cdot 3)^2$;

b) $2 \cdot 3 \cdot 2 \cdot 3$;

c) $2 \cdot 2 \cdot 3 \cdot 3$;

d) $2^2 \cdot 3^2$.

Ossia $(2 \cdot 3)^2 = 2^2 \cdot 3^3$. Questo ragionamento vale per qualunque potenza di un prodotto, per cui possiamo dire che
$$
(a \cdot b)^m = a^m \cdot b^m
$$
La regola si può esprimere mnemonicamente come: "La potenza di un prodotto è uguale al prodotto delle potenze".

Se la leggiamo da destra verso sinistra abbiamo una regola per il prodotto di due potenze con lo stesso esponente, che dice: "Il prodotto di due potenze con lo stesso esponente è uguale ad una potenza che ha lo stesso esponente e per base il prodotto delle basi".



#### Potenza di un rapporto

Un ragionamento analogo si può fare per la potenza di un rapporto, per cui
$$
(a:b)^n = a^n : b^n
$$
Anche qui, se la leggiamo da destra verso sinistra abbiamo una regola per il rapporto di due potenze con lo stesso esponente, che dice: "Il rapporto di due potenze con lo stesso esponente è uguale ad una potenza che ha lo stesso esponente e per base il rapporto delle basi".



#### Potenze di potenze

Per calcolare $(2^3)^2$ possiamo prima trovare $2^3 \longrightarrow 8$ e poi $(8)^2 \longrightarrow 64$, ma possiamo anche fare il ragionamento seguente:

a) $(2^3)^2$

b) $(2^3) \cdot (2^3)$;

c) $2^{3 +3}$;      per la regola del prodotto di potenze

d) $2^{3 \cdot 2}$

$2^{3 \cdot 2}$ è uguale a $2^6$che è uguale a $64$. Questo ragionamento vale sempre, qualunque sia la base ed i due esponenti, per cui la regola è:
$$
(a^m)^n = a^{m \cdot n}
$$
che si legge: "la potenza di una potenza è uguale ad una potenza che ha per base la base e per esponente il prodotto degli esponenti".



### ESERCIZIO 8.1 - Calcolo di potenze

a) Calcolare le seguenti potenze di numeri interi.

1. $(-2)^3,$    $(-2)^4,$    $(+2)^5,$    $(-1)^4,$    $(-5)^0;$
2. $-1^7,$    $-1^6,$    $(-1)^6,$    $(-1)^7$.

b) Calcola il valore delle seguenti espressioni, applicando le proprietà delle potenze.

1. $(-6)^9:(-6)^3$;
2. $(-2)^2\cdot(-2)\cdot(-2)^4$;
3. $[(-6)^3]^2:(6)^5$;
4. ^*^  $[(-5)^4\cdot(4)^4] : (-20)^3$;
5. ^*^  $[(2)^3\cdot(5)^3]^2:(-10)^3$.



### ESERCIZIO 8.2 - Proprietà delle potenze

a) Applicando le proprietà delle potenze, calcola il valore delle seguenti espressioni.  

1. $2^{5}:2^{4} + 2·2^{2} - 2^{0};$  
2. $(3^{4} · 3^{3})^{4} : 3^{5} : (3^{3} )^{5};$  
3. ^*^  $2^{6} · 3^{6} : 6^{4} : 3^{2};$  

b) Applicando le proprietà, semplifica le espressioni seguenti.

1. $2^{4} · 2^{2}·2$
2. $(3^{4})^{2} · 3^{7}$
3. $2^{3} · 5^{3}$
4. $2^{4} · 3^{4};$   
5. $(7^{2} · 2^{2}) · 7^{2}$;
6. ^*^  $(4^{3})^{2} · 2^{6}$;
7. $6^{5} · 2^{5}$;
8. ^*^  $(4^{5})^{2}$.

c) Semplifica le espressioni seguenti applicando le proprietà delle potenze e calcola il loro valore.

1. $(6^{3}:6\text{·}6^{2})^{2}$;
2. $(2^{3})^{4}:4^{4}$;
3. $(4\text{·}3^{2})^{3}$;     [Suggerimento: sostituisci $4$ con $2^2$];
4. ^*^  $(6^{3}:6\text{·}6^{2})^{2}:(4\text{·}3^{2})^{3}$;
5. ^*^  $[(2^{3})^{4}:4^{4}+2^{0}\text{·}2^{2}];$

d) Semplifica le espressioni seguenti applicando le proprietà delle potenze e calcola il loro valore.

1. ^*^  $(6^{3}:6\text{·}6^{2})^{2}:(4\text{·}3^{2})^{3}-[(2^{3})^{4}:4^{4}+2^{0}\text{·}2^{2}]+3^{3}:3;$
2. ^*^  $\left\{ [(2^{4}-7\text{·}3+2)^{6}:(-3)^{2}]^{3}:(3)^{6}\right\} :[13-(16+6)]^{2}-4^{3}+7.$



### ESERCIZIO 8.3 - Espressioni con le potenze

a) Individua quanti e quali numeri interi ed operazioni contiene ciascuna delle espressioni seguenti e calcola il valore di ciascuna dei esse.

1. $\left[\left(2^{4}+2^{3}\right):\left(8^{2}:4^{2}\right)\right].$  

2. $\left[\left(2^{4}+2^{3}\right):\left(8^{2}:4^{2}\right)\right]+\left[3^{2}\cdot2^{2}:\left(6^{3}:6^{2}\right)\right]$;    $[R. 12];$  

3. ^*^  $\left\{ \left[\left(-6\right)^{3}\cdot\left(-3\right)^{3}\right]:18^{2}\right\} :\left(-18\right)\text{·}\left(-2\right)$.    $[R. 2];$  

b) Calcola il valore delle seguenti espressioni.

1. $-4(-3)^2-(-2)$;
2. $40:(-4)5$;
3. $-2^2-(-2)^2$;
4. $67-5[-1+(2-8)^2]$;
5. ^*^  $\left\{ 2^{4}:\left[3^{2}\cdot2^{2}-3\left(3^{3}:3\right)-2^{4}:2^{3}+2^{2}-3\right]+3\right\} ^{2}$;      $[R. +25]$
6. $(-20+3(-5)):(21-(-4)^2)$.



## UNITA' 9: Sostituzioni con espressioni intere

Oltre alle sostituzioni di lettere con numeri interi, è possibile sostituire a lettere di espressioni letterali delle intere espressioni composte da numeri interi come nel caso seguente:

a) $2 \cdot c + 1, \{c = 1-2 \cdot3 \}$

b) $2 \cdot (1-2 \cdot 3) + 1$

La sostituzione va fatta tra parentesi e l'espressione risultante, numerica, può essere calcolata come tutte le altre.



#### ESERCIZIO 9.1

a) Scrivi le espressioni numeriche ottenute sostituendo alle lettere le espressioni indicate tra parentesi graffe e poi calcola il loro valore.

1. $x^2,\ \{x=1 + 1\};$     $x^2,\ \{x=-4 + 2\};$
2. $-2 \cdot x + x^2 + 1,\ \{x=2 \cdot 3\}$;
3. $-2x + x^2 + 1,\ \{x=-2 \cdot 3 + 1\}$.

b) Scrivi le espressioni numeriche ottenute sostituendo alle lettere i numeri indicati tra parentesi e poi calcola il loro valore (ogni sostituzione riguarda due lettere).

1. $3-a^{3}-2 \cdot b^{2}+a^{2}\text{·}(a-b),\ \{a=2 + 3,\ b=-2 - 3\}$  
2. ^*^  $3 \cdot a \cdot b-5 \cdot a^{2}+3 \cdot a-1,\ \{a=2-4,\ b= 1-9\}$.



## ESERCIZI DA RICORDARE

#### UNITA'4 - Prodotto e quoziente tra numeri interi: 4.1 a3, b1

#### UNITA'5 - Espressioni tra numeri interi: 5.1 a2, 5.2 b1, b2, c4, c6

#### UNITA'7 - Sostituzioni con i numeri interi: 7.1 a2, b2

#### UNITA'8 - Potenze e loro proprietà: 8.1 b2, b3, 8.3 b2, b4

#### UNITA'9 - Sostituzioni con espressioni intere: 9.1 a2, a3
