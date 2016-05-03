<a name="sim-env-arch"/>
# Simulation Environment Architecture 

<a> <img src="https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/blob/master/images/architecture.png" align="center" hspace="10" vspace="6" width="600"></a>

***



The figure above shows the architecture of our simulation environment. As we can see we have three virtual machines:
(i) one to simulate the SCADA/HMI server, (ii) one to simulate the PLC running the control
logic and (iii) one to simulate the attacker machine. Note that the three VMs are on the
same network (see their IP addresses), that is because we assumed the attacker managed
to gain access to one of the machine of the internal network of the utility. 

Following we provide the details of each virtual machine, including their configuration, their role and how
they can be used to simulate realistic processes or to inject attacks.

1. [SCADA Simulator](#scada-simulator)
 
2. [PLC Simulator](#plc-simulator) 

3. [Modbus/TCP Slave](#mudbus-tcp-slave)

4. [Attacker Machine](#attacker-machine)

<a name="scada-simulator"/>
## SCADA Simulator

A SCADA (Supervisory Control and Data Acquisition) system uses coded signals over a communication network to send control commands (e.g. open or close a valve) to remote devices such as PLCs or RTUs. A SCADA can also operate as a data acquisition system if it uses coded signals to acquire information about the status of the remote device, e.g. the
status of the valve or the flow rate in a pipe), or for display, e.g. in an Human Machine Interface (HMI) workstations.

Our SCADA simulator machine is able to generate (basic) actions typically carried out by a SCADA server, such as sending commands to change setpoints values or reading registries containing status information. The commands are sent over the network by using Modbus/TCP as communication protocol.

To simulate the SCADA system we used [Matlab](www.mathworks.com) and [Simulink](mathworks.com/products/simulink/). Matlab is a numerical computing environment that allows matrix manipulations, plotting of functions and data, implementation of algorithms, creation of user interfaces, and interfacing with programs written in other languages, including C, C++,
Java, Fortran and Python. Simulink, a toolbox that can be included in Matlab, is a block diagram environment that supports modeling and simulating of dynamic systems. Simulink can be used to simulate control systems for e.g. a water tank or a gas pipeline.

<a> <img src="https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/blob/master/images/scada_simulator.png" align="center" hspace="10" vspace="6" width="600"></a>

In the SCADA simulator, we used Simulink to create a block diagram that simulates the SCADA server by sending commands to update the value of a certain setpoint and to read status information. The figure above shows the block diagram that represents an example of the SCADA server. As we can see, there are 4 blocks in the diagram:

1. [Real Time Pacer Speedup](http://nl.mathworks.com/matlabcentral/fileexchange/29107-real-time-pacer-for-simulink): a block for forcing a simulation to run in real (wall clock) time. This block slows down ("paces") simulation time so that it synchronizes with real elapsed time. The degree of slowdown is controllable via the speedup parameter that we set in such a way that to every second corresponds a simulation step. Clearly, the speedup can be changed if we want to slow down or to accelerate the simulation.

2. [Uniform Random Number](http://nl.mathworks.com/help/simulink/slref/randomnumber.html): this block outputs a uniformly distributed random signal. It represent the value/command that will be sent from the SCADA server to the PLC. We choose a random generator for testing purposes, however, during
simulation other blocks for input signals provided by Simulink can be chosen (e.g. the Constant block to send a specific predefined value).

3. [Modbus Write](https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/blob/master/matlab_modbus_library/modbus_write.m): this block has been specifically created for the PREEMPTIVE project and it allows the writing of a command/value in a registry of a PLC by using Modbus/TCP communication protocol. The usage of this block requires the setting of certain parameters, especially the address of the (starting) registry we want to write, together with the IP address of the Modbus slave and the port number (typically 502).Notice that this block writes floating point values. Since Modbus only has 16-bits registry, the operator only has to provide the first registry as input to the block but 2 adjacent registries will be actually used to write the floating point value. More details about Modbus/TCP and how it works are provided [here](#mudbus-tcp-slave) while the Matlab code used to implement this block is available [here](https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/blob/master/matlab_modbus_library/modbus_write.m).

4. [Modbus Read](https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/blob/master/matlab_modbus_library/modbus_read.m): this block has been specifically created for the PREEMPTIVE project and it allows the reading of the value of registries of a Modbus slave by using Modbus/TCP communication protocol. This block can be seen as the dual of Modbus Write: it has the same input parameters, necessary to identify the slave and the registry we want to read from. As in Modbus Write only the address of the first registry has to be provided, but the content of two registries (the one provided and the next one) will be returned as a floating point. This block can be used by the SCADA system to read e.g. the value of the level of the tank after a command to change such level has been sent. The code used to implement this block is available [here](https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/blob/master/matlab_modbus_library/modbus_read.m).

5. [Scope](http://nl.mathworks.com/help/simulink/slref/scope.html): it is a block that collects and plots the values that it receive in input. The block can be used to simulate an HMI by plotting the values we are reading/writing in order to visualize the status of the PLC.

<a name="plc-simulator"/>
## PLC Simulator

<a> <img src="https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/blob/master/images/plc_simulator.png" align="center" hspace="10" vspace="6" width="600"></a>

The PLC simulator is the machine in charge of simulating the control logic used to manage a certain process. To simulate a PLC we also use Matlab and Simulink that enable the creation of logic control processes. One of the great advantages of Simulink is that it offers toolbox with the ability to create and test control systems in a simulation environment by creating a block diagram as the one shown in the figure above that depicts a control process for a water tank
available on [MathWorks](http://nl.mathworks.com/help/fuzzy/examples/water-level-control-in-a-tank.html), the portal for Matlab users. The water tank control process, that will be discussed in more details [here](#water-tank-process), shows how a Fuzzy Controller can be used to control the level of water in a tank. Simulink also provides predefined blocks to simulate the behavior of standard components such as valves, compressors, tanks or pipelines. The combo Matlab and
Simulink is widely used by engineers during the design of automated control process, hence it is an instrument well known in the field. In addition, a Matlab-based simulation environment allows great eflxibility since it is able to simulate different scenarios from different utilities and to analyze the effects that cyber-attacks can have on such processes. In addition, thanks to the our blocks Modbus Read and Modbus Write, we can customize the original process in such a way that variables can be read and written by using Modbus/TCP communication protocol. For instance, we can adapt the block diagram in such a way that it reads the setpoint for the tank level by using our custom Modbus Read block and writes the status
variable (e.g.  flow rate and valve status) by using our custom Modbus Write block . These blocks, in turn generate real Modbus/TCP trac on the network between the SCADA and the PLC simulator. Such traffic can be used to test and validate  prevention/detection tools, e.g. to verify whether they detected simulated attacks.

<a name="mudbus-tcp-slave"/>
## Modbus/TCP Slave

Modbus, designed in 1979 by Modicon, is one of the most used protocols in industrial network. Typically, Modbus implementation is done either over a serial line (Modbus serial) or over TCP (Modbus/TCP). Here, we focus on Modbus/TCP only, where a Modbus message is encapsulated into a TCP message for transmission. Modbus/TCP operates at layer 7
of the ISO/OSI model using messages without authentication and it is normally deployed between SCADA/HMIs and PLC. In Modbus, the device requesting the information is called the Master, while the devices supplying information are called Slaves. Typically, as well as in our simulation environment, the SCADA/HMI is the master while the PLCs are the slaves.

In our environment, we simulate the Modbus slave by using [MOD RSSIM](http://www.plcsimulator.org/),  an utility which can simulate multiple Modbus Slaves with arbitrary register configuration and that can process and respond to Modbus/TCP messages (e.g. those sent by the Modbus Write block). Information is stored in the Slave device as discrete values (coils) or numerical values (registers). Typically registers can be divided into Input Registers, essentially measurements and statuses, and Holding Registers, essentially configuration values. Each coil is 1 bit, while each register is 16 bits (1 word).

<a name = "modrssim"> <img src="https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/blob/master/images/MOD_RSSIM.png" align="center" hspace="10" vspace="6" width="600"></a>

Registries could also be combined to form any of the 32-bit data types; for instance a 32-bit single precision IEEE 
floating point number can be represented by 2 registries. The figure [above](#modrssim) above shows part of the GUI of MOD RSSIM, especially the one referring to the  content of the holding registers that would be the main focus of our simulation environment since we will write-to/read-from these registers.

<a name = "modbus-example"> <img src="https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/blob/master/images/modbus-tcp.png" align="center" hspace="10" vspace="6" width="600"></a>

The figure [Modbus structure](#modbus-example) shows the structure of a application layer Modbus message sent over TCP. As we can see, the message is formed by a header (Modbus Application Protocol Header or MBAP) and some data (Modbus Protocol Data Unit or PDU).
The MBAP contains the fields showed in the figure, namely a Transaction Identifier, a Protocol Identifier that it is
typically zero, the Length, i.e the number of remaining bytes and a Unit Identifier that refers to the specific slave to which the message is addressed (Note that Modbus supports one master and up to 247 slaves, each with a unique Unit Identier code). The PDU, in turn, contains a Function Code and some Data. The function code specifies the operation requested to the Modbus slave, such as writing single/multiple registers (function code respectively equal to
6 or 16) or reading multiple registers (function code equal to 3). Note that our Matlab block Modbus Write uses function code 16, while the block Modbus Read uses function code 3. 

<a name = "modbus-example-2"> <img src="https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/blob/master/images/modbus_example.png" align="center" hspace="10" vspace="6" width="600"></a>


Figure [Modbus example](#modbus-example-2) shows the detailed structure of a write and a read Modbus/TCP message (the values in the examples are in hexadecimal). The first message represents a request from the SCADA server to write (function code 16, equal to 0x10 in hexadecimal) in two registries of the PLC the value 0xD636 starting from registry 001. On the other hand, the second message represents a request from the SCADA server to read (function code 3) the values of two adjacent registries starting from address 003. The main purpose of this figure is to show the order and the size (in bytes) of the dierent fields of Modbus/TCP messages. This information is necessary to craft a payload injection attack. For example, if an attacker knows that at registry 001 and 002 it is stored the setpoint that determines the water level
in a tank, to compromise the correct functioning of the tank control system he needs to craft
a message that changes such value (0xD636) to some dangerous number, e.g. to cause a tank overflow. 

In the Section [Attacker Machine](#attacker-machine), we describe how this payload crafting can be achieved by using the attacker machine available in our simulation environment.

<a name="attacker-machine"/>
##The Attacker Machine

The Attacker Machine is a virtual machine configured to carry out network packet injection attacks. Packet payload injection is a computer networking term that refers to the process of interfering with an established network connection, by intercepting, modifying or generating packets. These attacks allow a malicious third party to disrupt or intercept packets from the consenting parties involved in a network communication. Injection can be divided in two main types: i) injection of new packets in the network, e.g. to carry out a DDoS attack; and ii) modification on-the-fly of the content of packets payload to e.g. inject executable code into a vulnerable process or to craft the payload in such a way that a configuration parameter, such as a setpoint, is corrupted. Typically, the steps necessary to carry out a
network injection attack are the following:

1. The attacker manages to take control of a machine in a target network, e.g. by the means of social engineering or SPAM e-mail containing malware.

2. The attacker executes a man-in-the-middle (MITM) attack that allows him to read (and eventually change) every packet in a network connection in a way that is completely transparent to both the client (the SCADA simulator in our case) and the server (the PLC simulator in our case). The attacker can execute a MITM by using a number of strategies. For example, he can use an ARP spoong, a type of attack in which the malicious actor sends falsied ARP (Address Resolution Protocol) messages over a local area network. This results in the linking of an attacker's MAC address with the IP address of a legitimate computer or server on the network. In fact, in order for switches to "know" where to send traffic, they maintain a table that maps IP addresses to MAC addresses. This table says that when trac is intended e.g. for IP address
192.168.1.101, then the traffic has to be sent to MAC address 11:22:33:44:EE:FF. By using ARP spoofing, the attacker changes the entries in that table in such a way that the traffic of his victim(s) is re-directed to the attacker machine. Once the attacker has successfully executed the MITM attack, he can proceed to sniff the network traffic
and to intercept every packet directed to the IP addresses of his victims.

3. At this point, the attacker can carry out the actual injection attack by injecting newly crafted packets (e.g. to force the closure of an opened connections or to increase the network traffic to cause unavailability problems) or by modifying the payload of current packets.

To enable our virtual machine to support the simulation of injection attacks we use [Ettercap](https://ettercap.github.io/ettercap/), a comprehensive suite for man in the middle attacks. Ettercap offers features like
sniffing of live connections and on-the-fly packet content manipulation. In the following section we describe in details how we can execute an injection attack by using our simulation environment.

<a name="water-tank-process"/>
##Water Tank Process

[Back](https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/wiki/Introduction)    [Next](https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/wiki/Executing-an-Injection-Attack)