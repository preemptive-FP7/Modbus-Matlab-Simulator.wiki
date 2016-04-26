
#Modbus-Matlab-Simulator
<a ><img src="http://preemptive.eu/wp-content/uploads/2014/03/Logo_Preemptive.jpg" align="left" hspace="10" vspace="6" width="150"></a>
***

 Modbus-Matlab-Simulator is a simulation environment that collects of code, examples and guidelines to allow the simulation of processes, network communications and cyber-attacks in an industrial control system (ICS) environment.

The simulation environment has been developed and it is available as an outcome of [PREEMPTIVE](http://preemptive.eu/) a project  from the EU’s FP7 programme aiming at providing innovative solutions to prevent and detect cyber attacks targeting utility networks. 

# Introduction

Utilities are typically characterized by large scale and complexity, making the simulation of a complete utility system a difficult task. Such task is even more complex in case the simulation is not only about the operations of an utility, but
it also involves the communication network. 

Due to such complexity, in this simulation environment, we mainly focus on a basic setup of the utility (e.g. a simple SCADA server and a PLC) rather than the simulation of a more complex setup involving multiple components and complex interconnections. By keeping it small, we can have better control over the simulation but, at the same time, we are still able to see different aspects and simulate different scenarios. In addition, we opted for the use of Matlab and Simulink which allows us to create a  flexible simulation environment; especially the control logic implemented by the PLC can be configured to cover a broad spectrum of processes from different domains, including electricity, gas and water utilities. For instance, we can have the PLC controlling switch breakers, the water level in a tank, the pressure in a gas pipeline or the well in a gas extraction utility.
The only requirement is the availability of a Simulink block diagram simulating such process.


The Matlab-based simulation environment can be used to achieve two main goals: 
