# ncmaster - Nanocube Master process

Nanocube master abstracts multiple nanocube processes running somewhere
into a single "larger" nanocube. The queries to a master process simply
dispatches each query to its children nanocubes and combines the results
of all these dispatches.
