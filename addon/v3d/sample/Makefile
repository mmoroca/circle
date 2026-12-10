#
# Makefile
#

CIRCLEHOME = ../../..

OBJS	= main.o kernel.o

LIBS	= $(CIRCLEHOME)/addon/v3d/libv3d.a \
	  $(CIRCLEHOME)/lib/libcircle.a

include $(CIRCLEHOME)/Rules.mk

CFLAGS += -Wall -Wextra -Wconversion -Wno-unused-parameter

-include $(DEPS)
