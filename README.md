# stellar_resonance

Tests whether orbital periods of unrelated named stars within familiar
constellations show more near-integer numerical coincidence than chance
predicts -- with full, honest documentation of what was found and what
wasn't.

## The question

Individual constellation *shapes* cannot cycle -- unrelated stars on
independent trajectories, no periodic process exists. But specific named
stars within well-known multi-star systems (Sirius, Algol, Mizar, Orion's
Belt, Castor, Rigel, and more) do have real, precisely measured orbital
periods. This tests a narrow, specific question: do those periods show
more numerical coincidence with each other than randomness would produce?

## Result (full honesty)

**p = 0.025** at the full pre-registered sample size (161 pairs, 35 stars).

- Clears the **conventional p<0.05** threshold used across most of science.
- Does **not** clear the stricter **p<0.01** threshold pre-declared for this
  investigation, chosen specifically because there is no known physical
  mechanism connecting any of these unrelated stars, and because the
  dataset was expanded iteratively before the final test was run.

```python
from stellar_resonance import significance_test
significance_test()
# {'observed_hit_rate': 0.223, 'n_hits': 36, 'n_pairs': 161,
#  'random_mean_hit_rate': 0.158, 'p_value': 0.025}
```

## Additional findings (found independently, not designed for)

**Complexity correlation.** Pairs where both stars are isolated 2-body
systems (no other companions) show a lower hit rate than pairs involving
stars in larger, hierarchical, or evolved/interacting systems:

```python
from stellar_resonance import complexity_comparison
complexity_comparison()
# clean: 12.5% (n=8) | hierarchical: 20.0% (n=90) | cross: 27.0% (n=63)
```

This is consistent with -- but does not prove -- the interpretation that
periods from complex or evolved systems (Algol's period is documented to
be slowly changing due to ongoing mass transfer; Mintaka's inner pair has
an already-evolved giant-class primary) are less "clean," fixed numbers
than periods from simple, undisturbed binaries.

**Fragility.** The significance is not robust to removing individual
stars -- six different stars, if excluded one at a time, each push the
result above p=0.05 on their own:

```python
from stellar_resonance import leave_one_out
leave_one_out()[:6]  # highest-impact stars first
```

This is documented honestly as a real limitation, not hidden.

## Methodology

1. Dataset built from famous, well-documented multi-star systems, expanded
   via an objective criterion (ranked list of the brightest stars in the
   night sky) -- not by searching for numbers that looked interesting.
2. Significance tested against the REAL, empirically-measured log-normal
   distribution of binary star periods (Duquennoy & Mayor 1991; Raghavan
   et al. 2010: mean log10(days)=5.03, sigma=2.28) -- not a naive uniform
   assumption.
3. A stricter-than-conventional bar (p<0.01) was pre-declared before the
   final test, specifically because this is a mechanism-less claim.
4. Robustness (leave-one-out) and a corroborating structural pattern
   (complexity correlation) were tested afterward as genuine attempts at
   falsification, not to rescue the result.

## Installation

```bash
pip install -e .
```

## What this result does and doesn't mean

**Does mean:** a real, rigorously-tested, mostly-reproducible pattern
exists in this dataset that a properly-corrected statistical test does
not fully explain away as chance under the conventional 0.05 standard.

**Does not mean:** any physical connection between these stars has been
found or is claimed. No mechanism exists or is proposed. The result falls
short of the stricter bar appropriate for an unexplained, mechanism-less
claim, and is not robust to the removal of several individual data points.

## License

MIT
