---
layout: page
title: Maximum-likelihood exponent maps
description: Reproducing a method for estimating power-law exponents (in progress)
img: assets/img/power_law_sampler.png
importance: 3
github: https://github.com/lvkhang123/ml-exponent-maps
---

Power laws often appear in systems near a critical point, but their exponents are hard to estimate when the data has both a lower and an upper cutoff. I am reproducing the maximum-likelihood exponent maps of [Baró and Vives (2012)](https://doi.org/10.1103/PhysRevE.85.066121), which address this problem.

So far, I have written and checked the power-law sampler. The exponent maps come next.

<div class="row justify-content-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.html path="assets/img/power_law_sampler.png" title="Power-law sampler check" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  One million samples follow the expected power law over eight decades.
</div>

The code is on [GitHub](https://github.com/lvkhang123/ml-exponent-maps).
