# Simulation Environment Architecture 

<a> <img src="https://github.com/preemptive-FP7/Modbus-Matlab-Simulator/blob/master/images/architecture.png" align="center" hspace="10" vspace="6" width="600"></a>

***

The figure above shows the architecture of our simulation environment. As we can see we have three virtual machines:
(i) one to simulate the SCADA/HMI server, (ii) one to simulate the PLC running the control
logic and (iii) one to simulate the attacker machine. Note that the three VMs are on the
same network (see their IP addresses), that is because we assumed the attacker managed
to gain access to one of the machine of the internal network of the utility. Following we
provide the details of each virtual machine, including their conguration, their role and how
they can be used to simulate realistic processes or to inject attacks.