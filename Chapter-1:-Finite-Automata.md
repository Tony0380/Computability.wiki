<h3> Let's Define M = (Q, Σ, δ, q₀, F) </h3>

<p>
What is M? M is a Finite Automata, It is a computational model useful for recognizing a certain category of languages
<br><br>

What is it made of?
<br>
Q = The set of states present in the automata
<br>
Σ = The set of symbols present in the automata
<br>
δ = The set of transition functions is structured as follows

* δ : Q × Σ ➔ Q

q₀ = The initial state of the automata, please note that: q₀ ∈ Q
<br>
F = The set of final states, also called acceptance states present in the automata, please note that: F ⊆ Q
<br>
<br>

The class of languages that can be recognized by this type of automata is called **"Regular Languages"**

***

<h3> NON-DETERMINISM </h3>

What if there were two such transitions:
* δ₁ : q0 × 1 ➔ q1
* δ₁ : q0 × 1 ➔ q0

The automata is faced with a choice on the computation to be performed, we are faced with a form of **NON-determinism**

Non-determinism is a generalization of a simpler concept, which is determinism, so every deterministic finite automata is automatically a non-deterministic finite automata

The difference between a deterministic finite automata, referred to by the acronym **DFA**, and a non-deterministic finite automata, referred to by the acronym **NFA**, is as follows:
* Each state of a DFA always has exactly one outgoing transition arc for each alphabet symbol
* In a DFA, the labels on the transition arcs are symbols of the alphabet, in an NFA you can find transition arcs with elements of the alphabet or **ɛ**


_ɛ is a symbol that indicates that a string symbol is not being consumed to perform the transition, in the application you can use it with "$"_

How does a non-deterministic automaton compute?

In the presence of one or more directions to be taken to continue the computation, the machine takes them all in **parallel**, at the end, if in **at least one** computation it has reached a final state, the string can be said to be accepted