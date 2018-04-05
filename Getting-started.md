In order to give an idea of the capabilities of our pipeline, we are running an instance on our server and we show how to use the S3QACore Framework to invoke it from a client machine.

# Preliminaries <!-- : compiling the source code locally-->
Before testing the following examples, the project needs to be installed (see instructions in the README.md file).
<!--
Once the project has been cloned from github, in order to create a jar, type the following commands
> mvn compile
> mvn package -D skipTests
-->
At the end, the following file should have been created: target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar

# Example 1: Invoking the S3QA Pipeline deployed on our cluster for creating the representation of the data

Assuming to be in the main folder of the project, the following command creates the feature representation of the [ConvKN team](http://www.aclweb.org/anthology/S16-1138) submission at [SemEval 2016 task 3-B](http://alt.qcri.org/semeval2016/task3/) competition:

> java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar -ef --input-file src/test/resources/data/XML/SemEval/English/SemEval2016-Task3-CQA-QL-train.xml --output-file convkn-semeval16-3B-train.klp -ip cqa.iyas.qcri.org -qn featureExtractionScaleout20 -rt qr

The jar executes the class Starter.java, which provides a convenient interface to invoke the functionalities of the pipeline. The option -ef indicates that feature extraction will be performed, -ip is the address of the  machine where the pipeline is deployed, -qn is the name of the remote queue where the request will be sent (there might be more than one service deployed on the same remote cluster), -rt is the task, semeval task 3-B is a question re-ranking task. 
The representation are saved on file "convkn-semeval16-3B-train.klp" in [KeLP](http://www.kelp-ml.org/) format.

# Example 2: Invoking the S3QA Pipeline deployed on our cluster for performing learning and classification

Learning can be invoked with the following command:
> java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar -l -ip cqa.iyas.qcri.org -qn convknLearning -if src/test/resources/data/XML/SemEval/English/SemEval2016-Task3-CQA-QL-train.xml -of convknModel -rt qr

Finally, classification can be invoked with the following command:
> java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar -c -if src/test/resources/data/XML/SemEval/English/SemEval2016-Task3-CQA-QL-test.xml -ip cqa.iyas.qcri.org -of scores -qn convknClassification -rt qr

<!-- 
scaleout=1 168.707 seconds
scaleout=20 13.177 seconds
# The Starter class
Describe its options here?

Link to the SemEval data to download and ready to be used in our Jar→ ask salvatore if it is ready. 
Simple <Question, Comment> classifier

need to use just simple features


Simple <Question, Question> classifier

need to use just simple features
-->
<!--#         Generating Input Data
        KeLP for developers
            Using KeLP via Maven
            A first linear model
            A first kernel-based model

deploy pipeline on server (on altcluster02)
3.1. /export/alt02/jdk1.8.0_91/bin/java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar -dl -fqn featureExtractionScaleout20 -ip 10.2.5.64 -qn convknLearning -r -s -t

> cat convknModel
> 1522855397350.mdl

/export/alt02/jdk1.8.0_91/bin/java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar -dc -fqn featureExtractionScaleout20 -ip 10.2.5.64 -qn convknClassification -mf 1522855397350.mdl



-->

<!--
# A first example

1. Run the Broker: java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar --start-broker
2. Deploy the Feature Extraction, Learning and Classification modules: /export/alt02/jdk1.8.0_91/bin/java -jar target/s3qa-uima-pipeline-co-0.0.1-SNAPSHOT.jar --deploy-feature-extraction -ip 127.0.0.1 --queue-name feature_extraction --scaleout 5 -s -t -r
3. Perform feature extraction. From the client machine type: /export/alt02/jdk1.8.0_91/bin/java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar -ef --input-file src/test/resources/data/XML/SemEval/English/SemEval2016-Task3-CQA-QL-dev.xml --output-file dataset.klp --queue-name feature_extraction -ip 127.0.0.1 -rt qr


# Deploy the Pipeline

0. go to project folder

1. Run the Broker
2. Deploy the Feature Extraction module
3. Deploy the Learning module
3.1. /export/alt02/jdk1.8.0_91/bin/java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar --deploy-learning -ip 127.0.0.1 --queue-name learning --feature-extraction-queue-names feature_extraction -s

4. Run the pipeline
4.1. /export/alt02/jdk1.8.0_91/bin/java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar -l --input-file src/test/resources/data/XML/SemEval/English/SemEval2016-Task3-CQA-QL-dev.xml --output-file output_model --queue-name learning -rt qr -ip 127.0.0.1
-->
