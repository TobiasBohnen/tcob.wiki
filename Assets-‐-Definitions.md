# Assets

## audio

### music

- music.[name] = file

- music.[name]
  - source = [file]
  
### sound

- sound.[name] = file

- sound.[name]
  - source = [file]

### audio_buffer

- audio_buffer.[name] = file

- audio_buffer.[name]
  - source = [file]

### sound_font

- sound_font.[name] = file

- sound_font.[name]
  - source = [file]

## gfx

### cursor

- cursor.[name]
  - material = [material::name]
  - modes = { [texture::regions::name] = { hotspot = [point_i] } }

### font

- font_family.[name] = file

- font_family.[name]
  - source = [ttf base name]

- font.[name]
  - source = [file]
  - size = [int]

### sprite_animation

- sprite_animation.[name]
  - frames = [{ name = [texture::regions::names], duration = [int] }]

### material

- material.[name]
  - texture = [texture::name]
  - shader = [shader::name]
  - blend_func = { source = [blend_func], destination = [blend_func] }
  - separate_blend_func = { src_alpha = [blend_func], src_color = [blend_func], dst_alpha = [blend_func], dst_color = [blend_func] }
  - blend_equation = [blend_equation]
  - color = [color]
  - stencil_func = [stencil_func]
  - stencil_op = [stencil_op]
  - stencil_ref = [int]
  - passes = [ { ... } ]

### shader

- shader.[name]
  - fragment = [file]
  - vertex = [file]

### texture

- texture.[name] = file

- texture.[name]
  - source = file | [files|folders|patterns]
  - size = [size_u]
  - xy_regions = { [name] = { level = [u32], rect = { left_in_px, top_in_px, height_in_px, width_in_px } }  }
  - uv_regions = { [name] = { level = [u32], rect = { rel_left, rel_top, rel_height, rel_width } }  }
  - filtering = [texture::filtering]
  - wrapping = [texture::wrapping]

- animated_texture.[name] = file

- animated_texture.[name]
  - source = [file]
  - filtering = [texture::filtering]
  - wrapping = [texture::wrapping]
