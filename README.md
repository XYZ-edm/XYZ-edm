### Hi, I'm XYZ-edm

Self-taught developer in Italy, building since 2022. I make software that runs on the machine in front of you: computer vision on a Jetson board, chess analysis inside the browser, a game you steer with an EEG headset. No cloud, no accounts, your data stays local.

## Projects you can try

### [Arrocco Plus](https://github.com/XYZ-edm/arrocco-plus) · browser extension (Chrome, Safari)

Free, unlimited analysis of your online chess games, computed on your own computer with Stockfish 19: move-by-move review, deep statistics, puzzles from your mistakes, and a small neural network fine-tuned to play like you.

**Try it:** load the `extension/` folder in `chrome://extensions`. Interface in Italian.

### [NeuroDrive](https://github.com/XYZ-edm/neurodrive) · browser game

A maze you drive with your mind: focus is the throttle, calm is the brake, blinks steer. Works without a headset.

**Try it:** [play in your browser](https://XYZ-edm.github.io/neurodrive/).

### [SortSense](https://github.com/XYZ-edm/sortsense) · computer vision on an NVIDIA Jetson

A recycling bin that photographs each item, classifies it and only sorts it when it is confident enough; otherwise it goes to general waste.

The repo is an architecture write-up with runnable sample code. Model weights and training data are private.

## Where SortSense really is

| | |
|---|---|
| Runs on | Jetson Orin Nano, 25 frames/s end to end with TensorRT |
| Curated test set (6 classes) | 97% macro-F1 |
| Real photos from my own webcam | **about 51% accuracy**. This gap is the actual problem |
| Next step | a fixed camera, plate and light inside a physical prototype, then a benchmark on real objects |

I publish the webcam number on purpose: lab accuracy says little about a bin in a real room.

## How I work

- I measure before I believe. TensorRT FP16 was faster, but it flipped 1 sorting decision out of 121 compared with the original model, so production uses FP32.
- I write down negative results. Two plausible explanations for the 97% → 51% gap (image squashing, tight crops) were tested and ruled out.
- Every project keeps a test suite that runs with one command.

Tools I use most: Python, PyTorch, TensorRT, OpenCV, JavaScript and TypeScript, React, Raspberry Pi, Arduino, Blender for the 3D-printed parts.

## Contact

Open to technical conversations and to people who want to build SortSense with me: hardware, product, or waste-management operators interested in a test.

**Email:** xyzrasp@gmail.com
