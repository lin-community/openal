# openal

OpenAL 1.1 (OpenAL Soft) dynamic FFI bindings and idiomatic 3D spatial audio wrappers for Lin.

Raw bindings (`src/raw.lin`) are generated directly from the official OpenAL Soft headers (`headers/AL/al.h` and `headers/AL/alc.h`) using `bindgen --mode dynamic` (`core.ffi` ABI types + `std.ffi` C-string helpers + `LoadLibraryA`/`dlopen`, zero link-time C toolchain dependency).

## Features

- **Dynamic Loading (`core.ffi` / `std.ffi`)**: Loads OpenAL Soft / OpenAL32 at runtime with cross-platform candidate resolution (`soft_oal.dll` / `OpenAL32.dll` / `libopenal.so.1` / `libopenal.so` / `libopenal.1.dylib` / `libopenal.dylib`) and `LIN_OPENAL_LIB` environment variable override.
- **Idiomatic `defer` Resource Management**: `Device`, `Context`, `Buffer`, and `Source` all provide idempotent `Close()`/`Destroy()` methods designed for Lin's `defer`.
- **Full 3D Spatial Audio API**: `Vec3`, `Orientation`, `DistanceModel`, listener position/velocity/orientation/gain, source position/velocity/direction/gain/pitch/looping/attenuation/cones, and streaming buffer queues (`QueueBuffers` / `UnqueueBuffers`).
- **Structured Error Handling**: Automatic `alGetError()` / `alcGetError()` checking converted into `OpenAlError` with symbolic `AL_*` / `ALC_*` diagnostics and upfront parameter validation.

## Context Ownership & Size Limits

`Buffer` and `Source` retain their owning `Context` handle. Operations on buffers/sources return `ERR_INVALID_HANDLE` after the owning context is destroyed and `ERR_CONTEXT_MISMATCH` when a different context is current; use `ctx.MakeCurrent()` first. `Destroy()` temporarily switches to the owner context for cleanup if needed. `SetData` / `SetDataI16` reject byte lengths/sample counts that would overflow OpenAL's signed 32-bit `ALsizei`.

On macOS, Homebrew `openal-soft` is keg-only; besides `/opt/homebrew/lib` the loader also searches `/opt/homebrew/opt/openal-soft/lib/libopenal.dylib` and `/usr/local/opt/openal-soft/lib/libopenal.dylib`, or set `LIN_OPENAL_LIB`.

## Regenerating Raw Bindings

`src/raw.lin` is generated from `headers/AL/al.h` and `headers/AL/alc.h` with [`bindgen`](https://github.com/lin-community/bindgen):

```bash
bindgen --mode dynamic \
  --input headers/AL/al.h \
  --input headers/AL/alc.h \
  --output src/raw.lin \
  --lib openal \
  --libs "soft_oal.dll,OpenAL32.dll,libopenal.so.1,libopenal.1.dylib" \
  --env LIN_OPENAL_LIB \
  --rename keep
```

## Quick Example

```lin
import openal

fun main() -> Unit ! openal.OpenAlError {
	if !openal.IsAvailable() {
		return .Ok(.())
	}

	let dev = try openal.OpenDefaultDevice()
	defer dev.Close()

	let ctx = try dev.CreateContext()
	defer ctx.Destroy()
	try ctx.MakeCurrent()

	// Configure 3D listener at the origin looking down -Z
	try ctx.SetDistanceModel(.InverseDistanceClamped)
	try ctx.SetListenerPosition(openal.Vec3.Zero())
	try ctx.SetListenerOrientation(openal.Orientation.Default())
	try ctx.SetListenerGain(1.0)

	// Create buffer and upload 16-bit mono PCM samples
	let buf = try ctx.CreateBuffer()
	defer buf.Destroy()
	let pcm: List[I16] = [0, 12000, 24000, 12000, 0, -12000, -24000, -12000]
	try buf.SetDataI16(.Mono16, pcm, 44100)

	// Create 3D spatial source positioned to the right and slightly ahead
	let src = try ctx.CreateSource()
	defer src.Destroy()
	try src.SetBuffer(buf)
	try src.SetPosition(openal.Vec3.New(2.0, 0.0, -3.0))
	try src.SetVelocity(openal.Vec3.Zero())
	try src.SetGain(0.8)
	try src.SetPitch(1.0)
	try src.SetLooping(true)
	try src.Play()

	.Ok(.())
}
```

## Environment Variables

- `LIN_OPENAL_LIB`: Optional explicit path to the OpenAL shared library (`soft_oal.dll`, `OpenAL32.dll`, `libopenal.so.1`, `libopenal.1.dylib`, etc.), taking precedence over platform defaults.

## Development & Testing

All offline unit tests run cleanly without a native OpenAL library installed; live device/context/3D tests run automatically when OpenAL Soft is available:

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
```

## License

Apache-2.0
