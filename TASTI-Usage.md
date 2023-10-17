# Introduction
TASTI is an index which is used to generate high-quality proxy scores via semantic similarity across embeddings.These scores can be used in existing proxy-based query processing algorithm (e.g. for aggregation, selection, inference services optimization, etc.). We have developed TASTI by employing the FPF algorithm to choose cluster representatives and utilizing the Vector Database to identify the closest cluster representatives for each data record. By evaluating the labels of these representatives and the distances of data records to them, TASTI efficiently generates a proxy score for each record. This is achieved without the need for query-specific training or extensive annotations.

We've also designed a limit engine that ranks data records based on their proxy scores. This sequential execution approach conserves resources by reducing the need for frequent deep learning model invocations.

### To use TASTI to generate proxy score, you need to have a vector database which store embeddings for each blob and a blob mapping table, which map blob keys to vector id.

### Initialize TASTI Index

```
from aidb.vector_database.tasti import Tasti 
tasti_index = Tasti(index_name, blob_ids, self.user_database, nb_buckets, percent_fpf, seed)
*  param index_name: vector database index name
*  param blob_ids: blob index in blob table, it should be unique for each data record
*  param vector_database: initialized vector database, currently support FAISS, Chroma or Weaviate
*  param nb_buckets: number of buckets for FPF, it should be same as the number of buckets for oracle
*  param percent_fpf: percent of randomly selected buckets in FPF
*  param seed: random seed
*  param reps: representative ids
```

### Create an engine
```
from aidb.engine import Engine
engine = Engine(db_url, debug=False, blob_mapping_table_name=blob_mapping_table_name, tasti_index=tasti_index)
*  param db_url: the url of normal database
*  param blob_mapping_table_name: the blob mapping table
*  param tasti_index: initialized tasti index
```