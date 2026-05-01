# Suites numériques — Exercices 4, 5 et 10

---

## Exercice 4

### Énoncé

Soit la suite $(u_n)$ définie par :

```math
u_0 = 10, \quad u_{n+1} = \frac{2}{3}u_n + 1
```

1. Calculer $u_1$, $u_2$ et $u_3$.
2. Soit $(v_n)$ la suite définie par $v_n = u_n - 3$. Calculer $v_0$, $v_1$, $v_2$ et $v_3$.
3. Déterminer la nature de la suite $(v_n)$ et préciser ses éléments caractéristiques.
4. Exprimer $v_n$ en fonction de $n$, puis $u_n$ en fonction de $n$.
5. Calculer $S_n = v_0 + v_1 + \ldots + v_n$ et en déduire $S'_n = u_0 + u_1 + \ldots + u_n$.

---

### Correction

#### Question 1 — Calcul de $u_1$, $u_2$, $u_3$

```math
u_1 = \frac{2}{3} \times 10 + 1 = \frac{20}{3} + 1 = \frac{23}{3}
```

```math
u_2 = \frac{2}{3} \times \frac{23}{3} + 1 = \frac{46}{9} + 1 = \frac{55}{9}
```

```math
u_3 = \frac{2}{3} \times \frac{55}{9} + 1 = \frac{110}{27} + 1 = \frac{137}{27}
```

#### Question 2 — Calcul de $v_0$, $v_1$, $v_2$, $v_3$

Avec $v_n = u_n - 3$ :

```math
v_0 = 10 - 3 = 7, \quad v_1 = \frac{23}{3} - 3 = \frac{14}{3}, \quad v_2 = \frac{55}{9} - 3 = \frac{28}{9}, \quad v_3 = \frac{137}{27} - 3 = \frac{56}{27}
```

#### Question 3 — Nature de $(v_n)$

On calcule le rapport $\dfrac{v_{n+1}}{v_n}$ :

```math
v_{n+1} = u_{n+1} - 3 = \frac{2}{3}u_n + 1 - 3 = \frac{2}{3}u_n - 2 = \frac{2}{3}u_n - \frac{2}{3} \times 3 = \frac{2}{3}(u_n - 3) = \frac{2}{3}v_n
```

Le rapport est constant : $(v_n)$ est une **suite géométrique** de raison $q = \dfrac{2}{3}$ et de premier terme $v_0 = 7$.

On vérifie : $\dfrac{v_1}{v_0} = \dfrac{14/3}{7} = \dfrac{2}{3}$ ✓

#### Question 4 — Expression de $v_n$ puis $u_n$

```math
v_n = v_0 \cdot q^n = 7 \times \left(\frac{2}{3}\right)^n
```

Comme $v_n = u_n - 3$ :

```math
u_n = v_n + 3 = 7 \times \left(\frac{2}{3}\right)^n + 3
```

#### Question 5 — Calcul de $S_n$ et $S'_n$

$(v_n)$ est géométrique de raison $q = \dfrac{2}{3} \neq 1$ :

```math
S_n = v_0 \cdot \frac{1 - q^{n+1}}{1 - q} = 7 \times \frac{1 - \left(\frac{2}{3}\right)^{n+1}}{1 - \frac{2}{3}} = 7 \times \frac{1 - \left(\frac{2}{3}\right)^{n+1}}{\frac{1}{3}} = 21\left(1 - \left(\frac{2}{3}\right)^{n+1}\right)
```

Pour $S'_n$ :

```math
S'_n = \sum_{k=0}^{n} u_k = \sum_{k=0}^{n}(v_k + 3) = S_n + 3(n+1)
```

```math
S'_n = 21\left(1 - \left(\frac{2}{3}\right)^{n+1}\right) + 3(n+1)
```

---

## Exercice 5

### Énoncé

$(u_n)$ est la suite définie par $u_0 = 0$ et la relation de récurrence :

```math
u_{n+1} = \frac{2u_n + 3}{u_n + 4} \quad \text{pour tout entier naturel } n
```

On définit la suite $(v_n)$ par :

```math
v_n = \frac{u_n - 1}{u_n + 3} \quad \text{pour tout entier naturel } n
```

1. Calculer $u_1$, $u_2$ et $u_3$.
2. Montrer que $(v_n)$ est une suite géométrique dont on précisera le premier terme et la raison.
3. Exprimer $v_n$ en fonction de $n$.
4. En déduire $u_n$ en fonction de $n$.

---

### Correction

#### Question 1 — Calcul de $u_1$, $u_2$, $u_3$

```math
u_1 = \frac{2 \times 0 + 3}{0 + 4} = \frac{3}{4}
```

```math
u_2 = \frac{2 \times \frac{3}{4} + 3}{\frac{3}{4} + 4} = \frac{\frac{3}{2} + 3}{\frac{19}{4}} = \frac{\frac{9}{2}}{\frac{19}{4}} = \frac{9}{2} \times \frac{4}{19} = \frac{18}{19}
```

```math
u_3 = \frac{2 \times \frac{18}{19} + 3}{\frac{18}{19} + 4} = \frac{\frac{36}{19} + 3}{\frac{18}{19} + 4} = \frac{\frac{93}{19}}{\frac{94}{19}} = \frac{93}{94}
```

#### Question 2 — $(v_n)$ est géométrique

On calcule $v_{n+1}$ :

```math
v_{n+1} = \frac{u_{n+1} - 1}{u_{n+1} + 3} = \frac{\dfrac{2u_n + 3}{u_n + 4} - 1}{\dfrac{2u_n + 3}{u_n + 4} + 3}
```

En réduisant au même dénominateur :

```math
v_{n+1} = \frac{2u_n + 3 - (u_n + 4)}{2u_n + 3 + 3(u_n + 4)} = \frac{u_n - 1}{5u_n + 15} = \frac{u_n - 1}{5(u_n + 3)} = \frac{1}{5} \cdot \frac{u_n - 1}{u_n + 3} = \frac{1}{5} v_n
```

Le rapport $\dfrac{v_{n+1}}{v_n} = \dfrac{1}{5}$ est constant : $(v_n)$ est une **suite géométrique** de raison $q = \dfrac{1}{5}$.

Premier terme : $v_0 = \dfrac{u_0 - 1}{u_0 + 3} = \dfrac{0 - 1}{0 + 3} = -\dfrac{1}{3}$

#### Question 3 — Expression de $v_n$

```math
v_n = v_0 \cdot q^n = -\frac{1}{3} \times \left(\frac{1}{5}\right)^n = -\frac{1}{3 \cdot 5^n}
```

#### Question 4 — Expression de $u_n$

On repart de $v_n = \dfrac{u_n - 1}{u_n + 3}$ et on résout en $u_n$ :

```math
v_n(u_n + 3) = u_n - 1 \implies v_n \cdot u_n + 3v_n = u_n - 1 \implies u_n(v_n - 1) = -1 - 3v_n
```

```math
u_n = \frac{-1 - 3v_n}{v_n - 1} = \frac{1 + 3v_n}{1 - v_n}
```

En substituant $v_n = -\dfrac{1}{3 \cdot 5^n}$ :

```math
u_n = \frac{1 + 3 \times \left(-\dfrac{1}{3 \cdot 5^n}\right)}{1 - \left(-\dfrac{1}{3 \cdot 5^n}\right)} = \frac{1 - \dfrac{1}{5^n}}{1 + \dfrac{1}{3 \cdot 5^n}} = \frac{\dfrac{5^n - 1}{5^n}}{\dfrac{3 \cdot 5^n + 1}{3 \cdot 5^n}}
```

```math
u_n = \frac{3(5^n - 1)}{3 \cdot 5^n + 1}
```

**Vérification :** $u_0 = \dfrac{3(1-1)}{3+1} = 0$ ✓ ; $u_1 = \dfrac{3 \times 4}{16} = \dfrac{12}{16} = \dfrac{3}{4}$ ✓

---

## Exercice 10

### Énoncé

Une personne lance une "superballe" pour la faire rebondir au sol. Après le premier rebond, la balle atteint **10 mètres** de hauteur. À chaque rebond, la balle perd **30 %** de hauteur.

1. Au bout de combien de rebonds le mouvement ne sera plus perceptible (rebond de moins de 1 mm) ?
2. Sachant que la balle a été lancée d'une hauteur initiale de 1,50 m, quelle distance la balle aura-t-elle parcourue au total ?

---

### Correction

#### Modélisation

La hauteur après le $n$-ième rebond forme une suite géométrique :

```math
h_n = 10 \times 0{,}7^{n-1} \quad (n \geq 1)
```

de premier terme $h_1 = 10$ m et de raison $q = 0{,}7$.

#### Question 1 — Nombre de rebonds avant $h_n < 1$ mm $= 0{,}001$ m

On résout :

```math
10 \times 0{,}7^{n-1} < 0{,}001
```

```math
0{,}7^{n-1} < \frac{0{,}001}{10} = 10^{-4}
```

En passant au logarithme (en base 10 ou naturel) — attention, $\ln(0{,}7) < 0$, l'inégalité s'inverse :

```math
(n-1)\ln(0{,}7) < \ln(10^{-4}) = -4\ln(10)
```

```math
n - 1 > \frac{-4\ln(10)}{\ln(0{,}7)} = \frac{4\ln(10)}{-\ln(0{,}7)}
```

```math
n - 1 > \frac{4 \times 2{,}3026}{0{,}3567} \approx \frac{9{,}2103}{0{,}3567} \approx 25{,}8
```

```math
n > 26{,}8 \implies n \geq 27
```

**À partir du 27e rebond**, le mouvement n'est plus perceptible.

#### Question 2 — Distance totale parcourue

La balle part de 1,50 m, tombe au sol, puis effectue $N = 26$ rebonds complets (aller + retour), le 27e rebond étant négligeable.

La distance totale est :

- Chute initiale : $1{,}50$ m (descente depuis la main)
- Pour chaque rebond $k$ de 1 à $N$ : la balle monte de $h_k$ puis redescend de $h_k$, soit $2h_k$

```math
D = 1{,}50 + 2 \sum_{k=1}^{26} 10 \times 0{,}7^{k-1}
```

```math
D = 1{,}50 + 20 \times \frac{1 - 0{,}7^{26}}{1 - 0{,}7}
```

Calcul de $0{,}7^{26}$ :

```math
0{,}7^{26} \approx 0{,}7^{26} \approx 0{,}000 \, 884 \approx 8{,}84 \times 10^{-4}
```

```math
D = 1{,}50 + 20 \times \frac{1 - 8{,}84 \times 10^{-4}}{0{,}3} = 1{,}50 + 20 \times \frac{0{,}999116}{0{,}3}
```

```math
D = 1{,}50 + 20 \times 3{,}3304 \approx 1{,}50 + 66{,}61 \approx 68{,}1 \text{ m}
```

**La balle aura parcouru environ 68,1 mètres au total.**

