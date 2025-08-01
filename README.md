# 8-bit-SAR-ADC-project
Presentation link of SAR ADC on 50nm technology


LtSpice simulation design and result 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/98b35b4b-f5b4-4234-968e-0acf6ecf4121" />
<img width="898" height="431" alt="Screenshot 2025-01-13 152746" src="https://github.com/user-attachments/assets/71479cd5-48ca-4f0f-9a3d-fdfd964fbfae" />


Matlab result  for calculating DNL and INL with code
<img width="1920" height="1080" alt="Screenshot 2025-01-13 085545" src="https://github.com/user-attachments/assets/60c3734b-7325-4e5c-b71f-33723c31cfaf" />
% Step 1: Import the data from the Excel file
file_path = 'C:\\Users\\pranj\\Documents\\adcvalue.xlsx';  % Replace with your actual file path
data = readmatrix(file_path);  % Read the data from the file
time = data(:, 1);    % Time values (first column)
V_actual = data(:, 2); % Voltage values (second column)

% Step 2: Define ADC parameters
N = 8; % 8-bit resolution
V_ref = 1.0; % Reference voltage (adjust if needed)
ideal_step = V_ref / (2^N); % Ideal step size

% Step 3: Quantize the Voltage to ADC Codes
quantized_codes = floor(V_actual / ideal_step); % Quantizing the voltage values into ADC codes
quantized_codes = max(0, min(quantized_codes, 2^N - 1)); % Ensure codes are within the range [0, 255]

% Step 4: Calculate DNL (Differential Non-Linearity)
DNL = zeros(1, length(quantized_codes) - 1); % Initialize DNL array
for i = 1:length(quantized_codes) - 1
    actual_step = V_actual(i+1) - V_actual(i); % Actual step size in voltage
    DNL(i) = (actual_step - ideal_step) / ideal_step; % DNL in terms of LSB
end

% Step 5: Calculate INL (Integral Non-Linearity)
INL = zeros(1, length(quantized_codes)); % Initialize INL array
for i = 1:length(quantized_codes)
    ideal_value = quantized_codes(i) * ideal_step; % Ideal output value for the current code
    INL(i) = (V_actual(i) - ideal_value) / ideal_step; % INL in terms of LSB
end

% Step 6: Ideal DNL and INL (both zero for an ideal ADC)
ideal_DNL = zeros(1, length(DNL));  % Ideal DNL (0 for all codes)
ideal_INL = zeros(1, length(INL));  % Ideal INL (0 for all codes)

% Step 7: Plot the Actual vs Ideal DNL and INL
figure;

% Plot DNL
subplot(2, 1, 1);
hold on;
bar(DNL, 'r', 'FaceAlpha', 0.6);  % Plot actual DNL
plot(ideal_DNL, 'b', 'LineWidth', 2);  % Plot ideal DNL (zero)
title('DNL (Differential Non-Linearity)');
xlabel('Code');
ylabel('DNL (LSB)');
legend('Actual DNL', 'Ideal DNL');
grid on;

% Plot INL
subplot(2, 1, 2);
hold on;
plot(time, INL, 'g', 'LineWidth', 1.5);  % Plot actual INL
plot(time, ideal_INL, 'b', 'LineWidth', 2);  % Plot ideal INL (zero)
title('INL (Integral Non-Linearity)');
xlabel('Time');
ylabel('INL (LSB)');
legend('Actual INL', 'Ideal INL');
grid on;


