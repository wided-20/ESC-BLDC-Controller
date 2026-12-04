# 

# \# ESC-BLDC-Controller

# 

# A sensor-based three-phase Brushless DC (BLDC) motor controller

# designed for an electric scooter.

# 

# The firmware implements six-step commutation using Hall sensors,

# PWM control, potentiometer input and braking management.

# 

# \## Target Board

# 

# \- Board: Infineon AURIX TC375 Lite Kit V2

# \- Language: Embedded C

# \- Driver library: Infineon iLLD

# \- Development environment: AURIX Development Studio

# \- Hardware design tool: Proteus

# 

# The firmware was originally developed for the PIC18F25K40

# and subsequently ported to the AURIX platform.

# 

# \## Repository Structure

# 

# &#x20;   ESC-BLDC-Controller/

# &#x20;   ├── firmware/

# &#x20;   │   └── Cpu0\_Main.c

# &#x20;   ├── hardware/

# &#x20;   │   └── ESC-PCB-3PWM.pdsprj

# &#x20;   ├── .gitignore

# &#x20;   └── README.md

# 

# | File | Description |

# | --- | --- |

# | firmware/Cpu0\_Main.c | Main firmware containing motor control, Hall sensor acquisition, PWM generation, ADC acquisition and braking logic. |

# | hardware/ESC-PCB-3PWM.pdsprj | Proteus hardware design project for the BLDC motor controller. |

# | .gitignore | Excludes local Proteus workspace files from version control. |

# | README.md | Project documentation and firmware configuration. |

# 

# \## Pin Mapping

# 

# The following mapping corresponds to the CONFIGURATION

# section of Cpu0\_Main.c.

# 

# | Signal | Pin | Function |

# | --- | --- | --- |

# | Hall A | P00.1 | Rotor position input |

# | Hall B | P00.2 | Rotor position input |

# | Hall C | P00.3 | Rotor position input |

# | Brake | P00.4 | Active-low brake input |

# | AH | P02.0 | Phase A high-side PWM |

# | BH | P02.1 | Phase B high-side PWM |

# | CH | P02.3 | Phase C high-side PWM |

# | AL | P02.4 | Phase A low-side GPIO |

# | BL | P02.5 | Phase B low-side GPIO |

# | CL | P02.6 | Phase C low-side GPIO |

# | Potentiometer | AN36 | Analog duty-cycle input (EVADC) |

# 

# Note: AN36 is the intended potentiometer input. The current

# firmware defines EVADC Group 0 and Channel 0 as placeholders.

# The actual mapping must be verified against IfxEvadc\_PinMap.h.

# 

# \## Configuration Switches

# 

# | Switch | Current value | Value 0 | Value 1 |

# | --- | --- | --- | --- |

# | DIAG\_MODE | 1 | Normal motor operation | Diagnostic PWM on AH; Hall sensors and brake ignored, low-side outputs disabled during diagnostic operation |

# | DIAG\_USE\_POT | 1 | Fixed diagnostic duty cycle using g\_potDiag | Potentiometer controls diagnostic duty cycle |

# | BRAKE\_MODE | 1 | Freewheeling with all transistors off | Dynamic braking using the three low-side outputs |

# 

# \## Current Operating Mode

# 

# The firmware is currently configured in diagnostic mode,

# with the potentiometer controlling the PWM duty cycle on AH

# (P02.0).

# 

# BRAKE\_MODE is configured for dynamic braking, but braking

# logic is bypassed while diagnostic mode is active.

# 

# \## Firmware Parameters

# 

# | Parameter | Value |

# | --- | --- |

# | PWM frequency | 20 kHz |

# | ADC resolution | 12 bits |

# | Maximum duty cycle | 100% |

# | Commutation dead time | 2 µs |

# | Potentiometer lower threshold | 412 |

# | Potentiometer upper threshold | 3684 |

# 

# The pin assignments must be verified against the target board

# and the iLLD pin mapping before hardware deployment.



## **## Current Limitations**

## 

## **- The firmware is currently configured in diagnostic mode.**

## **- The potentiometer ADC group and channel mapping require validation.**

## **- Full motor operation requires disabling DIAG\_MODE and validating**

## &#x20; **the hardware connections on the target board.**



