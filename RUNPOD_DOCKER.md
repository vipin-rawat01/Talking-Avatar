# RunPod Docker Deployment

This replaces the copied `ditto310` / `ditto_pydeps` environments. Do not run
`pip install` inside a pod created from this image.

## Build the image

Push `main` to GitHub. The `Build Ditto image` workflow publishes:

```text
ghcr.io/vipin-rawat01/talking-avatar:latest
ghcr.io/vipin-rawat01/talking-avatar:<commit-sha>
```

The image contains LiveTalking, Python 3.10, PyTorch 2.5.1, CUDA libraries,
cuDNN, TensorRT 8.6.1, ONNX Runtime GPU, Qwen ASR dependencies, and the pinned
official Ditto source with the `np.arctan2` compatibility patch.

GHCR packages are private by default. After the first successful build, go to
**GitHub > your profile > Packages > talking-avatar > Package settings** and
either set visibility to Public (simplest — RunPod needs no credentials), or
keep it private and add a RunPod registry credential using a GitHub PAT with
`read:packages` scope.

## RunPod template

```text
Container image: ghcr.io/vipin-rawat01/talking-avatar:latest
Container disk:  30 GB
Volume disk:     50 GB or larger
Volume mount:    /workspace
HTTP ports:      8010, 8888
GPU:             RTX 4090 (24GB) — best price/perf for real-time Ditto at
                 DITTO_STEPS=15; avoid A100 SXM unless you need >1 concurrent
                 session, it costs 3-6x more for no smoothness benefit here.
```

Required environment variable:

```text
ELEVENLABS_API_KEY=<your rotated key>
```

Useful optional variables:

```text
AVATAR_ID=ditto_woman
VOICE_ID=SEWXl8lPSO01tdGbWECX
ASR_MODEL=Qwen/Qwen3-ASR-0.6B
ASR_DEVICE=cuda:0
```

`DITTO_STEPS=15`, `DITTO_SMO_K_D=1`, and `DITTO_LIP_RESPONSE=1.2` are already
the image defaults (see `docker/ditto-env.sh`) — only set these if you want to
override them for a specific pod.

For the male avatar:

```text
AVATAR_ID=ditto_man
VOICE_ID=aSXZu6bgEOS8MXVRzjPi
```

## Persistent files

Upload avatar files to either of these locations. The first path preserves
compatibility with the current pod layout:

```text
/workspace/LiveTalking/data/avatars/ditto_woman/source.mp4
/workspace/LiveTalking/data/avatars/ditto_woman/idle.mp4
```

or:

```text
/workspace/data/avatars/ditto_woman/source.mp4
/workspace/data/avatars/ditto_woman/idle.mp4
```

On the first start only, the container downloads the required Ditto folders to:

```text
/workspace/models/ditto
```

Qwen/ModelScope cache is stored in:

```text
/workspace/cache
```

Later pod starts reuse both directories and perform no pip installation.

## Open the app

Wait until the log shows:

```text
start http server; http://<serverip>:8010/index.html
```

Then open the RunPod HTTP URL for port `8010` with `/index-en.html`.

## Updating

Push code to `main`, wait for the GitHub workflow to finish, then restart the
pod using the new `latest` image (or pin the commit-sha tag shown in GHCR).
Models and avatars remain on `/workspace`.
