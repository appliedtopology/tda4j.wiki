Here, we will plan out the class hierarchy intended for porting JavaPlex to TDA4j.

# Conventions for type parameters

We will consistently use the following choices of type parameters:

* `V` is the type of the _vertices_ of a simplex. Typically `Int`, but does not need to be. Should be totally ordered.
* `F` is the type of the _filtration value_ of a filtered simplex. Typically `Double` or `Real`, but does not need to be. Should be totally ordered.
* `K` is the type of the _field coefficients_ of the chain modules. Typically some sort of finite field, or maybe `Double`. We may need to fiddle around with good (fast) implementations of finite field arithmetic here.


# Core classes (for algebra and generation)

```mermaid
classDiagram


%% AbstractSimplex and Simplex implement (and type alias) a basic Simplex type
Simplex --|> AbstractSimplex~V~ : V=Int
AbstractSimplex~V~ ..|> Cell~V~
AbstractSimplex~V~ ..|> SortedSet~V~

Cell : +Chain~V,K~ boundary()

%% FilteredSimplex adds support for a filtration value and an ordering based on it
FilteredSimplex~V,F~ --|> AbstractSimplex~V~
FilteredSimplex : +F filterValue F

VietorisRips~V,F~ ..|> Stream~FilteredSimplex[V,F]~
AlphaComplex~V,F~ ..|> Stream~FilteredSimplex[V,F]~

%% Chain represents a linear combination of cells of some kind
%% QUESTION: Do we want a Cell interface that AbstractSimplex implements?
Chain~Cell[V],K <: Field~ ..|> Map~Cell[V],K~
Chain~Cell[V],K <: Field~ ..|> Integral

Field ..|> Rational
```

Some Scala-notes on the class hierarchy that are difficult to represent in the Mermaid diagram DSL:

* `V : Ordering` - `V` needs to have an associated (implicit) `Ordering[V]`.
* `K <: Field` - `K` takes things that look like a field (as defined by the `Field` trait)
* `ExplicitStream` in JavaPlex can probably be dropped, with instructions for a user to simply write their own instance of `Stream[FilteredSimplex[V,F]]` to take its place.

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
class Persistence~V,F,K~
<<Interface>> Persistence
Persistence : +Barcode[F] computeBarcode(Stream[FilteredSimplex[V,F]])
Persistence : +RepresentativeBarcode[V,F,K] computeRepresentativeBarcode(Stream[FilteredSimplex[V,F]])

class AbsolutePersistence~V,F,K~
class RelativePersistence~V,F,K~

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