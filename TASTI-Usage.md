# Introduction
TASTI is an index which is used to generate high-quality proxy scores via semantic similarity across embeddings.These scores can be used in existing proxy-based query processing algorithm (e.g. for aggregation, selection, inference services optimization, etc.). We have developed TASTI by employing the FPF algorithm to choose cluster representatives and utilizing the Vector Database to identify the closest cluster representatives for each data record. By evaluating the labels of these representatives and the distances of data records to them, TASTI efficiently generates a proxy score for each record. This is achieved without the need for query-specific training or extensive annotations.

We've also designed a limit engine that ranks data records based on their proxy scores. This sequential execution approach conserves resources by reducing the need for frequent deep learning model invocations.

# Quick Start
To use TASTI to generate proxy score, you need to have a vector database which store embeddings for each blob and a blob mapping table, which map blob keys to vector id.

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

# Detailed Documentation
## Supported Vector Database
A vector database is a specialized database designed to store and efficiently query high-dimensional vectors, enabling rapid retrieval of similar embeddings through Vector Search. Currently, we support three kinds of vector database.
| Vector Database | Features |
|----------|----------|
|  [FAISS](https://github.com/facebookresearch/faiss) |  Fastest. Local vector database. Default to return exact result. Support gpu |
|[Chroma](https://www.trychroma.com/)  | Local vector database. Using HNSW, doesn't return exact result|
| [Weaviate](https://weaviate.io/)  | Extremely slow when reading data from database. Online vector database. Doesn't return exact result|
You can use our interface to initialize vector database and insert data.
### Example usage
FAISS 
```ruby
from aidb.vector_database.faiss_vector_database import FaissVectorDatabase
data = pd.DataFrame({'id':[], 'values':[]}) # id: vector id, values: embedding value 
user_database = FaissVectorDatabase(index_path='./vector_database')
user_database.create_index(index_name='tasti', embedding_dim=128, recreate_index=True)
user_database.insert_data(index_name='tasti', data)
user_database.save_index(index_name='tasti') # this will save index into your local path
```

Chroma
```ruby
from aidb.vector_database.chroma_vector_database import ChromaVectorDatabase
data = pd.DataFrame({'id':[], 'values':[]}) # id: vector id, values: embedding value 
user_database = ChromaVectorDatabase(index_path='./vector_database')
user_database.create_index(index_name='tasti', recreate_index=True)
user_database.insert_data(index_name='tasti', data)
```

Weaviate
```ruby
url = ''
api_key = os.environ.get('WEAVIATE_API_KEY')
weaviate_auth = WeaviateAuth(url, api_key=api_key)
data = pd.DataFrame({'id':[], 'values':[]}) # id: vector id, values: embedding value 
user_database = WeaviateVectorDatabase(weaviate_auth)
user_database.create_index(index_name='tasti', recreate_index=True)
user_database.insert_data(index_name='tasti', data)
```

TASTI Index
TASTI utilizes the FPF algorithm to choose cluster representatives and leverages the Vector Database to identify the closest cluster representatives for each data record
