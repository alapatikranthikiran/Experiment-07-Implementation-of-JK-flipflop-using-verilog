# Experiment-04-Implementation-of-JK-flipflop-using-verilog
AIM:
To implement JK flipflop using verilog and validating their functionality using their functional tables

SOFTWARE REQUIRED:
Quartus prime

THEORY

JK Flip-Flop
JK flip-flop is the modified version of SR flip-flop. It operates with only positive clock transitions or negative clock transitions. The circuit diagram of JK flip-flop is shown in the following figure.
<img width="860" height="558" alt="image" src="https://github.com/user-attachments/assets/acd91e4d-2a94-4b1c-bdcb-4a1fe8605e9e" />

 
This circuit has two inputs J & K and two outputs Qtt & Qtt’. The operation of JK flip-flop is similar to SR flip-flop. Here, we considered the inputs of SR flip-flop as S = J Qtt’ and R = KQtt in order to utilize the modified SR flip-flop for 4 combinations of inputs. The following table shows the state table of JK flip-flop.
<img width="596" height="445" alt="image" src="https://github.com/user-attachments/assets/8beb7a4c-6978-41d1-be35-34a601c3dfec" />

 
Here, Qtt & Qt+1t+1 are present state & next state respectively. So, JK flip-flop can be used for one of these four functions such as Hold, Reset, Set & Complement of present state based on the input conditions, when positive transition of clock signal is applied. The following table shows the characteristic table of JK flip-flop. Present Inputs Present State Next State
<img width="805" height="680" alt="image" src="https://github.com/user-attachments/assets/4b8240f0-4edc-4915-a8a7-bd54b99c86c9" />

 
By using three variable K-Map, we can get the simplified expression for next state, Qt+1t+1. Three variable K-Map for next state, Qt+1t+1 is shown in the following figure.
<img width="938" height="326" alt="image" src="https://github.com/user-attachments/assets/4ed945ee-3756-4559-9062-80ca76df90f7" />

 
The maximum possible groupings of adjacent ones are already shown in the figure. Therefore, the simplified expression for next state Qt+1t+1 is Q(t+1)=JQ(t)′+K′Q(t)Q(t+1)=JQ(t)′+K′Q(t)


RESULTS: Thus the JK flipflop using verilog and validating their functionality using their functional tables is implemented and verified.


