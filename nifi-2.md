# NiFi 2

NiFi 2 is everything people like about NiFi, rebuilt for the way teams work today. The canvas, the processors and the reliability are all still here. Around them you get Python, a modern interface, safer flows and a version that keeps improving.

## Why you will want NiFi 2

**Write processors in Python.** When no ready-made processor fits, you can build your own in Python and use its libraries for data, text or machine learning. You no longer need to be a Java developer to extend NiFi.

**Work in a modern interface.** The interface was rebuilt from the ground up, with dark mode included. You can also copy part of a flow and paste it into a different NiFi environment.

**Treat a group of steps as one.** With stateless mode, a process group can succeed or fail as a single unit. If one step fails, the whole group rolls back, so you avoid half-finished results.

**Catch mistakes early.** Flow analysis rules check flows against agreed standards while you build. Problems show up on the canvas instead of in production.

**Keep flows in Git.** NiFi 2 connects directly to GitHub, GitLab, Bitbucket and Azure DevOps. Flows get the same history and review process as code.

**Build on something that keeps growing.** NiFi 2 receives new features and fixes regularly. [Version 2.13](https://cwiki.apache.org/confluence/display/NIFI/Release+Notes), released in November 2026, is the thirteenth feature release since 2.0 arrived in November 2024.

## NiFi 1 and NiFi 2 side by side

| | NiFi 1 | NiFi 2 |
| --- | --- | --- |
| Custom processors | Java | Java and Python |
| Interface | Classic | Rebuilt, with dark mode |
| Reusing flows | Templates and flow definitions | Flow definitions, with copy and paste between environments |
| Environment settings | Variables and parameters | Parameters |
| Flow standards | Checked by people | Checked automatically by rules |
| Version control | Mainly NiFi Registry, a separate service | Direct connection to Git services |
| Cluster coordination | ZooKeeper | ZooKeeper or Kubernetes |
| Java version | 8 or later | 21 or later |
| Apache support | [Ended December 2024](https://nifi.apache.org/download/) | Active |

## If you already use NiFi 1

What you know carries over. To move, follow three steps, with [Apache’s migration guide](https://cwiki.apache.org/confluence/display/NIFI/Migration+Guidance) for the details:

1. Upgrade to version 1.28.
2. Replace variables, templates and removed processors, and rebuild custom Java processors.
3. Test your flows on NiFi 2 before you switch.

## Which one should you choose?

If you have the choice, choose NiFi 2. You keep what made [NiFi 1](nifi-1.md) great, gain better tools for building flows, and start on the version that is actively supported.
