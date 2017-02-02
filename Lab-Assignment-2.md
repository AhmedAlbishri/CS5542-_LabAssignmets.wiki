In this part of assignment -2 the question was to:

(**Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.**)

What I did was I have take the same input file was given in the tutorial and create 3 transformations and 3 actions.

1. _**First Transformation**_: 
In a flatMap split the input file into lines for every space.<br>
`val spl1 = input.flatMap(line=>{line.split(" ")}).cache()`

2. _**Second Transformation**_:
Create new RDD from the first RDD by filtering words with length > 10. <br>
`val lengthofword = spl1.filter(x => x.length() > 10).cache()`

3. _**Third Transformation**_:
Create new RDD from second RDD containing the distinct values only.<br>
`val distvalues = lengthofword.distinct().cache()`

- _**Action #1**_
Count values in third RDD "the distinct values"<br>
`val countdata = distvalues.count()`

- _**Action #2**_
Take first 3 values in third RDD & convert into list.<br>
`val takrtest = distvalues.take(3).toList`

- _**Action #3**_
Save third RDD in TextFile "output"<br>
`distvalues.saveAsTextFile("output")`

***
_**MapReduce paradigm**_
![MapReduce paradigm ](http://i63.tinypic.com/2rpd8aa.jpg)