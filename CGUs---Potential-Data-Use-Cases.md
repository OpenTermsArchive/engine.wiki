Here are some potential uses for CGUs data

## Readability Analysis

See, e.g., [this paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3313837)

Time of implementation: ⭐ ▶️ The tool in the [CGUs-stats](https://github.com/ambanum/CGUs-stats) repo already allows you to compute [`Flesch reading ease` and `Flesch–Kincaid grade level` metrics](https://en.wikipedia.org/wiki/Flesch%E2%80%93Kincaid_readability_tests).


💡 : track how these 2 measures change when an update to a CGU is made

## Documents Embedding Analysis

See [this article](https://towardsdatascience.com/document-embedding-techniques-fed3e7a6a25d) for a primer on the topic.

Time of implementation: ⭐ ⭐ ▶️ Some models such as [`doc2vec`](https://radimrehurek.com/gensim/models/doc2vec.html) have python implementations that are easy to integrate to our repo. Plotting/representing these embeddings is a little bit more involved but still relatively simple.


💡 : Projecting CGUs documents into 2-dimensional embedding could allow us to produce "maps" of CGUs — grouping service providers together by proximity and making interesting comparisons. For example, are Facebook CGUs semantically closer to Instagram's CGUs than to Twitter's?

## Correlate CGUs changes over time

Time of implementation: ❓ ▶️  This would be much more exploratory.

💡 : do certain service providers tend to perform the same kind of updates at the same time ? can we correlate some changes with some well-identified exogenous events (e.g. Covid crisis, a new legislation, etc.) and measure the average time it takes each service provider to perform a CGU update in response to these events ?