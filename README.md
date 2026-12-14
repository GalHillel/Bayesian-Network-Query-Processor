# Bayesian Network Query Processor

A Java coursework project for answering queries over Bayesian networks described in XML. It reads a network and a file of queries, models conditional probability tables, and explores two distinct questions: whether evidence makes variables independent, and what probability a query evaluates to.

| Start with | Why |
| --- | --- |
| [BayesianNetwork.java](BayesianNetwork.java) | Main query algorithms: Bayes' ball / variable elimination. |
| [XMLParser.java](XMLParser.java) and [CPT.java](CPT.java) | Input parsing and conditional probability data. |
| [Ex1.java](Ex1.java) and [QueryReader.java](QueryReader.java) | Entry point and query syntax. |
| [alarm_net.xml](alarm_net.xml), [input.txt](input.txt), [output.txt](output.txt) | A concrete network and example input/output. |

From the repository directory, compile with `javac *.java`. Run `java Ex1` from the same location; the included text files illustrate the input/output convention. The example is suitable for following the implementation, not a general-purpose probabilistic programming library.

## Walk through two queries

Compile in a fresh checkout with a JDK and run the sample from the repository root. `java Ex1` writes `output.txt`, so preserve the checked-in example before comparing results.

```bash
javac *.java
java Ex1
```

Read one independence query and one probability query from [input.txt](input.txt). In the first, explain how conditioning changes the paths Bayes-ball can traverse. In the second, explain why the hidden-variable elimination order changes intermediate factor sizes. [The query runner](Ex1.java) connects both cases to the XML input.
