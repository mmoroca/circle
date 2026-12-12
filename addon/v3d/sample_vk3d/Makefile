#
# Makefile — Full-screen Bare-Metal Vulkan 1.3 3D Demo (Circle WSI + Mesa v3dv)
#

CIRCLEHOME  = ../../..
MESA_ROOT   ?= $(abspath $(CIRCLEHOME)/../mesa-v3d)
MESA_BUILD  ?= $(abspath $(CIRCLEHOME)/../mesa-v3d-build)
GC_SECTIONS ?= 1

OBJS	= main.o kernel.o

INCLUDE += -isystem $(MESA_ROOT)/include -I .. -I ../drm_shim -I ../vulkan
CFLAGS  += -Wall -Wextra -Wconversion -Wno-unused-parameter

LIBS	= $(CIRCLEHOME)/addon/v3d/vulkan/libv3d_vk_circle.a \
	  $(CIRCLEHOME)/addon/v3d/mesa/libv3d_mesa_bridge.a \
	  $(CIRCLEHOME)/addon/v3d/libv3d.a \
	  $(CIRCLEHOME)/lib/libcircle.a

include $(CIRCLEHOME)/Rules.mk

LIBC      = "$(shell $(CC) $(ARCHCPU) -print-file-name=libc.a)"
LIBSTDCPP = "$(shell $(CPP) $(ARCHCPU) -print-file-name=libstdc++.a)"
EXTRALIBS := --whole-archive $(MESA_BUILD)/src/broadcom/vulkan/libvulkan_broadcom.a --no-whole-archive \
	     $(LIBSTDCPP) $(LIBM) $(LIBC) $(LIBGCC)
LDFLAGS   += --allow-multiple-definition

-include $(DEPS)
