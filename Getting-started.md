# Download

one minimal jar executable without needs to download anything else ready to be executed (only English is fine)

#         Running S3QA

Link to the SemEval data to download and ready to be used in our Jar→ ask salvatore if it is ready.

Simple <Question, Comment> classifier

need to use just simple features

Simple <Question, Question> classifier

need to use just simple features

<!--#         Generating Input Data
        KeLP for developers
            Using KeLP via Maven
            A first linear model
            A first kernel-based model
-->


# Deploy the Pipeline

0. go to project folder

1. Run the Broker
1.1. java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar --start-broker

2. Deploy the Feature Extraction, Learning and Classification modules
2.1.  /export/alt02/jdk1.8.0_91/bin/java -jar target/s3qa-uima-pipeline-co-0.0.1-SNAPSHOT.jar --deploy-feature-extraction -ip 127.0.0.1 --queue-name feature_extraction --scaleout 5 -s -t -r

3. Deploy the Learning pipeline
3.1. /export/alt02/jdk1.8.0_91/bin/java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar --deploy-learning -ip 127.0.0.1 --queue-name learning --feature-extraction-queue-names feature_extraction -s

4. Run the pipeline
4.1. /export/alt02/jdk1.8.0_91/bin/java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar -l --input-file src/test/resources/data/XML/SemEval/English/SemEval2016-Task3-CQA-QL-dev.xml --output-file output_model --queue-name learning -rt qr -ip 127.0.0.1

