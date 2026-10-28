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
FLAGS=-I../.. -I.
#FLAGS+=-fsanitize=undefined-trap -fsanitize-undefined-trap-on-error
FLAGS+=-Wall -DMICROPROFILE_GPU_TIMERS=0
FLAGS+=-g -O0 -Wno-invalid-offsetof -Wall -Werror
# [UAA] - START - demote the warnings that only appear for the Windows ABI
# -Werror stays on for everything else.  These are the Microsoft extension
# that lets a function pointer be passed where LPVOID is expected,
# snprintf's size argument, the BYTE/256 comparison, the GUID initialiser's
# braces, memset on a non-trivial type, and a set-but-unused counter.
ifeq ($(OS),Windows_NT)
FLAGS+=-Wno-error=fortify-source -Wno-error=microsoft-cast
FLAGS+=-Wno-error=missing-braces -Wno-error=nontrivial-memcall
FLAGS+=-Wno-error=tautological-constant-out-of-range-compare
FLAGS+=-Wno-error=unused-but-set-variable
endif
# [UAA] - END
#FLAGS+=-DMICROPROFILE_ENABLED=0

CPPFLAGS= $(FLAGS) -std=c++14
CFLAGS = $(FLAGS) -std=c99

CPPFLAGS+=-Wno-unused-variable


CPP_SOURCES = fakework.cpp noframes.cpp ../../microprofile.cpp
C_SOURCES =

TARGET=noframes$(EXEEXT)
CC = clang
CXX = clang++
LD = $(CXX)

CPP_OBJS = $(patsubst %.cpp,%.o,$(CPP_SOURCES))
C_OBJS = $(patsubst %.c,%.o,$(C_SOURCES))

all: $(TARGET)

$(TARGET): $(C_OBJS) $(CPP_OBJS)
	$(LD) -o $(TARGET) $(C_OBJS) $(CPP_OBJS) $(LDFLAGS) $(CPPFLAGS)

-include .depend

.cpp.o:
	$(CXX) -c $< $(CPPFLAGS) -o $@

.c.o:
	$(CC) -c $< $(CFLAGS) -o $@


clean: depend
	rm -f *.o ../../microprofile.o $(TARGET)

depend: $(CPP_SOURCES) $(C_SOURCES)
	$(CXX) -MM $(CPPFLAGS) $(CPP_SOURCES) >> .depend

embed_target:
	cd ../../src && make

embed: embed_target all


