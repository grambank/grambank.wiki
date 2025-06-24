_**This article is currently under construction.**_

# Introduction
In our paper "Grambank reveals the importance of genealogical constraints on linguistic diversity and highlights the impact of language loss" from 2023, we analysed features of Grambank and also constructed and then analysed a set of metrics derived from Grambank features. These metrics are:

1) Word order 
2) Locus of marking 
3) Fusion
4) Flexivity
5) Noun class/gender
6) Informativity

Each of the above metrics (save informativity) was calculated by assigning values (0, 0.5, and 1) to each Grambank feature that expresses information about the phenomenon captured by that metric, according to the extent to which the feature is consistent or inconsistent with the typological phenomenon. These values can then be used to derive a score for any given language given their Grambank coding. Of special note is treatment of missing data, as this can impact the scores significantly.

These metrics have later been used in other publications and have been of interest to other researchers. In order to facilitate the understanding of these and their usage, this wiki article outlines more details.

## Origins
These metrics were originally conceived of in order to interpret the Principal Components of the overall Grambank dataset. We noticed that the first three principal components showed some patterns with regards to what features were loading onto which dimension. In order to evaluate this statistically, as opposed to only relying on interpretation of loadings, we constructed a set of metrics that commonly occur in theoretical linguistics. We then compared these metrics to the Principal Components and were able to show that PC1 correlates highly with Fusion and PC2 with Noun class/gender. PC3 did not show a strong significant correlation with any of the metrics. This work was primarily done by Hannah Haynie and Hedvig Skirgård, based on literature from grammatical typology and theoretical linguistics.

<img width="769" alt="Screenshot 2025-06-24 at 13 47 29" src="https://github.com/user-attachments/assets/ec771665-22b3-4a32-8d05-a0bdb5543f94" />

Figure S16 from Skirgård et al (2023).

# Word order
The metric expresses the degree to which a language uses structures hypothesised to correlate with proposed verb-initial word order patterns (Greenberg 1963; Dryer 1992), given their grambank coding. Each Grambank feature receives a value of 0 or 1, see table below, which is then used to calculate the score for each language.

|ID	|	Name	|	Word_Order	|
|--	|--	|	--	|
|GB022	|	Are there prenominal articles?	|	0	|
|GB023	|	Are there postnominal articles?	|	1	|
|GB024a*	|	Is the order of the numeral and noun Num-N?	|	0	|
|GB024b*	|	Is the order of the numeral and noun N-Num?	|	1	|
|GB025a*	|	Is the order of the adnominal demonstrative and noun Dem-N?	|	0	|
|GB025b*	|	Is the order of the adnominal demonstrative and noun N-Dem?	|	1	|
|GB065a*	|	Is the pragmatically unmarked order of adnominal possessor noun and possessed noun PSR-PSD?	|	0	|
|GB065b*	|	Is the pragmatically unmarked order of adnominal possessor noun and possessed noun PSD-PSR?	|	1	|
|GB074	|	Are there prepositions?	|	1	|
|GB075	|	Are there postpositions?	|	0	|
|GB131	|	Is a pragmatically unmarked constituent order verb-initial for transitive clauses?	|	1	|
|GB133	|	Is a pragmatically unmarked constituent order verb-final for transitive clauses?	|	0	|
|GB193a*	|	Is the order of the adnominal property word (ANM) and noun ANM-N?	|	0	|
|GB193b*	|	Is the order of the adnominal property word (ANM) and noun N-ANM?	|	1	|
|GB203a*	|	Is the order of the adnominal collective universal quantifier (UQ) and noun UQ-N?	|	0	|
|GB203b*	|	Is the order of the adnominal collective universal quantifier (UQ) and noun N-UQ?	|	1	|
|GB262	|	Is there a clause-initial polar interrogative particle?	|	1	|
|GB327	|	Can the relative clause follow the noun?	|	1	|
|GB328	|	Can the relative clause precede the noun?	|	0	|
|GB421	|	Is there a preposed complementizer in complements of verbs of thinking and/or knowing?	|	1	|
|GB422	|	Is there a postposed complementizer in complements of verbs of thinking and/or knowing?	|	0	|
Table 1: Grambank features making up the word order metric.
* See section "Multistate and binarised features".


## Multistate and binarised features
Grambank version 1 contains a set of multistate features (e.g. [GB024 What is the order of numeral and noun in the NP?](https://github.com/grambank/grambank/wiki/GB024)). These are all related to word order and for the computation of the word order metric based on Grambank version 1, we binarised these out such that a value of 1 gives a word order score of 0 and 2 gives 1. A value of 3 for the multistate gives a 1. In Grambank version 2 and further releases, we include coding of languages where the coders coded the binarised version of the feature directly. Therefore, Grambank version 2+ contain both the multistate and binarised version of these features. You can read more about [binarising of multistate features in Grambank here](https://github.com/grambank/grambank/wiki/Binarised-features) and you can use [the R-package rgrambank](https://github.com/HedvigS/rgrambank/blob/main/README.md#functions) to compute this all for you correctly and speedily for both version 1 and further versions.

# Locus of marking
The degree to which a language mainly features head or dependent marking, as described by Nichols (1986). Specifically, the feature-wise metric values reflect consistency with proposed head marking patterns.

|	ID	|	Name	|	Locus_of_Marking	|
|--	|--	|	--	|
|	GB042	|	Is there productive overt morphological singular marking on nouns?	|	1	|
|	GB043	|	Is there productive morphological dual marking on nouns?	|	1	|
|	GB044	|	Is there productive morphological plural marking on nouns?	|	1	|
|	GB070	|	Are there morphological cases for non-pronominal core arguments (i.e. S/A/P)?	|	0	|
|	GB071	|	Are there morphological cases for pronominal core arguments (i.e. S/A/P)?	|	0	|
|	GB072	|	Are there morphological cases for oblique non-pronominal NPs (i.e. not S/A/P)?	|	0	|
|	GB073	|	Are there morphological cases for independent oblique personal pronominal arguments (i.e. not S/A/P)?	|	0	|
|	GB089	|	Can the S argument be indexed by a suffix/enclitic on the verb in the simple main clause?	|	1	|
|	GB090	|	Can the S argument be indexed by a prefix/proclitic on the verb in the simple main clause?	|	1	|
|	GB091	|	Can the A argument be indexed by a suffix/enclitic on the verb in the simple main clause?	|	1	|
|	GB092	|	Can the A argument be indexed by a prefix/proclitic on the verb in the simple main clause?	|	1	|
|	GB093	|	Can the P argument be indexed by a suffix/enclitic on the verb in the simple main clause?	|	1	|
|	GB094	|	Can the P argument be indexed by a prefix/proclitic on the verb in the simple main clause?	|	1	|
|	GB099	|	Can verb stems alter according to the person of a core participant?	|	1	|
|	GB109	|	Is there verb suppletion for participant number?	|	1	|
|	GB114	|	Is there a phonologically bound reflexive marker on the verb?	|	1	|
|	GB115	|	Is there a phonologically bound reciprocal marker on the verb?	|	1	|
|	GB165	|	Is there productive morphological trial marking on nouns?	|	1	|
|	GB166	|	Is there productive morphological paucal marking on nouns?	|	1	|
|	GB170	|	Can an adnominal property word agree with the noun in gender/noun class?	|	0	|
|	GB171	|	Can an adnominal demonstrative agree with the noun in gender/noun class?	|	0	|
|	GB172	|	Can an article agree with the noun in gender/noun class?	|	0	|
|	GB177	|	Can the verb carry a marker of animacy of argument, unrelated to any gender/noun class of the argument visible in the NP domain?	|	1	|
|	GB184	|	Can an adnominal property word agree with the noun in number?	|	0	|
|	GB185	|	Can an adnominal demonstrative agree with the noun in number?	|	0	|
|	GB186	|	Can an article agree with the noun in number?	|	0	|
|	GB198	|	Can an adnominal numeral agree with the noun in gender/noun class?	|	0	|
|	GB408	|	Is there any accusative alignment of flagging?	|	0	|
|	GB409	|	Is there any ergative alignment of flagging?	|	0	|
|	GB410	|	Is there any neutral alignment of flagging?	|	0	|
|	GB430	|	Can adnominal possession be marked by a prefix on the possessor?	|	0	|
|	GB431	|	Can adnominal possession be marked by a prefix on the possessed noun?	|	1	|
|	GB432	|	Can adnominal possession be marked by a suffix on the possessor?	|	0	|
|	GB433	|	Can adnominal possession be marked by a suffix on the possessed noun?	|	1	|
Table 1: Grambank features making up the locus of marking metric.

# Fusion
The degree to which a language encodes meanings and functions with bound morphology as opposed to phonologically free-standing markers ([41](https://www.science.org/doi/10.1126/sciadv.adg6175#core-collateral-R41))].

## Variation in calculation

# Flexivity

degree of allomorphic variation ([41](https://www.science.org/doi/10.1126/sciadv.adg6175#core-collateral-R41))].

# Noun class/gender 

# Informativity



References:

Skirgård, Hedvig, Hannah J. Haynie, Damián E. Blasi, Harald Hammarström, Jeremy Collins, Jay J. Latarche, Jakob Lesage, Tobias Weber, Alena Witzlack-Makarevich, Sam Passmore, Angela Chira, Luke Maurits, Russell Dinnage, Michael Dunn, Ger Reesink, Ruth Singer, Claire Bowern, Patience Epps, Jane Hill, Outi Vesakoski, Martine Robbeets, Noor Karolin Abbas, Daniel Auer, Nancy A. Bakker, Giulia Barbos, Robert D. Borges, Swintha Danielsen, Luise Dorenbusch, Ella Dorn, John Elliott, Giada Falcone, Jana Fischer, Yustinus Ghanggo Ate, Hannah Gibson, Hans-Philipp Göbel, Jemima A. Goodall, Victoria Gruner, Andrew Harvey, Rebekah Hayes, Leonard Heer, Roberto E. Herrera Miranda, Nataliia Hübler, Biu Huntington-Rainey, Jessica K. Ivani, Marilen Johns, Erika Just, Eri Kashima, Carolina Kipf, Janina V. Klingenberg, Nikita König, Aikaterina Koti, Richard G. A. Kowalik, Olga Krasnoukhova, Nora L.M. Lindvall, Mandy Lorenzen, Hannah Lutzenberger, Tônia R.A. Martins, Celia Mata German, Suzanne van der Meer, Jaime Montoya Samamé, Michael Müller, Saliha Muradoglu, Kelsey Neely, Johanna Nickel, Miina Norvik, Cheryl Akinyi Oluoch, Jesse Peacock, India O.C. Pearey, Naomi Peck, Stephanie Petit, Sören Pieper, Mariana Poblete, Daniel Prestipino, Linda Raabe, Amna Raja, Janis Reimringer, Sydney C. Rey, Julia Rizaew, Eloisa Ruppert, Kim K. Salmon, Jill Sammet, Rhiannon Schembri, Lars Schlabbach, Frederick W.P. Schmidt, Amalia Skilton, Wikaliler Daniel Smith, Hilário de Sousa, Kristin Sverredal, Daniel Valle, Javier Vera, Judith Voß, Tim Witte, Henry Wu, Stephanie Yam, Jingting Ye 葉婧婷, Maisie Yong, Tessa Yuditha, Roberto Zariquiey, Robert Forkel, Nicholas Evans, Stephen C. Levinson, Martin Haspelmath, Simon J. Greenhill, Quentin D. Atkinson & Russell D. Gray (2023) Grambank reveals the importance of genealogical constraints on linguistic diversity and highlights the impact of language loss. Science Advances, 9(16), eadg6175. https://www.science.org/doi/10.1126/sciadv.adg6175



# References
* Skirgård, Hedvig, Hannah J. Haynie, Damián E. Blasi, Harald Hammarström, Jeremy Collins, Jay J. Latarche, Jakob Lesage, Tobias Weber, Alena Witzlack-Makarevich, Sam Passmore, Angela Chira, Luke Maurits, Russell Dinnage, Michael Dunn, Ger Reesink, Ruth Singer, Claire Bowern, Patience Epps, Jane Hill, Outi Vesakoski, Martine Robbeets, Noor Karolin Abbas, Daniel Auer, Nancy A. Bakker, Giulia Barbos, Robert D. Borges, Swintha Danielsen, Luise Dorenbusch, Ella Dorn, John Elliott, Giada Falcone, Jana Fischer, Yustinus Ghanggo Ate, Hannah Gibson, Hans-Philipp Göbel, Jemima A. Goodall, Victoria Gruner, Andrew Harvey, Rebekah Hayes, Leonard Heer, Roberto E. Herrera Miranda, Nataliia Hübler, Biu Huntington-Rainey, Jessica K. Ivani, Marilen Johns, Erika Just, Eri Kashima, Carolina Kipf, Janina V. Klingenberg, Nikita König, Aikaterina Koti, Richard G. A. Kowalik, Olga Krasnoukhova, Nora L.M. Lindvall, Mandy Lorenzen, Hannah Lutzenberger, Tônia R.A. Martins, Celia Mata German, Suzanne van der Meer, Jaime Montoya Samamé, Michael Müller, Saliha Muradoglu, Kelsey Neely, Johanna Nickel, Miina Norvik, Cheryl Akinyi Oluoch, Jesse Peacock, India O.C. Pearey, Naomi Peck, Stephanie Petit, Sören Pieper, Mariana Poblete, Daniel Prestipino, Linda Raabe, Amna Raja, Janis Reimringer, Sydney C. Rey, Julia Rizaew, Eloisa Ruppert, Kim K. Salmon, Jill Sammet, Rhiannon Schembri, Lars Schlabbach, Frederick W.P. Schmidt, Amalia Skilton, Wikaliler Daniel Smith, Hilário de Sousa, Kristin Sverredal, Daniel Valle, Javier Vera, Judith Voß, Tim Witte, Henry Wu, Stephanie Yam, Jingting Ye 葉婧婷, Maisie Yong, Tessa Yuditha, Roberto Zariquiey, Robert Forkel, Nicholas Evans, Stephen C. Levinson, Martin Haspelmath, Simon J. Greenhill, Quentin D. Atkinson & Russell D. Gray (2023) Grambank reveals the importance of genealogical constraints on linguistic diversity and highlights the impact of language loss. Science Advances, 9(16), eadg6175. https://www.science.org/doi/10.1126/sciadv.adg6175

* Greenberg, J. H. (1963) Some universals of grammar with particular reference to the order of meaningful elements, in Universals of Language, J. H. Greenberg, Ed. MIT Press, pp. 73–113.

* Dryer, M. S. (1992). The Greenbergian word order correlations. Language, 68(1), 81-138.

* Nichols, J. (1986). Head-marking and dependent-marking grammar. Language, 62(1), 56-119.