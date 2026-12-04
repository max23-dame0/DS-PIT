CC = gcc
CFLAGS = -O2 -Wall -Wextra -std=c99 -I../src

ifeq ($(OS),Windows_NT)
  EXE := .exe
  RM_CMD := cmd /c "del /Q"
else
  EXE :=
  RM_CMD := rm -f
endif

SRCS = ../src/e2e_tables.c ../src/fe_filter.c ../src/fe_resample.c ../src/spec.c \
       ../src/enhance.c ../src/lbp.c ../src/decode.c ../src/smooth.c ../src/dspit_e2e.c \
       test_e2e.c

all: test_f64$(EXE) test_f32$(EXE)

test_f64$(EXE): $(SRCS) ../src/dspit_e2e.h ../src/e2e_config.h ../src/e2e_tables.h
	$(CC) $(CFLAGS) -DREAL_DOUBLE $(SRCS) -lm -o $@

test_f32$(EXE): $(SRCS) ../src/dspit_e2e.h ../src/e2e_config.h ../src/e2e_tables.h
	$(CC) $(CFLAGS) $(SRCS) -lm -o $@

clean:
	$(RM_CMD) test_f64$(EXE) test_f32$(EXE)
