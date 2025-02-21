![image](https://github.com/user-attachments/assets/8e60f835-9df1-4394-8095-0cfb876a5780)

## **Testbench Results**
### **Overview**
The testbench was designed to verify the correct behavior of the stock market data processing system implemented on the DE1-SoC board. The test focused on validating the **finite state machine (FSM) transitions**, **floating-point arithmetic computations**, and **seven-segment display outputs**. The ModelSim simulation results confirm the expected functionality before deploying the design onto the FPGA.

### **Simulation Observations **
1. **FSM Transitions Validation**
   - The FSM correctly transitioned through states: `IDLE → SEL → RAM PROCESS → EXPONENTIAL SMOOTHING → DISPLAY RESULT → DISPLAY INT RESULT`.
   - Due to fast state transitions, only `SEL`, `DISPLAY_RESULT`, and `DISPLAY_INT_RESULT` were clearly visible in the seven-segment display.

2. **Seven-Segment Display Output Verification**
   - The simulation log shows that the `DISPLAY_RESULT` state was successfully reached.
   - The system correctly updated the **seven-segment display output**, which matched the expected values.
   - The verification log confirmed success:
     ```
     ** Note: DISPLAY_RESULT state reached!
     ** Note: SUCCESS: Segment outputs match expected value!
     ** Note: Test Completed Successfully!
     ```

3. **Floating-Point Arithmetic Validation**
   - The **exponential smoothing calculation** executed as expected.
   - Intermediate values were correctly computed:
     - Multiplication results for `α * x_T` and `(1 - α) * S_T-1` were correctly obtained.
     - The addition step produced the final smoothed value (`22.1527`), which matched expectations.
   - The waveform analysis showed the correct propagation of values through the floating-point pipeline.

4. **Timing and Performance Analysis**
   - **Worst-case slack:** `11.141 ns`
   - **Maximum achievable clock frequency (fMAX):**
     - **Worst-case condition:** `~55 MHz`
     - **Best-case condition:** `~112 MHz`
   - The design met the **50 MHz target frequency** without violations.

### **Conclusion from Simulation**
The simulation successfully validated the **FSM behavior, floating-point calculations, and display logic**. The testbench automated verification by comparing expected outputs with computed results, ensuring correctness before deployment to the FPGA.

---

## **FPGA Demonstration**
### **Overview**
After simulation, the design was implemented and tested on the **DE1-SoC FPGA**. The FPGA execution validated the real-time performance of stock market data processing.

### **Steps for FPGA Execution**
1. **Data Initialization**
   - The stock data (AAPL, NVDA, BTCUSDT) was stored in **ROM**.
   - The system loads the selected dataset into **RAM** upon user selection.
   
2. **Computation Execution**
   - The user presses the **start button** to initiate **exponential smoothing**.
   - Floating-point multiplications and addition run in a **pipeline**, ensuring high-speed execution.
   - The final smoothed stock price is stored in RAM.

3. **Displaying the Results**
   - The **seven-segment display** shows:
     - System state (`WRITE`, `READ`, `SMOOTH`, `COMPLT`).
     - The computed stock price value when the **read button** is pressed.

### **FPGA Testing Observations**
1. **FSM Control Worked as Expected**
   - The FPGA executed the full FSM sequence with correct state transitions.
   - Rapid state transitions made some intermediate states less visible on the display.

2. **Floating-Point Computation Accuracy**
   - The FPGA correctly computed the exponential smoothing values.
   - Computed results were **identical to the simulation values**.
   - The system maintained numerical stability in real-time operation.

3. **Seven-Segment Display Output Matched Simulation**
   - The **displayed numerical values** were correctly converted to BCD format.
   - The final computed stock price was **accurately shown** when the **read button** was pressed.

### **Conclusion from FPGA Execution**
The FPGA implementation confirmed the real-world applicability of the **FSM, memory operations, and floating-point computations**. The results closely matched the **simulation expectations**, ensuring **functional correctness** and **hardware reliability**.

