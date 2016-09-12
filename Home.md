##Project Summary
The Transmission Control Protocol has been one of the key protocols of the Internet. The use
of Internet as a widespread information infrastructure, linking billions of devices, has marked
the very importance of TCP. A lot of devices use this protocol to gain a certain amount of
versatility for communicating with similar or completely different devices. In most cases the
Transport Layer protocols like TCP are implemented in the heart of the operating system,
making it, if not impossible, really difficult to modify these protocols after the kernel
installation. In the past, various different flavors of TCP have been proposed and
implemented, each one trying to improve the features and performance of the initial versions.
The first version, Tahoe was assigned a very basic goal of creating a reliable protocol to
transmit data. It was designed not only for handling the errors that could occur during a data
transmission, but also for adapting to the connection line to avoid network congestion.
Although initially the algorithms used by Tahoe were satisfactory for a certain period of time,
investigations continued with a hope for further enhancements of the Transmission Control
Protocol. So far these investigations have given birth to various examples of performance
improvements such as the Reno, which introduced the innovative fast recovery technique, the
NewReno that improved the time of error recovery, TCP Vegas, TCP Westwood etc.


Today, even though there exist various different versions of TCP, each one trying to prove its
usefulness under varying network conditions, a fundamental question still remains
unanswered. Is there a way to dynamically deploy these protocols without having to
recompile the kernel of the operating system? The lack of flexibility in configuring these
protocols is a major problem given the rapid rise in programmable networks. The current
hard-wired approach has various disadvantages such as having to design protocols that are
comprehensive and follow a one-size-fits-all ideology. These protocols may fail to be effective
in specific contexts or network characteristics. At present, during a protocol execution, if we
wish to deploy a better-performing protocol as per the changing network characteristics, we
need to load new modules, remove existing modules, re-program the protocol and finally
recompile the kernel. It goes without saying that this procedure is complex, error-prone and
time-consuming altogether. Moreover, as these protocols are hard-wired into the kernel by
different device vendors, accessibility to the kernel source code cannot always be guaranteed.
In addition, with various new network protocols on the rise, it becomes difficult to update the
older operating systems, each time a protocol’s latest version is developed.
To solve all these problems we need a mechanism that can not only deploy various Layer-4
protocols on-the-fly, but can also adapt to the changing characteristics of the network. Having
Layer-4 protocols dynamically reconfigurable at real-time would be useful not just for
network administrators, who would be able to manage their networks more efficiently, but
for device vendors who wouldn’t need to open their platform each time they need to
implement and execute a new Layer-4 protocol.

The answers to our question lie in the success of some popular software projects such as the
Java and JavaScript programming languages, which have the ability of being platform-
independent. This means that the code remains the same irrespective of the platform
involved. This concept can be applied to solve our problems and as a matter of fact has
Page 3 of 58already been used to enhance the protocol deployment flexibility on the Data Link Layer.[18]
Adapting a similar solution to the Transport Layer, we can consider splitting TCP into two
layers. The lower layers can have a virtual machine or an execution engine, which can be
installed as a software operating system, while the upper layers can consist of user-defined
instructions that the execution engine would perform.

These instructions would be
executables that can run on this engine, so that they are completely detached from the
operating system and can be elegantly expressed through extended finite state machines. An
application of this sort would certainly take us a step forward in the creation of
programmable networks.
To sum it up, the aim of the thesis is to implement an extended finite state execution engine
that can flexibly deploy various Transport Layer protocols at run-time, as per the changing
characteristics of the network. It would allow various network protocols to be composed at
real-time, thus providing complete authority for designing the best-performing protocols as
per the demands of the network. Specific examples would include switching protocols from
being connection-less to connection-oriented, managing the sender and receiver behavior,
manipulating the flow and congestion control mechanisms, among various other activities. At
present, this engine has been implemented in ns-3 which provides near-accurate simulations
of the real network scenarios. Just like the kernel, ns-3 also has all the flavors of TCP along
with various other Layer-4 protocols strictly hard-wired into it. Our task is to eliminate this
hard-wiring by allowing users to run-time program Layer-4 protocols using their independent
software-defined state machines. The immense flexibility gained from being able to switch
between protocols on-the-fly can lead to this mechanism being endorsed in the real
commercial world.

For a detailed explanation of the project refer to - [State_Machine_Executor Report](https://drive.google.com/open?id=0B-jpEEacF1bna2xZbUctS2ZJRzQ)
