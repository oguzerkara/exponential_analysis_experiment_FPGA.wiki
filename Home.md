# Stock Market Data Processing on FPGA

## Overview
This project showcases a high-performance FPGA-based system for processing stock market data, leveraging the DE1-SoC development board. The system implements real-time mathematical computations using floating-point arithmetic, focusing on exponential smoothing for stock price analysis. The design demonstrates efficient hardware utilization, leveraging parallel processing capabilities of FPGA for financial data preprocessing.

## Features
- **Stock Market Data Processing**: Uses exponential smoothing for trend analysis.
- **FPGA-based Implementation**: Optimized for the Cyclone V FPGA on the DE1-SoC board.
- **Floating-Point Computations**: Implements IEEE-754 single-precision arithmetic.
- **Memory Management**: Reads from ROM, processes data, and stores results in RAM.
- **FSM-Based Control**: A structured finite state machine (FSM) for efficient data flow.
- **Seven-Segment Display Integration**: Outputs results in a human-readable format.
- **Self-Checking Testbench**: Automated verification of the design.

## System Architecture
### 1. **Top-Level Entity - tle_stock_market_analyzer**
- Manages data flow, user input/output, and entity integration.
- Receives inputs from buttons (reset, start, read) and switches (data selection, operation control).
- Outputs results to six seven-segment displays.
- Implements an FSM with six states: IDLE, SEL, RAM PROCESS, EXPONENTIAL SMOOTHING, DISPLAY RESULT, DISPLAY INT RESULT.

### 2. **Memory Management - e_write_and_read_ram**
- Handles reading stock price data from ROM and writing it to RAM.
- Implements a FSM for managing read/write operations.
- Uses a multiplexer to select different stock datasets (AAPL, BTCUSDT, NVDA).
- Ensures synchronous operations to avoid latches and maintain data integrity.

### 3. **Data Processing - e_exponential_smoothing**
- Reads stock price values from RAM.
- Separates date and value components.
- Applies the exponential smoothing formula:
  \[ S_T = \alpha X_T + (1 - \alpha) S_{T-1} \]
  where \(\alpha\) is the smoothing factor.
- Stores the processed data back in RAM for later retrieval.
- Synchronizes operations with a handshake mechanism.

### 4. **Floating-Point Arithmetic - e_fp_op**
- Handles IEEE-754 floating-point computations.
- Utilizes parallel multiplication and serial addition.
- Breakdown of operations:
  - e_fp_mul: Computes \( \alpha X_T \)
  - e_fp_mul_minusalpha: Computes \( (1-\alpha) S_{T-1} \)
  - e_fp_add: Adds the two results.
- Designed for high-speed execution with parallel processing.

### 5. **Display Module - e_7seg_display**
- Converts floating-point results into a BCD format.
- Displays state information (WRITE, READ, SMOOTH, COMPLT) and numerical outputs.
- Uses fixed-point transformations for accuracy.

## Implementation Details
### **Hardware Specifications**
- FPGA: **Cyclone V (5CSEMA5F31C6)**
- Clock Speed: **50 MHz**
- Data Width: **64-bit (Stock Data), 32-bit (Processed Data)**
- Memory:
  - ROM: Stores stock price history
  - RAM: Temporary storage for processed data

### **Development Tools**
- **Quartus Prime Lite 23.1** for FPGA synthesis.
- **ModelSim** for simulation and verification.
- **Python** for data conversion to FPGA-compatible formats.

## Verification & Results
- **Self-Checking Testbench**: Automates verification by comparing outputs to expected results.
- **FSM Behavior**: Successfully transitions through all states, ensuring correct data flow.
- **Timing Analysis**:
  - Worst-case slack: **11.141 ns**
  - fMAX: **~55 MHz (worst case), ~112 MHz (best case)**
- **Correct Floating-Point Calculations**: Validated in simulation and FPGA implementation.
- **Stable Seven-Segment Display Outputs**: Matches expected results in real hardware.

## Future Enhancements
- **Real-Time Data Integration**: Implement AXI-based data streaming for live stock analysis.
- **Advanced Financial Analysis**:
  - FFT for frequency-based trend detection.
  - LSTM/RNN models for AI-powered forecasting.
- **Optimized Floating-Point Operations**:
  - Direct integration into e_exponential_smoothing to reduce entity count.
  - Improved DSP block utilization for higher efficiency.

## Conclusion
This project demonstrates an FPGA-based approach to financial data preprocessing, optimizing stock market trend analysis using exponential smoothing. The design effectively utilizes FPGA parallel processing, FSM-based control, and IEEE-754 floating-point computations. Future work aims to enhance real-time capabilities and expand analytical functionalities using AI and signal processing techniques.

