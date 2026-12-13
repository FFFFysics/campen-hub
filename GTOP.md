

**표기** $I=[0,1]$, $\mathbb N=\{1,2,\ldots\}$, $D^n=\{x\in\mathbb R^n:\|x\|\le1\}$, $S^n=\{x\in\mathbb R^{n+1}:\|x\|=1\}$, $\partial D^n=S^{n-1}$ ($n\ge1$). ⇒ $D^0$ is one point, $D^1=[-1,1]$, $S^0=\{-1,1\}$. nbd = neighborhood, FIP = finite intersection property.

<a id="convergence"></a>

## 1. 수렴과 콤팩트성

### 1.1 수열·net·필터

- **수열과 directed set** — 수열: $\phi:\mathbb N\to X$, $x_n=\phi(n)$. Directed set: $A\ne\varnothing$ w/ reflexive, transitive $\le$ s.t. ∀ $\alpha,\beta\in A$, ∃ $\gamma\in A$ w/ $\alpha,\beta\le\gamma$.
  Examples: finite subsets of $X$ ordered by $\subseteq$ (upper bound $F\cup G$), open nbds of $x$ ordered by $\supseteq$ (upper bound $U\cap V$).
- **Net / eventually / convergence** — net $\phi:A\to X$, $A$ directed. Eventually in $U\subseteq X$ iff ∃ $\alpha_0\in A$ s.t. ∀ $\alpha\ge\alpha_0$, $\phi(\alpha)\in U$. $\phi\to x$ iff eventually in ∀ open nbd of $x$. Convergent iff ∃ limit $x\in X$. For seq., $A=\mathbb N$ w/ usual order. If $x_n\to x$, $x$ is also a seq. cluster pt (any tail contains terms in every nbd).
- **Eventually의 교집합** $\phi$ eventually in both $U,V$ ⇒ eventually in $U\cap V$. Pick $\gamma\ge\alpha_U,\alpha_V$ by directedness & use transitivity for ∀ $\alpha\ge\gamma$. Iteration handles finite intersections.
- **Seq. cluster pt** — $x$ is a cluster pt iff ∀ open nbd $U\ni x$ & ∀ $N\in\mathbb N$, ∃ $n\ge N$ s.t. $x_n\in U$.
- **Filter** — $\varnothing\ne\mathcal F\subseteq\mathcal P(X)$ w/ $\varnothing\notin\mathcal F$, $F,G\in\mathcal F\Rightarrow F\cap G\in\mathcal F$, & $F\in\mathcal F,\ F\subseteq H\subseteq X\Rightarrow H\in\mathcal F$. In particular $F\cap G\ne\varnothing$ as $\varnothing\notin\mathcal F$.
- **Nbd filter / filter convergence** — $\mathcal N_x=\{N\subseteq X:\exists U\in\tau,\ x\in U\subseteq N\}$. $\mathcal F\to x$ iff $\mathcal N_x\subseteq\mathcal F$. $\mathcal F'$ finer than $\mathcal F$ iff $\mathcal F\subseteq\mathcal F'$. A nbd itself may be nonopen.
- **Principal filter / filter basis** $\mathcal F_U=\{F\subseteq X:U\subseteq F\}$ for $U\ne\varnothing$. A basis $\mathcal B$ is a nonempty family of nonempty subsets w/ ∀ $B_1,B_2\in\mathcal B$, ∃ $B_3\in\mathcal B$ s.t. $B_3\subseteq B_1\cap B_2$. Supersets of members of $\mathcal B$ form a filter by this condition.
- **Net ↔ filter** For net $\phi$, $\mathcal F_\phi=\{F:\phi\text{ eventually in }F\}$ is a filter by upward closure & eventual intersections. For filter $\mathcal F$, index $\phi_{\mathcal F}(x,F)=x$ by pairs $F\in\mathcal F,\ x\in F$, ordered by reverse inclusion of $F$. $F\cap G\in\mathcal F$ gives a common upper bound. Tail at $(x,F)$ has image $F$, so $\mathcal F_{\phi_{\mathcal F}}=\mathcal F$. $\phi\to x$ iff $\mathcal N_x\subseteq\mathcal F_\phi$.

- **상수 수열의 극한** Finite $X$ ⇒ $U_y=\bigcap\{U\in\tau:y\in U\}$ open. $(x_n=p)\to y$ iff $p\in U_y$.
  - <a id="four-point"></a>$X=\{a,b,c,d\}$, $\tau=\{\varnothing,\{a\},\{a,b\},\{a,c\},\{a,b,c\},X\}$. $U_a=\{a\},U_b=\{a,b\},U_c=\{a,c\},U_d=X$. Constant $a$ has limit set $X$, constant $b$ has $\{b,d\}$. $X$ fails $T_2$ as $a\in U_a\cap U_b$.
  - $X=\{a,b,c\}$, $\tau=\{\varnothing,\{a\},\{a,b\},X\}$. $U_a=\{a\},U_b=\{a,b\},U_c=X$ ⇒ constants $a,c$ have limit sets $X,\{c\}$, resp. ⇒ $\neg T_2$ by net-limit uniqueness.
- **자명 위상과 이산 위상에서의 수렴** Trivial $X$: every net converges to every $x\in X$ as only open nbd is $X$. Discrete $X$: $\phi\to x$ iff eventually equal to $x$. ⇒ by open $\{x\}$, ⇐ as every nbd of $x$ contains $x$.
- **Cluster pt는 정확히 둘이고 수렴하지 않는 수열** $x_n=(-1)^n$ in usual $\mathbb R$. $\pm1$ recur infinitely, & other pts have open nbds missing both. Any interval of length $<2$ about a proposed limit omits one of $\pm1$ ⇒ infinitely many terms outside.
- **유리수를 모두 나열한 수열 (Mock D2b)** In usual $\mathbb R$, if $\{x_n:n\in\mathbb N\}=\mathbb Q$, then every $x\in\mathbb R$ is a cluster pt. Every open nbd of $x$ contains a nonempty interval w/ infinitely many distinct rationals (e.g. use disjoint subintervals). Finitely many indices cannot realize them all.
- **Sierpiński 공간의 필터** Sierpiński $X=\{a,b\}$ w/ $\tau=\{\varnothing,\{a\},X\}$. Nbd filters, all filters, limits?  
  **Sol.** (a) $\mathcal N_a=\{\{a\},X\}$, $\mathcal N_b=\{X\}$. (b) $\{X\},\ \{\{a\},X\},\ \{\{b\},X\}$, as $X\in\mathcal F$ & $\{a\},\{b\}$ cannot both be in $\mathcal F$. (c) Only $\mathcal N_a$ converges to $a$. All three converge to $b$.
- **필터의 cluster pt** $x$ is a cluster pt iff $x\in\bigcap_{F\in\mathcal F}\overline F$. If $\mathcal F\to x$, ∀ nbd $U$ of $x$, $U\in\mathcal F$ ⇒ $U\cap F\in\mathcal F$ ⇒ $U\cap F\ne\varnothing$. Converse fails: principal filter of $(0,1)$ in $\mathbb R$ has cluster set $[0,1]$ & no limit (some small nbd of any $x$ fails to contain $(0,1)$).
- **연속·동형 정의** $f:X\to Y$ cts iff $f^{-1}(V)$ open in $X$ ∀ open $V\subseteq Y$. Homeo iff bijective & $f,f^{-1}$ cts.
- **Net으로 연속 판정** $f$ cts iff $\phi\to x$ ⇒ $f\circ\phi\to f(x)$ ∀ nets $\phi$.  
  **Pf.** ⇒ Open nbd $W$ of $f(x)$ pulls back to open nbd $f^{-1}(W)$ of $x$ ⇒ $\phi$ eventually in $f^{-1}(W)$ ⇒ $f\circ\phi$ eventually in $W$. ⇐ If $f$ fails cts at $x$, some open $W\ni f(x)$ admits $x_U\in U$ w/ $f(x_U)\notin W$ ∀ open nbd $U\ni x$. Index $(x_U)$ by reverse inclusion ⇒ $x_U\to x$ while $f(x_U)$ never enters $W$.
- **Net으로 폐포 판정** In any $X$, $x\in\overline A$ iff ∃ net in $A$ converging to $x$. ⇒ Index open nbds $U$ of $x$ by reverse inclusion & choose $x_U\in U\cap A$. Beyond $U_0$, $x_U\in U_0$. ⇐ Every open nbd meets $A$ by convergence.
- **수열로 폐포·연속 판정** For first countable $X$ (incl. metric), $x\in\overline A$ iff ∃ seq. in $A$ w/ $x_n\to x$. Given countable local basis $(U_n)$, choose $x_n\in A\cap\bigcap_{k\le n}U_k$ ⇒ eventually in every nbd. Reverse implication holds for any $X$.  
  For first countable domain $X$ & arbitrary $Y$, $f$ cts iff it preserves seq. limits. ⇒ Net criterion. ⇐ For closed $F\subseteq Y$ & $x\in\overline{f^{-1}(F)}$, choose $x_n\in f^{-1}(F)$ w/ $x_n\to x$. Then $f(x_n)\to f(x)$ ⇒ $f(x)\in F$ ⇒ $f^{-1}(F)$ closed.
- **수열 판정의 한계** In cocountable $\mathbb R$ (nonempty opens have countable complement), two nonempty opens intersect ⇒ $\neg T_2$. Yet $x_n\to x$ implies eventual equality to $x$, as $\mathbb R\setminus\{x_n:x_n\ne x\}$ is open & contains $x$. For $A=\mathbb R\setminus\{p\}$, $\overline A=\mathbb R$ but no seq. in $A$ tends to $p$. Identity into discrete $\mathbb R$ preserves seq. limits but fails cts (singleton preimages nonopen).

### 1.2 Hausdorff 공간

- <a id="d15"></a>**Hausdorff ($T_2$), 열린 근방 정의** — ∀ $x\ne y$ in $X$, ∃ open $U\ni x$, $V\ni y$ s.t. $U\cap V=\varnothing$.
- **Net 극한의 유일성** Hausdorff iff ∀ net, $\le1$ limit (zero allowed).  
  **Pf.** (a) $\phi\to x,y$, $x\ne y$. Disjoint open nbds $U,V$ give eventual indices $\alpha_U,\alpha_V$. Directedness ⇒ $\gamma\ge\alpha_U,\alpha_V$ ⇒ $\phi(\gamma)\in U\cap V=\varnothing$.  
  (b) If $\neg T_2$, pick $x\ne y$ s.t. ∀ open nbds $U\ni x,V\ni y$, $U\cap V\ne\varnothing$. Use directed index set $P=\{(U,V):U,V\text{ open nbds of }x,y\text{ resp.}\}$ w/ $(U,V)\le(U',V')$ iff $U'\subseteq U$, $V'\subseteq V$. $(U\cap U',V\cap V')$ is a common upper bound. Choose $\phi(U,V)\in U\cap V$. Beyond $(U_0,X)$ terms lie in $U_0$ & beyond $(X,V_0)$ in $V_0$ ⇒ $\phi\to x,y$.
- **필터로 Hausdorff 판정** $T_2$ iff ∀ filters have $\le1$ limit, by net–filter correspondence (both constructions preserve convergence).
- **두 가지 실수 위상** Show $T_1$ & $\neg T_2$ on $\mathbb R$ w/ (a) cofinite top. (b) nonempty opens $\mathbb R\setminus F$, $F$ usual closed & bounded.  
  **Pf.** Both: singleton complements open ⇒ $T_1$. Intersection of any two nonempty opens has finite complement in (a), bounded complement in (b) ⇒ nonempty ⇒ $\neg T_2$. In cofinite $\mathbb R$, singletons are closed ⇒ $T_3$ or $T_4$ would separate distinct pts by disjoint open nbds. Both fail.
- **Hausdorff 공간의 곱** Product of Hausdorff spaces is Hausdorff.  
  **Pf.** Distinct tuples differ at $\beta$. Pick disjoint open nbds in $X_\beta$ & pull back via projection $p_\beta$. Preimages are disjoint open nbds in product. For $X\times Y$ w/ first coords distinct, these nbds are $U\times Y,V\times Y$. Conversely, if $\prod_\alpha X_\alpha$ is nonempty & Hausdorff, each $X_\beta$ is Hausdorff: fix other coordinates at a chosen tuple. Slice is homeo to $X_\beta$ via projection & cts insertion, then use hereditariness.
- <a id="sierpinski-product"></a>**Sierpiński 공간의 곱** Let $S=\{0,1\}$ w/ opens $\varnothing,\{0\},S$. In $S\times S$, set $a=(0,0),b=(0,1),c=(1,0),d=(1,1)$. Nonempty basis is $\{a\},\{a,b\},\{a,c\},S\times S$. Add union $\{a,b,c\}$ & $\varnothing$ ⇒ exactly [네 점 공간](#four-point) under this bijection. $\neg T_2$ as any open nbd of $b$ contains $a$. Factor $S$ also fails $T_2$ (only $S$ contains $1$).
- **대각선 판정** $X$ Hausdorff iff diagonal $\Delta=\{(x,x):x\in X\}$ closed in $X^2$.  
  **Pf.** Off $\Delta$, $(x,y)\in U\times V\subseteq X^2\setminus\Delta$ for open $U,V$ iff $U,V$ are disjoint open nbds of $x,y$, as $(U\times V)\cap\Delta=\{(z,z):z\in U\cap V\}$. Use product basis.
- **닫힌 근방 판정** $X$ Hausdorff iff ∀ $x$, intersection of closed nbds of $x$ is $\{x\}$.  
  **Pf.** ⇒ For $y\ne x$, disjoint open nbds $U\ni x,V\ni y$ give closed nbd $X\setminus V\supseteq U$ missing $y$. ⇐ Pick closed nbd $K$ of $x$ missing $y$ ⇒ $\operatorname{int}K$ & $X\setminus K$ separate.
- <a id="p112"></a>**거리공간의 Hausdorff 성질** Metric ⇒ Hausdorff.  
  **Pf.** $x\ne y$, $r=d(x,y)/2$. $z\in B(x,r)\cap B(y,r)$ ⇒ $d(x,y)\le d(x,z)+d(z,y)<2r=d(x,y)$, contradiction.
- **Hausdorff 성질의 보존** Homeos preserve $T_2$: images of disjoint opens stay disjoint & open. Subspaces inherit $T_2$: intersect disjoint open nbds w/ subspace. Cts images (even quotients) can fail $T_2$: $[0,2]/(1,2]$ has $[A]$ in every open nbd of $[1]$ for $A=(1,2]$, as its open preimage contains $1$ ⇒ meets $A$ ⇒ contains $A$. Quotient fails $T_1$, whereas original interval is metric.

### 1.3 콤팩트성

- **덮개·부분덮개** $\mathcal C\subseteq\mathcal P(X)$ covers $X$ iff $\bigcup\mathcal C=X$. Open cover iff also $\mathcal C\subseteq\tau$. Subcover: $\mathcal H\subseteq\mathcal C$ w/ $\bigcup\mathcal H=X$. Finite means $|\mathcal H|<\infty$ for one chosen subcover $\mathcal H$, so finite intersections of associated open nbds stay open.
- **Cpt space / subset** — ∀ open cover of $X$, ∃ finite subcover. $Y\subseteq X$ cpt iff ∀ $\mathcal C\subseteq\tau$ w/ $Y\subseteq\bigcup\mathcal C$, ∃ finite $\mathcal H\subseteq\mathcal C$ w/ $Y\subseteq\bigcup\mathcal H$. Equiv. $Y$ cpt w/ subspace top.: restrict ambient opens via $Y\cap U$, or lift each relative open to such $U$. Finite subcovers correspond.
- **FIP** — ∀ finite $\mathcal H\subseteq\mathcal C$, $\bigcap\mathcal H\ne\varnothing$.

- **유클리드 공간의 열린 덮개** Give open covers of (a) $\mathbb R$ (b) $\mathbb R^2$.  
  **Sol.** (a) $\{(n-1,n+1):n\in\mathbb Z\}$, as $t\in(\lfloor t\rfloor-1,\lfloor t\rfloor+1)$. (b) $\{B(0,n):n\in\mathbb N\}$, as ∃ $n>\|x\|$. Any finite selection of either cover has bounded union ⇒ $\mathbb R,\mathbb R^2$ neither cpt nor countably cpt. Also $\{(-n,n):n\in\mathbb N\}$ covers $\mathbb R$ & any finite selection misses $N=\max n$.
  Alt. for $\mathbb R^2$: $\{B(z,1):z\in\mathbb Z^2\}$. Round each coord. to nearest integer ⇒ distance $\le\sqrt2/2<1$. Any omitted center $z_0\in\mathbb Z^2$ is uncovered, as $\|z-z_0\|\ge1$ for $z\ne z_0$.  
  **수치 예.** $(2.6,-0.3)\in B((3,0),1)$ as distance $0.5$.
- **유한 공간·자명 위상·무한 이산 공간·구간의 콤팩트성** Finite $X$ cpt as finitely many distinct opens. For discrete $\{a,b,c\}$, $\mathcal C=\{\{a,b\},\{b,c\},\{c\}\}$ has subcover $\{\{a,b\},\{b,c\}\}$. Trivial $X\ne\varnothing$ cpt as every cover includes $X$. Infinite discrete $X$ non-cpt by singleton cover. $(0,1)$ non-cpt by $\{(1/n,1):n\ge2\}$ w/o finite subcover. $[0,1]$ cpt by Heine–Borel. For $\varnothing$, use empty subcover. Non-cpt iff ∃ open cover w/o finite subcover.
- **Cofinite 위상에서 부분집합의 콤팩트성** For any open cover of nonempty $A\subseteq X$, choose member $G$ meeting $A$. $A\setminus G$ finite ⇒ pick one member per remaining point. Finite subcover. $\varnothing$ cpt. Infinite proper subsets give cpt subsets that are nonclosed. For finite $X$, cofinite top. is discrete. In cofinite $\mathbb R$, $x_n=n$ tends to every point as each open nbd omits finitely many values.
- **오른쪽 반직선 위상의 콤팩트성** Use [right-ray top.](#right-ray). $\{(-n,\infty):n\ge1\}$ covers $\mathbb R$ but a finite union $(-N,\infty)$ misses $-N$ ⇒ non-cpt & non-countably cpt. For nonempty $A\subseteq\mathbb R$ w/ relative top., $A$ cpt iff it has a minimum: any cover member containing $\min A$ covers $A$. W/o minimum, $\{A\cap(a,\infty):a\in A\}$ covers $A$ but a finite subfamily misses its least chosen $a$. In particular $[0,1]$ cpt by choosing one cover member containing $0$.
- **콤팩트 집합의 폐포** Cpt $K$ w/ non-cpt $\overline K$?   In Hausdorff spaces $\overline K=K$ for cpt $K$.
  **Sol.** Infinite $X$, $p\in X$, $\tau=\{\varnothing\}\cup\{U\subseteq X:p\in U\}$. $K=\{p\}$ cpt. Each nonempty open meets $K$ ⇒ $\overline K=X$. Open cover $\{\{p,x\}:x\ne p\}$ w/o finite subcover ⇒ $X$ non-cpt.
- **콤팩트 집합의 교집합** Two cpt subsets w/ non-cpt intersection?   If $X$ Hausdorff, $K_1$ closed ⇒ $K_1\cap K_2$ closed in cpt $K_2$ ⇒ cpt.
  **Sol.** $X=\mathbb R\times E$, $E=\{0,1\}$ trivial. $K_i=([0,1]\times\{i\})\cup((0,1)\times\{1-i\})$, $i=0,1$. Opens $U\times E$ covering $K_i$ project to opens covering cpt $[0,1]$ ⇒ finite subcover. Intersection $(0,1)\times E$ has cover $\{(1/n,1)\times E:n\ge2\}$ w/o finite subcover.
- <a id="p115"></a>**Hausdorff 공간의 콤팩트 부분집합** Cpt $A\subseteq X$, $X$ Hausdorff ⇒ $A$ closed.  
  **Pf.** Fix $x\notin A$. ∀ $a\in A$, choose disjoint open $U_a\ni x,V_a\ni a$. Cptness ⇒ finitely many $V_{a_i}$ cover $A$. $U=\bigcap_i U_{a_i}$ open nbd of $x$ & disjoint from $V=\bigcup_i V_{a_i}\supseteq A$ ⇒ $X\setminus A$ open. Also separates $x$ & $A$.
- **콤팩트 공간의 닫힌 부분집합** Closed $Y$ in cpt $X$ ⇒ $Y$ cpt.  
  **Pf.** Extend any open cover of $Y$ by $X\setminus Y$ to cover $X$. Take finite subcover & drop $X\setminus Y$. Alt. by FIP: every closed subset of closed $Y$ is closed in $X$, so any closed family in $Y$ w/ FIP has nonempty intersection by cptness of $X$.
- **유한 합집합** Finite union of cpt subsets is cpt.  
  **Pf.** Cover of $\bigcup_{i=1}^m K_i$ covers every $K_i$. ∀ $i$, take finite subcover of $K_i$ & union these finite families.
- **콤팩트 공간의 연속상** Cts image of cpt space is cpt.  
  **Pf.** Pull back open cover of $f(X)$ to open cover of $X$. Finite subcover upstairs gives finite subcover of $f(X)$.
- <a id="p119"></a>**콤팩트–Hausdorff 동형 판정** Cts bijection $f:X\to Y$, $X$ cpt & $Y$ Hausdorff ⇒ $f$ homeo.  
  **Pf.** $F$ closed in $X$ ⇒ $F$ cpt ⇒ $f(F)$ cpt ⇒ $f(F)$ closed in $Y$ ⇒ $f^{-1}$ cts.
  Both hypotheses matter: $[0,1)\to S^1$, $t\mapsto e^{2\pi it}$ is cts bijective, but inverse fails cts at $1$ (take $t\uparrow1$). Identity from usual $I$ to trivial $I$ is cts bijective w/o cts inverse.
- **Heine–Borel** Full statement: $A\subseteq\mathbb R^n$ cpt iff closed & bounded. Interval case: $[a,b]\subseteq\mathbb R$ cpt. Boundedness alone w/ closedness fails in arbitrary metrics: infinite $\mathbb N$ w/ discrete metric is closed & bounded but singleton cover has no finite subcover.  
  **Pf.** For open cover $\mathcal C$, let $L=\{x\in[a,b]:[a,x]\text{ finitely covered by }\mathcal C\}$. $a\in L$. Let $c=\sup L$. Choose $G\in\mathcal C$ containing $(c-\delta,c+\delta)$ & $x\in L$ w/ $c-\delta<x\le c$. Finite cover of $[a,x]$ plus $G$ covers $[a,c]$ & extends past $c$ if $c<b$, contradicting $\sup L$. ⇒ $b=c\in L$.

- **FIP 판정** $X$ cpt iff every closed family w/ FIP has nonempty intersection.  
  **Pf.** De Morgan: empty intersection iff complements cover $X$. Same for finite subfamilies ⇒ open-cover criterion iff FIP criterion by contraposition. E.g. $\{[n,\infty):n\in\mathbb N\}$ has FIP & empty total intersection ⇒ $\mathbb R$ non-cpt. Closedness matters: $\{(0,1/n):n\in\mathbb N\}$ has FIP in cpt $I$ & empty total intersection.

### 1.4 Universal net과 곱의 콤팩트성

- **Universal net** — ∀ $S\subseteq X$, $\phi$ eventually in $S$ or eventually in $X\setminus S$. Eventually constant ⇒ universal. $x_n=1/n\to0$ fails universality by subset $\{1/(2k):k\in\mathbb N\}$.
- **Subnet** Reindex $\phi:A\to X$ by $\theta:D\to A$ w/ ∀ $\alpha\in A$, eventually $\theta(d)\ge\alpha$. Order-preserving cofinal $\theta$ suffices. Fact: every net has a universal subnet.
- **콤팩트 공간의 곱** $X,Y$ cpt ⇒ $X\times Y$ cpt.  
  **Pf.** Given open cover $\mathcal C$, fix $x$. ∀ $y$, pick open rectangle $U_y\times V_y\ni(x,y)$ inside some $G_y\in\mathcal C$. Finitely many $V_{y_i}$ cover $Y$. $U_x=\bigcap_i U_{y_i}$ ⇒ $U_x\times Y\subseteq\bigcup_i G_{y_i}$. Finitely many $U_x$ cover $X$ ⇒ finitely many corresponding $G_y$ cover product. Iterate for finite products. Torus example: $S^1$ cpt as image of $I$ under $t\mapsto e^{2\pi it}$ ⇒ $S^1\times S^1$ cpt.
- **Net으로 콤팩트성 판정** (a) $X$ cpt iff (b) every universal net converges iff (c) every net has a convergent subnet.  
  **Pf.** (a)⇒(b): if universal $\phi$ has no limit, ∀ $x$ pick open nbd $U_x$ s.t. $\phi$ eventually outside $U_x$ (universality). Finite subcover ⇒ eventually outside $X$, impossible. (b)⇒(c): take universal subnet. (c)⇒(a): for closed family $\mathcal C$ w/ FIP, order finite intersections $E$ by reverse inclusion & choose $x_E\in E$. A convergent subnet eventually lies in each fixed $E$ ⇒ limit lies in every closed $E$ ⇒ $\bigcap\mathcal C\ne\varnothing$.
- **Tychonoff** Arbitrary product of cpt spaces cpt w/ product top.  
  **Pf.** Let $\phi$ be universal in product. Each $p_i\circ\phi$ universal by pulling back $S\subseteq X_i$ & its complement, so $p_i\circ\phi\to x_i$ by cptness. A basic nbd of $(x_i)$ imposes finitely many coord. conditions ⇒ common upper bound of their eventual indices ⇒ $\phi\to(x_i)$. Apply net criterion.

<a id="constructions"></a>

## 2. 위상 구성

### 2.1 몫위상과 유도·공유도 위상

$\sim$ is generated by displayed identifications in each construction. $W$ saturated iff $\pi^{-1}(\pi(W))=W$ iff $W$ is a union of whole classes. For saturated $W$, $\pi(W)$ open iff $W$ open. In a quotient definition specify domain, generating identifications & quotient top. $\pi$ records classes. a chosen homeo determines their geometric picture.

- **Equiv. relation / class / quotient map, space & top.** — $\sim$ reflexive, symmetric, transitive. $[x]=\{y\in X:y\sim x\}$, $Q=X/{\sim}=\{[x]:x\in X\}$, $\pi:X\to Q,\ x\mapsto[x]$. $\tau_\sim=\{U\subseteq Q:\pi^{-1}(U)\in\tau_X\}$. ⇒ $\pi$ cts & onto.
- **$X/A$** — $x\sim y$ iff $x=y$ or $x,y\in A$. Classes: $A$ (if nonempty) & singletons $\{x\}$, $x\notin A$. $\pi$ sends $A$ to $[A]$ & each $x\notin A$ to $[x]$. $U$ open in $X/A$ iff $\pi^{-1}(U)$ open in $X$. **과제 3 (3), 4점.** 동치관계 → 동치류 → 몫사상 → 몫위상.
- **Identification map** — $f:X\to Y$ onto & ∀ $U\subseteq Y$, $U$ open in $Y$ iff $f^{-1}(U)$ open in $X$. Then $Y$ is its identification space. Every quotient map meets this criterion. Conversely $Y$ is homeo to $X/{\sim_f}$ w/ $x\sim_f x'$ iff $f(x)=f(x')$: induced bijection is cts & open by matching open-preimage criteria. Bijective identification iff homeo: for open $V\subseteq X$, $f^{-1}(f(V))=V$ ⇒ $f(V)$ open. A cts map only requires open sets to have open preimages.
- **Open map** — ∀ open $U\subseteq X$, $f(U)$ open in $Y$. Closed map: $f(F)$ closed in $Y$ ∀ closed $F\subseteq X$.
- **Induced / coinduced top.** Outgoing $f_i:X\to Y_i$ ⇒ coarsest top. on $X$, subbasis $\{f_i^{-1}(V):V\in\tau_{Y_i}\}$. Incoming $g_i:X_i\to Y$ ⇒ finest top. on $Y$, $\{U\subseteq Y:g_i^{-1}(U)\in\tau_{X_i}\ \forall i\}$. Subspace via inclusion & product via projections are induced. Quotient via $\pi$ & sum via inclusions are coinduced. Inclusion $i:A\hookrightarrow X$, $i(a)=a$, has $i^{-1}(U)=A\cap U$, yielding $\tau_A=\{A\cap U:U\in\tau_X\}$.

- **공유도 위상의 공리·최대성** For incoming $g_i:X_i\to Y$, write $\tau_f=\{U\subseteq Y:g_i^{-1}(U)\in\tau_{X_i}\ \forall i\}$.  
  **Pf.** $g_i^{-1}(\varnothing)=\varnothing$, $g_i^{-1}(Y)=X_i$. Preimages preserve arbitrary unions & finite intersections ∀ $i$ ⇒ $\tau_f$ is a top. Each $g_i$ cts by def. If all $g_i$ cts for $\tau'$, every $U\in\tau'$ passes preimage test ⇒ $\tau'\subseteq\tau_f$. For one onto $g$, $\tau_f$ makes $g$ identification. Take $g=\pi$ for quotient top.
- <a id="p215"></a>**보편 성질** Universal property: $g:X\to Z$ cts & constant on classes ⇒ unique cts $\bar g$ w/ $\bar g\circ\pi=g$.  
  **Pf.** $\bar g([x])=g(x)$ well-defined & unique as $\pi$ onto. For open $W\subseteq Z$, $\pi^{-1}(\bar g^{-1}(W))=g^{-1}(W)$ open ⇒ $\bar g^{-1}(W)$ open. More generally, $h:X/{\sim}\to Z$ cts iff $h\circ\pi$ cts (apply same preimage test).
- **오른쪽 역함수와 몫사상** Cts $f:X\to Y$ w/ cts right inverse $g$ ⇒ $f$ identification map.  
  **Pf.** $f\circ g=\mathrm{id}_Y$ ⇒ onto. $U$ open ⇒ $f^{-1}(U)$ open by cts $f$. Converse: $U=g^{-1}(f^{-1}(U))$ open by cts $g$.
- **전사가 identification이 되는 조건** Cts onto $f$ that is open or closed ⇒ identification. If $f^{-1}(U)$ open, use $U=f(f^{-1}(U))$ for open $f$, or apply closed $f$ to $f^{-1}(Y\setminus U)$. Cpt domain & Hausdorff target ⇒ $f$ closed by cptness of images of closed sets. Cts onto alone fails: identity from discrete $\mathbb R$ to usual $\mathbb R$ pulls back $\{0\}$ to open.
  **Alt.** For cts onto $f$, first factor through its fibers via cts bijection $\bar f:X/{\sim_f}\to Y$. By quotient preimages, $f$ identification iff $\bar f$ homeo. If $f$ open/closed, $\bar f(V)=f(\pi^{-1}(V))$ transfers that property. If $X$ cpt & $Y$ Hausdorff, use cpt domain $X/{\sim_f}$ for $\bar f$.
- **유도·공유도 위상 계산** $X=\{a,b,c\}$, $Y=\{1,2\}$, $f(a)=1,\ f(b)=f(c)=2$. (a) Induced $\tau_X$ from $\tau_Y=\{\varnothing,\{1\},Y\}$. (b) Coinduced $\tau_Y$ from $\tau_X=\{\varnothing,\{a\},\{a,b\},X\}$. (c) Is $f$ identification in (b)?  
  **Sol.** $f^{-1}(\{1\})=\{a\}$, $f^{-1}(\{2\})=\{b,c\}$. (a) Pullbacks ⇒ $\{\varnothing,\{a\},X\}$. (b) Open pullbacks only ⇒ $\{\varnothing,\{1\},Y\}$. (c) Yes, onto & open iff open preimage by construction.
- **반직선으로 분류하는 공유도 위상** $f:\mathbb R\to\{0,1\}$, $f(x)=0$ iff $x<0$. $f^{-1}(\{0\})=(-\infty,0)$ open & $f^{-1}(\{1\})=[0,\infty)$ nonopen ⇒ final top. $\{\varnothing,\{0\},\{0,1\}\}$. A constant $f$ induces trivial top. on its domain.
- **유한 공간의 몫** In [유한 공간 수렴의 네 점 공간](#four-point), collapse $A=\{b,c\}$. (a) Points? (b) Opens? (c) $T_0,T_1$?  
  **Sol.** (a) $Q=\{p,q,r\}$ w/ $p=[a],q=[A],r=[d]$. (b) $\pi^{-1}(U)\in\tau$ iff $U\in\{\varnothing,\{p\},\{p,q\},Q\}$, as only $\{a\},\{a,b,c\}$ among proper nonempty opens are saturated. (c) $T_0$ by $\{p\},\{p,q\}$. $\neg T_1$ as only $Q$ contains $r$.
- **Sierpiński 곱의 사영·몫** (강의 강조 PDF 8a, 2+1+2점) Use [같은 네 점 공간](#sierpinski-product).  
  (a) $p_1:S\times S\to S$, $p_1(x,y)=x$. $g(x)=(x,0)$ cts as both coord. maps cts. $p_1\circ g=\mathrm{id}_S$ ⇒ $p_1$ identification by right inverse. Same proof for projections onto first factor of $X\times Y$ w/ any fixed $y_0\in Y$.  
  (b) $(x,y)\sim(x',y')$ iff $x=x'$ ⇒ exactly $p_1$ fibers. Induced bijection $\bar p_1([(x,y)])=x$ is a homeo, as $\bar p_1^{-1}(U)$ open iff $p_1^{-1}(U)$ open iff $U$ open.   Same for $\mathbb R\times\{0,1\}$ w/ trivial second factor: $(t,0),(t,1)$ are distinct in product & become one class in quotient $\cong\mathbb R$.
  (c) $\Delta=\{a,d\}$, $Q=(S\times S)/\Delta=\{[\Delta],[b],[c]\}$. Proper nonempty opens contain $a$ & omit $d$ ⇒ none saturated ⇒ $\tau_Q=\{\varnothing,Q\}$ ⇒ $\neg T_0$ (e.g. $[b],[c]$). Also $\pi(\{a\})=\{[\Delta]\}$ nonopen as its preimage $\Delta$ nonopen.
- **구간의 두 점 몫** (a) Two-point discrete quotient of $I$? (b) Identify $I/(0,1]$.  
  **Sol.** (a) No. Quotient preserves connectedness & path connectedness by cts surjection, so a quotient of $I$ stays connected. A discrete pair is disconnected by its open singletons. (b) $Q=\{[0],[A]\}$, $A=(0,1]$. Preimages of singletons are $\{0\}$ (nonopen) & $(0,1]$ (open in $I$), resp. ⇒ Sierpiński.
- **붙인 점을 뺀 공간** For nonempty $A$ open or closed (incl. clopen), $\pi|_{X\setminus A}:X\setminus A\to (X/A)\setminus\{[A]\}$ is a homeo. Cts bijection by def. If $A$ closed, relative opens of $X\setminus A$ are open & saturated in $X$. If $A$ open, relative closed subsets there are closed & saturated in $X$. Their images are open or closed, resp., by quotient criterion ⇒ inverse cts.  
  **수치 예.** $X=[0,2]$, $A=[1,2]$. $x\mapsto\min(x,1)$ induces $X/A\cong[0,1]$, $[A]\mapsto1$ ⇒ punctured quotient $\cong[0,1)$.  
  **반례.** For $X=\mathbb R$, $A=\mathbb Q$, nonempty opens of punctured quotient lift to $W\setminus\mathbb Q$ in $\mathbb R\setminus\mathbb Q$ w/ $W$ open & $\mathbb Q\subseteq W$ by density & saturation. Any two such opens intersect in irrationals ⇒ punctured quotient fails $T_2$. In particular $(0,1)\setminus\mathbb Q$ cannot occur as $2\in W$ ⇒ $W\setminus\mathbb Q$ contains irrationals near $2$.
- **몫의 콤팩트성과 Hausdorff 성질** $X$ cpt Hausdorff, $\varnothing\ne A\subseteq X$ closed ⇒ $X/A$ cpt Hausdorff.  
  **Pf.** Cpt as cts image. Open $W$ disjoint from or containing $A$ is saturated ($\pi^{-1}\pi(W)=W$) ⇒ $\pi(W)$ open. For $x,y\notin A$, remove $A$ from disjoint open nbds to get saturated open nbds. For $x\notin A$ vs. $[A]$, $A$ cpt ⇒ separate $x$ & $A$ by [점과 콤팩트 집합의 분리](#p115). Both nbds saturated ⇒ images disjoint open. Closedness is needed: for $A=(0,1)\subseteq I$, every open nbd of $[0]$ contains $[A]$ as its preimage meets $A$.
- **몫의 곱** On $X_1\times X_2$, $(x_1,x_2)\sim(y_1,y_2)$ iff $x_i\sim_i y_i$ for $i=1,2$. Let $\nu$ be product-relation quotient map. $\Phi([(x_1,x_2)])=([x_1],[x_2])$ cts bijection as fibers match & $\Phi\circ\nu=\pi_1\times\pi_2$. If both $\pi_i$ open, their product is open (basic rectangles map to open rectangles). ∀ open $W$ in quotient, $\Phi(W)=(\pi_1\times\pi_2)(\nu^{-1}(W))$ open ⇒ $\Phi$ homeo. Also apply cpt–Hausdorff criterion if domain factors cpt & factor quotients Hausdorff.

### 2.2 구간·정사각형·원판 붙이기

- <a id="quotient-homeo"></a>**몫공간 동형 판정** $M$ cpt, $Y$ Hausdorff, $f:M\to Y$ cts onto & $f(u)=f(v)$ iff $u\sim v$ ⇒ $\bar f([u])=f(u)$ cts bijection by [몫사상의 보편 성질](#p215). $M/{\sim}=\pi(M)$ cpt ⇒ $\bar f$ homeo by [콤팩트–Hausdorff 동형 판정](#p119).
- <a id="p27"></a>**구간의 양 끝 붙이기** $I/(0\sim1)\cong S^1$, give coordinate map.  
  **Pf.** $e(u)=e^{2\pi iu}=\cos(2\pi u)+i\sin(2\pi u)$ cts onto. $e(u)=e(v)$ iff $u=v$ or $\{u,v\}=\{0,1\}$. ⇒ $[u]\mapsto e(u)$ homeo by [동형 판정](#quotient-homeo).
- **정사각형의 변 붙이기** Identify $I^2/{\sim}$ in (i)–(iv) ($s,t\in I$) & give torus map.  
  (i) $(s,0)\sim(s,1)$ ⇒ cylinder $I\times S^1$, $[(s,t)]\mapsto(s,e(t))$. Equiv. gluing $(0,t)\sim(1,t)$ gives $S^1\times I$ via $[(s,t)]\mapsto(e(s),t)$.  
  (ii) $(0,t)\sim(1,1-t)$ ⇒ Möbius strip (one edge pair glued w/ reversal).  
  (iii) $(s,0)\sim(s,1)$ & $(0,t)\sim(1,t)$ ⇒ torus $T^2$, $[(s,t)]\mapsto(e(s),e(t))$.  
  (iv) $(0,t)\sim(1,t)$ & $(s,0)\sim(1-s,1)$ ⇒ Klein bottle.  
  (i),(iii): $e$ fibers from [원 좌표사상](#p27) in each glued coordinate ⇒ [동형 판정](#quotient-homeo).
  **변의 라벨.** 같은 라벨 두 변을 화살표대로 붙인다. 원기둥은 테두리 2개, Möbius 띠는 뒤집힌 끝을 따라 테두리 1개. Torus와 Klein bottle은 변 쌍 2개·꼭짓점 1개. Torus의 두 좌표 붙이기는 독립이며, Möbius·Klein의 뒤집기는 좌표를 섞는다.
- <a id="boundary-collapse"></a>**경계를 한 점으로 붙이기** $I^k/\partial I^k\cong D^k/S^{k-1}\cong S^k$ for $k\ge1$ (esp. $k=2$).  
  **Pf.** Affinely identify $I^k$ w/ $[-1,1]^k$. Radial homeo $u\mapsto u\|u\|_\infty/\|u\|_2$ off $0$, $0\mapsto0$ (inverse swaps norms), sends boundary onto $S^{k-1}$ ⇒ induces homeo of quotients.  
  On $\operatorname{int}D^k$ set $f(u)=g^{-1}(u/(1-\|u\|))$ w/ stereographic $g(v,z)=v/(1-z)$ on $S^k\setminus\{N\}$, $N=(0,\ldots,0,1)$. Put $f=N$ on $S^{k-1}$. Interior map homeo onto $S^k\setminus\{N\}$ & radial norm $\to\infty$ at boundary ⇒ $f$ cts onto, fibers singleton except boundary ⇒ [동형 판정](#quotient-homeo).  
  **수치 예.** For $k=2$, $u=(1/2,0)$ gives $u/(1-\|u\|)=(1,0)$ ⇒ $f(u)=(1,0,0)$ on equator. **과제 3 (4), 각 3점.** 도착 공간, 사상, 동형의 근거를 쓴다.
  **정사각형에서 구로 바로 보내기.** $u=(2s-1,2t-1)$, $\rho=\|u\|_\infty$. For $u\ne0$, $F(s,t)=(\sin(\pi\rho)u/\|u\|_2,\cos(\pi\rho))$, & $F=N$ at center. Cts at center as $\sin(\pi\rho)\to0$. Latitude recovers $\rho$, direction recovers $u$ for $0<\rho<1$, & each latitude is hit. Boundary $\rho=1$ collapses to south pole ⇒ [동형 판정](#quotient-homeo).

### 2.3 뿔·현수·join

- **Cone** — $C(X)=(X\times I)/(X\times\{0\})$ w/ $(x,0)\sim(x',0)$ ∀ $x,x'\in X$. Collapsed bottom is vertex.
- **Suspension** — $\Sigma(X)=(X\times I)/{\sim}$ w/ $(x,j)\sim(x',j)$ ∀ $x,x'\in X,\ j=0,1$. Ends become distinct vertices for $X\ne\varnothing$.
- **Join** — $X*Y=(X\times Y\times I)/{\sim}$ w/ $(x,y,0)\sim(x,y',0)$ & $(x,y,1)\sim(x',y,1)$ ∀ valid coordinates. End slices are copies of $X$ at $0$ & $Y$ at $1$ when both factors nonempty. Time reversal $t\mapsto1-t$ swaps end conventions & exchanging $x,y$ too gives $X*Y\cong Y*X$.

- **구의 현수** $\Sigma(S^n)\cong S^{n+1}$ ($n\ge0$), give coordinate map.  
  **Pf.** $f(x,t)=(x\sin(\pi t),-\cos(\pi t))$, cts, norm $1$. Height determines $t$, & for $0<t<1$ divide horizontal coord. by $\sin(\pi t)$ to recover $x$. Every height occurs & horizontal vectors of that radius occur ⇒ onto, fibers exactly suspension classes (collapsed poles at $t=0,1$). [동형 판정](#quotient-homeo) ⇒ $[(x,t)]\mapsto f(x,t)$ homeo. For $S^0=\{-1,1\}$, signs trace two semicircles of $S^1$.
  **두 끝의 그림 ($n=0$).** $[(-1,1)]=[(1,1)]\mapsto(0,1)$ 위 극점, $[(-1,0)]=[(1,0)]\mapsto(0,-1)$ 아래 극점. 두 극점 사이의 왼쪽 반원은 $-1$ 가지, 오른쪽 반원은 $+1$ 가지.

  ~~~text
        ╭── ● [t=1] ──╮
     −1 │             │ +1
        ╰── ● [t=0] ──╯
  ~~~
- **구의 뿔** $C(S^n)\cong D^{n+1}$ ($n\ge0$), incl. $C(S^0)\cong[-1,1]$, $C(S^1)\cong D^2$ & $C(S^2)\cong D^3$.  
  **Pf.** $f(x,t)=tx$ cts, onto as $y\ne0\mapsto$ preimage $(y/\|y\|,\|y\|)$, & $0=f(x,0)$. Norm recovers $t$, then $x$ if $t>0$. Fibers exactly cone classes ⇒ [동형 판정](#quotient-homeo).
  For $S^0$, glue $(-1,0)\sim(1,0)$, map $[(\varepsilon,t)]\mapsto\varepsilon t$ & recover $[(\operatorname{sgn}y,|y|)]$ for $y\ne0$. For $S^1$, $tx$ sends vertex to center & top circle to boundary. $t^2x$ also works (monotone reparameterization).
- **쌍원뿔과 꼭짓점의 근방** $\Sigma(X)$ glues two cones along their bases at $t=1/2$. For $X=S^1$, double-cone coordinates are $((1-|2t-1|)x,2t-1)$ (same fibers as sphere map). For $X=I$, replace $x$ by $2x-1$ to get a filled diamond. Interior slices stay copies of $X$. For cpt $X$, preimage of any open nbd of bottom vertex contains $X\times[0,\varepsilon)$ by tube argument ⇒ all slices approach vertex near $0$.
- **경로 연결성** $C(X),\Sigma(X)$ path-connected for $X\ne\varnothing$. $Z$ path-connected iff ∀ $u,v\in Z$, ∃ cts $\gamma:I\to Z$ w/ $\gamma(0)=u$, $\gamma(1)=v$.
  **Pf.** ∀ $[(x,t)]$, $s\mapsto\pi(x,(1-s)t)$ gives cts path to common bottom vertex. Concatenate w/ reverse of path from second point. In $\Sigma(X)$, $s\mapsto\pi(x,t+s(1-t))$ also gives path to top vertex. Argument works for disconnected $X$.
- **한 점과의 join** Identify $X*\{p\}$ & sketch.  
  **Sol.** $X*\{p\}\cong(X\times I)/(X\times\{1\})\cong C(X)$ via $[(x,p,t)]\mapsto[(x,1-t)]$ w/ inverse reversing $t$ again. For $X=S^n$, compose w/ cone map: $[(x,p,t)]\mapsto(1-t)x$ gives $D^{n+1}$. For $n=1$, sketch top circle collapsing to $p$.

  ~~~text
  X×{1}   ╭─────╮       ● p
          │     │      / \
  X×{0}   ╰─────╯  ⇒  (___) X
  ~~~
- **두 점과의 join** $X*S^0\cong\Sigma(X)$ for $S^0=\{+,-\}$ discrete ⇒ $S^n*S^0\cong S^{n+1}$.  
  **Pf.** $g(x,\pm,t)=[x,(1\pm t)/2]$ cts on both clopen pieces. Linear height choices send $t=0$ to $1/2$ & $t=1$ to $1$ or $0$. At $t=0$ both signs go to $[x,1/2]$, at $t=1$ each sign gives its own vertex ⇒ induces cts $\bar g$. Inverse induced by $(x,s)\mapsto[(x,+,2s-1)]$ for $s\ge1/2$ & $[(x,-,1-2s)]$ for $s\le1/2$. Pieces agree at $1/2$, so cts by closed pasting & constant on each collapsed end. Composites identity.
- **두 구간의 join** $I*I\cong$ tetrahedron. Barycentric map $(x,y,t)\mapsto((1-t)(1-x),(1-t)x,t(1-y),ty)$ onto unit $3$-simplex. Last two coords sum to $t$. Recover $x$ if $t<1$, $y$ if $t>0$ ⇒ precisely join fibers. Apply [동형 판정](#quotient-homeo).

### 2.4 위상합·wedge·smash·붙임 공간

- **Top. sum** — $\coprod_\alpha X_\alpha$ (disjoint copies), $U$ open iff $U\cap X_\alpha$ open in $X_\alpha$ ∀ $\alpha$. Each summand clopen, as its intersections w/ summands are whole or $\varnothing$ & complement is union of other summands.
- **Pointed space / wedge** — $(X,x_0)$ w/ $x_0\in X$. $\bigvee_\alpha X_\alpha=(\coprod_\alpha X_\alpha)/{\sim}$ identifying all basepoints. For two summands, identify w/ $(X\times\{y_0\})\cup(\{x_0\}\times Y)\subseteq X\times Y$. For two circles this is a figure eight. Basepoints may be arbitrary. Circle rotations identify all choices. For $I\vee I$, choosing endpoints gives a single interval (puncture ⇒ $\le2$ components), choosing both midpoints gives a cross (central puncture ⇒ $4$).
- **Smash** — $X\wedge Y=(X\times Y)/[(X\times\{y_0\})\cup(\{x_0\}\times Y)]$ for pointed $(X,x_0),(Y,y_0)$.
- **Adjunction** — $A\subseteq X$, $f:A\to Y$ cts ⇒ $X\cup_fY=(X\sqcup Y)/{\sim}$ w/ $a\sim f(a)$ ∀ $a\in A$.

- **위상합과 붙임 공간** (a) Is $[0,1/2)\cup(5/2,3]$ open in $[0,1]\sqcup[2,3]$? (b) Identify $I\cup_f\{p\}$ for $f:\{0,1\}\to\{p\}$.  
  **Sol.** (a) Yes, both intersections relatively open in resp. summands. (b) $0\sim p\sim1$ ⇒ $I/(0\sim1)\cong S^1$. In general for $A\ne\varnothing$, $X\cup_f\{p\}\cong X/A$: $p$ is identified w/ class $[A]$. If attaching both endpoints of $I$ to corresponding endpoints of a second interval, both intervals give two arcs of $S^1$. Attach both endpoints instead to one interior point $q$ of second interval ⇒ loop on interval. Deleting $q$ leaves three components (open arc & two interval pieces), whereas punctured $S^1$ stays connected.
- **토러스의 경계상 (Mock E4b)** Let $q:I^2\to T^2$ use both parallel gluings. Torus coordinates send $q(\partial I^2)$ onto $(S^1\times\{1\})\cup(\{1\}\times S^1)\cong S^1\vee S^1$. Maps from summands induce cts bijection from cpt wedge to Hausdorff boundary image. Each pair of equally labelled sides gives one loop & all corners give their shared point. Sketch: $a$ (top/bottom) ⟲ ● ⟳ $b$ (left/right).
- **두 원의 smash** Identify $S^1\wedge S^1$.  
  **Sol.** Collapse preceding boundary wedge ⇒ $I^2/\partial I^2\cong S^2$ (same classes via composite quotient). Generalization: $S^m\wedge S^n\cong S^{m+n}$ ($m,n\ge1$). Present spheres as [boundary quotients of cubes](#boundary-collapse), basepoints = collapsed boundaries. For $I^{m+n}=I^m\times I^n$, product map followed by smash collapses precisely $(\partial I^m\times I^n)\cup(I^m\times\partial I^n)=\partial I^{m+n}$ to basepoint & is injective off boundary. Wedge closed in cpt Hausdorff $S^m\times S^n$ ⇒ smash Hausdorff ⇒ induced cts bijection from cpt boundary quotient is homeo. $S^0\wedge S^n\cong S^n$: identify entire copy over basepoint of $S^0$ w/ basepoint of other copy.
- **두 원의 wedge와 점을 뺀 torus** $S^1\vee S^1\cong T^2\setminus\{p\}$? No. Wedge cpt as quotient of finite sum of cpt spaces. Punctured torus nonclosed in Hausdorff $T^2$ ⇒ non-cpt.
- **원·쐐기합·토러스 구별** Removing wedge point disconnects $S^1\vee S^1$, while removing any one point from $S^1$ or $T^2$ leaves it connected. Removing two distinct points disconnects $S^1$ but leaves $T^2$ path-connected. In torus, finitely many deleted points can be avoided using horizontal & vertical circles: from any remaining pt take a short horizontal segment to a safe first coordinate, then move via that vertical circle to a horizontal circle at a safe second coordinate.
  **변형수축 참고 (Ch. IX).** On $[-1,1]^2\setminus\{0\}$, $H_s(u)=(1-s)u+su/\|u\|_\infty$, $0\le s\le1$. Fixes boundary pointwise ⇒ descends to punctured torus (product quotient w/ $I$, restricted off puncture), deforming it onto boundary wedge. This is weaker than a homeo.

<a id="countability"></a>

## 3. 가산성과 분리 공리

### 3.1 가산성·조밀성

- **Countable set** — finite or bijective w/ $\mathbb N$. $\mathbb N,\mathbb Z,\mathbb Q$ countably infinite. Finite space means $|X|<\infty$, so $|\tau|\le2^{|X|}$. It is first & second countable, separable, cpt & Lindelöf.
- **Countably cpt** — ∀ countable open cover, ∃ finite subcover.
- **Nbd basis at $x$** — $\mathcal B_x\subseteq\mathcal N_x$ s.t. ∀ $N\in\mathcal N_x$, ∃ $B\in\mathcal B_x$ w/ $B\subseteq N$.
- **First countable** — ∀ $x\in X$, ∃ countable nbd basis $\mathcal B_x$.
- **Basis on $X$ / for $\tau$** On a set, $\mathcal B$ covers $X$ & ∀ $B_1,B_2\in\mathcal B$, $x\in B_1\cap B_2$ ⇒ ∃ $B\in\mathcal B$ w/ $x\in B\subseteq B_1\cap B_2$ ⇒ unions generate a top. For given $\tau$, require $\mathcal B\subseteq\tau$ & every open $U$ is such a union.
- **Second countable** — $\tau$ has a countable basis (finite or bijective w/ $\mathbb N$).
- **Dense $A\subseteq X$** — $\overline A=X$ iff ∀ nonempty open $U\subseteq X$, $A\cap U\ne\varnothing$. Here $\overline A=\bigcap\{F\supseteq A:F\text{ closed}\}$. $x\in\overline A$ iff every open nbd of $x$ meets $A$ (a disjoint open nbd gives a closed complement containing $A$ & missing $x$. If $x\notin\overline A$, use $X\setminus\overline A$ as disjoint open nbd) ⇒ dense criterion.
- **Separable** — ∃ countable dense $A\subseteq X$.
- **Lindelöf** — ∀ open cover, ∃ countable subcover.

- **가산성의 기본 함의** Prove (a) second ⇒ first countable (b) metric ⇒ first countable (c) countable ⇒ separable (d) cpt ⇒ Lindelöf & countably cpt.   (e) Second countable ⇒ separable.
  **Pf.** (a) From countable basis $\mathcal B$, use $\{B\in\mathcal B:x\in B\}$ at $x$. (b) Use $\{B(x,1/n):n\ge1\}$ at $x$. (c) $X$ itself countable dense. (d) Finite subcover countable & countable open covers are open covers. (e) Choose one point per nonempty member of countable basis ⇒ countable dense set.
- **Sorgenfrey 직선** Sorgenfrey line (basis $[a,b)$, $a<b$): first & second countable?  
  **Sol.** (a) Yes, $\mathcal B_x=\{[x,x+1/n):n\ge1\}$. If $x\in[a,b)$ then $[x,x+1/n)\subseteq[a,b)$ for $1/n<b-x$. (b) No. Any basis has $B_x$ w/ $x\in B_x\subseteq[x,x+1)$ ⇒ $\min B_x=x$ ⇒ $x\mapsto B_x$ injective ⇒ uncountable.  
  **보통 위상과 비교.** $\tau_{\rm usual}\subsetneq\tau_{\rm Sorgenfrey}$ as $(a,b)=\bigcup_{a<s<b}[s,b)$ & $[0,1)$ open only in Sorgenfrey.  
  **수치 예.** In usual $\mathbb R$, $\sqrt2\in(1.4,1.42)\subseteq(1.3,1.5)$ uses rational endpoints. In Sorgenfrey, any basis member $B$ w/ $\sqrt2\in B\subseteq[\sqrt2,\sqrt2+1)$ has $\min B=\sqrt2$.  
  **조밀성·Lindelöf.** $[a,b)$ also closed (its complement is open in this top.), & $\mathbb Q$ dense. Given any open cover, choose $[x,b_x)$ inside a member ∀ $x$. Set $V=\bigcup_x(x,b_x)$, usual-open. By usual second countability, countably many $(x,b_x)$ cover $V$. For $x\notin V$, intervals $(x,b_x)$ are pairwise disjoint (if $x<y<b_x$ then $y\in V$), so distinct rational witnesses make $\mathbb R\setminus V$ countable. Add one chosen cover member per remaining $x$ ⇒ Lindelöf. ⇒ separable or Lindelöf need not imply second countable outside metric spaces.
- **유리수의 조밀성** Show $\mathbb Q$ dense in usual $\mathbb R$ ⇒ separable.  
  **Pf.** For $x<y$, choose $n$ w/ $n(y-x)>1$. $m=\lfloor nx\rfloor+1$ ⇒ $nx<m<ny$ ⇒ $m/n\in(x,y)\cap\mathbb Q$. Every nonempty open contains interval ⇒ $\mathbb Q$ dense & countable.
- **실수·유한 이산 공간의 제2가산성** Usual $\mathbb R$: $\mathcal B=\{(p,q):p,q\in\mathbb Q,\ p<q\}$ countable by $\mathbb Q^2$. Given $(x-\varepsilon,x+\varepsilon)\subseteq U$, pick rationals $p\in(x-\varepsilon,x)$, $q\in(x,x+\varepsilon)$ ⇒ $x\in(p,q)\subseteq U$. In $\mathbb R^n$ use rational boxes. In discrete $X$ use singleton basis, so countable discrete $X$ is second countable (incl. finite discrete). Uncountable discrete $X$ fails as every basis contains every singleton.
- <a id="countability-implications"></a>**Lindelöf와 제2가산성** (a) Second countable ⇒ Lindelöf. (b) Separable metric ⇒ second countable.  
  **Pf.** (a) ∀ basis member $B$ contained in some cover member, choose one such $G_B$. ∀ $x$, choose $x\in G$ from cover & basis member $x\in B\subseteq G$ ⇒ $x\in G_B$. Countably many $G_B$ form subcover. (b) For countable dense $A$, use $\{B(a,1/n):a\in A,n\ge1\}$. Given $B(x,r)$, choose $2/n<r$ & $a\in A\cap B(x,1/n)$ ⇒ $x\in B(a,1/n)\subseteq B(x,r)$.
- **거리공간의 가산성 동치** Separable ⇒ second countable ⇒ Lindelöf by [가산성 함의](#countability-implications). For Lindelöf ⇒ separable, ∀ $n$, choose countable subcover of $\{B(x,1/n):x\in X\}$. Union $A$ of chosen centers is countable. Given $B(x,r)$, take $1/n<r$ & chosen $a$ w/ $x\in B(a,1/n)$ ⇒ $a\in A\cap B(x,r)$ ⇒ dense. ⇒ Usual $\mathbb R$ is Lindelöf, while its countable unbounded-radius cover has no finite subcover.

### 3.2 분리 공리·정칙성·정규성

- **$T_0$ (Kolmogorov), $T_1$ (Fréchet)** — ∀ distinct $x,y$, $T_0$ requires ∃ open $U$ containing exactly one. $T_1$ requires ∃ open $U\ni x,\ V\ni y$ w/ $y\notin U,\ x\notin V$. Equiv. for $T_1$: every singleton closed.
- **$T_2$ (Hausdorff)** [열린 근방 정의와 net 판정](#d15).
- **$T_3$** — ∀ closed $F\subseteq X$ & $x\notin F$, ∃ disjoint open $U\ni x,\ V\supseteq F$.
- **Regular** — $T_1$ & $T_3$.
- **$T_4$** — ∀ disjoint closed $F,G\subseteq X$, ∃ disjoint open $U\supseteq F,\ V\supseteq G$.
- **Normal** — $T_1$ & $T_4$.
- **Urysohn lemma** — $X$ normal & $F,G$ nonempty disjoint closed ⇒ ∃ cts $f:X\to I$ w/ $f(F)=\{0\}$ & $f(G)=\{1\}$.  
  **Pf. idea.** Normality gives shrinkage $C$ closed $\subseteq U$ open ⇒ ∃ open $V$ w/ $C\subseteq V\subseteq\overline V\subseteq U$. Starting at $U_1=X\setminus G$ & shrinking around $F$, insert dyadic $U_t$ recursively s.t. $F\subseteq U_0$ & $\overline{U_s}\subseteq U_t$ for $s<t$. $f(x)=\inf\{t:x\in U_t\}$, default $1$ off $U_1$. For $r\in I$, $\{f<r\}=\bigcup_{t<r}U_t$ & $\{f>r\}=\bigcup_{t>r}(X\setminus\overline{U_t})$ ⇒ cts.
- **함의** Normal ⇒ regular ⇒ $T_2\Rightarrow T_1\Rightarrow T_0$. By $T_1$, singletons are closed. Apply $T_4$ to $F,\{x\}$ for $T_3$ & apply $T_3$ to $\{y\},x$ for $T_2$. Also $T_0$ & $T_3$ ⇒ $T_2$: $T_0$ gives open $U$ containing exactly one pt, then $T_3$ separates that pt from closed $X\setminus U$. Product preserves $T_0$ by pulling back a separating open from a differing coord.
- **두 점 Sierpiński 공간의 분리 공리** Opens $\varnothing,\{0\},X$. $T_0$ by $\{0\}$. $\neg T_1$ as only $X$ contains $1$. $\neg T_3$ for $0$ vs. closed $\{1\}$, whose only open superset is $X$. $T_4$ vacuous (every nonempty closed set contains $1$).
- <a id="right-ray"></a>**오른쪽 반직선 위상의 분리 공리** $\tau=\{\varnothing,\mathbb R\}\cup\{(a,\infty):a\in\mathbb R\}$. For $x<y$, $(x,\infty)$ separates exactly one ($T_0$), while every open containing $x$ contains $y$ ($\neg T_1,\neg T_2$). Closed $F=(-\infty,0]$ has only open superset $\mathbb R$ ⇒ cannot separate $1$ from $F$ ($\neg T_3$). Nonempty closed sets always meet ⇒ $T_4$ vacuous. See §1.3 for cptness.
- **거리공간과 거리 위상** $d:X^2\to[0,\infty)$ w/ $d(x,y)=0$ iff $x=y$, symmetry & $d(x,z)\le d(x,y)+d(y,z)$. $B(x,r)=\{y:d(x,y)<r\}$ for $r>0$. $U$ open iff ∀ $x\in U$, ∃ $r>0$ s.t. $B(x,r)\subseteq U$.

- <a id="p310"></a>**거리공간의 정칙성** Metric ⇒ regular.  
  **Pf.** $T_1$ by [거리공간의 Hausdorff 성질](#p112). For $x\notin F$ closed choose $B(x,r)\subseteq X\setminus F$. $U=B(x,r/2)$, $V=X\setminus\{z:d(x,z)\le r/2\}$ are disjoint open, $x\in U$, $F\subseteq V$ ⇒ $T_3$. Closed-ball check: if $d(x,z)>s$, $B(z,d(x,z)-s)$ misses $\{y:d(x,y)\le s\}$ by triangle inequality.
- **정칙성의 유전** Regular hereditary.  
  **Pf.** $Y\subseteq X$: intersect $T_1$ witnesses w/ $Y$. If $A$ closed in $Y$ & $y\in Y\setminus A$, write $A=F\cap Y$ w/ $F$ closed in $X$ ⇒ $y\notin F$. Separate $y,F$ via $T_3$ in $X$, then intersect both open nbds w/ $Y$.
- **거리공간의 정규성** Metric ⇒ normal.  
  **Pf.** $T_1$ by [거리공간의 정칙성](#p310). For disjoint closed $A,B$, ∀ $a\in A$ choose $r_a>0$ s.t. $B(a,r_a)\cap B=\varnothing$, & symmetrically $r_b$ at $b\in B$. Unions of balls w/ radii $r_a/2$ & $r_b/2$ contain $A,B$, resp. A point in both would give $d(a,b)<(r_a+r_b)/2\le\max(r_a,r_b)\le d(a,b)$ ⇒ disjoint.
- **정칙 Lindelöf 공간의 정규성** Regular + Lindelöf ⇒ normal.  
  **Pf.** $T_1$ given. For disjoint nonempty closed $A,B$, regularity gives open $U_a\ni a$ w/ $\overline U_a\cap B=\varnothing$ & open $V_b\ni b$ w/ $\overline V_b\cap A=\varnothing$ (use disjoint open nbds of pt & opposite set). Add $X\setminus(A\cup B)$ to cover $X$ ⇒ countable selections $(U_n),(V_n)$ covering $A,B$, resp. Set $G_n=U_n\setminus\bigcup_{i\le n}\overline V_i$, $H_n=V_n\setminus\bigcup_{i\le n}\overline U_i$. These are open & $G_n\cap H_m=\varnothing$ as $m\le n$ or $n\le m$. $\bigcup G_n\supseteq A$, $\bigcup H_n\supseteq B$ as removed closures miss corresponding sets ⇒ $T_4$.
- **콤팩트 Hausdorff ⇒ normal (주석 보충)** Point–cpt separation gives regularity as closed $F$ is cpt. For disjoint closed $A,B$, use regularity to choose disjoint open $U_a\ni a,V_a\supseteq B$ ∀ $a\in A$. Finite $U_{a_i}$ cover cpt $A$ ⇒ $\bigcup_i U_{a_i}$ & $\bigcap_i V_{a_i}$ separate. Same proof for cpt regular $X$. W/o finite reduction, $\bigcap_{a\in A}V_a$ may fail open.
- **Regular ⇏ normal (교재 보충)** Sorgenfrey plane is $T_1$ & has a clopen rectangle basis ⇒ regular. Antidiagonal $E=\{(x,-x):x\in\mathbb R\}$ closed discrete & uncountable: basic rectangles from any antidiagonal pt meet $E$ only there, & its complement is usual-open. Niemytzki (Moore) plane uses ordinary open discs above axis & nbds $\{p\}\cup$ open disc tangent at $p$ on axis. It is $T_1$ by Euclidean refinement & regular (smaller tangent nbd closure stays inside larger tangent nbd), w/ closed discrete boundary axis $E$. Both have countable dense set $D$ (rational coord. pts, above axis for Moore). If normal, ∀ $H\subseteq E$ choose disjoint opens $U_H\supseteq H,\ V_H\supseteq E\setminus H$. Distinct subsets give distinct traces $U_H\cap D$: for $p\in H\setminus H'$ use nonempty open $U_H\cap V_{H'}$ meeting $D$ (swap if needed). Contradiction $|\mathcal P(E)|>|\mathcal P(D)|$.

### 3.3 유한 공간의 판정

In finite $X$, verify $\varnothing,X\in\tau$ & closure under pairwise $\cup,\cap$. Closed sets are complements. Minimum opens are $U_x$ at $x$ & $V_F=\bigcup_{x\in F}U_x$ above closed $F$. $\{U_x\}$ is a nbd basis as $U_x\subseteq N$ ∀ nbd $N$ of $x$. For distinct points, $T_0$ iff $U_x\ne U_y$, $T_1$ iff all $U_x=\{x\}$ ($T_2$ equivalent here). $T_3$ iff $U_x\cap V_F=\varnothing$ ∀ closed $F$ & $x\notin F$. $T_4$ iff $V_F\cap V_G=\varnothing$ ∀ disjoint closed $F,G$.

- **세 점 공간의 분리 공리** On $X=\{a,b,c\}$ classify $T_0$–$T_4$, regular & normal. All listed topologies include $\varnothing,X$.

  | Extra opens | Axioms holding | Reason |
  |---|---|---|
  | (i) $\{a\},\{b\},\{a,b\}$ | $T_0,T_4$ | $U_x$ pairwise distinct. $U_c=X$ ⇒ $\neg T_1$. Closed $\{c\}$ cannot be separated from $a$ ⇒ $\neg T_3$. All nonempty closed sets contain $c$ ⇒ $T_4$ vacuous. |
  | (ii) $\{a\},\{b,c\}$ | $T_3,T_4$ | $U_b=U_c$ ⇒ $\neg T_0$. Clopen blocks $\{a\},\{b,c\}$ give required separations. |
  | (iii) $\{a\},\{a,b\}$ | $T_0,T_4$ | $U_x$ pairwise distinct. $a\in U_b$ ⇒ $\neg T_1$. Closed $\{b,c\}$ has only open superset $X$ ⇒ $\neg T_3$. All nonempty closed contain $c$. |
  | (iv) Discrete | All, regular & normal | Use singletons for points & closed sets themselves for closed-set nbds. |
  | (v) Trivial | $T_3,T_4$ | $U_a=U_b=X$ ⇒ $\neg T_0$. Only closed sets $\varnothing,X$ ⇒ no nontrivial pair to separate. |

  If one closed set is $\varnothing$, use disjoint open $\varnothing,X$. (i)–(iii),(v) fail $T_1$ ⇒ neither regular nor normal. Examples of $T_3\land\neg T_2$, $T_4\land\neg T_3$, $T_0\land\neg T_1$ are (ii), (i), (iii), resp. For $\neg T_2$ use (v), & for $T_3$ use (iv).  
  **(ii)의 제1가산성·부분공간** $\mathcal B_a=\{\{a\}\}$, $\mathcal B_b=\mathcal B_c=\{\{b,c\}\}$ by minimal nbds. For $Y=\{a,b\}$, $\tau_Y=\{\varnothing,\{a\},\{b\},Y\}$ by intersection ⇒ discrete ⇒ Hausdorff.
- **유한 T₁ 공간** Finite $T_1$ ⇒ discrete.   For finite $X$, discrete iff $T_1$ iff $T_2$ iff regular iff normal.
  **Pf.** $T_1$ ⇒ every singleton closed. Every subset finite union of singletons ⇒ closed ⇒ every complement open.
- **Sierpiński 곱의 닫힌 집합·분리·부분공간** Use [좌표 $a,b,c,d$](#sierpinski-product). Closed sets: $X,\varnothing,\{b,c,d\},\{c,d\},\{b,d\},\{d\}$. $T_0$ as $U_x$ distinct, $\neg T_1,\neg T_2$ as $U_d=X$, $\neg T_3$ via $a,\{d\}$, $T_4$ vacuous as every nonempty closed set contains $d$. $\neg T_1$ ⇒ neither regular nor normal. Dense iff contains $a$ (open singleton & every nonempty open contains it), so separable. $\tau$ finite ⇒ second & first countable. Diagonal $\{a,d\}$ Sierpiński via open singleton $\{a\}$, antidiagonal $\{b,c\}$ discrete by intersecting w/ $\{a,b\},\{a,c\}$.
- **두 블록 위상 (26–27강 5번)** $X=\{a,b,c,d\}$, $\tau=\{\varnothing,X,\{a,b\},\{c,d\}\}$. $U_a=U_b=\{a,b\}$ ⇒ $\neg T_0,\neg T_1,\neg T_2$. Closed sets clopen, so for $x\notin F$ use $U=X\setminus F$, $V=F$ ⇒ $T_3$. Disjoint closed sets themselves open ⇒ $T_4$. Neither regular nor normal as $\neg T_1$.
- **서로소 닫힌 쌍을 실제로 분리하는 $T_4$ (26–27강 6번)** $X=\{a,b,c,d\}$, $B=\{a,b,c\}$, $\tau=\{\varnothing,X,\{a\},B,\{d\},\{a,d\}\}$. Closed sets $\varnothing,X,\{b,c,d\},\{d\},B,\{b,c\}$. Only disjoint nonempty pairs are $\{d\}$ vs. $B$ or $\{b,c\}$. In both cases choose disjoint opens $\{d\},B$ ⇒ $T_4$. $\neg T_3$: $a\notin\{b,c\}$ but every open superset of $\{b,c\}$ contains $a$. $\neg T_1$: every open nbd of $b$ contains $a$ ⇒ $\neg$ normal.
- **서로소 닫힌 쌍을 분리하지 못하는 공간 (Mock E6)** $X=\{a,b,c,d\}$, $\tau=\{\varnothing,X,\{a\},\{b\},\{a,b\},\{a,b,c\},\{a,b,d\}\}$. Closed sets $\varnothing,X,\{b,c,d\},\{a,c,d\},\{c,d\},\{d\},\{c\}$. Only disjoint nonempty pair $\{c\},\{d\}$. $U_c\cap U_d=\{a,b\}$ ⇒ $\neg T_4$. $a\in U_c$ ⇒ $\neg T_3$ via $a,\{c\}$ & $\neg T_1$ via $c,a$. All $U_x$ distinct ⇒ $T_0$. Compare $T_4$ here w/ preceding nonvacuous yes & [right-ray vacuous yes](#right-ray).
- **네 점 공간의 조밀성과 분리 공리** $X=\{a,b,c,d\}$, $\tau=\{\varnothing,X,\{a\},\{b\},\{a,b\},\{a,b,c\}\}$. (a) Closed sets? (b) Least dense subset & separability? (c) $T_0$–$T_4$?  
  **Sol.** (a) $X,\varnothing,\{b,c,d\},\{a,c,d\},\{c,d\},\{d\}$. (b) $\{a,b\}$ forced by open singletons & meets every nonempty open ⇒ dense, countable ⇒ separable. (c) $T_0$ as $U_x$ distinct. $\neg T_1,\neg T_2$ as $U_d=X$. $\neg T_3$ as closed $\{d\}$ cannot be separated from $a$. $T_4$ vacuous as every nonempty closed contains $d$.
- **네 점 공간에서 제1가산성을 직접 확인** $X=\{a,b,c,d\}$, $\tau=\{\varnothing,X,\{a\},\{b\},\{a,b\},\{c,d\},\{a,c,d\},\{b,c,d\}\}$.  
  **Sol.** $U_a=\{a\},\ U_b=\{b\},\ U_c=U_d=\{c,d\}$. $\mathcal B_x=\{U_x\}$ countable nbd basis.
- **네 점 공간에서 폐포·정규성·부분공간** $X=\{a,b,c,d\}$, $\tau=\{\varnothing,X,\{a\},\{b,c\},\{a,b,c\}\}$.  
  (a) Closed sets & $\overline{\{b\}}$ ⇒ $X,\varnothing,\{b,c,d\},\{a,d\},\{d\}$ by complements. Closure $\{b,c,d\}$ by intersection of closed supersets.  
  (b) $\overline{\{b,c\}}=\{b,c,d\}$ ⇒ $\{b,c\}$ non-dense. Dense iff contains $a$ & at least one of $b,c$, using opens $\{a\},\{b,c\}$.  
  (c) $T_0,T_3,T_4$, normal? $\neg T_0$ as $U_b=U_c$. $\neg T_3$ via $a,\{d\}$ as $U_d=X$. $T_4$ vacuous as $d$ in all nonempty closed. $\neg T_1$ ⇒ $\neg$ normal.  
  (d) For $Y=\{a,d\}$, $\tau_Y=\{\varnothing,\{a\},Y\}$ by intersection. $T_0$ via $\{a\}$. $\neg T_3$ as closed $\{d\}$ has only open nbd $Y$, so cannot separate from $a$.
- **다섯 점 공간의 폐포·조밀성** $X=\{a,b,c,d,e\}$, $\tau=\{\varnothing,X,\{a\},\{c\},\{a,c\},\{c,d\},\{a,c,d\},\{b,c,d,e\}\}$. (a) Closed sets? (b) $\overline{\{a,c\}}$ & dense? (c) $\overline{\{b\}},\overline{\{c\}}$? (d) All dense sets & least? (e) Separable? $T_0$?  
  **Sol.** (a) Complements: $X,\varnothing,\{b,c,d,e\},\{a,b,d,e\},\{b,d,e\},\{a,b,e\},\{b,e\},\{a\}$. (b) $X$ only closed superset ⇒ dense. (c) $\{b,e\},\{b,c,d,e\}$, resp., by intersecting closed supersets. (d) Exactly supersets of $\{a,c\}$ ($8$), as $\{a\},\{c\}$ are open & every nonempty open meets $\{a,c\}$. (e) Separable by (b) & finiteness. $\neg T_0$ as $U_b=U_e=\{b,c,d,e\}$. Also $\neg T_1,\neg T_2$ by $\neg T_0$. $\neg T_3$ via $c,\{b,e\}$ (minimum open above $\{b,e\}$ contains $c$). $T_4$ holds: disjoint nonempty closed pairs consist of $\{a\}$ & one of $\{b,e\},\{b,d,e\},\{b,c,d,e\}$, separated by opens $\{a\}$ & $\{b,c,d,e\}$.
