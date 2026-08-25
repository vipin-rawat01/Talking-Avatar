# RunPod MuseTalk Setup

MuseTalk is already wired into this repo (`avatars/musetalk_avatar.py`,
`--model musetalk`), but the current RunPod Docker image
(`ghcr.io/vipin-rawat01/talking-avatar`) only bundles Ditto's weights and deps.
To try MuseTalk you need to add its weights and preprocess an avatar on the
pod. Run everything below **inside the pod**, not on Windows.

## 1. Activate the env

Same venv as Ditto (`RUNPOD_DITTO_SETUP.md`), reused here:

```bash
export DITTO_VENV=/root/ditto310
cd /workspace/LiveTalking
source "$DITTO_VENV/bin/activate"
```

If the venv doesn't exist yet, build it first per section 1 of
`RUNPOD_DITTO_SETUP.md`.

## 2. Install MuseTalk-specific pip packages

`diffusers`, `transformers`, `accelerate`, `opencv-python-headless` are
already installed for Ditto. MuseTalk additionally needs:

```bash
python -m pip install \
  face_recognition face-alignment dlib \
  huggingface_hub
```

`dlib` compiles from source — make sure build tools exist:

```bash
apt-get update
apt-get install -y build-essential cmake
```

## 3. Download model weights

Target layout under `/workspace/LiveTalking/models/` (or symlink
`/workspace/models` there if you want weights on the persistent volume):

```text
models/
├── musetalkV15/
│   ├── musetalk.json
│   └── unet.pth
├── sd-vae/
│   ├── config.json
│   └── diffusion_pytorch_model.bin (or .safetensors)
├── whisper/
│   ├── config.json
│   ├── pytorch_model.bin
│   └── preprocessor_config.json
└── face-parse-bisent/
    ├── 79999_iter.pth
    └── resnet18-5c106cde.pth
```

`dwpose` is NOT needed — it's commented out / unused in
`avatars/musetalk/utils/preprocessing.py`.

```bash
mkdir -p models/musetalkV15 models/sd-vae models/whisper models/face-parse-bisent

python - <<'PY'
from huggingface_hub import snapshot_download, hf_hub_download

# MuseTalk v1.5 unet + config
hf_hub_download("TMElyralab/MuseTalk", "musetalkV15/unet.pth", local_dir="models")
hf_hub_download("TMElyralab/MuseTalk", "musetalkV15/musetalk.json", local_dir="models")

# VAE
snapshot_download("stabilityai/sd-vae-ft-mse", local_dir="models/sd-vae")

# Whisper (HF format, used as the audio feature encoder)
snapshot_download("openai/whisper-tiny", local_dir="models/whisper")
PY
```

Face parsing weights aren't on HuggingFace — pull from the official MuseTalk
Google Drive mirror (`154JgKpzCPW82qINcVieuPH3fZ2e0P812`) or use
`gdown`/the repo's own `download_weights.sh` if you vendor it in. ResNet18
backbone:

```bash
wget -O models/face-parse-bisent/resnet18-5c106cde.pth \
  https://download.pytorch.org/models/resnet18-5c106cde.pth
```

Face detection (s3fd) weights auto-download on first run via
`torch.utils.model_zoo` — no manual step needed, just make sure the pod has
outbound internet the first time `genavatar.py` runs.

## 4. Preprocess an avatar

Upload a source video/image (talking-head framing, front-facing) to the pod,
then run:

```bash
cd /workspace/LiveTalking
python -m avatars.musetalk.genavatar \
  --file /workspace/uploads/my_avatar_source.mp4 \
  --avatar_id musetalk_avatar1 \
  --version v15
```

This writes `data/avatars/musetalk_avatar1/` with `latents.pt`, `coords.pkl`,
`full_imgs/`, `mask/`, `mask_coords.pkl` — everything `load_avatar()` in
`avatars/musetalk_avatar.py` expects.

Useful flags: `--bbox_shift` to nudge the detected mouth/jaw box,
`--extra_margin` (default 10) to extend the chin crop for v1.5.

## 5. Launch

```bash
cd /workspace/LiveTalking
source "$DITTO_VENV/bin/activate"

python app.py \
  --model musetalk \
  --avatar_id musetalk_avatar1 \
  --transport webrtc \
  --tts elevenlabs \
  --REF_FILE SEWXl8lPSO01tdGbWECX \
  --listenport 8010 \
  --fps 25 \
  --batch_size 4
```

`--batch_size` controls how many frames MuseTalk infers per UNet forward
pass — start at 4 and raise it if the GPU has headroom (A100 recommended,
same as Ditto).

## 6. Smoke test

Open the RunPod HTTP URL for port `8010` (`/index-en.html`), click
**Connect**, then test **Echo**. Backend logs should show the avatar loading
from `data/avatars/musetalk_avatar1` and inference batches running without
CUDA OOM. If you get a CUDA OOM, lower `--batch_size` first.
