# Bayesian Network Query Processor

A Java coursework project for answering queries over Bayesian networks described in XML. It reads a network and a file of queries, models conditional probability tables, and explores two distinct questions: whether evidence makes variables independent, and what probability a query evaluates to.

| Start with | Why |
| --- | --- |
| [BayesianNetwork.java](BayesianNetwork.java) | Main query algorithms: Bayes' ball / variable elimination. |
| [XMLParser.java](XMLParser.java) and [CPT.java](CPT.java) | Input parsing and conditional probability data. |
| [Ex1.java](Ex1.java) and [QueryReader.java](QueryReader.java) | Entry point and query syntax. |
| [alarm_net.xml](alarm_net.xml), [input.txt](input.txt), [output.txt](output.txt) | A concrete network and example input/output. |

From the repository directory, compile with `javac *.java`. Run `java Ex1` from the same location; the included text files illustrate the input/output convention. The example is suitable for following the implementation, not a general-purpose probabilistic programming library.
