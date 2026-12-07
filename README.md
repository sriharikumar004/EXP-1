<img width="1280" height="494" alt="image" src="https://github.com/user-attachments/assets/2345b126-353e-4f73-a307-d15ff7af3d20" />
<img width="1280" height="494" alt="image" src="https://github.com/user-attachments/assets/bdb631b3-55fb-4fa1-8bf8-6f55c54b0604" />
## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |Sriharikumar k  | **Reg. No.:** | 212225230273 |
|---|---|---|---|
| **Date:** |27-10-26 | **Batch / Section:** |26OD2248(TUESDAY) |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="2552" height="2784" alt="image" src="https://github.com/user-attachments/assets/10bad833-f681-4f8f-8fb6-7bd6dd1f7f03" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="2972" height="2976" alt="image" src="https://github.com/user-attachments/assets/ffee47d2-9783-40d1-b02b-7c8f8571c4b4" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1311" height="645" alt="image" src="https://github.com/user-attachments/assets/56898de8-6034-43dc-9291-1bbf4216d8b9" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1212" height="702" alt="image" src="https://github.com/user-attachments/assets/41ecf0ed-59fd-4709-8383-0d494ff29bea" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |  |  |  | | |
| Practical | | | | | |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | | | | | | |
| Practical | | | | | | |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="3666" height="2948" alt="image" src="https://github.com/user-attachments/assets/61cdc7dd-1cc0-4bb7-9314-c3315b08ded8" />

<img width="1280" height="494" alt="image" src="https://github.com/user-attachments/assets/d61c2556-cb6d-40e2-b42a-a0d1fa5b1574" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="3012" height="2976" alt="image" src="https://github.com/user-attachments/assets/ed172559-a0e4-4308-979c-c61eeddce34b" />
<img width="3304" height="1964" alt="image" src="https://github.com/user-attachments/assets/0ed66f63-3213-43b5-b03a-3aad815d42ff" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
