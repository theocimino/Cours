# Correction — Exercices de mathématiques

## Exercice 1

L’urne contient 10 boules, avec dans la partie A :
- 1 boule rouge ;
- 9 boules vertes.

Les tirages se font **avec remise**, donc les deux tirages sont indépendants et les probabilités restent les mêmes à chaque fois.

On note :
- \(R_1\) : « la première boule tirée est rouge » ;
- \(R_2\) : « la deuxième boule tirée est rouge ».

### Partie A

#### 1. Arbre pondéré
Comme il y a 1 boule rouge sur 10,

```math
P(R_1)=\frac{1}{10}
\quad \text{et} \quad
P(\overline{R_1})=\frac{9}{10}
```

Le tirage se fait avec remise, donc

```math
P(R_2\mid R_1)=\frac{1}{10},
\quad P(\overline{R_2}\mid R_1)=\frac{9}{10}
```

et aussi

```math
P(R_2\mid \overline{R_1})=\frac{1}{10},
\quad P(\overline{R_2}\mid \overline{R_1})=\frac{9}{10}
```

C’est donc cet arbre qu’il fallait compléter.

#### 2.a Valeurs prises par la variable aléatoire \(X\)
Le joueur paie 1 euro pour participer.

Ensuite :
- s’il tire deux boules rouges, il reçoit 3 euros ;
- s’il tire deux boules vertes, il reçoit 1 euro ;
- sinon il reçoit 0 euro.

Le gain algébrique est donc : somme reçue \(-\) 1 euro.

Ainsi :
- deux rouges : \(X=3-1=2\) ;
- deux vertes : \(X=1-1=0\) ;
- une rouge et une verte : \(X=0-1=-1\).

Donc

```math
X\in\{-1;0;2\}
```

#### 2.b Montrer que \(P(X=-1)=\frac{18}{100}\)
Avoir \(X=-1\) signifie tirer exactement une boule rouge et une boule verte.

Cela peut arriver de deux façons :
- rouge puis verte ;
- verte puis rouge.

Donc

```math
P(X=-1)=P(R_1\cap \overline{R_2})+P(\overline{R_1}\cap R_2)
```

```math
P(X=-1)=\frac{1}{10}\times\frac{9}{10}+\frac{9}{10}\times\frac{1}{10}
```

```math
P(X=-1)=\frac{9}{100}+\frac{9}{100}=\frac{18}{100}
```

#### 2.c Loi de probabilité de \(X\)
- Pour \(X=2\), il faut deux rouges :

```math
P(X=2)=\frac{1}{10}\times\frac{1}{10}=\frac{1}{100}
```

- Pour \(X=0\), il faut deux vertes :

```math
P(X=0)=\frac{9}{10}\times\frac{9}{10}=\frac{81}{100}
```

- Pour \(X=-1\), on a déjà trouvé :

```math
P(X=-1)=\frac{18}{100}
```

On obtient la loi suivante :

| \(k\) | \(-1\) | 0 | 2 |
|---|---:|---:|---:|
| \(P(X=k)\) | \(\frac{18}{100}\) | \(\frac{81}{100}\) | \(\frac{1}{100}\) |

Vérification :

```math
\frac{18}{100}+\frac{81}{100}+\frac{1}{100}=1
```

#### 2.d Espérance de \(X\)

```math
E(X)=(-1)\times \frac{18}{100}+0\times \frac{81}{100}+2\times \frac{1}{100}
```

```math
E(X)=\frac{-18+2}{100}=\frac{-16}{100}=-0{,}16
```

L’espérance est négative.

**Interprétation :** en moyenne, un joueur perd 0,16 euro par partie. Le jeu est donc favorable au forain.

### Partie B

On considère maintenant une urne contenant :
- \(n\) boules rouges ;
- \(10-n\) boules vertes,
avec \(0\le n\le 10\).

On note \(Y\) le gain algébrique du joueur.

#### 1. Montrer que \(E(Y)=\dfrac{4n^2-20n}{100}\)
On raisonne comme dans la partie A.

- Probabilité de tirer deux rouges :

```math
P(\text{deux rouges})=\frac{n}{10}\times\frac{n}{10}=\frac{n^2}{100}
```

Dans ce cas, le gain vaut 2.

- Probabilité de tirer deux vertes :

```math
P(\text{deux vertes})=\frac{10-n}{10}\times\frac{10-n}{10}=\frac{(10-n)^2}{100}
```

Dans ce cas, le gain vaut 0.

- Probabilité d’obtenir une rouge et une verte :

```math
P(\text{une rouge et une verte})=1-\frac{n^2}{100}-\frac{(10-n)^2}{100}
```

Dans ce cas, le gain vaut \(-1\).

Donc

```math
E(Y)=2\times\frac{n^2}{100}+0\times\frac{(10-n)^2}{100}-1\times\left(1-\frac{n^2}{100}-\frac{(10-n)^2}{100}\right)
```

```math
E(Y)=\frac{2n^2}{100}-1+\frac{n^2}{100}+\frac{(10-n)^2}{100}
```

```math
E(Y)=\frac{3n^2+(10-n)^2}{100}-1
```

Or

```math
(10-n)^2=100-20n+n^2
```

Donc

```math
E(Y)=\frac{3n^2+100-20n+n^2}{100}-1
```

```math
E(Y)=\frac{4n^2-20n+100}{100}-1
```

```math
E(Y)=\frac{4n^2-20n}{100}
```

Ce qu’il fallait démontrer.

#### 2. Pour combien de boules rouges le jeu est-il équitable ?
Un jeu est équitable lorsque l’espérance est nulle :

```math
E(Y)=0
```

Donc

```math
\frac{4n^2-20n}{100}=0
```

ce qui équivaut à

```math
4n^2-20n=0
```

```math
4n(n-5)=0
```

Ainsi,

```math
n=0 \quad \text{ou} \quad n=5
```

**Réponse :** le jeu est équitable pour \(n=0\) ou pour \(n=5\).

## Exercice 2

### Partie A

La courbe représente la puissance électrique \(f(x)\) en kW en fonction de l’heure \(x\) sur \([0;24]\).

#### 1. Donner la puissance électrique à 11h00
À la lecture du graphique, pour \(x=11\), on lit environ :

```math
f(11)\approx 6
```

**Réponse :** la puissance à 11h est d’environ **6 kW**.

#### 2. Résoudre graphiquement \(f(x)\ge 5\)
Sur le graphique, la droite horizontale d’ordonnée 5 coupe la courbe en deux points, vers 10h30 et 15h30.

Donc, graphiquement,

```math
f(x)\ge 5 \quad \text{pour } x\in[10.5;15.5]
```

**Interprétation :** la puissance des panneaux solaires est au moins égale à 5 kW entre environ **10h30 et 15h30**.

### Partie B

Le coût du kWh est de 0,15 € en 2020 et il augmente de 6 % chaque année.
On note \(c_n\) le coût en euros d’1 kWh durant l’année \(2020+n\).
Ainsi,

```math
c_0=0{,}15
```

#### 1. Nature de la suite \((c_n)\)
Chaque année, le tarif augmente de 6 %, donc on multiplie par \(1{,}06\) pour passer d’une année à la suivante :

```math
c_{n+1}=1{,}06\,c_n
```

La suite \((c_n)\) est donc une **suite géométrique** de raison \(1{,}06\) et de premier terme \(c_0=0{,}15\).

#### 2. Exprimer \(c_n\) en fonction de \(n\)
Pour une suite géométrique de premier terme \(c_0\) et de raison \(q\), on a

```math
c_n=c_0\times q^n
```

Donc ici,

```math
c_n=0{,}15\times 1{,}06^n
```

#### 3. Calcul à effectuer pour obtenir le coût en 2030
L’année 2030 correspond à

```math
2020+n=2030
```

donc

```math
n=10
```

Ainsi, le coût pour 1 kWh consommé en 2030 est donné par

```math
c_{10}=0{,}15\times 1{,}06^{10}
```

C’est le calcul demandé.

#### 4.a Interprétation des variables du programme
Le programme est :

```python
n = 0
c = 0.15
S = 0
while S < 7000 :
    S = S + c*2000
    n = n+1
    c = 1.06*c
print(n)
```

Dans le contexte :
- \(c\) représente le coût d’un kWh pour l’année en cours ;
- \(S\) représente la somme totale économisée depuis 2020 grâce aux 2000 kWh non achetés chaque année.

#### 4.b Interpréter le résultat 16
Le programme affiche 16, donc il faut 16 années pour que les économies cumulées atteignent ou dépassent 7000 €.

Comme l’installation a lieu en janvier 2020, cela signifie que l’investissement est rentabilisé au bout de **16 ans**, donc au cours de l’année **2036**.

## Exercice 3

On considère la fonction définie sur \(\mathbb{R}\) par

```math
f(x)=(4x-4)e^{-0{,}5x}+5
```

### 1. Montrer que, pour tout \(x\in\mathbb{R}\), \(f'(x)=(-2x+6)e^{-0{,}5x}\)
On dérive le produit \((4x-4)e^{-0{,}5x}\), puis la constante 5 a pour dérivée 0.

Posons :

```math
\nu(x)=4x-4 \quad \text{et} \quad v(x)=e^{-0{,}5x}
```

Alors

```math
\nu'(x)=4
\quad \text{et} \quad
v'(x)=-0{,}5e^{-0{,}5x}
```

Par la formule du produit,

```math
f'(x)=u'(x)v(x)+u(x)v'(x)
```

```math
f'(x)=4e^{-0{,}5x}+(4x-4)(-0{,}5)e^{-0{,}5x}
```

```math
f'(x)=\left(4-0{,}5(4x-4)\right)e^{-0{,}5x}
```

```math
f'(x)=\left(4-2x+2\right)e^{-0{,}5x}
```

```math
f'(x)=(-2x+6)e^{-0{,}5x}
```

#### 2. Étudier le signe de \(f'(x)\) puis en déduire les variations de \(f\)
On a

```math
f'(x)=(-2x+6)e^{-0{,}5x}
```

Or, pour tout réel \(x\),

```math
e^{-0{,}5x}>0
```

Donc le signe de \(f'(x)\) est celui de

```math
-2x+6
```

On résout :

```math
-2x+6=0 \iff x=3
```

Ainsi :
- si \(x<3\), alors \(-2x+6>0\), donc \(f'(x)>0\) ;
- si \(x=3\), alors \(f'(x)=0\) ;
- si \(x>3\), alors \(-2x+6<0\), donc \(f'(x)<0\).

Donc la fonction \(f\) est :
- croissante sur \(]-\infty;3]\) ;
- décroissante sur \([3;+\infty[\).

#### 3. La courbe \(C_f\) admet-elle des points où la tangente est horizontale ?
Une tangente est horizontale lorsque

```math
f'(x)=0
```

D’après la question précédente, cela se produit pour

```math
x=3
```

Calculons l’ordonnée correspondante :

```math
f(3)=(4\times 3-4)e^{-0{,}5\times 3}+5
```

```math
f(3)=8e^{-1{,}5}+5
```

Donc la courbe \(C_f\) admet un unique point où la tangente est horizontale, de coordonnées

```math
\left(3\,;\,5+8e^{-1{,}5}\right)
```

## Réponses synthétiques

- Exercice 1, partie A, question 2a : \(X\in\{-1;0;2\}\)
- Exercice 1, partie A, question 2b : \(P(X=-1)=\frac{18}{100}\)
- Exercice 1, partie A, question 2d : \(E(X)=-0{,}16\)
- Exercice 1, partie B : jeu équitable pour \(n=0\) ou \(n=5\)
- Exercice 2, partie A, question 1 : \(f(11)\approx 6\)
- Exercice 2, partie A, question 2 : \(f(x)\ge 5\) pour \(x\in[10.5;15.5]\)
- Exercice 2, partie B, question 2 : \(c_n=0{,}15\times 1{,}06^n\)
- Exercice 2, partie B, question 4b : rentabilisation au bout de 16 ans, donc en 2036
- Exercice 3 : tangente horizontale au point \(\left(3\,;\,5+8e^{-1{,}5}\right)\)