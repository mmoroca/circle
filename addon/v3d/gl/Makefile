#
# Makefile — libv3d_gl_circle.a (Bare-Metal EGL 1.5 + Mesa Gallium v3d Bridge)
#

CIRCLEHOME = ../../..
MESA_SRC      ?= $(abspath $(CIRCLEHOME)/../mesa-v3d)
MESA_GL_BUILD ?= $(abspath $(CIRCLEHOME)/../mesa-v3d-gl-build)

all: libv3d_gl_circle.a

include $(CIRCLEHOME)/Rules.mk

OBJS = v3d_gl_mesa_glue.o v3d_egl_circle.o

# Prepend Mesa's modern Khronos EGL/GLES/GL headers BEFORE Circle's legacy VC4 headers!
INCLUDE := -I $(MESA_SRC)/include -I . -I .. -I ../.. -I ../drm_shim -I ../drm_shim/include \
	   -isystem $(CURDIR)/../drm_shim/posix_include $(INCLUDE)

# Pure C11 Mesa internal glue: use the exact same defines as Mesa's Meson build
MESA_GLUE_FLAGS = -std=c11 -mcpu=cortex-a72 -mlittle-endian -O2 -g \
		  -ffunction-sections -fdata-sections -fno-strict-aliasing \
		  -D__linux__=1 -D_GNU_SOURCE -D_POSIX_THREADS=1 \
		  -D_POSIX_BARRIERS=1 -D_POSIX_READER_WRITER_LOCKS=1 \
		  -D_POSIX_SPIN_LOCKS=1 -D_POSIX_TIMEOUTS=1 -D_POSIX_TIMERS=1 \
		  -D_POSIX_MONOTONIC_CLOCK=1 -D_UNIX98_THREAD_MUTEX_ATTRIBUTES=1 \
		  -DHAVE_PTHREAD=1 -DHAVE_ENDIAN_H=1 -DHAVE_STRUCT_TIMESPEC=1 \
		  -DUTIL_ARCH_LITTLE_ENDIAN=1 -DUTIL_ARCH_BIG_ENDIAN=0 \
		  -D__CIRCLE_V3D__=1 -UHAVE_POSIX_MEMALIGN \
		  -isystem $(CURDIR)/../drm_shim/posix_include \
		  -I . \
		  -isystem $(MESA_SRC)/include \
		  -isystem $(MESA_SRC)/src \
		  -isystem $(MESA_SRC)/src/mesa \
		  -isystem $(MESA_SRC)/src/mesa/glapi \
		  -isystem $(MESA_SRC)/src/gallium/include \
		  -isystem $(MESA_SRC)/src/gallium/auxiliary \
		  -isystem $(MESA_GL_BUILD)/src \
		  -Wall -Wextra -Wno-unused-parameter

v3d_gl_mesa_glue.d: v3d_gl_mesa_glue.c
	@$(CC) $(MESA_GLUE_FLAGS) -MM -MT v3d_gl_mesa_glue.o $< -MF $@

v3d_gl_mesa_glue.o: v3d_gl_mesa_glue.c v3d_gl_mesa_glue.h
	@echo "  CC    $@"
	@$(CC) $(MESA_GLUE_FLAGS) -c $< -o $@

v3d_egl_circle.o: v3d_egl_circle.cpp v3d_egl_circle.h v3d_gl_mesa_glue.h
	@echo "  CPP   $@"
	@$(CPP) $(CPPFLAGS) -D__unix__=1 \
		-Wall -Wextra -Wconversion -Wno-unused-parameter -c $< -o $@

libv3d_gl_circle.a: $(OBJS)
	@echo "  AR    $@"
	@rm -f $@
	@$(AR) cr $@ $(OBJS)

-include $(DEPS)
