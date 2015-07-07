The purpose of this part of the wiki is to explain the reasoning behind certain design decisions taken during the development of NALA.

### tmVar Labeling scheme

The tmVar tool in their [paper](http://bioinformatics.oxfordjournals.org/content/early/2013/04/04/bioinformatics.btt156.full.pdf) describe a labeling scheme consisting of 11 labels. These labels are more granular than the standard BIO (begin, inside, outside) scheme, or even BIEO scheme and according to their findings perform better. Therefore we decided to replicate their labeling scheme in NALA.

However, in the source code provide on the official tmVar page, the code related to figuring out the labels does not exist. Not only that, but tmVar's authors do not provide any code for training, nor their original models. Their source code can be only used to basically see the feature extraction and post-processing steps. Additionally in the paper, the labels are not precisely described in terms of pseudo code for example.

Therefore in order to replicate their labeling scheme we used some of tmVar's regular expressions for the feature extraction part, as well as some common sense and what little information we can gather from the paper. With that we could recreate closely, but not exactly 10/11 labels. One of the labels ('D') we decided to omit. See [comment](https://github.com/carstenuhlig/thesis-alex-carsten/issues/21#issuecomment-119178358) for details on the reasoning behind that.