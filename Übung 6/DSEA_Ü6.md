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
    border: 1px solid black;
  }

  code {
    background: #eeeeeeff 2px;
    padding: 2px 2px 2px 2px;
    border-radius: 6px
  }

  body {
    background: #ffffffff;
    color: #000000ff;
    font-size: 15px;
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

.daten-tabelle {
  width: auto;
  border-collapse: collapse; /* Rahmen zusammenfügen */
  font-family: system-ui, sans-serif;
}

.daten-tabelle caption {
  caption-side: top;
  font-weight: bold;
  margin-bottom: 0.5rem;
  text-align: left;
}

.daten-tabelle th,
.daten-tabelle td {
  padding: 0.75rem 1rem;
  border-bottom: 1px solid #d0d7de;
  text-align: left;
}

.daten-tabelle th {
  background-color: #f6f8fa;
  font-weight: 600;
}

/* Zebrastreifen */
.daten-tabelle tbody tr:nth-child(even) {
  background-color: #fafbfc;
}

/* Hover-Effekt */
.daten-tabelle tbody tr:hover {
  background-color: #eef4ff;
}

/* Zahlen rechtsbündig ausrichten */
.daten-tabelle td:nth-child(2),
.daten-tabelle td:nth-child(3),
.daten-tabelle th:nth-child(2),
.daten-tabelle th:nth-child(3) {
  text-align: right;
}
</style>

# Aufgabe 1

![alt text](image.png)

## Wie berechnet man d. Ähnlichkeit 2er Teilmengen $A$ & $B$ ?

* Man berechnet es mit dem ```Jaccard-Index```
$$\rho(A,B) = \frac{\vert A \cap B \vert}{\vert A \cup B \vert}$$

* $\cap = Schnittmenge$ 
* $\cup = Vereinigungsmenge$ 

## a)

* Geg.:
  * $A =\{ 1,2,3\}$ 
  * $B =\{ 2,4 \}$ 
  * $C =\{ 1,2,4,5,6 \}$ 



$$\rho(A,B) = \frac{\vert A \cap B \vert}{\vert A \cup B \vert}$$
$$= \frac{\vert \{ 2 \} \vert}{\vert \{ 1,2,3,4 \}  \vert}$$
$$= \underline{\underline{\frac{1}{4}}}$$

<span style="display: block; border: solid 1px lightgrey; width: 100%;"></span>

$$\rho(A,C) = \frac{\vert A \cap C \vert}{\vert A \cup C \vert}$$
$$= \frac{\vert \{ 1,2 \} \vert}{\vert \{ 1,2,3,4,5,6 \}  \vert}$$
$$= \frac{2}{6}$$
$$= \underline{\underline{\frac{1}{3}}}$$

<span style="display: block; border: solid 1px lightgrey; width: 100%;"></span>

$$\rho(B,C) = \frac{\vert B \cap C \vert}{\vert B \cup C \vert}$$
$$= \frac{\vert \{ 2,4 \} \vert}{\vert \{ 1,2,4,5,6 \}  \vert}$$
$$= \underline{\underline{\frac{2}{5}}}$$


<span style="display: block; border: solid 1px lightgrey; width: 100%;"></span>


## b) 

![alt text](image-1.png)

### Signalwörter:

* <span class="a1">Arrays</span>:
  * Mengen haben keine Reihenfolge, liegen aber im Speicher als Array
  * Damit wir prüfen können, ob ein Elem. aus $B$ auch in $A$ vorkommt, brauchen wir eine Methode, um dieses schnell n.zusschauen = `Hashing`
    * Wenn wir jedes Elem. linear f. ganz $A$ n.schauen würden, dann $\mathcal{O}(n \times m)$
* <span class="a1">Worst Case</span>:
  * Wenn n. einer garantierten, deterministischen Worst-Case-Laufzeit f. d. Vergleichen/Suchen v. Elem. gefragt wird, ist d. Standard-Werkzeug **Sortieren** ($\mathcal{O}(n \log n)$) – weil es f. allgem. Elem. ohne Zufall keine schnellere untere Schranke als $\Omega(n \log n)$ gibt (Ü. 5)
* <span class="a1">Erwartet</span>:
  * Erwartet = <code style="color: rgb(255, 0, 191)">Randomisierung</code> steckt 100% im Algorithmus
    * `Quick-Sort` ($\mathcal{O}(n \log n)$)
    * `Hashing` ($\mathcal{O}(\log n)$ auf $\mathcal{O}(1)$ )




<details>
<summary class="n"><u><b>Wann denke ich an Hashing?</b></u></summary>

* Sobald dir in einer DSEA-Aufgabe diese drei Dinge gleichzeitig begegnen, klingelt ab sofort die Hashing-Glocke:
1) Du musst viele Elem. n.schlagen / Duplikate oder Schnittmengen zwischen zwei Listen finden.
2) Es wird keine Sortierung verlangt (du brauchst weder das Min. noch das Max. oder eine Reihenfolge – nur „ist Element $x$ drin: Ja oder Nein?“).
3) In der Aufgabe steht „erwartete Laufzeit“ (oder „erwartete worst-case Laufzeit“) & du willst schneller als $\mathcal{O}(n \log n)$ sein.
</details>


<details>
<summary class="n"><u><b>Was bedeutet deterministisch ?</b></u></summary>

* Es ist kein Zufall im Spiel
  * Wenn ich in einem `deterministischen Algorithmus` dieselbe Eingabe eingebe, führt er **bei jedem Durchlauf** ***exakt*** <span style="color: rgb(255, 0, 0) ">dieselben Schritte</span> in <span style="color: rgb(255, 0, 0) ">derselben Reihenfolge</span> aus & braucht immer ***exakt*** <span style="color: rgb(255, 0, 0) ">dieselbe Zeit</span>

* <code style="color: #ff0077">Deterministisch</code> (z. B. MergeSort): 
  * Algorithmus trifft $\forall$ Entscheidungen n. festen Regeln
    * keine Münzwürfe & keine zufällige Auswahl
      * Deshalb kann man eine garantierte Worst-Case-Laufzeit angeben, d. immer eingehalten wird, egal wie gemein die Eingabe aufgebaut ist.

* <code style="color: #ff0077">Randomisiert</code> (z. B. Hashing mit zufälliger Hashfunktion oder QuickSort mit zufälligem Pivot): 
  * Der Algorithmus nutzt Zufall. Deshalb spricht man hier $\lnot$ v. einer garantierten, sondern v. einer <span style="color: rgb(255, 0, 0) ">erwarteten Worst-Case-Laufzeit</span>
    * Im absoluten Pechfall (wenn d. Zufall extrem ungünstig fällt, z. B. $\forall$ Elem. im selben Hash-Bucket landen) könnte es länger dauern, aber im Durchschnitt (Erwartungswert) ist es f. jede denkbare Eingabe schnell.
</details>

D. 2 mögl. Algorithmen sind `Merge-Sort` & `Hashing`


## c)

![alt text](image-2.png)

<details>
<summary class="n"><u><b>Was bedeutet $\arg min$ ?</b></u></summary>

$(\arg \min)$ (Argument des Minimums) bezeichnet den Eingabewert   $(x)$, bei dem eine Funktion $(f(x))$ ihren kleinsten Wert erreicht
</details>

* $A = \{1, 2, 3\}$
  * $\pi(a = 1) = 6$
  * $\pi(a = 2) = 4$
  * $\pi(a = 3) = 2$
    * $MH(A) = 3$
* $B = \{2,4\}$
  * $\pi(a = 2) = 4$
  * $\pi(a = 4) = 1$
    * $MH(A) = 4$
* $C = \{1,2,4,5,6\}$
  * $\pi(a = 1) = 6$
  * $\pi(a = 2) = 4$
  * $\pi(a = 4) = 1$
  * $\pi(a = 5) = 5$
  * $\pi(a = 6) = 3$
    * $MH(A) = 4$

$X_{A,B} = 0$
$X_{A,C} = 0$
$X_{B,C} = 1$

## d) 

![alt text](image-3.png)































































































































































































































































































































































































































































































































































































































































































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