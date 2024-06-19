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


La differenza tra un automa a stati finiti deterministico, detto **DFA**, E un automa a stati finiti non-determistico, detto **NFA** è quanto segue:

* Ogni stato del DFA ha sempre un solo arco di transizione uscente per ogni ogni simbolo dell'alfabeto
* In un DFA, ogni arco di transizione prevede un'etichetta che sia un simbolo dell'alfabeto, in un NFA si posso trovare archi di transizioni con elementi dell'alfabeto oppure **ɛ**


_ɛ è un simbolo che indica che nessun simbolo della stringa sta essendo consumato per compiere la transizione, nell'applicazione lo useremo con "$"_

Quando una stringa è accettata da un NFA?
In presenza di una o più direzione da intraprendere per continuare la computazione, la macchina effettua una computazione in **parallelo** delle possibili scelte, alla fine, se **almeno una** computazione raggiunge uno stato finale, la stringa si può definire accettata.