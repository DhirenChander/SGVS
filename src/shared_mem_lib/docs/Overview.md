# Overview of the Shared Memory Library

## Keywords

- SPSC: Single producer, single consumer

## File Structure

```text
shared_mem_lib/
├── core/                               # Core C implementation
│   ├── include/                        # Header files
│   ├── src/                            # Function definition
│   ├── tests/                          # Unit Tests
│   └── build_all.bat                   # Build script
├── cpp/
│   ├── shared_mem_client.hpp           # C++ wrapper
│   └── lib/shared_mem_client.lib       # Compiled C library
├── csharp/
│   ├── lib.cs                          # C# wrapper
│   └── lib/shared_mem_client.dll       # Compiled C library
├── go/
│   ├── lib.go                          # C# wrapper
│   └── lib/libshared_mem_client.a      # Compiled C library
└── tests/                              # Integration tests
    └── functional/
        └── 3_way_integration/          # 3 Module Integration Test
```

## Encodings Overview

Encodings specificy a format for how raw memory should be interpreted. Encodings correspond to audio/video encoding formats.

## Buffer(s) Overview

Framebuffers are the of how the applications can share memory and are used to send messages and frames between modules. Framebuffers are thread-safe once per program objects that store a group of ringbuffers based on an active set of encodings. Each stored ringbuffers corresponds to exactly one stored encoding, and allows memory corresponding to that encoding to be shared. This allows memory corresponding to multiple different encodings (video and audio), with each encoding using an SPSC model.

Ringbuffers are objects that control a shared memory ring. This shared memory ring is shared between programs using OS level APIs. They allow sending and receiving bytes under an SPSC model. They are intended for solely internal use.

For implementation details see [Buffers.md](Buffers.md).

## Message Passing

Framebuffers support sending messages between modules. These messages signal updates about application state and can be sent directly from one module to another. When creating a message you must specify the intended receiver, the sender, the data, and the operation. You can use the wrapper functions to easily create and unwrap messages without knowledge of the specific message implementation.

For implementation details see [MessagePassing.md](MessagePassing.md).

## How to Use

See [HowToUse.md](HowToUse.md).
