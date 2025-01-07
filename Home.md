## The Maximum Likelihood Estimation

### The Intuition
Assume that you need to estimate the probability of getting a head flipping a biased coin. You know that the head/tail result is subjected to a binary distribution, which means you will get head by a probability of $p$ when flipping the coin. The intuitive way of doing this is to flip the coin several times and use the portion of getting a head to approximate the probability. The Maximum Likelihood Estimation actually justified this intuition. 

We will first need to define some terms. 

### Formal Description Of the Example
A **random experiment** is a process that 1)is performed by some rules, 2) can be done repeatedly, and 3) you know all possible outcomes but before doing the experiment you won't know which one will happen. Thus, in the formal example, tossing a coin is a random experiment.

A **random variable** is a function mapping a set to real numbers. It can be used to describe a random experiment. In our example, we can define a random variable $X, X(head) = 1$ and $X(tail) = 0$. Then $P(X = 1)$ is the probability of X = 1, for the coin toss, $P(X = 1) = p$.

The **distribution** of a random variable is a probability measure defined on the domain of the random variable (it's actually defined on the $\sigma-algebra$, but we don't use measure theory). In the coin toss example, $X \sim B(p)$, means the distribution of the random variable $X$ is a binary distribution with a parameter of p.  

### Maximum Likelihood Estimation(MLE)
Then, let's say, we do the coin tossing n times, which means we have n random variables $X_i(i = 1,2,...,n)$, and they are all subjected to the binary distribution B(p). Furthermore, the result of the first example doesn't influence the other, which means they are independent. This can be written as $X_1, X_2,...,X_n \stackrel{iid}{\sim} B(p)$, which means the variables are independent and identically distributed as $B(p)$. 

Assume that the outcome of $X_i$ is $x_i (i = 1,2,...,n)$, then the probability of getting these results is $\Pi_{i=1}^n P(X_i = x_i)$. In this formula, $x_i = 1\ or\ 0$, then $P(X_i = x_i) = $


   