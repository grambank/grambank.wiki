We aim to have no significant dependencies in our database such that one feature by necessity predicts the value of another. When the questionnaire was created, it was based on the questionnaires from the [Sahul, Pioneers, Nijmegen Typological Survey and the World Atlas of Language Structures](https://github.com/grambank/grambank/wiki/Background-of-the-Grambank-questionnaire). From a set of 400+ features from these other surveys, we narrowed it down to 195 and dissolved dependencies along the way.

# Known dependencies in the Grambank questionnaire
There exists a dependency between a set of four features concerning articles in our dataset.

* GB020 [Are there definite or specific articles?](https://github.com/grambank/Grambank/wiki/GB020)
* GB021 [Do indefinite nominals commonly have indefinite articles?](https://github.com/grambank/Grambank/wiki/GB021)
* GB022 [Are there prenominal articles?](https://github.com/grambank/Grambank/wiki/GB022)
* GB023 [Are there postnominal articles?](https://github.com/grambank/Grambank/wiki/GB023)

It is possible that a 1 in either GB022 or GB023 (or both) necessarily predicts a 1 in at least one of GB020 or GB021: if there are prenominal or postnominal articles, then there are also definite or indefinite articles. This depends on our understanding of 'indefinite article' (non-specific articles included). GB021 does not ask if there are indefinite articles of any kind, but if it an indefinite article is commonly used. Some grammar writes would not describe a marker as an indefinite article if it is not commonly used with indefinite nominals, but sometimes markers such as *any* or *some* are subsumed under the label.

In practice, there are virtually no articles which aren't either definite, specific, indefinite or non-specific and therefore these features are dependent on each other.

# Dependencies in inactive features
The Grambank dataset also contains old inactive features from these other surveys, and we keep track of dependencies there. To learn more about the background of the Grambank questionnaire, go [here](https://github.com/grambank/Grambank/wiki/Background-of-the-GramBank-questionnaire).

To note down the dependencies we have used a simple system of parenthesis and logical symbols. Each feature is represented by its feat-ID followed by colons and the value that triggers the dependency. Here are the other symbols used.

* () = bracketing information
* and = and (all feature values need to be met)
* or = or (inclusive or, i.e. 'and/or')
* -> = implies that
* : = follows feature number and indicates the value of that feature that is involved in the dependency.

That means that this

(83:0 and 84:0) - > 85:0

Is read like this: if there is a value 0 in feature 83 and a value 0 in feature 84 then that implies that feature 85 necessarily has the value 0.

Each dependency statement is directed, meaning that from the example above we _cannot_ assume that the following is true 85:0 -> (83:0 and 84:0).

Furthermore, each value of each feature needs to be specified if they are dependent. Again, from the example above we _cannot_ assume the following to be true: (83:1 and 84:1) - > 85:1

If both directions are dependent directly, and all values, we're dealing with two (or more) entirely identical features.

Note that we only write down dependencies between features that exist in the GramBank questionnaire, or in the previous surveys. For example, we have two features asking about the existence of prepositions and postpositions respectively, but we have no feature on the existence of adpositions in general. So, even if the features concerning pre- and postpositions are dependent on the determination that the language has adpositions at all, this does not create a dependency because the overall existence of adpositions is not a feature in any of our surveys.

When mapping to other datasets, the featid also includes the necessary abbreviations for the dataset.

[ARGEX5-1:1](http://sails.clld.org/parameters/ARGEX5-1#5/1.746/289.565) -> [GB070:1](http://grambank.clld.org/parameters/GB070)

There can be more complex relationships, for example

(GB022:1 or GB023:1 or GB172:1 or GB186:1) -> GB020:1

The above examples were all of inclusive or (i.e. 'and/or'). Here's a complex relationship of 'and', i.e. all values need to be present for the trigger to happen.

(GB030:1 and GB050:0 and GB197:0 And GB196:0) -> GB55:1.

When writing more than one dependency relationship, separate them with commas like so:

45:0 -> (205:na and 206:na), (205:1 or 206:1) -> 45:1

To see more examples of mappings, go [here](https://github.com/glottobank/Dependencies-and-mappings-in-cross-linguistic-databases-of-structural-features/tree/master/mappings).

When writing down dependencies, please remember:
* specify both directions if they're both logically relevant, i.e XX001:1 ->XX002:1 and XX002:1 -> XX001:1
* specify all values of a feature that are dependent, i.e. both  XX001:1 ->XX002:1 and  XX001:0 ->XX002:0
* 'or' is inclusive or ('and/or')
* 'and' means all withing the scope values need to be met

You can find mappings of dependencies between different cross-linguistic datasets [here](https://github.com/glottobank/Dependencies-and-mappings-in-cross-linguistic-databases-of-structural-features).
