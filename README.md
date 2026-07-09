# STM32 Bluetooth Buzzer Controller 🎵📶

A meeting room invitation prototype built with STM32 microcontrollers. This system allows a host to press a button on an STM32F429I-DISC1 transmitter, sending a wireless Bluetooth command to an STM32 Nucleo-F429ZI receiver located outside the room. The receiver then triggers a specific PWM melody on a passive buzzer and toggles a status LED to politely signal the guest to come in—eliminating the need to shout or leave the desk.

This project demonstrates best practices in embedded systems, specifically utilizing Hardware PWM for precise frequency generation and non-blocking Interrupt Service Routines (ISRs) with a state machine to prevent SysTick deadlocks.

---

## 🚀 Features

- **Wireless Microcontroller Communication: Receives commands from an STM32F429I-DISC1 via paired HC-08 Bluetooth modules.
- **Hardware PWM Audio: Uses Advanced Timer 1 (`TIM1`) to generate clean 50% duty cycle square waves for a passive buzzer.
- **Dynamic Pitch Control: Real-time frequency adjustments using Auto-Reload Preload (ARPE) and shadow registers.
- **Non-Blocking Architecture: UART interrupts are kept blindingly fast (only updating flags), while the heavy lifting and delays happen safely inside the main loop.

---

## 🛠️ Hardware Requirements

1. Receiver Microcontroller: STM32 Nucleo-F429ZI (Runs this code)
2. Transmitter Microcontroller: STM32F429I-DISC1
3. Bluetooth Modules: 2x HC-08 Serial Bluetooth Modules (Paired)
4. Audio: Passive Buzzer
5. Misc: Jumper wires and breadboard (optional led).

---

## 🔌 Pin Configuration & Wiring

1. Nucleo Receiver (Placed outside the meeting room)
|  Component  | STM32 Pin | Peripheral / Function | Notes                                       |
|-------------|-----------|-----------------------|---------------------------------------------|
|Buzzer Signal|`PE9`      |`TIM1_CH1` (PWM)       |Connect through a small resistor if required.|
|Bluetooth TX |`PA3`      |`USART2_RX`            |STM32 receives data here.                    |
|Bluetooth RX |`PD5`      |`USART2_TX`            |STM32 transmits data here (optional).        |           
|Status LED   |`LD67_Pin` |`GPIO_Output`          |Toggles on successful Bluetooth command.     |

2. Discovery Transmitter (STM32F429I-DISC1 - Kept on the host's desk)
|    Component    | STM32 Pin | Peripheral / Function | Notes                                          |
|-----------------|-----------|-----------------------|------------------------------------------------|
|User Button (B1) |`PA0`      |`GPIO_Input`           |Triggers the '1' payload to be sent.            |
|Status LED       |`GND`      |`GPIO_Output`          |Green LED. Illuminates while the button is held.|
|Bluetooth TX     |`PD2`      |`USART5_RX`            |STM32 receives data here (typically `PD2`).     |
|Bluetooth RX     |`PC12`     |`USART5_TX`            |STM32 transmits data here (typically `PC12`).   | 
(Note: Ensure the Bluetooth modules share a common GND with their respective STM32 boards and are powered with the correct voltage, usually 3.3V or 5V depending on your module's breakout board).

---

## 🧠 How It Works

1. The Transmitter: The STM32F429I-DISC1 polls the User Button (`PA0`). When pressed, it transmits a `1` payload over `UART5` to its paired HC-08 module. Software debouncing prevents spamming.
2. The Listener: The Nucleo receiver is configured to listen for 1 byte of data on `USART2` using interrupts (`HAL_UART_Receive_IT`).
3. The Interrupt (ISR): When a byte (like the value `1`) arrives from the STM32F429I-DISC1, the processor immediately pauses, jumps into the callback, toggles a state flag (`buzz`), and exits back to the main loop in microseconds. It does not use `HAL_Delay()` here to avoid crashing the SysTick timer.
4. The State Machine: The `while(1)` loop constantly monitors the `buzz` flag. When it detects a change, it executes the heavy tasks: calculating frequencies, driving the PWM timer (`TIM1`), and handling delays to play a sequence of notes.
5. The Audio: The `PlayNote()` function handles the hardware-level adjustments, tweaking the timer's `ARR` register to change pitch while maintaining a 50% duty cycle, and toggling the `MOE` (Main Output Enable) bit to ensure complete silence between notes.

---

## 💻 Getting Started

1. Clone the repository:
```bash
git clone https://github.com/zehraguen/STM32-Meeting-Room-Buzzer.git
```
2. Import into IDE: Open STM32CubeIDE, go to File -> Import -> General -> Existing Projects into Workspace, and select the cloned folders (nucleo_slave and stm32_master).
3. Build & Flash: Connect your boards one at a time, click the Build (hammer) icon, and then the Run (green play button) icon to flash the firmwares.
4. Test: Power up both boards. Press the blue User Button on the Discovery transmitter board. The Discovery's green LED will light up, the Nucleo's LED will toggle, and the buzzer will play a melody!

---

## 📝 License

This project is open-source and available under the MIT License. Feel free to use, modify, and distribute it as you see fit.