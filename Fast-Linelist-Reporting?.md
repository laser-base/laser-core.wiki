# Objective

We need to be able to report every single new infection event in a simulation, for some users and use cases. Each new infection record will consist of probably 4 elements:

- Simulation Time
- Agent ID
- Agent Age
- Agent Node

We'll want this written out to a file at the end of the sim.

# Problem

The challenge is that this type of thing, adding rows continuously to a table/dataframe of unknown initial size, is kind of contrary to the LASER approach which seeks to make things fast first and foremost by being very clever and careful with memory management. Appending items to a list, or really a set of lists, is very easy from a programming point of view, but has a memory cost. As GPT puts is:

> Continuously appending to a list that grows to 50 million entries is inefficient in memory management because Python lists are dynamically resized arrays. Each time the list exceeds its current capacity, the list needs to allocate a new, larger block of memory and copy the existing elements over. While Python tries to minimize reallocations by over-allocating space (usually growing by a factor of around 1.125x), these reallocations still result in memory fragmentation and copying overhead. Moreover, lists store references to objects, so the memory cost scales with both the list size and the objects themselves, leading to further inefficiencies when managing very large lists over time.

Another key factor is that LASER's core design consists of highly parallelizable functional code blocks that operate simultaneously on the same indices of multiple arrays. Whenever these functional units need to write to a shared memory block, such as a common report, it introduces a blocking operation that slows down execution. While we can mitigate this somewhat by using thread-local arrays—writing their contents to the 'global' array at the end of the function—this approach adds complexity and remains suboptimal. Allocating a unique section of the report array to each thread isn't feasible, unless we first calculate the number of new infections per node and then partition the report and threads by node.

# Scoping the Problem

A test simulation of 100 million agents over 5 years in North Nigerian showed we might get almost 60 million new infections. Obviously this number could vary widely but it's the figure I chose to work with here to get some kind of rational scoping of extent.

# Approach(es)

## Properties as Reports

For this reason, it might be preferable to add some dynamic properties to our agents for the purposes of reporting. For example, we could add properties ```age_at_infection```, ```time_at_infection```, and ```node_at_infection``` and update these with the appropriate values when an agent is infected.

Then we write the entire population dataframe to disk at the end as an hdf5 file and the user post-processes the line-list columns as needed.

### Results

This approach works and is very fast, adding at most 10 seconds to 7 minute simulation. The problem is that with Cholera, we have temporary immunity and individuals can get re-infected, so each agent could have, say, 5 (or more) infections. Do we have to have 3 columns per infection? The vast majority of those extra columns would be wasted memory. And probably a number of infections column to help us quickly use the right now, but that will also add some runtime cost.

## Clever Ways to Write Many Rows Fast

We tested 3 different approaches to writing 57 million 4-column records to memory and at some point to disk. We ran these tests completely outside of LASER, in order to understand best case scenario from the data writing itself.

(All implementations provided by GPT4)

### Memory-Mapped Files

The first approach was to use memory-mapped files. Using a memory-mapped file allows for faster continuous appending by avoiding costly memory reallocations, leveraging direct disk access to reduce I/O overhead, and efficiently scaling through the operating system's paging mechanism without pre-allocating all memory upfront

```
(imports)

# Define the record format
record_format = 'I I f I'  # Timestep (int), Individual ID (int), Age (float), Node ID (int)
record_size = struct.calcsize(record_format)

# Number of records for the demo
num_records = 57_000_000

# Create or open a memory-mapped file
file_name = 'simulation_data_large.dat'
with open(file_name, 'wb') as f:
    # Pre-allocate space for 4 million records
    f.truncate(record_size * num_records)

with open(file_name, 'r+b') as f:
    # Memory-map the file
    mmapped_file = mmap.mmap(f.fileno(), 0)

    # Function to add a new record
    def add_record(timestep, individual_id, age, node_id, position):
        record = struct.pack(record_format, timestep, individual_id, age, node_id)
        mmapped_file[position:position + record_size] = record

    # Example: write random records
    for timestep in range(num_records):
        individual_id = random.randint(0, int(1e8))
        age = random.uniform(0, 100)
        node_id = random.randint(0, 99)
        position = timestep * record_size  # Calculate position in file
        add_record(timestep, individual_id, age, node_id, position)

    # Seek back to the start of the file to read and print the first 10 records
    mmapped_file.seek(0)
    for _ in range(10):
        record = mmapped_file.read(record_size)
        unpacked = struct.unpack(record_format, record)
        print(unpacked)

    # Close the memory-mapped file
    mmapped_file.close()
```

This took several minutes but got down to ~2.5 minutes when using batched writing (not shown). It's not clear yet whether batched writing is relevant to our actual use case without adding too much complexity.

### SQLite

The second approach was to rely on SQLite since this is a system inherently designed around solving this type of problem.

```
import sqlite3
import numpy as np
import time

# Number of records for the demo
num_records = 57_000_000

# Batch size for writing records
batch_size = 1_000_000

# Start timing
start_time = time.time()

# Connect to an in-memory SQLite database
conn = sqlite3.connect(':memory:')
cursor = conn.cursor()

# Create a table to store the data
cursor.execute('''
    CREATE TABLE simulation_data (
        timestep INTEGER,
        individual_id INTEGER,
        age REAL,
        node_id INTEGER
    )
''')

# Function to insert a batch of records
def insert_batch_records(timesteps, individual_ids, ages, node_ids):
    records = list(zip(timesteps, individual_ids, ages, node_ids))
    cursor.executemany('INSERT INTO simulation_data VALUES (?, ?, ?, ?)', records)

# Loop to generate and insert records in batches
for batch_start in range(0, num_records, batch_size):
    batch_end = min(batch_start + batch_size, num_records)
    current_batch_size = batch_end - batch_start

    # Generate random data for the batch using numpy for efficiency
    timesteps = np.arange(batch_start, batch_end, dtype=np.uint32)
    individual_ids = np.random.randint(0, int(1e8), current_batch_size, dtype=np.uint32)
    ages = np.random.uniform(0, 100, current_batch_size).astype(np.float32)
    node_ids = np.random.randint(0, 100, current_batch_size, dtype=np.uint32)

    # Insert the batch into the database
    insert_batch_records(timesteps, individual_ids, ages, node_ids)

# Commit the transaction (though it's not necessary in an in-memory database)
conn.commit()

# End timing
end_time = time.time()
print(f"Time taken for 57 million records using SQLite: {end_time - start_time:.2f} seconds")

# Optional: Query the data to verify
cursor.execute('SELECT COUNT(*) FROM simulation_data')
print(f"Number of records in the table: {cursor.fetchone()[0]}")

# Close the connection
conn.close()
```

This ran in about 2.5 minutes also.

### Virtual Memory

This approach is based on an insight from Christopher Lorton. It's actually pretty convergent with the first approach.

> Reserve large amounts of memory through the virtual memory system and then only realizing the memory that we actually need. For example - reserve space for 1B reports, virtually, but then only actualize pages in memory as needed. I think we can create a "virtual" NumPy array for this. That is, NumPy supports wrapping its metadata around a user allocated chunk of memory so we can do the "allocation" and NumPy will surface the memory as an ndarray. 

```
import numpy as np
import mmap
import os
import random

# Define the number of records
num_records = 57_000_000  # 57 million records
max_records = int(1e9)    # Allocate space for up to 1 billion records

# Define the data structure: (timestep, individual id, age, node id)
dtype = np.dtype([('timestep', 'u4'), ('individual_id', 'u4'), ('age', 'f4'), ('node_id', 'u4')])

# Calculate the total size for 1 billion records (virtual allocation)
total_size = max_records * dtype.itemsize

# Create a memory-mapped file or use an anonymous memory region
with open('/dev/zero', 'r+b') as f:
    # Create the memory-mapped region
    mem_map = mmap.mmap(f.fileno(), total_size, access=mmap.ACCESS_WRITE)

    # Create a NumPy array backed by this memory map
    arr = np.ndarray(shape=(max_records,), dtype=dtype, buffer=mem_map)

    # Fill in the first 57 million records with random data
    for i in range(num_records):
        timestep = random.randint(0, 10000)  # Random timestep
        individual_id = random.randint(0, int(1e8))  # Random individual ID
        age = random.uniform(0, 100)  # Random age between 0 and 100
        node_id = random.randint(0, 99)  # Random node ID between 0 and 99

        # Write the record to the memory-mapped array
        arr[i] = (timestep, individual_id, age, node_id)

    # You can now access `arr[:num_records]` as the first 57 million records.
    # For example, printing a few random records:
    print(arr[:10])  # Display first 10 records as a test

```

This also took about 2.5 minutes to complete.


# Conclusions

None of the non-property approaches seem to be fast enough for LASER with the quantity of recording we'll need to do. The property approach seems preferable if we have a single infection per agent. Perhaps some hybrid approach which records the first infection in the property and reinfections in a report, which will probably be a few million records instead of tens of millions, will be the best solution?

We're also going to explore a Python/C hybrid solution. Some prototypes in pure C are very fast (mere seconds) suggesting that if we can move as much functionality as possible into a ctypes module we may get what we need. 