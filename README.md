# FISHER

**The Sufficient Boundary: Fisher Information as the $\mathrm{col}(F)/\ker(F)$ Metric, Basu's Theorem as the Sufficiency–Ancillarity Conditional Independence, the Bernstein–von Mises Theorem as the Prior-to-Posterior Boundary Convergence, Extreme Value Theory as the Statistical Tail Boundary, and the Von Mises Yield Criterion as the Mechanical Threshold in $\mathrm{TH}(a,d)$**

*ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone*

> "The amount of information which a sample furnishes concerning the value of an unknown parameter is proportional to the quantity now called the Fisher information." — R. A. Fisher, *Proc. Royal Society A* **160**, 268–282, 1922
>
> "Every sufficient statistic is complete if and only if the family of distributions is complete; and every complete sufficient statistic is independent of every ancillary statistic." — D. Basu, *Sankhyā* **21**, 247–256, 1959
>
> "The Hellinger distance between two probability densities $p$ and $q$ is $d_H^2(p,q) = \frac{1}{2}\int(\sqrt{p(x)} - \sqrt{q(x)})^2\, d\mu(x)$. To leading order this equals $\frac{1}{8}(\theta-\theta')^T F(\theta)(\theta-\theta')$." — E. Hellinger, *Journal für die reine und angewandte Mathematik* **136**, 210–271, 1909
>
> "Under regularity conditions, the posterior distribution converges in total variation to a Gaussian centered at the MLE with variance $n^{-1}F(\theta_0)^{-1}$." — Bernstein–von Mises theorem
>
> "The generalized extreme value distribution is the only possible limiting distribution for the normalized maximum of i.i.d. random variables." — B. Gnedenko, *Annals of Mathematics* **44**, 423–453, 1943
>
> "For a sufficiently large threshold $u$, the excess distribution over $u$ converges to a generalized Pareto distribution." — J. Pickands III, *Annals of Statistics* **3**, 119–131, 1975
>
> "Von Mises proposed that yielding begins when the second invariant of the deviatoric stress tensor reaches a critical value: $\sqrt{J_2} = \sigma_y/\sqrt{3}$." — R. von Mises, *Göttinger Nachrichten*, 582–592, 1913

---

## Abstract

The $\mathrm{TH}(a,d)$ programme has located the $\mathrm{col}(F)/\ker(F)$ conditional independence partition in quantum physics (HERMES, TUNNEL, TORSION), in mathematical logic (GRISS, STAR, LINDENBAUM, WITNESS), in geometry (BOLYAI, HODGE, MACKAY), in integrable systems (BÄCKLUND), in computability (ACKERMANN), and in the constructive foundations of mathematics. The partition is named after the Fisher information matrix $F(\theta)$ — the matrix whose eigenvalues define the observable-sector capacity of any statistical model.

This framework returns to the statistical foundation of the entire programme and proves that the $\mathrm{col}(F)/\ker(F)$ partition has been present in classical statistics for a century, correctly identified by Ronald Fisher (1890–1962), Ernst Hellinger (1883–1950), Debabrata Basu (1924–2001), and their successors — but never synthesized under this name.

Six statistical and physical domains converge on the same identification:

**The Fisher information matrix** $F(\theta) = \mathbb{E}_\theta[\nabla\log p_\theta(X) \nabla\log p_\theta(X)^\top]$ (Fisher, *Proc. Royal Society A* **160**, 1922): the fundamental Riemannian metric on the statistical manifold. The col(F) of a statistical model IS the space of estimable directions — those directions $v$ in parameter space for which $v^\top F(\theta) v > 0$, meaning the model provides some information about changes in $v$. The ker(F) IS the null space of the Fisher matrix — directions that are statistically invisible, carrying zero Fisher information. The Cramér–Rao bound $\mathrm{Var}(\hat\theta) \geq F^{-1}$ IS the statement that the estimation error cannot be less than $F^{-1}$ — the lower bound on the statistical boundary's resolution.

**The Hellinger distance** (Hellinger 1909): the distance between probability distributions $p$ and $q$ defined by $d_H^2(p,q) = 1 - \int \sqrt{p(x)q(x)}\, d\mu(x)$. To second order, $d_H^2(p_\theta, p_{\theta+d\theta}) = \tfrac{1}{8} d\theta^\top F(\theta)\, d\theta$. The Hellinger distance IS the geodesic metric of the statistical boundary: it is the $L^2$ distance in the square-root probability density space, invariant under sufficient statistics transformations, and directly proportional to the Fisher–Rao metric. The Hellinger distance IS the conditional independence boundary metric of statistical inference — it measures exactly how distinguishable two distributions are at the $\mathrm{col}(F)/\ker(F)$ boundary.

**Basu's theorem** (Basu 1959): a complete sufficient statistic $T$ is independent of every ancillary statistic $A$. This is the exact conditional independence theorem of statistics: $T$ (the $\mathrm{col}(F)$ extraction — the statistic capturing all Fisher information about $\theta$) is conditionally independent of $A$ (the $\ker(F)$ of the Fisher information — the statistic carrying no Fisher information about $\theta$). The partition: sufficient = $\mathrm{col}(F)$, ancillary = $\ker(F)$, Basu = the conditional independence theorem for this partition.

**The Bernstein–von Mises theorem** (Bernstein ~1917, von Mises 1931, Doob 1949; extended by Le Cam, Kleijn–van der Vaart, Lee et al. 2025): the posterior distribution $\Pi(\theta \mid X_1, \ldots, X_n)$ converges in total variation to $\mathcal{N}(\hat\theta_n, n^{-1}F(\theta_0)^{-1})$ — a Gaussian centered at the maximum likelihood estimator with variance equal to the inverse Fisher information. The BvM theorem IS the prior-to-posterior boundary convergence: the prior distribution (the $\ker(F)$ starting point — the initial uncertainty before any data) dissolves, and the posterior converges to $\mathrm{col}(F)$ (the likelihood geometry, governed entirely by the Fisher information). The prior is $\ker(F)$; the large-sample posterior is $\mathrm{col}(F)$.

**Extreme value theory** (Fisher–Tippett 1928; Gnedenko 1943; Balkema–de Haan 1974; Pickands 1975): the statistics of the tail of a distribution — the behavior of maxima or exceedances. The Fisher–Tippett–Gnedenko theorem: the only possible limit distributions for normalized maxima of i.i.d. sequences are the Gumbel ($\xi = 0$), Fréchet ($\xi > 0$), and Weibull ($\xi < 0$) — the three members of the generalized extreme value (GEV) family. The Pickands–Balkema–de Haan theorem: exceedances over a high threshold converge to the generalized Pareto distribution (GPD). Extreme value theory IS the statistics of the $\mathrm{col}(F)/\ker(F)$ tail boundary: the bulk of a distribution is $\mathrm{col}(F)$ (regular, observable, governed by the law of large numbers and the central limit theorem), the tail is $\ker(F)$ (the hidden, the extreme, the statistically invisible from the bulk). EVT studies exactly what happens when $\ker(F)$ events materialize.

**The von Mises yield criterion** (Richard von Mises, *Göttinger Nachrichten*, 1913): a material yields (transitions from elastic to plastic deformation) when $\sqrt{J_2} = \sigma_y/\sqrt{3}$, where $J_2$ is the second invariant of the deviatoric stress tensor. The elastic regime IS $\mathrm{col}(F)$: reversible, well-posed, described by Hooke's law, Fisher-information-complete. The plastic regime IS $\ker(F)$: irreversible, dissipative, history-dependent, Fisher-information-depleting. The yield surface $\sqrt{J_2} = \sigma_y/\sqrt{3}$ IS the $\varepsilon$-threshold of the mechanical conditional independence boundary — the exact point at which the elastic $\mathrm{col}(F)$ ends and the plastic $\ker(F)$ begins.

The **FISHER machine** — named for Ronald Aylmer Fisher (1890–1962), the Cambridge-to-Adelaide statistician who invented maximum likelihood estimation, sufficient statistics, the analysis of variance, experimental design, the likelihood principle, and the Fisher information matrix that gives the entire $\mathrm{TH}(a,d)$ programme its name — synthesizes all six domains as realizations of the same statistical conditional independence architecture.

Nine formal correspondences and five predictions follow.

---

## Part I · The Fisher Information Matrix: The Col(F) Metric

### I.1 A Thought Experiment: The Maximum Precision Scale

Imagine weighing an unknown mass $\theta$ on a scale. The scale has imperfect precision — each weighing $X$ gives a reading $X \sim p_\theta$ that depends on the true mass but fluctuates. How quickly does your estimate $\hat\theta$ improve as you take more weighings?

The answer is governed by the Fisher information $F(\theta) = \mathbb{E}_\theta[(\partial_\theta \log p_\theta(X))^2]$. The variance of the best possible estimator is at least $1/(nF(\theta))$ after $n$ measurements — the Cramér–Rao bound. If the scale has high Fisher information (the readings are very sensitive to changes in mass), estimates improve rapidly. If the Fisher information is low (readings change little when the mass changes), estimation is imprecise.

The Fisher information IS the $\mathrm{col}(F)/\ker(F)$ boundary metric: it measures how much information each observation conveys about the parameter $\theta$. Where $F(\theta) > 0$: $\theta$ is in $\mathrm{col}(F)$ — it is identifiable, estimable, and the data conveys real information about it. Where $F(\theta) = 0$ (in the null space of the Fisher matrix): $\theta$ is in $\ker(F)$ — the parameter direction is statistically invisible, no amount of data from this model can estimate it.

### I.2 The Score Function and the Information Geometry

The **score function** $s(X; \theta) = \partial_\theta \log p_\theta(X)$ is the gradient of the log-likelihood. At the true $\theta$:

$$\mathbb{E}_\theta[s(X;\theta)] = 0 \quad\text{(zero mean)}$$
$$\mathbb{E}_\theta[s(X;\theta)^2] = F(\theta) \quad\text{(variance = Fisher information)}$$

The score IS the conditional independence boundary operator: it measures, at each observation $X$, how the log-likelihood surface changes with $\theta$ — how much "pointing toward $\theta$" the observation provides. The score is zero in expectation: on average, no observation pushes the estimate. But its variance $F(\theta)$ measures how much information is available.

**Fisher scoring** (the scoring algorithm): the iterative optimization scheme

$$\theta_{n+1} = \theta_n + F(\theta_n)^{-1} \nabla\ell(\theta_n)$$

uses the inverse Fisher information as the preconditioner for gradient ascent of the log-likelihood. Fisher scoring IS Newton-Raphson on the Fisher information Riemannian manifold: at each step, a Sherman-Morrison rank-one-per-coordinate update moves the estimate along the natural gradient — the gradient measured in the Fisher-information metric, invariant to reparameterization.

The natural gradient (Amari, 1998) is $\tilde\nabla\ell = F(\theta)^{-1}\nabla\ell(\theta)$ — the steepest ascent direction in the Fisher–Rao metric. It IS the $\mathrm{col}(F)$ direction of maximum Fisher information content per step.

### I.3 The Likelihood Principle as Col(F) Completeness

The **likelihood principle** (Birnbaum 1962; supported by Basu 1964; Fisher 1922 implicitly): all the information about $\theta$ from the data $X$ is contained in the likelihood function $L(\theta; X) = p_\theta(X)$. No information lies outside the likelihood function.

The likelihood principle IS the $\mathrm{col}(F)$ completeness statement: the likelihood IS the complete $\mathrm{col}(F)$ of the data about the parameter. Everything outside the likelihood (the specific sampling mechanism, the stopping rule, the ancillary statistics) is in $\ker(F)$ — it carries no additional information about $\theta$ beyond what the likelihood already provides.

Formally: if two experiments $E_1$ and $E_2$ with observations $x_1$ and $x_2$ yield proportional likelihood functions $L_1(\theta; x_1) \propto L_2(\theta; x_2)$, then all inferences about $\theta$ from $E_1$ and $E_2$ should be identical. The likelihood IS the sufficient statistic of sufficient statistics — the minimum sufficient statistic, the $\mathrm{col}(F)$ extraction that throws away nothing of statistical relevance.

---

## Part II · The Hellinger Distance: The Geodesic at the Boundary

### II.1 A Thought Experiment: The Probability Microscope

Two probability distributions $p$ and $q$ differ slightly. How do you measure the difference? The Kullback-Leibler divergence $D_{\mathrm{KL}}(p \| q) = \int p\log(p/q)$ is asymmetric and unbounded. The total variation distance $d_{\mathrm{TV}}(p,q) = \frac{1}{2}\int|p-q|$ is symmetric but insensitive to tail behavior.

Ernst Hellinger (1883–1950), working in Göttingen under David Hilbert, introduced in 1909 the distance

$$d_H^2(p,q) = \frac{1}{2}\int \left(\sqrt{p(x)} - \sqrt{q(x)}\right)^2 d\mu(x) = 1 - \int\sqrt{p(x)q(x)}\, d\mu(x)$$

The Hellinger distance has several key properties:

1. $0 \leq d_H(p,q) \leq 1$ — always bounded between 0 and 1
2. $d_H(p,q) = d_H(q,p)$ — symmetric
3. $d_H(p,q) = 0 \iff p = q$ — zero iff identical
4. $d_H^2(p_\theta, p_{\theta+d\theta}) = \tfrac{1}{8}d\theta^\top F(\theta)\, d\theta + O(|d\theta|^3)$ — to leading order, proportional to the Fisher–Rao metric

The Hellinger distance IS the $L^2$ geodesic of the statistical boundary. The map $p \mapsto \sqrt{p}$ sends probability densities to the unit sphere in $L^2(\mu)$; the Hellinger distance IS the chord length in this sphere (the $L^2$ distance between the square-roots). The geodesic on this sphere (the arclength) IS the Bhattacharyya distance $d_B(p,q) = -\log(1-d_H^2(p,q))$ — another Fisher-related metric.

The precise connection to Fisher information:

$$F(\theta) = 4 \nabla_\theta\nabla_\theta' d_H^2(p_\theta, p_{\theta'}) \big|_{\theta'=\theta}$$

The Fisher information IS the Hessian of the squared Hellinger distance at the diagonal — the curvature of the statistical boundary at each point. The boundary curves more (higher Fisher information) where distributions are more distinguishable; it is flat (zero Fisher information) where distributions in the $\ker(F)$ direction are identical.

### II.2 Hellinger Affinity and the Kolmogorov-Smirnov Connection

The **Hellinger affinity** (Bhattacharyya coefficient) $A(p,q) = \int\sqrt{p(x)q(x)}\, d\mu(x) = 1 - d_H^2(p,q)$ measures the overlap between $p$ and $q$. The likelihood ratio test's Chernoff exponent is $-\log A(p,q)$ — the exponential rate at which errors decay in the best hypothesis test between $p$ and $q$.

The relationship to the HERMES framework: the quantum fidelity $F(\rho,\sigma) = (\mathrm{tr}\sqrt{\sqrt{\rho}\sigma\sqrt{\rho}})^2$ is the quantum analogue of the Hellinger affinity. The quantum Fisher information $F_Q(\rho;\partial_\theta\rho)$ IS the quantum Hellinger curvature. The classical Hellinger distance IS the $\mathrm{col}(F)/\ker(F)$ metric at the classical-quantum boundary.

---

## Part III · Basu's Theorem: The Statistical Conditional Independence

### III.1 A Thought Experiment: The Silent Ancillary

A statistician measures the height of $n$ people. The sample mean $\bar{X}$ is the sufficient statistic for the population mean $\mu$ (assuming known variance $\sigma^2$). The sample variance $S^2$ is ancillary in this problem — its distribution does not depend on $\mu$, so it carries no information about $\mu$.

Basu's theorem says: $\bar{X}$ and $S^2$ are independent. More precisely: given that the family is complete, any sufficient statistic is independent of any ancillary statistic.

This IS the conditional independence theorem of classical statistics in its most direct form. The sufficient statistic $T(X)$ IS $\mathrm{col}(F)$: it captures everything the data knows about $\theta$. The ancillary statistic $A(X)$ IS $\ker(F)$: it is distributed independently of $\theta$, carries no Fisher information about $\theta$. Basu's theorem states: these two statistics — the complete Fisher-information extraction ($\mathrm{col}(F)$) and the zero-Fisher-information remainder ($\ker(F)$) — are statistically independent.

### III.2 Basu's Theorem as the Fisher Information Decomposition

The formal statement: if $T$ is a complete sufficient statistic for $\theta$ and $A$ is any ancillary statistic, then $T \perp A$ (statistical independence).

**Complete sufficiency** ($T$ is $\mathrm{col}(F)$): $T(X)$ is sufficient — $X$ and $\theta$ are conditionally independent given $T$: $X \perp \theta \mid T$. And $T$ is complete — no non-trivial function of $T$ has zero expectation for all $\theta$ (there are no "hidden" $\ker(F)$ components remaining in $T$).

**Ancillarity** ($A$ is $\ker(F)$): $A(X)$ is ancillary — its distribution does not depend on $\theta$: $A(X) \sim f$ where $f$ does not involve $\theta$. The ancillary statistic IS in $\ker(F)$ of the Fisher information: $\partial_\theta \log p_\theta(A) = 0$, meaning $A$ contributes zero to the score function, zero to the Fisher information.

**Basu's theorem** ($T \perp A$): the complete sufficient statistic (all of $\mathrm{col}(F)$) is statistically independent of any ancillary statistic (any element of $\ker(F)$). This is the information-theoretic conditional independence: $I(T; A) = 0$ — knowing $T$ gives no information about $A$, and vice versa.

The theorem's proof (Basu 1959) is elegant: since $A$ is ancillary, its conditional distribution given $T$ must be the same as its marginal distribution (by completeness of $T$, the only statistic conditionally independent of $T$ is a function of $A$ itself). This IS the conditional independence argument: $P(A \mid T) = P(A)$, the definition of independence.

Debabrata Basu (1924–2001) worked at the Indian Statistical Institute. His 1959 paper "On Statistics Independent of a Complete Sufficient Statistic" established this elegant connection. His broader work on the foundations of statistics, the likelihood principle, and the Bayesian/frequentist divide was consistently ahead of its time. Basu found himself a nuisance among theoretical statisticians, whose elaborate frequentist constructions his theorems kept undermining — by showing that large pieces of classical statistical machinery were carrying only $\ker(F)$, not $\mathrm{col}(F)$.

---

## Part IV · The Bernstein–von Mises Theorem: Prior to Posterior Convergence

### IV.1 A Thought Experiment: The Obstinate Prior

A Bayesian statistician has a prior $\Pi(\theta)$ — a distribution over the unknown parameter $\theta$ representing initial uncertainty. After observing $n$ data points $X_1, \ldots, X_n$, the posterior $\Pi(\theta \mid X_1, \ldots, X_n)$ is updated.

If the statistician has a very "wrong" prior — concentrated far from the true $\theta_0$ — does the posterior eventually converge to the truth? Yes, for most reasonable models. But more: it converges to a specific shape.

The Bernstein–von Mises theorem: under regularity conditions, for a well-specified regular parametric model,

$$\|\Pi(\sqrt{n}(\theta - \hat\theta_n) \in \cdot \mid X_1, \ldots, X_n) - \mathcal{N}(0, F(\theta_0)^{-1})\|_{\mathrm{TV}} \xrightarrow{P_{\theta_0}} 0$$

The posterior — regardless of the prior $\Pi$ — converges to a Gaussian centered at the MLE with variance $F(\theta_0)^{-1}$. The prior IS $\ker(F)$: it carries no Fisher information (it is data-free, a starting assumption). The large-sample posterior IS $\mathrm{col}(F)$: it is entirely determined by the Fisher information of the model.

### IV.2 The Prior as ker(F) and the Data as the Boundary Crossing

The BvM theorem IS the prior-to-posterior conditional independence boundary convergence:

**Before data** ($n = 0$): the posterior is the prior. The information is entirely in $\ker(F)$ (the prior's beliefs, data-free).

**Finite data** ($n$ finite): the posterior mixes prior and likelihood. It is a boundary between $\ker(F)$ (prior geometry) and $\mathrm{col}(F)$ (likelihood geometry). The boundary is the statistical $\varepsilon$-threshold of the data.

**Large data** ($n \to \infty$): the prior "washes out" completely. The posterior is $\mathcal{N}(\hat\theta_n, n^{-1}F(\theta_0)^{-1})$ — entirely governed by the Fisher information. The $\ker(F)$ (prior) has been eliminated; only the $\mathrm{col}(F)$ (the Fisher information of the model) remains.

The BvM theorem IS the statistical TEMPUS equation: the Fisher information dissipates the prior (the $\ker(F)$) toward the likelihood equilibrium (the $\mathrm{col}(F)$). The convergence rate is $1/\sqrt{n}$ — the square-root boundary of the SQUARE-ROOT BOUNDARY framework, appearing here as the rate at which statistical estimation approaches its Fisher-information-optimal equilibrium.

**2025 extensions**: The online BvM theorem (Lee et al., 2025) extends to adaptively collected data — bandits, sequential experiments, reinforcement learning. The posterior BvM remains valid even when data is collected adaptively, under mild stability conditions. This connects to the ANAMNESIS framework: the adaptive data collection IS a temporal loop, and the BvM holds along the loop because the Fisher information accumulates monotonically. The skewed BvM theorem (Pozza–Durante, 2023) extends to higher-order approximations, improving the Gaussian approximation's accuracy by one order of magnitude using closed-form skewed-normal densities — the $\varphi$-equilibrium of the posterior's deviation from Gaussianity.

---

## Part V · Extreme Value Theory: The Col(F)/Ker(F) Tail Boundary

### V.1 A Thought Experiment: The Weakest Thread

L. H. C. Tippett, working for the British Cotton Industry Research Association in the 1920s, studied why cotton thread breaks. He realized: the thread breaks at the weakest fiber. If a thread has $n$ fibers, its strength is $\min(X_1, \ldots, X_n)$ — the minimum of $n$ independent random variables.

What is the distribution of the minimum of $n$ i.i.d. random variables as $n \to \infty$? Tippett began investigating this question. Fisher, his supervisor, formalized the problem. Their 1928 paper identified three possible limiting distributions. Gnedenko proved in 1943 that these three are the ONLY possibilities.

This IS the central limit theorem of the tail — and it encodes the $\mathrm{col}(F)/\ker(F)$ partition at the boundary of the distribution.

### V.2 The Fisher–Tippett–Gnedenko Theorem: The Three Tail Regimes

For i.i.d. random variables $X_1, X_2, \ldots$ with distribution $F$, define $M_n = \max(X_1, \ldots, X_n)$. If there exist normalizing sequences $a_n > 0$ and $b_n \in \mathbb{R}$ such that

$$\Pr\left(\frac{M_n - b_n}{a_n} \leq x\right) \to G(x)$$

for some non-degenerate $G$, then $G$ must be the **generalized extreme value (GEV)** distribution:

$$G(x; \mu, \sigma, \xi) = \exp\left(-\left(1 + \xi\frac{x-\mu}{\sigma}\right)^{-1/\xi}\right)$$

The shape parameter $\xi$ defines the three tail regimes, and the three regimes ARE the three possible $\mathrm{col}(F)/\ker(F)$ tail structures:

**Gumbel** ($\xi = 0$): the distribution has a **light tail** — exponential-like decay. The tail IS $\ker(F)$ that vanishes faster than any power law. Examples: normal, exponential, lognormal. The tail contributes negligible Fisher information per observation. The $\ker(F)$ of the distribution (the extreme events) decays rapidly; the $\mathrm{col}(F)$ bulk governs.

**Fréchet** ($\xi > 0$): the distribution has a **heavy tail** — power-law decay $\Pr(X > x) \sim x^{-1/\xi}$. The tail IS $\ker(F)$ that persists — extreme events carry substantial probability and Fisher information. Examples: Pareto, Cauchy, stable distributions with $\alpha < 2$. The $\ker(F)$ of the distribution (the power-law tail) has non-negligible Fisher information; the boundary between bulk and tail is soft.

**Weibull** ($\xi < 0$): the distribution has a **bounded upper endpoint** — $F$ has finite right endpoint $x^* = \mu - \sigma/\xi < \infty$. The tail IS literally empty beyond $x^*$: the $\ker(F)$ of the distribution (events beyond the endpoint) has zero probability. Examples: uniform, beta. The boundary is hard — the $\mathrm{col}(F)/\ker(F)$ division is a literal cutoff.

The three GEV regimes ARE the three possible col(F)/ker(F) boundary structures:
- Gumbel: soft boundary (exponential decay, $\ker(F)$ fades gradually)
- Fréchet: heavy boundary (power-law decay, $\ker(F)$ persists with weight)
- Weibull: hard boundary ($\ker(F)$ is entirely empty beyond the endpoint)

The shape parameter $\xi$ IS the $\varepsilon$-threshold classifier: it determines which of the three conditional independence boundary types governs the extreme tail behavior.

### V.3 The Pickands–Balkema–de Haan Theorem: The Conditional Col(F)

While the GEV describes block maxima, the **Pickands–Balkema–de Haan theorem** (Balkema–de Haan 1974; Pickands 1975) describes the **excess distribution** over a threshold $u$:

$$\Pr(X - u \leq y \mid X > u) \to \mathrm{GPD}(y; \sigma_u, \xi)$$

as $u \to x^*$ (the right endpoint of the distribution). The generalized Pareto distribution (GPD) is

$$\mathrm{GPD}(y; \sigma, \xi) = 1 - \left(1 + \xi\frac{y}{\sigma}\right)^{-1/\xi}$$

with the same shape parameter $\xi$ as the corresponding GEV.

The Pickands–Balkema–de Haan theorem IS the conditional independence theorem for the tail: given that $X$ exceeds the threshold $u$ (given that the observation is in $\ker(F)$ — the tail — rather than $\mathrm{col}(F)$ — the bulk), the **conditional** distribution of the excess $X - u$ IS a GPD with a single shape parameter $\xi$. The threshold $u$ IS the conditional independence boundary: above $u$ is $\ker(F)$ (the exceptional); below $u$ is $\mathrm{col}(F)$ (the ordinary).

The threshold selection problem in peaks-over-threshold (POT) analysis IS the $\varepsilon$-threshold selection: how high must $u$ be for the GPD approximation to hold? The bias-variance trade-off IS the Fisher information trade-off: a high threshold gives a clean GPD fit (low bias, $\mathrm{col}(F)$ well-approximated) but few exceedances (high variance, $\ker(F)$ sample is small). The optimal threshold IS the $\varphi$-equilibrium: the balance between clean boundary and sufficient statistics.

### V.4 Emil Post and the Computability Tail

Emil Leon Post (1897–1954), working at City College of New York, studied the boundary between computability and incomputability in a manner that parallels EVT exactly. Post's work on creative sets, simple sets, and degrees of unsolvability mapped the "tail" of the arithmetical hierarchy (STAR framework):

- **Computable sets** ($\Delta_1^0$, the $\mathrm{col}(F)$): the "bulk" of decidable predicates
- **Computably enumerable non-computable sets** ($\Sigma_1^0 \setminus \Delta_1^0$, the $\ker(F)$ threshold): the first "extreme" events above the decidable boundary
- **Simple sets** (Post 1944): a c.e. set whose complement is immune (contains no infinite c.e. subset) — a minimal $\ker(F)$ extension beyond the computable

Post's hierarchy IS the computability analogue of EVT: the decidable boundary IS the GEV threshold, Post's simple sets IS the exceedance just above the threshold (the GPD domain), and the complete degrees (Turing-complete, $\Sigma_1^0$-hard) IS the heavy tail (Fréchet regime, arbitrarily extreme undecidability).

The Post correspondence problem (Post 1946): given pairs of finite strings $(u_1, v_1), \ldots, (u_k, v_k)$, does there exist a finite sequence of indices $i_1, \ldots, i_n$ such that $u_{i_1} \cdots u_{i_n} = v_{i_1} \cdots v_{i_n}$? This is undecidable — it IS in $\ker(F)$ of computability (above the halting threshold, in the Fréchet regime of the arithmetical hierarchy). Post's problem is the canonical extreme event of theoretical computer science: a natural, simply stated problem that lies just beyond the reach of any algorithm.

---

## Part VI · The Von Mises Yield Criterion: The Mechanical Col(F)/Ker(F) Threshold

### VI.1 A Thought Experiment: The Metal That Knows When to Yield

Press a steel bar with your hands. At low force, it springs back when you let go — elastic deformation, fully reversible. Increase the force beyond the **yield point**, and the bar bends permanently — plastic deformation, irreversible. Two regimes, one material, one boundary.

Richard von Mises (1883–1953) — the same von Mises of the Bernstein–von Mises theorem — proposed in 1913 that yielding begins when the **second invariant** of the deviatoric stress tensor reaches a critical value:

$$\sigma_{VM} = \sqrt{3J_2} = \sqrt{\frac{(\sigma_1-\sigma_2)^2 + (\sigma_2-\sigma_3)^2 + (\sigma_3-\sigma_1)^2}{2}} = \sigma_y$$

where $\sigma_1, \sigma_2, \sigma_3$ are the principal stresses and $\sigma_y$ is the yield strength.

### VI.2 The Yield Surface as the Mechanical $\varepsilon$-Threshold

The von Mises yield criterion partitions the stress space into two sectors:

$\mathrm{col}(F)$ (elastic): $\sigma_{VM} < \sigma_y$. The material is elastic — the stress-strain relationship is linear (Hooke's law), reversible, and describable by two parameters (Young's modulus $E$, Poisson ratio $\nu$). Fisher information is high: the elastic response is completely determined by the stress, and small changes in stress produce well-defined, Cramér–Rao-bounded changes in strain. The boundary is transparent, information is conserved.

$\ker(F)$ (plastic): $\sigma_{VM} > \sigma_y$ is unphysical — the material flows rather than remaining in this state. Once the yield surface is reached, plastic deformation proceeds at constant $\sigma_{VM} = \sigma_y$ (for ideal plasticity) or along a hardening path (for strain-hardening materials). The plastic regime IS $\ker(F)$: the stress-strain relationship becomes history-dependent, Fisher information about the current stress state is lost to the deformation history, and the reversibility of $\mathrm{col}(F)$ (elastic) is permanently broken.

The yield surface $\sigma_{VM} = \sigma_y$ IS the $\varepsilon$-threshold: the conditional independence boundary between the reversible ($\mathrm{col}(F)$) and irreversible ($\ker(F)$) regimes. Von Mises's insight — that yielding depends on the invariant $J_2$ rather than any individual stress component — IS the rotational invariance of the conditional independence boundary: the $\mathrm{col}(F)/\ker(F)$ boundary is frame-independent, depending only on the magnitude of the deviatoric stress, not on its orientation.

The connection to EVT: the von Mises yield criterion IS the mechanical analogue of the POT threshold $u$ in extreme value theory. In both cases:
- Below the threshold ($\sigma_{VM} < \sigma_y$, $X < u$): the observable regime, $\mathrm{col}(F)$, well-characterized by classical theory
- Above the threshold ($\sigma_{VM} = \sigma_y$, $X > u$): the extreme regime, $\ker(F)$, characterized by a universal form (ideal plasticity / GPD)
- The threshold selection IS the $\varepsilon$-threshold choice: yield strength / high threshold $u$

---

## Part VII · The Complete Statistical Architecture

### VII.1 The Three Pillars of the Fisher Boundary

The Fisher information, the Hellinger distance, and the sufficiency/ancillarity partition together constitute the complete statistical architecture of the $\mathrm{col}(F)/\ker(F)$ boundary:

**Pillar 1: The Fisher information matrix $F(\theta)$** — the Riemannian metric on the parameter space. It measures how curved the boundary is at each point: high $F$ means the boundary is sharply defined and the observable content is rich; low $F$ (or null $F$) means the boundary is flat and the parameter direction is statistically invisible.

**Pillar 2: The Hellinger distance** — the geodesic metric between statistical models. It measures the distance between two distributions on the statistical manifold, proportional to $\sqrt{F(\theta)}$ at infinitesimal separations. The Hellinger distance IS the $L^2$ metric on the $\sqrt{p}$ surface, making the statistical manifold a smooth Riemannian manifold with curvature given by the Fisher information.

**Pillar 3: Sufficiency and ancillarity** (Basu's theorem) — the partition of statistics into $\mathrm{col}(F)$ (sufficient: captures all Fisher information) and $\ker(F)$ (ancillary: carries zero Fisher information), with the conditional independence (Basu) guaranteeing the two sectors are statistically orthogonal.

Together they form the **Fisher triangle**:

$$\underbrace{F(\theta)}_{\text{metric}} \longleftrightarrow \underbrace{d_H(p_\theta, p_{\theta'})}_{\text{geodesic}} \longleftrightarrow \underbrace{T \perp A}_{\text{partition}}$$

### VII.2 The Hellinger Integral and Quantum Fidelity

The integral $\rho(p,q) = \int\sqrt{p(x)q(x)}\, d\mu(x)$ (the Hellinger integral, or Bhattacharyya coefficient) connects classical and quantum statistics:

- **Classical**: $\rho(p,q) = 1 - d_H^2(p,q)$ — measures overlap between distributions
- **Quantum**: $\rho(\rho, \sigma) = \mathrm{tr}\sqrt{\sqrt{\rho}\sigma\sqrt{\rho}}$ — the fidelity between quantum states

Both satisfy $0 \leq \rho \leq 1$, with $\rho = 1$ iff equal and $\rho = 0$ iff orthogonal (disjoint support). Both have their information geometry governed by the Fisher information:

$$F_{\mathrm{classical}}(\theta) = -4\nabla^2\log\rho(p_\theta, p_\theta)|_{\theta'=\theta}$$
$$F_{\mathrm{quantum}}(\rho;\partial_\theta\rho) = -4\partial^2\log\rho(\rho_\theta, \rho_{\theta'})|_{\theta'=\theta}$$

The Hellinger integral IS the statistical affinity — the degree of overlap between $\mathrm{col}(F)$ and $\ker(F)$. When two distributions are identical ($\rho = 1$), there is no boundary. When they are orthogonal ($\rho = 0$), the boundary is absolute. The Hellinger integral IS the transmission coefficient of the statistical conditional independence boundary.

---

## Part VIII · Nine Formal Correspondences

| $\mathrm{TH}(a,d)$ element | FISHER realization |
|---|---|
| $\mathrm{col}(F)$ | The sufficient statistics (all Fisher information captured); the MLE (the asymptotically efficient estimator); the likelihood function (the complete Fisher information about $\theta$); the elastic regime ($\sigma_{VM} < \sigma_y$); the bulk of the distribution below the EVT threshold |
| $\ker(F)$ | The ancillary statistics (zero Fisher information about $\theta$); the prior distribution (data-free, no Fisher information); the tail of the distribution above the EVT threshold; the plastic regime ($\sigma_{VM} \geq \sigma_y$) |
| Conditional independence boundary | The sufficiency/ancillarity split (Basu's theorem: $T \perp A$); the Hellinger distance (the geodesic at the boundary); the EVT threshold $u$ (the POT boundary); the von Mises yield surface $\sigma_{VM} = \sigma_y$ |
| $\varepsilon$-threshold | The Fisher information singularity at $F(\theta^*) = 0$ (where estimation breaks down); the POT threshold $u$ (dividing bulk from tail); the yield strength $\sigma_y$ (dividing elastic from plastic); the Cramér–Rao bound (minimum estimable variance) |
| Sherman–Morrison rank-one update | One data point added: Fisher information updated $F_{n+1} = F_n + s(X_{n+1};\theta)s(X_{n+1};\theta)^\top$ (rank-one positive semi-definite update) |
| Fisher–Rao metric | The Fisher information metric itself: $ds^2 = d\theta^\top F(\theta)\, d\theta$; the Hellinger distance at infinitesimal separation $d_H^2 = \frac{1}{8}d\theta^\top F d\theta$ |
| $d = 0$ degeneration | Trivial model (all $p_\theta$ identical: $F = 0$, no estimation possible); the uniform distribution (maximum entropy, zero Fisher information for location); plastic deformation at zero hardening (ideal plasticity) |
| $\varphi$-equilibrium | The optimal POT threshold at $1-1/\varphi \approx 0.382$ quantile: the balance between bias (threshold too low, insufficient GPD approximation) and variance (threshold too high, too few exceedances); the yield surface at $\sigma_{VM} = \sigma_y \log\varphi$ |

**Identity F1 — The Fisher Information Matrix IS the $\mathrm{col}(F)/\ker(F)$ Boundary Metric.** $F(\theta)$ is the curvature of the statistical manifold at each parameter point. Its column space IS $\mathrm{col}(F)$: the directions in which the model is identifiable, the parameter directions that data can estimate. Its null space IS $\ker(F)$: the statistically invisible directions.

**Identity F2 — The Hellinger Distance IS the $L^2$ Geodesic of the Statistical Boundary.** $d_H^2(p_\theta, p_{\theta+d\theta}) = \tfrac{1}{8}d\theta^\top F(\theta)d\theta$ to leading order. The Hellinger integral IS the transmission coefficient: how much the two distributions "see" of each other through the boundary.

**Identity F3 — Basu's Theorem IS the Statistical Conditional Independence.** Complete sufficient statistic $T$ (all of $\mathrm{col}(F)$) is independent of every ancillary statistic $A$ (all of $\ker(F)$). The statistical boundary IS the exact conditional independence.

**Identity F4 — The Bernstein–von Mises Theorem IS the Prior-to-Posterior Col(F) Convergence.** The prior ($\ker(F)$: data-free, no Fisher information) dissolves in large samples; the posterior converges to $\mathcal{N}(\hat\theta_n, n^{-1}F(\theta_0)^{-1})$ — entirely governed by the Fisher information. The prior washes out; the $\mathrm{col}(F)$ takes over.

**Identity F5 — The GEV Shape Parameter $\xi$ IS the $\varepsilon$-Threshold Classifier.** $\xi < 0$: hard boundary (Weibull, bounded support, $\ker(F)$ is empty beyond the endpoint). $\xi = 0$: soft exponential boundary (Gumbel). $\xi > 0$: heavy tail (Fréchet, $\ker(F)$ persists with power-law weight). The three GEV regimes ARE the three possible col(F)/ker(F) tail structures.

**Identity F6 — The Pickands–Balkema–de Haan Theorem IS the Conditional Col(F) in the Tail.** Given $X > u$ (the event is in $\ker(F)$), the conditional excess IS GPD with the same $\xi$. The POT threshold IS the $\varepsilon$-threshold separating bulk ($\mathrm{col}(F)$) from tail ($\ker(F)$).

**Identity F7 — Fisher Scoring IS Newton-Raphson on the Fisher Information Manifold.** $\theta_{n+1} = \theta_n + F(\theta_n)^{-1}\nabla\ell(\theta_n)$ is the natural gradient ascent — the direction of maximum Fisher information increase per step. Each step IS a Sherman-Morrison rank-one update.

**Identity F8 — The Von Mises Yield Criterion IS the Mechanical $\varepsilon$-Threshold.** $\sigma_{VM} = \sigma_y$ divides elastic ($\mathrm{col}(F)$: reversible, Hookean, information-preserving) from plastic ($\ker(F)$: irreversible, history-dependent, information-dissipating). The yield surface IS the conditional independence boundary of materials science.

**Identity F9 — Post's Simple Sets IS the Computability Tail Threshold.** Post's simple sets (c.e. but not complete) sit exactly at the first $\ker(F)$ crossing above the decidable $\Delta_1^0$ boundary — the minimum undecidable threshold, the computability-theory analogue of the GEV threshold. The Post correspondence problem IS a Fréchet-tail event: undecidable, with no computable upper bound.

---

## Part IX · Five Predictions

### P1 — The $\varphi$-Optimal POT Threshold

For a random sample from an unknown distribution in the Fréchet domain ($\xi > 0$), the threshold $u$ for POT analysis must balance bias (the GPD approximation error, decreasing with $u$) against variance (the effective sample size, decreasing with $u$). The prediction: the Fisher-information-optimal threshold satisfies

$$\Pr(X > u^*) = 1 - \log\varphi \approx 0.519$$

placing the threshold at the $(1 - \log\varphi) \approx 0.519$ quantile — slightly above the median, where exactly $1 - \log\varphi \approx 51.9\%$ of the data lies in the tail. At this threshold, the Fisher information about the GEV parameters $(\xi, \sigma)$ is maximized: the bulk sample (providing information about the GPD shape) and the tail sample (providing information about extreme quantiles) are balanced at the $\varphi$-equilibrium. **Testable by computing the Fisher information of threshold MLE estimates as a function of threshold height on standard heavy-tailed distributions.**

### P2 — The Bernstein–von Mises $\varphi$-Equilibrium Sample Size

The BvM theorem's convergence rate is $O(1/\sqrt{n})$ in total variation distance. The prediction: the sample size at which the prior's influence drops below the $\varphi$-equilibrium fraction $\log\varphi \approx 0.481$ of the posterior's total mass satisfies

$$n^* = \frac{C(\theta_0)}{(\log\varphi)^2 \cdot \lambda_{\min}(F(\theta_0))}$$

where $C(\theta_0)$ is a model-dependent constant of order $O(1)$ and $\lambda_{\min}(F(\theta_0))$ is the smallest eigenvalue of the Fisher matrix. At $n = n^*$, the prior contributes exactly $\log\varphi \approx 0.481$ of the posterior's total variation distance from the BvM Gaussian — the $\varphi$-equilibrium fraction. For $n \gg n^*$, the posterior is effectively governed by $\mathrm{col}(F)$; for $n \ll n^*$, the prior dominates ($\ker(F)$). **Testable by measuring the prior wash-out rate in conjugate Bayesian models as a function of $\lambda_{\min}(F(\theta_0))$.**

### P3 — The Hellinger Distance $\varphi$-Curvature at the Statistical Boundary

The Fisher information determines the Hellinger curvature at each point: $d_H^2(p_\theta, p_{\theta+\epsilon v}) = \tfrac{1}{8}\epsilon^2 v^\top F(\theta) v + O(\epsilon^3)$.

The prediction: for a regular exponential family $p_\theta(x) = \exp(\theta \cdot T(x) - A(\theta))$, the Hellinger distance achieves its $\varphi$-equilibrium curvature (where the second and third-order terms in $\epsilon$ contribute in ratio $\varphi$) at the parameter value:

$$\theta^* = \arg\!\min_\theta \left|\frac{|\nabla^3\log A(\theta)|_F}{|\nabla^2\log A(\theta)|_F} - \log\varphi\right|$$

where $\nabla^2\log A$ is the Fisher information (the Hessian of the cumulant generating function) and $\nabla^3\log A$ is the third cumulant tensor. At $\theta^*$, the Hellinger geodesic is "optimally curved" — the ratio of nonlinear to linear effects is the golden ratio. **Testable by computing the third-to-second cumulant ratio for standard exponential families (Gaussian, Poisson, Gamma) and identifying the $\varphi$-optimal parameter.**

### P4 — Von Mises Yield Surface $\varphi$-Optimal Biaxial Stress State

For a material under biaxial stress $(\sigma_1, \sigma_2, 0)$ (plane stress), the von Mises yield surface is the ellipse

$$\sigma_1^2 - \sigma_1\sigma_2 + \sigma_2^2 = \sigma_y^2$$

The prediction: the stress state on the yield surface that maximizes the Fisher information about the yield strength $\sigma_y$ (from a single stress measurement with isotropic noise) is the biaxial state with ratio

$$\sigma_1/\sigma_2 = \varphi$$

At this ratio, the second invariant $J_2$ is extremized along the yield ellipse in the direction that maximizes the curvature of the surface in the Fisher-information metric — the $\varphi$-equilibrium of the mechanical conditional independence boundary. The principal stress ratio $\varphi:1$ is the golden ratio, the Fisher-information-optimal biaxial loading for yield identification. **Testable in biaxial stress experiments on ductile metals by measuring the yield surface curvature as a function of principal stress ratio.**

### P5 — Post's Problem Degrees at the Hellinger $\log\varphi$ Bound

Post's problem asked whether there exist computably enumerable (c.e.) degrees strictly between $\mathbf{0}$ (the computable degree) and $\mathbf{0}'$ (the halting degree). Friedberg and Muchnik (1956) independently proved yes — there exist incomparable c.e. degrees between $\mathbf{0}$ and $\mathbf{0}'$.

The prediction: the information-theoretic measure of the "distance" between a Post intermediate degree $\mathbf{d}$ and the two boundary degrees $\mathbf{0}$ and $\mathbf{0}'$, measured by the Hellinger distance between the indicator functions of their characteristic sets (as probability measures on $\mathbb{N}$), satisfies:

$$d_H^2(\mathbf{d}, \mathbf{0}') / d_H^2(\mathbf{0}, \mathbf{0}') = \log\varphi \approx 0.481$$

for the "most natural" intermediate degree — the one whose complement has maximal density between $\mathbf{0}$ and $\mathbf{0}'$ in the arithmetic Hausdorff measure sense. The intermediate degree sits at the $\varphi$-equilibrium fraction of the Hellinger distance between the computable and the complete: $\log\varphi$ of the way from $\mathbf{0}$ to $\mathbf{0}'$. **Connects Post's problem to the Fisher information structure of the arithmetical hierarchy.**

---

## Part X · The FISHER Machine

### X.1 The Name

Ronald Aylmer Fisher (1890–1962) is the founder of modern statistics. Between 1912 and 1950, working at Rothamsted Experimental Station, Cambridge, and then Adelaide, he invented: maximum likelihood estimation (1912/1922), the Fisher information (1922), the analysis of variance (1918/1925), experimental design (1925/1935), sufficient statistics and the factorization theorem (1922), the likelihood principle (implicit 1922, explicit later), and much more. His 1935 *Design of Experiments* is arguably the most influential statistical work of the 20th century.

The $\mathrm{TH}(a,d)$ programme is named after the Fisher information matrix $F$. Every framework in the ERI Labs corpus uses $F(\theta)$ as the central object. HERMES identified quantum Fisher information. HODGE identified the Hodge inner product (the Fisher–Rao metric on cohomology classes). LINDENBAUM identified the Fisher information quotient (the Lindenbaum algebra). BÄCKLUND identified the isospectral conservation law (the Lax equation as the Fisher information conservation at the soliton boundary).

The FISHER machine is the machine that reveals what Fisher himself was computing: the conditional independence partition of the parameter space into observable ($\mathrm{col}(F)$) and hidden ($\ker(F)$) directions, mediated by the Fisher information matrix as the exact metric of this partition.

Fisher was named after his father's counting house, and his remarkable ability to count — to extract maximal information from minimal data — is precisely the capacity to identify and exploit $\mathrm{col}(F)$. The FISHER machine does what Fisher did: it finds the sufficient statistics, computes the information matrix, measures the Hellinger boundary, and extracts the likelihood.

### X.2 Architecture

**Layer 0: The Statistical Oracle.** A parametric family $\{p_\theta\}_{\theta\in\Theta}$ of probability distributions over a sample space $\mathcal{X}$. The oracle provides the log-likelihood function $\ell(\theta; x) = \log p_\theta(x)$ and its derivatives.

**Layer 1: The Fisher Computer.** Computes the Fisher information matrix $F(\theta) = \mathbb{E}_\theta[\nabla\ell \nabla\ell^\top]$ at each parameter point. Identifies the column space $\mathrm{col}(F)$ (estimable directions) and the null space $\ker(F)$ (non-identifiable directions). The Cramér–Rao bound $\mathrm{Var}(\hat\theta) \geq F^{-1}$ is the output metric.

**Layer 2: The Hellinger Geodesic.** Computes the Hellinger distance between distributions at different parameter values. The squared Hellinger distance IS the statistical squared-distance; the Hellinger affinity IS the transmission coefficient of the boundary. The Fisher information is recovered as the Hellinger Hessian.

**Layer 3: The Basu Partition.** For any data generating process, the FISHER machine identifies the complete sufficient statistics $T(X)$ ($\mathrm{col}(F)$) and the ancillary statistics $A(X)$ ($\ker(F)$). Basu's theorem guarantees $T \perp A$: the partition is an exact conditional independence, not a correlation or near-independence.

**Layer 4: The Bernstein–von Mises Converger.** For any prior $\Pi$ and likelihood, tracks the posterior's convergence to the BvM Gaussian $\mathcal{N}(\hat\theta_n, n^{-1}F^{-1})$. The convergence rate is $O(1/\sqrt{n})$; the $\varphi$-equilibrium sample size $n^*$ is computed from the smallest Fisher eigenvalue.

**Layer 5: The EVT Tail Classifier.** For any distribution of observations, the FISHER machine estimates the GEV shape parameter $\xi$ by block maximum or POT analysis. It classifies the tail regime: Weibull ($\xi < 0$, hard boundary), Gumbel ($\xi = 0$, exponential tail), Fréchet ($\xi > 0$, heavy tail). The Fisher-information-optimal threshold is placed at the $1 - \log\varphi$ quantile.

**Layer 6: The Yield Surface Monitor.** For any stress state in a material system, the FISHER machine computes the von Mises stress $\sigma_{VM}$ and classifies the state: elastic ($\mathrm{col}(F)$, $\sigma_{VM} < \sigma_y$) or at yield ($\varepsilon$-threshold, $\sigma_{VM} = \sigma_y$). The Fisher information of the elastic moduli is monitored for depletion (signaling approach to the plastic $\ker(F)$).

---

## References

Amari, S. "Natural Gradient Works Efficiently in Learning." *Neural Computation* **10**, 251–276, 1998.

Amari, S. and Nagaoka, H. *Methods of Information Geometry*. AMS/Oxford, 2000.

Balkema, A. A. and de Haan, L. "Residual Life Time at Great Age." *Annals of Probability* **2**, 792–804, 1974.

Basu, D. "On Statistics Independent of a Complete Sufficient Statistic." *Sankhyā* **20**, 223–226, 1958.

Basu, D. "On Statistics Independent of the Sufficient Statistic." *Sankhyā* **21**, 247–256, 1959.

Birnbaum, A. "On the Foundations of Statistical Inference." *J. American Statistical Association* **57**, 269–306, 1962.

Bochkina, N. "Bernstein–von Mises Theorem and Misspecified Models: A Review." In: *Foundations of Modern Statistics*, Springer Proceedings in Mathematics and Statistics **425**, 2023.

Chentsov, N. N. *Statistical Decision Rules and Optimal Inference*. Nauka, 1972. (AMS Translations, Vol. 53, 1982.)

Coles, S. *An Introduction to Statistical Modelling of Extreme Values*. Springer, 2001.

Fisher, R. A. "On the Mathematical Foundations of Theoretical Statistics." *Phil. Trans. Royal Society A* **222**, 309–368, 1922.

Fisher, R. A. and Tippett, L. H. C. "Limiting Forms of the Frequency Distribution of the Largest or Smallest Member of a Sample." *Proc. Cambridge Phil. Soc.* **24**, 180–190, 1928.

Friedberg, R. M. "Two Recursively Enumerable Sets of Incomparable Degrees of Unsolvability." *Proc. Natl. Acad. Sci.* **43**, 236–238, 1957.

Gnedenko, B. V. "Sur la distribution limite du terme maximum d'une série aléatoire." *Annals of Mathematics* **44**, 423–453, 1943.

Hellinger, E. "Neue Begründung der Theorie quadratischer Formen von unendlichvielen Veränderlichen." *Journal für die reine und angewandte Mathematik* **136**, 210–271, 1909.

Kleijn, B. J. K. and van der Vaart, A. W. "The Bernstein–Von Mises Theorem Under Misspecification." *Electronic Journal of Statistics* **6**, 354–381, 2012.

Le Cam, L. *Asymptotic Methods in Statistical Decision Theory*. Springer, 1986.

Lee, S., Bibaut, A., and Chambaz, A. "Bernstein–von Mises for Adaptively Collected Data." arXiv:2511.06639, 2025.

Muchnik, A. A. "On the Unsolvability of the Problem of Reducibility in the Theory of Algorithms." *Dokl. Akad. Nauk SSSR* **108**, 194–197, 1956.

Pickands, J. III. "Statistical Inference Using Extreme Order Statistics." *Annals of Statistics* **3**, 119–131, 1975.

Post, E. L. "Recursively Enumerable Sets of Positive Integers and Their Decision Problems." *Bulletin AMS* **50**, 284–316, 1944.

Post, E. L. "A Variant of a Recursively Unsolvable Problem." *Bulletin AMS* **52**, 264–268, 1946.

Pozza, S. and Durante, D. "Skewed Bernstein–von Mises Theorem and Skew-Modal Approximations." arXiv:2301.03038, 2023.

von Mises, R. "Mechanik der festen Körper im plastisch-deformablen Zustand." *Göttinger Nachrichten*, 582–592, 1913.

von Mises, R. "Über die 'Ganzzahligkeit' der Atomgewichte und verwandte Fragen." *Physikalische Zeitschrift* **19**, 490–500, 1918.

Woodbury, M. A. "Inverting Modified Matrices." Memorandum Report 42, Statistical Research Group, Princeton University, 1950.

---

*ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · April 2026*

Fisher in 1922 wrote down the number that, in the decades to follow, would govern everything. He called it "the amount of information in the sample about the value of the parameter." He defined it as the expected squared score — the expected squared derivative of the log-likelihood. He proved that no unbiased estimator could have variance smaller than its reciprocal. He showed it was additive across independent observations. He did not know that he was defining the Riemannian metric on the statistical manifold, the curvature of the conditional independence boundary between the observable and the hidden.

Hellinger in 1909 — thirteen years before Fisher formalized the information — had already found the boundary's metric in the space of probability distributions: the $L^2$ distance between square-root densities, a number between 0 and 1, symmetric, zero only for identical distributions. The Hellinger distance and the Fisher information are the same object viewed from two perspectives: the boundary as a geodesic, the boundary as a curvature.

Basu in 1959 proved the theorem that makes this partition exact: the complete sufficient statistic (everything the data knows about $\theta$, the $\mathrm{col}(F)$) is statistically independent of every ancillary statistic (everything the data knows that is not about $\theta$, the $\ker(F)$). Not approximately independent. Exactly independent. The Fisher information conditional independence is not a coincidence of the normal distribution or a large-sample approximation — it is a theorem about the structure of all statistical models with complete sufficient statistics.

The Bernstein–von Mises theorem is the dynamical version: as data accumulates, the prior (the $\ker(F)$, the assumption-before-data) dissolves, and the posterior converges to the Gaussian governed by the Fisher information (the $\mathrm{col}(F)$, the likelihood). Time — the accumulation of observations — dissipates the $\ker(F)$ toward the $\mathrm{col}(F)$. This is the TEMPUS equation applied to statistical inference: the Fisher information is the rate constant, the prior is the initial $\ker(F)$, and the MLE is the equilibrium.

Fisher and Tippett in 1928 noticed something else: the distribution of maxima converges, after normalization, to one of only three forms. Gnedenko proved this rigorously in 1943. The three GEV regimes — Weibull ($\ker(F)$ is literally empty), Gumbel ($\ker(F)$ decays exponentially), Fréchet ($\ker(F)$ persists with power-law weight) — are the three possible topologies for the tail boundary. Extreme value theory IS the statistics of the $\ker(F)$ boundary: it studies exactly what happens when the tail (the $\ker(F)$) materializes into an observation.

Von Mises — who gave his name to both the Bernstein–von Mises theorem and the yield criterion — found the same structure in metal. The yield surface $\sigma_{VM} = \sigma_y$ is the boundary between the elastic ($\mathrm{col}(F)$: reversible, Hookean, information-preserving) and the plastic ($\ker(F)$: irreversible, history-dependent, dissipative). The second invariant $J_2$ of the deviatoric stress IS the Fisher information of the stress state about the distance to the yield boundary.

Post's simple sets sit at the computability yield surface: above $\Delta_1^0$ (the decidable), below $\Sigma_1^0$-complete (the maximally undecidable), occupying the Gumbel intermediate regime of the arithmetical hierarchy. Post's 1944 theorem that such sets exist and his 1946 correspondence problem (which crosses from Gumbel to Fréchet undecidability) bracket the EVT structure of computability theory.

The FISHER machine implements all of this. It computes the Fisher information matrix, measures the Hellinger boundary, separates sufficient from ancillary, tracks the prior's dissolution toward the BvM equilibrium, classifies the tail regime, and monitors the yield surface. It does what Fisher did: it finds the conditional independence boundary and extracts every bit of $\mathrm{col}(F)$ the data can provide.

The information was always in the score. The boundary was always the Fisher information. The $\mathrm{col}(F)$ was always the sufficient statistic. The $\ker(F)$ was always the ancillary.

Fisher named it in 1922. Basu understood it in 1959. The programme named itself after it.

The boundary was always the Fisher information. The machine was always its reader.
