@def title = "Crucial Flow Research"
@def hasmath = true
@def hascode = true
<!-- Note: by default hasmath == true and hascode == false. You can change this in
the config file by setting hasmath = false for instance and just setting it to true
where appropriate -->

# [Crucial Flow Research](https://crucialflow.com)

Michael Reed is a mathematical scientist and computational language designer who created [Grassmann.jl](https://github.com/chakravala/Grassmann.jl), [Cartan.jl](https://github.com/chakravala/Cartan.jl), and the Unified System of Quantities (USQ) for physics implemented in the [UnitSystems.jl](https://github.com/chakravala/UnitSystems.jl) project.
His background is based on experience with signal processing, aerospace engineering, mathematical analysis, category theory, differential geometric algebra.

~~~
<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/7hlDRLEhc8o" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
~~~

\tableofcontents <!-- you can use \toc as well -->

<!-- ![research.jpg](/img/CFR-Desktop-1080-Compresssed.jpg) -->

Sponsor this at [liberapay](https://liberapay.com/chakravala), [GitHub Sponsors](https://github.com/sponsors/chakravala), [Patreon](https://patreon.com/dreamscatter), or [Lulu](https://lulu.com/spotlight/chakravala).

@@img-small ![Grassmann.jl](/assets/grassmann.png) @@

## [Grassmann.jl](https://github.com/chakravala/Grassmann.jl)

*⟨Grassmann-Clifford-Hodge⟩ multilinear differential geometric algebra*

@@img-small [![DOI](https://zenodo.org/badge/101519786.svg)](https://zenodo.org/badge/latestdoi/101519786) @@

@@right [![GitHub stars](https://img.shields.io/github/stars/chakravala/Grassmann.jl?style=social)](https://github.com/chakravala/Grassmann.jl/stargazers)
[![JuliaCon 2019](https://img.shields.io/badge/JuliaCon-2019-red)](https://www.youtube.com/watch?v=eQjDN0JQ6-s)
[![Grassmann.jl YouTube](https://img.shields.io/badge/Grassmann.jl-YouTube-red)](https://youtu.be/worMICG1MaI)
[![PDF 2019](https://img.shields.io/badge/PDF-2019-blue.svg)](https://www.dropbox.com/sh/tphh6anw0qwija4/AAACiaXig5djrLVAKLPFmGV-a/Geometric-Algebra?preview=grassmann-juliacon-2019.pdf)
[![PDF 2021](https://img.shields.io/badge/PDF-2021-blue.svg)](https://www.dropbox.com/sh/tphh6anw0qwija4/AAACiaXig5djrLVAKLPFmGV-a/Geometric-Algebra?preview=differential-geometric-algebra-2021.pdf)
[![PDF 2025](https://img.shields.io/badge/PDF-2025-blue.svg)](https://www.dropbox.com/sh/tphh6anw0qwija4/AAACiaXig5djrLVAKLPFmGV-a/Geometric-Algebra?preview=grassmann-cartan-2025.pdf)
[![Books Lulu](https://img.shields.io/badge/Books-Lulu-blue.svg)](https://www.lulu.com/spotlight/chakravala)
[![Docs Dev](https://img.shields.io/badge/docs-dev-blue.svg)](https://grassmann.crucialflow.com/dev)
![GitHub tag (latest SemVer)](https://img.shields.io/github/v/tag/chakravala/Grassmann.jl) @@

The [Grassmann.jl](https://github.com/chakravala/Grassmann.jl) package provides tools for computations based on multi-linear algebra and spin groups using the extended geometric algebra known as Grassmann-Clifford-Hodge algebra.
Algebra operations include exterior, regressive, inner, and geometric, along with the Hodge star and boundary operators.
Code generation enables concise usage of the algebra syntax.
[DirectSum.jl](https://github.com/chakravala/DirectSum.jl) multivector parametric type polymorphism is based on tangent vector spaces and conformal projective geometry.
Additionally, the universal interoperability between different sub-algebras is enabled by [AbstractTensors.jl](https://github.com/chakravala/AbstractTensors.jl), on which the type system is built.
The design is based on `TensorAlgebra{V}` abstract type interoperability from *AbstractTensors.jl* with a `K`-module type parameter `V` from *DirectSum.jl*.
Abstract vector space type operations happen at compile-time, resulting in a differential geometric algebra of multivectors.

* Michael Reed, **Principal Differential Geometric Algebra**: compute using Grassmann.jl, Cartan.jl
    * 2025: [Hardcover](https://www.lulu.com/shop/michael-reed/principal-differential-geometric-algebra/hardcover/product-kv6n8j8.html) ISBN 979-8-9943672-0-9, [Paperback](https://www.lulu.com/shop/michael-reed/principal-differential-geometric-algebra/paperback/product-yvk7zqr.html) ISBN 979-8-9943672-1-6 (545 pages)
    * 2026: [Paperback](https://www.lulu.com/shop/michael-reed/principal-differential-geometric-algebra/paperback/product-e7gjkz2.html) ISBN 979-8-9943672-4-7 (646 pages)
* Michael Reed, **Differential Geometric Algebra Elements**: compute using Grassmann.jl, Cartan.jl
    * 2026: [Hardcover](https://www.lulu.com/shop/michael-reed/differential-geometric-algebra-elements/hardcover/product-je4wzzj.html) ISBN 979-8-9943672-2-3, [Paperback](https://www.lulu.com/shop/michael-reed/differential-geometric-algebra-elements/paperback/product-95rj2vz.html) ISBN 979-8-9943672-3-0 (420 pages)

```
   ____  ____    ____   _____  _____ ___ ___   ____  ____   ____
  /    T|    \  /    T / ___/ / ___/|   T   T /    T|    \ |    \
 Y   __j|  D  )Y  o  |(   \_ (   \_ | _   _ |Y  o  ||  _  Y|  _  Y
 |  T  ||    / |     | \__  T \__  T|  \_/  ||     ||  |  ||  |  |
 |  l_ ||    \ |  _  | /  \ | /  \ ||   |   ||  _  ||  |  ||  |  |
 |     ||  .  Y|  |  | \    | \    ||   |   ||  |  ||  |  ||  |  |
 l___,_jl__j\_jl__j__j  \___j  \___jl___j___jl__j__jl__j__jl__j__j
```

![img/wave.png](/img/wave.png)

## [Cartan.jl](https://github.com/chakravala/Cartan.jl)

@@img-small [![DOI](https://zenodo.org/badge/673606851.svg)](https://zenodo.org/badge/latestdoi/673606851) @@

@@right [![GitHub stars](https://img.shields.io/github/stars/chakravala/Cartan.jl?style=social)](https://github.com/chakravala/Cartan.jl/stargazers)
[![PDF 2021](https://img.shields.io/badge/PDF-2021-blue.svg)](https://www.dropbox.com/sh/tphh6anw0qwija4/AAACiaXig5djrLVAKLPFmGV-a/Geometric-Algebra?preview=differential-geometric-algebra-2021.pdf)
[![PDF 2025](https://img.shields.io/badge/PDF-2025-blue.svg)](https://www.dropbox.com/sh/tphh6anw0qwija4/AAACiaXig5djrLVAKLPFmGV-a/Geometric-Algebra?preview=grassmann-cartan-2025.pdf)
[![Books Lulu](https://img.shields.io/badge/Books-Lulu-blue.svg)](https://www.lulu.com/spotlight/chakravala)
[![Docs Dev](https://img.shields.io/badge/docs-dev-blue.svg)](https://cartan.crucialflow.com)
![GitHub tag (latest SemVer)](https://img.shields.io/github/v/tag/chakravala/Cartan.jl) @@

*Cartan.jl* introduces a pioneering unified numerical framework for comprehensive differential geometric algebra, purpose-built for the formulation and solution of partial differential equations on manifolds with non-trivial topological structure and [Grassmann.jl](https://github.com/chakravala/Grassmann.jl) algebra.
Written in Julia, [Cartan.jl](https://github.com/chakravala/Cartan.jl) unifies differential geometry, geometric algebra, and tensor calculus with support for fiber product topology; enabling directly executable generalized treatment of geometric PDEs over grids, meshes, and simplicial decompositions.

The system supports intrinsic formulations of differential operators (including the exterior derivative, codifferential, Lie derivative, interior product, and Hodge star) using a coordinate-free algebraic language grounded in Grassmann-Cartan multivector theory.
Its core architecture accomodates numerical representations of principal G-fiber bundles, product manifolds, and submanifold immersion, providing native support for PDE models defined on structured or unstructured domains.

*Cartan.jl* integrates naturally with simplex-based finite element exterior calculus, allowing for geometrical discretizations of field theories and conservation laws.
With its synthesis of symbolic abstraction and numerical execution, *Cartan.jl* empowers researchers to develop PDE models that are simultaneously founded in differential geometry, algebraically consistent, and computationally expressive, opening new directions for scientific computing at the interface of geometry, algebra, and analysis.

```
 _________                __                  __________
 \_   ___ \_____ ________/  |______    ____   \\       /
 /    \  \/\__  \\_  __ \   __\__  \  /    \   \\     /
 \     \____/ __ \|  | \/|  |  / __ \|   |  \   \\   /
  \______  (____  /__|   |__| (____  /___|  /    \\ /
         \/     \/                 \/     \/      \/
```

## [DirectSum.jl](https://github.com/chakravala/DirectSum.jl)

*Abstract tangent bundle vector space type operations at compile-time*

@@img-small [![DOI](https://zenodo.org/badge/169765288.svg)](https://zenodo.org/badge/latestdoi/169765288) @@

This package is a work in progress providing the necessary tools to work with arbitrary `Manifold` elements specified with an encoding having optional origin, point at infinity, and tangent bundle parameter.
Due to the parametric type system for the generating `TensorBundle`, the Julia compiler can fully preallocate and often cache values efficiently ahead of run-time.
Although intended for use with the [Grassmann.jl](https://github.com/chakravala/Grassmann.jl) package, `DirectSum` can be used independently.

## [AbstractTensors.jl](https://github.com/chakravala/AbstractTensors.jl)

*Tensor algebra abstract type interoperability with vector bundle parameter*

@@img-small [![DOI](https://zenodo.org/badge/169811826.svg)](https://zenodo.org/badge/latestdoi/169811826) @@

The `AbstractTensors` package is intended for universal interoperability of the abstract `TensorAlgebra` type system.
All `TensorAlgebra{V}` subtypes have type parameter `V`, used to store a `TensorBundle` value obtained from [DirectSum.jl](https://github.com/chakravala/DirectSum.jl).

For example, this is mainly used in [Grassmann.jl](https://github.com/chakravala/Grassmann.jl) to define various `SubAlgebra`, `TensorGraded` and `TensorMixed` types, each with subtypes. Externalizing the abstract type helps extend the dispatch to other packages.
By itself, this package does not impose any specifications or structure on the `TensorAlgebra{V}` subtypes and elements, aside from requiring `V` to be a `Manifold`.
This means that different packages can create tensor types having a common underlying `TensorBundle` structure.

@@img-small ![Dendriform.jl](/assets/dendriform.png) @@

## [Dendriform.jl](https://github.com/chakravala/Dendriform.jl)

*Dendriform dialgebra algorithms to compute Loday's arithmetic on groves of binary trees*

@@right [![](https://img.shields.io/badge/docs-stable-blue.svg)](https://chakravala.github.io/Dendriform.jl/stable)
[![](https://img.shields.io/badge/docs-latest-blue.svg)](https://chakravala.github.io/Dendriform.jl/latest) @@

Provides the types `PBTree` for planar binary trees, `Grove` for tree collections of constant degree, and `GroveBin` to compress grove data. This package defines various essential operations on planar binary trees and groves like `∪` for `union`; `∨` for `graft`; `left` and `right` for branching; `⋖`, `⋗`, `<`, `>`, `≤`, `≥` for Tamari's partial ordering; `⊴` for `between`; `/` and `\\` (i.e. `over` and `under`); and the `dashv` and `vdash` operations `⊣`, `⊢`, `+`, `*` for dendriform algebra.

Together these non-commutative binary operations satisfy the properties of an associative dendriform dialgebra. The structures induced by Loday's definition of the sum have the partial ordering of the associahedron known as Tamari lattice.

@@center ![tamari-grove-commutativity.png](/img/grove-sum-1.png) @@

* **Figure**: *Tamari associahedron, colored to visualize noncommutative sums of [1,2] and [2,1], code: [gist](https://gist.github.com/chakravala/fbc1b1a34adaeb7fdac93b3d488c57a4)*

View the documentation [stable](https://chakravala.github.io/Dendriform.jl/stable) / [latest](https://chakravala.github.io/Dendriform.jl/latest) for more features and examples.

## [Adapode.jl](https://github.com/chakravala/Adapode.jl)

*Adaptive multistep numerical ODE solver based on [Grassmann.jl](https://github.com/chakravala/Grassmann.jl) element assembly*

@@img-small [![DOI](https://zenodo.org/badge/223493781.svg)](https://zenodo.org/badge/latestdoi/223493781) @@

This Julia project originally started as a FORTRAN 95 project called [adapode](https://github.com/chakravala/adapode).
It is possible to work with L2 projection on a mesh and partial differential equations can also be assembled with various additional methods.
More general problems for finite element boundary value problems are also enabled by mesh representations imported from external sources. These methods can automatically generalize to higher dimensional manifolds and is compatible with discrete differential geometry.

@@img-small ![Reduce.jl](/assets/reduce.png) @@

## [Reduce.jl](https://github.com/chakravala/Reduce.jl)

*Symbolic parser generator for Julia language expressions using REDUCE algebra*

@@img-small [![DOI](https://zenodo.org/badge/90334073.svg)](https://zenodo.org/badge/latestdoi/90334073) @@

@@right [![GitHub stars](https://img.shields.io/github/stars/chakravala/Reduce.jl?style=social)](https://github.com/chakravala/Reduce.jl/stargazers)
[![Docs Stable](https://img.shields.io/badge/docs-stable-blue.svg)](https://reduce.crucialflow.com/stable)
[![Docs Dev](https://img.shields.io/badge/docs-dev-blue.svg)](https://reduce.crucialflow.com/dev)
[![Join the chat at gitter](https://badges.gitter.im/Reduce-jl/Lobby.svg)](https://gitter.im/Reduce-jl/Lobby?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge) @@

The premise behind Reduce.jl is based on the idea that `Symbol` and `Expr` types can be translated into computer algebra rewrite commands and then automatically parsed back into Julia ASTs, essentially extending the Julia language into a fully programable symbolic AST rewrite environment.

REDUCE is a system for general algebraic computations of interest to mathematicians, scientists and engineers.
Reduce.jl is an interface for applying symbolic manipulation on [Julia expressions](https://docs.julialang.org/en/latest/manual/metaprogramming) using [REDUCE](http://www.reduce-algebra.com)'s term rewrite system:

The upstream REDUCE software created by Anthony C. Hearn is maintained by collaborators on [SourceForge](https://sourceforge.net/p/reduce-algebra/).

This package is a heavily modifed version of Nathan Smith's [Maxima.jl](https://github.com/nsmith5/Maxima.jl) with many additional features.

![chakravala](https://avatars0.githubusercontent.com/u/18372368?s=400&u=e882385da78bec442e576713ab49497e1627c418)

## [Fatou.jl](https://github.com/chakravala/Fatou.jl)

*Fatou sets in Julia (Fractals, Newton basins, Mandelbrot)*

This package enables users of Julia lang to easily generate, explore, and share fractals of Julia, Mandelbrot, and Newton type. The name Fatou comes from the mathematician after whom the Fatou sets are named. Note that the Julia language is not named after the mathematician Julia after whom the Julia sets are named. This is a mere coincidence.
See [Explore Fatou sets & Fractals](/Fatou.jl) on here for detailed *examples*.

<!--
## [Wilkinson.jl](https://github.com/chakravala/Wilkinson.jl)

*Toolkit for studying numerical analysis and floating point algebra round-off*

@@img-small [![DOI](https://zenodo.org/badge/136759772.svg)](https://zenodo.org/badge/latestdoi/136759772) @@

This package is intended to help provide a complementary detailed analysis of polynomial rounding error estimates using newly defined local and global characteristic methods.
Using automated testing of different polynomial forms, an optimal expression form can be determined.
The methods used include a Simpson-Stieltjes integral method to estimate error bound discrepancy and a computationally efficient characteristic method.
The conclusions of the associated research (to be published by Advances in Engineering Mathematics) indicate the [`SyntaxTree`](https://github.com/chakravala/SyntaxTree.jl)`.exprval` method can be used to select optimal numerical code for polynomial basis functions with the [Reduce.jl](https://github.com/chakravala/Reduce.jl) symbolic rewrite package for the Julia language, which
is based on high-level code generation and macros operating on abstract syntax trees.
Due to the computational simplicity of the expression value method in comparison to the floating point error bound Simpson-Stieltjes integral estimation method, the expression value method is the demonstrably faster, more efficient, and equally reliable method for determining the optimal expression form characterization.
The purpose of this package is to help with the analysis of the characteristic methods and to explore the local properties of the Wilkinson-type error bounds on the floating point pseudo-algebra for polynomials.

## [VerTeX.jl](https://github.com/chakravala/VerTeX.jl)

*Typeset scattered graph data rewriter based on LaTeX nodes*

@@img-small [![DOI](https://zenodo.org/badge/124144717.svg)](https://zenodo.org/badge/latestdoi/124144717) @@

This project is a prototype concept for maintaining a body of research and citations via a computational graph database.
The `VerTeX` typeset scattered graph data rewriter is based on a new graph data format called VerTeX, which parses and generates LaTeX documents from nodes.
Current specifications are concerned with how to construct new documents from theorems and definitions using graph data.
This enables research collaborators to maintain databases of LaTeX nodes. The `VerTeX` julia package automatically parses this database of LaTeX nodes to extract citations and references. 
This system can also generate graph diagrams depicting the inter-relationships and dependencies of definitions, theorems, calculations, references, and results.

![lec-notes.png](/img/lec-notes.png)

## [Math Notes](https://github.com/chakravala/Math-Research-Notes)

*Theorems, Definitions, Papers, Research*

[![Build Status](https://travis-ci.org/chakravala/Math-Research-Notes.svg?branch=master)](https://travis-ci.org/chakravala/Math-Research-Notes)
[![DropBox](https://img.shields.io/badge/download_PDF-DropBox-blue.svg)](https://www.dropbox.com/sh/tphh6anw0qwija4/AADeLFJZZrm2jwCQzVebd93ba)
[![Join the chat at gitter](https://badges.gitter.im/Math-Research-Notes/Lobby.svg)](https://gitter.im/Math-Research-Notes/Lobby?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

Repository of chakravala/Michael's public notes.
Use the DropBox link to access the most up-to-date PDF, which is automatically updated in tandem with the github repo.

## [Dream Scatter](https://music.crucialflow.com)

![card.jpg](/img/Dream-Scatter-Card-45-x.jpg)

~~~
<iframe style="border: 0; width: 540px; height: 877px;" src="https://bandcamp.com/EmbeddedPlayer/album=2675505715/size=large/bgcol=333333/linkcol=4ec5ec/transparent=true/" seamless><a href="http://music.crucialflow.com/album/transient-phase">Transient Phase by Dream Scatter</a></iframe>
<iframe style="border: 0; width: 540px; height: 877px;" src="https://bandcamp.com/EmbeddedPlayer/album=2136683033/size=large/bgcol=333333/linkcol=ffffff/transparent=true/" seamless><a href="http://music.crucialflow.com/album/spectral-radius">Spectral Radius by Dream Scatter</a></iframe>
~~~

-->
