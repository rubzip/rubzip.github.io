---
title: '🛡️ Computing the Risk of a Life Insurance Company'
date: "2026-12-24"
description: 'An analytical model for estimating expected tenure, revenue, cost, and profit per customer in a simplified life insurance company.'
tags:
  - probability
  - actuarial science
  - insurance
  - math
---

In the previous post (*Getting Older Makes You Live Longer*), we introduced the mortality density function $$f(x)$$ and the survival function $$S(t)$$. Building on this branch of applied mathematics, we can analytically study how to model the behavior of a life insurance company.

These calculations are an approximation I developed myself—I do not know whether real insurers work directly with these continuous distributions or rely on more complex models.

# Assumptions

We will make the following simplifying assumptions:

1. All functions are defined continuously over the real domain.
2. Once a customer joins, they can never voluntarily leave the insurance company.
3. When a customer reaches a maximum age $$T_{max}$$, they must leave the company and will receive no payout upon death.
4. Every customer who dies while insured receives a fixed payout $$C$$, regardless of their entry age $$t$$ or age at death $$\tau$$ (as long as $$\tau < T_{max}$$).

# Building the Model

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
p_{surv} = \int_{0}^{T_{max}} N(t) \cdot p_{surv}(t) \, dt = S(T_{max}) \int_{0}^{T_{max}} \frac{N(t)}{S(t)} \, dt
$$

# Expected Values per Customer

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

# Simplifications

Thus, an insurance company would need to adjust the distributions $$i(t)$$ and $$N(t)$$ in order to maximize $$\langle \Pi \rangle$$. However, there are many other considerations that have not been taken into account: customers can cancel their policies, and insurers offer different plans so that not all customers receive the same payout upon death, nor do they pay the same premiums. Insurers also use a different distribution $$dp(\tau \mid t)$$ that accounts for many other risk factors beyond just age.

Furthermore, when talking about risk, it is not enough to consider only the average profit per customer—cash flow is also crucial. Even if an insurer is profitable on average over an infinite time horizon, a cluster of deaths within a short period could deplete its cash reserves and bankrupt the company.

---

*Note: This post was originally written in Spanish and was corrected and translated using Gemini.*
