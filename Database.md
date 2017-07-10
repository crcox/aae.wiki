# Database Structure and Logic

The database exists to solve multiple major problems the weight down
this project. These fall basically into two classes:

  1. The combinatorial complexity of the input.
  2. The verbosity of the output.

In the following, I will outline and motivate the design of the
database.

## Database Elements

### Corpora
A collection of words is a corpus.

### Words
Each word within a corpus is kind of an abstract token, which will be
expressed in terms of an alphabet and a set of phonemes.

### Alphabets
Alphabets are composed of letters, which are refered to as graphemes
within the database (to emphasize the representational similarity to
phonemes).

### Graphemes
Graphemes are the "shallow", "intuitive" representations of the
orthography. So the alphabet "English" might have the grapheme "a". But
of course, LENS doesn't know what to make of the grapheme "a". We need
to represent "a" in terms of a numeric code that can be used as a
training pattern for the network.

### Grapheme representations
Grapheme representations are the literal training patterns associated
with each grapheme.

### Orthography
An orthographic code is a collection of graphemes.

At this point, it might help to take an example. Let's follow the word
"bear".

```
sqlite> select * from word where word is "bear";
id   | word | frequency | corpus_id
2573 | bear | 1         | 1
```

The first column tells us Bear's ID within the `word` table (2573).
Let's look up the orthography associated with the word `bear`.

```
sqlite> select * from orthography where id is 3;
id | corpus_id | word_id | orthcode
3  | 1         | 2573    | ___bear_______
```

Note all the underscores. This is done to vowel-center the patterns.

Each one of those graphemes has a particular code within the database.
Let's check those:

```
sqlite> select * from orthography_has_grapheme where orthography_id is
3;

orthography_id | grapheme_id | unit
3              | 1           | 0
3              | 1           | 1
3              | 1           | 2
3              | 4           | 3
3              | 5           | 4
3              | 2           | 5
3              | 20          | 6
3              | 1           | 7
3              | 1           | 8
3              | 1           | 9
3              | 1           | 10
3              | 1           | 11
3              | 1           | 12
3              | 1           | 13
```

This extra step allows the final piece to work---relating the
orthography to a pattern to give to LENS. This produces a lot of output,
so I'll link the full output as a file.

```
sqlite> SELECT A.orthography_id,A.grapheme_id,A.unit,B.unit,value FROM
orthography_has_grapheme as A INNER JOIN orthrep as B ON A.grapheme_id =
B.grapheme_id WHERE A.orthography_id=3 AND b.alphabet_id=1;

```
[orthrep_output.txt](https://github.com/crcox/aae/files/1135207/orthrep_output.txt)

Notice that we needed to specify both the specific orthography we were
interested in and the alphabet we were interested in, and we needed to
`INNER JOIN` the table containing the orthographic code and the table
called `orthrep` which contains the LENS training patters for each
grapheme.  Only by combining these pieces of information are we able to
come to the full representation: 14 orthographic units * 26
representational units per grapheme yields 364 units total.

Below is a diagram of the tables referenced above, with their
interconnections ([key to reading connections](https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/ER-diagram-symbols-and-meaning/ERD_notation-416x315.PNG)), excluding words.

![orthography_diagram](https://user-images.githubusercontent.com/2721307/28019833-3a02668a-657a-11e7-83e5-b6853239506d.png)

### Accents
Accents are the phological equivalent of alphabets within the
database... fully admitting that this does not make intuitive sense when
we take these terms at face value. But, here is the connection. In the
context of this database, an Alphabet is a particular mapping between
orthgraphic units (graphemes) and LENS training patterns. An accent is a
particular mapping between phonological units (phonemes) and LENS
training patterns.

Compare the diagram of phonology-related tables and connections to the
orthographic one above. It is clear that the structures mirror each
other.

![phonology_diagram](https://user-images.githubusercontent.com/2721307/28019834-3a1de392-657a-11e7-8f93-7e9cd31d12ba.png)

The major difference between orthography and phonology within the
database is that phonology also has dialect level variance/manipulations.

### Dialects
Dialects are manipulations at the level of the phonology, before being
implemented into training patterns by being "processed" through a
particular accent. Dialect manipulations involve applying rules that
add, drop, or swap phonemes when certain conditions are met. These
change the phonological code, before it is translated phoneme-by-phoneme
in to a LENS training pattern.

In the context of the database, Dialects are associated with Rules and
Phonological codes. Technically, Dialects, Rules, and Phonological codes
are defined within the database such that a Dialect can have many rules,
a rule can be employed in multiple dialect definitions, and if the same
phonological code is yielded by multiple dialects, a phonology can
belong to multiple dialects. This rat's nest of many-to-many
relationships is motivated by two main concerns. For one, it highlights
which phonologies are conserved across which dialects. So it is natural
to ask which phonological codes are held in common across various
dialects without needing to actually run a procedure and check the codes
(which would be more computationally intensive). For another, it means
that data redundancy is kept low---the table of phonological codes will
only contain unique phonologies, and the table will not double in size
every time a dialect is added (unless every pronunciation is different
between the two).

Because the phonological codes associated with each dialect are computed
externally to the database, and but we want information about dialect
similarity to be easily queried, dialect variants are stored within the
database rather than being computed online (which would save on space,
but slow down such queries considerably).

### Rules
Rules are basically keys that trigger behavior in some other code.
Unlike how full LENS training patters can be generated "on the fly" by
joining different tables together within the database, the affects of
rules on the phonology are realized through external processes.
Specifically, rules are implemented withing `aae/rules.py`. If a new
rule is added to the database (which literally just involves registering
a string in the `rules` table), a new procedure of the same name should
be written in `aae/rules.py`.

### Phonemes
Phonemes are just like graphemes.

### Phoneme representations
Phoneme representations are just like grapheme representations. They are
associated with particular accents.

### Phonology
Just like orthography, except that while a word within a corpus will
have a single orthographic pattern, a word within a corpus might have
multiple phonological patterns associated with various dialects.

### Samples
Samples are subsets of the full corpus. By refitting models using
various samples of the full corpus, we can help ensure that results are
not carried by a weird sub-set of items.

Samples can also be composed psuedo-randomly. For example, a sample of
500 words with 250 words that differ between two dialects and which have
20 homophones in the root dialect can be obtained using the function
defined in aae/sample.py called `subcorpus`.

The sampling procedure is as follows:
Let's say that N is the target sample size, n is the target number of
homophones, and M is the target number of items that have different
pronunciations between dialects.

  1. Divide the corpus into words that have the same pronunciation and
     those that have different pronunciations. Set these lists to the
     side.
  2. Identify the words that are homophones in the "standard"/root dialect.
  3. Sample n homophones at random.
  4. Determine how many of those homophones have a different
     pronunciation between dialects. Let's call those values n.same
     and n.diff.
  5. Sample m words from the list comprised of words pronounced the
     differently between dialects, and p words from the list comprised of
     words pronounced similarity between dialects, such that:

```
    n + m + p = N
    n.diff + m = M
    n.same + p = (N - M)
```

Samples can also be populated from a pre-defined list. See
[vignettes/InitializeDatabase.py](https://github.com/crcox/aae/blob/master/vignettes/InitializeDatabase.py#L61) for
examples of how to define Samples.

#### Child Samples
When populating the database with the phonological codes associated with
a particular dialect, the rules which define the dialect are applied
100% of the time. It may be desireable to have rules applied
probabilistically. Currently, this is done with child samples. A child
sample is basically a copy of an existing sample, where a fixed
proportion of the time pronunciations are reverted back to the standard
dialect (for a random subset of words).

The creation of child samples is also demonstrated in
[vignettes/InitializeDatabase.py](https://github.com/crcox/aae/blob/master/vignettes/InitializeDatabase.py#L87).
