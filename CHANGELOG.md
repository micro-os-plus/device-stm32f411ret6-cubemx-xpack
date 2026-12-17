# Change & release log

Releases in reverse chronological order.

Please check
[GitHub](https://github.com/micro-os-plus/device-stm32f411ret6-cubemx-xpack/issues)
and close existing issues and pull requests.

## 2026-12-17

- 104f97a regenerate top commons
- 26c2e60 prefix the libraries with the device name
- 83833e2 regenerate top commons

## 2026-12-16

- 401d2e4 CHANGELOG: update
- 2bd5372 regenerate top commons
- f85ee03 prepare the next release
- b9003c0 regenerate top commons
- f30806b cmake template: put message() on its own line
- 122fa6e regenerate top commons
- 89ed3bf .claude: note that reviews make no sense

## 2026-12-11

- ed837f5 README-MAINTAINER.md: use npm pack --dry-run
- 0d3d088 package.json: add the formatter actions
- 69a0829 CMakeLists.txt: keep the HAL macros out of cmsis

## 2026-12-09

- f394598 add the rules to not review the generated code
- 22a8005 re-generate top commons

## 2026-12-08

- 8e9f14b package.json: update the scripts and actions
- 76efa35 1.0.3
- f991f43 prepare v1.0.3
- 320ffda package.json: remove git-pull-helper
- e744df2 fix the documentation errors

## 2026-12-07

- 4324fb0 README.md: update the status and the build info
- 19df197 add the project rules, remove the xcdl files
- 402d617 xcdl-export.mjs: re-generate top commons
- bf56059 package.json: re-generate top commons
- e6ea1c7 document the generated files
- 1da06a4 package.json: remove the npm-packages-helper dependency
- 4aace5e package.json: remove the prettier action
- a742c1b re-generate top commons
- 1bc28e3 add CHANGELOG.md
- 0099ca6 README-MAINTAINER.md: create the clone folder
- 3db24fb CMakeLists.txt: explain the stm32*_it.c exclusion
- ff0ea43 say the hook is defined in the application
- e663223 README-CUBEMX.md: link to the µTest++ platform
- 2aee146 README.md: install the latest release
- 0823a2e README.md: use the package name for the folders
- 2afbbeb README*.md: fix typos and formatting
- c86b8d6 stm32cubemx: generate the interrupt handlers
- 462bb45 svd: add the Keil SVD file and the README

## 2026-12-05

- df1c4f0 1.0.2
- 26f0427 CMakeLists.txt: exclude stm32*_it.c from the application

## 2026-12-04

- 8c167a4 1.0.1
- a53d503 CMakeLists.txt: fix the objects libraries
- a112684 stm32cubemx: do not generate the SysTick handler
- cf0c395 1.0.0
- c8989ea add the top CMakeLists.txt
- 6a1f4cd add the STM32F411 SVD file
- edc52ff README: document the CMake libraries
- ca87c35 configure the format and export actions
- 9cd44f5 add the STM32CubeMX 6.19 generated project
- 3196e08 re-generate top commons
- c97bbc0 Initial commit
