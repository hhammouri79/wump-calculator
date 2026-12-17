# WUMP critical value calculator

A web calculator for the weighted urn multiple testing procedure (WUMP) for group sequential clinical trials with unequal stage sizes.

For a chosen number of stages (2 to 5), stage weights and significance level, it gives the critical value C(t, α), the stage boundaries, and the Type I error spent at each stage. It also checks the decision at an interim analysis from the observed chi-square statistic and group sizes.

Open `index.html` in any web browser. No installation is needed.

## Method

C(t, α) solves P(|W(t_i)| < √C for all i = 1, …, K) = 1 − α, where W is standard Brownian motion and t_i are the planned information fractions. It is computed by recursive numerical integration (Simpson's rule on 401 points) and bisection. The values agree with the exact critical values reported in the paper to four decimal places.

## Author

Hanan Hammouri
Department of Mathematics and Statistics
Jordan University of Science and Technology, Irbid, Jordan
hmhammouri@just.edu.jo

## How to cite

Hammouri H. A weighted urn multiple testing procedure for group sequential trials with unequal stage sizes.

## Licence

MIT License. See `LICENSE`.
