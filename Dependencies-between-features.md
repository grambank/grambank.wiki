Dependencies are marked down between the different features of Grambank when there is a strict logical relationship between at least two features. We also use the same setup for mappings to other databases. 

When using an older version of the questionnaire where there are still logical dependencies, these mappings can be useful for coders to consult if they want to know more about a feature and how it works; it is also useful to eliminate errors and to facilitate proper analysis in analytical stages of the GlottoBank project that aim to evaluate patterns between languages. Many times consulting the dependencies of a tricky feature can give further insights into how it works (and how it doesn't work).

It is good to note that most of the dependencies in GramBank/NTS are not bidirectional, i.e. most often they only go one way (feature “a” triggers “b”, but b does not trigger “a”). It is also typically the case that not all values in a feature that trigger a dependency - exactly which value for which feature is always marked down (the value 2 in feature “a” triggers 2 in “b”, but the value 1 in “a” doesn’t effect “b” at all).

During the review process, at the meeting in Waiheke 2015 and since then, we have strived to eliminate logical dependencies. There are now no logical dependencies left (if you find any: SOUND THE ALARM). There are however older features from the NTS, Pioneer and Sahul-surveys and we keep track of dependencies involving those as well. To learn more about the background of the GramBank questionnaire, go [here](https://github.com/glottobank/Grambank/wiki/Background-of-the-GramBank-questionnaire).

To note down the dependencies we have used a simple system of parenthesis and logical symbols. Each feature is represented by its feat-ID followed by colons and the value that triggers the dependency. Here are the other symbols used.

* () = bracketing information
* and = and (all feature values need to be met)
* or = or (inclusive or, aka "and/or")
* -> = implies that
* : = follows feature number and indicates the value of that feature that is involved in the dependency.

That means that this

(83:0 and 84:0) - > 85:0

Is read like this: if there is a value 0 in feature 83 and a value 0 in feature 84 then that implies that feature 85 necessarily has the value 0.

Each dependency statement is directed, meaning that from the example above we _cannot_ assume that the following is true 85:0 -> (83:0 and 84:0).

Furthermore, each value of each feature needs to be specified if they are dependent. Again, from the example above we _cannot_ assume the following to be true: (83:1 and 84:1) - > 85:1

If both directions are dependent directly, and all values, we're dealing with two (or more) entirely identical features.

Please note that we only write down dependencies between features that exist in the GramBank questionnaire, or in the previous surveys. For example, we have two features asking about the existence of prepositions and postpositions respectively, but we have no feature on the existence of adpositions in general. So, even if the features concerning pre- and postpositions are dependent on the determination that the language has adpositions at all, this does not create a dependency because the overall existence of adpositions is not a feature in any of our surveys.

When mapping to other datasets, the featid also includes the necessary abbreviations for the dataset.

[ARGEX5-1:1](http://sails.clld.org/parameters/ARGEX5-1#5/1.746/289.565) -> [GB070:1](http://grambank.clld.org/parameters/GB070)

There can be more complex relationships, for example

(GB022:1 or GB023:1 or GB172:1 or GB186:1) -> GB020:1

The above examples were all of inclusive or (aka "and/or"), here's a complex relationship of "and", i.e. all values need to be present for the trigger to happen.

(GB030:1 and GB050:0 and GB197:0 And GB196:0) -> GB55:1.

When writing more than one dependency relationship, separate them with commas like so:

45:0 -> (205:na and 206:na), (205:1 or 206:1) -> 45:1

To see more examples of mappings, go [here](https://github.com/glottobank/Dependencies-and-mappings-in-cross-linguistic-databases-of-structural-features/tree/master/mappings).

When writing down dependencies, please remember:
* specify both directions if they're both logically relevant, i.e XX001:1 ->XX002:1 and XX002:1 -> XX001:1
* specify all values of a feature that are dependent, i.e. both  XX001:1 ->XX002:1 and  XX001:0 ->XX002:0
* "or" is inclusive or ("and/or")
* "and" means all withing the scope values need to be met


You can find mappings of dependencies between different cross-linguistic datasets [here](https://github.com/glottobank/Dependencies-and-mappings-in-cross-linguistic-databases-of-structural-features).