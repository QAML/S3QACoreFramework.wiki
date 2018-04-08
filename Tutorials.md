# How to deploy the pipeline on your own cluster

Here we explain how to deploy the S3QA on a cluster. The different modules (feature extraction, learning, and classification) have to be deployed in order to call them and do the corresponding computations afterwards.

Client machines communicate with the pipeline through a Broker. 
Therefore, after compiling and packaging the project files (see installation instruction in the [README.md](https://github.com/QAML/S3QACoreFramework) file), the following steps have to be followed. Note that, regardless of what you want to do, the feature extraction module must be deployed.

## Deploying the broker

This is the machine responsible for the communication between the service and the client. To deploy it, run the following command:
> java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar --start-broker -ip [machine_ip]

where [machine_ip] should be the IP address of the computer with the pipeline (do not add the brackets).

With the broker up, we are now ready to communicate with the server. Note that [machine_ip] will be the value we have to use in the rest of instructions.

## Deploying the feature extraction module

Deploying this module is necessary, regardless of what computation you want to perform). To do it run the following command:

> java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar --deploy-feature-extraction -ip [machine_ip] --queue-name feature_extraction --scaleout [threads] [-s -t -r]

where [threads] is the number of threads (e.g., 5), each one executing one instance of the pipeline, on the machine that the command has been launched on. In order to distribute the computation, the same command above can be executed on a different machine on the cluster (keeping the same name for the queue). Parameters -s, -t, and -r refer to the available similarities, parse trees, and ranking feature. Details on these representations are available [here](https://github.com/QAML/S3QACoreFramework/wiki/What-is-S3QA%3F).

## Deploying the learning module

If you want to learn, deploy the corresponding module as follows:

> java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar --deploy-learning -ip [machine_ip] --queue-name learning --feature-extraction-queue-names feature_extraction -s

In this case, the queue is "learning" and we are instructing it where to look at to extract the features form the dataset (--feature-extraction-queue-names)

## Deploying the classification module

Now, if you have a previously-computed model, you can classify new entries. To deploy the classification module, run:

> java -jar target/s3qa-uima-pipeline-core-0.0.1-SNAPSHOT.jar --dc -ip [machine_ip] --queue-name classification --feature-extraction-queue-names feature_extraction --model-file [path.to.local.file]

where [path.to.local.file] is a file in the client containing one single line: the name of the previously-computed  model file in the server.


***

Now that the cluster is up and the required modules are running, you can execute exactly the same commands as in [getting started](https://github.com/QAML/S3QACoreFramework/wiki/Getting-started), the difference being that now all the processing load is carried out on your cluster. Keep in mind that you need to use the same IP of the broker to send the jobs there.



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

