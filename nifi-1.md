# NiFi 1

NiFi 1 is the first major version of Apache NiFi. It lets you move data between systems by drawing the path on screen, and it covers the whole job: collecting data, changing it along the way, delivering it and tracking what happened.

## What NiFi 1 gives you

**Build flows visually.** You work in the browser, on an open area called the canvas. You place steps on it and connect them with arrows, and the result is a working data flow.

**Start from ready-made steps.** Each step is called a processor, and NiFi 1 comes with hundreds of them. They read files, query databases, call APIs, convert formats and much more. If you need something special, developers can write new processors in Java.

**Keep data safe on the way.** Every connection between two processors has a queue. When the next step is busy or stopped, data waits there instead of getting lost.

**See what is happening.** The canvas shows how much data enters and leaves each processor while the flow runs. You can also look up a single piece of data and see every step it went through.

**Organize and reuse your work.** Related processors can be placed together in a process group, which works like a folder. You can save part of a flow as a template and use it again elsewhere.

**Change flows while they run.** You can stop one processor, update its settings and start it again. The rest of the flow keeps working.

## NiFi 1 and NiFi 2 side by side

Both versions share the same basic idea: processors, connections and a canvas. They differ in the tools around it.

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

## Which one should you choose?

NiFi 1 is a capable version, and flows already built on it keep running. If you are starting something new, choose [NiFi 2](nifi-2.md): it works on the same ideas, and it is the version that still receives new features and regular security fixes.
