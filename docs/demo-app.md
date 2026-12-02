# 🖥️ Demo app


The same model, on the same GPU, PyTorch on top and FastBio below. Press one key and watch.

![Demo run](assets/demo.gif)

---

## Run it

```bash
cd app
pip install -r requirements.txt pywebview
python app.py
```

| | |
|---|---|
| 🪟 Desktop window | `python app.py` |
| 🌐 Browser | `python server.py` → http://localhost:8000 |
| 🍎 macOS | double-click `app/FastBio.app` |

Fonts and libraries are bundled, so it **works offline**.

## Keys

| | |
|:---:|---|
| <kbd>R</kbd> | Run |
| <kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> | Tumor · ICU · Genome |
| <kbd>H</kbd> | How it works (<kbd>Space</kbd> pause, <kbd>←</kbd> <kbd>→</kbd> step) |
| <kbd>M</kbd> | Models and kernels |
| <kbd>T</kbd> | GPU server |

Pick a GPU at the top right (A100, H100, MI300X, A4000) before you press <kbd>R</kbd>.

## Three workloads

<table markdown>
<tr>
<td width="33%"><img src="../assets/screens/01-tumor-result.png"></td>
<td width="33%"><img src="../assets/screens/04-icu-result.png"></td>
<td width="33%"><img src="../assets/screens/06-genome-result.png"></td>
</tr>
<tr>
<td><b>🔬 Tumor detection</b><br><sub>UNI on an H&E tile<br>144 / 144 patches identical</sub></td>
<td><b>🫀 ICU early warning</b><br><sub>GRU on 64 beds<br>AUROC 0.873 = 0.873, same 7 alerts</sub></td>
<td><b>🧬 Genome assembly</b><br><sub>2.1M paired reads<br>94 = 94 contigs, same 3 AMR genes</sub></td>
</tr>
</table>

Each result screen shows three things: **how much faster**, **proof the answer is the same**, and **what it saves** in GPU time and rupees.

## Connect a real GPU

Press <kbd>T</kbd>, enter host, port, user and password. You get live `nvidia-smi` (utilisation, memory, temperature, power) every second and a full terminal.

![GPU server drawer](assets/screens/10-server-terminal.png)

!!! tip

    **No server?** Run `python tools/fake_sshd.py 2222` and connect to `127.0.0.1`, port `2222`, password `demo`.

## Customise

| To change | Edit |
|---|---|
| The slide | `static/assets/tissue_004.png` + `tissue_004.flags.json` |
| The ward | `static/assets/ward.json` |
| The assembly graph | `static/assets/graph.json` |
| Timings and ₹/hour | `static/benchmarks.json` (or `python tools/import_runs.py FastBio_50_runs.xlsx`) |

All demo data is real and open (TCGA, MIMIC-III demo, SPAdes). Sources and licences: [`SOURCES.md`](https://github.com/DevManpreet5/FastBio/blob/main/app/static/assets/SOURCES.md).

<details markdown>
<summary><b>Developer tools</b></summary>

| | |
|---|---|
| `node tools/e2e.js` | End-to-end browser test |
| `node tools/shot.js` | Screenshots |
| `node tools/record_video.js` | Record the walkthrough |
| `tools/build_mac_app.sh` | Build `FastBio.app` |
| `python tools/build_real_assets.py` | Rebuild the demo data |

</details>

<details markdown>
<summary><b>Folder layout</b></summary>

```
app/
├── app.py          desktop window
├── server.py       FastAPI + SSH + websockets
├── static/         the UI (HTML, CSS, JS, data)
├── tools/          test, record, import
├── mockups/        the three designs we started from
├── screenshots/
└── media/          walkthrough video + script
```

</details>

