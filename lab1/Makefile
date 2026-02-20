SDK_PREFIX = arm-none-eabi-
CC = $(SDK_PREFIX)gcc
OBJCOPY = $(SDK_PREFIX)objcopy

FLAGS = -mcpu=cortex-m4 -mthumb -g3 -O0 -Wall

all: firmware.bin

start.o: start.S
	$(CC) -x assembler-with-cpp -c $(FLAGS) start.S -o start.o

firmware.elf: start.o lscript.ld
	$(CC) start.o $(FLAGS) -nostdlib -T./lscript.ld -o firmware.elf

firmware.bin: firmware.elf
	$(OBJCOPY) -O binary firmware.elf firmware.bin

clean:
	rm -f *.o *.elf *.bin

