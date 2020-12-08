## Basics

All data-points in Grambank need a source, including ?s. Sources for ? data-points are all the sources that were consulted. If in future another sources is published, we know whether it was considered for this feature or not.

Sources used in Grambank are to be formatted in the following way:

Author (and Author (and Author)) YEAR:page(s)

**Example**

`Hovdhaugen and Mosel 1992:34`

## Checks
References in Grambank are checked for if:
* The reference is found in Glottolog (hh-set) or in the [BibTeX file for Grambank](https://github.com/grambank/Grambank/blob/master/gb.bib)
* The reference in the bibliography is tagged for the same language as what the coder is using it for

## Avoiding typos
It is easy to make small typos in names and dates if you type them manually every-time. It is a good idea to make a habit of copy pasting the names from the column 'Name' on glottolog.org.

## Not in Glottolog?
If you use a source that is not already indexed in Glottolog, let the reviewer team know when you submit the sheet. If you are familiar with bibTeX, you can add an entry for the reference in [gb.bib](https://github.com/grambank/Grambank/blob/master/gb.bib). If not, include a basic APA citation for the reference in [when you submit the sheet](https://github.com/grambank/Grambank/wiki/Submitting-coding-sheets-via-pull-requests). You can read more about referencing [here](https://github.com/grambank/Grambank/wiki/Referencing-source-in-Grambank).

## Personal correspondence
If you cannot find your answer in published documents but you are able to correspondence with a speaker or expert linguist, you can use this information. Cite these sources as 'Name (p.c. YEAR)'.

## More than one author
If there is more than one author, their last names should be separated by AND. If there is a great number of authors, copy paste the list of their names as represented in the 'Name' column on glottolog.org.

## Page numbers
The page is the page number as represented inside the publication, not the page of the PDF-document you are reading. If more than one page is relevant and they are consecutive, write the fist and last with a dash in between:

`Lichtenberk 1979:81-84`

If they are not consecutive, separate by comma:

`Lichtenberk 1979:81, 97`

## Absence of feature
If you are referencing the absence of a phenomena and it is not mentioned, cite the pages where it should have been mentioned had it been present. If no such section exist, consider coding as ? instead of 0. Consult with the relevant patron if you are unsure about coding ? or not.

## More than one document with same author(s) and year?
Sometimes an author or a set of authors publish on a the same language more than once in the same year. In that case, add an underscore after the author(s) name(s) and enter one word from the title of the specific resource you are referencing. For example, Shaver published two papers in 1982 on the same language.

* Shaver Swanson, Harold. 1982. Relaciones entre proposiciones en nomatsiguenga. M.R. Wise (ed.), Conjunciones y otros nexos en tres idiomas amazónicos: 129-182. Yarinacocha: ILV-SLP-19.
* Shaver Swanson, Harold. 1982. Funciones de la partícula cara en nomatsiguenga. Serie Lingüística Peruana 19. 183-197.

In order to separate these when referencing, use `Shaver_relaciones 1982 `and `Shaver_funciones 1982`.

## More than one reference per datapoint
If you use multiple sources for one datapoint, please separate them with a semicolon *;*.

