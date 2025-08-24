import pandas as pd
from pyspark.sql import SparkSession

# Criar uma sessão Spark
spark = SparkSession.builder.appName("Big Data").getOrCreate()

# Carregar um conjunto de dados
df = spark.read.csv("dados.csv", header=True, inferSchema=True)

# Realizar uma análise de dados
df.groupBy("categoria").count().show()

# Salvar os resultados em um arquivo
df.write.csv("resultados.csv"),
