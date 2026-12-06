# Design-of-FIR-Filters-using-rectangular-window
#          DESIGN OF FIR DIGITAL FILTERS USING RECTANGULAR WINDOW
# AIM: 
          
  To generate design of low pass FIR digital filter using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for LPF,HPF,BPF, BSF

~~~

clc;
clear;
close;

// DESIGN OF FIR DIGITAL FILTERS USING RECTANGULAR WINDOW
// LPF, HPF, BPF AND BSF

// Given specifications
N = 21;
M = (N-1)/2;

fc = 0.3;
f1 = 0.2;
f2 = 0.5;

// Rectangular Window
w = ones(N,1);

// Time index
n = (0:N-1)';

// LPF DESIGN
hLP = zeros(N,1);

for k = 1:N
    if n(k) == M then
        hLP(k) = fc;
    else
        hLP(k) = sin(%pi*fc*(n(k)-M)) / ...
                 (%pi*(n(k)-M));
    end
end

hLP = hLP .* w;

// HPF DESIGN
hHP = zeros(N,1);

for k = 1:N
    if n(k) == M then
        hHP(k) = 1-fc;
    else
        hHP(k) = -sin(%pi*fc*(n(k)-M)) / ...
                  (%pi*(n(k)-M));
    end
end

hHP = hHP .* w;

// BPF DESIGN
hBP = zeros(N,1);

for k = 1:N
    if n(k) == M then
        hBP(k) = f2-f1;
    else
        hBP(k) = (sin(%pi*f2*(n(k)-M)) - ...
                  sin(%pi*f1*(n(k)-M))) / ...
                  (%pi*(n(k)-M));
    end
end

hBP = hBP .* w;

// BSF DESIGN
hBS = zeros(N,1);

for k = 1:N
    if n(k) == M then
        hBS(k) = 1-f2+f1;
    else
        hBS(k) = (sin(%pi*f1*(n(k)-M)) - ...
                  sin(%pi*f2*(n(k)-M))) / ...
                  (%pi*(n(k)-M));
    end
end

hBS = hBS .* w;

// DISPLAY FILTER COEFFICIENTS
disp("LPF Coefficients:");
disp(hLP);

disp("HPF Coefficients:");
disp(hHP);

disp("BPF Coefficients:");
disp(hBP);

disp("BSF Coefficients:");
disp(hBS);

// IMPULSE RESPONSE PLOTS
scf(1);
clf();

subplot(2,2,1);
plot2d3(n,hLP);
xtitle("LPF Impulse Response","n","Amplitude");
xgrid();

subplot(2,2,2);
plot2d3(n,hHP);
xtitle("HPF Impulse Response","n","Amplitude");
xgrid();

subplot(2,2,3);
plot2d3(n,hBP);
xtitle("BPF Impulse Response","n","Amplitude");
xgrid();

subplot(2,2,4);
plot2d3(n,hBS);
xtitle("BSF Impulse Response","n","Amplitude");
xgrid();

// FREQUENCY RESPONSE USING FFT
L = 1024;

HLP = fft(hLP,L);
HHP = fft(hHP,L);
HBP = fft(hBP,L);
HBS = fft(hBS,L);

// Normalized frequency
f = (0:L/2)' / L;

// Magnitude response
magLP = abs(HLP(1:L/2+1));
magHP = abs(HHP(1:L/2+1));
magBP = abs(HBP(1:L/2+1));
magBS = abs(HBS(1:L/2+1));

// FREQUENCY RESPONSE PLOTS
scf(2);
clf();

subplot(2,2,1);
plot(f,magLP);
xtitle("LPF Frequency Response","Frequency / pi","Magnitude");
xgrid();

subplot(2,2,2);
plot(f,magHP);
xtitle("HPF Frequency Response","Frequency / pi","Magnitude");
xgrid();

subplot(2,2,3);
plot(f,magBP);
xtitle("BPF Frequency Response","Frequency / pi","Magnitude");
xgrid();

subplot(2,2,4);
plot(f,magBS);
xtitle("BSF Frequency Response","Frequency / pi","Magnitude");
xgrid();

disp("FIR Filter Design Completed Successfully");

~~~

# OUTPUT for LPF,HPF,BPF, BSF

<img width="881" height="567" alt="image" src="https://github.com/user-attachments/assets/1a007086-d42d-4d16-8ae8-4d0e53ed29f4" />



# RESULT

Thus, the FIR digital filters (Low Pass Filter, High Pass Filter, Band Pass Filter and Band Stop Filter) were successfully designed and implemented using the Rectangular Window method in Scilab. The impulse responses and frequency responses were obtained and plotted successfully.
