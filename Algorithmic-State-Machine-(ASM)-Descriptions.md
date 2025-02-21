<img width="808" alt="top_level_entity_ASM" src="https://github.com/user-attachments/assets/f6bf2502-5d62-4344-ac6d-6fc27d1fe665" />

## **Top-Level Entity ASM**
### **Overview**
The **Top-Level Entity ASM** manages the overall flow of stock market data processing on the FPGA. It coordinates user input, memory operations, data processing, and result display. The system ensures smooth operation by utilizing a **Mealy-type FSM** that transitions through different states based on user interactions and data readiness.

### **State Descriptions**
1. **IDLE (Default State)**
   - The system waits for user input.
   - Selection switches (`sel_sw[9:0]`) and buttons (`start`, `read_button`) are monitored.

2. **SEL (Selection State)**
   - The user selects the stock dataset (`AAPL`, `NVDA`, `BTCUSDT`).
   - The processing type is chosen (currently, only **exponential smoothing** is implemented).
   - The system transitions to `RAM_PROCESS` upon confirmation.

3. **RAM_PROCESS (Data Transfer)**
   - The selected dataset is loaded from **ROM** and written into **RAM**.
   - The FSM waits until data transfer is complete before proceeding.

4. **EXPONENTIAL_SMOOTHING (Computation Phase)**
   - The system applies the **exponential smoothing algorithm** to the stock data.
   - Floating-point arithmetic is handled by the **e_fp_op** module.
   - The FSM waits for the computation to complete before proceeding.

5. **DISPLAY_RESULT (Final Computation Output)**
   - The processed results are retrieved from **RAM**.
   - Results are sent to the **seven-segment display** for visualization.
   - If the `read_button` is pressed, the system moves to `DISPLAY_INT_RESULT`.

6. **DISPLAY_INT_RESULT (User-Interactive Data Browsing)**
   - Users can manually browse through stored stock price values.
   - The selected value is converted to **BCD format** and displayed.
   - The system remains in this state until reset.

### **Display Integration**
- A **7-segment display** is used to show state names (`WRITE`, `READ`, `SMOOTH`, `COMPLT`) and numerical stock values.
- **Multiplexed data paths** ensure seamless communication between **RAM**, computation, and display components.

### **Key Takeaways**
- **FSM-based control ensures structured data flow.**
- **Seamless integration of RAM, computation, and display.**
- **User interaction via switches and buttons determines stock selection and operation type.**

---
<img width="433" alt="e_fp_op_ASM" src="https://github.com/user-attachments/assets/72157074-6327-4246-b091-96b62ac9f9b9" />

## **Floating-Point Computation ASM**
### **Overview**
The **Floating-Point Computation ASM** (implemented in `e_fp_op`) is responsible for performing arithmetic operations required for **exponential smoothing**. The module ensures efficient floating-point calculations using a combination of **parallel multiplication** and **serial addition**.

### **State Descriptions**
1. **IDLE (Default State)**
   - The system waits for a start signal.
   - Inputs (`dsp_dataa`, `dsp_datab`) are monitored.

2. **LOAD (Data Loading)**
   - Floating-point data is retrieved and stored in registers.
   - The system prepares for multiplication.

3. **START_MULS (Parallel Multiplication Phase)**
   - Two multiplications execute in parallel:
     - `e_fp_mul`: Computes `α × x_T`
     - `e_fp_mul_minusalpha`: Computes `(1 - α) × S_{T-1}`
   - The system transitions when both multiplications are done.

4. **WAIT_MULS (Multiplication Completion Check)**
   - The FSM waits until both multiplication results are available.
   - Once complete, the system moves to addition.

5. **START_ADD (Floating-Point Addition Phase)**
   - The results of multiplication are added together using `e_fp_add`.
   - This completes the exponential smoothing computation.

6. **WAIT_ADD (Addition Completion Check)**
   - The system waits for the addition process to complete.
   - Once done, the smoothed result is stored.

7. **COMPUTE_DONE (Final Output & Transition Back to IDLE)**
   - The computed floating-point result is output (`result`).
   - The system signals `dsp_done`, marking the end of computation.
   - The FSM resets and waits for the next start signal.

### **Optimization Strategies**
- **Parallel multiplication** reduces latency.
- **Serial addition ensures accuracy and stability.**
- **Modular FSM design allows easy integration with the top-level controller.**

### **Key Takeaways**
- **Floating-point arithmetic using IEEE-754 format.**
- **Efficient FSM-based execution for sequential computation.**
- **Seamless data transfer between RAM and computation units.**


