---
title: "From Counting Pigeons to Flipping Coins: How Randomness Proves Certainty"
description: "From the Pigeonhole Principle to Erdős's Probabilistic Method: how randomness proves certainty in Ramsey theory, Max-Cut, and sum-free sets."
pubDate: 2026-12-15
author: bhavya-abbet
tags: [combinatorics, probability, ramsey-theory, mathematics]
draft: false
---

## Introduction

In mathematics, a lot of times we come across problems where we need to prove that something exists without even knowing how to find it. We have a lot of different approaches to solve such problems. One of the simplest-yet surprisingly powerful ways to do this is by using the Pigeonhole Principle (PHP). It states that if we put $x$ objects into $y$ boxes where $x > y$, then atleast one box will have $\ge 2$ objects. At first, it sounds too obvious to be useful. For example, if we put six pigeons into five boxes, at least one box must contain two pigeons. We don’t need to know which box has the pigeons, and we don’t even need to peek inside, yet we can be 100% sure that at least one such box exists!

This simple idea of proving existence through counting leads to a much more powerful technique called the Probabilistic Method, developed and popularised by Paul Erdős. It uses random choices and averages to prove that certain mathematical objects must exist. We will explore how this idea develops and how it can be applied to Graph Theory, Number Theory and Ramsey Theory.

## Phase 1: Counting Pigeons — The Party Problem and $R(3,3) = 6$

Imagine there is a party with six people. Every pair of people either knows each other or are strangers to each other. We want to prove that there will always be either 3 people who know each other or 3 people who are pairwise strangers. This is the famous Party Problem.

We can convert this problem to a graph where each person is represented by a vertex and the relations between every pair of people are represented by edges. As every vertex is connected to the other with an edge, it is a complete graph, denoted by $K_6$. Now, we colour an edge red if the two people know each other and blue if they are strangers to each other. What we want is a triangle in this graph with all three edges having the same colour. Such a triangle is called a monochromatic triangle.

The smallest number of vertices in a complete graph that are needed to guarantee that such a monochromatic triangle always exists is called the Ramsey number (here $R(3,3)$).

More generally, $R(a,b)$ gives us the smallest number of vertices $N$ in a complete graph such that every red-blue colouring of the edges of a complete graph $K_N$ will have either a red complete graph with $a$ vertices or a blue complete graph with $b$ vertices.

Now, how do we prove that $R(3,3)$ is at most 6? As there are 15 edges in $K_6$ which means a total of $2^{15} = 32,768$ possible ways to colour the graph! Checking all of them by hand is not possible practically.

Instead of brute force, we choose any vertex $v$ in $K_6$. It can be seen that it has five edges connecting it to the remaining vertices. As there are only two possible colours the edges can have, by the Generalised Pigeonhole Principle we can say that at least three of these edges have the same colour, because $\lceil 5/2 \rceil = 3$. Without loss of generality, assume these three edges to be red and connect $v$ to vertices $A$, $B$ and $C$.

![Vertex v in K6 connected by three red edges to vertices A, B, and C](img1.webp)

Now look at the edges between $A$, $B$ and $C$. If even one of these edges is red then it forms a red triangle with $v$ and the other two red edges already connecting them. Else, all three edges between $A$, $B$ and $C$ must be blue, which gives us a blue triangle. No matter how we try to colour them, atleast 1 such monochromatic triangle always exists! Thus, every colouring of $K_6$ contains a monochromatic triangle, so $R(3,3) \le 6$.

However, we also have to show that five vertices are not enough. Take the following example where we have a complete graph $K_5$ with the five edges of the outer pentagon coloured red and the five edges of the inner star coloured blue. Neither red nor blue forms a triangle.

![Complete graph K5 with a red outer pentagon and blue inner star containing no monochromatic triangle](img2.webp)

Thus, $R(3,3) > 5$. Combining both results, we get:

$$
R(3,3) = 6.
$$

This particular proof works beautifully because the graph is small enough for us to use simple counting and examine all the possible cases. But what happens when graphs become much larger and their structures become too complicated to be analysed by hand? We need a more flexible approach. Instead of only counting objects, we can start looking at averages and expected values. This brings us to the Probabilistic Method.

## Phase 2: Flipping Coins — Bipartite Max-Cut

In Phase 1, we used PHP to show that something must exist simply by counting. We can use the same idea and approach with something called the Expectation Argument. According to it, if the average value of a random variable $X$ is $\mu$, then there must be at least one outcome where $X$ takes a value of $\mu$ or more.

Imagine there is a graph $G = (V, E)$. Our aim is to divide its vertices into two groups $A$ and $B$, such that at least half of the edges connect a vertex from $A$ to a vertex from $B$. This is called a cut and the edges connecting the two groups are called crossing edges. Such a graph whose vertices can be divided into two groups with edges only between the groups is called a bipartite graph.

We can directly find such a division in smaller graphs but it keeps getting tougher as the number of edges and vertices increase. Instead, we could use the laziest imaginable thing! Imagine flipping a fair coin independently for every vertex. If the result is heads, we put the vertex in group $A$, and if it is tails, we put it in group $B$.

![Randomly partitioning graph vertices into groups A and B using coin flips](img3.webp)

Basically, we are trying to use the technique we discussed above involving average values.

If we take any edge $e = (u, v)$ in $G$, there are 4 cases for the positions of its endpoints: both in $A$, both in $B$, $u$ in $A$ and $v$ in $B$, or $u$ in $B$ and $v$ in $A$. All of these 4 cases are equally likely. The endpoints belong to different groups in 2 of these cases, hence, the probability that this edge crosses the cut is $1/2$.

Now lets define an indicator random variable $X_e$, which is $1$ when the edge crosses the cut, else $0$. Therefore, $\mathbb{E}[X_e] = 1/2$.

Let $X$ be the total number of edges crossing the cut. It is equal to the sum of the indicators of all edges:

$$
X = \sum_{e \in E} X_e
$$

Using Linearity of Expectation, we get:

$$
\mathbb{E}[X] = \mathbb{E}\left[\sum_{e \in E} X_e\right] = \sum_{e \in E} \mathbb{E}[X_e] = \sum_{e \in E} \frac{1}{2} = \frac{|E|}{2}.
$$

But wait, aren’t two edges sharing a vertex dependent on each other? Yes, they are but Linearity of Expectation doesn’t care about this at all. This is an important and beautiful point related to Linearity of Expectation that the variables in it need not be independent of each other. Thus, even if two edges share a vertex, the formula still works. As the expected number of crossing edges is $|E|/2$, there must be at least one partition containing at least half the edges.

Hence, we have proved that any graph with $|E|$ edges always contains a bipartite subgraph with at least $|E|/2$ edges. And we didn’t even construct any subgraph directly! That’s the beauty of this approach.

Summarising this phase, we used independent random choices for every vertex to prove a property about an entire graph. In the next phase, we move from Graph Theory to Number Theory, where we will use a single random choice to find a large sum-free subset of a given set of integers.

## Phase 3: Spinning a Dial — Erdős’s Sum-Free Sets

In the previous phase, we used random coin flips to divide the vertices of a graph into two groups. Now, let’s move from Graph Theory to Number Theory. Look at the following interesting problem:

Suppose we are given a set $A$ containing $n$ nonzero integers. We want to find a subset of $A$ in which no two elements add up to another element of the same subset. Such a subset is called a sum-free set. In other words, there should be no $a, b, c$ in the subset such that $a + b = c$, even when $a = b$.

At first, this might sound quite easy. We could simply pick all the odd numbers. But what if the given set contains only even numbers or some completely strange combination of integers? We need an approach that works for any set.

This is where Erdős’s theorem comes into the picture. It states that every set of $n$ nonzero integers contains a sum-free subset of size at least $n/3$.

To prove this theorem, we first take the fractional part function of a number, $\{x\} = x - \lfloor x \rfloor$. We can relate this function’s outputs as points on a circle from $0$ to $1$, where values wrap around after reaching $1$.

Now we use an interesting observation about the interval $(1/3, 2/3)$. If we add any two numbers from this interval, their sum lies between $2/3$ and $4/3$ and after taking $\bmod\ 1$, it lies between $2/3$ and $1$ or between $0$ and $1/3$. However, we can see it never comes back to original interval which makes it a sum free region.

![Unit circle showing the sum-free interval (1/3, 2/3) modulo 1](img4.webp)

Now comes the main idea. Instead of making a separate random choice for every integer, we choose just one random number $\theta$ uniformly from $[0, 1]$ and construct a subset:

$$
A(\theta) = \left\{ a \in A : \{a\theta\} \in \left(\frac{1}{3}, \frac{2}{3}\right) \right\}.
$$

We keep an integer only if its product with $\theta$ has a fractional part in the interval $(1/3, 2/3)$.

We can see that this subset is always sum-free! Suppose three elements $a, b, c$ in it satisfy $a + b = c$. Multiplying by $\theta$ and taking fractional parts gives

$$
\{a\theta\} + \{b\theta\} \equiv \{c\theta\} \pmod{1}.
$$

But all of these three fractional parts lie in $(1/3, 2/3)$ and we have already shown that the sum of two numbers from this interval can never wrap back into this same interval. This is a contradiction. Hence, $A(\theta)$ must be sum-free.

As we can see that we have found a way to create a sum-free subsets, but how large will it be? We again answer this with probability and expectation.

For any fixed nonzero integer $a$, as $\theta$ varies uniformly between $0$ and $1$, the fractional part $\{a\theta\}$ also varies uniformly between $0$ and $1$. As the interval $(1/3, 2/3)$ has length $1/3$, the probability of $a$ getting selected is exactly $1/3$.

Let $X_a$ be an indicator variable which is $1$ if $a$ is selected and $0$ otherwise. Using Linearity of Expectation:

$$
\mathbb{E}[|A(\theta)|] = \sum_{a \in A} \mathbb{E}[X_a] = \sum_{a \in A} \frac{1}{3} = \frac{n}{3}.
$$

An interesting thing to note is that the selection of every integer is dependent on the exact same $\theta$. Their choices are not independent, but Linearity of Expectation still works without requiring independence!

Because the average size is $n/3$, there must be at least one $\theta$ for which the sum-free subset has size at least $n/3$. Again we have proved this without explicitly constructing the subset beforehand.

In 2014, Eberhard, Green and Manners showed that this bound is asymptotically tight, meaning that we cannot improve the one-third guarantee by a fixed positive fraction in general.

We have seen till now how randomness proves the existence of useful structures in graphs as well as integers sets. In the final phase, we return to Graph Theory and Ramsey Numbers, where with randomness, we will prove something much bigger!

## Phase 4: Back to Ramsey Numbers — The Power of Randomness

In Phase 1, we studied the Party Problem and proved that $R(3,3) = 6$. Now, let’s return to the same Ramsey Numbers and try to explore further with our current knowledge.

Let’s look at an upper bound first. We know that $R(m,n)$ is the smallest number of vertices needed to guarantee either a red $K_m$ or a blue $K_n$ exists. We can use the PHP argument from Phase 1 to get:

$$
R(m, n) \le R(m - 1, n) + R(m, n - 1).
$$

To see why this works, let $N = R(m - 1, n) + R(m, n - 1)$ and consider any red-blue colouring of a complete graph on $N$ vertices. Take any one vertex $v$. Since $v$ is connected to all the other $N - 1$ vertices, it has $N - 1 = R(m - 1, n) + R(m, n - 1) - 1$ edges emanating from it, each of which is either red or blue.

By the Generalised Pigeonhole Principle, at least one of the following two cases must happen (otherwise $v$ would have at most $R(m - 1, n) - 1$ red edges and at most $R(m, n - 1) - 1$ blue edges, giving at most $N - 2$ edges in total—a contradiction):

- **Case 1:** $v$ has at least $R(m - 1, n)$ red neighbours. Consider the subgraph formed solely by these red neighbours. By the definition of $R(m - 1, n)$, this subgraph must contain either a red $K_{m-1}$ or a blue $K_n$. If it contains a blue $K_n$, we’re done! If it contains a red $K_{m-1}$, then we just add $v$ back in ($v$ is joined to all the vertices in that group by a red edge) and we have a red $K_m$.

- **Case 2:** $v$ has at least $R(m, n - 1)$ blue neighbours. By exactly the same argument that we applied in Case 1, this group of blue neighbours must contain either a red $K_m$ (in which case we are done) or a blue $K_{n-1}$, which together with $v$ gives us a blue $K_n$.

In any possible colouring we must have either a red $K_m$ or a blue $K_n$, which proves the recurrence. Note that this inequality has precisely the same form as Pascal’s identity, $\binom{a}{b} = \binom{a-1}{b-1} + \binom{a-1}{b}$, with the base cases $R(m, 1) = R(1, n) = 1$. Using induction, expanding this recurrence step by step gives us:

$$
R(m, n) \le \binom{m + n - 2}{m - 1}.
$$

Putting $m = n = k$, we get

$$
R(k, k) \le \binom{2k - 2}{k - 1} < 2^{2k - 2} < 4^k.
$$

Now, we can also try to prove a lower bound. For $R(3,3)$, we had drawn $K_5$ using a pentagon and a star. However, doing that for $R(10,10)$ by hand becomes practically impossible.

Paul Erdős solved this with a brilliant idea in 1947, where instead of making any particular case, we colour every edge of $K_n$ red or blue independently with same probability.

Let $X$ be the number of monochromatic $K_k$’s in this type of randomly coloured graph. We can see that there are $\binom{n}{k}$ ways to choose $k$ vertices and each such group has $\binom{k}{2}$ edges. Thus, the probability of all of them having the same colour is

$$
2 \cdot 2^{-\binom{k}{2}} = 2^{1 - \binom{k}{2}}.
$$

Using Linearity of Expectation:

$$
\mathbb{E}[X] = \binom{n}{k} 2^{1 - \binom{k}{2}}.
$$

Now here is the tricky part. In this case, we don’t want a large average but we want the average number of monochromatic cliques to be less than $1$! As $X \ge 0$, an average below $1$ means that there must be at least one colouring with $X = 0$ which implies that a colouring with no monochromatic $K_k$ exists!

Using $\binom{n}{k} < \frac{n^k}{k!}$ and choosing $n = \lfloor 2^{k/2} \rfloor$, we get, for $k \ge 3$,

$$
\mathbb{E}[X] < \frac{n^k}{k!} \cdot 2^{1 - \frac{k(k-1)}{2}} \le \frac{2^{k^2/2}}{k!} \cdot 2^{1 - \frac{k^2}{2} + \frac{k}{2}} = \frac{2^{1 + k/2}}{k!} < 1.
$$

Hence, there exists a colouring of $K_n$ without a monochromatic $K_k$, giving us

$$
R(k, k) > 2^{k/2}.
$$

![Comparison of lower and upper bounds for diagonal Ramsey numbers R(k,k)](img5.webp)

We can see that this proof guarantees the existence of such a colouring without actually telling us how to construct one, which is again the beautiful part of this approach.

Here, finding explicit constructions with comparable bounds remains a difficult problem.

Surprisingly, the exact value of $R(5,5)$ is still unknown, with the current bounds being $43 \le R(5,5) \le 46$. And in a major breakthrough announced in 2023, Campos, Griffiths, Morris and Sahasrabudhe proved that the upper bound could be improved from $4^k$ to $(4 - \varepsilon)^k$, for some positive constant $\varepsilon$.

## Conclusion

Now if we look back over all the phases, we had begun with something as simple as counting pigeons in boxes and ended up using random coin flips to prove results about massive graphs. The important lesson is that randomness is not the opposite of mathematical certainty. Sometimes, it is precisely what allows us to prove that something must exist, even when finding it directly seems almost impossible.

## References & Further Reading

1. Kenneth H. Rosen, *Discrete Mathematics and Its Applications* — Pigeonhole Principle and the Party Problem ($R(3,3) = 6$).
2. Yufei Zhao, *Probabilistic Method in Combinatorics* (MIT 18.226 Lecture Notes) — Bipartite Max-Cut, Erdős’s Sum-Free Sets (fractional-part proof), and Ramsey Number bounds.
3. P. Erdős and G. Szekeres, *A combinatorial problem in geometry*, Compositio Mathematica (1935) — Recurrence and binomial upper bound for Ramsey numbers.
4. P. Erdős, *Some remarks on the theory of graphs*, Bulletin of the American Mathematical Society (1947) — Probabilistic lower bound $R(k,k) > 2^{k/2}$.
5. P. Erdős, *Extremal problems in number theory*, Proceedings of Symposia in Pure Mathematics (1965) — Original proof of the $n/3$ sum-free subset theorem.
6. Noga Alon, *Paul Erdős and the Probabilistic Method*, Notices of the AMS (1999) — Historical context of Erdős’s 1947 proof and the constructive paradox.
7. S. Eberhard, B. Green, and F. Manners, *Sets of integers with no large sum-free subset*, Annals of Mathematics (2014) — Asymptotic tightness of the $n/3$ sum-free bound.
8. M. Campos, S. Griffiths, R. Morris, and J. Sahasrabudhe, *An exponential improvement for diagonal Ramsey* (2023); overview in Quanta Magazine (2023), *After Nearly a Century, a New Limit for Patterns in Graphs* — Improvement of the $4^k$ upper bound to $(4 - \varepsilon)^k$.
9. V. Angeltveit and B. D. McKay, *$R(5,5) \le 46$* (2024) — Current best upper bound for $R(5,5)$.
