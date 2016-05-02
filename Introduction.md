<a name="intro"/>
# Introduction

Utilities are typically characterized by large scale and complexity, making the simulation of a complete utility system a difficult task. Such task is even more complex in case the simulation is not only about the operations of an utility, but
it also involves the communication network. 

Due to such complexity, in this simulation environment, we mainly focus on a basic setup of the utility (e.g. a simple SCADA server and a PLC) rather than the simulation of a more complex setup involving multiple components and complex interconnections. By keeping it small, we can have better control over the simulation but, at the same time, we are still able to see different aspects and simulate different scenarios. In addition, we opted for the use of Matlab and Simulink which allows us to create a  flexible simulation environment; especially the control logic implemented by the PLC can be configured to cover a broad spectrum of processes from different domains, including electricity, gas and water utilities. For instance, we can have the PLC controlling switch breakers, the water level in a tank, the pressure in a gas pipeline or the well in a gas extraction utility.
The only requirement is the availability of a Simulink block diagram simulating such process.


The Matlab-based simulation environment can be used to achieve two main goals:
 
1. produce synthetic dataset of typical behavior that can be used to setup up prevention or detection techniques

2. craft  tacks that tamper with the control process and verify the effectiveness of the  developed techniques. Since the availability of real attacks is typically very scarce, having crafted attacks that can be used to measure the effectiveness of prevention/detection technique  is a very important goal.

***

[**Back**](https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/wiki)         [**Next**](https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/wiki/Simulation-Environment-Architecture)

