# What is NiFi?

Apache NiFi is an open-source tool for moving data between systems. You build a data flow in the browser by placing ready-made components on a canvas and connecting them, usually without writing code.

A flow collects data from a source, can change, filter or route it along the way, and delivers it to one or more destinations. It runs continuously, and you can watch the data move through each step.

## Why NiFi exists

Every organization has many systems that need each other’s data, and those systems rarely speak the same language. One produces files, another exposes an API, and a third expects messages in a queue.

The traditional answer is a custom script for each pair of systems. That works for a few connections. As they multiply, scripts fail unnoticed, data gets lost, and few people know how it all fits together.

NiFi replaces those scripts with one place to build, run and watch data movement. It began at the US National Security Agency, which released it as open source through the Apache Software Foundation in 2014. Today organizations in many industries use it.

## The idea behind NiFi

Think of a postal service. It collects parcels from many senders, sorts them, and delivers each one to the right address. It does not need to know why a parcel was sent, but it can tell you where it is.

NiFi does the same for data, guided by three ideas:

- **Visible:** a flow is a picture you can read, so everyone can see where data comes from and where it goes.
- **Reliable:** data is saved to disk as it moves, so it can wait safely when a destination is slow and survive a restart.
- **Traceable:** NiFi records what happened to each piece of data along the way.

## Example flow

This flow collects CSV files from an SFTP server, converts them to JSON and sends them to Kafka. Each box is one step, and the arrows show where the data goes next.

![Example flow: GetSFTP collects CSV files, ConvertRecord converts them to JSON, and PublishKafka sends them to a Kafka topic. Data that fails to convert or publish goes to PutFile, which saves it.](images/example-flow.svg)

Data that fails a step is saved separately, so someone can check it and send it again.

## When to use NiFi

**NiFi is a good fit for:**

- Moving data between systems, such as files, databases, APIs and message queues
- Light processing on the way: converting formats, filtering, enriching and routing
- Flows where you need to trace what happened to a specific piece of data

**Choose another tool for:**

- Heavy calculations, large joins or aggregations over time windows
- Long-term storage: NiFi moves data and does not serve as a database
- Running general application logic

## NiFi versions

- [NiFi 1](nifi-1.md)
- [NiFi 2](nifi-2.md)
