# required

- physfs (file I/O)
- mojoal (audio)
- miniz (deflate)
- SDL2 (window, input, audio)
- utfcpp (utf-8)

# optional

## audio formats

- TinySoundFont, stb_vorbis (midi, soundfont)
- libxmp-lite (module files)
- dr_libs (flac, mp3, wav)
- libogg/libtheora/theoraplay (theora)
- libvorbis (vorbis)
- libopus/opusfile/libopusenc (opus)

## image formats

- QOI
- WebP

## truetype

- FreeType (ttf)

CMake option: TCOB_ENABLE_TTF_FREETYPE

- stb_truetype (ttf)

CMake option: TCOB_ENABLE_TTF_STBTT

- libschrift (ttf)

CMake option: TCOB_ENABLE_TTF_LIBSCHRIFT

## scripting

- Lua

CMake option: TCOB_ENABLE_ADDON_SCRIPTING_LUA

- Squirrel
  
CMake option: TCOB_ENABLE_ADDON_SCRIPTING_SQUIRREL

## physics

- box2d

CMake option: TCOB_ENABLE_ADDON_PHYSICS_BOX2D

- Chipmunk2D

CMake option: TCOB_ENABLE_ADDON_PHYSICS_CHIPMUNK2D

## other

- glad (OpenGL)

CMake option: TCOB_ENABLE_RENDERER_OPENGL45 and TCOB_ENABLE_RENDERER_OPENGLES30 

- sqlite (database)

CMake option: TCOB_ENABLE_ADDON_DATA_SQLITE

- litehtml (html rendering)

CMake option: TCOB_ENABLE_ADDON_GFX_LITEHTML
