This page is for links, articles, tips and tricks related to performance characterization, limitations and improvements for the Hyperledger Fabric and Go-language chaincodes.

Included Articles:
* [Profiling the Hyperledger Fabric](#profiling-the-fabric)
* [Cumulative Run-Time Silos in Go `pprof` CPU Profiles](#CPU-silos)
* [How to Reduce CPU Run-Time Spent in `runtime.morestack`](#morestack)

*All trademarks and registered trademarks that appear on this page are
the property of their respective owners, and are used for identification
purposes only*.

***

<a name=profiling-the-fabric></a>
# Profiling the Hyperledger Fabric

The Hyperledger fabric `peer` includes support for profiling services over HTTP. These services are based on, and documented with, the Go
[net/http/pprof](https://golang.org/pkg/net/http/pprof) package. The server recognizes all of the endpoints documented with the Go package, however they do not all "work" by default [as explained further below](#other-profiling).

The `peer` profile server runs on TCP port 6060 by default, and is disabled by default. The server can be enabled by setting the `peer.profile.enabled` variable to `true` in the `core.yaml` file, or by setting `CORE_PEER_PROFILE_ENABLED=true` in the environment. The setting to change the HTTP address/port is `peer.profile.listenAddress` or `CORE_PEER_PROFILE_LISTENADDRESS`.

For background and reference, here are a couple of links to articles about Go profiling:

* [https://blog.golang.org/profiling-go-programs](https://blog.golang.org/profiling-go-programs)
* [https://software.intel.com/en-us/blogs/2014/05/10/debugging-performance-issues-in-go-programs](https://software.intel.com/en-us/blogs/2014/05/10/debugging-performance-issues-in-go-programs)


## CPU Profiling

Assume that a peer is running locally with profiling enabled. To obtain a 30-second CPU profile one would execute

    go tool pprof http://localhost:6060/debug/pprof/profile

After 30 seconds the tool will prompt for a command (if running interactively); simply type `exit` to exit. By default the above command will create a file in `~/pprof/` with a name like `pprof.XXX.samples.cpu.NNN.pb.gz`, where `XXX` is the host/port and `NNN` is a unique sequence number. Longer or shorter profiles can be obtained with the `seconds` option on the request, for example

    go tool pprof http://localhost:6060/debug/pprof/profile?seconds=120

for a 2-minute profile.

Profiles are analyzed with `go tool pprof` as well. Execute

    go tool pprof -help

for some basic help. To get started, here is a simple script that can be used to generate 3 reports from a profile file:

1. A PDF version of the call graph of the most active routines
2. A listing of the top routines by individual run-time
3. A listing of the top routines by cumulative run-time of the routine and all of its callees
```
    #!/bin/bash

    # pprofReports <profile> <prefix>

    # If called as 'pprofReports pprof.XXX.samples.cpu.NNN.pb.gz foo',
    # creates 'foo.pdf', 'foo.top' and 'foo.cum'

    go tool pprof -pdf $1 > $2.pdf
    go tool pprof -top $1 > $2.top
    go tool pprof -top -cum $1 > $2.cum
```
You may also be interested to read the article [Cumulative Run-Time Silos in Go `pprof` CPU Profiles](#CPU-silos) which describes a way to interpret the cumulative run times reported by the `pprof` tool.

<a name=other-profiling></a>
## Other Profiling

The blocking profile, for example

    go tool pprof http://localhost:6060/debug/run/pprof/block

does not work by default. Enabling the blocking profile requires a modification of the source code to call `runtime.SetBlockProfileRate`. Issue [#1678](https://github.com/hyperledger/fabric/issues/1678) has been opened to address this.

[More work/contributions needed here! I have not tried other profiling functions.]

## CPU Profiling With **busywork**

The Hyperledger Fabric
[busywork](https://github.com/hyperledger/fabric/tree/master/tools/busywork/README.md)
tools include the
[pprofClient](https://github.com/hyperledger/fabric/blob/master/tools/busywork/bin/pprofClient)
script that can help automate profile collection.
Although
[pprofClient](https://github.com/hyperledger/fabric/blob/master/tools/busywork/bin/pprofClient)
is easiest to use with peer networks that are created by **busywork**, it does
support profiling arbitrary peer networks.
**busywork** test drivers also support automatic execution of
[pprofClient](https://github.com/hyperledger/fabric/blob/master/tools/busywork/bin/pprofClient)
as part of a test. See for example the `-pprofClient` option of the
[`busywork/counters/driver`](https://github.com/hyperledger/fabric/blob/master/tools/busywork/counters/driver)
script.


***
<a name=CPU-silos></a>
# Cumulative Run-Time Silos in Go `pprof` CPU Profiles

## Introduction

The Go `pprof` CPU profiling tool lists both *flat* and *cum* (cumulative) run-times and percentages for routines. The *flat* numbers refer to time spent in the routine itself. The *cum* numbers refer to time spent in the routine and all of its *callees*. This article discusses how to interpret the cumulative run time information in the context of different phases of the execution of a Go program.

When the Go `pprof` profiling interrupt occurs, the profiler walks the currently active stack and records all of the routines that appear in the call chain. This allows the profiler to correctly charge cumulative run-time to each caller in the chain. At the bottom of the stack is a stack frame that records the first caller in the chain. These bottom-most frames do not record calls from user code. Instead, only a few selected system routines will ever appear at the bottom of the call stack, and together these few routines will record 100% of the cumulative run time of the application.

Thus the total run-time is partitioned based on which routine is found at the bottom of the stack. In the following the term *silo* is used to refer to these partitions, since as we discusss below, the different silos record more-or-less independent parts of the execution of the application.

## Silo Routines

These are the routines that may appear at the bottom of the call stack, and which parts of the execution they register. Note that this list was derived from empirical observation of profiles and reading the Go source code, and may not be exhaustive.

*Note: Recent results from profiling on System Z suggest that the information below may not be complete or correct, at least for System Z.*

* `runtime.goexit` Go goroutines start with a stack context that makes it appear that the routine was called from `runtime.goexit`. This way, when the goroutine "returns to its caller" the goroutine is cleaned up and terminated. Therefore the cumulative run-time for `runtime.goexit` records all of the CPU time spent in goroutines, including the `main` program which is also executed as a goroutine.

* `runtime.mcall` This routine silos code that runs on a system stack associated with an operating system thread, outside the context of any goroutine. In our profiles almost all of the `runtime.mcall` silo is associatecd with `runtime.schedule`, the goroutine scheduler.

* `runtime.morestack` The sizes of goroutine stacks are dynamic, and Go implements stack-capacity checking on most function calls. If a goroutine needs more stack space than its current allocation, `runtime.morestack` is the routine that arranges this. When this allocation is occurring the stack is modified such that `runtime.morestack` effectively occupies the bottom frame. This is useful in that the cumulative time for `runtime.morestack` records the total overhead for dynamic stack allocation. This is unfortunate though in that we don't have a record of which routines may be causing this to happen.

* `runtime.mstart` This routine is used to start goroutines. The routine also appears to be used as a bottom-marker in the stack during certain stack manipulation operations. We typically see only a small amount of system overhead charged to `runtime.mstart`. [Needs further study.]

* `runtime._System` This is a dummy routine that exists only for profile accounting. Time is charged to `runtime._System` when a stack traceback "is impossible or has failed" for some reason.  We typically see a small amount of system overhead accounted here.

* `runtime._GC` Similar to `runtime._System`, this dummy routine is charged with time when a traceback is not possible but the system appears to be in the midst of garbage collection.

## Using CPU Run-Time Silos

Knowledge of the way that CPU run-time is partitioned can help focus attention on different parts of the profile. For example, `go tool pprof` includes the `-focus` option which can be used to restrict the profile output to only that portion of the run-time attributable to individual silos. As documented, `-focus` "restricts to paths going through the node...". So for example, since `runtime.goexit` is always a terminal node, focussing on `runtime.goexit` reports on the goroutine silo.

The first example creates a focused list on the terminal, and the second example reports the same information as a call-graph PDF.

    go tool pprof -top -focus=runtime.goexit pprof.XXX.samples.cpu.NNN.pb.gz
    go tool pprof -pdf -focus=runtime.goexit pprof.XXX.samples.cpu.NNN.pb.gz > prof.pdf
    
Similarly, if one wanted to focus on all of the system overhead *not* asscoiated with goroutines one could `-ignore` `runtime.goexit`

    go tool pprof -top -ignore=runtime.goexit pprof.XXX.samples.cpu.NNN.pb.gz
    
The `runtime.morestack` partition is self contained. High cumulative percentages recorded under `runtime.morestack` suggest that the default goroutine stack size may be too small. Modifying the default stack size currently requires modifying the source code and rebuilding the Go `runtime` package. As luck would have it, instructions for doing this happen to appear [below](#morestack).

***

<a name=morestack></a>
# How to Reduce CPU Run-Time Spent in `runtime.morestack`

Go implements dynamic stack allocation for goroutines, and stack-capacity
checking on most function calls. If a goroutine ever needs more stack space
than its current allocation, `runtime.morestack` is the routine that arranges
this. If you see large amounts of cumulative run-time spent in
`runtime.morestack` in a CPU profile, the cause may well be the small amount of
stack space that Go gives goroutines when they start, which is currently set
at 2 KiB in Go 1.6.

It is easy to change the default goroutine stack allocation as long as you are
willing to rebuild Go, or at least rebuild the Go `runtime` package, from a
source installation. Go does not currently provide a command, switch or
environment variable to alter this setting.

To change the default, look in your Go source installation directory in the
file `src/runtime/stack.go` around line 71 for a line that looks like

    _StackMin = 2048

Change 2048 to a larger power-of-2, then rebuild/reinstall the `runtime` package
by executing

    go install -a

from that directory.

The chart below shows the benefit of going to an 8 KiB minimum stack size for
both an IBM POWER8 (P8) and Intel Xeon (X86) standalone server running a
[**busywork**](https://github.com/hyperledger/fabric/tree/master/tools/busywork)
benchmark. Note that this is not a competitive comparison; It simply shows
that for this benchmark, a greater than 10% throughput improvement is possible
for both systems simply by increasing the default goroutine stack allocation.

![Benefit of increasing Go runtime._StackMin for the Hyperledger Fabric](https://cloud.githubusercontent.com/assets/11968347/15734405/0bd3e77e-2855-11e6-8a62-1458809ab0c8.png)

In the chart above, the shape of the curve for the POWER8 (P8) system is
more-or-less expected. The shape of the X86 curve may or may not be real, as
there is a moderate amount of run-to-run variability in the throughput
measured by this benchmark.

This is the **busywork** make target used to generate the above plots,
executed from `fabric/tools/busywork/counters`:

```
.PHONY: sweepNoops
sweepNoops:
	for clients in 1 2 4 8 16 32 64; do \
	    userModeNetwork -noops 4; \
	    ./driver \
             -clients $$clients \
		     -transactions $$(1024 / $$clients)) \
		     -arrays 64 \
		     -peerBurst 16 \
		     ; \
       done		     
```