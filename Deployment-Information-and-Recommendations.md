# Production Server Hardware
**TODO**


# Throughput Tests
**TODO**


# Parallelization
**TODO**


# Timeline Specific Document Rasterization Requirements
The Timeline Document browsing app, uses a parallel pipeline which creates pdfs and pngs from the processed documents these are used by the Timeline browser to construct the view, and the Elasticsearch index is used for search. Not all deployments will require the Timeline app but where it is needed there are additional requirements, in particular a file-serving infrastructure.
 

