# -substation_relay_step5.m
## Automated Substation Relay — Dynamic Phase B Load Drop

![Phase B Load Drop Plot 1](Figure%202026-12-14%2013_54_18.png)

![Phase B Load Drop Plot 2](Figure%202026-12-14%2013_54_11.png)

![Phase B Load Drop Plot 3](Figure%202026-12-14%2013_54_03.png)

%% Step 7: Quick Field Unbalance & Neutral Vector Calculator
clear; clc;

% 1. Enter your 3 clamp-meter readings (Amperes)
IA = 120;
IB = 85;
IC = 115;

% 2. Calculate phase unbalance percentage
I_avg = (IA + IB + IC) / 3;
max_dev = max(abs([IA, IB, IC] - I_avg));
unbalance_pct = (max_dev / I_avg) * 100;

% 3. Calculate neutral current vector (120-degree spacing)
Va = IA * exp(1j * deg2rad(0));
Vb = IB * exp(1j * deg2rad(-120));
Vc = IC * exp(1j * deg2rad(120));
IN = Va + Vb + Vc;

IN_mag = abs(IN);
IN_angle = rad2deg(angle(IN));

% 4. Print results for your Step 8 report
fprintf('Average Phase Current : %.2f A\n', I_avg);
fprintf('Current Unbalance     : %.2f %%\n', unbalance_pct);
fprintf('Neutral Current |I_N| : %.4f A\n', IN_mag);
fprintf('Neutral Drift Angle   : %.4f deg\n', IN_angle);
