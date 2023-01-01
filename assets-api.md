# **Assets API**

- [**Assets API**](#assets-api)
  - [**tcob::audio**](#tcobaudio)
    - [**sound**](#sound)
    - [**sound\_font**](#sound_font)
    - [**stream**](#stream)
  - [**tcob::gfx**](#tcobgfx)
    - [**cursor**](#cursor)
    - [**font**](#font)
    - [**frame\_animation**](#frame_animation)
    - [**material**](#material)
    - [**shader**](#shader)
    - [**texture**](#texture)

## **tcob::audio**

### **sound**

- **types**
  - sound [name]
    - source [file]

- **helper functions**
  - make_sound_assets [folder]

### **sound_font**

- sound_font [name]
  - source [file]

### **stream**

- **types**
  - stream [name]
    - source [file]

- **helper functions**
  - make_stream_assets [folder]

## **tcob::gfx**

### **cursor**

- cursor [name]
  - material [material::name]
  - modes
    - { [texture::regions::name] = { hotspot = [point_i] } }

### **font**

- font_family [name]
  - fonts
    - { [file] = { is_italic = [bool], weight = [font:weight] } }

- truetype_font [name]
  - source [file]
  - size [int]
  - is_default

- raster_font [name]
  - source [file]
  - texture_folder [folder]
  - is_default

### **frame_animation**

- animation [name]
  - frames { [texture::regions::names] }
  - duration [int]
  - playback_mode [animation_playback_mode]

### **material**

- material [name]
  - texture [texture::name]
  - shader [shader::name]
  - blend_func
  - separate_blend_func
  - blend_equation
  - point_size
  - uniforms { name = { type = [uniform::type], value = [uniform::value] }}

### **shader**

- shader [name]
  - fragment [file]
  - vertex [file]

### **texture**

- **types**
  - texture [name]
    - source { [files|folders|patterns] }
    - size [size_u]
    - xy_regions
      - { [name] = { level, height_in_px, width_in_px, left_in_px, top_in_px }  }
    - uv_regions
      - { [name] = { level, rel_height, rel_width, rel_left, rel_top }  }
    - filtering [default:NearestNeighbor]
    - wrapping [default:Repeat]

  - animated_texture [name]
    - source [file]
    - filtering [default:NearestNeighbor]
    - wrapping [default:Repeat]

- **helper functions**
  - make_texture_assets [folder]
