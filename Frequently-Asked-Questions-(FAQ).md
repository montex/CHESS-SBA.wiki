**How do I specify the unit of measurement?**
> It is not needed, it is assumed that the unit of measurement is implicit, and should be the same across the model.

**Can I use multilple «StateBasedAnalysis» stereotypes to evaluate multiple metrics?**
> Yes, provided that the `platform` attribute of all of them refer to the same `Package`.

**How do I know if the result did not reach the specified confidence level?**
> In case the specified confidence interval and level are not reached, the mark `(*)` is added next to the computed result.

**What if don’t want to differentiate between multiple failure modes?**
> You can just use a placeholder name for the single failure mode, like `failure`.

Do you still have doubts about CHESS-SBA? Please, [send us an email](mailto:leonardo@ic.unicamp.br?Subject=CHESS-SBA), and help us improving this page!
