# Generated Cmake Pico project file

cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Initialise pico_sdk from installed location
# (note this can come from environment, CMake cache etc)

# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(sdkVersion 2.3.1)
set(toolchainVersion 15_2_Rel1)
set(picotoolVersion 2.3.1)
set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)
if (EXISTS ${picoVscode})
    include(${picoVscode})
endif()
# ====================================================================================
set(PICO_BOARD pico2 CACHE STRING "Board type")

# tinyusb
set(PICO_TINYUSB_PATH ${CMAKE_SOURCE_DIR}/lib/tinyusb)

# Pull in Raspberry Pi Pico SDK (must be before project)
include(pico_sdk_import.cmake)

project(bma-01 C CXX ASM)

# Initialise the Raspberry Pi Pico SDK
pico_sdk_init()

# Add executable. Default name is the project name, version 0.1

add_executable(bma-01
        main.c
        usb_descriptors.c
        dsp.c
        )

pico_set_program_name(bma-01 "bma-01")
pico_set_program_version(bma-01 "0.1")

# Modify the below lines to enable/disable output over UART/USB
pico_enable_stdio_uart(bma-01 1)
pico_enable_stdio_usb(bma-01 0)

# Add the standard library to the build
target_link_libraries(bma-01
        pico_stdlib)

# Add the standard include files to the build
target_include_directories(bma-01 PRIVATE
  ${CMAKE_CURRENT_LIST_DIR}
  ${CMAKE_CURRENT_LIST_DIR}/.. # for our common lwipopts or any other standard includes, if required
)

set(I2S_MAX_FREQ_KHZ 96)
set(I2S_QUEUE_LEN 10)
add_subdirectory(${CMAKE_SOURCE_DIR}/lib/pico-i2s-pio)

# Add any user requested libraries
target_link_libraries(bma-01
        hardware_clocks
        hardware_dma
        pico_multicore
        tinyusb_device
        tinyusb_board
        pico-i2s-pio
        hardware_adc
        )

target_compile_options(bma-01 PRIVATE
        -ffp-contract=fast
        -fno-trapping-math
        -fno-signed-zeros
        -Wdouble-promotion
)

pico_add_extra_outputs(bma-01)

target_compile_definitions(bma-01 PRIVATE
    XOSC_KHZ=12288
    PICO_XOSC_STARTUP_DELAY_MULTIPLIER=64

    SYS_CLK_VREG_VOLTAGE_AUTO_ADJUST=1
    SYS_CLK_VREG_VOLTAGE_MIN=VREG_VOLTAGE_1_15

    PLL_SYS_REFDIV=1
    PLL_SYS_VCO_FREQ_HZ=1572864000
    PLL_SYS_POSTDIV1=4
    PLL_SYS_POSTDIV2=2
    SYS_CLK_HZ=196608000

    PLL_USB_REFDIV=2
    PLL_USB_VCO_FREQ_HZ=768000000
    PLL_USB_POSTDIV1=4
    PLL_USB_POSTDIV2=4
    USB_CLK_HZ=48000000

    PICO_DEFAULT_UART=1
    PICO_DEFAULT_UART_TX_PIN=20
    PICO_DEFAULT_UART_RX_PIN=21

    PICO_DEFAULT_LED_PIN=23
)
