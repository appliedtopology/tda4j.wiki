Here, we will plan out the class hierarchy intended for porting JavaPlex to TDA4j.

# Core classes (for algebra and generation)

```mermaid
classDiagram


%% AbstractSimplex and Simplex implement (and type alias) a basic Simplex type
Simplex --|> AbstractSimplex~A~ : A=Int
AbstractSimplex~A~ ..|> Cell~A~
AbstractSimplex~A~ ..|> SortedSet~A~

Cell : +Chain~A,K~ boundary()

%% FilteredSimplex adds support for a filtration value and an ordering based on it
FilteredSimplex~A,F~ --|> AbstractSimplex~A~
FilteredSimplex : +F filterValue F

VietorisRips~A,F~ ..|> Stream~FilteredSimplex[A,F]~
AlphaComplex~A,F~ ..|> Stream~FilteredSimplex[A,F]~

%% Chain represents a linear combination of cells of some kind
%% QUESTION: Do we want a Cell interface that AbstractSimplex implements?
Chain~Cell[A],K <: Field~ ..|> Map~Cell[A],K~
Chain~Cell[A],K <: Field~ ..|> Integral

Field ..|> Rational
```

Some Scala-notes on the class hierarchy that are difficult to represent in the Mermaid diagram DSL:

* `A : Ordering` - `A` needs to have an associated (implicit) `Ordering[A]`.
* `K <: Field` - `K` takes things that look like a field (as defined by the `Field` trait)
* `ExplicitStream` in JavaPlex can probably be dropped, with instructions for a user to simply write their own instance of `Stream[FilteredSimplex[A,F]]` to take its place.

Recall that:

* A _ring_ is an algebraic structure that admits `+`, `-`, `*` (and has a `0` and a `1`)
* A _field_ is a _ring_ that also admits `/` (except for the operation `x/0` which is still forbidden)
* A _module_ is an abelian group (ie admits `+` and `-` and has a `0`) that also has a scalar multiplication wrt some specific ring.
* A _vector space_ is a _module_ where the scalars form a field.

We expect our coefficients `K` to come from a field (ring is not enough), and we will produce a _module_ as our persistence space (strictly speaking over the polynomial ring `K[t]`, or one of several almost equivalent formalisms in common use).

# Persistence algorithm implementations

```mermaid
classDiagram
%% Persistence holds methods for running the computation
class Persistence~A,F,K~
<<Interface>> Persistence
Persistence : +Barcode[F] computeBarcode(Stream[FilteredSimplex[A,F]])
Persistence : +RepresentativeBarcode[A,F,K] computeRepresentativeBarcode(Stream[FilteredSimplex[A,F]])

class AbsolutePersistence~A,F,K~
class RelativePersistence~A,F,K~

AbsolutePersistence ..|> Persistence
RelativePersistence ..|> Persistence
```

# Matlab accessibility convenience functionality

```mermaid
classDiagram
class API
API : +Stream[FilteredSimplex[Int,Double]] VietorisRips(double[][] pointcloud)
API : +Stream[FilteredSimplex[Int,Double]] AlphaComplex(double[][] pointcloud)
API : +Stream[FilteredSimplex[Int,Double]] createEmptyStream()
API : +Stream[FilteredSimplex[Int,Double]] addSimplexToStream(stream, int[] vertices, double filtrationValue)
API : +AbsolutePersistence[Int,Double,Field2] AbsoluteBooleanPersistence
API : +RelativePersistence[Int,Double,Field2] RelativeBooleanPersistence
API : +AbsolutePersistence[Int,Double,Fieldp] AbsoluteModularPersistence(Int prime)
API : +RelativePersistence[Int,Double,Fieldp] RelativeModularPersistence(Int prime)
```