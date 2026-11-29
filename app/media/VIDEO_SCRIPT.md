# FastBio capstone video: script

About 8 minutes. Each part says what is on screen and what to say. Fill in everything in [brackets] before recording. Speak it in your own words; this is a guide, not something to read word for word.

Before you record:
- Start the app once so the fonts and window are ready, then close it.
- Connect to Tailscale so the GPU server is reachable for part 7.
- Set the screen to 1440x900 or larger and close other windows.

---

## 1. Title card (0:00 to 0:10, must stay 10 seconds)

**On screen:** a still title card, nothing else moving. Hold it for the full 10 seconds before you start talking.

```
FastBio: A Cross-Vendor GPU Kernel Library for Biomedical Computing

[Student name]   [Roll number]
[Team members, if any]
Mentor: [Mentor name]

Thapar Institute of Engineering and Technology, Patiala
Capstone Project [Year]
```

**Say (after the 10 seconds):**
"Hi, I am [name], and this is our capstone project, FastBio, a cross-vendor GPU kernel library for biomedical computing, at Thapar Institute of Engineering and Technology."

---

## 2. The problem (0:10 to 0:50)

**On screen:** your face, or the app on the ready screen.

**Say:**
"Biomedical AI models, like the ones that find tumours in pathology slides or warn about patients getting worse in the ICU, are usually built with generic PyTorch operations. They are accurate, but slow. A hospital usually has one modest GPU and a strict time limit, so these models are hard to use in real time.

FastBio fixes that. It is a library of fused GPU kernels. You give it a PyTorch model you already use, and it replaces the slow parts with our own kernels. The model gives the same answers, but runs several times faster, on the same GPU. It works on both NVIDIA and AMD from one source.

Using it is one line of code: model equals fastbio dot accelerate, model."

---

## 3. Components of the project (0:50 to 2:00)

**On screen:** a simple diagram or slide with the blocks below, then the project folder.

**Say:**
"The project has two parts.

The first part is the FastBio library itself, which is the actual product. It has four steps inside: it profiles the model to see every GPU kernel PyTorch launches, it matches those against our library of 10 kernels, it replaces them with fused kernels for your GPU, and it checks that the outputs still match PyTorch.

The 10 kernels cover 4 areas: pathology, clinical ICU data, genomics, and protein structure.

The second part is the FastBio desktop app, which is what you will see in this video. It is how a user sees what the library does. It has these modules:
- A Python backend, server.py, built with FastAPI. It handles the SSH connection to our GPU server, reads live GPU data, and runs the terminal.
- A frontend in plain HTML, CSS and JavaScript. The run animation is drawn on a canvas at 60 frames per second.
- A desktop window, app.py, which opens the same screen as a native app on Mac or Windows, without a browser.
- A benchmarks file with our recorded runs for each GPU.
- A live terminal to the GPU server, using xterm.js over a websocket."

---

## 4. Connections (2:00 to 2:40)

**On screen:** a diagram: Laptop (FastBio app) → Tailscale → GPU server (RTX A4000).

**Say:**
"This is a software project, so there is no wiring, but there is one network connection. Our GPU server has an NVIDIA RTX A4000 with 16 GB. The app connects to it over SSH, through Tailscale, using a password or an SSH key.

Once connected, the app runs nvidia-smi on the server every second and shows the GPU name, utilisation, memory, temperature and power. The terminal opens a real shell on the same server."

---

## 5. Inputs required (2:40 to 3:05)

**On screen:** the app, pointing at each control.

**Say:**
"For the library, the only input is a PyTorch model.

For the app, the inputs are:
- which workload to run: tumour detection, ICU early warning, or genome assembly,
- which GPU: A100, H100, MI300X or our RTX A4000,
- and, for the live part, the server address, username, and a password or SSH key."

---

## 6. How to start, stop, and fix problems (3:05 to 4:15)

**On screen:** the README file open, then a terminal where you type the commands.

**Say:**
"All the steps are in the README file in the project folder.

To start: you need Python 3.10 or newer. Install the packages once with pip install minus r requirements dot txt, plus pywebview. Then run python app.py. On a Mac you can also just double-click FastBio dot app.

To stop: close the window. If you started it from the terminal, press Control C.

Some common problems:
- If the Mac says the app cannot be opened, right-click it, choose Open, then Open again. This is only the first time.
- If pywebview is not installed, the app opens in your browser instead. You can also run python server.py and open localhost 8000.
- If port 8000 is busy, set the FASTBIO_PORT environment variable to another port.
- If the SSH connection fails, check that Tailscale is connected and the host, user and password are right. The error message is shown under the Connect button.
- If you cannot reach the server, there is a fake test server in the tools folder, so you can still test the connection and terminal locally."

---

## 7. Execution (4:15 to 7:00)

### 7a. How it works (4:15 to 5:00)

**On screen:** press `H`. Let the walkthrough play.

**Say (over it, briefly):**
"This walkthrough shows what the library does when you call accelerate. It takes the UNI pathology model and profiles one pass, which is 81,792 small GPU kernel launches for a single tile batch. A whole slide is 11 tile batches. It matches them to our tumour detection kernel, fuses them into 6 kernels, checks that the output is the same, and gives back a faster model with the same call as before."

Press `H` to close.

### 7b. The run (5:00 to 6:00)

**On screen:** Tumor detection selected, RTX A4000 selected, ready screen. Press `R`.

**Say:**
"Now the main screen. Both sides start together when I press Run. The top lane is PyTorch, firing tens of thousands of tiny kernels. The bottom lane is FastBio, doing the same work with 6 fused kernels per batch. By the time PyTorch finishes one slide, FastBio has finished five.

The run you see replays our recorded benchmark runs, so the comparison is side by side and repeatable."

Wait for the reveal, then point at each column.

"On the left, the speedup. In the middle, proof that the answers are the same: the tumour regions from both sides line up exactly. I can drag across the image to compare them. On the right, what it means at scale: a lab doing 1,500 slides a day needs 45 hours of GPU time with PyTorch. One GPU cannot keep up. With FastBio it is under 9 hours, and about 6 lakh rupees saved a year on rented GPUs."

### 7c. Other workloads and GPUs (6:00 to 6:30)

**On screen:** press `2` for ICU, press `R`. Then click MI300X and press `R` again.

**Say:**
"It is not just pathology. This is a 64-bed ICU ward, each bed showing a real patient's heart rate. And this is the same model on an AMD MI300X, from the same source code."

### 7d. Supported models (6:30 to 6:45)

**On screen:** press `M`.

**Say:**
"These are the 12 models we support across the 4 areas, and the 10 kernels with how each one is checked against PyTorch."

### 7e. Live GPU server (6:45 to 7:00)

**On screen:** press `T`, connect, type `nvidia-smi` in the terminal.

**Say:**
"And this is our actual GPU server, live. You can see the utilisation and memory updating every second, and a real terminal on the machine."

---

## 8. Final results (7:00 to 7:45)

**On screen:** a results slide with the table below, or the app's reveal screen.

| Workload | GPU | PyTorch | FastBio | Speedup |
|---|---|---|---|---|
| Tumour detection (UNI), per whole slide | RTX A4000 | 108.35 s | 21.23 s | 5.1x |
| Tumour detection (UNI), per whole slide | A100 80GB | 53.02 s | 8.36 s | 6.3x |
| ICU early warning (GRU) | RTX A4000 | 1,140 ms | 46 ms | 24.8x |
| Genome assembly | RTX A4000 | 690 s | 216 s | 3.2x |

Medians of 50 runs, FP16, against PyTorch eager. A whole slide is 11 tile batches.

**Say:**
"Here are the results from our benchmark runs, the median of 50 runs each. Tumour detection is 5.1 times faster on our A4000 and 6.3 times on an A100. ICU early warning is 24.8 times faster. Genome assembly is 3.2 times faster. In every case the outputs match PyTorch: the same tumour mask, the same ICU alerts, the same genome contigs.

At scale, on a rented A4000: a lab's 1,500 slides a day go from 45 hours of GPU time to under 9, saving about 6 lakh rupees a year. Assembling 200 isolates a day goes from 38 hours to 12, saving 4.3 lakh. Scoring 2,000 ICU beds every minute goes from 14 hours a day to 35 minutes."

---

## 9. Close (7:45 to 8:00)

**On screen:** back to the app or the title card.

**Say:**
"Biomedical AI was built assuming unlimited compute. FastBio makes it run on the one GPU a hospital actually has. Thank you."
