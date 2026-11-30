<style>
  details {
    margin-bottom: 7px  ;
    border: lightgrey 1px solid;
    padding: 8px
  }
  summary {
    font-size: 20px
  }
  img {
    width: auto;
    height: auto;
  }

  code {
    background: #eeeeeeff 2px;
    padding: 2px 2px 2px 2px;
    border-radius: 6px
  }

  body {
    background: #ffffffff;
    color: #000000ff;
  }

  h1 {
    font-weight: bold;
    text-decoration: underline;
  }

  h2 {
    font-weight: bold;
    text-decoration: underline;
  }

  h3 {
    font-weight: bold;
    text-decoration: underline;
  }
  
  /* Zielvorgabe für alle Blockquotes */
  blockquote {
    border-left: 5px solid #7cb459ff; /* Ein farbiger Strich links */
    padding-left: 20px;             /* Abstand zum Text */
    background-color: #edfbeaff;      /* Ein leichter Hintergrund */
    margin-left: 10px;              /* Die eigentliche Einrückung */
    color: #333;                    /* Textfarbe */
  }

  /* Optional: Wenn du das Aussehen der Liste im Blockquote verändern willst */
  blockquote ul {
    list-style-type: square;
  }


  ul li, ol li {
    margin-top: 20px; /* Gewünschten Abstand hier anpassen */
  }

  .a1 {
    font-weight: bold;
    text-decoration: underline;
  }

  .mermaid {
    background: white;
    padding: 30px;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0,0,0,0.05);
  }

  .r {
    background: #b7e99bff
  }

  .f {
    background: #e99b9bff
  }
  .n {
    background: #9bb5e9ff
  }
  .w{
    background: #ff0090ff
  }
</style>


# Allgemein

## Gaußsche Summenformel:

<details>
<summary class="n"><u><b>Wie lautet d. Gaußsche Summenformel ?</b></u></summary>

  * $\boxed{\binom{n+1}{k} \text{ oder} \approx \binom{n}{k}}$
    
    * __Genauer__:
      * $\binom{n}{k} = \frac{n!}{k! \cdot (n - k)!}$
  

    <details>
    <summary class="n"><u><b>Was ist ein Binom ?</b></u></summary>
      
    * $\binom{n}{k}$
      * n = Gesamtzahl d. Elem.
      * k = Paarung
    </details>
</details>
  





# Asymptotik (O-Notation)

<details>
<summary class="n"><u><b>Was sind die Schritte zur Ordnung von asymptotischen Wachstums ?</b></u></summary>

  1) __<u>$\forall$ Funk. vereinf.</u>__
  2) __<u>Jede Funktion in eine feinere Klasse einordnen(Tabelle)</u>__

  <table>
  <thead>
    <tr>
      <th align="left">Klasse</th>
      <th align="left">Funktionen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>konstant</td>
      <td>?</td>
    </tr>
    <tr>
      <td>log n</td>
      <td>?</td>
    </tr>
    <tr>
      <td>n<sup>1</sup></td>
      <td>?</td>
    </tr>
    <tr>
      <td>n<sup>1</sup> &middot; log n</td>
      <td>?</td>
    </tr>
    <tr>
      <td>n<sup>3/2</sup></td>
      <td>?</td>
    </tr>
    <tr>
      <td>c<sup>n</sup></td>
      <td>?</td>
    </tr>
  </tbody>
</table>

  3) __<u>V. oben n- unten lesen = richtige Reihenfolge</u>__
  4) __<u>Nur benachbarte Funktionen per Grenzwert absichern, also $\lim \frac{f}{g}$</u>__
     * <b><span style="color: #5b34eb">Grenzwert-Kriterium</span></b>
     * __Nenner__: D. Funktion, die ich denke, dass langsamer ist
        * Wenn **Ergebnis** $= 0$, dann <span style="color: red">echt langsamer</span>: ≺
</details>


<details>
<summary class="n"><u><b>Wie bestimmt man im Allgemeinen d. Laufzeit eines Codes ?</b></u></summary>

1) __<u>Konstante Operationen/Basisoperationen feststellen ($\mathcal{O}(1)$)</u>__
    * jede Zeile anschauen & zählt elem. Aktionen:
      * **Zuw.** (=)
      * __Rechenop.__ (+, -)
      * __Vgl.__ (<, <=)
2) __<u>Schleifenhierarchie & Durchläufe bestimmen (von innen nach außen)</u>__:
    * __<u>Außerhalb d. Schleifen</u>__:
      * Wie viele Zeilen laufen 1 $\times$ (Bsp.: Startwertw., return)
      * __<u>Innere Schleifen</u>__:
        * Wie oft läuft d. <code style="color: #ff6a00ff">innerste Schleife</code> in Abhängigkeit d. **äußeren Zähler**?
      * __<u>Äußere Schleifen</u>__:
        * Wie oft werden d. Schleifen __insgesamt__ durchlaufen (z.B.: als Summenformel aufgestellt)?
3) __<u>Multiplikation von Durchläufen $\times$ Operationen</u>__:
    * Für jede Ebene rechnet man: $\text{Anzahl d. Schleifendurchläufe} \times \text{Operationen in dieser Ebene}$. 
4) __<u>Man addiert alle Ebenen zusammen.</u>__:
    * Man addiert alle Ebenen zsm.
5) __<u>Fallunterscheidung (Best Case vs. Worst Case)</u>__: 
    * Man prüft, ob bedingte Verzw. (if/else) vorhanden sind, d. d. Anzahl d. Operationen abhängig v. d. Eingabe schwanken lassen
</details>




























# Landau Symbole

<details>
<summary class="n"><u><b></b></u></summary>

  <details>
  <summary class="n"><u><b>Was sind d, Landau Symbole ?</b></u></summary>

  1) $\mathcal{O}$
     * __<u>Def.</u>__: $\mathcal{O}(T) = \{f: \mathbb{N} \to \mathbb{N} | \exists c, n_0 \in \mathbb{N} \text{ so dass } \color{#ff0037} f(n)  \color{#001eff} \le \color{#ff0037} c \cdot T(n) \color{#000000} \text{ für } \forall n \ge n_0 \}$
       * D. ist d. <span style="color: rgb(255, 0, 0) ">obere Grenze</span> 

  2) $\Omega$
     * __<u>Def.</u>__: $\Omega(T) = \{f: \mathbb{N} \to \mathbb{N} | \exists c, n_0 \in \mathbb{N} \text{ so dass } \color{#ff0037} f(n) \color{#001eff} \ge \color{#ff0037}c \cdot T(n) \color{#000000} \text{ für } \forall n  \le  n_0 \}$
       * D. ist d. <span style="color: rgb(255, 0, 0) ">untere Grenze</span>

  3) $\Theta$
     * $\Theta(n) = \mathcal{O}(n) \cap \Omega(n)$
       * D. ist d. <span style="color: rgb(255, 0, 0) ">Bereich zw.</span> d. obere & d. unteren Grenze
  </details>
</details>




# Divide and Conquer

1) Merge-Sort für das Sortieren
1) Karatsuba-Multiplikation
1) Diskrete Fouriertransformation
1) Master- Theorem

<details>
<summary class="n"><u><b>Wie funktioniert d. Divide and Conquer Methode ?</b></u></summary>

![alt text](image-1.png)

* Werden dann zusammengebaut: rekusiv

</details>


<details>
<summary class="n"><u><b>Wie funktioniert das Merge-Sort allgem. ?</b></u></summary>

<details>
<summary class="n"><u><b>Was wird geg.?</b></u></summary>

* unsort. Liste
</details>

* wenn $A$ nur aus einem Elem. besteht $\underrightarrow{\ \ \ \ \textcolor{#83b7ea}{\text{return}}\ \ \ \ }$ A




</details>



























# Rekursionsgleichung

<details>
<summary class="n"><u><b>Wie lautet das Master-Theorem ?</b></u></summary>

$$T(n) \le a \cdot T\left(\left\lceil\frac{n}{b}\right\rceil\right) + c \cdot n^\alpha$$

* man kann es sofort ablesen: $T(n) = 1 \cdot T\left(\frac{n}{2}\right) + \Theta(1)$
  * $a = 1$  (ein rekursiver Aufruf)
  * $b = 2$ (Problemgröße wird halbiert $\to n/2$)
  * $c \cdot n^\alpha = \Theta(1) = \Theta(n^0) \implies \alpha = 0$


<details>
<summary class="n"><u><b>Was sind die 3. Fälle ?</b></u></summary>

* $\alpha < \log_b(a)$: Die Blätter dominieren $\implies T(n) \in \Theta(n^{\log_b(a)})$
* $\alpha = \log_b(a)$: Beide Ebenen halten sich die Waage $\implies T(n) \in \Theta(n^\alpha \log(n))$
* $\alpha > \log_b(a)$: Die Wurzel / die lokalen Schritte dominieren $\implies T(n) \in \Theta(n^\alpha)$


* **<u>Beispiel</u>**:
  $$T(n) = 3 \cdot T\left(\frac{n}{2}\right) + \Theta(n)$$
* $a = 3$
* $b = 2$
* $\alpha= 1$

Wir vgl. $\alpha$ mit $\log_b(a)$:

* **<u>Nebenrechnung</u>**: $\log_2(3)$
  * **<u>Abschätzen</u>**: Wir haben $2$ & $4$ als nächste Potenzzahlen = $\{\log_2(4)= 2, \log_2{4} = 2\}$. Da die 3 genau dazwischen liegt, können wir sagen, dass $\log_2(3) \approx 1.5$ ist.

$$1 \lt \log_2(3)$$

Somit haben wir hier den **1. Fall**:
$$T(n) \in \Theta(n^{\log_b a})$$
$$ \Leftrightarrow T(n) \in \Theta(n^{\log_2(3)})$$
$$ \Leftrightarrow T(n) \in \Theta(n^{1.5})$$
</details>


<details>
<summary class="n"><u><b>Wie lauten d. andere Var. des Master-Theorems ?</b></u></summary>

$$T(n) \le a \cdot T\left(\left\lceil\frac{n}{b}\right\rceil + d\right) + c \cdot n^\alpha$$
* $d =$ additiver Zusatzaufwand

<details>
<summary class="n"><u><b>Wann taucht dieses auf ?</b></u></summary>

* D: taucht auf, wenn sich d. Problemgröße $\lnot$ exakt halbiert, sondern z. B. durch Übertragsbits noch eine kleine Konstante hinzukommt (wie bei <code style="color: #ff6a00ff">Karatsuba</code>)
* `Schranken` bleiben exakt dieselben wie beim normalen `Master-Theorem` 
</details>

$$T(n) \le a \cdot T\left(\left\lceil\frac{n}{b}\right\rceil\right) + f(x)$$

<details>
<summary class="n"><u><b>Was sind hier d. 3 Fälle ?</b></u></summary>

* $f(n) \in O(n^{\log_b a - \epsilon}) \implies T(n) \in O(n^{\log_b a})$ 
* $f(n) \in \Theta(n^{\log_b a}) \implies T(n) \in O(f(n) \cdot \log n)$ 
* $f(n) \in \Omega(n^{\log_b a + \epsilon}) \implies T(n) \in O(f(n))$
</details>
</details>

</details>








# Geometrische Reihe & arithmetische Reihe 

<details>
<summary class="n"><u><b>Wann verw. man d. geometrische Reihe ?</b></u></summary>

Wenn ein Algorithmus $\lnot$ streng teilt oder d. Master-Theorem $\lnot$ direkt anwendbar ist, summiert man d. Ebenen des Rekursionsbaums mit zwei klassischen Reihen auf: `Geometrische Reihe` & `arithmetische Reihe` 
</details>


<details>
<summary class="n"><u><b>Wie lautet d. geometrische Summenformel ? </b></u></summary>

$$\sum_{i=0}^k x^i \in \begin{cases} \Theta(1) & \text{für } x < 1 \\ \Theta(k) & \text{für } x = 1 \\ \Theta(x^k) & \text{für } x > 1 \end{cases}$$
</details>

<details>
<summary class="n"><u><b>Gaußsche Summenformel / Arithmetische Reihe ? </b></u></summary>

$$\sum_{i=1}^n i = \frac{n(n+1)}{2} \in \Theta(n^2)$$
</details>


















# Erwartungswert & Harmonische Reihe 

<details>
<summary class="n"><u><b>Wo kommen Erwartungswert & Harmonische Reihe vor ?</b></u></summary>

Bei <span style="color: rgb(255, 0, 0) ">randomisierten Algorithmen</span> (Randomized Quicksort, Skip-Lists, Hashing) wird d. Laufzeit ü. Wahrscheinlichkeiten bestimmt
</details>


<details>
<summary class="n"><u><b>Was ist d. Linearität des Erwartungswerts & Indikatoren ?</b></u></summary>

$$\mathbb{E}[X] = \sum_{1 \le i < j \le n} \mathbb{E}[X_{i,j}] = \sum_{1 \le i < j \le n} \Pr(X_{i,j} = 1)$$

Für `Quicksort` ist d. Wahrscheinlichkeit, dass d. Elem. an Rang $i$ und $j$ vgl. werden: $$\Pr(X_{i,j} = 1) = \frac{2}{j - i + 1}$$
</details>

<details>
<summary class="n"><u><b>Wann kommt d. harmonische Reihe ins Spiel ?</b></u></summary>

* Beim **Aufsummieren**

$$H_n = \sum_{k=1}^n \frac{1}{k} \le 1 + \ln n \in \Theta(\log n)$$

Daraus ergibt sich für Randomized Quicksort: 

$$\mathbb{E}[X] = \sum_{i=1}^n \sum_{k=1}^{n-i} \frac{2}{k+1} \le 2n \cdot (1 + \ln n) \in \mathbf{\Theta(n \log n)}$$
</details>











# Greedy Algorithmus

https://youtu.be/EOTWELxHY9E


<details>
<summary class="n"><u><b>Was ist d. <span style="color: rgb(255, 0, 0) ">Huffman-Codierung: Average Bit Length ?</span></b></u></summary>

* Beim `Greedy-Algorithmus zur Huffman-Kompression` berechnet man d. durchschnittl. <code style="color: rgb(193, 41, 231)">Codewortlänge (ABL = Average Bit Length)</code>

<details>
<summary class="n"><u><b>Wie lautet d. Formel ?</b></u></summary>

$$ABL(T) = \sum_{k \in S} f_k \cdot \text{depth}_T(k)$$
* $f_k$ = Häufigkeit des Zeichens $k$
* $\text{depth}_T(k)$ = Tiefe im Huffman-Baum

* Verschmilzt man d. beiden seltensten Zeichen $u$ & $v$ zu einem Knoten $\omega$, gilt d. handl. Rekursionsformel: $$ABL(T) = ABL(T_{u,v}) + f_u + f_v$$
</details>
</details>








<details>
<summary class="n"><u><b></b></u></summary>
</details>
































Master-Theorem: $T(n) = a*T(n/b) + c*n^{\alpha}$
* $a = 1$ (Wir verfolgen nur ein Teilproblem)
* $b = 2$ (Wir halbieren unseren Problem)
* $\alpha  = 0$ (Weil Aufwand rekursiv konstant ist)

Jetzt müssen wir bestimmen, um welchen Fall es sich handelt.

$\log_b(a) = \log_2(1) = 0$

$0 = 0$

Somit haben wir Fall 2: $T(n) \le \Omega(n^{\alpha} \cdot \log(n)) \Leftrightarrow T(n) \le \Omega(\log(n))$


































































































































































































<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script type="text/javascript" async
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js">
</script>