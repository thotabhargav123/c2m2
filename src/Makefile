#------------------------------------------------------------------------------
# C1M2 Build System Makefile
#
# Use: make <target> [PLATFORM=HOST|MSP432]
#
# Build Targets:
#      build        - Build and link final executable c1m2.out and print size
#      compile-all  - Compile all source files into object files only
#      clean        - Remove generated build artifacts (.o, .i, .asm, .d, .map, .out)
#      <file>.o     - Build a specific object file from corresponding C source
#      <file>.i     - Generate preprocessed output for a specific C source file
#      <file>.asm   - Generate assembly output for a specific C source file
#
# Platform Overrides:
#      PLATFORM=HOST    - Native build with gcc using HOST define
#      PLATFORM=MSP432  - Cross build with arm-none-eabi-gcc using MSP432 flags
#
# Outputs:
#      c1m2.out  - Final executable
#      c1m2.map  - Linker map file generated during final link step
#
#------------------------------------------------------------------------------
include sources.mk

# Platform Overrides
PLATFORM ?= HOST
TARGET = c1m2

# Compiler and linker flags common to both platforms
CFLAGS += -Wall -Werror -g -O0 -std=c99
LDFLAGS += -Wl,-Map=$(TARGET).map

# Platform specific toolchain and flags
ifeq ($(PLATFORM),HOST)
CC = gcc
SIZE = size
CFLAGS += -DHOST
else ifeq ($(PLATFORM),MSP432)
CC = arm-none-eabi-gcc
SIZE = arm-none-eabi-size
CFLAGS += -DMSP432 -mcpu=cortex-m4 -mthumb -march=armv7e-m \
          -mfloat-abi=hard -mfpu=fpv4-sp-d16 --specs=nosys.specs 
LDFLAGS += -T ../msp432p401r.lds
else
$(error Unsupported PLATFORM. Use PLATFORM=HOST or PLATFORM=MSP432)
endif

OBJS = $(SOURCES:.c=.o)
DEPS = $(SOURCES:.c=.d)

.PHONY: compile-all build clean 

compile-all: $(OBJS)

build: $(TARGET).out
	$(SIZE) $(TARGET).out

$(TARGET).out: $(OBJS)
	$(CC) $(CFLAGS) $(INCLUDES) $^ -o $@ $(LDFLAGS)

%.i: %.c
	$(CC) $(INCLUDES) $(CFLAGS) -E $< -o $@

%.asm: %.c
	$(CC) $(INCLUDES) $(CFLAGS) -S $< -o $@

%.o: %.c
	$(CC) $(INCLUDES) $(CFLAGS) -MMD -MP -c $< -o $@

clean:
	$(RM) *.o *.i *.asm *.d *.map *.out

interrupts_msp432p401r_gcc.o: CFLAGS += -mgeneral-regs-only

-include $(DEPS)

