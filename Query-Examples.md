### N.B. All the queries use the following namespace prefixes preamble
```
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX fact: <http://dbpedia.org/fact-extraction/>
PREFIX res: <http://it.dbpedia.org/resource/>
```
* All the soccer players who participated to some competition and when
```
SELECT ?player ?competition ?when
FROM <http://it.dbpedia.org/fact-extraction/unsupervised>
WHERE
{
    ?player dbo:careerStation ?activity .
    ?activity fact:competition ?competition ;
              fact:time ?when .
}
```