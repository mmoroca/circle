#
# Makefile — Circle Bare-Metal 5-Scene OpenGL ES 3.0 3D Benchmark
#            (shares ../bench_core.cpp identically with ../linux/)
#

CIRCLEHOME    = ../../../..
MESA_ROOT     ?= $(abspath $(CIRCLEHOME)/../mesa-v3d)
MESA_GL_BUILD ?= $(abspath $(CIRCLEHOME)/../mesa-v3d-gl-build)
GC_SECTIONS   ?= 1

OBJS	= main.o kernel.o ../bench_core.o

LIBS	= $(CIRCLEHOME)/addon/v3d/gl/libv3d_gl_circle.a \
	  $(CIRCLEHOME)/addon/v3d/mesa/libv3d_mesa_bridge.a \
	  $(CIRCLEHOME)/addon/v3d/libv3d.a \
	  $(CIRCLEHOME)/lib/usb/libusb.a \
	  $(CIRCLEHOME)/lib/input/libinput.a \
	  $(CIRCLEHOME)/lib/fs/libfs.a \
	  $(CIRCLEHOME)/lib/libcircle.a

include $(CIRCLEHOME)/Rules.mk

# Prepend Mesa's modern Khronos EGL/GLES3 headers BEFORE Circle's legacy VC4 headers!
INCLUDE  := -I $(MESA_ROOT)/include -I .. -I ../.. -I ../../drm_shim -I ../../gl $(INCLUDE)
CFLAGS   += -Wall -Wextra -Wconversion -Wno-unused-parameter -D__unix__=1 $(EXTRA_DEFS)
CPPFLAGS += -Wall -Wextra -Wconversion -Wno-unused-parameter -D__unix__=1 $(EXTRA_DEFS)

LIBC      = "$(shell $(CC) $(ARCHCPU) -print-file-name=libc.a)"
LIBSTDCPP = "$(shell $(CPP) $(ARCHCPU) -print-file-name=libstdc++.a)"
EXTRALIBS := --whole-archive $(MESA_GL_BUILD)/libmesa_v3d_gl.a --no-whole-archive \
	     $(LIBSTDCPP) $(LIBM) $(LIBC) $(LIBGCC)
LDFLAGS   += --allow-multiple-definition

clean-all: clean
	rm -f ../bench_core.o ../bench_core.d

-include $(DEPS)
