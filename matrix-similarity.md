## 0. High-Level Overview 
In this paper, we classify all $n\times n$ matrix up to similarity. The dimension of generalized eigenspaces provide exact the invariants needed. For a $\lambda$ as eigenvalue of $A$, we set

$$
d_k=\dim \ker(A-\lambda I)^k
$$

In practice, to determine whether $A\text{ similar to }B$, first to determine whether they share the same eigenvalues($\mathbb{F}$ is algebraic closed). If they do, the similarity is completely characterized by criterion

$$
A \text{ and } B \text{ are similar over } F \iff d_k^A(\lambda) = d_k^B(\lambda) \text{ for every eigenvalue } \lambda \text{ and every } k \ge 1.
$$

Thus, we can test the similarity of $A$ and $B$ by comparing $(d_1^A(\lambda),d_2^A(\lambda),\dots)$ and $(d_1^B(\lambda),d_2^B(\lambda)\dots$ of each $\lambda$

In fact, it's unneccessary to examine each $k$, it suffices to compare $(d_1,\dots,d_m)$, where $m=\left\lfloor  AM(\lambda)/2  \right\rfloor$. For matrix with some specific structure, we can take one step further. 

## 1.Introduction
Consider the following two $7\times7$ matrices

$$
\begin{align}
A=J_3(0)\oplus J_3(0)\oplus J_1(0) \\
B=J_3(0)\oplus J_2(0)\oplus J_2(0)
\end{align}
$$

They share the same characteristic polynomial, minimal polynomial, rank, trice, determinant, geometric multiplicity. But they are not similar, even though they share so much invariants.

This leads to a natural question: how much information is needed to determine the similarity?

We learned that a neccessary and sufficient criterion is to compare their elementary divisor, but complicated process to get elementary divisors of matrix brings about so much inconvenience. Our original approach to classify similarity is not good enough from computational perspective, thus we seek for a easier way to determine the similarity class of a matrix.
$d_k^A,=d_k^B$ for every $k=1,2,3,4$
## 2. A Criteria for Similarity

>[!note] Theorem 1
>
>Let $\mathbb{F}$ be a field, let $n\geq1$ be an integer and let $A,B\in M_n(\mathbb{F})$ and share the same eigenvalue. Suppose characteristic polynomials of $A$ and $B$ split completely into linear factors over $\mathbb{F}$(in particular, this holds automatically when $\mathbb{F}$ is algebraically closed). For every eigenvalue $\lambda$, define 
>
> $$
\begin{align}
d_k^A(\lambda)=\dim \ker(A-\lambda I)^k
\end{align}
> $$
> 
> $$
\begin{align}
A \text{ and }B \text{ are similar }\iff d_k^A(\lambda)=d_k^B(\lambda)
\end{align}
> $$
> 
for every eigenvalue and $k\in \{ 1,\dots,n \}$
>
> * The ascending chain of kernal $\ker(A-\lambda I)^k$ must stabilize by $k=n$. Note that $$\{0\} \subseteq \ker(A - \lambda I_n) \subseteq \ker\!\left((A - \lambda I_n)^2\right) \subseteq \cdots \subseteq \mathbb{F}^n.$$ and once $\ker(A-\lambda I)^k=\ker(A-\lambda I)^{k+1}$,  we have $\ker(A-\lambda I)^k=\ker(A-\lambda I)^{k+r}$ for every $r\in \mathbb{N}$

Proof.

（$\implies$)

This direction is straighforward, as 

$$
A=P^{-1}BP\implies (A-\lambda I)^k=P^{-1}(B-\lambda I)^kP
$$

$(A-\lambda I)^k$ and $(B-\lambda I)^k$ are similar and hence share the same nullity

($\impliedby)$

For the reverse side, we prove $J_A$ and $J_B$ are differ only by permutation of Jordan blocks. By transitivity of similarity, show the desired result.

Claim: $d_k^A(\lambda)-d_{k-1}^A(\lambda)$ is exactly the number of Jordan blocks of $J_A$ for eigenvalue $\lambda$ of size at least $k$
Pf. 
$$
\begin{align}
d_k^A(\lambda)-d_{k-1}^A(\lambda)=&\dim\ker(A-\lambda I)^k-\dim\ker(A-\lambda I)^{k-1} \\
=& \dim\ker(J_A-\lambda I)^k-\dim\ker(J_A-\lambda I)^{k-1}
\end{align}
$$
$$
(J_A-\lambda I)^k=\bigoplus_i(J_{m_i}(\mu_i)-\lambda I)^k
$$
Thus
$$
\dim\ker(J_A-\lambda I)^k=\sum_i\dim\ker(J_{m_i}(\mu_i)-\lambda I)^k
$$
If $\mu_i\neq \lambda$,  $(J_{m_i}(\mu_i)-\lambda I)^k$ is upper triangular matrix with nonzero diagonal entries, hence the block is invertible and has zero nullity, contributing zero to $\dim\ker(J_A-\lambda I)^k$
If $\mu_i=\lambda$, $J_{m_i}(\mu_i)-\lambda I=J_{m_i}(0)$. For $k< m_i$ 
$$
\operatorname{rank}(J_{m_i}(\mu_i)-\lambda I)^k=m_i-k, \dim\ker(J_{m_i}(\mu_i)-\lambda I)^k=k
$$
For $k\geq m_i$,we have $J_{m_i}(0)^k=0$ $\dim\ker(J_{m_i}(\mu_i)-\lambda I)^k=m_i$
Therefore,
$$
\dim\ker(J_{m_i}(\mu_i)-\lambda I)^k-\dim\ker(J_{m_i}(\mu_i)-\lambda I)^{k-1}=
\begin{cases}
1,k<m_i \\
0,k\geq m_i
\end{cases}
$$
This establishes the claim

Consequently, the number of Jordan blocks of $J_A$ for eigenvalue $\lambda$ is precisely 

$$
[d_k^A(\lambda)-d_{k-1}^A(\lambda)]-[d_{k+1}^A(\lambda)-d_{k}^A(\lambda)]=2d_k^A(\lambda)-d_{k-1}^A(\lambda)-d_{k+1}^A(\lambda)
$$

As $d_k^A(\lambda)=d_k^B(\lambda)$, $J_A$ equals to $J_B$ up to permutations of blocks, thus similar. By transitivity of similarity, $A$ is similar to $B$

>[!tip] Remark
> Since we have Theorem 1, we can classify $A$ whose characteristic polynomials completely splits into linear factors of $\mathbb{F}$, i.e. characterize $A$ by the dimension of its generalized eigenspaces

## 3. The least sufficient information

Although Theorem $1$ provides a complete criterion to determine the criterion for similarity, it raises another question. Is it really necessary to compute $d_k^A(\lambda)$ from $1$ to $n$ for each eigenvalue? Can we simplify our algorithm one step further?

In fact, for each eigenvalue, only the first $\lfloor AM(\lambda)/2 \rfloor$ $d_k^A(\lambda)$ is needed to compute. The following Proposition illustrate that.

>[!note] Proposition 2
>Let $\lambda$ be an eigenvalue of matrix $A$. Define $d_k^A(\lambda)$ the same way as we did in Th'm 1, and let $m=\left\lfloor  AM/2  \right\rfloor$, then $d_1,\dots,d_{m}$ uniquely determine the Jordan blocks of $J_A$ for $\lambda$ ($AM>1$, as the case $AM=1$ is trivial)

Claim: there's at most one Jordan block of $J_A$ for $\lambda$ with size larger than $m$
Suppose, for contradiction, there exists two Jordan blocks for eigenvalue $\lambda$, $J_{m_i}(\lambda),J_{m_j}(\lambda)$ with size larger than $m$, then 
$$
m_i+m_j\geq 2 （\left\lfloor  \frac{AM}{2}  \right\rfloor  +1)>AM
$$
This contradicts the fact that the sizes of all Jordan blocks for $\lambda$ sum over to $AM$
This establish the claim

Since $2d_k^A(\lambda)-d_{k-1}^A(\lambda)-d_{k+1}^A(\lambda)$ is exactly the number of Jordan blocks with size $k$, all Jordan blocks for $\lambda$ with size smaller than $m$ is uniquely determined. Also, we know the number of rest Jordan blocks with size $\geq m$ by the value of $d_m^A(\lambda)-d_{m-1}^A(\lambda )$
The case $m=1,i.e.\ AM\leq3$ is trivial, so we set $AM>3$

Let $\{ J_{m_k}(\lambda) \}_{k=1}^l$ be all Jordan blocks for $\lambda$ and $m_1\leq m_2\leq\dots\leq m_l$, and $p$ be the largest number such that $m_p< m$. Then $\sum_{k=1}^lm_k=AM(\lambda)$
1. $\sum_{k=1}^pm_k=AM(\lambda)$, as all Jordan blocks for $\lambda$ with size less than $m$ is uniquely determined, all Jordan blocks of $J_A$ for $\lambda$ is uniquely determined
2. $\sum_{k=1}^pm_k<AM(\lambda)$, then there exists Jordan blocks of size larger or equal to $m$.  
$$
2m+1\geq K=AM-\sum_{k=1}^p=\sum_{k=p+1}^lm_k\geq m
$$
For $K=2m+1$, either there exists two Jordan blocks with $m+1$-size and $m-$size or one Jordan block with $2m+1-$size. These two cases is distinguished by $d_m^A(\lambda)-d_{m-1}^A(\lambda)$
For $K=m$, $m$-size Jordan block is precisely all Jordan blocks with size $\geq m$
For $K=2m$, there exists two Jordan block of size $m$ or one of $2m-$size. Which case occurs is determined by $d_m^A(\lambda)-d_{m-1}^A(\lambda)$
For $2m>K>m$, $K$-size Jordan block is exactly all Jordan blocks

Therefore, all Jordan blocks are determined

>[!Caution] Remark
>The preceding given information is the least information needed to determine similarity class, otherwise we have counter-example, i.e. $d_1,\dots d_{m-1}$ fails to distinguish non-similar matrices

Consider the following two $4 \times 4$ matrices

$$
\begin{align}
A & = J_3(0) \oplus J_1(0), \\
B & = J_2(0) \oplus J_2(0).
\end{align}
$$

Here $AM(0) = 4$ and $m = \left\lfloor 4/2 \right\rfloor = 2$. If we only compare up to $d_{m-1} = d_1$, both matrices give $d_1^A(0) = d_1^B(0) = 2$. However, $d_2^A(0) = 3 \neq 4 = d_2^B(0)$, so $A$ and $B$ are not similar.




## 4. Further Reduction for Matrices with Specific Structure

The first 3 chapters managed to classify matrices whose characteristic polynomial may completely splits into linear factor. For each eigenvalue, we compute $d_1,d_2,\dots$ up to $k=\lfloor AM/2 \rfloor$. 

Proposition 2 serves as a universal upper bound. However, in practice, to determine whether another matrix $B$ lies in similarity class of $A$, it's entirely unnecessary to compute $d_k$ from $1$ to $\lfloor AM/2 \rfloor$ by the book. Once we spot some specific features of $d_k$, we may stop computation then effortlessly claim their similarity. We show the earliest possible stopping point in Proposition 3

Moreover, for a matrix with some specific structure, each element in its similarity class share the same feature, which may simplify the computation required. Proposition 4 and 5 demonstrate that.

>[!note] Proposition 3
>Let $\lambda$ be eigenvalue of $A$. Define $\lambda$ same as in Theorem 1. Then $d_1,\dots,d_k$ uniquely determine all Jordan blocks of $A$ for $\lambda$ if and only if 
 >$$
 d_k-d_{k-1}\leq1\text{ or  }AM(\lambda)-d_k\leq1
 >$$

Pf. 

$(\implies)$
Suppose, for contradiction
$$
d_k-d_{k-1}\geq2,AM(\lambda)-d_k\geq2
$$
One could spot there exists at least two different cases for determined $d_1,\dots,d_k$



$(\impliedby)$

If $d_k-d_{k-1}\leq1$, the number of Jordan blocks of $J_A$ for size $\geq k$ is less or equal to $1$, then we easily determine all Jordan blocks for size $\geq k$ by applying the technique we used in Proposition 2

If $AM(\lambda)-d_k\leq1$. We proved in Theorem 1 that $\{ J_{m_i}(\lambda) \}_{i=1}^l$ contribute $m_i$ to $AM(\lambda)$ and $\min\{ m_i,k \}$ to $d_k$. If $k$ is large enough, overtaking each $m_i$, then the Jordan block is uniquely determined. For $k\leq m_{i_l}$

$$
AM(\lambda)-d_k=\sum_{i=u}^l (m_i-k)\leq1
$$
where $1\leq u\leq l$ is the smallest integer such that $m_u\geq k$, meaning that $m_u,\dots,m_{l-1}=k$ and only $m_l$ may possibly have size $k+1$
As we determined the number of each blocks of size $<k$ by $d_1,\dots ,d_k$, all Jordan blocks except $J_{m_{l}}(\lambda)$ are determined. Then $m_l$ can be further determined by $AM(\lambda)$

For diagonalizable or cyclic matrix, to determine its similarity class, only characteristic polynomial is required.

>[!note] Theorem 4
>Suppose $A,B$ are both diagonalizable or cyclic
> $$
> A\sim B \iff p_A(x)=p_B(x)
> $$
>  * The similarity class of a diagonalizable matrix has diagonalizable elements.(As their Jordan form share some common features) 
>  The same holds for cyclic matrices 

Pf.
For diagonalizable matrices, each Jordan block has 1-size. For cyclic matrix, each Jordan block has the largest possible size, i.e. each eigenvalue has exactly one Jordan block.
Thus 
$$
p_A(x)=p_B(x)\iff J_A\sim J_B\iff A\sim B
$$

If geometric multiplicity of each eigenvalue for a matrix is small enough, we can take one step further to reduce our required computation, as number Jordan blocks of each eigenvalue is strictly restricted and this case may be approximately seen as semi-cyclic matrices.

>[!note] Theorem 5 
> Suppose characteristic polynomial of matrix $A$ and $B$ completely splits into linear factors, and that the geometric multiplicity of each eigenvalue is at most $2$ for both matrix, then
>  $$
>  A\sim B\iff \begin{cases}
>  p_A(x)=p_B(x) \\
>  m_A(x)=m_B(x)
>  \end{cases}
>  $$

Pf. 
($\impliedby$)
We know that Jordan form and elementary divisors has a $1-1$ correspondence. From $p_A(x)$, we know the sum of all exponents for each eigenvalue. From $m_A$, we know the highest exponents. As each eigenvalue has at most two elementary divisor, we know the rest power. Hence elementary divisors of $A$ and $B$ is coincide, then they are similar

>[!Caution] Upper Bound of GM cannot be adjusted
>At the start of the paper, we introduce a counter-example for the case 
>$GM(\lambda)=3$. The upper boud for GM can't be relaxed


## 5. Generalization to arbitrary field

Overall, although we didn't claim $\mathbb{F}$ to be closed, we generally regard $\mathbb{F}$ to be a closed field, as we assume $p_A(x)$ totally splits into linear factors in the first 4 chapters
However, if $p_A(x)$ cannot be completely decomposed into linear factors, our previous discussion may fail. It is natural to ask whether is there some approaches to remove the given assumption. Generally, we demonstrate 2 different ways to handle the non-splitable case.

**Approach 1——Field Extension**
We extend $\mathbb{F}$ to $\bar{\mathbb{F}}$. Then by our preceding discussion, we characterize the similarity class of matrix over $\mathbb{\bar{F}}$. Since similarity relations remains unchanged, after restricting to $\mathbb{F}$, the similarity property still holds


**Approach 2——Generalized Nullity Sequence**
Over a field $\mathbb{F}$, suppose characteristic polynomial $p_A(x)$ splits completely into linear factors
$$
 p_A(x)=\prod_i(x-\lambda_i)^{a_i}
$$
 We claim the similarity class is totally determined by the dimension of its generalized eigenspace
 When $p_A(x)$ fails to completely splits, though we cannot find its generalized eigenspaces, a generalized nullity sequence works 

>[!note] Theorem 6
>Let $A,B\in M_n(\mathbb{F})$ and share the same characteristic polynomial 
> $$
p_A(x)=p_B(x)=\prod_{i=1}^rf_i(x)^{a_i}
> $$
where $f_i(x)$ are pairwise monic irreducible factors. Define
>  $$
d_k^A(f_i)=\frac{\dim\ker f_i(A)^k}{\deg f_i(x)}
> $$
where $i\in \{ 1,\dots,r \}$
Then  
> $$
A\sim B\iff d_k^A(f_i)=d_k^B(f_i)
> $$
for every $k\in\{ 1,\dots,n \},i\in \{ 1,\dots,r \}$

Pf.

($\implies$)
$$
A=P^{-1}BP\implies f_i(A)^k=P^{-1}f_i(B)^kP
$$
Therefore, $f_i(A)^k$ and $f_i(B)^k$ share the same nullity for every $i,k$

($\impliedby$)
Conversely,
Claim: 
Fix a irreducible factor $f$ of the characteristic polynomial. Suppose the elementary divisor of $f$ are
$$
f^{m_1},f^{m_2},\dots,f^{m_l}
$$
Regard $V=\mathbb{F}^n$ as a finitely generated $\mathbb{F}[x]$-module, where $f(x)v=f(A)v$ As $\mathbb{F}[x]$ is a PID, by structure theorem
$$
V\cong V_f \oplus \bigoplus _{g\neq f}V_g
$$
Claim: On each $V_g$, where $g$ coprime to $f$, $\ker f(A)^k=\{ 0 \}$ 
Pf.
Every nonzero element $v\in V_g$ lies in a primary component matching $\mathbb{F}[x]/(g(x)^m)$. And $v=h(A)v_0$, where $\bar h\in \mathbb{F}[x]/(g(x))^m,g(A)^mv_0=0$. We show 
$$f(A)^kv=f(A)^kh(A)v_0\neq0$$
By Bezout's identity, we have 
$$
u(A)f(A)^k+w(A)g(A)^m=I
$$
Applying on $v$, deriving 
$$
\begin{align}
u(A)f(A)^kh(A)v_0+w(A)g(A)^mh(A)v_0 & =v \\
u(A)f(A)^kh(A)v_0&\neq0 
\end{align}
$$
This establish the claim.

Now we examine $\ker f(A)^k$ on $V_f$
By Structure Theorem, we have 
$$
V_f\simeq\bigoplus_{j=1}^l\mathbb{F}[x]/(f^{m_j})
$$
For simplicity, consider $V_{f,1}\simeq \mathbb{F}[x]/(f^{m_1})$
every element $v\in V_{f,1}$ can be expressed as $p(A)v_0$, where $\bar p(x)\in \mathbb{F}[x]/(f^{m_1})$, $f^{m_1}(A)v_0=0$
Therefore, 
$$
\begin{align}
 & f(A)^kv=0 \\
\iff &  f(A)^kp(A)v_0=0 \\
\iff &  f^{m_1}(x)|f^k(x)p(x)
\end{align}
$$
For $k<m_1$, we require $f^{m_1-k}(x)|p(x)$. Meaning $\exists q(x)\in \mathbb{F}[x]$, s.t. 
$$
p(x)=q(x)f^{m_1-k}(x)
$$
Therefore, the set of all possible value for $v$ forms the following set  $$\{ v=q(A)f^{m_1-k}v_0:q=0 \text{ or } q(x)< k\deg f \}$$which has dimension $k\deg(f)$. Therefore, $\dim\ker f(A)^k|_{V_{f,1}}=k\deg(f)$

For $k\geq m_1$, the above condition holds without any additional requirement. Therefore, $\dim\ker f(A)^k|_{V_{f,1}}=\dim V_{f,1}=m_1\deg(f)$

For every other cyclic subspace $V_{f,j},1\leq j\leq l$, we also have 
$$
\begin{align}
\dim\ker(f(A)^k)|_{V_{f,j}}&=\min\{ m_j,k \}\deg(f) \\
\implies d_k^A(f_i)&=\sum_{j=1}^l\min\{ m_j,k \}
\end{align}
$$
Hence, $d_k^A(f_i)-d_{k-1}^A(f_{i})$ is exactly the number of elementary divisor whose exponent $\geq k$. By the similar argument as in Proof of Theorem 1, $A$ and $B$ share exactly same elementary divisor, so they are similar

>[!tip] Corrollary 7
> Under the assumptions of Theorem 6, let $f$ be a monic irreducible factor of the characteristic polynomial with multiplicity $a$. Then:
> (i) The first
> $$
> \left\lfloor \frac{a}{2} \right\rfloor
> $$
> generalized nullities uniquely determine all elementary divisors for $f$.
> (ii) The first $k$ generalized nullities uniquely determine these elementary divisors if and only if
> $$
> {d_k - d_{k-1} \le 1 \quad \text{or} \quad a - d_k \le 1.}
> $$

Pf.
Both statements follow directly from Proposition 2 and 3
