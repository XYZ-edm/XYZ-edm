### I design and build working things: hardware, computer vision, software.

High-school student in Italy, self-taught since 2022. **Looking for a co-founder** → xyzrasp@gmail.com

## SortSense: a bin that sorts waste by itself

<a href="https://smartbin.surge.sh/en/"><img src="assets/sortsense.gif" width="100%" alt="3D model of the SortSense bin: a plate turns and tips, dropping a can and then a newspaper into different compartments"></a>
<sub>3D model of the bin. The real one is built and sorting.</sub>

Put an item on the plate. A camera recognises it, the plate turns and tips, and it lands in one of four bags.

- **Mechanism:** 3D-printed rotating and tilting plate, two stepper motors driven by an Arduino
- **Vision:** runs on an NVIDIA Jetson inside the machine, no cloud
- **Self-levelling:** the camera reads printed markers and puts the plate back level
- **Plug and go:** ready to sort about 34 seconds after power-on

**[Explore it in 3D →](https://smartbin.surge.sh/en/)** · [Vision code](https://github.com/XYZ-edm/sortsense)

**Co-founder wanted:** someone strong in hardware, or who knows waste management from the inside.

## Also built

<h3>Arrocco Plus</h3>
<a href="https://github.com/XYZ-edm/arrocco-plus"><img align="left" width="380" src="assets/arrocco-plus.gif" alt="Arrocco Plus stepping through the end of a chess game, rating each move"></a>

Browser extension that reviews your online chess games move by move, free and unlimited, on your own computer. Includes an AI trained to play like you.

**[Download](https://github.com/XYZ-edm/arrocco-plus/releases/latest)** · [Code](https://github.com/XYZ-edm/arrocco-plus)<br>
<sub>Stockfish 19 · Chrome and Safari · Italian interface</sub>

<br clear="all">

<h3>NeuroDrive</h3>
<a href="https://XYZ-edm.github.io/neurodrive/"><img align="left" width="380" src="assets/neurodrive.gif" alt="NeuroDrive: an arrow drives through a maze while focus and calm meters move"></a>

A maze you drive with brain signals: focus accelerates, calm brakes, blinks steer. No headset needed to try it.

**[Play now](https://XYZ-edm.github.io/neurodrive/)** · [Code](https://github.com/XYZ-edm/neurodrive)<br>
<sub>Runs in the browser · clip: simulated signal on autopilot</sub>

<br clear="all">

## Build log, 2026

| When | What shipped |
| --- | --- |
| July | SortSense and NeuroDrive started |
| 10 Oct | Motor mount of the sorting plate printed and assembled into the bin |
| Oct | Arrocco Plus: first version |
| 2 Nov | First time the camera's decision moves the motors |
| 8 Nov | The bin starts sorting on its own at power-on |
| 22 Nov | Interactive 3D page online |

**Also open to:** internships and collaborations · xyzrasp@gmail.com
