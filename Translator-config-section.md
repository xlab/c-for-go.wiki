A documentation page for the `TRANSLATOR` section of config manifest.

An example configuration piece:
```yaml
TRANSLATOR: 
  ConstRules: 
    defines: eval
  PtrTips:
    function:
      - {target: "vorbis_synthesis_pcmout$", tips: [ref,arr]}
      - {target: ^vorbis_, tips: [ref,ref,ref]}
      - {target: ^ogg_, self: arr, tips: [ref,ref]}
  Rules: 
    global: 
      - {transform: lower}
      - {action: accept, from: "^vorbis_"}
      - {action: accept, from: "^ogg_"}
      - {action: replace, from: "^vorbis_", to: _}
      - {transform: export}
    const:
      - {action: accept, from: "^OV_"}
      - {action: replace, from: "^ov_", to: _}
    type: 
      - {action: replace, from: "_t$"}
    private:
      - {transform: unexport}
    post-global: 
      - {action: doc, from: "^ogg_u?int[0-9]+_t"} # types like ogg_uint32_t
      - {action: doc, from: "^ogg_", to: "https://xiph.org/ogg/doc/libogg/$name.html"}
      - {action: doc, from: "^vorbis_", to: "https://xiph.org/vorbis/doc/libvorbis/$name.html"}
      - {action: replace, from: _$}
      - {load: snakecase}
```

### ConstRules

Specifies the rules of constant value unfolding. There are two const scopes: `enum` and `defines`, so they are used to match the origin of value, whether it has been defined in `#define` or has been declared as enumeration.

N.B. As an example of using cgogen just to generate constant definitions check the `-nocgo` executable flag and the [spirv](https://github.com/vulkan-go/spirv) Go package.

There are three unfold rules: `eval`, `cgo` and `expand`. By default `eval` is being used by translator.

Example:
```yaml
  ConstRules: 
    defines: expand
    enums: cgo
```

Consider this C snippet:

```c
#define VK_LOD_CLAMP_NONE                 1000.0f
#define VK_REMAINING_MIP_LEVELS           (~0U)
#define VK_WHOLE_SIZE                     (~0ULL)

typedef enum VkResult {
    VK_SUCCESS = 0,
    VK_NOT_READY = 1,
    VK_TIMEOUT = 2,
}

#define paNoDevice ((PaDeviceIndex)-1)
#define paFloat32        ((PaSampleFormat) 0x00000001) /**< @see PaSampleFormat */
#define paInt16          ((PaSampleFormat) 0x00000008) /**< @see PaSampleFormat */
```

#### `eval` constants

Eval unfold method simply substitutes the values of constants as evaluated by cznic/cc. If the value cannot be evaluated, then its value being expanded (see [expand constants](https://github.com/xlab/cgogen/wiki/Translator-config-section#expand-constants) below). The latter might introduce compilation errors, so either skip these constants or use [cgo constant aliases](https://github.com/xlab/cgogen/wiki/Translator-config-section#cgo-alias) (see below).

```go
const (
	// LodClampNone as defined in vulkan/vulkan.h:95
	LodClampNone = 1000
	// RemainingMipLevels as defined in vulkan/vulkan.h:96
	RemainingMipLevels = 4294967295
	// WholeSize as defined in vulkan/vulkan.h:98
	WholeSize = 18446744073709551615
)


// Result enumeration from https://www.khronos.org/registry/vulkan/specs/1.0/man/html/VkResult.html
const (
	Success                   Result = iota
	NotReady                  Result = 1
	Timeout                   Result = 2
)

const (
	// PaNoDevice as defined in portaudio/portaudio.h:169
	PaNoDevice = -1
	// PaFloat32 as defined in portaudio/portaudio.h:436
	PaFloat32 = ((SampleFormat)(0x00000001))
	// PaInt16 as defined in portaudio/portaudio.h:439
	PaInt16 = ((SampleFormat)(0x00000008))
)
```

All constants except `PaFloat32` and `PaInt16` were set to their values, and hopefully for us a type casting expression has a typed constant value in Go (in C they are no more than text substitutions). Note that `RemainingMipLevels` and `WholeSize` has no sense in this context now.

#### `expand` constants

Expanding is an unfold method when an ad-hoc state-machine implemented in a few hours can be useful for transferring constant expressions from C to Go with minimal modifications. Remember `PaFloat32` from the last section? Here we are pursuing this idea because we like that behaviour.

```
const (
	// LodClampNone as defined in vulkan/vulkan.h:95
	LodClampNone = 1000.0
	// RemainingMipLevels as defined in vulkan/vulkan.h:96
	RemainingMipLevels = (^uint32(0))
	// WholeSize as defined in vulkan/vulkan.h:98
	WholeSize = (^uint64(0))
)

// Result enumeration from https://www.khronos.org/registry/vulkan/specs/1.0/man/html/VkResult.html
const (
	Success                   Result = iota
	NotReady                  Result = 1
	Timeout                   Result = 2
)

const (
	// PaNoDevice as defined in portaudio/portaudio.h:169
	PaNoDevice = ((DeviceIndex)(-1))
	// PaFloat32 as defined in portaudio/portaudio.h:436
	PaFloat32 = ((SampleFormat)(0x00000001))
	// PaInt16 as defined in portaudio/portaudio.h:439
	PaInt16 = ((SampleFormat)(0x00000008))
)
```

This implementation has a very naive backend so could not always deliver, but when it does, results are looking smooth. Note that `RemainingMipLevels` and `WholeSize` have an obvious reason being here and `LodClampNone` is expected to be a floating point value.

#### `cgo` alias

The most simple unfold that writes an alias to the original const, this implies that you'll need to keep CGo and headers in place to compile that code, even there is nothing except the constants (the spirv case). If the target is a define then it will be evaluated or expanded (whenever the evaluation fails).

```go
// Result enumeration from https://www.khronos.org/registry/vulkan/specs/1.0/man/html/VkResult.html
const (
	Success                   Result = C.VK_SUCCESS
	NotReady                  Result = C.VK_NOT_READY
	Timeout                   Result = C.VK_TIMEOUT
)

// plus evaluated defines
```

### PtrTips
### MemTips