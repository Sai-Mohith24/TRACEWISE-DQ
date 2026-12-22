# One image for the Spark master, the workers and Jupyter, so that all of them run the same versions
FROM eclipse-temurin:21-jre-noble
RUN apt-get update && apt-get install -y --no-install-recommends python3 python3-venv procps && rm -rf /var/lib/apt/lists/*
RUN python3 -m venv /opt/env && /opt/env/bin/pip install --no-cache-dir pyspark==4.3.0 sqlglot==30.41.0 gradio==6.34.0 pymongo==4.* pandas==2.3.3 matplotlib==3.11.2 jupyterlab==4.*
ENV PATH=/opt/env/bin:$PATH PYSPARK_PYTHON=/opt/env/bin/python SPARK_HOME=/opt/spark
RUN ln -s "$(/opt/env/bin/python -c 'import pyspark, os; print(os.path.dirname(pyspark.__file__))')" /opt/spark
# The base image already has this normal user, with id 1000
USER ubuntu
WORKDIR /work
