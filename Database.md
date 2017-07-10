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

orthography_id | orthographic_unit | representation_unit | grapheme_id | value
3              | 0                 | 0                   | 1           | 0
3              | 0                 | 1                   | 1           | 0
3              | 0                 | 2                   | 1           | 0
3              | 0                 | 3                   | 1           | 0
3              | 0                 | 4                   | 1           | 0
3              | 0                 | 5                   | 1           | 0
3              | 0                 | 6                   | 1           | 0
3              | 0                 | 7                   | 1           | 0
3              | 0                 | 8                   | 1           | 0
3              | 0                 | 9                   | 1           | 0
3              | 0                 | 10                  | 1           | 0
3              | 0                 | 11                  | 1           | 0
3              | 0                 | 12                  | 1           | 0
3              | 0                 | 13                  | 1           | 0
3              | 0                 | 14                  | 1           | 0
3              | 0                 | 15                  | 1           | 0
3              | 0                 | 16                  | 1           | 0
3              | 0                 | 17                  | 1           | 0
3              | 0                 | 18                  | 1           | 0
3              | 0                 | 19                  | 1           | 0
3              | 0                 | 20                  | 1           | 0
3              | 0                 | 21                  | 1           | 0
3              | 0                 | 22                  | 1           | 0
3              | 0                 | 23                  | 1           | 0
3              | 0                 | 24                  | 1           | 0
3              | 0                 | 25                  | 1           | 0
3              | 1                 | 0                   | 1           | 0
3              | 1                 | 1                   | 1           | 0
3              | 1                 | 2                   | 1           | 0
3              | 1                 | 3                   | 1           | 0
3              | 1                 | 4                   | 1           | 0
3              | 1                 | 5                   | 1           | 0
3              | 1                 | 6                   | 1           | 0
3              | 1                 | 7                   | 1           | 0
3              | 1                 | 8                   | 1           | 0
3              | 1                 | 9                   | 1           | 0
3              | 1                 | 10                  | 1           | 0
3              | 1                 | 11                  | 1           | 0
3              | 1                 | 12                  | 1           | 0
3              | 1                 | 13                  | 1           | 0
3              | 1                 | 14                  | 1           | 0
3              | 1                 | 15                  | 1           | 0
3              | 1                 | 16                  | 1           | 0
3              | 1                 | 17                  | 1           | 0
3              | 1                 | 18                  | 1           | 0
3              | 1                 | 19                  | 1           | 0
3              | 1                 | 20                  | 1           | 0
3              | 1                 | 21                  | 1           | 0
3              | 1                 | 22                  | 1           | 0
3              | 1                 | 23                  | 1           | 0
3              | 1                 | 24                  | 1           | 0
3              | 1                 | 25                  | 1           | 0
3              | 2                 | 0                   | 1           | 0
3              | 2                 | 1                   | 1           | 0
3              | 2                 | 2                   | 1           | 0
3              | 2                 | 3                   | 1           | 0
3              | 2                 | 4                   | 1           | 0
3              | 2                 | 5                   | 1           | 0
3              | 2                 | 6                   | 1           | 0
3              | 2                 | 7                   | 1           | 0
3              | 2                 | 8                   | 1           | 0
3              | 2                 | 9                   | 1           | 0
3              | 2                 | 10                  | 1           | 0
3              | 2                 | 11                  | 1           | 0
3              | 2                 | 12                  | 1           | 0
3              | 2                 | 13                  | 1           | 0
3              | 2                 | 14                  | 1           | 0
3              | 2                 | 15                  | 1           | 0
3              | 2                 | 16                  | 1           | 0
3              | 2                 | 17                  | 1           | 0
3              | 2                 | 18                  | 1           | 0
3              | 2                 | 19                  | 1           | 0
3              | 2                 | 20                  | 1           | 0
3              | 2                 | 21                  | 1           | 0
3              | 2                 | 22                  | 1           | 0
3              | 2                 | 23                  | 1           | 0
3              | 2                 | 24                  | 1           | 0
3              | 2                 | 25                  | 1           | 0
3              | 3                 | 0                   | 4           | 0
3              | 3                 | 1                   | 4           | 1
3              | 3                 | 2                   | 4           | 0
3              | 3                 | 3                   | 4           | 0
3              | 3                 | 4                   | 4           | 0
3              | 3                 | 5                   | 4           | 0
3              | 3                 | 6                   | 4           | 0
3              | 3                 | 7                   | 4           | 0
3              | 3                 | 8                   | 4           | 0
3              | 3                 | 9                   | 4           | 0
3              | 3                 | 10                  | 4           | 0
3              | 3                 | 11                  | 4           | 0
3              | 3                 | 12                  | 4           | 0
3              | 3                 | 13                  | 4           | 0
3              | 3                 | 14                  | 4           | 0
3              | 3                 | 15                  | 4           | 0
3              | 3                 | 16                  | 4           | 0
3              | 3                 | 17                  | 4           | 0
3              | 3                 | 18                  | 4           | 0
3              | 3                 | 19                  | 4           | 0
3              | 3                 | 20                  | 4           | 0
3              | 3                 | 21                  | 4           | 0
3              | 3                 | 22                  | 4           | 0
3              | 3                 | 23                  | 4           | 0
3              | 3                 | 24                  | 4           | 0
3              | 3                 | 25                  | 4           | 0
3              | 4                 | 0                   | 5           | 0
3              | 4                 | 1                   | 5           | 0
3              | 4                 | 2                   | 5           | 0
3              | 4                 | 3                   | 5           | 0
3              | 4                 | 4                   | 5           | 1
3              | 4                 | 5                   | 5           | 0
3              | 4                 | 6                   | 5           | 0
3              | 4                 | 7                   | 5           | 0
3              | 4                 | 8                   | 5           | 0
3              | 4                 | 9                   | 5           | 0
3              | 4                 | 10                  | 5           | 0
3              | 4                 | 11                  | 5           | 0
3              | 4                 | 12                  | 5           | 0
3              | 4                 | 13                  | 5           | 0
3              | 4                 | 14                  | 5           | 0
3              | 4                 | 15                  | 5           | 0
3              | 4                 | 16                  | 5           | 0
3              | 4                 | 17                  | 5           | 0
3              | 4                 | 18                  | 5           | 0
3              | 4                 | 19                  | 5           | 0
3              | 4                 | 20                  | 5           | 0
3              | 4                 | 21                  | 5           | 0
3              | 4                 | 22                  | 5           | 0
3              | 4                 | 23                  | 5           | 0
3              | 4                 | 24                  | 5           | 0
3              | 4                 | 25                  | 5           | 0
3              | 5                 | 0                   | 2           | 1
3              | 5                 | 1                   | 2           | 0
3              | 5                 | 2                   | 2           | 0
3              | 5                 | 3                   | 2           | 0
3              | 5                 | 4                   | 2           | 0
3              | 5                 | 5                   | 2           | 0
3              | 5                 | 6                   | 2           | 0
3              | 5                 | 7                   | 2           | 0
3              | 5                 | 8                   | 2           | 0
3              | 5                 | 9                   | 2           | 0
3              | 5                 | 10                  | 2           | 0
3              | 5                 | 11                  | 2           | 0
3              | 5                 | 12                  | 2           | 0
3              | 5                 | 13                  | 2           | 0
3              | 5                 | 14                  | 2           | 0
3              | 5                 | 15                  | 2           | 0
3              | 5                 | 16                  | 2           | 0
3              | 5                 | 17                  | 2           | 0
3              | 5                 | 18                  | 2           | 0
3              | 5                 | 19                  | 2           | 0
3              | 5                 | 20                  | 2           | 0
3              | 5                 | 21                  | 2           | 0
3              | 5                 | 22                  | 2           | 0
3              | 5                 | 23                  | 2           | 0
3              | 5                 | 24                  | 2           | 0
3              | 5                 | 25                  | 2           | 0
3              | 6                 | 0                   | 20          | 0
3              | 6                 | 1                   | 20          | 0
3              | 6                 | 2                   | 20          | 0
3              | 6                 | 3                   | 20          | 0
3              | 6                 | 4                   | 20          | 0
3              | 6                 | 5                   | 20          | 0
3              | 6                 | 6                   | 20          | 0
3              | 6                 | 7                   | 20          | 0
3              | 6                 | 8                   | 20          | 0
3              | 6                 | 9                   | 20          | 0
3              | 6                 | 10                  | 20          | 0
3              | 6                 | 11                  | 20          | 0
3              | 6                 | 12                  | 20          | 0
3              | 6                 | 13                  | 20          | 0
3              | 6                 | 14                  | 20          | 0
3              | 6                 | 15                  | 20          | 0
3              | 6                 | 16                  | 20          | 0
3              | 6                 | 17                  | 20          | 1
3              | 6                 | 18                  | 20          | 0
3              | 6                 | 19                  | 20          | 0
3              | 6                 | 20                  | 20          | 0
3              | 6                 | 21                  | 20          | 0
3              | 6                 | 22                  | 20          | 0
3              | 6                 | 23                  | 20          | 0
3              | 6                 | 24                  | 20          | 0
3              | 6                 | 25                  | 20          | 0
3              | 7                 | 0                   | 1           | 0
3              | 7                 | 1                   | 1           | 0
3              | 7                 | 2                   | 1           | 0
3              | 7                 | 3                   | 1           | 0
3              | 7                 | 4                   | 1           | 0
3              | 7                 | 5                   | 1           | 0
3              | 7                 | 6                   | 1           | 0
3              | 7                 | 7                   | 1           | 0
3              | 7                 | 8                   | 1           | 0
3              | 7                 | 9                   | 1           | 0
3              | 7                 | 10                  | 1           | 0
3              | 7                 | 11                  | 1           | 0
3              | 7                 | 12                  | 1           | 0
3              | 7                 | 13                  | 1           | 0
3              | 7                 | 14                  | 1           | 0
3              | 7                 | 15                  | 1           | 0
3              | 7                 | 16                  | 1           | 0
3              | 7                 | 17                  | 1           | 0
3              | 7                 | 18                  | 1           | 0
3              | 7                 | 19                  | 1           | 0
3              | 7                 | 20                  | 1           | 0
3              | 7                 | 21                  | 1           | 0
3              | 7                 | 22                  | 1           | 0
3              | 7                 | 23                  | 1           | 0
3              | 7                 | 24                  | 1           | 0
3              | 7                 | 25                  | 1           | 0
3              | 8                 | 0                   | 1           | 0
3              | 8                 | 1                   | 1           | 0
3              | 8                 | 2                   | 1           | 0
3              | 8                 | 3                   | 1           | 0
3              | 8                 | 4                   | 1           | 0
3              | 8                 | 5                   | 1           | 0
3              | 8                 | 6                   | 1           | 0
3              | 8                 | 7                   | 1           | 0
3              | 8                 | 8                   | 1           | 0
3              | 8                 | 9                   | 1           | 0
3              | 8                 | 10                  | 1           | 0
3              | 8                 | 11                  | 1           | 0
3              | 8                 | 12                  | 1           | 0
3              | 8                 | 13                  | 1           | 0
3              | 8                 | 14                  | 1           | 0
3              | 8                 | 15                  | 1           | 0
3              | 8                 | 16                  | 1           | 0
3              | 8                 | 17                  | 1           | 0
3              | 8                 | 18                  | 1           | 0
3              | 8                 | 19                  | 1           | 0
3              | 8                 | 20                  | 1           | 0
3              | 8                 | 21                  | 1           | 0
3              | 8                 | 22                  | 1           | 0
3              | 8                 | 23                  | 1           | 0
3              | 8                 | 24                  | 1           | 0
3              | 8                 | 25                  | 1           | 0
3              | 9                 | 0                   | 1           | 0
3              | 9                 | 1                   | 1           | 0
3              | 9                 | 2                   | 1           | 0
3              | 9                 | 3                   | 1           | 0
3              | 9                 | 4                   | 1           | 0
3              | 9                 | 5                   | 1           | 0
3              | 9                 | 6                   | 1           | 0
3              | 9                 | 7                   | 1           | 0
3              | 9                 | 8                   | 1           | 0
3              | 9                 | 9                   | 1           | 0
3              | 9                 | 10                  | 1           | 0
3              | 9                 | 11                  | 1           | 0
3              | 9                 | 12                  | 1           | 0
3              | 9                 | 13                  | 1           | 0
3              | 9                 | 14                  | 1           | 0
3              | 9                 | 15                  | 1           | 0
3              | 9                 | 16                  | 1           | 0
3              | 9                 | 17                  | 1           | 0
3              | 9                 | 18                  | 1           | 0
3              | 9                 | 19                  | 1           | 0
3              | 9                 | 20                  | 1           | 0
3              | 9                 | 21                  | 1           | 0
3              | 9                 | 22                  | 1           | 0
3              | 9                 | 23                  | 1           | 0
3              | 9                 | 24                  | 1           | 0
3              | 9                 | 25                  | 1           | 0
3              | 10                | 0                   | 1           | 0
3              | 10                | 1                   | 1           | 0
3              | 10                | 2                   | 1           | 0
3              | 10                | 3                   | 1           | 0
3              | 10                | 4                   | 1           | 0
3              | 10                | 5                   | 1           | 0
3              | 10                | 6                   | 1           | 0
3              | 10                | 7                   | 1           | 0
3              | 10                | 8                   | 1           | 0
3              | 10                | 9                   | 1           | 0
3              | 10                | 10                  | 1           | 0
3              | 10                | 11                  | 1           | 0
3              | 10                | 12                  | 1           | 0
3              | 10                | 13                  | 1           | 0
3              | 10                | 14                  | 1           | 0
3              | 10                | 15                  | 1           | 0
3              | 10                | 16                  | 1           | 0
3              | 10                | 17                  | 1           | 0
3              | 10                | 18                  | 1           | 0
3              | 10                | 19                  | 1           | 0
3              | 10                | 20                  | 1           | 0
3              | 10                | 21                  | 1           | 0
3              | 10                | 22                  | 1           | 0
3              | 10                | 23                  | 1           | 0
3              | 10                | 24                  | 1           | 0
3              | 10                | 25                  | 1           | 0
3              | 11                | 0                   | 1           | 0
3              | 11                | 1                   | 1           | 0
3              | 11                | 2                   | 1           | 0
3              | 11                | 3                   | 1           | 0
3              | 11                | 4                   | 1           | 0
3              | 11                | 5                   | 1           | 0
3              | 11                | 6                   | 1           | 0
3              | 11                | 7                   | 1           | 0
3              | 11                | 8                   | 1           | 0
3              | 11                | 9                   | 1           | 0
3              | 11                | 10                  | 1           | 0
3              | 11                | 11                  | 1           | 0
3              | 11                | 12                  | 1           | 0
3              | 11                | 13                  | 1           | 0
3              | 11                | 14                  | 1           | 0
3              | 11                | 15                  | 1           | 0
3              | 11                | 16                  | 1           | 0
3              | 11                | 17                  | 1           | 0
3              | 11                | 18                  | 1           | 0
3              | 11                | 19                  | 1           | 0
3              | 11                | 20                  | 1           | 0
3              | 11                | 21                  | 1           | 0
3              | 11                | 22                  | 1           | 0
3              | 11                | 23                  | 1           | 0
3              | 11                | 24                  | 1           | 0
3              | 11                | 25                  | 1           | 0
3              | 12                | 0                   | 1           | 0
3              | 12                | 1                   | 1           | 0
3              | 12                | 2                   | 1           | 0
3              | 12                | 3                   | 1           | 0
3              | 12                | 4                   | 1           | 0
3              | 12                | 5                   | 1           | 0
3              | 12                | 6                   | 1           | 0
3              | 12                | 7                   | 1           | 0
3              | 12                | 8                   | 1           | 0
3              | 12                | 9                   | 1           | 0
3              | 12                | 10                  | 1           | 0
3              | 12                | 11                  | 1           | 0
3              | 12                | 12                  | 1           | 0
3              | 12                | 13                  | 1           | 0
3              | 12                | 14                  | 1           | 0
3              | 12                | 15                  | 1           | 0
3              | 12                | 16                  | 1           | 0
3              | 12                | 17                  | 1           | 0
3              | 12                | 18                  | 1           | 0
3              | 12                | 19                  | 1           | 0
3              | 12                | 20                  | 1           | 0
3              | 12                | 21                  | 1           | 0
3              | 12                | 22                  | 1           | 0
3              | 12                | 23                  | 1           | 0
3              | 12                | 24                  | 1           | 0
3              | 12                | 25                  | 1           | 0
3              | 13                | 0                   | 1           | 0
3              | 13                | 1                   | 1           | 0
3              | 13                | 2                   | 1           | 0
3              | 13                | 3                   | 1           | 0
3              | 13                | 4                   | 1           | 0
3              | 13                | 5                   | 1           | 0
3              | 13                | 6                   | 1           | 0
3              | 13                | 7                   | 1           | 0
3              | 13                | 8                   | 1           | 0
3              | 13                | 9                   | 1           | 0
3              | 13                | 10                  | 1           | 0
3              | 13                | 11                  | 1           | 0
3              | 13                | 12                  | 1           | 0
3              | 13                | 13                  | 1           | 0
3              | 13                | 14                  | 1           | 0
3              | 13                | 15                  | 1           | 0
3              | 13                | 16                  | 1           | 0
3              | 13                | 17                  | 1           | 0
3              | 13                | 18                  | 1           | 0
3              | 13                | 19                  | 1           | 0
3              | 13                | 20                  | 1           | 0
3              | 13                | 21                  | 1           | 0
3              | 13                | 22                  | 1           | 0
3              | 13                | 23                  | 1           | 0
3              | 13                | 24                  | 1           | 0
3              | 13                | 25                  | 1           | 0

```

Notice that we needed to specify the orthography we were interested in
and the alphabet we were interested in, and we needed to `INNER JOIN`
the table containing the orthographic code and the table called
`orthrep` which contains the LENS training patters for each grapheme.
Only by combining these pieces of information are we able to come to the
full representation: 14 orthographic units * 26 representational units
per grapheme yields 364 units total.

### Accents
### Rules
### Phonemes
### Phonology
### Orthography
### Samples
