
# dependencies

## required

- physfs (file I/O)
- mojoal (audio)
- miniz (deflate)
- SDL2 (window, input, audio)
- utfcpp (utf-8)

## optional

### audio formats

- TinySoundFont, stb_vorbis (midi, soundfont) | TCOB_ENABLE_ADDON_AUDIO_TINYSOUNDFONT
- libxmp-lite (module files) | TCOB_ENABLE_FILETYPES_AUDIO_LIBXMP
- dr_libs (flac, mp3, wav) | TCOB_ENABLE_FILETYPES_AUDIO_DRLIBS
- libogg/libvorbis (vorbis) | TCOB_ENABLE_FILETYPES_AUDIO_VORBIS
- libogg/libopus/opusfile/libopusenc (opus) | TCOB_ENABLE_FILETYPES_AUDIO_OPUS

### image formats

- libogg/libtheora/theoraplay (theora) | TCOB_ENABLE_FILETYPES_GFX_THEORA
- QOI | TCOB_ENABLE_FILETYPES_GFX_QOI
- WebP | TCOB_ENABLE_FILETYPES_GFX_WEBP

### truetype

- FreeType (ttf) | TCOB_ENABLE_TTF_FREETYPE
- stb_truetype (ttf) | TCOB_ENABLE_TTF_STBTT
- libschrift (ttf) | TCOB_ENABLE_TTF_LIBSCHRIFT

### scripting

- Lua | TCOB_ENABLE_ADDON_SCRIPTING_LUA
- Squirrel | TCOB_ENABLE_ADDON_SCRIPTING_SQUIRREL

### physics

- box2d | TCOB_ENABLE_ADDON_PHYSICS_BOX2D
- Chipmunk2D | TCOB_ENABLE_ADDON_PHYSICS_CHIPMUNK2D

### other

- glad (OpenGL) | TCOB_ENABLE_RENDERER_OPENGL45 | TCOB_ENABLE_RENDERER_OPENGLES30 
- sqlite (database) | TCOB_ENABLE_ADDON_DATA_SQLITE
- litehtml (html rendering) | TCOB_ENABLE_ADDON_GFX_LITEHTML
