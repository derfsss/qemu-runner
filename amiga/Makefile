CC = ppc-amigaos-gcc
CFLAGS = -O2 -Wall
LDFLAGS = -lauto

# Build date stamped into the $VER cookie (DD.MM.YYYY, Amiga Version format).
BUILD_DATE := $(shell date +%d.%m.%Y)
SERIALSHELL_CFLAGS = -DSERIALSHELL_DATE=\"$(BUILD_DATE)\" -DSERIALSHELL_VERSION=\"$(VERSION)\"

# Distribution
DIST_DIR = dist
DIST_NAME = SerialShell
# The minor number is the number of commits in the repository
VERSION = 1.17

.PHONY: all clean dist dist-lha

all: serialshell hello

serialshell: serialshell.c Makefile
	$(CC) $(CFLAGS) $(SERIALSHELL_CFLAGS) -o $@ $< $(LDFLAGS)

hello: hello.c
	$(CC) $(CFLAGS) -o $@ $< $(LDFLAGS)

# AutoInstall goes into the root of the archive: AmiUpdate looks for it only there.
dist: serialshell
	rm -rf $(DIST_DIR)/$(DIST_NAME)
	mkdir -p $(DIST_DIR)/$(DIST_NAME)
	cp serialshell $(DIST_DIR)/$(DIST_NAME)/SerialShell
	cp $(DIST_DIR)/SerialShell.readme $(DIST_DIR)/$(DIST_NAME)/
	cp $(DIST_DIR)/SerialShell.readme $(DIST_DIR)/readme.txt

dist-lha: dist
	cd $(DIST_DIR) && lha ao5q $(DIST_NAME)_v$(VERSION).lha $(DIST_NAME) AutoInstall readme.txt
	@ls -la $(DIST_DIR)/$(DIST_NAME)_v$(VERSION).lha

clean:
	rm -f serialshell hello
	rm -rf $(DIST_DIR)/$(DIST_NAME) $(DIST_DIR)/*.lha $(DIST_DIR)/readme.txt
