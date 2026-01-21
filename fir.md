task 4 
clc;
clear;

fs = 10000;        % Sampling frequency
fc = 1000;         % Cutoff frequency
N  = 20;           % Filter order

% Normalized cutoff
Wn = fc/(fs/2);

% FIR coefficients using Hamming window
h = fir1(N, Wn, 'low', hamming(N+1));

% Frequency response
freqz(h,1,1024,fs);
title('Low Pass FIR Filter Frequency Response');

% Test signal
t = 0:1/fs:0.01;
x = sin(2*pi*500*t) + sin(2*pi*3000*t); % mix of low + high freq
y = filter(h,1,x);

% Plot
figure;
plot(t,x,'r'); hold on;
plot(t,y,'b');
legend('Input','Filtered Output');
