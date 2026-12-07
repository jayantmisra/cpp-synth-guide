# Building a Virtual Analog Synthesizer in C++: From First Principles to Moog Emulation

---

## Prerequisites & Target Audience

### Who This Guide Is For
This guide is written for anyone who knows basic programming and wants to make sound with code. **You do not need any background in audio engineering, digital signal processing (DSP), or advanced calculus.**

If you can write an `if` statement, a `for` loop, and a basic C++ class, you have all the programming foundation you need. Every piece of code is broken down into small, bite-sized steps and explained line by line.

### Required Knowledge & Tools
1. **Basic C++ Knowledge**:
   - Variables (`float`, `int`, `bool`), functions, `class` / `struct`, loops.
   - Standard containers: `std::vector`, `std::array`.
   - *No complex templates, no metaprogramming, and no obscure design patterns.*
2. **High-School Mathematics**:
   - **Trigonometry**: Knowing what a sine wave looks like and that a full circle is $360^\circ$ or $2\pi$ radians.
   - **Exponentials**: Knowing that multiplying repeatedly gives powers ($2^3 = 8$), which is how musical octaves work.
   - *No calculus, differential equations, or Fourier transforms required.*
3. **Hardware & Environment**:
   - **macOS**, **Windows**, or **Linux**.
   - A modern C++20 compiler (GCC 11+, Clang 13+, or MSVC 2019/2022) and CMake (v3.20+).
   - Headphones or speakers. *(A USB MIDI keyboard is optional — your computer keyboard `A, S, D, F...` works out of the box.)*

---

## Learning Outcomes

By the end of this guide, you will have built a complete, playable, virtual analog synthesizer from scratch in C++. Specifically, you will understand:

| Domain | What You Will Learn (In Plain English) |
| :--- | :--- |
| **Real-Time Audio** | How speakers receive numbers from C++, and how to write glitch-free code under microsecond deadlines. |
| **Oscillators & Phase** | How to generate sine, saw, square, and triangle waves using a "spinning clock hand" mental model. |
| **Anti-Aliasing (PolyBLEP)** | Why naive digital waves sound harsh, and how a tiny polynomial curve makes them warm and smooth. |
| **Noise Generators** | How to create white and pink noise for breath, snare snap, and analog grit. |
| **Parameter Smoothing & Glide** | How 1-pole slew limiters eliminate knob clicks ("zipper noise") and create smooth pitch glides (portamento). |
| **Analog Envelopes (ADSR)** | How to shape volume and brightness over time using exponential capacitor curves. |
| **Moog Ladder Filter** | How to cascade four 1-pole filters with feedback resonance and $\tanh$ saturation to recreate Robert Moog's 1965 circuit. |
| **Modulation (LFO)** | How slow oscillators animate pitch (vibrato), filter cutoff (sweeps), and pulse width. |
| **Polyphony** | How to play 8-note chords and steal voices cleanly when you run out. |
| **Studio Effects** | How circular delay buffers create stereo tape echo, BBD chorus, and warm tube-style saturation. |

---

## Table of Contents
1. [Project Architecture & CMake Explained](#project-architecture--cmake-explained)
2. [The Complete Audio Signal Flow Blueprint](#the-complete-audio-signal-flow-mental-blueprint)
3. [Chapter 1: Digital Sound & The 4 Golden Rules of Audio](#chapter-1-digital-sound--the-4-golden-rules-of-audio)
4. [Chapter 2: Making Sound Immediately (Step-by-Step Quickstart)](#chapter-2-making-sound-immediately-step-by-step-quickstart)
5. [Chapter 3: Oscillators — The Clock-Face Mental Model](#chapter-3-oscillators--the-clock-face-mental-model)
6. [Chapter 4: Anti-Aliasing — Understanding & Coding PolyBLEP](#chapter-4-anti-aliasing--understanding--coding-polyblep)
7. [Chapter 5: Analog Noise Generator (White & Pink)](#chapter-5-analog-noise-generator-white--pink)
8. [Chapter 6: Parameter Smoothing & Portamento (Killing Clicks & Adding Glide)](#chapter-6-parameter-smoothing--portamento-killing-clicks--adding-glide)
9. [Chapter 7: Envelopes — Sculpting Volume & Brightness (ADSR)](#chapter-7-envelopes--sculpting-volume--brightness-adsr)
10. [Chapter 8: The Moog Ladder Filter (From 1-Pole to 4-Pole)](#chapter-8-the-moog-ladder-filter-from-1-pole-to-4-pole)
11. [Chapter 9: Modulation — LFOs & Routing](#chapter-9-modulation--lfos--routing)
12. [Chapter 10: Building a Complete Synth Voice](#chapter-10-building-a-complete-synth-voice)
13. [Chapter 11: Polyphony & Voice Allocation (Playing Chords)](#chapter-11-polyphony--voice-allocation-playing-chords)
14. [Chapter 12: Studio Effects (Saturation, Delay, Chorus)](#chapter-12-studio-effects-saturation-delay-chorus)
15. [Chapter 13: Putting It All Together & Pressing Play](#chapter-13-putting-it-all-together--pressing-play)
16. [Chapter 14: Practical Sound Design Experiments](#chapter-14-practical-sound-design-experiments)
17. [Chapter 15: The Audio DSP Debugging & Troubleshooting Guide](#chapter-15-the-audio-dsp-debugging--troubleshooting-guide)
18. [Chapter 16: Roadmap to Production Plugins (JUCE & VST3)](#chapter-16-roadmap-to-production-plugins-juce--vst3)

---

## Project Architecture & CMake Explained

As you follow the chapters, you will create one small, focused header file per concept inside a `src/` folder:

```
MoogSynth/
├── CMakeLists.txt              <-- Build recipe (auto-downloads miniaudio)
└── src/
    ├── main.cpp                <-- Starts audio card & reads keyboard input
    ├── Synthesizer.hpp         <-- Master engine (8 voices + LFO + effects)
    ├── SynthVoice.hpp          <-- 1 musical note (2 Osc + Noise + Filter + 2 ADSR)
    ├── PolyBlepOscillator.hpp  <-- Clean anti-aliased waveform generator
    ├── MoogLadderFilter.hpp    <-- 4-pole resonant Moog transistor ladder
    ├── ADSREnvelope.hpp        <-- Exponential volume/filter shape over time
    ├── ParameterSmoother.hpp   <-- Smooths knob moves to prevent clicks
    ├── Portamento.hpp          <-- Slides pitch smoothly between notes
    ├── NoiseGenerator.hpp      <-- White & pink noise generator
    ├── LFO.hpp                 <-- Slow modulator for vibrato & sweeps
    ├── Waveshaper.hpp          <-- Warm tube-style saturation
    ├── StereoDelay.hpp         <-- Tape-style stereo echo with damping
    └── Chorus.hpp              <-- Lush analog stereo chorus
```

### Understanding `CMakeLists.txt` Piece by Piece

Instead of manually downloading libraries or typing long compiler commands, we use CMake. Here is each piece of `CMakeLists.txt` explained:

**1. Language & Compiler Speed Settings:**
```cmake
cmake_minimum_required(VERSION 3.20)
project(MoogSynth LANGUAGES CXX C)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(MSVC)
    add_compile_options(/O2 /fp:fast)
else()
    add_compile_options(-O3 -ffast-math -march=native)
endif()
```
- `CMAKE_CXX_STANDARD 20`: Gives us modern features like `std::numbers::pi_v` and `std::clamp`.
- `-O3` / `/O2`: Turns on full compiler optimization (crucial so your audio math runs in microseconds).
- `-ffast-math` / `/fp:fast`: Tells the CPU to use fast floating-point math and ignore ultra-tiny "denormal" numbers that stall audio CPUs.

**2. Auto-Downloading `miniaudio.h`:**
```cmake
include(FetchContent)
FetchContent_Declare(
    miniaudio
    URL https://raw.githubusercontent.com/mackron/miniaudio/master/miniaudio.h
    DOWNLOAD_NO_EXTRACT TRUE
)
FetchContent_MakeAvailable(miniaudio)
```
- `FetchContent` downloads the single-file `miniaudio.h` audio library automatically the first time you configure the project. `DOWNLOAD_NO_EXTRACT TRUE` tells CMake it is a plain `.h` file, not a `.zip`.

**3. Building the Executable & Linking OS Audio Drivers:**
```cmake
add_executable(MoogSynth src/main.cpp)
target_include_directories(MoogSynth PRIVATE src ${miniaudio_SOURCE_DIR})

find_package(Threads REQUIRED)
target_link_libraries(MoogSynth PRIVATE Threads::Threads)

if(APPLE)
    target_link_libraries(MoogSynth PRIVATE "-framework CoreAudio" "-framework CoreFoundation" "-framework AudioToolbox")
elseif(UNIX AND NOT APPLE)
    target_link_libraries(MoogSynth PRIVATE dl pthread m)
endif()
```
- `target_include_directories`: Lets `main.cpp` `#include` both our `src/*.hpp` headers and `miniaudio.h`.
- On macOS (`APPLE`), audio apps must link Apple's `CoreAudio`, `CoreFoundation`, and `AudioToolbox` frameworks. On Linux (`UNIX`), `dl`, `pthread`, and `m` (math) are needed. Windows links automatically via `miniaudio.h`.

To build and run once your files are in place:
```bash
cmake -B build
cmake --build build --config Release
./build/MoogSynth
```

---

## The Complete Audio Signal Flow (Mental Blueprint)

Keep this map in mind as you read. Every single audio sample travels from top to bottom:

```
[ Key Press ] 
      |
      +---> Portamento (Glide) ---> Frequency (Hz) 
                                         |
     +-----------------------------------+-----------------------------------+
     |                                                                       |
[ Osc 1 (Saw) ]                                                      [ Osc 2 (Detuned) ]
     |                                                                       |
     +-------------------------------+---------------------------------------+
                                     |
                             [ Pink Noise Gen ]
                                     |
                                 [ Mixer ]
                                     |
                                     v
                        [ 4-Pole Moog Ladder Filter ] <--- [ Filter ADSR Envelope ]
                                     |               <--- [ LFO Cutoff Mod ]
                                     v
                          [ Amp VCA (Volume) ]        <--- [ Amp ADSR Envelope ]
                                     |
                                     v
                         [ Waveshaper (Warm Drive) ]
                                     |
                                     v
                          [ Analog Stereo Chorus ]
                                     |
                                     v
                          [ Stereo Tape Delay ]
                                     |
                                     v
                        [ Speaker Output (L & R) ]
```

---

## Chapter 1: Digital Sound & The 4 Golden Rules of Audio

### 1.1 What is Sound in a Computer?
In the real world, sound is air pressure pushing and pulling on your eardrum. Inside a computer, sound is simply a **stream of floating-point numbers** sent to your speakers:

- Positive numbers (`+0.8`) push the speaker cone **outward**.
- Negative numbers (`-0.8`) pull the speaker cone **inward**.
- `0.0` leaves the speaker cone **at rest** (silence).
- Numbers beyond `[-1.0, +1.0]` hit the digital ceiling and get **clipped** flat, causing ugly crackling distortion.

```
Real World:     Air Pressure Wave ~~~~~~~~~~~~~~~~~~~~~~~~~~~
Computer:       [ +0.1, +0.5, +0.9, +0.7, +0.2, -0.4, -0.9, -0.5 ]
Speaker Cone:    Rest   Out    MAX    Out    Rest   In     MAX    In
```

Your **Sample Rate ($f_s$)** is how many of these numbers we generate every second—typically **$48,000\text{ Hz}$** (48,000 numbers per second, per speaker).

---

### 1.2 The Audio Callback & The 4 Golden Rules
Your sound card does not ask for 1 sample at a time. Instead, it wakes up a special high-priority function (the **Audio Callback**) every few milliseconds and asks for a **buffer** (e.g., $256$ samples at once).

At $48,000\text{ Hz}$, $256$ samples last only:
$$\frac{256}{48000} \approx 5.33\text{ milliseconds}$$

If your audio callback takes $5.34\text{ ms}$, the speaker runs out of numbers before the next batch arrives (**buffer underrun**), creating an audible pop.

> [!CAUTION]
> #### The 4 Golden Rules of the Audio Callback Thread
> 1. **Never allocate memory**: No `new`, `malloc`, or `std::vector::push_back`. Pre-allocate all memory in `init()` before audio starts.
> 2. **Never use locks or mutexes**: If the UI thread holds a `std::mutex`, the audio thread waits and glitches. Use `std::atomic` instead.
> 3. **Never do Console or File I/O**: No `std::cout`, `printf`, or disk reads/writes inside the callback.
> 4. **Never sleep**: Never call `sleep_for()` or wait on condition variables.

*(Notice also why many DSP methods in this guide are marked `noexcept`: it guarantees no C++ exceptions are thrown on the real-time thread and helps the compiler optimize aggressively.)*

---

## Chapter 2: Making Sound Immediately (Step-by-Step Quickstart)

### What is `miniaudio.h` (and Why Do We Need It)?
Standard C++ can print text (`std::cout`) and read files (`std::ifstream`), **but C++ has zero built-in way to talk to your speakers or headphones.**
Every operating system handles audio hardware differently:
- **macOS** uses **CoreAudio**.
- **Windows** uses **WASAPI** or **DirectSound**.
- **Linux** uses **ALSA**, **PulseAudio**, or **PipeWire**.

Writing raw platform code for all three takes thousands of lines. **[miniaudio](https://miniaud.io/)** solves this in one stroke: it is a free, public-domain, **single-header C/C++ audio library** (`miniaudio.h`) with zero external dependencies. It acts as a universal translator between your C++ synthesizer math and your computer's sound card.

#### Why Do We Write `#define MINIAUDIO_IMPLEMENTATION`?
Because `miniaudio.h` packs the entire library into **one file**, it splits itself into two modes:
1. **Header mode (default)**: Writing `#include "miniaudio.h"` only gives the compiler function names and structs (like a table of contents).
2. **Implementation mode**: Writing `#define MINIAUDIO_IMPLEMENTATION` right above `#include "miniaudio.h"` tells the compiler: *"Actually compile the full library code right here!"*

You must put `#define MINIAUDIO_IMPLEMENTATION` in **exactly one `.cpp` file** (`minimal_sine.cpp` here, or `main.cpp` in the full project). Putting it in multiple files causes duplicate-symbol linker errors; forgetting it everywhere causes undefined-symbol linker errors.

```cpp
#define MINIAUDIO_IMPLEMENTATION
#include "miniaudio.h"
```

Before building the full synthesizer, let's build a minimal program (`src/minimal_sine.cpp`) in **3 small pieces** so you hear a $440\text{ Hz}$ sine tone right away.

### Step 2.1: Define the Shared State
The audio callback runs in the background, so we pack whatever variables it needs into a simple struct:

```cpp
struct AudioState {
    float phase = 0.0f;      // Where we are in the wave cycle (0.0 to 1.0)
    float frequency = 440.0f; // 440 Hz = Musical note A4
};
```

### Step 2.2: Write the Audio Callback Loop
Whenever the sound card needs `frameCount` more stereo samples, it calls this function:

```cpp
void audioCallback(ma_device* pDevice, void* pOutput, const void* pInput, ma_uint32 frameCount) {
    auto* state = static_cast<AudioState*>(pDevice->pUserData);
    float* outBuffer = static_cast<float*>(pOutput);

    float phaseStep = state->frequency / static_cast<float>(pDevice->sampleRate);

    for (ma_uint32 i = 0; i < frameCount; ++i) {
        float sample = std::sin(state->phase * 2.0f * std::numbers::pi_v<float>);

        state->phase += phaseStep;
        if (state->phase >= 1.0f) state->phase -= 1.0f;

        *outBuffer++ = sample * 0.15f; // Left speaker
        *outBuffer++ = sample * 0.15f; // Right speaker
    }
}
```

**Line-by-Line Walkthrough:**
- `pDevice->pUserData`: `miniaudio` passes us a `void*` pointer to our `AudioState` struct. `static_cast` converts it back to a usable `AudioState*`.
- `pOutput`: Raw pointer to the audio driver's empty output array. We cast it to `float*` because we will configure `miniaudio` for 32-bit floats (`ma_format_f32`).
- `phaseStep`: At `48000` Hz, playing `440` cycles per second means advancing `440 / 48000 = 0.009166` of a cycle per sample.
- `if (state->phase >= 1.0f) state->phase -= 1.0f;`: Keeps `phase` looping cleanly from `0.0` to `1.0`. (Subtracting `1.0f` instead of resetting to `0.0f` preserves any fractional remainder so the pitch stays exact!)
- `*outBuffer++ = sample * 0.15f;` (twice!): Stereo audio is **interleaved** in memory: `[L0, R0, L1, R1, L2, R2, ...]`. `*outBuffer++` writes a sample at the current slot and advances the pointer to the next slot. Multiplying by `0.15f` keeps the volume comfortable for your ears.

### Step 2.3: Open the Audio Device in `main()`
```cpp
int main() {
    AudioState state;

    ma_device_config config = ma_device_config_init(ma_device_type_playback);
    config.playback.format   = ma_format_f32;
    config.playback.channels = 2;
    config.sampleRate        = 48000;
    config.dataCallback      = audioCallback;
    config.pUserData         = &state;

    ma_device device;
    if (ma_device_init(nullptr, &config, &device) != MA_SUCCESS) return -1;

    ma_device_start(&device);
    std::cout << "Playing 440 Hz Sine Wave. Press ENTER to stop...\n";
    std::cin.get();
    ma_device_uninit(&device);
    return 0;
}
```
- `ma_device_config_init(ma_device_type_playback)`: Creates a default settings struct for playing audio out to speakers (as opposed to recording from a microphone).
- `ma_format_f32` & `channels = 2`: Tells `miniaudio` we will write 32-bit `float` numbers (`[-1.0, +1.0]`) in stereo (Left + Right).
- `config.dataCallback` & `config.pUserData`: Registers our `audioCallback` function and hands it a pointer to `state`.
- `ma_device_init`: Opens the OS audio driver with these settings and checks for `MA_SUCCESS`.
- `ma_device_start`: Launches the background audio thread, which begins calling `audioCallback` automatically until `ma_device_uninit` shuts it down and frees hardware resources.

<details>
<summary>Complete File: <code>src/minimal_sine.cpp</code> (Copy & Run)</summary>

```cpp
#define MINIAUDIO_IMPLEMENTATION
#include "miniaudio.h"
#include <iostream>
#include <cmath>
#include <numbers>

struct AudioState {
    float phase = 0.0f;
    float frequency = 440.0f;
};

void audioCallback(ma_device* pDevice, void* pOutput, const void* pInput, ma_uint32 frameCount) {
    auto* state = static_cast<AudioState*>(pDevice->pUserData);
    float* outBuffer = static_cast<float*>(pOutput);
    float phaseStep = state->frequency / static_cast<float>(pDevice->sampleRate);

    for (ma_uint32 i = 0; i < frameCount; ++i) {
        float sample = std::sin(state->phase * 2.0f * std::numbers::pi_v<float>);

        state->phase += phaseStep;
        if (state->phase >= 1.0f) state->phase -= 1.0f;

        *outBuffer++ = sample * 0.15f;
        *outBuffer++ = sample * 0.15f;
    }
}

int main() {
    AudioState state;

    ma_device_config config = ma_device_config_init(ma_device_type_playback);
    config.playback.format   = ma_format_f32;
    config.playback.channels = 2;
    config.sampleRate        = 48000;
    config.dataCallback      = audioCallback;
    config.pUserData         = &state;

    ma_device device;
    if (ma_device_init(nullptr, &config, &device) != MA_SUCCESS) {
        std::cerr << "Error initializing audio card!\n";
        return -1;
    }

    ma_device_start(&device);
    std::cout << "Playing 440 Hz Sine Wave. Press ENTER to stop...\n";
    std::cin.get();

    ma_device_uninit(&device);
    return 0;
}
```
</details>

---

## Chapter 3: Oscillators — The Clock-Face Mental Model

### 3.1 Phase & Phase Increment
Think of an oscillator as a **clock hand** spinning around a dial:
- **12 o'clock** = `0.0` (start of wave)
- **3 o'clock** = `0.25`
- **6 o'clock** = `0.5`
- **9 o'clock** = `0.75`
- **Back to 12 o'clock** = `1.0` $\rightarrow$ wrap back to `0.0`!

Every sample tick, the clock hand steps forward by **Phase Increment**:
$$\Delta\phi = \frac{\text{frequency}}{\text{sampleRate}}$$

### 3.2 Generating the 4 Classic Waveforms
Once you know the hand's position `phase` in `[0.0, 1.0)`, drawing any basic synth wave is just 1 line of math:

```cpp
enum class Waveform { Sine, Sawtooth, Square, Triangle };
```

Here is how each waveform translates `phase` (`0.0` to `1.0`) into speaker position (`-1.0` to `+1.0`):

```cpp
float sample = 0.0f;
switch (waveform) {
    case Waveform::Sine:
        sample = std::sin(phase * 2.0f * std::numbers::pi_v<float>);
        break;
    case Waveform::Sawtooth:
        sample = 2.0f * phase - 1.0f;
        break;
    case Waveform::Square:
        sample = (phase < pulseWidth) ? 1.0f : -1.0f;
        break;
    case Waveform::Triangle:
        sample = 2.0f * std::abs(2.0f * phase - 1.0f) - 1.0f;
        break;
}
```

**Why Each Formula Works:**
1. **Sine (`std::sin(phase * 2π)`)**: Converts `[0.0, 1.0)` into radians `[0, 2π)` for one smooth oscillation. Sounds pure and flute-like.
2. **Sawtooth (`2.0f * phase - 1.0f`)**: When `phase = 0.0`, output is `-1.0`. When `phase = 0.5`, output is `0.0`. When `phase = 1.0`, output is `+1.0`, then drops back to `-1.0`. Rich in *every* harmonic—the bread and butter of Moog leads and brass.
3. **Square / Pulse (`(phase < pulseWidth) ? 1.0f : -1.0f`)**: Stays high (`+1.0`) while `phase < pulseWidth`, then snaps low (`-1.0`). When `pulseWidth = 0.5f`, it's a symmetric 50/50 square wave (hollow, woody, clarinet-like). Changing `pulseWidth` to `0.15f` makes it thin and nasal.
4. **Triangle (`2.0f * std::abs(2.0f * phase - 1.0f) - 1.0f`)**: Takes a sawtooth (`-1` to `+1`), folds the negative half upward with `std::abs()` to form a V-shape (`1 -> 0 -> 1`), then rescales it back to `[-1, +1]`. Soft and mellow.

```
Sawtooth:      /|  /|  /|          Square:   +---+   +---+
              / | / | / |                    |   |   |   |
             /  |/  |/  |                    +   +---+   +---+
```

---

## Chapter 4: Anti-Aliasing — Understanding & Coding PolyBLEP

### 4.1 The Aliasing Trap (Why Naive Sawtooths Sound Harsh)
The **Nyquist-Shannon Theorem** states that a digital system can only represent frequencies up to **half the sample rate**:
$$f_{\text{Nyquist}} = \frac{48000}{2} = 24,000\text{ Hz}$$

Our naive sawtooth wave in Chapter 3 jumps *instantaneously* from `+1.0` to `-1.0` in zero time. Mathematically, a vertical cliff contains **infinite harmonics**. When a high note generates a harmonic at $26,000\text{ Hz}$, the system cannot hold it. Instead, it **reflects backward off the $24\text{ kHz}$ ceiling** into the audible range:
$$f_{\text{aliased}} = 48,000 - 26,000 = 22,000\text{ Hz}$$
These reflected harmonics are out-of-tune with the note and create harsh, metallic digital grit.

### 4.2 How PolyBLEP Fixes the Cliff (With a Worked Example!)
Real analog circuits can't drop from `+5V` to `-5V` in zero picoseconds—they round off the corner slightly. **PolyBLEP (Polynomial Band-Limited Step)** mimics that smooth corner over a tiny **2-sample window** right around the jump (`t = 0.0` and `t = 1.0`):

```cpp
float polyBlep(float t) const noexcept {
    float dt = phaseIncrement; // Width of 1 sample in phase units

    // Case A: Just AFTER the jump (0 <= t < dt)
    if (t < dt) {
        t /= dt;                     // Normalize t into [0, 1)
        return t + t - t * t - 1.0f; // Parabolic curve from -1 up to 0
    }
    // Case B: Just BEFORE the jump (1 - dt < t <= 1)
    else if (t > 1.0f - dt) {
        t = (t - 1.0f) / dt;         // Normalize t into (-1, 0]
        return t * t + t + t + 1.0f; // Parabolic curve from 0 up to +1
    }
    return 0.0f; // Nowhere near a jump -> do nothing!
}
```

**Let's plug in real numbers to see it work!**
Suppose `dt = 0.02` (one sample steps the phase by `0.02`), and we are making a **Sawtooth**:
- Suppose `phase = 0.50` (middle of the wave). Neither `t < 0.02` nor `t > 0.98` is true, so `polyBlep` returns `0.0`. Zero CPU wasted!
- Suppose `phase = 0.99` (1/2 sample *before* the cliff!). Case B triggers:
  `t = (0.99 - 1.0) / 0.02 = -0.5`.
  `t*t + t + t + 1.0 = 0.25 - 0.5 - 0.5 + 1.0 = +0.25`.
  When our sawtooth subtracts `0.25` from `2*0.99 - 1 = +0.98`, it gets `+0.73`—starting to bend down early instead of hitting a sharp wall!
- Suppose `phase = 0.01` (1/2 sample *after* the cliff!). Case A triggers:
  `t = 0.01 / 0.02 = 0.5`.
  `t + t - t*t - 1.0 = 0.5 + 0.5 - 0.25 - 1.0 = -0.25`.
  Subtracting `-0.25` from `2*0.01 - 1 = -0.98` gives `-0.73`—softly landing after the drop!

### 4.3 Applying PolyBLEP to Sawtooth, Square, and Triangle
Now look how clean the waveform cases become:

```cpp
case Waveform::Sawtooth:
    out = 2.0f * phase - 1.0f;
    out -= polyBlep(phase); // Smooth the single drop at phase = 0 / 1
    break;

case Waveform::Square:
    out = (phase < pulseWidth) ? 1.0f : -1.0f;
    out += polyBlep(phase); // Smooth rising jump at 0.0 (from -1 to +1)
    out -= polyBlep(std::fmod(phase + (1.0f - pulseWidth), 1.0f)); // Smooth falling jump at pulseWidth
    break;
```

**Why `std::fmod(phase + (1.0f - pulseWidth), 1.0f)`?**
- A square wave has *two* cliffs per cycle: it jumps **up** (`+`) at `phase = 0.0`, and jumps **down** (`-`) at `phase = pulseWidth`.
- Since `polyBlep(x)` only knows how to detect cliffs near `0.0 / 1.0`, shifting `phase` forward by `(1.0f - pulseWidth)` and wrapping with `std::fmod(..., 1.0f)` puts the falling edge right at `1.0 / 0.0`! When `phase == pulseWidth`, `pulseWidth + (1.0 - pulseWidth) = 1.0`, so `polyBlep` smoothly fixes the second cliff too.

**What about the Triangle Wave?**
A triangle wave has no vertical jumps, only sharp corners—which still create mild aliasing. By feeding our clean band-limited Square wave (or Sawtooth) into a **leaky integrator** (a simple running accumulator that slightly forgets old values), the flat square slopes turn into a smooth, anti-aliased Triangle:

```cpp
case Waveform::Triangle: {
    // Start with a band-limited square wave (50% duty cycle)
    float square = (phase < 0.5f) ? 1.0f : -1.0f;
    square += polyBlep(phase);
    square -= polyBlep(std::fmod(phase + 0.5f, 1.0f));
    // Leaky integrator: turns square (+1/-1) into triangle ramps, scaled by phaseIncrement
    triState = phaseIncrement * square + (1.0f - phaseIncrement) * triState;
    out = triState * 4.0f; // Scale back up to roughly [-1, +1]
    break;
}
```
*(Why braces `{ ... }` inside `case Waveform::Triangle:`? In C++, declaring a local variable like `float square` inside a `switch` requires braces so the compiler knows its scope ends before the next `case`.)*

<details>
<summary>Complete File: <code>src/PolyBlepOscillator.hpp</code></summary>

```cpp
// src/PolyBlepOscillator.hpp
#pragma once
#include <cmath>
#include <algorithm>
#include <numbers>

enum class Waveform { Sine, Sawtooth, Square, Triangle };

class PolyBlepOscillator {
public:
    void setSampleRate(float sr) noexcept {
        sampleRate = sr;
        updateIncrement();
    }

    void setFrequency(float f) noexcept {
        // Clamp below Nyquist (0.45 * sr) for safety
        frequency = std::clamp(f, 1.0f, sampleRate * 0.45f);
        updateIncrement();
    }

    void setWaveform(Waveform w) noexcept { waveform = w; }
    void setPulseWidth(float pw) noexcept { pulseWidth = std::clamp(pw, 0.05f, 0.95f); }

    float process() noexcept {
        float out = 0.0f;

        switch (waveform) {
            case Waveform::Sine:
                out = std::sin(phase * 2.0f * std::numbers::pi_v<float>);
                break;

            case Waveform::Sawtooth:
                out = 2.0f * phase - 1.0f;
                out -= polyBlep(phase);
                break;

            case Waveform::Square:
                out = (phase < pulseWidth) ? 1.0f : -1.0f;
                out += polyBlep(phase);
                out -= polyBlep(std::fmod(phase + (1.0f - pulseWidth), 1.0f));
                break;

            case Waveform::Triangle: {
                float square = (phase < 0.5f) ? 1.0f : -1.0f;
                square += polyBlep(phase);
                square -= polyBlep(std::fmod(phase + 0.5f, 1.0f));
                triState = phaseIncrement * square + (1.0f - phaseIncrement) * triState;
                out = triState * 4.0f;
                break;
            }
        }

        phase += phaseIncrement;
        if (phase >= 1.0f) phase -= 1.0f;

        return out;
    }

private:
    float polyBlep(float t) const noexcept {
        float dt = phaseIncrement;
        if (t < dt) {
            t /= dt;
            return t + t - t * t - 1.0f;
        } else if (t > 1.0f - dt) {
            t = (t - 1.0f) / dt;
            return t * t + t + t + 1.0f;
        }
        return 0.0f;
    }

    void updateIncrement() noexcept {
        phaseIncrement = frequency / sampleRate;
    }

    float sampleRate = 48000.0f;
    float frequency = 440.0f;
    float phase = 0.0f;
    float phaseIncrement = 0.0f;
    float pulseWidth = 0.5f;
    float triState = 0.0f;
    Waveform waveform = Waveform::Sawtooth;
};
```
</details>

---

## Chapter 5: Analog Noise Generator (White & Pink)

Realistic synthesizers don't just play clean geometric waves—they mix in subtle electrical **noise** for flute breath, snare snap, wind, and analog warmth.

### 5.1 White Noise (Pure Randomness)
White noise has equal energy at all frequencies (like TV static). In C++, we generate a fast random number between `-1.0` and `+1.0`:

```cpp
// Stored as member variables so we NEVER construct RNG objects per sample:
std::minstd_rand rng{1337};
std::uniform_real_distribution<float> dist{-1.0f, 1.0f};

float processWhite() noexcept {
    return dist(rng);
}
```
- **Why `std::minstd_rand`?** Unlike `std::mt19937` (which has a large internal state), `minstd_rand` is a tiny, ultra-fast linear congruential generator ideal for real-time audio.
- **Why member variables?** Constructing a generator inside `process()` 48,000 times a second wastes CPU and repeats the same seed.

### 5.2 Pink Noise (Paul Kellet's 3-Pole Filter)
White noise can sound overly sharp. **Pink Noise** drops by $-3\text{ dB}$ per octave, giving more weight to bass and midrange frequencies (like ocean waves or rainfall).

To turn white noise into pink noise without complex math, Paul Kellet discovered you can blend 7 tiny weighted running averages (`b0` through `b6`), each tracking a different speed of change:

```cpp
float processPink() noexcept {
    float white = dist(rng);
    b0 = 0.99886f * b0 + white * 0.0555179f; // Slowest moving average (deep bass)
    b1 = 0.99332f * b1 + white * 0.0750759f;
    b2 = 0.96900f * b2 + white * 0.1538520f;
    b3 = 0.86650f * b3 + white * 0.3104856f;
    b4 = 0.55000f * b4 + white * 0.5329522f;
    b5 = -0.7616f * b5 - white * 0.0168980f; // Fast correction (high frequencies)
    float pink = b0 + b1 + b2 + b3 + b4 + b5 + b6 + white * 0.5362f;
    b6 = white * 0.115926f;
    return pink * 0.11f; // Scale down so peaks stay within [-1.0, +1.0]
}
```
Notice how `0.99886f` keeps `99.886%` of the previous value (reacting very slowly to emphasize low bass), while `b4` (`0.55f`) reacts much faster. Summing them balances the spectrum into warm pink noise!

<details>
<summary>Complete File: <code>src/NoiseGenerator.hpp</code></summary>

```cpp
// src/NoiseGenerator.hpp
#pragma once
#include <random>

class NoiseGenerator {
public:
    float processWhite() noexcept {
        return dist(rng);
    }

    float processPink() noexcept {
        float white = dist(rng);
        b0 = 0.99886f * b0 + white * 0.0555179f;
        b1 = 0.99332f * b1 + white * 0.0750759f;
        b2 = 0.96900f * b2 + white * 0.1538520f;
        b3 = 0.86650f * b3 + white * 0.3104856f;
        b4 = 0.55000f * b4 + white * 0.5329522f;
        b5 = -0.7616f * b5 - white * 0.0168980f;
        float pink = b0 + b1 + b2 + b3 + b4 + b5 + b6 + white * 0.5362f;
        b6 = white * 0.115926f;
        return pink * 0.11f;
    }

private:
    std::minstd_rand rng{1337};
    std::uniform_real_distribution<float> dist{-1.0f, 1.0f};
    float b0 = 0.0f, b1 = 0.0f, b2 = 0.0f, b3 = 0.0f, b4 = 0.0f, b5 = 0.0f, b6 = 0.0f;
};
```
</details>

---

## Chapter 6: Parameter Smoothing & Portamento (Killing Clicks & Adding Glide)

### 6.1 The Most Important Equation in DSP: Exponential Moving Average
Before writing smoothers, envelopes, or filters, understand **this single line of code**—because you will reuse it in Chapters 6, 7, 8, and 12!

$$\text{current} = \text{current} + \lambda \cdot (\text{target} - \text{current})$$

What does it do? On every audio sample, `current` moves a fixed fraction $\lambda$ of the remaining distance toward `target`.

**Let's trace it by hand** with `current = 0`, `target = 100`, and $\lambda = 0.5$ (move 50% closer each step):
- **Sample 1**: `0 + 0.5 * (100 - 0)` = **`50.0`**
- **Sample 2**: `50 + 0.5 * (100 - 50)` = **`75.0`**
- **Sample 3**: `75 + 0.5 * (100 - 75)` = **`87.5`**
- **Sample 4**: `87.5 + 0.5 * (100 - 87.5)` = **`93.75`**

It starts fast and lands gently on the target with **zero sharp steps**!

### 6.2 `ParameterSmoother`: Stopping "Zipper Noise"
When you move a knob from `400 Hz` to `3200 Hz`, the UI sends updates intermittently. Jumping instantly between two samples creates a staircase wave that clicks loudly (**zipper noise**).

Using our exponential formula, we glide smoothly over `20 ms`:

```cpp
// Calculating the step fraction lambda from a desired time in milliseconds:
void setTimeMs(float ms) noexcept {
    timeMs = ms;
    lambda = 1.0f - std::exp(-1.0f / (timeMs * 0.001f * sampleRate));
}

// Thread-safe target update (can be called from main/UI thread!)
void setTarget(float target) noexcept {
    targetValue.store(target, std::memory_order_relaxed);
}

// Called once per sample inside the audio callback:
float process() noexcept {
    float target = targetValue.load(std::memory_order_relaxed);
    currentValue += lambda * (target - currentValue);
    return currentValue;
}
```
- **Why `std::atomic<float>` for `targetValue`?** Because `main()` (or a GUI thread) calls `setTarget()` while the background audio thread calls `process()` simultaneously. Using `std::atomic<float>` guarantees the two threads never tear or corrupt the float in memory—and unlike a `std::mutex`, it never locks!
- **Why `1 - exp(-1 / samples)`?** That exact math turns a time in seconds (`timeMs * 0.001f * sampleRate` samples) into the exact percentage $\lambda$ needed so that `currentValue` smoothly covers ~63% in `timeMs` and ~99% in `5 * timeMs`.

### 6.3 `Portamento`: Musical Pitch Glide
Portamento uses the **exact same formula** to slide note pitch from the old frequency to the new frequency! There is just one subtle trick:

```cpp
void setTarget(float targetFreqHz, bool snapImmediately = false) noexcept {
    targetFreq = targetFreqHz;
    if (snapImmediately) currentFreq = targetFreq;
}
```
**Why `snapImmediately`?**
Imagine you turn on the synth (default `currentFreq = 440 Hz`), and the very first key you press is a low bass note `C2` (`65.4 Hz`). If you don't snap immediately when the voice was previously idle, your very first note will awkwardly slide down from `440 Hz` to `65 Hz`! Snapping on the first note—and gliding only when transitioning from an active note—feels musical.

<details>
<summary>Complete Files: <code>src/ParameterSmoother.hpp</code> &amp; <code>src/Portamento.hpp</code></summary>

```cpp
// src/ParameterSmoother.hpp
#pragma once
#include <atomic>
#include <cmath>

class ParameterSmoother {
public:
    void setSampleRate(float sr) noexcept {
        sampleRate = sr;
        setTimeMs(timeMs);
    }

    void setTimeMs(float ms) noexcept {
        timeMs = ms;
        lambda = 1.0f - std::exp(-1.0f / (timeMs * 0.001f * sampleRate));
    }

    void setTarget(float target) noexcept {
        targetValue.store(target, std::memory_order_relaxed);
    }

    void snapTo(float val) noexcept {
        targetValue.store(val, std::memory_order_relaxed);
        currentValue = val;
    }

    float process() noexcept {
        float target = targetValue.load(std::memory_order_relaxed);
        currentValue += lambda * (target - currentValue);
        return currentValue;
    }

private:
    float sampleRate = 48000.0f;
    float timeMs = 20.0f;
    float lambda = 0.01f;
    std::atomic<float> targetValue{0.0f};
    float currentValue = 0.0f;
};
```

```cpp
// src/Portamento.hpp
#pragma once
#include <cmath>
#include <algorithm>

class Portamento {
public:
    void init(float sampleRate) noexcept {
        this->sampleRate = sampleRate;
        setGlideTime(0.06f);
    }

    void setGlideTime(float seconds) noexcept {
        glideTime = std::max(0.001f, seconds);
        alpha = 1.0f - std::exp(-1.0f / (glideTime * sampleRate));
    }

    void setTarget(float targetFreqHz, bool snapImmediately = false) noexcept {
        targetFreq = targetFreqHz;
        if (snapImmediately) currentFreq = targetFreq;
    }

    float process() noexcept {
        currentFreq += alpha * (targetFreq - currentFreq);
        return currentFreq;
    }

private:
    float sampleRate = 48000.0f;
    float glideTime = 0.06f;
    float alpha = 0.01f;
    float currentFreq = 440.0f;
    float targetFreq = 440.0f;
};
```
</details>

---

## Chapter 7: Envelopes — Sculpting Volume & Brightness (ADSR)

An oscillator left running drones forever. To make notes start, swell, hold, and fade out, we use an **ADSR Envelope Generator**—a 5-state machine that outputs a multiplier from `0.0` (silence) to `1.0` (full volume).

```
Volume Level
   1.0 |      /\ (Attack Peak)
       |     /  \
       |    /    \__________ (Sustain Level - held while key is down)
       |   /     |         | \
       |  /      |         |  \ (Release - fades to zero after key release)
   0.0 |_/_______|_________|___\______ Time
       | Attack  | Decay   |   | Release
       noteOn()            noteOff()
```

### Step 7.1: The States and Analog Time Constant
```cpp
enum class State { Idle, Attack, Decay, Sustain, Release };
```
Inside `updateMultipliers()`, we compute the exponential step coefficient for Attack, Decay, and Release:

```cpp
attackCoef  = 1.0f - std::exp(-5.0f / (attackTime * sampleRate));
decayCoef   = 1.0f - std::exp(-5.0f / (decayTime * sampleRate));
releaseCoef = 1.0f - std::exp(-5.0f / (releaseTime * sampleRate));
```
**Why `-5.0f`?** In mathematics, $e^{-5} \approx 0.0067$. That means using `-5.0f` guarantees the exponential curve finishes **99.3% of its journey** in exact `attackTime` / `decayTime` / `releaseTime` seconds!

### Step 7.2: The Attack Stage (Why We Aim at `1.5f`!)
```cpp
case State::Attack:
    currentLevel += attackCoef * (1.5f - currentLevel);
    if (currentLevel >= 1.0f) {
        currentLevel = 1.0f;
        state = State::Decay;
    }
    break;
```
**Why aim at `1.5f` instead of `1.0f`?**
Remember our numerical trace from Chapter 6: an exponential curve slows down dramatically as it gets close to its target—technically never quite touching it! If we aimed at `1.0f`, `currentLevel` would crawl infinitely slow at `0.99`. By aiming at an invisible ceiling of `1.5f` and switching to `Decay` the instant we cross `1.0f`, the attack stays crisp, fast, and punchy—just like a real analog capacitor.

### Step 7.3: Decay, Sustain, and Release
```cpp
case State::Decay:
    currentLevel += decayCoef * (sustainLevel - currentLevel);
    if (std::abs(currentLevel - sustainLevel) < 0.001f) {
        currentLevel = sustainLevel;
        state = State::Sustain;
    }
    break;

case State::Sustain:
    currentLevel = sustainLevel;
    break;

case State::Release:
    currentLevel += releaseCoef * (0.0f - currentLevel);
    if (currentLevel <= 0.0001f) {
        currentLevel = 0.0f;
        state = State::Idle;
    }
    break;
```
- **Why `< 0.001f` and `<= 0.0001f`?** Because exponential math approaches `sustainLevel` or `0.0f` asymptotically without ever hitting it cleanly. Once it gets within `-80 dB` (`0.0001f`), our ears hear pure silence, so we snap it to `0.0f` and switch to `State::Idle` (which tells the voice allocator this voice is free to play a new note!).

<details>
<summary>Complete File: <code>src/ADSREnvelope.hpp</code></summary>

```cpp
// src/ADSREnvelope.hpp
#pragma once
#include <cmath>
#include <algorithm>

class ADSREnvelope {
public:
    enum class State { Idle, Attack, Decay, Sustain, Release };

    void setSampleRate(float sr) noexcept {
        sampleRate = sr;
        updateMultipliers();
    }

    void setParameters(float aSec, float dSec, float sLevel, float rSec) noexcept {
        attackTime = std::max(0.001f, aSec);
        decayTime = std::max(0.001f, dSec);
        sustainLevel = std::clamp(sLevel, 0.0f, 1.0f);
        releaseTime = std::max(0.001f, rSec);
        updateMultipliers();
    }

    void noteOn() noexcept { state = State::Attack; }
    void noteOff() noexcept { state = State::Release; }
    void reset() noexcept { state = State::Idle; currentLevel = 0.0f; }
    bool isActive() const noexcept { return state != State::Idle; }

    float process() noexcept {
        switch (state) {
            case State::Idle:
                currentLevel = 0.0f;
                break;

            case State::Attack:
                currentLevel += attackCoef * (1.5f - currentLevel);
                if (currentLevel >= 1.0f) {
                    currentLevel = 1.0f;
                    state = State::Decay;
                }
                break;

            case State::Decay:
                currentLevel += decayCoef * (sustainLevel - currentLevel);
                if (std::abs(currentLevel - sustainLevel) < 0.001f) {
                    currentLevel = sustainLevel;
                    state = State::Sustain;
                }
                break;

            case State::Sustain:
                currentLevel = sustainLevel;
                break;

            case State::Release:
                currentLevel += releaseCoef * (0.0f - currentLevel);
                if (currentLevel <= 0.0001f) {
                    currentLevel = 0.0f;
                    state = State::Idle;
                }
                break;
        }

        return currentLevel;
    }

private:
    void updateMultipliers() noexcept {
        attackCoef = 1.0f - std::exp(-5.0f / (attackTime * sampleRate));
        decayCoef = 1.0f - std::exp(-5.0f / (decayTime * sampleRate));
        releaseCoef = 1.0f - std::exp(-5.0f / (releaseTime * sampleRate));
    }

    float sampleRate = 48000.0f;
    float attackTime = 0.01f;
    float decayTime = 0.15f;
    float sustainLevel = 0.7f;
    float releaseTime = 0.25f;

    float attackCoef = 0.0f;
    float decayCoef = 0.0f;
    float releaseCoef = 0.0f;

    float currentLevel = 0.0f;
    State state = State::Idle;
};
```
</details>

---

## Chapter 8: The Moog Ladder Filter (From 1-Pole to 4-Pole)

An unfiltered sawtooth wave sounds harsh and buzzy. A **Lowpass Filter** lets low frequencies pass untouched while smoothing out rapid high-frequency wiggles above the **Cutoff Frequency ($f_c$)**.

### Step 8.1: Build a 1-Pole Filter in 1 Line of Code
Surprise: you already learned how to write a 1-pole lowpass filter in Chapter 6!
```cpp
state += g * (input - state);
```
Think about why this removes high frequencies:
- A **low-frequency** bass wave moves slowly, so `state` easily keeps up with `input` (`output ≈ input`).
- A **high-frequency** buzz jumps up and down too fast for `state` to chase it, so it gets averaged away!

How do we tune `g` to an exact frequency in Hertz (`cutoffHz`)?
```cpp
float fc = cutoffHz / sampleRate;
g = 1.0f - std::exp(-2.0f * std::numbers::pi_v<float> * fc);
```
Notice `cutoffHz` is clamped between `20.0f` and `sampleRate * 0.45f` so it never hits the Nyquist ceiling where IIR filters go unstable.

### Step 8.2: Stack 4 Poles Like Robert Moog (1965)
One stage attenuates highs gently ($-6\text{ dB/octave}$). To get the deep, creamy, steep Moog slope ($-24\text{ dB/octave}$), Dr. Robert Moog stacked **four** stages in series, and fed the 4th stage's output **backwards** into the input (`u = driven - feedback`):

```
           +---------------------------------------------+
           |                                             |
Input --->(+)--->[ Stage 1 ]->[ Stage 2 ]->[ Stage 3 ]->[ Stage 4 ]---> Output
           ^                                                |
           +--------------< (Resonance * 4.0) <-------------+
```

### Step 8.3: Adding $\tanh$ Transistor Warmth
In a real Moog circuit, bipolar transistors saturate gently when pushed loud—modeled by `std::tanh(x)`. Look at the `process()` function broken down:

```cpp
// 1. Overdrive the input signal softly through a transistor curve:
float driven = std::tanh(in * drive);

// 2. Subtract 4x resonance feedback from the 4th stage output:
float feedback = 4.0f * resMultiplier * stage[3];
float u = driven - feedback;
```
**Why `4.0f`?** Mathematically, in a 4-stage cascaded loop, the signal loses phase and gain across the four stages such that a feedback gain of exactly `4.0` reaches **self-oscillation**—the filter begins singing a pure sine wave at `cutoffHz` all on its own! We cap `resMultiplier = resonance * 0.99f` so `4.0 * 0.99 = 3.96`—right on the thrilling edge of self-oscillation without ever exploding to infinity.

Now we pass `u` through the 4 stages, wrapping each stage in `std::tanh()` so high resonance stays warm, round, and musical:
```cpp
stage[0] += g * (std::tanh(u) - stageTanh[0]);
stageTanh[0] = std::tanh(stage[0]);

stage[1] += g * (stageTanh[0] - stageTanh[1]);
stageTanh[1] = std::tanh(stage[1]);

stage[2] += g * (stageTanh[1] - stageTanh[2]);
stageTanh[2] = std::tanh(stage[2]);

stage[3] += g * (stageTanh[2] - std::tanh(stage[3]));

return stage[3];
```
- **Why store `stageTanh[0..2]`?** Each stage's saturated output (`std::tanh(stage[i])`) is needed twice per sample (once to leak out of its own stage, and once to feed into the next stage). Caching it in `stageTanh[i]` avoids computing `std::tanh` twice!

<details>
<summary>Complete File: <code>src/MoogLadderFilter.hpp</code></summary>

```cpp
// src/MoogLadderFilter.hpp
#pragma once
#include <cmath>
#include <algorithm>
#include <numbers>

class MoogLadderFilter {
public:
    void setSampleRate(float sr) noexcept {
        sampleRate = sr;
        updateCoeffs();
    }

    void setCutoff(float hz) noexcept {
        cutoffHz = std::clamp(hz, 20.0f, sampleRate * 0.45f);
        updateCoeffs();
    }

    void setResonance(float res) noexcept {
        resonance = std::clamp(res, 0.0f, 1.0f);
        updateCoeffs();
    }

    void setDrive(float d) noexcept {
        drive = std::max(0.1f, d);
    }

    void reset() noexcept {
        for (int i = 0; i < 4; ++i) stage[i] = stageTanh[i] = 0.0f;
    }

    float process(float in) noexcept {
        float driven = std::tanh(in * drive);
        float feedback = 4.0f * resMultiplier * stage[3];
        float u = driven - feedback;

        stage[0] += g * (std::tanh(u) - stageTanh[0]);
        stageTanh[0] = std::tanh(stage[0]);

        stage[1] += g * (stageTanh[0] - stageTanh[1]);
        stageTanh[1] = std::tanh(stage[1]);

        stage[2] += g * (stageTanh[1] - stageTanh[2]);
        stageTanh[2] = std::tanh(stage[2]);

        stage[3] += g * (stageTanh[2] - std::tanh(stage[3]));

        return stage[3];
    }

private:
    void updateCoeffs() noexcept {
        float fc = cutoffHz / sampleRate;
        g = 1.0f - std::exp(-2.0f * std::numbers::pi_v<float> * fc);
        resMultiplier = resonance * 0.99f;
    }

    float sampleRate = 48000.0f;
    float cutoffHz = 1000.0f;
    float resonance = 0.0f;
    float drive = 1.2f;

    float g = 0.0f;
    float resMultiplier = 0.0f;
    float stage[4] = {0.0f, 0.0f, 0.0f, 0.0f};
    float stageTanh[4] = {0.0f, 0.0f, 0.0f, 0.0f};
};
```
</details>

---

## Chapter 9: Modulation — LFOs & Routing

An **LFO (Low Frequency Oscillator)** works exactly like our sine wave from Chapter 2, except it spins very slowly ($0.1\text{ Hz}$ to $15\text{ Hz}$—too slow to hear as a pitch). Instead of sending it to the speakers, we use its `-1.0` to `+1.0` output to wiggle knobs automatically:
- Wiggling **Pitch** $\rightarrow$ **Vibrato**
- Wiggling **Filter Cutoff** $\rightarrow$ **Wah-wah / Wobble**
- Wiggling **Pulse Width** $\rightarrow$ **PWM (thick 80s chorus pad)**

```cpp
// src/LFO.hpp
#pragma once
#include <cmath>
#include <numbers>

class LFO {
public:
    void setSampleRate(float sr) noexcept { sampleRate = sr; update(); }
    void setRate(float hz) noexcept { rate = hz; update(); }

    // Returns a slow sine wave oscillating between -1.0 and +1.0
    float process() noexcept {
        float out = std::sin(phase * 2.0f * std::numbers::pi_v<float>);
        phase += phaseStep;
        if (phase >= 1.0f) phase -= 1.0f;
        return out;
    }

private:
    void update() noexcept { phaseStep = rate / sampleRate; }

    float sampleRate = 48000.0f;
    float rate = 3.0f;
    float phase = 0.0f;
    float phaseStep = 0.0f;
};
```

---

## Chapter 10: Building a Complete Synth Voice

A `SynthVoice` represents **one playable note**. It wires together 2 oscillators, pink noise, portamento, 1 Moog filter, and 2 ADSR envelopes. Let's inspect its two main methods in detail.

### Step 10.1: `noteOn()` — Turning a MIDI Number Into Pitch (Hz)
```cpp
void noteOn(int midiNote, float velocity) {
    bool wasIdle = !isActive(); // Snap pitch if voice wasn't already playing
    currentNote = midiNote;
    currentVelocity = velocity;

    float targetFreq = 440.0f * std::pow(2.0f, (midiNote - 69) / 12.0f);
    portamento.setTarget(targetFreq, wasIdle);

    ampEnv.noteOn();
    filterEnv.noteOn();
}
```
**Line-by-Line Walkthrough:**
- **MIDI-to-Hz Formula**: In MIDI, every integer is one piano key (semitone). Middle A (`A4`) is note **`69`** at **`440 Hz`**, and Middle C (`C4`) is **`60`**. Since there are 12 semitones per octave, and going up 1 octave doubles the frequency ($\times 2$), going up $(N - 69)$ semitones multiplies `440.0f` by $2^{(N - 69) / 12}$.
  - Check: `midiNote = 81` (A5) $\rightarrow$ `440 * 2^(12/12) = 880 Hz`.
  - Check: `midiNote = 57` (A3) $\rightarrow$ `440 * 2^(-12/12) = 220 Hz`.
- `bool wasIdle = !isActive()`: Calls our Chapter 6 `snapImmediately` guard so a fresh note starts right on pitch, while stealing/re-triggering an active voice glides smoothly!

### Step 10.2: `process()` — Computing One Sample of the Voice
```cpp
float process(float baseCutoffHz, float filterEnvAmount, float lfoPitchMod) {
    if (!isActive()) return 0.0f;

    // 1. Glide pitch + apply LFO vibrato (in semitones)
    float pitch = portamento.process();
    if (lfoPitchMod != 0.0f) {
        pitch *= std::pow(2.0f, lfoPitchMod / 12.0f);
    }

    // 2. Detune Osc 2 by +5 cents (1/20th of a semitone) for thick analog chorus
    osc1.setFrequency(pitch);
    osc2.setFrequency(pitch * std::pow(2.0f, 5.0f / 1200.0f));

    // 3. Mix both oscillators + a touch of analog pink noise
    float rawSound = 0.5f * osc1.process() + 0.5f * osc2.process();
    float noise = noiseGen.processPink() * 0.02f;

    // 4. Filter Envelope sweeps cutoff in OCTAVES (musical exponential scaling)
    float fEnv = filterEnv.process();
    float modCutoff = baseCutoffHz * std::pow(2.0f, fEnv * filterEnvAmount * 4.0f);
    filter.setCutoff(modCutoff);

    // 5. Filter the mixture, then shape final volume with Amp ADSR & velocity
    float filtered = filter.process(rawSound + noise);
    return filtered * ampEnv.process() * currentVelocity;
}
```
**Two Crucial Details Explained:**
1. **Why `5.0f / 1200.0f` for Osc 2?** There are `100` cents per semitone, so `1200` cents per octave. Shifting Osc 2 by just `+5 cents` causes the two oscillators to drift gently in and out of phase, giving that massive, organic Minimoog thickness!
2. **Why `baseCutoffHz * std::pow(2.0f, ...)` instead of adding Hertz?** Our ears hear pitch and brightness in octaves, not raw Hertz. Adding `+500 Hz` to `100 Hz` jumps more than 2 octaves, while adding `+500 Hz` to `5000 Hz` is barely audible. Multiplying by `2^(...)` sweeps up to `4` full octaves consistently regardless of where `baseCutoffHz` sits!

<details>
<summary>Complete File: <code>src/SynthVoice.hpp</code></summary>

```cpp
// src/SynthVoice.hpp
#pragma once
#include "PolyBlepOscillator.hpp"
#include "ADSREnvelope.hpp"
#include "MoogLadderFilter.hpp"
#include "NoiseGenerator.hpp"
#include "Portamento.hpp"

class SynthVoice {
public:
    void init(float sampleRate) {
        osc1.setSampleRate(sampleRate);
        osc2.setSampleRate(sampleRate);
        filter.setSampleRate(sampleRate);
        ampEnv.setSampleRate(sampleRate);
        filterEnv.setSampleRate(sampleRate);
        portamento.init(sampleRate);

        osc1.setWaveform(Waveform::Sawtooth);
        osc2.setWaveform(Waveform::Square);
        osc2.setPulseWidth(0.5f);

        ampEnv.setParameters(0.01f, 0.2f, 0.7f, 0.3f);
        filterEnv.setParameters(0.04f, 0.35f, 0.2f, 0.4f);
        filter.setResonance(0.35f);
    }

    void noteOn(int midiNote, float velocity) {
        bool wasIdle = !isActive();
        currentNote = midiNote;
        currentVelocity = velocity;

        float targetFreq = 440.0f * std::pow(2.0f, (midiNote - 69) / 12.0f);
        portamento.setTarget(targetFreq, wasIdle);

        ampEnv.noteOn();
        filterEnv.noteOn();
    }

    void noteOff() {
        ampEnv.noteOff();
        filterEnv.noteOff();
    }

    bool isActive() const { return ampEnv.isActive(); }
    int getCurrentNote() const { return currentNote; }

    float process(float baseCutoffHz, float filterEnvAmount, float lfoPitchMod) {
        if (!isActive()) return 0.0f;

        float pitch = portamento.process();
        if (lfoPitchMod != 0.0f) {
            pitch *= std::pow(2.0f, lfoPitchMod / 12.0f);
        }

        osc1.setFrequency(pitch);
        osc2.setFrequency(pitch * std::pow(2.0f, 5.0f / 1200.0f));

        float rawSound = 0.5f * osc1.process() + 0.5f * osc2.process();
        float noise = noiseGen.processPink() * 0.02f;

        float fEnv = filterEnv.process();
        float modCutoff = baseCutoffHz * std::pow(2.0f, fEnv * filterEnvAmount * 4.0f);
        filter.setCutoff(modCutoff);

        float filtered = filter.process(rawSound + noise);
        return filtered * ampEnv.process() * currentVelocity;
    }

private:
    PolyBlepOscillator osc1;
    PolyBlepOscillator osc2;
    NoiseGenerator noiseGen;
    MoogLadderFilter filter;
    ADSREnvelope ampEnv;
    ADSREnvelope filterEnv;
    Portamento portamento;

    int currentNote = -1;
    float currentVelocity = 0.0f;
};
```
</details>

---

## Chapter 11: Polyphony & Voice Allocation (Playing Chords)

One `SynthVoice` can only play one note at a time. To play chords (up to 8 notes simultaneously), our `Synthesizer` stores `std::array<SynthVoice, 8> voices;` and routes incoming keys like a receptionist assigning hotel rooms:

```cpp
void noteOn(int midiNote, float velocity) {
    if (velocity <= 0.0f) { noteOff(midiNote); return; } // MIDI convention: vel 0 = noteOff

    // Rule 1: Is this exact note already ringing? Re-trigger that same voice!
    for (auto& v : voices) {
        if (v.isActive() && v.getCurrentNote() == midiNote) {
            v.noteOn(midiNote, velocity);
            return;
        }
    }
    // Rule 2: Otherwise, find the first silent (idle) voice
    for (auto& v : voices) {
        if (!v.isActive()) {
            v.noteOn(midiNote, velocity);
            return;
        }
    }
    // Rule 3 (Voice Stealing): All 8 busy -> commandeer voice 0 for the new note
    voices[0].noteOn(midiNote, velocity);
}
```
And when a key is released, we send `noteOff()` to any voice playing that MIDI note so it enters its Release tail:
```cpp
void noteOff(int midiNote) {
    for (auto& v : voices) {
        if (v.isActive() && v.getCurrentNote() == midiNote) {
            v.noteOff();
        }
    }
}
```

---

## Chapter 12: Studio Effects (Saturation, Delay, Chorus)

Raw synthesizer signals sound clinical and dry. Three classic effects give our synth studio polish: **Waveshaping** (analog drive), **Stereo Delay** (echo), and **Chorus** (stereo width).

### 12.1 `Waveshaper`: Tube/Diode Soft Saturation
Real vacuum tubes and analog console preamps round off loud peaks asymmetrically (slightly different on positive vs. negative halves of the wave), adding rich harmonics:

```cpp
// src/Waveshaper.hpp
#pragma once
#include <cmath>

class Waveshaper {
public:
    void setDrive(float d) noexcept { drive = d; }

    float process(float in) noexcept {
        float x = in * drive;
        // Asymmetrical tanh: positive peaks clip symmetrically, negative peaks flatten slightly
        return (x > 0.0f) ? std::tanh(x) : std::tanh(x * 0.9f) * 1.1f;
    }

private:
    float drive = 1.3f;
};
```

### 12.2 The Shared Building Block: Circular Buffers & Fractional Interpolation
Both **Delay** and **Chorus** work by recording incoming audio into a loop of memory (a **Circular Buffer**) and reading older audio back a few milliseconds behind `writeIdx`:

```
Buffer: [ s0 | s1 | s2 | s3 | s4 | s5 | s6 | s7 ]
               ^                   ^
           readIdx              writeIdx
         (past echo)          (present audio)
```

What if we want to read `3.4` samples in the past (for example, when an LFO sweeps a chorus delay smoothly)? Array indices must be integers (`3` or `4`), not `3.4`! So we read both `buf[i0]` (`3`) and `buf[i1]` (`4`) and blend `40%` of the way between them (**linear interpolation**):

```cpp
float readInterpolated(const std::vector<float>& buf, size_t writeIdx, float delaySamples) {
    float rIdx = static_cast<float>(writeIdx) - delaySamples;
    if (rIdx < 0.0f) rIdx += static_cast<float>(buf.size()); // Wrap negative index around end

    size_t i0 = static_cast<size_t>(rIdx);          // Integer part (e.g., 3)
    size_t i1 = (i0 + 1) % buf.size();              // Next sample (e.g., 4)
    float frac = rIdx - static_cast<float>(i0);     // Fractional part (e.g., 0.4)

    return buf[i0] + frac * (buf[i1] - buf[i0]);    // Smooth blend!
}
```
Notice how clean and universal this 7-line helper is—once you understand `readInterpolated`, you understand **both** Delay and Chorus!

### 12.3 `StereoDelay`: Tape Echo with High-Frequency Damping
Each ear gets a different echo time (`0.35s` Left, `0.50s` Right) for wide rhythmic bounce, and we filter the echo slightly (`dampL += 0.3f * (dL - dampL)`) before feeding it back—just like magnetic tape losing crispness with each repeat:

```cpp
void process(float inL, float inR, float& outL, float& outR, float dryWet = 0.25f) {
    float dL = readSample(bufL, 0.35f * sampleRate); // Read 350ms ago
    float dR = readSample(bufR, 0.50f * sampleRate); // Read 500ms ago

    // 1-pole lowpass damping on feedback so repeats get warmer & darker
    dampL += 0.3f * (dL - dampL);
    dampR += 0.3f * (dR - dampR);

    // Record present audio + 45% of damped echo back into the tape loop
    bufL[writeIdx] = inL + dampL * 0.45f;
    bufR[writeIdx] = inR + dampR * 0.45f;
    writeIdx = (writeIdx + 1) % bufferSize;

    // Blend dry (original) and wet (echo) signals
    outL = (1.0f - dryWet) * inL + dryWet * dL;
    outR = (1.0f - dryWet) * inR + dryWet * dR;
}
```

### 12.4 `Chorus`: Modulated Delay for Lush Stereo Width
A chorus uses a *tiny* delay (~`15 ms`) and wiggles the delay time back and forth by `±3 ms` using a slow `1 Hz` LFO. Stretching and shrinking delay time slightly bends the pitch up and down (just like the Doppler effect of a passing siren), creating the illusion of multiple synths playing in unison:

```cpp
void process(float in, float& outL, float& outR, float mix = 0.35f) {
    buffer[writeIdx] = in;

    // sin and cos are 90 degrees out of phase -> Left & Right shimmer oppositely!
    float modL = std::sin(phase * 2.0f * std::numbers::pi_v<float>);
    float modR = std::cos(phase * 2.0f * std::numbers::pi_v<float>);

    float wetL = readInterpolated((0.015f + 0.003f * modL) * sampleRate);
    float wetR = readInterpolated((0.015f + 0.003f * modR) * sampleRate);

    writeIdx = (writeIdx + 1) % bufSize;
    phase += 1.0f / sampleRate; // 1 Hz LFO cycle
    if (phase >= 1.0f) phase -= 1.0f;

    outL = (1.0f - mix) * in + mix * wetL;
    outR = (1.0f - mix) * in + mix * wetR;
}
```

<details>
<summary>Complete Files: <code>src/StereoDelay.hpp</code> &amp; <code>src/Chorus.hpp</code></summary>

```cpp
// src/StereoDelay.hpp
#pragma once
#include <vector>
#include <algorithm>

class StereoDelay {
public:
    void init(float sampleRate, float maxSeconds = 2.0f) {
        this->sampleRate = sampleRate;
        bufferSize = static_cast<size_t>(sampleRate * maxSeconds);
        bufL.assign(bufferSize, 0.0f);
        bufR.assign(bufferSize, 0.0f);
        writeIdx = 0;
    }

    void process(float inL, float inR, float& outL, float& outR, float dryWet = 0.25f) {
        float dL = readSample(bufL, 0.35f * sampleRate);
        float dR = readSample(bufR, 0.50f * sampleRate);

        dampL += 0.3f * (dL - dampL);
        dampR += 0.3f * (dR - dampR);

        bufL[writeIdx] = inL + dampL * 0.45f;
        bufR[writeIdx] = inR + dampR * 0.45f;
        writeIdx = (writeIdx + 1) % bufferSize;

        outL = (1.0f - dryWet) * inL + dryWet * dL;
        outR = (1.0f - dryWet) * inR + dryWet * dR;
    }

private:
    float readSample(const std::vector<float>& buf, float delaySamples) const {
        float rIdx = static_cast<float>(writeIdx) - delaySamples;
        if (rIdx < 0.0f) rIdx += static_cast<float>(bufferSize);
        size_t i0 = static_cast<size_t>(rIdx);
        size_t i1 = (i0 + 1) % bufferSize;
        float frac = rIdx - static_cast<float>(i0);
        return buf[i0] + frac * (buf[i1] - buf[i0]);
    }

    float sampleRate = 48000.0f;
    size_t bufferSize = 0;
    size_t writeIdx = 0;
    std::vector<float> bufL, bufR;
    float dampL = 0.0f, dampR = 0.0f;
};
```

```cpp
// src/Chorus.hpp
#pragma once
#include <vector>
#include <cmath>
#include <numbers>

class Chorus {
public:
    void init(float sampleRate) {
        this->sampleRate = sampleRate;
        bufSize = static_cast<size_t>(sampleRate * 0.05f);
        buffer.assign(bufSize, 0.0f);
        writeIdx = 0;
    }

    void process(float in, float& outL, float& outR, float mix = 0.35f) {
        buffer[writeIdx] = in;

        float modL = std::sin(phase * 2.0f * std::numbers::pi_v<float>);
        float modR = std::cos(phase * 2.0f * std::numbers::pi_v<float>);

        float wetL = readInterpolated((0.015f + 0.003f * modL) * sampleRate);
        float wetR = readInterpolated((0.015f + 0.003f * modR) * sampleRate);

        writeIdx = (writeIdx + 1) % bufSize;
        phase += 1.0f / sampleRate;
        if (phase >= 1.0f) phase -= 1.0f;

        outL = (1.0f - mix) * in + mix * wetL;
        outR = (1.0f - mix) * in + mix * wetR;
    }

private:
    float readInterpolated(float delaySamples) const {
        float rIdx = static_cast<float>(writeIdx) - delaySamples;
        if (rIdx < 0.0f) rIdx += static_cast<float>(bufSize);
        size_t i0 = static_cast<size_t>(rIdx);
        size_t i1 = (i0 + 1) % bufSize;
        float frac = rIdx - static_cast<float>(i0);
        return buffer[i0] + frac * (buffer[i1] - buffer[i0]);
    }

    float sampleRate = 48000.0f;
    size_t bufSize = 0;
    size_t writeIdx = 0;
    std::vector<float> buffer;
    float phase = 0.0f;
};
```
</details>

---

## Chapter 13: Putting It All Together & Pressing Play

Now let's examine the two core functions that run the entire instrument: `Synthesizer::renderBlock()` and `main()`.

### Step 13.1: Inside `Synthesizer::renderBlock()`
```cpp
void renderBlock(float* outputBuffer, size_t numFrames) {
    for (size_t i = 0; i < numFrames; ++i) {
        float cutoff = cutoffSmoother.process();
        float vibrato = lfo.process() * 0.04f; // Subtle ±0.04 semitone pitch shimmer

        // 1. Sum all active voices together
        float mix = 0.0f;
        for (auto& v : voices) {
            if (v.isActive()) mix += v.process(cutoff, 0.75f, vibrato);
        }

        // 2. Scale down for headroom before analog drive (prevents 8-note chords clipping)
        float saturated = waveshaper.process(mix * 0.35f);

        // 3. Spatial FX chain: Chorus -> Stereo Tape Delay
        float chL = 0.0f, chR = 0.0f;
        chorus.process(saturated, chL, chR);

        float outL = 0.0f, outR = 0.0f;
        delay.process(chL, chR, outL, outR);

        // 4. Hard safety clamp to [-1.0, +1.0] before sending to speakers
        outputBuffer[i * 2 + 0] = std::clamp(outL, -1.0f, 1.0f);
        outputBuffer[i * 2 + 1] = std::clamp(outR, -1.0f, 1.0f);
    }
}
```
**Why `mix * 0.35f` and `std::clamp`?**
If 8 voices play a big chord simultaneously, summing them could reach `+8.0`. Multiplying by `0.35f` gives comfortable headroom into the `waveshaper`, and `std::clamp` acts as an emergency seatbelt so nothing ever exceeds the digital ceiling `[-1.0, +1.0]`.

### Step 13.2: Interactive Keyboard Loop in `main.cpp`
In `main()`, we start `miniaudio`, map computer keys (`a, w, s, e, d, f, g, h, j, k`) to MIDI notes `60..72` (C4 to C5), and let you switch filter presets with `1` and `2`:

```cpp
std::unordered_map<char, int> keyMap = {
    {'a', 60}, {'w', 61}, {'s', 62}, {'e', 63}, {'d', 64},
    {'f', 65}, {'g', 67}, {'h', 69}, {'j', 71}, {'k', 72}
};

char input;
while (std::cin >> input && input != 'q') {
    if (keyMap.count(input)) {
        int note = keyMap[input];
        appState.synth.noteOn(note, 0.85f);
        std::this_thread::sleep_for(std::chrono::milliseconds(300));
        appState.synth.noteOff(note);
    } else if (input == '1') {
        appState.synth.setCutoffTarget(400.0f);  // Deep Warm Moog Bass
    } else if (input == '2') {
        appState.synth.setCutoffTarget(3200.0f); // Bright Screaming Lead
    }
}
```
*(Tip: Standard terminals wait for you to press **Enter** before sending characters to `std::cin`. You can even type a sequence like `adgk` and press Enter to hear an instant arpeggio! Also note: for a production multi-threaded MIDI app, push note events through a lock-free ring buffer rather than calling `noteOn` directly across threads—see Chapter 16.)*

<details>
<summary>Complete Files: <code>src/Synthesizer.hpp</code> &amp; <code>src/main.cpp</code></summary>

```cpp
// src/Synthesizer.hpp
#pragma once
#include <array>
#include <algorithm>
#include "SynthVoice.hpp"
#include "StereoDelay.hpp"
#include "Chorus.hpp"
#include "Waveshaper.hpp"
#include "LFO.hpp"
#include "ParameterSmoother.hpp"

class Synthesizer {
public:
    static constexpr size_t NUM_VOICES = 8;

    void init(float sampleRate) {
        for (auto& v : voices) v.init(sampleRate);
        lfo.setSampleRate(sampleRate);
        lfo.setRate(4.0f);
        delay.init(sampleRate);
        chorus.init(sampleRate);
        waveshaper.setDrive(1.3f);
        cutoffSmoother.setSampleRate(sampleRate);
        cutoffSmoother.snapTo(2500.0f);
    }

    void noteOn(int midiNote, float velocity) {
        if (velocity <= 0.0f) { noteOff(midiNote); return; }

        for (auto& v : voices) {
            if (v.isActive() && v.getCurrentNote() == midiNote) {
                v.noteOn(midiNote, velocity);
                return;
            }
        }
        for (auto& v : voices) {
            if (!v.isActive()) {
                v.noteOn(midiNote, velocity);
                return;
            }
        }
        voices[0].noteOn(midiNote, velocity);
    }

    void noteOff(int midiNote) {
        for (auto& v : voices) {
            if (v.isActive() && v.getCurrentNote() == midiNote) {
                v.noteOff();
            }
        }
    }

    void setCutoffTarget(float hz) { cutoffSmoother.setTarget(hz); }

    void renderBlock(float* outputBuffer, size_t numFrames) {
        for (size_t i = 0; i < numFrames; ++i) {
            float cutoff = cutoffSmoother.process();
            float vibrato = lfo.process() * 0.04f;

            float mix = 0.0f;
            for (auto& v : voices) {
                if (v.isActive()) mix += v.process(cutoff, 0.75f, vibrato);
            }

            float saturated = waveshaper.process(mix * 0.35f);

            float chL = 0.0f, chR = 0.0f;
            chorus.process(saturated, chL, chR);

            float outL = 0.0f, outR = 0.0f;
            delay.process(chL, chR, outL, outR);

            outputBuffer[i * 2 + 0] = std::clamp(outL, -1.0f, 1.0f);
            outputBuffer[i * 2 + 1] = std::clamp(outR, -1.0f, 1.0f);
        }
    }

private:
    std::array<SynthVoice, NUM_VOICES> voices;
    LFO lfo;
    StereoDelay delay;
    Chorus chorus;
    Waveshaper waveshaper;
    ParameterSmoother cutoffSmoother;
};
```

```cpp
// src/main.cpp
#define MINIAUDIO_IMPLEMENTATION
#include "miniaudio.h"
#include "Synthesizer.hpp"
#include <iostream>
#include <unordered_map>
#include <thread>
#include <chrono>

struct AudioAppState {
    Synthesizer synth;
};

void audioCallback(ma_device* pDevice, void* pOutput, const void* pInput, ma_uint32 frameCount) {
    auto* app = static_cast<AudioAppState*>(pDevice->pUserData);
    app->synth.renderBlock(static_cast<float*>(pOutput), frameCount);
}

int main() {
    AudioAppState appState;
    appState.synth.init(48000.0f);

    ma_device_config config = ma_device_config_init(ma_device_type_playback);
    config.playback.format   = ma_format_f32;
    config.playback.channels = 2;
    config.sampleRate        = 48000;
    config.dataCallback      = audioCallback;
    config.pUserData         = &appState;

    ma_device device;
    if (ma_device_init(nullptr, &config, &device) != MA_SUCCESS) {
        std::cerr << "Failed to open audio device!\n";
        return -1;
    }

    ma_device_start(&device);

    std::cout << "=========================================================\n";
    std::cout << "     YOUR C++ MOOG SYNTHESIZER IS RUNNING!               \n";
    std::cout << "=========================================================\n";
    std::cout << "Play notes: [A]=C4 [W]=C#4 [S]=D4 [E]=D#4 [D]=E4\n";
    std::cout << "            [F]=F4 [G]=G4  [H]=A4 [J]=B4  [K]=C5\n";
    std::cout << "Controls:   [1]=400 Hz Bass  [2]=3200 Hz Lead  [q]=Quit\n";
    std::cout << "Type keys and press Enter:\n";
    std::cout << "=========================================================\n";

    std::unordered_map<char, int> keyMap = {
        {'a', 60}, {'w', 61}, {'s', 62}, {'e', 63}, {'d', 64},
        {'f', 65}, {'g', 67}, {'h', 69}, {'j', 71}, {'k', 72}
    };

    char input;
    while (std::cin >> input && input != 'q') {
        if (keyMap.count(input)) {
            int note = keyMap[input];
            appState.synth.noteOn(note, 0.85f);
            std::this_thread::sleep_for(std::chrono::milliseconds(300));
            appState.synth.noteOff(note);
        } else if (input == '1') {
            std::cout << "Cutoff: 400 Hz (Deep Moog)\n";
            appState.synth.setCutoffTarget(400.0f);
        } else if (input == '2') {
            std::cout << "Cutoff: 3200 Hz (Bright Lead)\n";
            appState.synth.setCutoffTarget(3200.0f);
        }
    }

    ma_device_uninit(&device);
    return 0;
}
```
</details>

---

## Chapter 14: Practical Sound Design Experiments

Once you build and run `MoogSynth`, try these three quick edits to hear how specific lines of code change the sound:

### Experiment 1: The 90s EDM "Supersaw"
In `src/SynthVoice.hpp`, widen the detuning of `osc2` from `5` cents to `25` cents:
```cpp
osc2.setFrequency(pitch * std::pow(2.0f, 25.0f / 1200.0f));
```
**What you hear**: The subtle analog shimmer turns into a huge, aggressive rave lead as the two waveforms beat rapidly against each other.

### Experiment 2: The Self-Oscillating Moog Flute
In `src/SynthVoice.hpp`, mute the oscillators while keeping the tiny pink noise floor (`noiseGen.processPink() * 0.02f`):
```cpp
float rawSound = 0.0f; // Oscillators muted!
```
And in `SynthVoice::init()`, set resonance near maximum:
```cpp
filter.setResonance(0.99f);
```
**What you hear**: Even with zero oscillator signal, the tiny whisper of pink noise acts as an analog electrical spark that kicks the `MoogLadderFilter` feedback loop into singing a pure sine wave on its own!

### Experiment 3: Hearing the "Zipper Noise" You Prevented
In `src/ParameterSmoother.hpp`, bypass the exponential smoother inside `process()`:
```cpp
float process() noexcept {
    return targetValue.load(std::memory_order_relaxed); // Unsmoothed jump!
}
```
Type `1`, `2`, `1`, `2` rapidly and press Enter.
**What you hear**: Sharp digital clicks every time the cutoff jumps instantaneously. Restore `currentValue += lambda * (target - currentValue);` to make the sweep silky again.

---

## Chapter 15: The Audio DSP Debugging & Troubleshooting Guide

| Symptom | Probable Cause | How to Fix It |
| :--- | :--- | :--- |
| **Total Silence** | 1. Audio device failed to open.<br>2. Velocity is `0.0`.<br>3. `ampEnv.noteOn()` wasn't called. | Check `ma_device_start()` returned `MA_SUCCESS`. Ensure velocity is `> 0.0f` and `noteOn()` sets `ampEnv` to `State::Attack`. |
| **Sudden Loud Pop, then Silence** | **NaN / Infinity blowup** from runaway filter feedback or exceeding Nyquist. | Clamp `cutoffHz` strictly below `sampleRate * 0.45f` and clamp `resonance` to `[0.0f, 1.0f]`. |
| **Notes Never Stop Playing** | `noteOff()` called with a different MIDI number than `noteOn()`. | Verify your release key logic passes the exact same `midiNote` integer. |
| **Audio Stutters / 100% CPU** | **Denormal Numbers**: tiny near-zero floats ($10^{-38}$) inside decaying filters slow CPUs by $100\times$. | Compile with `-ffast-math` (already in our `CMakeLists.txt`) or add `_MM_SET_FLUSH_ZERO_MODE(_MM_FLUSH_ZERO_ON);` at the top of `audioCallback`. |

---

## Chapter 16: Roadmap to Production Plugins (JUCE & VST3)

When you are ready to turn this standalone engine into a plugin inside **Ableton Live**, **FL Studio**, or **Logic Pro**:

1. **Wrap inside JUCE**: Put `Synthesizer` inside a `juce::AudioProcessor`, calling `renderBlock()` inside `processBlock()` and feeding JUCE's `MidiBuffer` (already sample-accurate on the audio thread—no `std::this_thread::sleep_for` needed!).
2. **Thread-Safe MIDI Queue**: For standalone apps with separate UI and audio threads, pass MIDI events via a lock-free Single-Producer Single-Consumer (SPSC) queue rather than calling `noteOn()` directly from `main()`.
3. **Automation with APVTS**: Bind cutoff, resonance, and ADSR knobs to `juce::AudioProcessorValueTreeState` so DAW users can draw automation curves and save presets.
4. **Filter Oversampling ($2\times$)**: Wrap `MoogLadderFilter` in `juce::dsp::Oversampling<float>` so nonlinear `std::tanh()` harmonics at high drive never fold back across Nyquist.

You now have both the conceptual understanding and complete C++ building blocks of a virtual analog synthesizer!
