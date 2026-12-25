---
layout: page
title: Rulkov map neurons
description: Spiking, bursting and fractal basins in a simple neuron model (undergraduate research)
img: assets/img/rulkov_basin.png
importance: 2
github: https://github.com/lvkhang123/rulkov-map-dynamics
---

The Rulkov map is a simple two-variable model of a neuron that can produce both single spikes and bursts of spikes. As an undergraduate at George Mason University, I studied it with Dr. Paul So and Dr. Ernest Barreto, using Python to build return maps, bifurcation diagrams and basins of attraction.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.html path="assets/img/rulkov_basin.png" title="Basin of attraction" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.html path="assets/img/rulkov_spike_burst.png" title="Spiking and bursting" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Left: a basin of attraction. Red starting points settle to equilibrium; blue ones end in another state. Right: a burst of spikes.
</div>

The code is on [GitHub](https://github.com/lvkhang123/rulkov-map-dynamics).
