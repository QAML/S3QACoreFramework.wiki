#    Input Data Format

Different community question-and-answering datasets have different data formats. For instance, the one used at [[CQA-QL-2016|http://alt.qcri.org/semeval2016/task3/]] consists of XML files, whereas [[Ask Ubuntu|https://arxiv.org/abs/1512.05726]] contains files of plain text together with ids files.

In S3QA we opt for a generic XML format and readers to pass from original corpora formats to ours. (e.g., [[this one|https://github.com/QAML/S3QACoreFramework/blob/master/src/main/java/qa/qcri/iyas/data/reader/XmlSemeval2016CqaEn.java]]).

We contemplate three potential tasks, described [[here|ss]]. XSD templates are provided for each as follows.

## Task A: comment ranking given a forum question

## Task B: forum questions ranking given a fresh question

## Task A: comment ranking given a fresh question (and a forum question)
