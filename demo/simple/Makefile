# [UAA] - START - Windows support
# The demo Makefiles are Linux-oriented.  The MSVC runtime has pthreads
# built in and there is no libpthread to link, and the Windows system
# libraries microprofile.cpp actually references are ws2_32 (sockets),
# advapi32 (ETW tracing), shell32 (ShellExecuteA) and winmm (usleep).
# Windows also needs the executable suffix, because Windows resolves an
# extensionless path by appending .exe.  Every other host is unchanged.
EXEEXT =
ifeq ($(OS),Windows_NT)
LDFLAGS+=-lws2_32 -ladvapi32 -lshell32 -lwinmm
EXEEXT=.exe
else
LDFLAGS+=-lpthread
endif
# [UAA] - END
CFLAGS=-I../.. -I.
#CFLAGS+=-fsanitize=undefined-trap -fsanitize-undefined-trap-on-error
CFLAGS+=-Wall -DMICROPROFILE_UI=0 -DMICROPROFILE_WEBSERVER=1 -DMICROPROFILE_GPU_TIMERS=0
CFLAGS+=-g -O0 -Wno-invalid-offsetof -Wall -Werror
CFLAGS+=-Wno-unused-variable
# [UAA] - START - miniz.c is vendored third-party code and uses the
# "((0, sizeof(size_t) == sizeof(mz_uint32)))" idiom to fold a constant
# expression into a runtime one.  Clang reports the comma's left operand as
# having no effect, and -Werror would turn that into a build failure.  The
# warning is demoted for this one diagnostic only; -Werror stays on for
# everything else.
CFLAGS+=-Wno-error=unused-value
# [UAA] - END
# [UAA] - START - demote the warnings that only appear for the Windows ABI
# -Werror stays on for everything else.  These are the Microsoft extension
# that lets a function pointer be passed where LPVOID is expected,
# snprintf's size argument, the BYTE/256 comparison, the GUID initialiser's
# braces, memset on a non-trivial type, and a set-but-unused counter.
ifeq ($(OS),Windows_NT)
CFLAGS+=-Wno-error=fortify-source -Wno-error=microsoft-cast
CFLAGS+=-Wno-error=missing-braces -Wno-error=nontrivial-memcall
CFLAGS+=-Wno-error=tautological-constant-out-of-range-compare
CFLAGS+=-Wno-error=unused-but-set-variable
endif
# [UAA] - END

#CFLAGS+=-DMICROPROFILE_ENABLED=0
CPPFLAGS=$(CFLAGS)
CPPFLAGS+=-std=c++14


CPP_SOURCES = demo_simple.cpp ../../microprofile.cpp
C_SOURCES =
ASM_SOURCES =

TARGET=demo_simple$(EXEEXT)
CC=clang
CPP=clang++
LD=clang++

ASM_OBJS = $(patsubst %.s,%.o,$(ASM_SOURCES))
CPP_OBJS = $(patsubst %.cpp,%.o,$(CPP_SOURCES))
C_OBJS = $(patsubst %.c,%.o,$(C_SOURCES))

all: $(TARGET)

$(TARGET): $(C_OBJS) $(CPP_OBJS) $(ASM_OBJS)
	$(LD) -o $(TARGET) $(C_OBJS) $(CPP_OBJS) $(ASM_OBJS) $(LDFLAGS) $(CPPFLAGS)

-include .depend

../../microprofile.o: ../../microprofile.cpp ../../microprofile.h \
  ../../microprofile_html.h

.s.o:
	as -masm=intel $< -o $@

.cpp.o:
	$(CPP) -c $< $(CPPFLAGS) -o $@

.c.o:
	$(CC) -c $< $(CFLAGS) -o $@


clean: depend
	rm -f *.o ../../microprofile.o $(TARGET)

depend: $(CPP_SOURCES) $(C_SOURCES)
	$(CPP) -MM $(CPPFLAGS) $(CPP_SOURCES) >> .depend

embed_target:
	cd ../../src && make

embed: embed_target all



