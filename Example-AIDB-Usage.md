```python
############################Setup Phase################################
from aidb.datasources import AwsS3DataSource
from aidb.blobindex import ImageBlobIndex
from aidb.embedding import CohereEmbedding
from aidb.vector_store import PineCone
from aidb.engine import AidbEngine

RDBMS_URL = "postgres://localhost:///"


data_source = AwsS3DataSource("s3://inspection-images/", extension_filter=[".jpg", ".png"])

image_blob_index = ImageBlobIndex(data_source)
"""
auto populate the blob table with

<file_name, file_path, created_at, ...>

populate the blob table 

"""
image_blob_index.create_index(RDBMS_URL)

"""
embedding model 
"""
embedding_model = CohereEmbedding()


vector_store = PineCone(image_blob_index, embedding_model)
"""
each blob entry is embedded and inserted in the vector store
"""
vector_store.create_index()

############################Inference Phase################################

aidb_engine = AidbEngine(RDBMS_URL)

aidb_engine.execute_query("SELECT * FROM objects where created_at > 22-01-2013")


```