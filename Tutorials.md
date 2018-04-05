# How to deploy the pipeline on your own cluster

Client machines communicate with the pipeline through a Broker. 
Therefore, after compiling and packaging the project files (see installation instruction in the README.md file), the first task is to deploy the broker

> java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar --start-broker


<!--
In order to compute representation for 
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

# Setting up a new dataset

# Learning and Classifying 

## With different parameters

## With different kernels

-->
<!--# Where can I find more examples ? -->

