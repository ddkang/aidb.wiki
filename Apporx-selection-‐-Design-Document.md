1. Run TASTI engine to get proxy score for each blob.
2. Use square root proxy score as weight and do sampling.
3. Retrieve satisfied rows and all rows.
4. Calculate importance threshold, the length of sampling set is equal to the the number of rows in result table plus the number of blobs that don't have inference result.
<img width="466" alt="Screenshot 2023-11-21 at 11 46 03" src="https://github.com/ddkang/aidb/assets/43330557/c2ea6f2c-3d06-4808-bbad-d1932cce739e">
