Comments are valuable. They give people reasons for why you coded as you did and can make it possible to understand in case of disagreement, unusual features etc. There are a few guidelines when it comes to comments in Grambank coding.

* **More is good**. Make good comments often, even if something seems obvious to you. We strive for at least 25 features having comments in each coding sheet.
* **Absence of evidence, evidence of absence**. If something is coded "?" or "0" because it is not described at all, please note "Not mentioned" in the comment. See also [our article on absence of evidence](https://github.com/grambank/grambank/wiki/Absence-of-evidence).
* **Be professional**. Remember that everyone can read your comments. 
* **Don't use "I"**. More than one person may end up editing a data point, to make it easier please stick to describing the language situation in the comments and avoid "I think that...".
* **Don't write "as above"**. The features can be reordered in the database. This means that you should not refer to other features in the comments, for example, by commenting "see above". If you have the same comment about many features, copy-paste.
* **Delete "to do", "look up" etc**. The comments in the coding sheet when submitted should be the final version as they show up in the dataset. Any notes to yourself about the work should be removed. You can make a new column for comments to yourself to make this easier. Only `Value, Source, Comment` and `Contributed_datapoint` end up in the dataset, other columns are ignored so you are free to add on extra ones (unless it's a revision).
* **Ancient languages**. If you are coding ancient languages and the source mixes analysis of corpora with reconstructions based on other languages, mark data points in the second category with "Reconstruction" in the comment field.
* **Rare coding requires comments**. Certain coding is deemed rare and requires a comment. See exactly which [here](https://github.com/grambank/grambank/wiki/Automatic-quality-checks#describe-check-of-value-and-comment). Our pygrambank sanity checks will report an error if they do not have a comment but are coded "1".

For comment guidelines when revising existing coding, go [here](https://github.com/grambank/grambank/wiki/Revising-existing-coding#basics).
