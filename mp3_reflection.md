# MP3 Reflection

## Grounding & abstention
### Where did your assistant abstain correctly? Did it ever answer something it shouldn't have (or refuse something it could have answered)? What threshold did you settle on, and why?

In the evaluation, the assistant correctly abstained on all three questions that were outside the corpus, including the questions about Moriarty. It did not answer those unsupported questions. However, it also abstained on four of the ten answerable questions, even though each retrieved the expected source. The configured retrieval threshold is 0.30; I kept it as the starting point because it allowed the out-of-corpus questions to abstain, but the answerable false-abstentions show that retrieval scores and the threshold need further inspection before choosing a better value.

## Citations
### Did the model ever cite a chunk that didn't support the claim, or invent a marker? What did `validate_citations` catch?

The evaluation counted six of the ten answerable responses as grounded and cited, and the other four abstained without citations. The offline checks confirmed that `validate_citations` accepts markers that refer to retrieved chunks and flags an out-of-range marker such as `[3]` when only two chunks were provided. It only validates the marker's number, though; it does not determine whether the cited chunk semantically supports the claim. So these results do not prove that every citation supports its claim.

## Reading your eval table
### What do your four numbers say? Which is weakest, and what would you change?

The retrieval hit rate of 1.0 means all ten answerable questions retrieved the expected source. The grounded-and-cited rate of 0.6 means six of those ten received a non-abstaining answer with a valid citation to the expected source. Abstention accuracy of 1.0 means all three should-abstain questions were refused, and hallucination rate of 0.0 means none of those three received an answer. The weakest metric is grounded-and-cited rate.

I would inspect the top retrieval scores and each response to distinguish threshold-triggered abstentions from model-generated abstentions, then adjust retrieval or the
answer prompt based on that evidence.

## One surprise
Something from the build that genuinely surprised you.

I was surprised that a perfect retrieval hit rate did not mean the assistant answered every question well: four of the ten answerable questions still ended in abstention. The evaluation separates finding the right document from producing a grounded, cited answer, which made that gap visible.