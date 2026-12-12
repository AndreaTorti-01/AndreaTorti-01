# Andrea Torti

MSc in Computer Science and Engineering at Politecnico di Milano. I enjoy working with C++, CUDA, machine learning and embedded devices, with a background in computer vision, signal processing and HPC.

Here's a preview of some of my work, enjoy!

### Lattice Boltzmann Method CFD in C++ and CUDA

[Repository](https://github.com/AndreaTorti-01/Lattice-Boltzmann-Method)

Lattice Boltzmann CFD software written from scratch entirely in C++. It runs on the CPU with OpenMP or on an NVIDIA GPU with CUDA.

<img src="ball-80.webp" width="400" />

On the GPU performance was the top priority, so I went with a structure of arrays layout. On the CPU I used an array of structures for better code readability.

<img src="rho-coalescence.webp" width="300" />

Performance was profiled with callgrind (CPU) and NVIDIA Nsight Compute (GPU), down to the single function call.

<img src="callgrind-lid-driven-100-cpu-parallel.webp" width="400" /> <img src="cuda-kernels-detail.webp" width="400" />

---

### PLASTIC

*Packaging Leakage and Abnormalities Safety Test for Industrial Control*

[Master thesis executive summary (PDF)](https://www.politesi.polimi.it/retrieve/249d193e-264b-4fc9-9972-feda7c3c8efb/2025_07_Torti_Executive_Summary.pdf)

Have you ever eaten instant noodles? Sometimes their packaging does not seal well.

<img src="defect close up.webp" width="300" />

I only had around a hundred profilometer scans, so pretraining on synthetic packaging generated in Blender was necessary to get satisfactory results.

<img src="blender synthetic package.webp" width="400" />

Preprocessing the package scans with OpenCV...

<img src="bounding box cut and paste.webp" width="550" />

Final accuracy: 89%, with very good spot detection of defects.

<img src="package 57 with defect detected.webp" width="350" />

---

### MOTION

*Movement Observation and Tracking through Intelligent Onboard Network*

[Repository](https://github.com/AndreaTorti-01/HAEEAI_Falzoni_Torti)

A neural network running on an Arduino, classifying football activity in real time.

<img src="shot.webp" width="400" />

<img src="pass_shoot.webp" width="600" />

I wrote a quick tool, called snip snip, to manually cut 1 second data samples for training...

<img src="snip_snip.webp" width="300" />

...then trained and quantized the deep learning model in TensorFlow.

<img src="confusion_matrix.webp" width="400" />

---

### Workshop 2.0

I made robots dance together with people! With a small team of talented engineers I designed the wearable sensors and the whole software, with one goal: dancing with a robot should feel fun and effortless. Two live events and a lot of happy dancers later, I'd say it worked.

<a href="https://youtu.be/fp5tFTlsgu4"><img src="robots-dance.webp" width="320" alt="Watch the video" /></a>

---

### Ljós and Spectrum

Using AI, I built both a raw photo editing software and a small utility to manage monitor color profiles on Windows, over a week. Both are shipped on the Microsoft Store, and I use them every day in my photography workflow.

[Ljós website](https://andreatorti-01.github.io/Ljos) · [Spectrum website](https://andreatorti-01.github.io/Spectrum/)

<img src="ljos.webp" width="400" /> <img src="spectrum.webp" width="400" />

---

### Vulkan Engine and Game

[Repository](https://github.com/AndreaTorti-01/computer-graphics-project-2024)

A game running on a custom Vulkan engine I partially wrote during a university course in computer graphics.

<img src="gif3.webp" width="450" />

---

### Molecule compression on the GPU

[Presentation](https://github.com/AndreaTorti-01/MolCompPresentation)

My first CUDA project: I ported an existing SMILES molecule compressor to the GPU and made it 44× faster. It would have been more, but the disk couldn't keep up.

<img src="molcomp.webp" width="400" />

---

### Websites

I like cooking, so I made a website with my favorite recipes.

[Burro Recipes](https://burro-recipes.netlify.app/index-en)

I also like C++, so I made a guide to get from beginner to intermediate level.

[C++ intermediate guide](https://andreatorti-01.github.io/Cplusplus-intermediate-guide/)

<img src="burro-recipes.webp" width="400" /> <img src="cpp-website.webp" width="400" />
