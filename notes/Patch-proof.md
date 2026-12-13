# Robust recovery on blocks, including high-rank witnesses

Continuation of SpreadTest-proof.md. **Unrestricted status: UNSOLVED.** No novelty claim. The point of the strengthening is to avoid mistaking a high algebraic rank caused by padding, or a direct sum of many small-rank obstructions, for a serious barrier in the earlier reduction. The rank bound for a single patch is no longer fixed.

## 1. The strengthened search

Keep n, m, B, L and Q from the ramp alternative, h=1+floor(log₂ n). Suppose there is a supplied partition of the m rows into H≤floor(n^(9/50)) patches, and on each patch P a rational matrix C_P of full column rank d_P≤floor(h/ceil(log₂(h+1))). These matrices may be different, even in dimension. Assume that a rational comparison matrix R has its rows on each patch of the form R[P,:]=C_P W_P for some W_P, and
    Σ_{i,j}|Qij−Rij| ≤ L/(512 B²).
This sufficient condition is easy to check on given matrices. It can be weakened to a certified uniform bound on ||(Q−R)y||₁ for ||y||∞≤1; no exact optimization of this norm is required.

Then the earlier algorithm can deterministically find a DAG of the requested recursive size in polynomial time. In particular, the unresolved alternative can exclude (i) rank Q≤floor(h/ceil(log₂(h+1))), (ii) every successful test in a polynomial list of proposed comparison matrices and patches, and (iii) even an *unknown* cover of the rows of Q by O(n^0.17) linear spaces of any fixed dimension. No smallness of the total rank is assumed for (ii) or (iii). Taking R=Q is allowed.

## 2. Relative ℓ₁ nets

For any full-rank rational k-by-d matrix C, d>0, build a basis v₁,…,v_d of its column space, each with ℓ₁ norm at most one, such that every vector of norm at most one in that space has expansion coefficients of absolute value at most two.

Start with the normalized columns. For coordinate j maximize and minimize the j-th coefficient on the unit ball in the column space. This is rational LP: use variables z for the represented point, fixed linear equations cutting out col C, and auxiliary bounds −t≤z≤t, t≥0, Σt≤1. The coefficient is a rational functional determined by a nonsingular d-row restriction of the current basis. If either absolute extremum exceeds two, replace column j by an attaining vertex vector and repeat. Use vertices of the **fixed** augmented polytope on (z,t), so encoding lengths are uniformly polynomial. The absolute determinant of the original invertible row restriction increases by a factor greater than two at each replacement, stays nonzero and is at most d! by entrywise bounds. Its starting value is a nonzero rational of polynomial bit length. There are only polynomially many replacements.

Use the coefficient grid [−2,2] in increments of 1/(256Bd), independently in each coordinate. Any unit ℓ₁ vector is within ℓ₁ distance 1/(256B) of one of the grid vectors, by rounding the coefficients. Include zero; if d=0 this is the only candidate. Per patch the enumeration size is at most (1024 B d+1)^d. Since B=O(h³) and d=O(h/log(h+1)), this is 2^O(h), polynomial in n. For each vector test all positive threshold sets on that patch. Note that neither signs nor norms of the hidden directions are required to generate the list.

## 3. One good patch, without guessing a tuple of directions

Let S be a hidden color class and retain the tilted vector c, energy E from §5 of the ramp proof. Put M=Σ_i c_i⁺. Then
    M≥Σ_i c_i>E/2,   ||c||₁≤2M,   B Σ_{i∈S} c_i⁺ ≤ M,
    max_i |c_i| ≤ D₀=√(E/m).
The witness takes the form c=Qy with y=1−B 1_U and ||y||∞≤B. Replacing it by Ry costs at most L/(512 B)≤M/(256B) in ℓ₁. On each patch, approximate the normalized nonzero restriction of Ry by the grid and rescale by the true local norm, using zero if it vanishes. This mathematical vector z satisfies
    ||z−c||₁ ≤ M/(256B) + (2M + M/(256B))/(256B) ≤ M/(32B).
The unknown rescaling preserves every positive threshold set of that patch after adjusting the threshold. No tuple across patches is enumerated.

Clip each z_i to [0,D₀], obtaining p_i. Since c_i⁺ lies in that interval, |p_i−c_i⁺|≤|z_i−c_i|. The clipping changes no positive threshold up to D₀. Thus
    Σ p_i − (B/2)Σ_{i∈S} p_i ≥ (M−M/(32B)) − (M/2+M/64) > M/4.
By the layer-cake argument on each patch, one grid vector has a threshold set A in that patch for which
    |A| − (B/2)|A∩S| > floor(√(mL)/(32H)).
Otherwise integrating the reverse bound on each patch up to D₀ gives at most √(LE)/32 ≤ E/32 ≤ M/16 for the preceding difference. This proof relies on an aggregate *relative* ℓ₁ approximation and a cap on the original scores. Requiring a relative error at every coordinate, or simultaneously searching all patch choices, would not be polynomial.

The recovered prefix has |A|>√(mL)/(32H) and |A∩S|<2|A|/B. As before remove disjoint cycles of length ≤h². At most 2h²|A|/B≤|A|/2 vertices are lost. Use ShortCore with a=19,b=20 on the remainder. For h≥40, R≤20h since (20/19)^(20h)≥2^h≥3h. Therefore 2R≤h². The remaining DAG has at least
    (√(mL)/(64 H))^(19/20) ≥ m^(19/40) n^(209/4000) / 64
vertices. Here 209/4000=(47/200−9/50)(19/20). This is at least m^(99/100)/(64Z): Z≥L≥n^(47/100), and 209/4000+47/100=2089/4000>99/100−19/40=2060/4000. Smaller h and L<B² form a finite range where singleton colors suffice as before. This proves the strengthened search.

## 4. Unknown covers by constant-dimensional flats

For a fixed d₀, enumerate spans of up to d₀ rows of Q. On the uncovered rows greedily take a span covering a maximum number of them, and make those rows the next patch. If O(n^0.17) spaces cover the rows, then one covers at least a 1/O(n^0.17) fraction of the current remainder; a basis of the rows it covers is enumerated. Hence O(n^0.17 log n) patches suffice, at most floor(n^0.18) for all sufficiently large n. The restriction of Q to each patch has row rank at most d₀, so Gaussian elimination yields its column-space basis. A single factor of n^0.17 cannot be traded for an arbitrary number of high-dimensional patches.

This last statement is deliberately *not* a claim that any rational matrix of rank O(n^0.17) has such a flat cover. For points in general position this implication would be false. We still do not have an unconditional procedure to recover an informative patch or direction in the high-rank, unstructured case.

## 5. Verification boundary

Patch.lean checks contraction by a bounded ℓ₁ basis, the effect of replacing Q by R, summing the groupwise errors, clipping with a shared cap and extracting a good positive threshold in one group after removing the unknown local scale. It uses the finite layer calculation from SpreadTest under a separate namespace. The final patch_cut theorem is conditional on the displayed estimates, including the weighted error premise and a global scale inequality; it is not an unconditional coloring theorem. Finding the LP basis, bounding the runtime, and the reductions to other modules are mathematical arguments, not a compiled implementation. The exact script checks two-dimensional polygonal basis updates, relative grid approximations and adversarial perturbations of the scores. These are independent finite checks only.
