# exp_7_measurement_and_analysis_of_a_magic_tee

# Experiment 7 — Measurement and Analysis of a Magic Tee
---

## Aim

To measure the isolation between the E and H arms of a magic tee and study the characteristics of the magic tee.

## Apparatus Used

Klystron power supply, klystron mount, isolator, attenuator, frequency meter, VSWR meter, magic tee and matched terminations.

## Experimental Setup

<img width="863" height="215" alt="image" src="https://github.com/user-attachments/assets/ffa30dc6-d64e-4042-b5bd-a7d08833dc7c" />


---

## Theory

A four-port junction combining an E-plane and an H-plane tee is called a **hybrid tee**. When matching elements are introduced to reduce reflections it becomes a **magic tee**.

<img width="438" height="357" alt="image" src="https://github.com/user-attachments/assets/96c95d2e-d089-4a01-b7c8-d79df4788936" />


The arm forming an H-plane tee with the collinear arms is the **H-arm** (shunt arm); the arm forming an E-plane tee with them is the **E-arm** (series arm). The shunt and series arms are polarised — the voltage vectors in the two arms are perpendicular — so as long as nothing in the junction rotates the polarisation there can be no coupling between them. Posts and irises match the E and H arms to minimise reflections from these two ports.

The "magic" lies in how power divides among the arms:

* A signal fed into the shunt (H) arm divides equally and **in phase** into the two side arms, with no coupling to the E-arm.
* A signal fed into the series (E) arm also divides equally into the two side arms, but the halves are **180° out of phase**, with no coupling to the H-arm.
* Power fed into one side arm divides equally into the shunt and series arms with no coupling to the other side arm.

That is, **opposite arms of a magic tee are isolated**. The magic tee can also be used as a signal combiner: signals fed into both side arms combine in phase at the H-arm and 180° out of phase at the E-arm.

A magic tee is normally characterised by two quantities:

1. **Isolation between E and H arms** — with power P_E flowing into the E-arm and P_H flowing out of the H-arm (both collinear arms match-terminated):

   ```
   Isolation (dB) = −10 log₁₀ (P_H / P_E)
   ```

2. **Power division in the collinear arms** — the power fed into either the E or H arm should divide equally between the side arms when the opposite port is match-terminated. With P_C1 and P_C2 the side-arm powers:

   ```
   Coupling (dB) = −10 log₁₀ (P_C1 / P_H) = −10 log₁₀ (P_C2 / P_H)
   ```

---

## Procedure


1. Set up the equipment as shown in Figure.
2. Keep the control knobs of the klystron power supply as follows:

   | Control | Setting |
   |---|---|
   | Mode switch | AM |
   | Beam voltage knob | Fully anti-clockwise |
   | Repeller voltage knob | Fully clockwise |
   | Meter switch | Cathode voltage position |
3. Measure the values from the VSWR meter for E-Arm and H-Arm as input port.

## Observation (Measurement of isolation between E and H arms)


### Table 1: Isolation between E-Arm (Port 4) and H-Arm (Port 3)

* **Fixed Operating Frequency:** 9.45 GHz
* **Reference Incident Power Level:** 0 dB
* **Attenuator Reference (A₁):** 40.0 dB

| Input Port | Power Fed | Output Port | Matched Terminations | Attenuator Reading A₂ (dB) | Output Power (dB) | Isolation (dB) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Port 4 (E-Arm)** | P_E | **Port 3 (H-Arm)** | Ports 1 & 2 | 74.8 | -34.8 | **34.8** |
| **Port 3 (H-Arm)** | P_H | **Port 4 (E-Arm)** | Ports 1 & 2 | 75.4 | -35.4 | **35.4** |

### Table 2: Power Division in Collinear Arms (Ports 1 & 2)

| Input Port | Output Port | Matched Terminations | Attenuator Reading A₂ (dB) | Output Power (dB) | Coupling / Division (dB) | Phase Relationship |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Port 3 (H-Arm)** | Port 1 (Side Arm 1) | Ports 2 & 4 | 43.3 | -3.3 | **3.3 dB** | In-Phase (0°) |
| **Port 3 (H-Arm)** | Port 2 (Side Arm 2) | Ports 1 & 4 | 43.2 | -3.2 | **3.2 dB** | In-Phase (0°) |
| **Port 4 (E-Arm)** | Port 1 (Side Arm 1) | Ports 2 & 3 | 43.4 | -3.4 | **3.4 dB** | Out-of-Phase (180°) |
| **Port 4 (E-Arm)** | Port 2 (Side Arm 2) | Ports 1 & 3 | 43.3 | -3.3 | **3.3 dB** | Out-of-Phase (180°) |

### Table 3: Isolation between Collinear Arms (Port 1 & Port 2)

| Input Port | Output Port | Matched Terminations | Attenuator Reading A₂ (dB) | Output Power (dB) | Isolation (dB) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Port 1** | Port 2 | Ports 3 & 4 | 72.1 | -32.1 | **32.1 dB** |
| **Port 2** | Port 1 | Ports 3 & 4 | 72.3 | -32.3 | **32.3 dB** |

<img width="1280" height="684" alt="image" src="https://github.com/user-attachments/assets/a1ca9fa9-07a1-435a-b957-f91798f6ad3b" />


## Precautions

* Check the connections before switching on the kit.
* Make all connections properly.
* Take the observations carefully.

## Conclusion

The characteristics of the magic tee were studied at an operating frequency of 9.45 GHz. The isolation between the E-arm and H-arm was found to be 34.8 dB. The power division imbalance between the collinear arms was found to be 0.1 dB, confirming nearly equal power division. Thus, the adder and difference properties of the magic tee were verified.
