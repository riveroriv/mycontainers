FROM openjdk:11-slim

ENV SPARK_VERSION=3.3.3 \
    HADOOP_VERSION=3 \
    SCALA_VERSION=2.12.15 \
    CONNECTOR_VERSION=3.3.0

# Instala dependencias
RUN apt-get update && apt-get install -y curl unzip bash && rm -rf /var/lib/apt/lists/*

# Descarga e instala Spark
RUN curl -L https://archive.apache.org/dist/spark/spark-${SPARK_VERSION}/spark-${SPARK_VERSION}-bin-hadoop${HADOOP_VERSION}.tgz \
    | tar xz -C /opt/ && \
    ln -s /opt/spark-${SPARK_VERSION}-bin-hadoop${HADOOP_VERSION} /opt/spark

ENV SPARK_HOME=/opt/spark
ENV PATH="$SPARK_HOME/bin:$PATH"

# Descarga el conector Cassandra para Spark (compatible con Scala 2.12 y Spark 3.3)
RUN mkdir -p $SPARK_HOME/jars && \
    curl -L -o $SPARK_HOME/jars/spark-cassandra-connector.jar \
    https://repo1.maven.org/maven2/com/datastax/spark/spark-cassandra-connector_2.12/${CONNECTOR_VERSION}/spark-cassandra-connector_2.12-${CONNECTOR_VERSION}.jar

# Puerto por defecto del driver Spark
EXPOSE 4040

WORKDIR /opt/workdir
