
### Goal

of this notebook is to perform (very) exploratory lookup into whether proxy PMI approach can work for question answering task.

### Results

results are not conclusive.

### Setup

I prepared a setup of Gemma 3 270M (proxy model) and Gemini 2.5. Flash (closed source model).
I prepared a dataset of 30 queries with answers from NQ Open (BeIR 2.68M version - I didn't choose the bigger w100 so as to be able to run it locally).
PMI is computed on a proxy model which is provided a context followed by a query (template) and then plotted alongside binary accuracy of the closed model.

Definitions:

* Proxy model - Gemma 3 270M
* Closed-Source Model - Gemini 2.5 Flash. Please provide API key which is freely obtainable from Google studio.
* Dataset - 30 queries from NQ Open which are in BeIR's NQ benchmark.
* Context - 30 sections, might contain 0 or multiple relevant sections. Retrieval is done using BM25 on the BeIR's NQ version with 2.68M. I've decided on it as it was smaller than w100 so it is easier to run it on a local machine.

### References

T. Liu, J. Qi, P. He, A. Bisazza, M. Sachan, and R. Cotterell, “Pointwise mutual information as a
performance gauge for retrieval-augmented generation,” in Proceedings of the 2025 Conference of
the North American Chapter of the Association for Computational Linguistics: Human Language
Technologies (NAACL), Association for Computational Linguistics, 2025.

N. Thakur, N. Reimers, A. R¨uckl´e, A. Srivastava, and I. Gurevych, “BEIR: A heterogeneous bench-
mark for zero-shot evaluation of information retrieval models,” in Proceedings of the Neural Infor-
mation Processing Systems (NeurIPS) Datasets and Benchmarks Track, vol. 1, 2021.

T. Kwiatkowski et al., “Natural questions: A benchmark for question answering research,” Trans-
actions of the Association for Computational Linguistics, vol. 7, pp. 452–466, 2019.
