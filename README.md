# [Re] Copycat: a Replication of the Classic Model of Analogy-Making

George Alexander Wright

[Paper (PDF)](article.pdf) · [Submission metadata](metadata.yaml)

## Abstract

Copycat is a stochastic computer model of analogy-making developed by Mitchell
(1993). It solves analogies on strings via a large number of codelets operating
in a shared workspace and uses a temperature score to rate workspace quality and
modulate its own degree of randomness. Copycat became influential within certain
branches of cognitive science and artificial intelligence, but further study of
it has been constrained by the difficulty of running its original Lisp
implementation on contemporary computers. This paper presents a replication
study of Mitchell's published experiments on Copycat involving 1,000 runs on
each of a set of 29 analogy problems. The study uses a Python re-implementation
of Copycat. The re-implementation's overall answer distributions, mean final
temperature scores per answer, and mean run length per problem are close to the
originally reported values (the mean empirical overlap in answer distributions
is 98.3%; mean absolute error in temperature scores weighted by answer frequency
is 0.005; and mean relative error in codelets run is 0.030). An accurate
re-implementation permits further analysis of the model including: a statistical
analysis of the effects of increasing the precision of the temperature score and
other internal numerical values; and an analysis of the handling of so-called
snags. The re-implementation also provides a basis for further study and
extension of Copycat and related architectures.

## Code and datasets

- [Experiment scripts and run instructions](https://github.com/georgeawright/cattykit/tree/copycat-replication-v0.1.1/experiments/copycat-replication)
- [Python implementation of Copycat](https://github.com/georgeawright/cattykit/tree/copycat-replication-v0.1.1/models/copycat)
- [Datasets, including Mitchell’s reference results and the replication outputs](https://github.com/georgeawright/cattykit/tree/copycat-replication-v0.1.1/datasets/copycat-replication)

## Run the experiments

With Python 3.13, `uv`, and `make` available, clone Cattykit at the tag
used for this paper and install the locked dependencies. The experiments
use Cattykit 0.1.4 and Copycat 0.1.2.

```sh
git clone --branch copycat-replication-v0.1.1 https://github.com/georgeawright/cattykit.git
cd cattykit/experiments/copycat-replication
uv sync --locked --python 3.13
make all
```

Use `make baseline` in the same directory to run the baseline replication
and its analyses. The full run also compares coderack removal methods and
two-decimal quantization with full precision. The scripts write results
to `datasets/copycat-replication/` and tables and figures to
`papers/copycat-replication/` in the Cattykit checkout.

## License

The manuscript and its original figures are copyright © 2026 George Alexander
Wright and are licensed under [Creative Commons Attribution 4.0 International
(CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Third-party material
is subject to its own copyright and license terms.

The [ReScience C LaTeX template](https://github.com/ReScience/template)
files are copyright 2015–2020 Nicolas Rougier and
co-authors and are distributed under the [GPL version 3 or later](COPYING).
The bundled fonts have license files in their respective directories.
