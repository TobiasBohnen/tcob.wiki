# **Assets**

- [**Assets**](#assets)
  - [**audio**](#audio)
    - [**sound**](#sound)
    - [**sound\_font**](#sound_font)
    - [**stream**](#stream)
  - [**gfx**](#gfx)
    - [**cursor**](#cursor)
    - [**font**](#font)
    - [**frame\_animation**](#frame_animation)
    - [**material**](#material)
    - [**shader**](#shader)
    - [**texture**](#texture)

## **audio**

### **sound**

- sound.[name]
  - source = [file]

### **sound_font**

- sound_font.[name]
  - source = [file]

### **stream**

- stream.[name]
  - source = [file]

## **gfx**

### **cursor**

- cursor.[name]
  - material = [material::name]
  - modes = { [texture::regions::name] = { hotspot = [point_i] } }

### **font**

- font_family.[name]
  - fonts = { [file] = { is_italic = [bool], weight = [font:weight] } }

- truetype_font.[name]
  - source = [file]
  - size = [int]
  - is_default = [bool]

- raster_font.[name]
  - source = [file]
  - texture_folder = [folder]
  - is_default = [bool]

### **frame_animation**

- animation.[name]
  - frames = { [texture::regions::names] }
  - duration = [int]
  - playback_mode = [animation_playback_mode]

### **material**

- material.[name]
  - texture = [texture::name]
  - shader = [shader::name]
  - blend_func = { source = [blend_func], destination = [blend_func] }
  - separate_blend_func = { source_alpha = [blend_func], source_color = [blend_func], destination_alpha = [blend_func] , destination_color = [blend_func] }
  - blend_equation = [blend_equation]
  - point_size = [float]

### **shader**

- shader.[name]
  - fragment = [file]
  - vertex = [file]
  - uniforms = { name = { type = [uniform::type], value = [uniform::value] }}

### **texture**

- texture.[name]
  - source = { [files|folders|patterns] }
  - size = [size_u]
  - xy_regions = { [name] = { level, height_in_px, width_in_px, left_in_px, top_in_px }  }
  - uv_regions = { [name] = { level, rel_height, rel_width, rel_left, rel_top }  }
  - filtering = [texture::filtering]
  - wrapping = [texture::wrapping]

- animated_texture.[name]
  - source = [file]
  - filtering = [texture::filtering]
  - wrapping = [texture::wrapping]
