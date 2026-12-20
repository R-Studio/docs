# Limits & Requests
## Recommendation
Many people think they need CPU limits on Kubernetes but this isn't true. In most cases, Kubernetes CPU limits do more harm than help.  

Many people think you need limits to prevent one pod from interfering with another pod. This is not true! You can remove Kubernetes CPU limits and still prevent a CPU hungry pod from causing CPU starvation! The trick is to just define CPU requests. Disable your CPU limits! If you give all your K8s pods accurate CPU requests, then no-one can throttle them because CPU is reserved for them if they need it. This has nothing to do with limits.   

Memory is different because it is non-compressible - once you give memory you can't take it away without killing the process.

> Tim Hockin (one of the original Kubernetes maintainers at Google) has recommended not to set CPU limits for years. 

Sources:

- https://home.robusta.dev/blog/stop-using-cpu-limits
- https://github.com/robusta-dev/alert-explanations/wiki/CPUThrottlingHigh-(Prometheus-Alert)
- https://www.youtube.com/watch?v=KCFFZ_qfKXk
- https://www.perfectscale.io/blog/kubernetes-cpu-limits

### Decision Drivers
* Wasted resources (resources that nobody is allowed to use)
* CPU throttling (which results in increased latencies)

### Considered Options
* Setting no limits and requests on CPU and memory
* Setting only requests on CPU and memory
* Setting limits and requests on CPU and memory
* Setting limits and requests on memory and setting only requests on CPU

### Pros and Cons of the Options
* Setting no limits and requests on CPU and memory
    * Pro: 
        * No effort to set and optimize this from time to time
    * Cons: 
        * Pods gets assigned the QoS class of "BestEffort" (Wild west)
        * Memory can increase until it Kubernetes kills other pods or itself (OOMKill = Out Of Memory kill)
* Setting only requests on CPU and memory
    * Pro: 
        * Less effort to set and optimize this from time to time
    * Cons: 
        * Memory can increase until it Kubernetes kills other pods or itself (OOMKill = Out Of Memory kill)
* Setting limits and requests on CPU and memory
    * Pro: 
        * Memory can increase until the pod reaches his memory limit and gets killed (OOMKill = Out Of Memory kill), should normaly not affect other pods
        * It works with Horizontal Pod Autoscaler (HPA)
    * Cons: 
        * Big effort to set or optimize this from time to time
        * Wasted CPU resources that nobody is allowed to use
* Setting limits and requests on memory and setting only requests on CPU
    * Pro: 
        * The latency of applications is lower
        * No wasted CPU resources that nobody is allowed to use
        * Memory can increase until the pod reaches his memory limit and gets killed (OOMKill = Out Of Memory kill), should normaly not affect other pods
    * Cons: 
        * Big effort to set or optimize this from time to time
        * It does not works with Horizontal Pod Autoscaler (HPA)

### Decision Outcome
Whenever possible, follow the recommendations below.

#### In Non-Prod Clusters
**For CPU**

- Use CPU requests for everything
- Make sure CPU requests are accurate (in minimum approximately the average consumption)
- Do not use CPU limits.

**For Memory**

- Always use memory limits
- Always use memory requests (in minimum approximately the average consumption)

#### In prod Clusters
For productive clusters the same applies as for non-prod clusters, but the following is additionally very important.

**For Memory**

- Always set your memory requests equal to your limits

#### Exception
If an application uses the Horizontal Pod Autoscaler (HPA), a CPU limit must be set so that it can calculate the utilization and trigger the scaling at all.

#### Consequences
If the decision not to set CPU limits leads to stability problems, we can consider whether we still want to set CPU limits but to a very large value so that the pod will normally hardly or never be throttled.

### More Information
- [KRR](https://github.com/robusta-dev/krr) can help to setting the limits and requests correctly



## Stress Test

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: stress-test
spec:
  selector:
    matchLabels:
      name: stress-test
  template:
    metadata:
      labels:
        name: stress-test
    spec:
      containers:
      - name: stress-ng
        image: colinianking/stress-ng
        command: ["/bin/sh", "-c"]
        args: [ "stress-ng --cpu 0 --timeout 60s --metrics" ]
 #       resources:
 #         limits:
 #           memory: 200Mi
 #         requests:
 #           cpu: 100m
 #           memory: 200Mi
```

### Arguments

- `stress-ng`: The command itself, indicating the use of the stress-ng tool.
- `-cpu <number_of_cpus>`: Specifies the CPU stress test, where `<number_of_cpus>` the desired number of CPU workers to stress. (0 = using all available CPU)
- `--cpu-load <percentage>`: Specifies the percentage of CPU load to be generated. Replace `<percentage>` with the desired value, such as 50 for 50% CPU load.
- `--all 0`: Specifies that stress should be applied to all available stressors. This includes CPU, memory, I/O, and other stressors depending on the system.
- `--timeout <duration_in_seconds>`: Sets a time limit for the stress test, `<duration_in_seconds>` representing the duration for which the stress test should run.
- `--sequential`: Indicates that the stress-ng workload will be applied sequentially.

[GitHub Repo](https://github.com/ColinIanKing/stress-ng)

[Source & Guide](https://www.geeksforgeeks.org/how-to-impose-high-cpu-load-and-stress-test-on-linux-using-stress-ng-tool/)