<h3> Definiamo M = (Q, Σ, δ, q₀, F) </h3>

<p>
Cos'è M? M è un automa a stati finiti, un modello computazionale in grado di riconoscere una certa categoria di linguaggi.
<br><br>

Da cosa è composto M?
<br>
Q = L'insieme degli stati dell'Automa
<br>
Σ = L'insieme dei simboli presenti nell'Automa (Anche detto alfabeto di Macchina)
<br>
δ = L'insieme delle funzioni di transizione, descritte così:

* δ : Q × Σ ➔ Q

q₀ = Lo stato iniziale dell'automa, nota bene: q₀ ∈ Q
<br>
F = L'insieme di stati finali dell'automa, nota bene: F ⊆ Q
<br>
<br>

La classe di linguaggi in grado di essere riconosciuta da questo automa è chiamata **"Linguaggi Regolari"**

***

<h3> NON-DETERMINISMO </h3>

Cosa succederebbe se avessimo due transizioni di questo tipo:
* δ₁ : q0 × 1 ➔ q1
* δ₂ : q0 × 1 ➔ q0

L'automa è si trova di fronte ad una scelta di computazione da percorrere, ci troviamo davanti ad una forma di **NON-determinismo**

Il non-determinismo è una generazione di un concetto più semplice, quale il determinismo, quindi ogni automa a stati finiti deterministico è automaticamente un automa a stati finiti non-deterministico


La differenza tra un automa a stati finiti deterministico, detto **DFA**, E un automa a stati finiti non-deterministico, detto **NFA** è quanto segue:

* Ogni stato del DFA ha sempre un solo arco di transizione uscente per ogni ogni simbolo dell'alfabeto
* In un DFA, ogni arco di transizione prevede un'etichetta che sia un simbolo dell'alfabeto, in un NFA si posso trovare archi di transizioni con elementi dell'alfabeto oppure **ɛ**


_ɛ è un simbolo che indica che nessun simbolo della stringa sta essendo consumato per compiere la transizione, nell'applicazione lo useremo con "$"_

Quando una stringa è accettata da un NFA?
In presenza di una o più direzione da intraprendere per continuare la computazione, la macchina effettua una computazione in **parallelo** delle possibili scelte, alla fine, se **almeno una** computazione raggiunge uno stato finale, la stringa si può definire accettata.

**Per ogni NFA esiste un DFA equivalente**

Cosa significa?
Se un linguaggio è riconosciuto da un NFA, allora dobbiamo stabilire l'esistenza di un DFA che lo riconosce.
Questo può essere dimostrato tramite l'esistenza di una trasformazione da NFA a un DFA equivalente.

Se _k_ è il numero degli stati di un NFA,esso ha 2ᵏ sottoinsiemi di stati, ogni sottoinsieme corrisponde a una delle possibilità che il DFA deve ricordare, quindi il DFA che simula l'NFA avrà 2ᵏ stati.

**DIMOSTRAZIONE:**
Sia N = (Q, Σ, δ, q₀,F) l'NFA che riconosce un linguaggio A
Costruiamo M = ( Q', Σ, δ',q₀', F') DFA che riconosce il linguaggio A.
Consideriamo il caso più semplice, dove N non ha ɛ-archi.

1. _Q' = P(Q)_.
Ogni stato di M è un insieme di stati di N. Ricorda che P(Q) è l'insieme delle parti di Q.
2. Per _R ∈ Q_' e _a ∈ Σ_ sia _δ'(R,a)_ = {q ∈ Q | q ∈ δ(r,a) per qualche r ∈ R}. Se R è uno stato di M, esso è anche un insieme di stati N. Quando M legge un simbolo a nello stato R, mostra dove a porta ogni stato in R. Poiché da ogni stato si può andare in un insieme di stati, prendiamo l'unione di tutti questi insieme.
3. q₀' = {q₀}. M inizia nello stato corrispondente alla collezione che contiene solo lo stato iniziale di N
4. F' = {R ∈ Q' | R contiene uno stato accettante di N}

Ora consideriamo gli ɛ-archi, definiamo E(R) come segue

E(R) = {q|q può essere raggiunto da R attraverso 0 o più ɛ-archi}

