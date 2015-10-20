The purpose of this part of the wiki is to explain the reasoning behind certain design decisions taken during the development of NALA.

### tmVar Labeling scheme

The tmVar tool in their [paper](http://bioinformatics.oxfordjournals.org/content/early/2013/04/04/bioinformatics.btt156.full.pdf) describe a labeling scheme consisting of 11 labels. These labels are more granular than the standard BIO (begin, inside, outside) scheme, or even BIEO scheme and according to their findings perform better. Therefore we decided to replicate their labeling scheme in NALA.

However, in the source code provide on the official tmVar page, the code related to figuring out the labels does not exist. Not only that, but tmVar's authors do not provide any code for training, nor their original models. Their source code can be only used to basically see the feature extraction and post-processing steps. Additionally in the paper, the labels are not precisely described in terms of pseudo code for example.

Therefore in order to replicate their labeling scheme we used some of tmVar's regular expressions for the feature extraction part, as well as some common sense and what little information we can gather from the paper. With that we could recreate closely, but not exactly 10/11 labels. One of the labels ('D') we decided to omit. See [comment](https://github.com/carstenuhlig/thesis-alex-carsten/issues/21#issuecomment-119178358) for details on the reasoning behind that.

### Merging strategies
To merge the annotation of several annotators for the IDP4 corpus we investigated several merging strategies and measured their performance. 
```
The scheme for merging is:
    1. Start with the annotation from the first annotator
    2. Merge the annotations of the next one, one by one

    There are several available strategies for merging:
    1. Union or intersection
    2. Shortest entity, longest entity or priority

Where the general merging strategy, can be:
        * intersection: only merge overlapping entities
        * union: add the non-overlapping entities as well

And the merging strategy for entities when they are overlapping, can be:
        * longest: takes the longest overlapping entity
        * shortest: takes the shortest overlapping entity
        * priority: take the entity from the annotator with higher priority in the following order:
           * abojchevski, Ectelion, sanjeevkrn, Shpendi
           * Ectelion, abojchevski, sanjeevkrn, Shpendi
```
We investigated combinations of these strategies and report the detailed performance in: [merge_strategies.xlsx](https://github.com/carstenuhlig/thesis-alex-carsten/files/16694/merge_strategies.xlsx)

The general conclusions are:
* Exact Matches: intersection is performing better than union (*0.7697* vs. *0.7364*)
* Exact Matches: intersection with priority (Ectelion first) gives the best performance  (*0.7964*)
* Overlapping Matches: the merging difference are smaller here
 * More work should go into post-processing or new features that can detect the edges of matches better
