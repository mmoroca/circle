#
# Makefile — Bare-metal Vulkan 1.3 (Mesa v3dv) Circle sample
#

CIRCLEHOME  = ../../..
MESA_ROOT   ?= $(abspath $(CIRCLEHOME)/../mesa-v3d)
MESA_BUILD  ?= $(abspath $(CIRCLEHOME)/../mesa-v3d-build)
GC_SECTIONS ?= 1

OBJS	= main.o kernel.o

INCLUDE += -I $(MESA_ROOT)/include -I .. -I ../drm_shim
CFLAGS  += -Wall -Wextra -Wconversion -Wno-unused-parameter

LIBS	= $(CIRCLEHOME)/addon/v3d/mesa/libv3d_mesa_bridge.a \
	  $(CIRCLEHOME)/addon/v3d/libv3d.a \
	  $(CIRCLEHOME)/lib/libcircle.a

include $(CIRCLEHOME)/Rules.mk

# Wrap libvulkan_broadcom.a in --whole-archive so weak Vulkan entrypoints
# (vk_common_*, ver42_*, ver71_*, wsi_*) inside the static archive resolve to
# their implementations instead of NULL; --gc-sections still strips dead code.
LIBC      = "$(shell $(CC) $(ARCHCPU) -print-file-name=libc.a)"
LIBSTDCPP = "$(shell $(CPP) $(ARCHCPU) -print-file-name=libstdc++.a)"
EXTRALIBS := --whole-archive $(MESA_BUILD)/src/broadcom/vulkan/libvulkan_broadcom.a --no-whole-archive \
	     $(LIBSTDCPP) $(LIBM) $(LIBC) $(LIBGCC)
LDFLAGS   += --allow-multiple-definition

-include $(DEPS)
