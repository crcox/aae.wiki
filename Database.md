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
we take these terms at face value. But, here is the connection: in the
above example, where we `JOIN`ed each grapheme with a LENS training
pattern, the 

![phonology_diagram](https://user-images.githubusercontent.com/2721307/28019834-3a1de392-657a-11e7-8f93-7e9cd31d12ba.png)
### Rules
### Phonemes
### Phonology
### Orthography
### Samples
