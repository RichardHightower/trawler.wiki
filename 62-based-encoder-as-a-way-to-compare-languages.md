
# Comparing FP languages

## Introduction and Why
While reading about how [Bitly](https://bitly.com/) was architected, the topic of [62 based encoder/decoder](https://en.wikipedia.org/wiki/Base62#:~:text=The%20base62%20encoding%20scheme%20uses,in%20an%20ASCII%20string%20format.) came up for tokenization and URL shortening. Then decided to write a 62-based encoder in Java on a whim. 
Ostensibly to cement the concepts down; actually, a bout of ADHD followed by OCD.

> Goes without saying that there will be a lot of opinions, and some of these opinions are debatable.

On a separate thread, I am tasked with learning Clojure for a tech leadership project, which, if it comes to light
will be covered later in the right venue, but for now, let's keep it obscure. 

I am familiar with Clojure due to an emergency project about converting a significant piece to a language that
more people could maintain (transforming a scoring system from Clojure to Kotlin). Learning Clojure well enough to convert it 
to another language for a small project does not make one an experienced Clojure programmer. 

Eureka, take the Java program and convert it into Clojure. The problem, my Java 62-based example is very procedurally written. 
Whilst, Clojure forces functional programming. Going from Java, a language I know well, to Clojure, a language that is
more of casual acquaintance, seemed daunting.  

Another epiphany, I have years of Scala experience.
Why not convert this to Scala first, adopt FP, then transliterate that to Clojure 
so that the code can be debugged and sussed out in a familiar FP environment and converted to Clojure.
Plus, looking at Clojure without this step was a blank page with no inkling of a muse or an inspiration of a starting point. 


## What is a 62-based encoder?

First, what are we trying to do?

Two things:

* Encode a long (i64, int64, number) to a String
* Convert a String to a long (i64, int64, number) 

Let's clear this up by showing the API and expected outputs. 

#### Calling convertToEncodedString with 12345678910

```java
convertToEncodedString(12345678910);
```

Calling `convertToEncodedString` with `12345678910` should beget the string `"DTVD3O"`.


#### Calling ConvertToLong with "DTVD3O"
```java 
convertToLong("DTVD3O");
```

Calling `convertToLong` with `"DTVD3O"` should beget the string `12345678910`.


## The Java version of the 62 based encoder 

The first step was to write it in Java, I thought. This task will be easy. It should have been. 
The first version I actually did with a spreadsheet. I had to visualize the algorithm a bit. 

The first step, convert Java code to Scala line by line. Then convert that Scala procedural code into a Scala FP version. 
Let's look at the [code (all code here)](https://gist.github.com/RichardHightower/afc46aea8dd5c6b09cde2ee5898bb5ec). 

This Java code is my second version because the first version did some premature optimization. 
This Java code should be simple to follow since you know what it is trying to do. (Note: [There is also a Python, Go lang, Rust, Kotlin, JavaScript, and TypeScript version, so no one should be lost by this code.](https://gist.github.com/RichardHightower/afc46aea8dd5c6b09cde2ee5898bb5ec)).

#### 2nd Java version

```java
package main;


public class Base62Encoder {

    public static void main(String[] args) {
        final long id = 12345678910L;
        final String strId = convertToEncodedString(id);
        final long newId = convertToLong(strId);
        System.out.printf("%d %s %d", id, strId, newId);
    }

    private static final char[] DIGITS = {
            //0    1    2    3    4    5    6    7    8    9
            '0', '1', '2', '3', '4', '5', '6', '7', '8', '9',
            //10    11   12   13  14   15   16   17    18    19   20  21
            'A',    'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L',
            //22    23   24   25  26   27   28   29    30    31   32  33    34  35
            'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z',
            // 36  37  38   39   40   41    42    43   44  45   46    47
            'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l',
            // 48  49   50   51   52   53   54   55  56   57   58  59   60   61
            'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z'
    };


    private static long convertToLong(String strId) {
        return convertToLong(strId.toCharArray());
    }

    private static long convertToLong(char[] chars) {
        long acc = 0;
        int position = 0;
        for (int index = chars.length - 1; index > -1; index--) {
            char c = chars[index];
            long value =  computeValue(c, position);
            acc += value;
            position++;
        }
        return acc;
    }

    private static int findIndexOfDigitInTable(char c) {
        for (int i = 0; i < DIGITS.length; i++) {
            char digit = DIGITS[i];
            if (c == digit) {
                return i;
            }
        }
        throw new IllegalStateException("Unknown char #" + c + "#");
    }

    private static long computeValue(char c, int position) {
        final int digitIndex = findIndexOfDigitInTable(c);
        final long multiplier = powDigitsBase(position);
        //final long multiplier = buckets[position];
        return digitIndex * multiplier;
    }

    private static String convertToEncodedString(final long id) {
        final StringBuilder builder = new StringBuilder();
        int placeHolder = findStartBucket(id);
        long bucketValue;
        long acc = id;
        int digitIndex;

        while (placeHolder > 1) {
            //bucketValue = buckets[index];
            bucketValue = powDigitsBase(placeHolder);
            digitIndex = (int) (acc / bucketValue);
            acc = acc - (bucketValue * digitIndex);
            appendSafe(builder, digitIndex);
            placeHolder--;
        }
        bucketValue = powDigitsBase(1);
        digitIndex = (int) (acc / bucketValue);
        acc = acc - (bucketValue * digitIndex);
        appendSafe(builder, digitIndex);

        //Put the remainder in the ones column
        digitIndex = (int) (acc % bucketValue);
        builder.append(DIGITS[digitIndex]);
        return builder.toString();
    }

    private static void appendSafe(StringBuilder builder, int digitIndex) {
        if (digitIndex != 0) {
            builder.append(DIGITS[digitIndex]);
        } else {
            if (builder.length() > 0) {
                builder.append(DIGITS[digitIndex]);
            }
        }
    }

    private static long powDigitsBase( final long exponent) {
        return doPow(exponent, DIGITS.length);
    }

    private static long doPow( final long exponent, final long base) {
        long result = 1;
        long exp = exponent;
        while (exp != 0) {
            result *= base;
            --exp;
        }
        return result;
    }

    private static int findStartBucket(long value) {
       for (int i = 0; i < 15; i++) {
           if (value < powDigitsBase(i)) {
               return i-1;
           }
       }
       return 0;
    }

}
```

Keep in mind that there has been no perf tuning at all. There is no interface. It is not a useable lib or API. 
Just the minimum to implement a 62-based encoder/decoder. (The plan is to write a follow-up article on perf tuning tools
and improve the performance of this code by 10x.)


## The Procedural Scala version 

Now let's look at the Scala version (dotty Scala 3). 

#### Scala version of 62 based encoder / decoder 

```scala 

package nonfunctional


object Main {

  private val DIGITS = Array( 
    //0    1    2    3    4    5    6    7    8    9
    '0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 
    //10    11   12   13  14   15   16   17    18    19   20  21
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 
    //22    23   24   25  26   27   28   29    30    31   32  33    34  35
    'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 
    // 36  37  38   39   40   41    42    43   44  45   46    47
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', //Easy to add more characters if not using lookup tables.
    // 48  49   50   51   52   53   54   55  56   57   58  59   60   61   // 62   63, 64
    'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z') // '*', '@', '$'


  def main(args: Array[String]): Unit = {
    val id = 12345678910L
    val strId = convertToEncodedString(id)
    val newId = convertToLong(strId)
    System.out.printf("%d %s %d", id, strId, newId)
  }


  def convertToLong(strId: String): Long = convertToLong(strId.toCharArray)

  def convertToEncodedString(id: Long): String = {
    val builder = new StringBuilder
    var placeHolder = findStartBucket(id)
    var bucketValue = 0L
    var acc = id
    var digitIndex = 0
    while ( {
      placeHolder > 1
    }) { //bucketValue = buckets[index];
      bucketValue = powDigitsBase(placeHolder)
      digitIndex = (acc / bucketValue).toInt
      acc = acc - (bucketValue * digitIndex)
      appendSafe(builder, digitIndex)
      placeHolder -= 1
    }
    bucketValue = powDigitsBase(1)
    digitIndex = (acc / bucketValue).toInt
    acc = acc - (bucketValue * digitIndex)
    appendSafe(builder, digitIndex)
    //Put the remainder in the ones column
    digitIndex = (acc % bucketValue).toInt
    builder.append(DIGITS(digitIndex))
    builder.toString
  }

  private def convertToLong(chars: Array[Char]) = {
    var acc = 0L
    var position = 0
    for (index <- chars.length - 1 until -1 by -1) {
      val c = chars(index)
      val value = computeValue(c, position)
      acc = acc + value
      position += 1
    }
    acc
  }

  private def findIndexOfDigitInTable(c: Char): Int = {
    for (i <- 0 until DIGITS.length) {
      val digit = DIGITS(i)
      if (c == digit) return i
    }
    throw new IllegalStateException("Unknown char #" + c + "#")
  }

  private def computeValue(c: Char, position: Int) = {
    val digitIndex = findIndexOfDigitInTable(c)
    val multiplier = powDigitsBase(position)
    digitIndex * multiplier
  }

  private def appendSafe(builder: StringBuilder, digitIndex: Int): Unit = {
    if (digitIndex != 0) builder.append(DIGITS(digitIndex))
    else if (builder.length > 0) builder.append(DIGITS(digitIndex))
  }

  private def powDigitsBase(exponent: Long) = doPow(exponent, DIGITS.length.toLong)

  private def doPow(exponent: Long, base: Long) = {
    var result = 1L
    var exp = exponent
    while ( {
      exp != 0
    }) {
      result = result * base
      exp -= 1
    }
    result
  }

  private def findStartBucket(value: Long): Int = {
    for (i <- 0 until 15) {
      if (value < powDigitsBase(i)) return i - 1
    }
    0
  }

}

```

The above is a transliteration of the Java code. There are no FP constructs to speak of. 
IntelliJ has this nice feature whereby you paste in Java code to a Scala file, and it says,
would you like to convert this to Scala. Pretty much the above Scala code is mostly that. 

Now the plan was to use FP constructs. 

## What are FP constructs

The FP constructs that we are looking for mostly:

* Higher-order functions like map, reduce, and filter. 
* Support for recursion. 
* Support for Tuples. 


## Moving from Procedural to FP Scala 

Let's FP things up a bit and use recursion and higher-order functions.

First, let's cover the `convertToLong`:


#### convert to long procedural Scala 

```scala 

  def convertToLong(strId: String): Long = convertToLong(strId.toCharArray)
  
  private def convertToLong(chars: Array[Char]) = {
    var acc = 0L
    var position = 0
    for (index <- chars.length - 1 until -1 by -1) {
      val c = chars(index)
      val value = computeValue(c, position)
      acc = acc + value
      position += 1
    }
    acc
  }
```

If you are having problems understanding the above code because you don't know Scala, check out the Java version as a reference if you know Java. [There is also a Python, Go lang, Rust, Kotlin, JavaScript, and TypeScript version. Everyone can follow.](https://gist.github.com/RichardHightower/afc46aea8dd5c6b09cde2ee5898bb5ec).


This `convertToLong` is a good case for a fold left operation, a high-order function. 

#### convert to long FP Scala using fold left 

```scala 

  def convertToLong(strId: String): Long = doConvertToLong(strId.toCharArray)
  
  private def doConvertToLong(chars: Array[Char]): Long = {
    val (acc, _) = chars.reverse.foldLeft(0L, 0) { (pos, ch) =>
      val (acc, position) = pos
      val value = computeValue(ch, position)
      (acc + value, position + 1)
    }
    acc
  }
  
```

Good FP languages allow you to work on data streams with fold left, map, reduce, zip, zipWithIndex, etc. operations. Scala provides a rich array of this higher-order function, and frameworks like Spark (written in Scala) allow to scale this to do massive data processing. Thus FP is vital to data engineering and processing streams of data. 

Similarly, the code could use recursion instead of a while loop for the `convertToEncodedString`. 

#### Procedural Scala 

```scala

  def convertToEncodedString(id: Long): String = {
    val builder = new StringBuilder
    var placeHolder = findStartBucket(id)
    var bucketValue = 0L
    var acc = id
    var digitIndex = 0
    while ( {
      placeHolder > 1
    }) { //bucketValue = buckets[index];
      bucketValue = powDigitsBase(placeHolder)
      digitIndex = (acc / bucketValue).toInt
      acc = acc - (bucketValue * digitIndex)
      appendSafe(builder, digitIndex)
      placeHolder -= 1
    }
    //bucketValue = buckets[1];
    bucketValue = powDigitsBase(1)
    digitIndex = (acc / bucketValue).toInt
    acc = acc - (bucketValue * digitIndex)
    appendSafe(builder, digitIndex)
    //Put the remainder in the ones column
    digitIndex = (acc % bucketValue).toInt
    builder.append(DIGITS(digitIndex))
    builder.toString
  }
```

#### FP version of convertToEncodedString using recursion 

```scala 

  def convertToEncodedString(id: Long): String = {
    val builder: List[String] = List()
    val placeHolder = findStartBucket(id)
    val results = accumulateDigits(placeHolder, id, builder)
    val bucketValue = powDigitsBase(1)
    val digitIndex: Int = (results._2 / bucketValue).toInt
    val acc = results._2 - (bucketValue * digitIndex)
    val newBuilder: List[String] = appendSafeToList(results._3, digitIndex)
    //Put the remainder in the ones column
    val place1DigitIndex = (acc % bucketValue).toInt
    val finalBuilder = newBuilder ++ List(DIGITS(place1DigitIndex).toString)
    finalBuilder.mkString("")
  }

  private def accumulateDigits(placeHolder: Int, acc: Long, builder: List[String]): (Int, Long, List[String]) = {
    if (!(placeHolder > 1)) {
      return (placeHolder, acc, builder)
    }
    val bucketValue = powDigitsBase(placeHolder)
    val digitIndex = (acc / bucketValue).toInt
    accumulateDigits(placeHolder - 1, acc - (bucketValue * digitIndex), appendSafeToList(builder, digitIndex))
  }
```

Now here is the entire FP Scala version of the 62 based encoder/decoder. 

#### 62 based encoder / decoder
```scala

package functional


object Main {

  private val DIGITS = Array(
    //0    1    2    3    4    5    6    7    8    9
    '0', '1', '2', '3', '4', '5', '6', '7', '8', '9',
    //10    11   12   13  14   15   16   17    18    19   20  21
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L',
    //22    23   24   25  26   27   28   29    30    31   32  33    34  35
    'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z',
    // 36  37  38   39   40   41    42    43   44  45   46    47
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', //Easy to add more characters if not using lookup tables.
    // 48  49   50   51   52   53   54   55  56   57   58  59   60   61   // 62   63, 64
    'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z') // '*', '@', '$'


  def main(args: Array[String]): Unit = {
    val id = 12345678910L
    val strId = convertToEncodedString(id)
    val newId = convertToLong(strId)
    System.out.println("12345678910 DTVD3O 12345678910")
    System.out.printf("%d %s %d", id, strId, newId)
  }
  
  def convertToEncodedString(id: Long): String = {
    val builder: List[String] = List()
    val placeHolder = findStartBucket(id)
    val results = accumulateDigits(placeHolder, id, builder)
    val bucketValue = powDigitsBase(1)
    val digitIndex: Int = (results._2 / bucketValue).toInt
    val acc = results._2 - (bucketValue * digitIndex)
    val newBuilder: List[String] = appendSafeToList(results._3, digitIndex)
    //Put the remainder in the ones column
    val place1DigitIndex = (acc % bucketValue).toInt
    val finalBuilder = newBuilder ++ List(DIGITS(place1DigitIndex).toString)
    finalBuilder.mkString("")
  }

  private def accumulateDigits(placeHolder: Int, acc: Long, builder: List[String]): (Int, Long, List[String]) = {
    if (!(placeHolder > 1)) {
      return (placeHolder, acc, builder)
    }
    val bucketValue = powDigitsBase(placeHolder)
    val digitIndex = (acc / bucketValue).toInt
    accumulateDigits(placeHolder - 1, acc - (bucketValue * digitIndex), appendSafeToList(builder, digitIndex))
  }

  def convertToLong(strId: String): Long = doConvertToLong(strId.toCharArray)
  
  private def doConvertToLong(chars: Array[Char]): Long = {
    val (acc, _) = chars.reverse.foldLeft(0L, 0) { (pos, ch) =>
      val (acc, position) = pos
      val value = computeValue(ch, position)
      (acc + value, position + 1)
    }
    acc
  }

  private def findIndexOfDigitInTable(c: Char): Int = {
    val i = DIGITS.indexOf(c);
    if (i == -1) {
      throw new IllegalStateException("Unknown char #" + c + "#")
    }
    i
  }

  private def computeValue(c: Char, position: Int) = {
    val digitIndex = findIndexOfDigitInTable(c)
    val multiplier = powDigitsBase(position)
    digitIndex * multiplier
  }

  private def appendSafeToList(builder: List[String], digitIndex: Int): List[String] = {
    if (digitIndex != 0) builder ++ List((DIGITS(digitIndex)).toString)
    else if (builder.length > 0) builder ++ List((DIGITS(digitIndex)).toString)
    else builder
  }

  private def powDigitsBase(exponent: Long): Long = doPow(exponent, DIGITS.length)

  private def doPow(exponent: Long, base: Int): Long = {
    if (exponent == 0) return 1
    doPow(exponent - 1, base) * base
  }

  private def findStartBucket(value: Long): Int = {
    val i = Range(0, 15, 1).find(i => value < powDigitsBase(i.toLong))
    i.getOrElse(0)
  }
}


```

The basic drill was to eliminate loops favoring higher-order functions or recursion. 
This code example is not the best Scala version. I left plenty of room for improvement, so please feel free to send recommendations. (I know a left a side effect in there but that is a future article). This is just good enough to get the Clojure basic flow down. 
Keep in mind, at this point, and the goal is to get the basic flow down and then convert to Clojure. 
This article and code are just learning tools.

Also, it has been a few years since I regularly coded in Scala, which was not Scala 3. Scala is probably one of my favorite languages, FWIW. 

Now that the basics of the FP Scala project work, the port to Clojure is next up. The Clojure code is just a transliteration of the FP Scala version. 

Transliteration is my new favorite word, I guess. But transliteration is an excellent way to learn new programming languages. 


#### clojure version of the 62 based encoder/decoder 

```clojure
(ns my-project.core
  (:gen-class))


(def DIGITS (clojure.string/join "" [
              0  1   2   3   4   5  6   7   8   9
              'A, 'B 'C 'D 'E 'F 'G 'H 'I 'J 'K 'L
              'M 'N 'O 'P 'Q 'R 'S 'T 'U 'V 'W 'X 'Y 'Z
              'a 'b 'c 'd 'e 'f 'g 'h 'i 'j 'k 'l
              'm 'n 'o 'p 'q 'r 's 't 'u 'v 'w 'x 'y 'z
              ])
)

(def INDEXES ( range (long 0) (long 11) (long 1) ))

(defn doPow [exponent, base]
  (if (== exponent  0)  1
    (* (doPow (- exponent 1)  base) base)
  )
)


(defn powDigitsBase [exponent]
  (doPow exponent (count DIGITS))
)

(defn findStartBucket [value]
  (first (filter  (fn [i] (< value (powDigitsBase i ))) INDEXES))
)

(defn appendSafeToList [builder, digitIndex]
  (if (not (= digitIndex 0))
      (conj
          builder,
           (nth DIGITS digitIndex)
      )
      (if (> (count builder) 0)
        (conj
           builder,
           (nth DIGITS digitIndex)
        )
        builder
      )
  )
)

(defn accumulateDigits [placeHolder, acc, builder]
  (if (not (> placeHolder 1))
    [placeHolder, acc, builder]
    (let  [
                         bucketValue (powDigitsBase  placeHolder)
                         digitIndex (int (/ acc bucketValue))
                       ]
          (accumulateDigits
              (- placeHolder  1)
              (- acc  (* bucketValue  digitIndex) )
              (appendSafeToList builder digitIndex)
          )
    )
  )
)

(defn convertToEncodedString [id]
    (let  [
            placeHolder (findStartBucket  id)
            results (accumulateDigits placeHolder  id  [] )
            ]
      (let [
             bucketValue (powDigitsBase 1)
             digitIndex (int (/ (nth results 1) bucketValue))
             acc (- (nth results 1) (* bucketValue digitIndex))
             newBuilder (appendSafeToList (nth results 2) digitIndex)
             place1DigitIndex (int (mod acc bucketValue ))
             finalBuilder (conj newBuilder (nth DIGITS place1DigitIndex))
             ]
        (clojure.string/join "" finalBuilder)
      )
    )
)

(defn computeValue [c, position]
  (let [
    digitIndex (clojure.string/index-of DIGITS c)
    multiplier (powDigitsBase position)
    ]
    (* digitIndex multiplier)
  )
)

(defn  doConvertToLong [chars]
  (reduce
   (fn [pos ch]
      (let [
            acc (nth pos 0)
            position (nth pos 1)
            value (computeValue ch position)
            ]
          [(+ acc value), (+ position 1)]
     )
   )
   [(long 0), 0]
   (reverse chars))
)

(defn  convertToLong [strId]
  (nth (doConvertToLong (seq (char-array strId)) ) 0)
)

(defn -main
  [& args]
  (printf "Hello, World!!! %s %d %d %d %s %s %d\n" DIGITS
          (doPow 2 62) (powDigitsBase 1) (findStartBucket 5000) (accumulateDigits 5, 50000, ['a 'b]) (convertToEncodedString 5000)
          (convertToLong "1Ie")
  )
)

```

The Clojure version is a transliteration of the Scala version. Being a  transliteration probably means that it is not the best way to do this per se.
Again, I am happy for suggestions on improving this example. But I am pleased with how it came out. 

Having written it in Scala, the syntax and constructs were a halfway point to writing it in Clojure. In Clojure, FP is not a choice; it is the state religion. There is only FP. It took a bit to get used to it, and I am not claiming in the slightest to be an expert Clojure programmer. 

Clojure is a beautiful minimalistic syntax, but I find the Clojure tooling to fall short. It could be just my knowledge 
of the tooling. Debugging Clojure was tough. On the flip side, not much debugging was needed for the example with so much FP.


Clojure to me is: Clean. Simple. Crap tooling. 
This opinion is just an impression from a Clojure novice. 

Let's compare some of the transliteration of the code from Scala to Clojure. 


Let's revisit the Scala `convertToLong` and compare the use of higher-order functions.


```scala 
  def convertToLong(strId: String): Long = doConvertToLong(strId.toCharArray)
  
  private def doConvertToLong(chars: Array[Char]): Long = {
    val (acc, _) = chars.reverse.foldLeft(0L, 0) { (pos, ch) =>
      val (acc, position) = pos
      val value = computeValue(ch, position)
      (acc + value, position + 1)
    }
    acc
  }
  
  private def computeValue(c: Char, position: Int) = {
    val digitIndex = findIndexOfDigitInTable(c)
    val multiplier = powDigitsBase(position)
    digitIndex * multiplier
  }

```

Let's compare this to the Clojure version of `convertToLong` that uses `reduce`.

```clojure

(defn  convertToLong [strId]
  (nth (doConvertToLong (seq (char-array strId)) ) 0)
)

(defn  doConvertToLong [chars]
  (reduce
   (fn [pos ch]
      (let [
            acc (nth pos 0)
            position (nth pos 1)
            value (computeValue ch position)
            ]
          [(+ acc value), (+ position 1)]
     )
   )
   [(long 0), 0]
   (reverse chars))
)

(defn computeValue [c, position]
  (let [
    digitIndex (clojure.string/index-of DIGITS c)
    multiplier (powDigitsBase position)
    ]
    (* digitIndex multiplier)
  )
)

```

Notice the use of the `reduce` operation, which in Scala we use `foldLeft`. This comes up a lot as every language 
that I ported this to, which had different constructs for `foldLeft` vs. `reduce`, but all very similar. 

Now let's compare the use of recursion. First, the Scala version. 

#### Scala convertToEncodedString uses a recursive method 
```
  def convertToEncodedString(id: Long): String = {
    val builder: List[String] = List()
    val placeHolder = findStartBucket(id)
    val results = accumulateDigits(placeHolder, id, builder)
    val bucketValue = powDigitsBase(1)
    val digitIndex: Int = (results._2 / bucketValue).toInt
    val acc = results._2 - (bucketValue * digitIndex)
    val newBuilder: List[String] = appendSafeToList(results._3, digitIndex)
    //Put the remainder in the ones column
    val place1DigitIndex = (acc % bucketValue).toInt
    val finalBuilder = newBuilder ++ List(DIGITS(place1DigitIndex).toString)
    finalBuilder.mkString("")
  }

  private def accumulateDigits(placeHolder: Int, acc: Long, builder: List[String]): (Int, Long, List[String]) = {
    if (!(placeHolder > 1)) {
      return (placeHolder, acc, builder)
    }
    val bucketValue = powDigitsBase(placeHolder)
    val digitIndex = (acc / bucketValue).toInt
    accumulateDigits(placeHolder - 1, acc - (bucketValue * digitIndex), appendSafeToList(builder, digitIndex))
  }
```
Next, let's compare the Clojure version to the Scala version. 

#### Clojure version of convertToEncodedString uses a recursive method 
```
(defn convertToEncodedString [id]
    (let  [
            placeHolder (findStartBucket  id)
            results (accumulateDigits placeHolder  id  [] )
            ]
      (let [
             bucketValue (powDigitsBase 1)
             digitIndex (int (/ (nth results 1) bucketValue))
             acc (- (nth results 1) (* bucketValue digitIndex))
             newBuilder (appendSafeToList (nth results 2) digitIndex)
             place1DigitIndex (int (mod acc bucketValue ))
             finalBuilder (conj newBuilder (nth DIGITS place1DigitIndex))
             ]
        (clojure.string/join "" finalBuilder)
      )
    )
)

(defn accumulateDigits [placeHolder, acc, builder]
  (if (not (> placeHolder 1))
    [placeHolder, acc, builder]
    (let  [
                         bucketValue (powDigitsBase  placeHolder)
                         digitIndex (int (/ acc bucketValue))
                       ]
          (accumulateDigits
              (- placeHolder  1)
              (- acc  (* bucketValue  digitIndex) )
              (appendSafeToList builder digitIndex)
          )
    )
  )
)
```
If you understand the Scala version, then the Clojure version makes sense. (Remember, this code is ported to Python, Golang, Rust, JavaScript, Kotlin, TypeScript, etc. so if the Scala version is stumping you, look at some of the other languages to understand the flow for Clojure).

Both languages have `Tuples` which are essential for recursion and high order functions. 

Now that we have compared these two FP languages, let's compare FP constructs in other programming languages. 

## My programming background
My programming background started with BASIC and assembly, C, C++, Visual Basic, and Java. 
I wrote a book on Python about 20 years ago. I have written professionally (been paid to write code), in order, BASIC, assembly, C, C++,
Visual Basic, Java, JavaScript, Python, Perl, C#, Scala, Dart, Kotlin, Go Lang, TypeScript and small amounts of Clojure. 

I can program proficiently with Java, JS, TypeScript, Kotlin, and Scala. Java feels like home to me. Scala is my favorite. Kotlin is my go to. JS and TypeScript are never out of the question. It seems like every project I join, that I am programming in a different language. 

## Conclusion 
We wrote something in Java that we ported to Scala then we adopted some FP constructs. 
We tool the FP Scala version and transliterate that into Clojure. 
This lays a foundation for doing similar things in other langauges and comparing those results. 



# Next article:
The next article will cover Java support for FP. If you are a Java programmer, you might find it interesting and you might not like it.  


## Is Java a good FP language?

## Next articles 
### Is Java a good FP language?
### Kotlin and basic FP
### JavaScript and basic FP
### TypeScript and basic FP
### Python and basic FP 
### Is Go lang a good FP langauge?
### Rust and basic FP 
### Perf tuning and performance of procedural vs. FP 
### FP and side effects: Avoiding side effects in different languages. 
