# Catogies of Tensors



Here we explore tensors through the lens of their associated categories.  In fact we have already made the most important point by saying _categories_ instead of only one category.  This is an essential and somewhat distinctive quality of tensors as compared to most other forms of algebraic structures. For example, there is only one a priori notion of homomorphisms of groups, or of rings.  And while non-associative algebras boast concepts of homomorphisms and Albert's homotopisms the later simply generalize homomorphisms leading to a larger category.  For tensors the categories that have appeared in the literature are inequivalent and do not in general embed one into another.

## Tensors and Tensor Spaces
Throughout we fix a commutative unital ring $K$.  All $K$-modules
are unital and by default left-sided, though by commutativity of $K$ we can relax this condition.

**Definition.** A **tensor space** $T$ is a $K$-module equipped with a $K$-linear map 
$$\langle \cdot|:T\to \hom(V_{\upsilon}\otimes\cdots \otimes V_1,V_0)$$
Elements $t\in T$ are called **tensors**.  The modules
$V_{\upsilon},\ldots,V_0$ are said to **frame** $T$ and $\upsilon+1$ is the **valence**.

At this point it would be customary to prescribe the morphisms on a tensors spaces and thus prescribe a category.  However, there is no agreement on the proper definition of morphisms between tensors and indeed there are in general several choices whose associated categories turn out to be non-equivalent.  So we begin with two of the leading contenders.

## Homotopisms

**Definition.** Given tensor spaces $\langle \cdot|:T\to \hom(V_{\upsilon}\otimes \cdots\otimes V_1, V_0$ and 
$(\cdot|:S\to \hom(U_{\upsilon+1}\otimes\cdots\otimes U_1,U_0)$,  a **homotopism** is a sequence $\phi_a:V_a\to U_a$ such that
$$\phi_0\langle t|v_{\upsilon},\ldots,v_1\rangle = (s|\phi_{\upsilon}v_{\upsilon},\ldots,\phi_1 v_1).$$

## Cohomotopisms

## Allegories

## Multifunctors

**Definition.** Given categories $\mathcal{V}_0,\ldots,\mathcal{V}_{\upsilon}$, a **multifunctor** is a (covariant) functor 
$$F:\mathcal{V}_{\upsilon}\times \cdots \times \mathcal{V}_0\to \mathsf{Set}.$$

We will be especially interested in examples where the $\mathcal{V}_a$ are module categories, or their opposites.  Let us explore our main example.

### Example with multiadditive maps.
Take $\mathsf{Ab}$ to be the category of abelian groups and $\mathsf{Ab}^{\circ}$ its opposite category.    Define 
$$F:\mathsf{Ab}^{\circ}\times\cdots\times \mathsf{Ab}^{\circ}\times \mathsf{Ab}\to \mathsf{Set}$$
where on objects $V_a\in \mathcal{V}_a$,
$$F(V_{\upsilon},\ldots,V_0) = \hom(V_{\upsilon},\cdots \hom(V_1,V_0)\cdots)$$
and on morphisms $\phi_a:V_a\to U_a$,
$$F(\phi_{\upsilon},\ldots,\phi_0)(\langle t|:V_{\upsilon}\nearrow \cdots \nearrow V_0) $$
$$= \phi_0\langle t|\phi_{\upsilon}\times\cdots\times \phi_1.$$

**PENDING** details and examples.

## References



* U. First, J. B. Wilson, **Tensor Allegories, Multifunctors and Oviles**, (preprint) 2014.
* U. First, J. Maglione, J. B. Wilson **A coorespondence between tensors, polynomials, and operators**, 2016-2018.
* *eMAG: experimental Multilinear Algebra Group** General purpose software developed for high-dimensional tensors.
  + J. Maglione, J. B. Wilson, 2016--present
  + with contributions from P.A. Brooksbank.  
  + `eMAGma`Multilinear algebra package for computer algebra system MAGMA. V1.x and higher on GitHub  under GPL. 
V1.0 in MAGMA System.
* J. B. Wilson **Division, adjoints, and dualities of bilinear maps,** Communications in Algebra 41 11 (2013) 3989-4008.  