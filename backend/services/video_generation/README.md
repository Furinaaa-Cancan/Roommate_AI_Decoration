# Interior video previews

This optional module uses Stable Video Diffusion to animate a single interior rendering. The clip illustrates motion and atmosphere. It does not reconstruct the room's geometry or support an interactive walkthrough.

## Local setup

Use a Python environment with a CUDA-compatible build of PyTorch and torchvision. The original setup recommends an NVIDIA GPU with at least 12 GB of VRAM. Install the video dependencies in that environment.

```bash
python -m pip install diffusers transformers accelerate imageio imageio-ffmpeg
```

From the backend directory, place a sample rendering at `room.jpg` and run the following Python example. The first run may download model weights.

```python
import asyncio
from services.video_generation import SVDService

service = SVDService()
result = asyncio.run(service.generate_video(
    image_path="room.jpg",
    num_frames=25,
    fps=7,
    motion_bucket_id=80,
    noise_aug_strength=0.01,
))
if not result.success:
    raise RuntimeError(result.error)
print(result.video_path)
```

At 7 frames per second, 25 frames produce about 3.6 seconds of video. If you omit `num_frames`, the memory preset determines the frame count.

| Motion | Motion bucket | Noise strength |
| --- | ---: | ---: |
| Subtle | 80 | 0.01 |
| Default | 127 | 0.02 |
| Stronger, with more variation | 180 | 0.03 |

For details, see the [service implementation](svd_service.py) or the [notebook](SVD_Colab.ipynb).
