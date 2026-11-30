# lm_hw_comms
STATE -> IN DEVELOPMENT (in-app prototyping)
Currently developing the comms suite in-app, inside the drone firmware repo.
Once the whole `Lm_Hw_Comms` API surface is frozen and validated against the
target topology, the drivers and their logic modules are extracted as separate
west modules and versioned independently.
The API contract is frozen *before* extraction, not after: drivers must never
call internal module functions, only the public interface.

## Target
STM32H750 (Cortex-M7 @ 480 MHz). Single core, D-cache + MPU, no hardware DMA
cache coherency: every core<->DMA shared buffer lives in a non-cacheable MPU region.

## Requirements
- GCC Compiler + arm-none-eabi packages (https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads)
- CMake (>= 3.21) + Ninja
- A C compiler: host GCC, or the ARM toolchain shipped with the STM32Cube extension
- West: `pip3 install --user -U west`

## Module libs
Libraries only for module compilation on separate development.
They are not part of this repo: they are fetched by west (see `west.yml`) into `module_libs/`.

| Project | Repo | Revision | Path |
|---|---|---|---|
| GenUtl | [repo URL — copy from `west.yml`] | develop | module_libs/ |

## West initialization
Run `west init -l` from **inside** the cloned repo. West uses the repo's own `west.yml`
and makes the **parent folder** the workspace (it creates `.west/` there, next to the repo).

```sh
cd <workspace>                                   # e.g. ~/Documents/Code
git clone git@github.com:tmx37/embedded_module_template.git
cd embedded_module_template
west init -l                                     # creates <workspace>/.west/config -> embedded_module_template/west.yml
west update                                      # fetches GenUtl into embedded_module_template/module_libs/
```