# ncdistribute - Nanocube Distribute process

Nanocube distribute abstracts multiple nanocube processes running somewhere into a single "larger" nanocube. The queries are handled by a master process, that dispatches each query to its children nanocubes and combines the results of all these dispatches.

A distribution rule file must be created in order to distribute the data through multiple nanocubes. The format of this file is:
  
    address:port [q] [X] 

where address:port is the address and the port of the machine running a daemon process, q indicates a query-only machine and X is the dataset porcentage going to that host (0 <= X <= 1).

Each one of the machines in the distribution rule file must be running a nanocube-daemon process. This process will create a nanocube child and receive the data from the distribute process. To run a daemon process:

    ./nanocube daemon [p]

where p is the port that the daemon process will wait for the connection message from the distribute process.

Once all daemons are running and a distribution rule file is created, the distribution process can be started, as following:

    ./nanocube distribute [-t <threads>] [-o] [-q <query-port>] [-b <block-size>] -h <hosts-filename>

where:

    -t <threads>,  --threads <threads>
    Number of threads for querying (mongoose)

    -o,  --query-only
    Only offer query.

    -q <query-port>,  --query <query-port>
    Query port.

    -b <block-size>,  --block <block-size>
    Block size, to be sent to each host.

    -h <hosts-filename>,  --hosts <hosts-filename>
    (required)  Distribution rule file

After the distribute process is started and all the dataset is distributed through all the nanocube children, the nanocube can be queries in the same fashion as a single nanocube process.