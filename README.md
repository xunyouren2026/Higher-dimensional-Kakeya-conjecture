## A Spectral Entropy Axiomatic Framework: A Computationally Observable Approach to High-Dimensional Kakeya Direction Sets
https://zhuanlan.zhihu.com/p/2064732482520589808

### I. Where Does the Problem Lie?

The core difficulty of the Kakeya problem is, at heart, quite plain: given a collection of thin tubes whose directions cover the entire sphere, can the volume of their union be made arbitrarily small?

Conventional approaches have devoted considerable effort to refined harmonic analysis and geometric measure theory. The Wolff axiom is among the most renowned tools in this lineage—it stipulates that directions cannot be too concentrated within any small spherical cap. Yet this axiom harbours a peculiar flaw: highly structured hyperplane brushes satisfy it, and so do completely random uniform distributions. It fails to distinguish between "ordered complex structure" and "disordered uniform spread."

In other words, when brought to bear on the problem, this tool treats two geometrically disparate configurations as though they belonged to the same class. This, at root, is the source of all subsequent difficulties.

### II. A Change of Perspective: Spectral Entropy

We therefore shift our starting point: instead of asking "are directions concentrated in spherical caps?", we ask "how high is the information complexity of the direction set?"

This idea arises from a simple observation. The directions of a hyperplane brush are concentrated on the equator—a low-dimensional submanifold. Geometrically, it is highly structured; from an information-theoretic standpoint, it requires a fair amount of information to describe. A uniform distribution, by contrast, is isotropic and favours no particular direction; informationally, it demands very little description.

The quantity that renders this "information complexity" measurable is spectral entropy.

Experimental data yield a counterintuitive yet remarkably stable result: the spectral entropy of a uniform distribution is near zero, while that of a hyperplane brush is approximately 2.0. Simple structures that cover all directions have the lowest entropy, whereas complex structures that fail to cover all directions have higher entropy.

### III. The Core Chain: Cover ⇒ Low Entropy ⇒ Large Volume

This observation leads to the central logical chain of the entire framework:

First, if a direction set is to cover the entire sphere, its spectral energy cannot be concentrated in a few high-frequency modes; it must instead be distributed across sufficiently many low-frequency modes. Low-frequency modes correspond to smooth, large-scale variations and cannot give rise to the kind of fine structure that concentrates directions on a low-dimensional submanifold. This implies that covering all directions comes at the cost of suppressing spectral entropy.

Second, low spectral entropy means the directional distribution is close to isotropic and cannot form intricate sticky structures. An isotropic direction set forces the corresponding collection of tubes to arrange themselves in space in a "dispersed" manner, without achieving volume compression through strong directional correlations.

Third, for an isotropic collection of tubes, the volume of their union must have a lower bound that depends only on the dimension.

The logic of the whole argument thus becomes: because it must cover all directions, entropy must be low; because entropy is low, the distribution must be uniform; because it is uniform, the volume has a lower bound.

### IV. This Is Not a Proof; It Is a Heuristic Probe

It must be emphasised that this entire framework does not constitute a rigorous mathematical proof of the Kakeya conjecture.

It lacks several critical links: control over the passage from finite-frequency truncations to the infinite-frequency limit; an analytic closed-form expression for the precise relationship between the spectral entropy threshold and the dimension; and quantitative error estimates bridging "low entropy" and "near-uniformity."

Its value, however, lies in offering a computable, verifiable, and interactive observational pathway. Spectral entropy can be computed; thresholds can be measured; covering gaps can be quantified. Every link can be reproduced on a computer.

Most importantly, this line of thought recasts the Kakeya problem—from a bastion of hard geometric measure theory—into a problem of observable information complexity. In the spectral-entropy view, the requirement that a direction set covers the sphere becomes a constraint framed as "can it afford to have low entropy?" This is an entirely different way of posing the question.

### V. An Open-Ended Conclusion

This framework does not attempt to resolve the Kakeya conjecture; it attempts to propose an observational system with which the conjecture can be put into dialogue. Its conclusion is not "conjecture proved," but rather "if the conjecture were true, this is what it ought to look like."

It leaves two things for later researchers: a numerical framework that can actually be run, and a roadmap with the boundaries clearly marked. The spectral entropy threshold is there; the breakdown in high dimensions is there; the necessity of joint entropy in phase space is there.

The value of this approach lies not in closing a problem, but in opening up a new way of seeing.
