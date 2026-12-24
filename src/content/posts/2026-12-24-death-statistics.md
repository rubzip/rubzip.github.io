---
title: '⏳ Getting Older Makes You Live Longer'
date: "2026-12-24"
description: 'A statistical exploration of human life expectancy, actuarial science, mortality regression via KL divergence, and an analytical model for life insurance risk.'
tags:
  - probability
  - statistics
  - actuarial science
  - math
---

A few months ago, it was a coworker's birthday and, over coffee, another colleague told him:

> "You have a higher probability of reaching 100 years old."

This left me thinking. Although it seemed counterintuitive at first, I gave it some thought and decided to try modeling human lifespan from a statistical perspective.

# Problem Setup

Let us consider a probability density function $$f(x)$$ that models the age at death $$x$$, satisfying the normalization condition:

$$
\int_{-\infty}^{+\infty} f(x) \, dx = 1
$$

Thus, the probability of dying within the interval $$[a, b]$$ is given by:

$$
P(a \le x \le b) = \int_{a}^{b} f(x) \, dx
$$

Since we do not consider negative ages ($$f(x) = 0 \quad \forall x < 0$$), the integral reduces to:

$$
\int_{0}^{+\infty} f(x) \, dx = 1
$$

The average life expectancy at birth is computed as:

$$
\langle x \rangle = \int_{0}^{+\infty} x f(x) \, dx
$$

## Conditional Probability

Once we have defined the probability density function modeling lifespan, we consider the probability conditioned on having already survived up to age $$t$$. To do so, we define the conditional density function:

$$
f(x \mid t) = \begin{cases} \dfrac{1}{A(t)} f(x) & \text{if } x \ge t \\[8pt] 0 & \text{if } x < t \end{cases}
$$

where $$A(t)$$ is the survival function (the probability of reaching at least age $$t$$), which acts as the normalization factor:

$$
A(t) = \int_{t}^{+\infty} f(x) \, dx
$$

## Conditional Life Expectancy

The expected age at death, given that a person has already reached age $$t$$, is calculated as:

$$
E(t) = \int_{-\infty}^{+\infty} x f(x \mid t) \, dx = \frac{1}{A(t)} \int_{t}^{+\infty} x f(x) \, dx
$$

To see how this life expectancy evolves as we get older, we compute its derivative with respect to $$t$$. Applying the quotient rule and the fundamental theorem of calculus (knowing that $$A'(t) = -f(t)$$):

$$
\frac{dE(t)}{dt} = \frac{-t f(t) A(t) - \left(\displaystyle\int_{t}^{+\infty} x f(x) \, dx\right)(-f(t))}{A(t)^2}
$$

Factoring out $$\dfrac{f(t)}{A(t)}$$ and recognizing the definition of $$E(t)$$ inside the parentheses, we obtain:

$$
\frac{dE(t)}{dt} = \frac{f(t)}{A(t)} \left( \frac{1}{A(t)} \int_{t}^{+\infty} x f(x) \, dx - t \right) = \frac{f(t)}{A(t)} \big( E(t) - t \big)
$$

Since $$f(t) \ge 0$$, $$A(t) > 0$$, and the expected age at death is always greater than or equal to the current age ($$E(t) \ge t$$), it follows that:

$$
\frac{dE(t)}{dt} \ge 0
$$

This proves that the older you get, the higher your total life expectancy becomes.

# Actuarial Science

Later, I asked an LLM about this branch of mathematics and discovered that it belongs to **actuarial science**, a well-established discipline heavily used in the insurance industry.

---

**Standard Notation:**

- $$S(t)$$ (our $$A(t)$$): the **survival function**, which models the probability of surviving past age $$t$$.
- $$\mu(t)$$ or $$h(t)$$ (our ratio $$\dfrac{f(t)}{A(t)}$$): the **force of mortality** or *hazard rate*. It represents the instantaneous rate of death at age $$t$$, given survival up to that moment.
- $$e_t$$ (our $$E(t) - t$$): the **residual life expectancy**, i.e., the additional years expected to be lived starting from age $$t$$.

---

Using this notation, our derivative can be written compactly as:

$$
\frac{dE(t)}{dt} = \mu(t) \cdot e_t
$$

By solving the differential equation $$\frac{de_t}{dt} = \mu(t) \cdot e_t - 1$$, we obtain the expression for residual life expectancy in terms of $$\mu(x)$$:

$$
e_t = \int_t^{+\infty} \exp\left(-\int_t^u \mu(s)\,ds\right) du
$$

# Regression

To fit a theoretical density function $$f(x)$$ to real-world data (such as a life table), we start from two empirical datasets $$T$$ and $$P$$:

$$
T = \{t_0, t_1, \dots, t_N\}, \qquad P = \{p_0, p_1, \dots, p_N\}
$$

where $$T$$ defines a strictly increasing partition of ages ($$t_0 = 0$$ and $$t_i < t_k \iff i < k$$), and $$P$$ captures the empirical probability of dying within each interval:

$$
P(t_i \le x < t_{i+1}) = p_i \quad \text{for } i = 0, 1, \dots, N-1, \qquad P(x \ge t_N) = p_N
$$

For these intervals to form a valid partition of $$[0, +\infty)$$ with consistent probabilities, three conditions must hold:

1. **Normalization:** $$\displaystyle\sum_{i=0}^{N} p_i = 1$$.
2. **Complete coverage:** $$\displaystyle\left(\bigcup_{i=0}^{N-1} [t_i, t_{i+1})\right) \cup [t_N, +\infty) = [0, +\infty)$$.
3. **Disjoint intervals:** $$[t_i, t_{i+1}) \cap [t_k, t_{k+1}) = \emptyset \quad \forall i \neq k$$.

## KL Divergence

We define $$\hat{p}_i(\theta)$$ as the probability computed by our parameterized model $$\theta$$ over each interval:

$$
\hat{p}_i(\theta) = \int_{t_i}^{t_{i+1}} f(x; \theta) \, dx = S(t_i; \theta) - S(t_{i+1}; \theta) \quad \text{for } i = 0, \dots, N-1
$$

$$
\hat{p}_N(\theta) = \int_{t_N}^{+\infty} f(x; \theta) \, dx = S(t_N; \theta)
$$

We compute the loss function via the Kullback–Leibler divergence:

$$
\mathcal{L}(\theta) = \sum_{i=0}^{N} p_i \ln \frac{p_i}{\hat{p}_i(\theta)}
$$

Our goal is to find the parameters $$\theta$$ that minimize $$\mathcal{L}(\theta)$$.

# Computing the Risk of a Life Insurance Company

Building on this branch of applied mathematics, we can analytically study how to model the behavior of a life insurance company. These calculations are an approximation I developed myself—I do not know whether real insurers work directly with these continuous distributions or rely on more complex models.

We will make the following simplifying assumptions:

1. All functions are defined continuously over the real domain.
2. Once a customer joins, they can never voluntarily leave the insurance company.
3. When a customer reaches a maximum age $$T_{max}$$, they must leave the company and will receive no payout upon death.
4. Every customer who dies while insured receives a fixed payout $$C$$, regardless of their entry age $$t$$ or age at death $$\tau$$ (as long as $$\tau < T_{max}$$).

## Revenue

We model the total revenue collected from a customer over the interval $$[t_i, t_f]$$ from a payment rate function $$i(t)$$:

$$
I(t_i, t_f) = \int_{t_i}^{t_f} i(u) \, du
$$

## Entry Profile

We model the normalized age distribution of incoming customers at age $$t$$ using a distribution $$N(t)$$ satisfying:

$$
\int_{0}^{T_{max}} N(t) \, dt = 1
$$

## Probability of Dying

We model the differential probability of dying within the interval $$[\tau, \tau + d\tau]$$, conditioned on having joined the insurance company at age $$t$$:

$$
dp(\tau \mid t) = \frac{S(\tau)}{S(t)} \cdot \frac{f(\tau)}{S(\tau)} \, d\tau = \frac{f(\tau)}{S(t)} \, d\tau
$$

## Probability of Surviving

The probability of a customer outliving the policy—i.e., the proportion of customers who will not receive a payout given that they joined at age $$t$$—is:

$$
p_{surv}(t) = \frac{S(T_{max})}{S(t)}
$$

Integrating over the entry profile gives the total proportion of customers who survive past $$T_{max}$$:

$$
p_{surv} = \int_{0}^{T_{max}} N(t) \cdot p_{surv}(t) \, dt = \int_{0}^{T_{max}} N(t) \cdot \frac{S(T_{max})}{S(t)} \, dt
$$

## Expected Cost per Customer

Given assumption (4), the expected cost per customer is straightforward once we know the proportion of customers who die while insured:

$$
\langle C \rangle = (1 - p_{surv}) \cdot C
$$

## Expected Tenure per Customer

There are two types of customers: those who leave the policy by passing away before $$T_{max}$$, and those who exit because they survive up to $$T_{max}$$. The expected tenure for a customer joining at age $$t$$ is:

$$
\Delta(t) = \int_{t}^{T_{max}} (\tau - t) \, dp(\tau \mid t) + p_{surv}(t) \cdot (T_{max} - t)
$$

Integrating over all entry ages yields the overall average tenure per customer:

$$
\langle T \rangle = \int_{0}^{T_{max}} N(t) \, \Delta(t) \, dt
$$

## Expected Revenue per Customer

Analogously, the expected revenue from a customer who joins at age $$t$$ is:

$$
I(t) = \int_{t}^{T_{max}} \left( \int_{t}^{\tau} i(u) \, du \right) dp(\tau \mid t) + p_{surv}(t) \int_{t}^{T_{max}} i(u) \, du
$$

Averaging over the entry distribution gives the expected revenue per customer:

$$
\langle I \rangle = \int_{0}^{T_{max}} N(t) \, I(t) \, dt
$$

## Expected Profit per Customer

Finally, the expected profit per customer is simply:

$$
\langle \Pi \rangle = \langle I \rangle - \langle C \rangle
$$

This is the objective function an insurance company seeks to maximize. 


## Simplifications

Thus, an insurance company would need to adjust the distributions $$i(t)$$ and $$N(t)$$ in order to maximize $$\langle \Pi \rangle$$. However, there are many other considerations that have not been taken into account: customers can cancel their policies, and insurers offer different plans so that not all customers receive the same payout upon death, nor do they pay the same premiums. Insurers also use a different distribution $$dp(\tau \mid t)$$ that accounts for many other risk factors beyond just age.

Furthermore, when talking about risk, it is not enough to consider only the average profit per customer—cash flow is also crucial. Even if an insurer is profitable on average over an infinite time horizon, a cluster of deaths within a short period could deplete its cash reserves and bankrupt the company.



---

*Note: This post was originally written in Spanish and was corrected and translated using Gemini.*
