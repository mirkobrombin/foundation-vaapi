# vaapi

H.264 encoding on the GPU through VA-API, for Foundation programs. An encoder takes 32-bit
pixels, blue first, and gives back one Annex B access unit per picture.

- `NewEncoder` opens the render node it is given, usually `DefaultNode()`, and sets up an encoder
  of the given size, bit rate, frame rate and IDR period. It fails with `NoEncoder()` when the GPU
  has no H.264 encoder and with `TooLarge()` for a size H.264 does not allow.
- `OpenEncoder` takes a `Shape` instead: the coded size, the size of the pictures `Encode` is
  handed, which the GPU scales from, and `Baseline` for a Constrained Baseline stream. A picture
  of other proportions keeps them and is centred between black bars, where `fitted` places it.
- `Encode` uploads one picture, converts it to NV12 on the GPU and returns its coded access unit.
  Every IDR picture is preceded by its sequence and picture parameter sets, so a viewer can join at
  any IDR. `Restart` makes the next picture an IDR.
- The stream is Main profile with CABAC, or Constrained Baseline with CAVLC, with one reference
  frame. Its level, which `Level()` returns, is the lowest whose limits hold the coded size, frame
  rate and bit rate. It is rate-controlled at a constant bit rate when the driver offers it, and at
  a constant quantizer otherwise. The colours are BT.709 in the reduced range, and odd sizes are
  cropped.

## Use

```
dependency vaapi ^0.2.1 registry foundation
```

```foundation
import vaapi

fn opened(width u64, height u64) String {
    match vaapi.NewEncoder(vaapi.DefaultNode(), width, height, 4000000, 30, 60) {
        Ok(encoder): "H.264 on the GPU"
        Err(reason): reason
    }
}
```

The package links `libva` and `libva-drm`. The encoding test runs only when `VAAPI_NODE` names a
render node; with `VAAPI_STREAM` and `VAAPI_BASELINE_STREAM` set it also writes the Main stream and
the scaled Constrained Baseline stream to those paths, to be checked with an independent decoder.

## License

MIT OR Apache-2.0.
