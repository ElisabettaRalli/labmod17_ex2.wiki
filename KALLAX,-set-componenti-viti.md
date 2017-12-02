![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/ref/Componenti%20Kallax.PNG)
## **Componente 104321, 104322**
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/ref/Vite%201.JPG)
* #### Si crea una Molla (_Spring_) dal menù _Object Type_ -> _Dynamic Object_
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2001.PNG)
* #### Si regolano i parametri _Height_, _Diameter_, _Turns_, _Seg/Turns_ a seconda delle nostre esigenze. Se, per esempio, dobbiamo realizzare una vite che abbia un foro esagonale, si decide di segnare 6 sul parametro _Seg/Turns_. Inoltre, il parametro _Diameter_ nella casella _Round Wire_ deve essere 1 e _Slides_ 4, affinché la nostra molla abbia una sezione quadrata.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2002.PNG)
* #### A questo punto si eliminano (Canc.) i bordi interni della figura generata: _Edit Poly_ -> _Border_.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2003.PNG)
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2004.PNG)
#### Fino ad ottenere una figura piana, modificando poi il colore, affinché sia il più neutro possibile (grigio chiaro).
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2005.PNG)
* #### Adesso ci occupiamo di realizzare il corpo della molla. Connettiamo la prima faccia superiore della molla con quella subito sotto: _Edit Poly_ -> _Edges_ e si selezionano i lati più vicini delle due facce.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2006.PNG)
* #### Con il comando _Bridge_ creiamo la faccia congiungente i due spigoli. Ripetiamo il medesimo passaggio anche per la prima faccia inferiore.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2007.PNG)
* #### Selezioniamo il bordo inferiore delle facce a partire dalla prima: _Edit Poly_ -> _Border_
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2008.PNG)
* #### Deselezioniamo gli spigoli più interni delle facce che si sono venute a creare con il comando _Bridge_.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2009.PNG)
* #### Selezioniamo il comando _Bridge_. in modo da chiudere tutti gli altri "fori". Dal menù _Edit Poly_ selezioniamo _Faces_: si evidenzieranno automaticamente le facce che si sono create con il comando _Bridge_.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2010.PNG)
* #### Dal menù _Edit Poly_ selezioniamo _Element_ (cubetto) e con _Ctrl_ attivo selezioniamo l'oggetto. Clicchiamo poi sul comando _Flip_.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2011.PNG)
* #### Dal menù _Edit Poly_ selezioniamo _Faces_. A questo punto andiamo nel menù _Modify Selection_ e selezioniamo _Step Mode_: sulla schermata di lavoro apparirà la scritta "_Step Mode: On_". A partire dalla cima della molla si seleziona la seconda faccia della seconda riga. 
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2012.PNG)
#### Ripetere, con _Ctrl_ attivo, lo stesso per la faccia speculare inferiore.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2013.PNG)
* #### Dal menù di _Edit Poly_ si seleziona il comando _Bevel_, nello specifico il rettangolino alla sua destra che ci permetterà di modificare importanti parametri. Per esempio, nella prima icona indicare "_Local Normal_": le altre due icone a piacimento.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2014.PNG)
* #### Dal menù _Edit Poly_ selezionare _Border_. Selezioniamo il bordo superiore e con il comando _Allign_ facciamo in modo che i bordi siano allineati lungo l'asse z.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2015.PNG)
* #### Nella maggior parte dei casi risulterà che 2 vertici non combacino perfettamente. Allora, con l'_Edit Poly_ selezionato sui _Vertex_, si selezionano i vertici in questione e, successivamente, si clicca sul comando _Collapse_. Si noterà che i vertici si saranno leggermente avvicinati. Si ripete questo piccolo procedimento fino a che questi ultimi non si trovino nella medesima posizione. E' importante che i vertici si trovino nello stesso punto per poter procedere con la modellazione.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%2016.PNG)
* #### Si ripete il procedimento anche per il bordo inferiore. Una volta fatto questo si selezioniamo i vertici superiori della molla e, con il comando _Cap Holes_, si chiude la figura generando una nuova faccia, che ci servirà modellare la parte superiore della vite. Stessa cosa si fa anche nella parte inferiore.

## Parte superiore della Vite 104321, 104322.
#### Essa è suddivisa in 3 sottoparti.
* #### Prima sottoparte: dal menù _Edit Poly_ si seleziona _Faces_: si clicca sulla faccia superiore della molla. Con il comando _Extrude_ si estrude la faccia selezionata, generando un secondo blocco non troppo alto.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20104321%2001.PNG)
* #### Dal menù _Edit Poly_ si seleziona _Vertex_: si evidenziano i vertici superiori di questa nuovo solido. Li modifichiamo con il comando _Scale_ in modo da ottenere un prisma a base esagonale rovesciato (la base maggiore deve essere quella superiore).
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20104321%2002.PNG)
* #### Seconda sottoparte: da questo nuovo solido ne creiamo un altro, con lo stesso procedimento. L'altezza di quest'ultimo deve essere molto più grande del precedente.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20104321%2003.PNG)
* #### Terza sottoparte: generiamo l'ultimo solido, il quarto con lo stesso metodo.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20104321%2004.PNG)
* #### Scaliamo di nuovo, in modo che la base maggiore del prisma sia molto più grande di quella minore.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20104321%2005.PNG)
* #### Dal menù _Edit Poly_ selezioniamo _Faces_: clicchiamo sulla faccia superiore di questo nuovo solido e, con il comando _Inset_, generiamo una seconda faccia esagonale che avrà lo stesso centro della più grande.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20104321%2006.PNG)
* #### Con il comando _Extrude_ estrudiamo la faccia in modo da generare il foro esagonale.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20104321%2007.PNG)
* #### Dal menù _Edit Poly_ si seleziona _Edges_. Si evidenziano i lati che compongono il foro esagonale. Dal menù _Edit Edges_ (casella a destra) si modifica il valore _Crease_ da 0 a 1,0.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20104321%2008.PNG)
* #### A questo punto possiamo applicare il _Turbosmooth_, con una iterazione pari a 2.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20104321%2009.PNG)
#### Modello terminato senza gli _Edges_.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20104321%2010.PNG)

## **Componente 101372**
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/ref/Vite%203.PNG)
* #### Dal menù _Object Type_ selezioniamo _Cylinder_ e realizziamo un cilindro che abbia raggio e altezza a piacere (ma che sia abbastanza affidabile alla realtà). Per quanto riguarda le _Slides_ segniamo 10, che corrisponde al numero di incavi della vite.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2001.PNG)
* #### _Edit Poly_ -> _Vertex_: selezioniamo i vertici superiori del cilindro e, con il comando Scale, scaliamo affinché si ottenga un solido che abbia la base maggiore sulla parte superiore.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2002.PNG)
* #### _Edit Poly_ -> _Faces_: selezioniamo la faccia superiore e, con il comando _Extrude_, la estrudiamo ad un'altezza proporzionale con quella reale.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2003.PNG)
* #### Si ripete nuovamente il passaggio per generare un altro solido, che sarà uguale, in altezza e larghezza, al primo generato.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/VIte%20101372%2004.PNG)
* #### _Edit Poly_ -> _Vertex_: selezioniamo i vertici superiori di questo nuovo solido e, con il comando _Scale_, scaliamo affinché si ottenga un solido che abbia la base minore sulla parte superiore. In pratica, il risultato sarà come il primo prisma generato ma specchiato.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2005.PNG)
* #### _Edit Poly_ -> _Faces_: selezioniamo, uno sì e uno no, le facce verticali centrali della vite.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2006.PNG)
* #### Con il comando _Bevel_ realizziamo gli incavi della vite, regolando i parametri a piacere.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2007.PNG)
* #### _Edit Poly_ -> _Edges_: selezioniamo, un blocco alla volta, i lati corrispondenti a questi nuovi "fori".
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2008.PNG)
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2009.PNG)
* #### Dal menù _Edit Edges_ cambiare il valore _Crease_ da 0 a 1,0. Ripetere questo procedimento per tutti gli altri fori.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2010.png)
* #### Ripetere il passaggio anche per gli _Edges_ corrispondenti alla base maggiore del primo cilindro generato e per gli _Edges_ corrispondenti alla base minore dell'ultimo cilindro generato.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2011.PNG)
* #### Ripetere il passaggio anche per gli _Edges_ conclusivi dei cilindri.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2012.PNG)
* #### Applichiamo adesso il _Turbosmooth_: il cambio di parametro di _Crease_ ci ha permesso di non modificare la forma dei fori. L'_Iterations_ si sceglie a piacere.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2013.PNG)
#### Vite 101372 conclusa.
![](https://github.com/ElisabettaRalli/labmod17_ex2/blob/master/img/tutorial/Vite%20101372%2014.PNG)