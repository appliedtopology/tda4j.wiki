The Barcode Algebra component of the library implements a number of algebraic operations on persistence modules. This page is an attempt to explain what the operations are and how they are implemented. This text will also be reused in a paper MVJ is currently working on.

## Finitely Presented Persistence Module

Suppose $G$ and $R$ are two **graded sets**. We can define the **free persistence modules** $FG$ and $FR$ as the persistence modules that have interval modules $[|g_i|,\infty)$ or $[|r_i|,\infty)$ for each of the elements in the corresponding basis sets.
A linear map $FG \to FR$ determines a persistence module as the **cokernel**: it is the quotient $FG/im(FR)$.
For a matrix representing such a linear map, if it is placed on column-reduced echelon form, that corresponds to a basis change for the **relations** so that in the new basis, each relation is paired with one specific generator and in the new basis the presentation map is diagonal.
The resulting barcode, assuming that $r_i$ is paired with $g_i$, will consist of finite intervals $[|g_i|,|r_i|)$ for each such pair, and infinite intervals $[|g_j|,\infty)$ for any generator not covered by these relations.

The various barcode decomposition theorems (Carlsson-Zomorodian, Crawley-Boevey, and numerous other versions) all basically prove that under sufficiently nice conditions, we can make simultaneous basis changes in all degrees so that these presentation maps are indeed diagonal.
While working over a field, we can thus WLOG assume that each presentation can be given as a projection matrix (0-1 matrix with at most one 1 per row and exactly one 1 per column; any relations that don't have any influence on the generators can safely be dropped).
However, it may often be useful to track the column reduced echelon form even if it is "merely" triangular and not fully a projection matrix.
We shall throughout call such a matrix **reduced**, and will get ample use of the operation of reducing a matrix.

In the presence of an ambient module in which both generators and relations embed, there may well be a reason to track all these elements as they are represented in the ambient module. (for an example, think of the **chains** in a homology computation)
These can all be understood as separate maps of free persistence modules and thus represented by separate matrices.

## Naming the parts

For the following exposition, we shall assume we have persistence modules $X$, $Y$ presented by graded sets:
* $G_X = \\{x_1,\dots,x_{n_X}\\}$, 
* $R_X = \\{\xi_1,\dots,\xi_{m_X}\\}$,
* $G_Y = \\{y_1,\dots,y_{n_Y}\\}$,
* $R_Y = \\{\eta_1,\dots,\eta_{m_Y}\\}$

and maps
* $i_X: R_X\to G_X$
* $i_Y: R_Y\to G_Y$
* $f: X\to Y$, which in turn is represented by
* $\phi: G_X\to G_Y$

For each map we can assume we have access to a matrix that expresses that linear map in the basis sets we have started with.

We sometimes choose in the TDA4j library to represent formal linear sums indexed by a type `VectorT` and taking coefficients in a type `CoefficientT`. 
In this setting, we may think of such formal linear sums as being of type `Map[VectorT,CoefficientT]` -- with some extra handling to implement arithmetic on these associative maps.
Then, the matrices may be (sparsely) represented by lists or sequences of these maps -- or if we have keys of some type enumerating the columns as maps.
So a matrix may show up either as a `List[Map[VectorT,CoefficientT]]` or as a `Map[VectorS, Map[VectorT,CoefficientT]]]`.
We will try to give scala commentary in each section below as well.

## Direct Sum

The simplest of algebraic operations to track and implement is the **direct sum** of two modules.
Observe that for **free modules**, the direct sum is achieved by taking the disjoint union of the basis sets.

Hence, the direct sum of a pair of persistence modules $X,Y$ is given by the graded sets and maps
* $G_{X\oplus Y} = G_X\sqcup G_Y = \\{x_1,\dots,x_{n_X},y_1,\dots,y_{n_Y}\\}$
* $R_{X\oplus Y} = R_X\sqcup R_Y = \\{\xi_1,\dots,\xi_{m_X},\eta_1,\dots,\eta_{m_Y}\\}$
* $`i_{X\oplus Y} = \begin{psmallmatrix}i_X & 0 \\\ 0 & i_Y\end{psmallmatrix}`$

If we are sure that there is no overlap between the keys addressing any of the basis sets the direct sum can be done by simply taking a union (or concatenating) the corresponding lists and maps.
Otherwise, we may want to do something to ensure disjointness of all keys. This would mean something like:
```scala 3
def directSum(iX: Map[BasisX, Map[VectorX, CoefficientT]], iY: Map[BasisY, Map[VectorY, CoefficientT]]): 
  Map[Either[BasisX, BasisY], Map[Either[VectorX,VectorY], CoefficientT]]
```

Canonical functions $X \to X\oplus Y$, $Y \to X\oplus Y$, $X\oplus Y\to X$, $X\oplus Y\to Y$ can be created by simply tagging (with `Right` or `Left`) any map keys to map into the direct sum -- or by ignoring any map keys of one of the sides to map out of the direct sum.

## Cokernel

The real work-horse in this part of the library is the cokernel -- especially since by dualizing we can express kernels as cokernels, so by preparing the input we can reuse any code written for cokernels to achieve the kernel computations as well.

The cokernel of a function $f:X\to Y$ is the module $Y/img f$.

Generators of $coker f$ will definitely include the generators of $Y$.
Relations of $coker f$ will include the images coming in from $X$ through $\phi$.
However, when $\phi$ maps a 