## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | MOHAMMED FAIZEEN S | **Reg. No.:** | 26008424 |
|---|---|---|---|
| **Date:** | 29/11/2026| **Batch / Section:** |26ODJ102 |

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

<img width="739" height="1600" alt="WhatsApp Image 2026-11-29 at 10 56 02 AM" src="https://github.com/user-attachments/assets/4609e18b-b538-4111-b0e6-61d43950d473" />
<img width="739" height="1600" alt="WhatsApp Image 2026-11-29 at 10 56 03 AM (2)" src="https://github.com/user-attachments/assets/f791a725-4e4a-486e-89c5-4864f926a6d5" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="739" alt="WhatsApp Image 2026-11-29 at 10 56 02 AM (2)" src="https://github.com/user-attachments/assets/29763b04-8f5e-4d79-aa28-8d949e385d5e" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1915" height="1077" alt="exp1" src="https://github.com/user-attachments/assets/5338a853-9c32-4ddc-8f4e-0e7f18274b11" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1497" height="901" alt="exp1 kcl" src="https://github.com/user-attachments/assets/b7e15512-d9f0-4879-bcb8-508aac574d76" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="739" height="1600" alt="WhatsApp Image 2026-11-29 at 10 56 02 AM (1)" src="https://github.com/user-attachments/assets/f22e54ec-67fa-4616-9939-6d076d807e47" />

### B. KCL – Current measurements

<img width="1600" height="739" alt="WhatsApp Image 2026-11-29 at 10 56 03 AM" src="https://github.com/user-attachments/assets/338ad57d-74cc-4891-84b3-42f5e153cb3c" />

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="739" height="1600" alt="WhatsApp Image 2026-11-29 at 10 56 03 AM (1)" src="https://github.com/user-attachments/assets/ad0ff003-0385-4bea-a4a9-bb726185d9d0" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="739" height="1600" alt="WhatsApp Image 2026-11-29 at 10 56 04 AM" src="https://github.com/user-attachments/assets/badc512f-0e87-47df-ae18-62fd6b898b8a" />

<img width="739" height="1600" alt="WhatsApp Image 2026-11-29 at 10 56 04 AM (1)" src="https://github.com/user-attachments/assets/41aa976e-9d45-454f-b69b-d505e8c0b24a" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
