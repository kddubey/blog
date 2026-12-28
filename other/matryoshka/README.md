# Matryoshka experiments

Experiments inspired by the [MRL paper](https://arxiv.org/abs/2205.13147).

The notebook [`./matryoshka.ipynb`](./matryoshka.ipynb) does some gradient analysis on a
toy problem to see if the Matryoshka effect can be achieved via vector re-scaling. Looks
like the answer is no. This idea is then empirically evaluated in
[`./train.ipynb`](./train.ipynb), which confirms that re-scaling isn't sufficient. Also
see Tom Aarsen's [similar
research](https://github.com/UKPLab/sentence-transformers/pull/2593#issuecomment-2056720029).
