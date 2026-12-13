# CubeMX owns Makefile. Preserve the application when it regenerates the file.
include Makefile

# STM32 startup already supplies Reset_Handler. Keep only the newlib init/fini
# prologue and epilogue, without the hosted crt0 entry and its stdio syscalls.
LDFLAGS += -nostartfiles -l:crti.o -l:crtn.o
$(BUILD_DIR)/$(TARGET).elf: GNUmakefile $(LDSCRIPT)
