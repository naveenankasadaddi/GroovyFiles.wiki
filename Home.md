<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
</head>
<body>
    <h1>How it works ???</h1>
    <h2>gb4gb will works in the following way :</h2>
    <p>
        1.The data source for the gb4gb application is other Glassbeam servers which will send the logs to the kafka servers.
        Here logback.xml file need to present in conf directory of an applications,from where you need to stream the logs.
        Following are the variables which must be defined in the run file of the application. logback.xml will uses these variables.
    </p>
        <p>GBEnvironment: Set to the required environment</p>
        <p>GBLevel : Log level. If don't want to stream then set it to OFF.</p>
        <p>GBTopic : Gbforgb kafka topic name.</p>
        <p>GBKafkaServer : Kafka server with port with comma separated.</p>
        <p>GBEnvironment: It can be set to production(gbp), stage(gbt) or development(gbd)</p>
        <p>GB4GB_KAFKA_SECRETID: If kafka broker need ssl authentication then provide aws kms key to get keystore password</p>
        <p>GB4GB_KAFKA_KEYSTORE_LOCATION: Keystore location full path </p>
    <p>Eg:</p>
        <p>GBEnvironment="gbt"</p>
        <p>GBLevel="ERROR" # Set to OFF if you don't want to stream logs to gbforgb</p>
        <p>GBTopic="GbforGb" # Set to gbforgb kafka topic</p>
        <p>GBKafkaServer="gbt-kafka-11.ec2-east1.glassbeam.com:9093,gbt-kafka-12.ec2-east1.glassbeam.com:9093,gbt-kafka-13.ec2-east1.glassbeam.com:9093" # Point this to gbforgb kafka servers or set GBLevel to OFF</p>
        <p>GB4GB_KAFKA_KEYSTORE_PASSWORD="0rch3sys@123"</p>
        <p>GB4GB_KAFKA_KEYSTORE_LOCATION="/ebs/keys/javasecurity/gbfedramp_private_cert.p12"</p>
        <p>GB4GB_KAFKA_TRUSTSTORE_PASSWORD="0rch3sys@123"</p>
        <p>GB4GB_KAFKA_TRUSTSTORE_LOCATION="/ebs/keys/javasecurity/catruststore.p12"</p>
        <p>2.Producer will send the logs to defined kafka servers after restarting the specific applications if you modified.  </p>
        <p>To check the kafka topic you can use the following command:</p>
        <p>
        <b>kafka-console-consumer.sh --bootstrap-server <kafka-server> --topic <topic-name> --from-beginning --property print.key=true --property key.separator="-" --consumer.config command.conf</b>
        </p>
        <p>The following command can be used in gbt-kafka-11 </p>
        <p><b>/ebs/kafka/current/bin/kafka-console-consumer.sh --bootstrap-server gbt-kafka-11.ec2-east1.glassbeam.com:9093 --topic GbforGb --from-beginning --property print.key=true --property key.separator="-" --consumer.config /ebs/kafka/fedramp/current/config/command.conf</b></p>
        <p>Suppose if you want to search for specfic server logs you can use the following command</p>
        <p><b>/ebs/kafka/current/bin/kafka-console-consumer.sh --bootstrap-server gbt-kafka-11.ec2-east1.glassbeam.com:9093 --topic GbforGb --from-beginning --property print.key=true --property key.separator="-" --consumer.config /ebs/kafka/fedramp/current/config/command.conf | grep -i "gb4gb-h2-01"</b></p>
        <p>3.GB4GBStream need be up and running in the gb4gb server(gb4gb-lcp-01).GB4GBStream application will uses the logs from the kafka severs and create the bundles.These bundles will be saved in this directory <b>/ebs/kafka/kafka_gb4gb-2.3.0/permanent/</b>.The LcpBatchWithRules will pickup the bundles from this directory and parse the bundles .</p>
        <p>4.The LcpBatchWithRules must be up and running befor we start GB4GBStream service.LcpBatchWithRules will pickup  the bundles from the <b>/ebs/kafka/kafka_gb4gb-2.3.0/permanent/</b> and parse the bundles.</p>
        <p>5.After this the log files will go to cassandra and solr nodes </p>
        <p>6 You can verify this in UI by using this link <a href="https://gbforgbui.glassbeam.com/">https://gbforgbui.glassbeam.com/</a> under GbforGb product </p>

</body>
</html>