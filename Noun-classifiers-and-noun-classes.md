An overview of the differences between noun classifiers and noun classes [currently in note form].

Some questions in Grambank concern noun classes and noun classifiers. For example, GB198 asks whether the numeral agrees with the gender/noun class of the noun, and GB057 asks whether there are numeral classifiers. Languages which answer 1 for either of these look similar, in that either type will have a morpheme used with the numeral that varies depending on the noun.

Japanese has numeral classifiers (Haspelmath 2018: 4). In the following example, *-biki* is a numeral classifier, and *inu* 'dog' belongs to the class of nouns that *-biki* is used with.

```
inu       san-biki
dog(BIKI) three-CLF.BIKI
‘three dogs’
```

Compare this example with the following example from Cicipu (ISO 639-3: awc, Glottolog: cici1237), where *kà-* is the noun class prefix used with numerals that modify nouns such as *kà-bárá* 'old man' (McGill 2009:285-286).

```
kà-bárá      ká-mpà   kà-yápù
NC1-old.man  AG1-this AG1-two
'These two old men'
```

# Problems distinguishing noun class markers from classifiers

These two phenomena look similar, but are described as numeral classifiers in the case of Japanese and as a gender system in the case of Cicipu, where the numeral can agree with the noun. Haspelmath (2018) expands on this point to note the following problems with the terms 'gender' and 'classifier':

1. "It has been found recently that gender and classifier systems cannot be kept apart
clearly, despite what had been thought earlier (e.g. Dixon 1986)."

2. "But we still want to talk about gender in the traditional sense (e.g. in contexts
where we discuss “aquisition of gender” (Audring 2016), or when we informally
ask whether a language has gender)."

3. "Gender systems with few classes are very prominent in European languages
and thus have unduly dominated our thinking about nominal classification
systems."

4. "Gender is typically defined through “agreement”, but this notion is itself
poorly defined, and it does not allow us to distinguish gender from classifiers."

5. "Gender is the name of a feature (like number and case), while classifier
is the name of a kind of marker."

6. "Classifiers are often said to be separate elements, whereas gender markers
are thought to be inflectional exponents, but the distinction between separate
elements and morphological exponents has been elusive (Haspelmath 2011)."

7. "The term “nominal classification” for the intended domain is odd, because there
are many other ways in which nouns are grouped into classes (e.g. different ways
of forming plurals, such as Swedish plural classes -or/-ar/-er/-n/-Ø)'"

[Note from Jakob: only 1. is really relevant to coders and users. Perhaps we can shorten the article a bit.]

# Haspelmath's solutions

Haspelmath proposes that both classifiers and noun class markers are types of 'nomifiers'. A 'nomification system' is defined as "a paradigm of grammatical markers which occur on noun-associated forms and each of which reflects a broad property of the corresponding noun other than person and number". A nomifier is a grammatical marker in such as system.  

He further suggests that, if linguists want to invoke the traditional notion of gender, a gender system can be defined as "a nomifier system with up to 20 nomifier classes (= gender classes) whose nomifiers are not restricted to occurring on numerals and possibly other adnominal modifiers, or restricted to occurring on possessors".  

Grambank in practice uses a modified version of these criteria in distinguishing gender from classifiers:

1. Coders first check whether there is a gender system. This could be described directly in a grammar as gender/noun class system, and fits with our definition of a system of nomifiers  which are not exclusively used with numerals, possessors and demonstratives.
2. If numerals/possessors/demonstratives agree with that main gender system, then there is agreement. If they have their own system of nomification, then the class markers are considered classifiers.

[Note from Jakob: instead of structuring the article in a "problem -> solution" sequence, we could start by mentioning our definition at the outset, and simply acknowledge that there's a definition problem after that, with some references. I really like the next section, it's a good idea to contrast our criteria with other criteria in the literature.]


comment from Martin Haspelmath on the numberal classifiers issue:
"This question concerns whether some cardinal numerals occur with a
marker that varies depending on the modified noun, and is not the same
as a marker of a gender system used also on noun modifiers other than
cardinal numerals or demonstratives or on predicates."

I would change that to:
"This question concerns whether some cardinal numerals occur with a
marker that varies depending on the modified noun, and is not the same
as a marker of a gender system used also on noun modifiers other than
cardinal numerals, demonstratives, possessives or on predicates."

# Other criteria

These criteria contrast with the following criteria from Aikhenvald (2006), 

**Noun classes**:

1. There is a limited, countable number of classes.

2. Each noun in the language belongs to one (or sometimes more than one) class.

3. There is always some semantic basis to the grouping of nouns into gender classes, but languages vary in how much semantic basis there is. This usually includes animacy, humanness and sex, and sometimes also shape and size.

4. Some constituent outside the noun itself must agree in gender with a noun. Agreement can be with other words in the noun phrase (adjectives, numbers, demonstratives, articles, etc.) and/or with the predicate of the clause, or an adverb.

**Noun classifiers**:

Not a fixed list, but the following points:

1. Noun classifiers categorize the noun with which they co-occur and are independent of any other element in
a noun phrase or in a clause. They are often independent words with generic semantics. Thus, in Yidiny, an Australian language, one would not generally say: ‘the girl dug up the yam’; it is more felicitous to include generics and say ‘the person girl dug up the vegetable yam’.

2. Every noun in a language does not necessarily take a noun classifier. And a noun may occur with more than one classifier.

and in particular, **numeral classifiers**:

"Numeral classifiers are morphemes that only appear next to a numeral, or a quantifier; they may categorize the referent of a noun in terms of its animacy, shape, and other inherent properties."

and **possessive classifiers**:
 
1. Relational classifiers categorize the ways in which noun referents relate to, or can be manipulated by, the possessor – whether they are to be eaten, drunk, worn, etc.

2. Possessed classifiers characterize a possessed noun itself, based on the physical properties (shape, form,
consistency, function) or animacy of its referent. 

3. Possessor classifiers characterizing the possessor in possessive constructions in terms
of animacy.

# References

Aikhenvald, A.Y. 2006. [Classifiers and noun classes: semantics.](https://www.researchgate.net/publication/304041968_Classifiers_and_Noun_Classes_Semantics/link/5d5d25f3a6fdcc55e81c4f42/download) In: Brown, Keith, (ed.) *Encyclopedia of languages and linguistics*. Elsevier, Oxford, UK, pp. 463-471

Haspelmath, Martin. 2018. [Toward a new conceptual framework for comparing gender systems and some so-called classifier systems](https://zenodo.org/record/1230569/files/handout.nomifier.systems.pdf). Talk presented at Stockholm University, Department of Linguistics on April 13, 2018.

# Previous contents of article (remove?)

The definition in (1) comes from Haspelmath: Toward a new conceptual framework for comparing
gender systems and some so-called classifier systems


to quote:
'2. Some problems with the terms “gender” and “classifier”


his solution:
'My proposed solution:
– define a new notion of nomifier
– say how gender markers and (some) classifiers are special types of nomifiers
– the whole domain is called nomification (= “nominal classification”)'

and the radical sounding suggestion of an arbitrary cut-off point such as 20:
'gender system =
a nomifier system with up to 20 nomifier classes (= gender classes) whose
nomifiers are not restricted to occurring on numerals and possibly
other adnominal modifiers, or restricted to occurring on possessors'

1. Whether the grammar describes them as classifiers or classes/genders.
2. The number of classes; < 30 is classes, > 30 is classifiers.  This is also related to whether there is a fixed number of classes; in a language with noun classes, a speaker is unlikely to be unaware of one of the noun classes, whereas not using a particular classifier may be more likely (this is linked with the number of classes/classifiers, (2)).
3. whether there are morphemes used with e.g. numbers, demonstratives or possessives that are distinct from another noun class system, e.g. for marking on adjectives or on the noun itself.

We adopt these criteria, by contrast with the criteria in Aikhenvald, because of problems identified by Haspelmath, and we use his framework of 'nomifiers' instead, of which both gender and classifiers are each instances.

'The second condition is required in order to exclude numeral classifiers from the
domain of gender markers...The third condition is required to exclude possessive classifiers from the domain of
gender markers.'

find a better cut-off than 20?
in practice i'm not sure we've used this criterion actively.
