# Design-of-FIR-Filters-using-rectangular-window
#          DESIGN OF FIR DIGITAL FILTERS USING RECTANGULAR WINDOW
# AIM: 
          
  To generate design of low pass FIR digital filter using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for LPF,HPF,BPF, BSF

~~~scilab
clc;
clear;
close;

N = 21;
fc = 0.25;
fc1 = 0.15;
fc2 = 0.35;

// Low Pass
scf(1);
hn = wfir("lp", N, [fc], "re", []);
plot2d(hn);
xtitle("Low Pass FIR Filter");

// High Pass
scf(2);
hn = wfir("hp", N, [fc], "re", []);
plot2d(hn);
xtitle("High Pass FIR Filter");

// Band Pass
scf(3);
hn = wfir("bp", N, [fc1 fc2], "re", []);
plot2d(hn);
xtitle("Band Pass FIR Filter");

// Band Stop
scf(4);
hn = wfir("sb", N, [fc1 fc2], "re", []);
plot2d(hn);
xtitle("Band Stop FIR Filter");
~~~

# OUTPUT for LPF,HPF,BPF, BSF
1. Low Pass Filter (LPF)

   <img width="1913" height="1007" alt="image" src="https://github.com/user-attachments/assets/fa4f1ab9-24ca-409e-a547-5fde11cfeb8c" />

2. High Pass FIR Filter (HPF)

   <img width="1917" height="1007" alt="image" src="https://github.com/user-attachments/assets/27dbd4ca-1187-4f94-9fb0-e727e62b82f9" />

3. Band Pass FIR Filter (BPF)

   <img width="1910" height="1007" alt="image" src="https://github.com/user-attachments/assets/e3def37c-6edd-4112-9a07-4051ee6f019b" />

4. Band Stop FIR Filter (BSF)

   <img width="1916" height="1010" alt="image" src="https://github.com/user-attachments/assets/8bf61ad3-32b6-4255-9240-7fe386172ee0" />



# RESULT

The FIR Digital Filters namely Low Pass Filter (LPF), High Pass Filter (HPF), Band Pass Filter (BPF), and Band Stop Filter (BSF) were successfully designed using the Rectangular Window method in SCILAB, and the corresponding impulse response/filter characteristics were obtained successfully.
