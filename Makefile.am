ACLOCAL_AMFLAGS = -I m4

EXTRA_DIST = README.md COPYING

plugindir = $(libdir)/ntfs-3g

FUSE_CFLAGS = $(FUSE_MODULE_CFLAGS)
FUSE_LIBS   = $(FUSE_MODULE_LIBS)

plugin_LTLIBRARIES = ntfs-plugin-80000013.la

ntfs_plugin_80000013_la_SOURCES = \
	src/dedup.c

if ENABLE_DOTNET
FUSE_CFLAGS += -DUSE_DOTNET
ntfs_plugin_80000013_la_SOURCES += src/dotnet.c
endif

ntfs_plugin_80000013_la_LDFLAGS  = -module -shared -avoid-version -no-undefined -lpthread
ntfs_plugin_80000013_la_CPPFLAGS = -D_FILE_OFFSET_BITS=64
ntfs_plugin_80000013_la_CFLAGS   = $(LIBNTFS_3G_CFLAGS) $(FUSE_CFLAGS)
ntfs_plugin_80000013_la_LIBADD   = $(LIBNTFS_3G_LIBS) $(FUSE_LIBS)
