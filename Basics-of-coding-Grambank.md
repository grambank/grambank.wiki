# **General workflow**
This is the general workflow for coding languages. Please see [this page](https://github.com/grambank/grambank/wiki/Revising-existing-coding) for revisions.

1. Pick/get assigned a language (see list [here](
https://docs.google.com/spreadsheets/d/1cCz3JmiMdLzuINffxjdkPeGy0RjUCOI1inwfwlo23Dk/edit?usp=sharing))
2. [download blank coding sheet](https://github.com/grambank/grambank/blob/master/docs/Grambank_most_updated_sheet.tsv)
3. name the file '[your acronym](https://github.com/glottobank/Grambank/blob/master/CONTRIBUTORS.md) + underscore + glottocode + .tsv'. 
4. Finding references to consult. Search the glottocode on Glottolog.org. You are also free to explore other resources outside of Glottolog such as your university library or other repositories online. Use the most extensive and most recent descriptions available. Note that they **must** describe the precise languoid you are coding.*
5. Getting access to references. You can use gramfinder, interlibrary loans etc to find resources. Hedvig can also help track down resources which you cannot access on your own, for example by emailing authors. You are also welcome to correspond with language experts regarding specific datapoints ([see guidelines here](https://github.com/grambank/grambank/wiki/Interacting-with-experts)).
6. Start coding (**strongly** recommended to use LibreOffice instead of excel)
7. Read [the feature descriptions here on this wiki](https://github.com/grambank/grambank/wiki/List-of-all-features), keep in contact with your node and/or the rest of the community and don't be afraid to ask questions
8. Only fill in one value per row, always fill in source (Author year:pages, [guidelines here](https://github.com/grambank/grambank/wiki/Referencing-source-in-Grambank)) and remember that everyone can read your comments and that they may be reordered (i.e. you can't write "as above"). Make sure the sheet is saved with tab as field delimiter and " as text delimiter.
9. When encountering problems: solve them like [this](https://github.com/grambank/Grambank/wiki/Encountering-coding-problems-and-solving-them)
10. [submit finished coding](https://github.com/grambank/Grambank/wiki/Submitting-coding-sheets-via-Pull-Requests-(PR))

### Referencing correctly content-wise
The source you are using should describe the language you are coding. You should not use inference from statements about the language family at large or inference from other related languages. You can use implicit information from an extensive resource ([see article on absence of evidence](https://github.com/grambank/grambank/wiki/Absence-of-evidence)), but you should not make inferences from statements about other languages. 

Our coding will be used in the analysis of these languages. If we use inference in this manner we distort the data by introducing too much similarity where it may not be warranted.

All datapoints filled in must have a reference, including question marks.

## Introduction 
Grambank contains information on structural features, i.e. morphosyntax. Grambank contains 195 features, 189 of which are binary and 6 which are multi-valued. The binary features are phrased as yes/no-questions. For example:

| feature number| feature question  |
| -------------| -----|
| GB74    | Are there prepositions?| 
| GB196      | Is there a male/female distinction in 2nd person independent pronouns?    | 

For each language we fill in one value per feature. For binary questions the value **1** means 'yes' and the value **0** means 'no'. The possible values available for each feature are referred to as the 'value set'. You also have the option of filling in **?** when there is available information, but it is unclear what the coding should be, or if there is no information at all.

Many of the questions have to do with the existence of a certain function and/or function-form mapping (such as 74). In these cases a 0 indicates an absence. It can often be hard to clearly confirm an absence when reading linguistic descriptions; that a category is not mentioned doesn’t always mean that it is not there. Absence of evidence is not the same as evidence of absence. It might be that the author didn't investigate it or didn’t think it important to mention. Since negative evidence can be hard to obtain we will address negative responses and uncertainty in further detail [here](https://github.com/grambank/Grambank/wiki/Absence-of-evidence).

For each language three columns need to be filled out: Value, Source, and Comment. The top row contains information about the columns. Here is an example of a coding of Wolof for feature GB74 (Are there prepositions?).

| feature number| feature question  | Value  | Source | Comment|
| -------------| -----|-----|-----|-----
| GB74    | Are there prepositions?| 1  |Sauvageot 1965 Description synchronique d'un dialecte wolof: le parler du Dyolof: 186| |

The source column can only be filled in with values that are valid for the feature. For binary features, that means only **0**, **1** or **?**. For the multistate features, **2**, **3** and **4** are also possible. Only one value is allowed. '1?', for example is not a valid code.

The source column should contain information on the source consulted, preferably complete with page numbers. If you use a source that is not already indexed in Glottolog, let the reviewer team know when you submit the sheet. If you are familiar with bibTeX, you can add an entry for the reference in [gb.bib](https://github.com/grambank/Grambank/blob/master/gb.bib). If not, include a basic APA citation for the reference in [when you submit the sheet](https://github.com/grambank/Grambank/wiki/Submitting-coding-sheets-via-Pull-Requests-(PR)). You can read more about referencing [here](https://github.com/grambank/Grambank/wiki/Referencing-source-in-Grambank).

The Grambank feature set covers a wide range of topics, including argument marking (flagging and indexing, alignment and inverse marking), number, gender/noun classes, attributive and predicative possession, counting, TAME, negation, derivation and valency change, predication, interrogation, comparison, relativization, verb classification and word order. Each feature has a unique ID. These numbers identify the order in which features were added and are not ideal for using to sort by if you want to get a thematic order. If you want a a thematic order, please see the file with "Jakob's categories" in [this folder](https://github.com/grambank/Grambank/tree/master/For_coders).

This wiki contains more details on each of the features, search for the feature number in the menu to the right. If questions still persists, consult [this procedure](https://github.com/grambank/Grambank/wiki/Encountering-coding-problems-and-solving-them).

**See also**
* [Responsibilities for parties involved in GramBank](https://github.com/grambank/Grambank/wiki/Responsibilities-for-parties-involved-in-GramBank)
* [Referencing source in Grambank](https://github.com/grambank/Grambank/wiki/Referencing-source-in-Grambank)
* [Revising coding/coding up](https://github.com/grambank/grambank/wiki/Revising-existing-coding)
* [Encountering coding problems and solving them](https://github.com/grambank/Grambank/wiki/Encountering-coding-problems-and-solving-them)
* [Coding strategies, hints and suggestions](https://github.com/grambank/Grambank/wiki/Coding-strategies,-hints-and-suggestions)
* [Absence of evidence](https://github.com/grambank/Grambank/wiki/Absence-of-evidence)
* [Some preliminaries on typology in general as it relates to Grambank](https://github.com/grambank/Grambank/wiki/Some-preliminaries-on-typology-in-general-as-it-relates-to-GramBank)
* [Background of the Grambank questionnaire](https://github.com/grambank/Grambank/wiki/Background-of-the-GramBank-questionnaire)
* [Dependencies between features](https://github.com/grambank/Grambank/wiki/Dependencies-between-features)
* [Recurrent phrasings and concepts](https://github.com/grambank/Grambank/wiki/Recurrent-phrasings-and-concepts)
* [Language internal variation](https://github.com/grambank/Grambank/wiki/Language-internal-variation)
* [How we learn about the languages' structure so that we might code](https://github.com/grambank/Grambank/wiki/How-we-learn-about-the-languages%E2%80%99-structure-so-that-we-might-code)
* [Interacting with experts](https://github.com/grambank/Grambank/wiki/Interacting-with-experts)
