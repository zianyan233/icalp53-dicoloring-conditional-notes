# The ramp LP and a geometric obstruction in the space of DAGs

**Research notes. Unrestricted status: UNSOLVED.** The target is the separate vertex-count exponent question in §4 of Chalermsook, Gahlawat, Klingelhoefer, Newman and Tang, [Hardness and Approximation for Coloring Digraphs](https://doi.org/10.4230/LIPIcs.ICALP.2026.53), not either numbered question. This reduction requires neither a good hidden law nor a proposed public partition as input.

## 1. Alternative

Let n≥1, h=1+floor(log₂ n), k=100, r=k ceil(log₂(2k)), L=ceil(n^(47/100)), B the smallest power of four at least 16h³. For every fixed positive integer d, there is a deterministic polynomial-time algorithm on a digraph promised to be 2-dicolorable which produces one of the following.

1. A dicoloring with O(n^0.49) colors.
2. A nonempty induced subgraph of order m and a rational positive semidefinite matrix Q on this subgraph such that
       tr Q + m max_i Qii = 1,
       (B 1_U − 1)ᵀ Q (B 1_U − 1) > L            for every induced DAG U,
   and rank Q > d. Here 1 is the all-ones vector. The inequality includes the empty DAG. In particular m>L, since Cauchy gives 1ᵀQ1 ≤ m tr Q. The certificate comes with a rational dual of a linear program of polynomial size; it does not require checking exponentially many DAGs.

There is more information than just a rank estimate: for **every** DAG S, not necessarily maximal, the column space of Q contains a direction with a positive threshold set A satisfying

    |A| − B |A∩S| > K,                       K = floor(√(mL)/2).

A direction exists separately for each S; it need not be the same direction. With S equal to one color class, this yields a large, almost monochromatic set but does **not** give its position. In case 2 the search has also failed for a prescribed polynomial list of directions or subspaces of dimension at most d, as described in §5. Neither a bound on rank nor a way to efficiently enumerate all relevant threshold sets in unbounded rank is proved.

## 2. An elementary separation procedure

At an induced input W of order m let D_t=(4B)^(t+1), D=D_r=4^e, e=(r+1)log₄(4B), T=floor(m^(1/(2k))), g=64·16^(e+k), J=gT. Use η=1/D. A rational LP has variables d_i≥1 with Σd_i≤2m, and coordinates 0≤p_i,q_ui,b_uij≤1, −B≤a_ij≤B. Put g_ij=p_j−p_i+a_ji−a_ij, unrelated to the scale g. Require

    J Σ_{v≠u} q_uv ≤ m,                                      all u,
    g_ij ≥ 0,     B (b_uij − q_uj) ≤ J g_ij,                   every arc i→j and every u.

These are all the LP constraints. There are O(m³) variables and rows, not a variable per walk. The all-zero assignment except d_i=1 is feasible. For tests t the following pairs (A_t,s_t) consist of a vector indexed by j and a scalar, both affine in these variables:

    root:     (B q_jj − 1, 1),
    rank i:   (a_ij, p_i),
    ramp ui:  (B b_uij − q_ui, q_ui).

There are N=1+m+m² tests. In addition to the LP, we seek the approximate perspective inequalities

    F_t := Σ_j A_tj²/d_j − L s_t ≤ η.

Set α_t=max(F_t,0), P=Σα_t², c_tj=A_tj/d_j. At the current point minimize the following linear function of another LP point z′ by rational linear programming:

    G(z′)=Σ_t α_t G_t(z′),
    G_t(z′)=2 c_t·A′_t − Σ_j c_tj² d′_j − L s′_t.

Stop successfully if P≤η², since then all the requested inequalities hold. Otherwise, if min G>0 use §3. If min G≤0, move a fraction θ=η²/(16 N H²) of the way to an optimal vertex z′, where H=m B²(1+2m)²+L. This remains in the LP.

Here is the exact progress check. At z_θ=(1−θ)z+θz′,

    F_t(z_θ) = (1−θ) F_t(z) + θ G_t(z′) + θ² Σ_j (A′_tj−c_tj d′_j)²/d_{θ,j}.

This follows by completing squares at A_tj=c_tj d_j. The absolute values of F_t and G_t and the last sum before multiplying by θ² are all ≤H since d_j,d′_j∈[1,2m], |A_tj|,|A′_tj|,|c_tj|≤B, s_t,s′_t∈[0,1]. Now (x+y)₊²≤ x₊²+2x₊y+y², and |θ(G_t−F_t)+θ²H|≤3θH. Thus
    P(z_θ) ≤ (1−2θ)P(z)+2θG(z′)+11Nθ²H² ≤ P(z)−θη².
There are O(N²H⁴/η⁴) iterations, a polynomial since the exponents are fixed. The LP is a fixed bounded rational polytope at this m; an optimal vertex can be found by polynomial-time rational LP and lexicographic tie breaking. Its encoding has polynomial length by determinant bounds independently of the current objective. Interpolating such vertices with one fixed rational θ grows the common denominator's bit length by polynomially many bits per step, so the whole calculation has polynomial bit complexity. The positive minimum can be recorded with a rational LP dual.

## 3. From the positive linear minimum to a single PSD obstruction

Every DAG U gives a point of the LP, for every allowed d′. Let I be its indicator and Y=B I−1. Choose a permutation R of 1,…,m increasing on arcs internal to U. Write x_i=R_i/m. Take

    p_i=I_i x_i,    a_ij=p_i Y_j,
    q_ui=I_u I_i 1_{x_u≤x_i} (1−J(x_i−x_u))₊,     b_uij=q_ui I_j.

Then q_ii=I_i. Apart from u, at most m/J entries in row u can be nonzero because ranks are distinct. The arc gap g_ij equals B I_i I_j(x_j−x_i). For b_uij>0 one has x_u≤x_i<x_j and the positive part ramp loses at most J(x_j−x_i) between i and j. If b_uij=0 the constraint is automatic. Hence the assignment is feasible. In each test A′_t=f_tY and s′_t=f_t for f_t equal to 1,p_i or q_ui; in particular s′_t≥f_t². No independence or global sign law is used.

Define Q₀=Σ_t α_t c_t c_tᵀ. Its trace is positive: P>η², so some α_t>0, forcing A_t≠0. For every possible U the LP's positive minimum, applied at d′=1+m e_i, implies

    L (tr Q₀ + m (Q₀)ii) < Σ_t α_t (c_t·Y)² = Yᵀ Q₀ Y.

Indeed 2L f_t(c_t·Y)−L² s′_t≤(c_t·Y)² for each t. Pick i attaining the maximum diagonal and divide Q₀ by the positive denominator tr Q₀ + m max_i (Q₀)ii to get Q. The proof is simultaneous for all U, not a separation of one chosen coloring. A related fractional consequence is that (z−1)ᵀQ(z−1)>L−B²/4 when 0≤z_i≤B and supp z is acyclic. Independently rounding z_i to 0 or B preserves the mean and adds Σ Qii z_i(B−z_i)≤B²/4 to expected energy. Equivalently the energy plus this diagonal correction is affine separately in each coordinate and may be rounded down one coordinate at a time.

## 4. Rounding a good ramp system

Set M=(262144 D²g²+32D)(L+1), Z=max(M,16·16^(2k),1). On a current instance W seek an acyclic subset of size at least m^(1−1/k)/(64Z), or a propagated obstruction. A singleton suffices if m≤64Z. Otherwise 4T·16^k < m since T≤√m and m>16·16^(2k). All constants other than m,T,J are fixed from the original order n.

First keep vertices with d_j≤8. The number removed is at most m/7 by Σ(d_j−1)≤m. On the kept set U, every row satisfies Σ_{j∈U} A_tj²≤8(Ls_t+η). In particular at most 32(L+1) roots have q_jj<1/(2B). On each row i let a mark be 32D J |a_ij|≥1. At most 8192 D²J²(L+1) entries with j∈U are marked. For i∈U flag j∈U if either of a_ij,a_ji is marked. The total number of flags is at most 16384 D²J²(L+1)m. Discard from U the bad roots and vertices with more than 262144 D²J²(L+1) flags. These two discards together cost at most m/8 by the size assumption. The largest parity class of floor(8DJp_i) among the survivors therefore has at least m/3 vertices. Call that class W′.

While the unused portion A⊆W′ is nonempty, choose u in a highest band floor(8DJp_u) in A and define nested sets

    C_t={i∈A : band(i)=band(u), q_ui D_t ≥1}.

They contain u, and J|C_r|≤J+Dm by the off-diagonal row constraint. Hence 2T·16^k |C_r|<m by the scale lemma Dynamic.stop from Hierarchy.lean (D=4^e≤8·16^e). There is a t<r with
    (16|C_{t+1}|)^k ≤ m |C_t|^(k−1).
This is Dynamic.growth, using m≤(2T)^(2k) and 2k(k−1)^r≤k^r. The latter follows from (k/(k−1))^k≥1+k/(k−1)>2. Also |C_t|≤m/2.

For i∈C_t let v=q_ui≥1/D_t. Of all j∈U at most 32(L+1)D_t have 2 D_t B b_uij≤1. Indeed then B b_uij≤v/2, so each costs v²/4 in the ramp row's sum of squares on U, at most 8(Lv+η) in total. Here η≤v; the factor D_t is necessary. This argument makes no assertion about independence of successive choices or repeated visits.

Consider an arc i→j in A with i∈C_t, j not flagged by i and not one of these exceptional j. Then DJ|a_ji−a_ij|<1/16. Nonnegativity of g_ij rules out dropping two bands, since such a drop would give DJ(p_i−p_j)>1/8. By maximality of u and equal parity, j is in the same band. Thus Jg_ij≤1/(4D), and
    q_uj ≥ b_uij − Jg_ij/B > 1/(2BD_t) − 1/(4BD) ≥ 1/D_{t+1}.
Consequently j∈C_{t+1}. In total each i∈C_t has at most M T² outneighbors of A outside that next set.

Recursively extract a DAG S on C_t meeting the size requirement; if the recursion returns an unresolved certificate, propagate it unchanged. Remove from A the set C_{t+1} and all outneighbors in A of S. Keep S. By the growth bound and |C_t|^(k−1)≤(64 Z |S|)^k, the removed set costs at most
    16 Z T² |S| + M T² |S| ≤20 Z T² |S|.
The union of kept sets is acyclic: no arc leads from an earlier kept set to a later one. Since |W′|≥m/3, this union has at least m/(60 Z T²)≥m^(1−1/k)/(64Z) vertices. Sibling recursive subgraphs are disjoint and each has size at most half the parent, so the extraction procedure takes polynomial time. Each top-level success removes an actual induced DAG and uses one fresh color. Summing over dyadic sizes gives O(Z n^(1/k) log n) colors. Since Z=O(n^0.47 (log n)^c) for a fixed, very large c, this is O(n^0.49). The constants are not practical.

## 5. Finding the hidden prefix for low rank

If L<B² or h<16, we may return singleton colors on the original input, since this exceptional range of n is bounded by an absolute constant. Now suppose there is a certificate on an induced subgraph of order m. Fix any DAG S, and choose U⊆S minimizing E=(1−B1_U)ᵀQ(1−B1_U) among those subsets. This is a mathematical choice, not an algorithmic step. For c=Q(1−B1_U), adding i∈S∖U to U gives c_i≤B Qii/2, and removing i∈U gives c_i≥−B Qii/2. Hence

    B Σ_{i∈S} (c_i)₊ ≤ B Σ_{i∈U} c_i + B² tr Q/2
                     = Σ_i c_i − E + B² tr Q/2.

In particular Σ_i(c_i)₊ − BΣ_{i∈S}(c_i)₊ ≥ E−B² tr Q/2 > E/2. By Cauchy |c_i|²≤E Qii≤E/m. If every positive threshold set A_t={i:c_i≥t}, t>0, satisfied |A_t|−B |A_t∩S|≤K, summing over successive intervals between distinct positive values would bound the same difference by K max_i(c_i)₊ ≤ √(L E)/2 < E/2. This contradiction proves the prefix claim. The direction is a rational vector in the column span of Q. Neither approximate Gaussian directions nor a continuous nearest-point calculation are required.

For rank ≤d, take a rational column basis C of Q. Enumerate all positive threshold sets of Cw using hyperplanes (Cw)_i=1, absorbing the threshold into w. Any required positive threshold can be perturbed slightly downward to make the inequalities strict without changing the set (ties are kept as a whole). Enumerate strict sign patterns incrementally by rational LP, testing each strict system using a common slack variable in [0,1] whose maximum must be positive. The number at step t is at most Σ_{i=0}^d binom(t,i): adding a hyperplane splits at most as many cells as the arrangement restricted to that hyperplane, in dimension at most d−1. This also deals with coincident and degenerate hyperplanes. Thus for fixed d the enumeration takes polynomial time.

On each candidate set A greedily find and delete vertex-disjoint directed cycles of length ≤h² until none remain. Shortest cycles are obtained by unweighted shortest paths. For the prefix certified for a hidden color class S, every such cycle hits A∩S because the other hidden class is acyclic. The algorithm itself does not know either class. Total deletion costs at most h² |A|/B ≤ |A|/16. The remaining graph has no cycle of length ≤h². For α=4/5 the earlier ShortCore-proof.md guarantee applies: the needed R is at most 4h, since (5/4)^(4h) ≥2^h≥3h for h≥16, so 2R≤h². The girth-based extraction finds at least (|A|/2)^(4/5) vertices. Because |A|>floor(√(mL)/2), this is at least (mL)^(2/5)/4. It dominates m^(1−1/k)/(64Z): L≥n^0.47, Z≥L and L^(7/5)≥m^(3/5). Pick the largest valid DAG found. Thus a failed extraction produces an obstruction of rank greater than d. One can also try any polynomial list of low-dimensional rational subspaces and propagate the certificate only if those searches fail.

## 6. Explicit obstruction and limitation

The normalized discrepancy certificate itself is possible for promised 2-dicolorable graphs. In a directed three-cycle blowup, each layer of a vertices points completely to the next. Every DAG misses a whole layer. Let Qij=1/(6a) if i,j have the same layer, zero otherwise. Then tr Q=m max Qii=1/2, and the energy for any DAG is at least a/6=m/18, regardless of B. This example has rank three and is easy for the low-rank fallback.

A sparse version uses a=s² vertices in each layer, s prime, indexed by (x,y) over the field of s elements. Arcs go to all (u,xu+y) in the next layer. Both semidegrees are s; two layers together form one DAG, and the other layer is another. For U in one layer and V in the following with no U→V edge, |U||V|≤s³. Indeed if t_z is the number of U-neighbors pointing to z and U_x counts points in U with first coordinate x, then
    Σ_z (t_z−|U|/s)² = s|U|−Σ_x U_x² ≤s|U|.
This uses intersection size one for distinct slopes and zero for distinct parallels. Restricting to V yields the claim, including U empty. If every layer of a DAG had at least 2(floor(s^(3/2))+1) selected points, order the DAG topologically. From the latter half of each layer to the former half of its successor there must be some arc by the rectangle bound. The lower medians of the three layers would have to increase strictly around the cycle. Thus some layer has size ≤2(floor(s^(3/2))+1). The same Q gives energy at least
    [s²−2B(floor(s^(3/2))+1)]²/(6s²)
when the bracket is nonnegative. For B as above this is linear in m for sufficiently large s. Again, the displayed rank-three certificate is not a high-rank hardness example.

The remaining difficulty is to find a useful prefix or a comparably large DAG when only a high-rank certificate is supplied. Adding redundant tiny PSD directions can artificially raise the rank of a strict certificate, so high rank alone should not be treated as a lower bound. The promise gives a direction by applying §5 to a hidden color, but that color and the direction are not supplied. Neither a solution to the vertex-exponent problem nor a general impossibility proof follows from this alternative.

## 7. Verification boundary

SpreadTest.lean checks completed-square interpolation, positive-part merit descent under the explicit size hypotheses, the linear separating inequality, single-coordinate box rounding, the discrete tilted direction and prefix argument, the ramp inequality and rank-position count, trimming, closure and graph extraction with an explicit inductive child-DAG oracle. The linear-to-prefix theorem assumes the displayed strict separating condition on the DAG atoms. Instantiation of a polynomial-time rational LP solver, encoding lengths, the outer algorithm, hyperplane arrangement enumeration, sparse examples and asymptotic constants are mathematical arguments rather than a compiled solver. The exact Python script tests finite cases only. A certificate is not a counterexample to the original exponent question, and no full solution or priority claim is made.
