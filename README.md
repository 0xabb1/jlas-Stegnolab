# jlas-Stegnolab
For Digital forensic and incident course led by jeffrey lanyon
https://drive.google.com/drive/folders/1vwyzi4c7JQ6sF945KhZre6l83l-e9VqK?usp=sharing

jlas-Stegnolab is jeffreylanyon-abhisheksinghlab

Install
Use Python 3.10 or newer in the project root. Dependency installation normally needs a package index. Application operations run offline.

macOS, Linux and windows

python3 -m venv .venv
source .venv/bin/activate
python -m pip install .
Windows PowerShell

py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install .
The original python -m pip install -r requirements.txt command also installs the project from its root. Runtime dependencies are cryptography, NumPy and Pillow. Tests require the development extras, including jsonschema. Use a trusted, updated environment.

Launch the desktop prototype
Install the Python package as above, keep that virtual environment active and follow the desktop prerequisites and setup. With Node 24, stable Rust and the platform WebView dependencies available, run these commands from the project root.

cd desktop
npm ci
npm run desktop
The first build downloads dependencies and compiles the native app. It opens on a synthetic sample with real analysis results. Choose Open image or drop a working copy into the window. Switch to Steganalysis to explore a bit plane or Compare to select a reference. Export report asks for a new output directory name. Hide and extract remain CLI commands. Return to the project root for the commands below.

Run a synthetic experiment
Start in a fresh directory after installing. These commands create a new lab-output directory and then work inside it. Use a fresh directory for each run. The two fixture commands use exclusive creation.

python -c "from pathlib import Path; Path('lab-output').mkdir()"
cd lab-output
python -c "import numpy as np; from PIL import Image; a=np.random.default_rng(42).integers(0,256,(512,512,3),dtype=np.uint8); f=open('cover.png','xb'); Image.fromarray(a).save(f,format='PNG'); f.close()"
python -c "from pathlib import Path; Path('message.txt').open('xb').write(b'Digital forensics lab')"
python -m stegolab capacity cover.png
python -m stegolab hide cover.png message.txt stego.png --method lsb --cipher aes256
python -m stegolab extract stego.png recovered.txt --method lsb
python -m stegolab analyze stego.png --reference cover.png
python -c "from pathlib import Path; print('Match', Path('message.txt').read_bytes()==Path('recovered.txt').read_bytes())"
Expect 98,251 bytes of RGB capacity, 32,715 bytes of blue capacity and Match True. The cover is seeded noise for a functional check. Fresh salts and nonces make output PNG hashes vary. The installed stegolab command is equivalent to python -m stegolab.

Command	Inputs and behavior
capacity IMAGE	JSON plaintext byte limits by method. Zero can mean even an empty packet is too large.
hide COVER PAYLOAD OUTPUT.png	Prompts twice in a terminal. Choose --method lsb (default), matching or blue and --cipher aes256 (default), aes128 or chacha20.
extract CARRIER OUTPUT	Supply the original method. The header selects the cipher. Only authenticated plaintext can be written.
analyze CARRIER [--reference IMAGE]	JSON with SHA-256, dimensions, per-channel indicators and optional comparison against an equal-size image. Identical pixels yield null PSNR.
report IMAGE DIRECTORY [--reference IMAGE]	Creates a new private directory with a versioned JSON record and standalone HTML report.
Use a strong, unique passphrase. There is no password recovery. If protected input is unavailable, run in a terminal. Use fresh output names. Existing paths are refused. Avoid opening recovered files as executable content.

Limits. Static, opaque, 8-bit RGB PNGs only. Each image is limited to 40 million pixels and 160 MiB on disk. Plaintext is limited to 16 MiB and carrier capacity, whichever is smaller. Output PNGs discard metadata. Preserve originals separately. No JPEG, generic detector, OpenStego interoperability or post-quantum support is included.

Create an offline report
After running the synthetic experiment, stay in lab-output and run

python -m stegolab report stego.png report-01 --reference cover.png --plane 0 --case-id LAB-001 --evidence-id COPY-01 --examiner OP-01
Open report-01/index.html locally. It contains RGB histograms, the selected bit plane for each channel, SGL1 indicators, a PNG metadata inventory and comparison measurements including SSIM. Choose one plane from 0 (least significant, default) through 7. Use a new directory for each run. Protect the HTML as evidence because the embedded planes contain actual image bits.

report-01/report.json follows the version 1.0 schema. Supply --expected-sha256 and optionally --reference-sha256 with independently recorded 64-digit hexadecimal hashes to verify the working files. A mismatch stops the operation before creating the directory. Missing digests are recorded as not_checked. Case, evidence and examiner IDs are optional public labels. Avoid personal or confidential data.

Read the report guide and Phase 2 checks before interpreting a result.

Development
From the project root in an activated virtual environment, run

python -m pip install -e ".[dev]"
python -m pytest -q
python -m unittest discover -s tests -v
python -m ruff check .
python -m ruff format --check .
The two Python test runners exercise the same cases. See desktop verification for the TypeScript and Rust checks. The Phase 1 review records the baseline, changes and local verification. See engineering instructions, architecture, decisions, security, cryptography, steganography, forensic interpretation, research, roadmap and changes...
