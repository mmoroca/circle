#
# Makefile
#

CIRCLEHOME = ../..

all: libv3d.a

include $(CIRCLEHOME)/Rules.mk

ifneq ($(filter 4 5,$(strip $(RASPPI))),)
OBJS	= v3d_device.o v3d_rcl.o v3d_perf_hud.o
endif

INCLUDE += -I .
CFLAGS += -Wall -Wextra -Wconversion -Wno-unused-parameter

libv3d.a: $(OBJS)
	@echo "  AR    $@"
	@rm -f $@
	@$(AR) cr $@ $(OBJS)

-include $(DEPS)
