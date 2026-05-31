# 1.Purpose of the Endpoint
This endpoint processes a CSV file containing multiple transactions

it performs:
*  Data Parsing(CSV to DataFrame)
*  Prediction using a trained ML Pipeline
*  DB persistence of transactions and predictions
*  response formatting for frontend consumption
# 2.Initial Implementation Characteristics
* used pandas.iterrow() for row by row handling 
* Each transaction was individually instantiated and added to SQLalchemy Session
* Predictions were mapped in a second loop
* Multiple commits
* ORM handled all persistence logic
# 3.Identified Bottlenecks
* Row by row iteration 

 -inefficent for large datasets
* ORM per object handling
 
-each .add() incurs session tracking cost
* Database write latency
 
-Majority of execution time - 90%
 
-above 2s for 1000 row dataset
* Redundant loops

 -separate loops for transaction creation and prediction linking
# 4.Implemented solutions
* Replaced .add() calls with single db.add_all(db_transactions)
* Introduced db.flush() to assign prediction Ids before prediction creation
* Batch creation of:

-transaction objects

-predictionresult objects
* Reduced ORM overhead by eliminating per-row session operations
# 5.Performance impact
* Reduced endpoint latency from ~2300 ms to ~350 ms
* Database portion reduced, but still dominant ~300 ms
* Confirmed DB write operations are primary bottleneck
# 6.Conclusion
* Significant performance improvement through batching and ORM optimization 
* Endpoint is now significantly more efficient
* Further optimizations likely lie in database level and architectural changes rather than Python logic 