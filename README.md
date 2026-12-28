IoT Smart Energy Meter & Real-Time Anomaly Detection
====================================================

Real-time electrical load monitoring and fault anomaly detection system built with a Raspberry Pi, PZEM AC energy sensor module, Current Transformer (CT), and Python machine learning algorithms.

![System Wiring Diagram](01_Hardware_Wiring/System_Wiring_Diagram.png)

Project Objective
-----------------
1. Continuously measure single-phase AC electrical parameters including RMS Voltage, Current, Active Power, Energy (kWh), Frequency, and Power Factor.
2. Log timestamped load profiles automatically on a Raspberry Pi for real-time visualization and historical analysis.
3. Detect abnormal load behavior, sudden current spikes, and potential electrical faults automatically using Python machine learning models.

Hardware & Software Stack
-------------------------
1. Controller: Raspberry Pi (Python 3 runtime and local data logging).
2. Electrical Sensing: PZEM AC Energy Meter module paired with a split-core Current Transformer (CT).
3. Data Processing & ML: Python, Pandas, NumPy, Scikit-Learn, and Matplotlib.
4. Visualization: Real-time load dashboard and anomaly alert plots.

Repository Structure
--------------------
1. 01_Hardware_Wiring: System block diagram, Raspberry Pi to PZEM/CT wiring schematic, and hardware prototype photos.
2. 02_Python_ML_Code: Serial/sensor acquisition scripts, machine learning anomaly detection code, and Python dependency list.
3. 03_Sample_Data_and_Results: Sample logged electrical parameter CSV data, anomaly detection plots, and dashboard screenshots.

How to Run
----------
1. Wire the PZEM sensor and CT to the Raspberry Pi according to the diagram in 01_Hardware_Wiring (follow electrical isolation and safety precautions when working with 230V AC mains).
2. Install required Python packages using the requirements file inside 02_Python_ML_Code.
3. Run the sensor logging script to capture live readings and execute the anomaly detection script to flag abnormal load events.

Monitoring Results
------------------
![Dashboard and Anomaly Output](03_Sample_Data_and_Results/Dashboard_Anomaly_Output.png)
