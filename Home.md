## The Maximum Likelihood Estimation

### The Intuition
Assume that you need to estimate the probability of getting a head flipping a biased coin. You know that the head/tail result is subjected to a binary distribution, i.e., $X \sim B(p)$, which means you will get head by a probability of $p$ when flipping the coin. The intuitive way of doing this is to flip the coin several times and use the portion of getting a head to approximate the probability. The Maximum Likelihood Estimation actually justified this intuition. 

We will first need to define some terms. 

### Formal Description
A **random experiment** is a process that 1)is performed by some rules, 2) can be done repeatedly, and 3) you know all possible outcomes but before doing the experiment you won't know which one will happen. Thus, in the formal example, tossing a coin is a random experiment.

A **random variable** is a function mapping a set to real numbers. It can be used to describe a random experiment. In our example, we can define a random variable $X, X(head) = 1$ and $X(tail) = 0$. Then $P(X = 1)$ is the probability of X = 1, for the coin toss, $P(X = 1) = p$.




   