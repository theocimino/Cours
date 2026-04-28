# Suites 




# Fiche méthode

## 1. Définir une suite

Une suite est une liste de nombres rangés dans un ordre précis.
Chaque nombre est appelé un terme de la suite.

On peut définir une suite de deux façons.

### Forme explicite
On donne directement le terme de rang $n$.

```math
u_n = 2n + 3
```

### Forme par récurrence
On donne un premier terme, puis une règle pour passer d'un terme au suivant.

```math
u_0 = 5 \quad \text{et} \quad u_{n+1} = u_n + 2
```

---

## 2. Suite arithmétique

Une suite est arithmétique quand on ajoute toujours le même nombre.
Ce nombre s'appelle la raison $r$.

```math
u_{n+1} = u_n + r
```

### Formule du terme général
Si on connaît $u_0$, alors :

```math
u_n = u_0 + nr
```

Si on connaît $u_p$, alors :

```math
u_n = u_p + (n-p)r
```

### Reconnaître une suite arithmétique
On calcule :

```math
u_{n+1} - u_n
```

Si la différence est constante, la suite est arithmétique.

### Variation
- Si $r > 0$, la suite est croissante.
- Si $r < 0$, la suite est décroissante.
- Si $r = 0$, la suite est constante.

---

## 3. Suite géométrique

Une suite est géométrique quand on multiplie toujours par le même nombre.
Ce nombre s'appelle la raison $q$.

```math
u_{n+1} = q u_n
```

### Formule du terme général
Si on connaît $u_0$, alors :

```math
u_n = u_0 q^n
```

Si on connaît $u_p$, alors :

```math
u_n = u_p q^{n-p}
```

### Reconnaître une suite géométrique
On calcule :

```math
\frac{u_{n+1}}{u_n}
```

Si le quotient est constant, la suite est géométrique.

### Variation
Quand les termes sont positifs :
- Si $q > 1$, la suite est croissante.
- Si $0 < q < 1$, la suite est décroissante.     

Quand les termes sont négatifs :
- Si $q > 1$, la suite est décroissante.
- Si $0 < q < 1$, la suite est croissante.

---

## 4. Preuve par récurrence

La récurrence sert à démontrer qu'une formule est vraie pour tout entier naturel $n$.

### Étapes à suivre
1. **Initialisation** : on vérifie la propriété au premier rang.
2. **Hérédité** : on suppose la propriété vraie à un rang $n$, puis on montre qu'elle est vraie au rang $n+1$.
3. **Conclusion** : on conclut que la propriété est vraie pour tout $n$.

### Modèle de rédaction
On veut montrer que pour tout entier naturel $n$, la propriété $P(n)$ est vraie.

- Initialisation : on vérifie $P(0)$.
- Hérédité : on suppose $P(n)$ vraie. On montre alors $P(n+1)$.
- Conclusion : par récurrence, la propriété est vraie pour tout entier naturel $n$.

---

## 5. Sommes à connaître
 
**ATTENTION : 1ER terme $u_0$**
### Somme d'une suite arithmétique
Si $(u_n)$ est arithmétique :

```math
u_n = u_0 + nr
```



Alors :

```math
S = u_0 + u_1 + \cdots + u_n = \frac{\text{nombre de termes} \times (\text{premier terme} + \text{dernier terme})}{2}= \frac{(n+1)(u_0 + u_n)}{2} = \frac{(n+1)(2u_0 + nr)}{2}
```



### Somme d'une suite géométrique
Si $(u_n)$ est géométrique :

```math
u_n = u_0 q^n
```

Pour $q \neq 1$, on a :

```math
u_0 + u_1 + \cdots + u_n = u_0 \frac{1 - q^{n+1}}{1 - q}
```


Si $q = 1$, alors :

```math
u_0 + u_1 + \cdots + u_n = (n+1)u_0
```


---

# Exercices 

## Exercice 1 — Calculer des termes

On considère la suite $(u_n)$ définie par :

```math
u_n = 4n - 3
```

1. Calculer $u_0$, $u_1$, $u_4$.
2. Calculer $u_{n+1} - u_n$.
3. En déduire la nature de la suite.

### Correction

1. Calcul des termes :

```math
u_0 = 4 \times 0 - 3 = -3
```

```math
u_1 = 4 \times 1 - 3 = 1
```

```math
u_4 = 4 \times 4 - 3 = 13
```

2. Différence :

```math
u_{n+1} - u_n = [4(n+1)-3] - (4n-3) = 4
```

3. La différence est constante, donc la suite est arithmétique de raison 4.

---

## Exercice 2 — Suite arithmétique par récurrence

On considère la suite $(v_n)$ définie par :

```math
v_0 = 6 \quad \text{et} \quad v_{n+1} = v_n + 5
```

1. Calculer $v_1$, $v_2$, $v_3$.
2. Conjecturer une formule pour $v_n$.
3. Démontrer cette formule par récurrence.

### Correction

1. Premiers termes :

```math
v_1 = 6 + 5 = 11
```

```math
v_2 = 11 + 5 = 16
```

```math
v_3 = 16 + 5 = 21
```

2. On ajoute 5 à chaque fois, donc on conjecture :

```math
v_n = 6 + 5n
```

3. Preuve par récurrence.

On veut montrer que pour tout $n \in \mathbb{N}$ :

```math
v_n = 6 + 5n
```

- **Initialisation** : pour $n=0$,

```math
v_0 = 6
```

et

```math
6 + 5 \times 0 = 6
```

La propriété est vraie au rang 0.

- **Hérédité** : on suppose qu'à un rang $n$,

```math
v_n = 6 + 5n
```

Alors :

```math
v_{n+1} = v_n + 5 = (6 + 5n) + 5 = 6 + 5(n+1)
```

La propriété est vraie au rang $n+1$.

- **Conclusion** : par récurrence,

```math
v_n = 6 + 5n
```

pour tout entier naturel $n$.

---

## Exercice 3 — Suite géométrique simple

On considère la suite $(w_n)$ définie par :

```math
w_0 = 3 \quad \text{et} \quad w_{n+1} = 2w_n
```

1. Calculer $w_1$, $w_2$, $w_4$.
2. Conjecturer une formule pour $w_n$.
3. Démontrer cette formule par récurrence.

### Correction

1. Premiers termes :

```math
w_1 = 2 \times 3 = 6 
```

```math
w_2 = 2 \times 6 = 12 (= 2 \times 2 \times 3 = 2^2 \times 3)
```

```math
w_3 = 2 \times 12 = 24  (= 2 \times 2 \times 2 \times 3= 2^3 \times 3)
```

```math
w_4 = 3 \times 2^4 = 48
```

2. On multiplie par 2 à chaque fois, donc on conjecture :

```math
w_n = 3 \times 2^n
```

3. Preuve par récurrence.

On veut montrer que pour tout $n \in \mathbb{N}$ :

```math
w_n = 3 \times 2^n
```

- **Initialisation** : pour $n=0$,

```math
w_0 = 3
```

et

```math
3 \times 2^0 = 3
```

La propriété est vraie au rang 0.

- **Hérédité** : on suppose qu'à un rang $n$,

```math
w_n = 3 \times 2^n
```

Alors :

```math
w_{n+1} = 2w_n = 2 \times (3 \times 2^n) = 3 \times 2^{n+1}
```

La propriété est vraie au rang $n+1$.

- **Conclusion** : par récurrence,

```math
w_n = 3 \times 2^n
```

pour tout entier naturel $n$.

---

## Exercice 4 — Déterminer une suite à partir de deux termes

On considère une suite arithmétique $(a_n)$ telle que :

```math
a_2 = 7 \quad \text{et} \quad a_8 = 25
```

1. Déterminer la raison $r$.
2. Déterminer $a_0$.
3. Donner la formule de $a_n$.

### Correction

Pour une suite arithmétique, on a :

```math
a_8 = a_2 + 6r
```

Donc :

```math
25 = 7 + 6r
```

```math
18 = 6r
```

```math
r = 3
```

Ensuite :

```math
a_2 = a_0 + 2r
```

Donc :

```math
7 = a_0 + 6
```

```math
a_0 = 1
```

Finalement :

```math
a_n = 1 + 3n
```

---

## Exercice 5 — Utiliser les sommes

1. Calculer :

```math
S = 5 + 8 + 11 + 14 + 17 + 20
```

2. Calculer :

```math
T = 2 + 6 + 18 + 54 + 162
```

### Correction

#### 1. Somme arithmétique
La suite est arithmétique de premier terme 5 et de dernier terme 20.
Il y a 6 termes.

On applique la formule :

```math
S = \frac{\text{nombre de termes} \times (\text{premier terme} + \text{dernier terme})}{2}
```

Donc :

```math
S = \frac{6(5+20)}{2} = \frac{6 \times 25}{2} = 75
```

#### 2. Somme géométrique
La suite est géométrique de premier terme 2 et de raison 3.
Il y a 5 termes, donc on va de $u_0$ à $u_4$.

On applique :

```math
T = u_0 \frac{1-q^{n+1}}{1-q}
```

avec :

```math
u_0 = 2, \quad q = 3, \quad n = 4
```

Donc :

```math
T = 2 \frac{1-3^5}{1-3}
```

```math
T = 2 \frac{1-243}{-2}
```

```math
T = 242
```

---


