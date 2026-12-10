# Andrea Torti

Here's a preview of some of my work, enjoy!

**I built a raw photo editing software to perfectly suit my own workflow, which also accurately emulates film stock. It's also on the Microsoft Store!**

[Ljós Website](https://andreatorti-01.github.io/Ljos)

<img src="ljos.webp" width="600" />

---

**Here goes Spectrum, an extremely small utility that helps you, on Windows, easily manage color profiles, for always ensuring accurate color reproduction for your creative work! Also on the Microsoft Store.**

[Spectrum Website](https://andreatorti-01.github.io/Spectrum/)

<img src="spectrum.webp" width="600" />

---

**CFD Software written from scratch entirely in C++! Can run on CPU (Even in parallel with OpenMP) or on your NVIDIA GPU!**

<img src="ball-80.webp" width="400" />

**On GPU, performance was the top priority, so I chose the structure of arrays approach. On CPU, arrays of structures is used for better code readability.**

<img src="rho-coalescence.webp" width="300" />

**Yes, the performance was profiled with callgrind. Down to the single function call.**

<img src="callgrind-lid-driven-100-cpu-parallel.webp" width="600" />

**Did you think I wouldn't profile the GPU too?**

<img src="cuda-kernels-detail.webp" width="600" />

---

**Onto the next one. My master thesis, actually. Have you ever eaten instant noodles? Well, sometimes their packaging is not perfectly sealed...**

<img src="defect close up.webp" width="300" />

**Having only about a hundred or so profilometer scans, I had to make the computer do its magic to split the good ones from the bad ones. The obvious solution is machine learning, but it's not easy at all with a low sample count like that. I chose to pre-train my model on synthetic data generated with blender on packages like the one below:**

<img src="blender synthetic package.webp" width="400" />

**After proper automatic pre-processing of each package profile...**

<img src="bounding box cut and paste.webp" width="550" />

**The accuracy went to 89% with very good spot detection of defects! Mission accomplished!**

<img src="package 57 with defect detected.webp" width="350" />

---

**Another one! The data you see is from an Arduino's motion sensors.**

<img src="shot.webp" width="400" />
<img src="pass_shoot.webp" width="600" />

**My friend chatgpt wrote some python software to cut 1-second samples...**

<img src="snip_snip.webp" width="300" />

**And I trained a tensorflow deep learning model to recognize what the person wearing the arduino was doing! How cool is that? Oh and it runs ON the actual arduino!**

<img src="confusion_matrix.webp" width="400" />

---

**Do you like trading? Here's a little trading game for you! Done over a weekend, needs some polish. At least it works (sometimes)**

<img src="game.webp" width="600" />

---

**Oh yeah I took a Vulkan course at university. Here's a little game running on an engine... written from scratch.**

<img src="gif3.webp" width="450" />

---

**Here you go: two static websites I made. First one: modern framework, about modern C++. Right in your face.**

[Github Pages Link](https://andreatorti-01.github.io/Cplusplus-intermediate-guide/)

<img src="cpp-website.webp" width="600" />

**Second one with some personal recipes. VanillaJS technology. Yes I even like cooking! And yes you can read it too since it's bilingual. Now that I think about it I should do a travel blog too...**

[Netlify Link](https://burro-recipes.netlify.app/index-en)

<img src="burro-recipes.webp" width="550" />

---

**Here goes the first thing I ever wrote in CUDA: Took an existing software that compresses molecule data (Smiles representation) and made it run on the GPU... 44 times faster! Oh and that's only because the disk couldn't keep up!**

<img src="molcomp.webp" width="400" />
