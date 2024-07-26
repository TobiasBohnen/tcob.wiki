# core:
- assets::library // TODO: remove
- input::system
- logger 
- command_queue // TODO: remove
- semaphore // TODO: remove

# audio:
- audio::system

# gfx:
- gfx::render_system

# data:
- data::config_file // TODO: remove

# app:
- platform

# factories:
- assets::loader_manager::factory
- data::config::text_reader::factory
- data::config::text_writer::factory
- data::config::binary_reader::factory
- data::config::binary_writer::factory
- gfx::image_decoder::factory
- gfx::image_encoder::factory
- gfx::animated_image_decoder::factory
- gfx::animated_image_encoder::factory
- audio::decoder::factory
- audio::encoder::factory
- gfx::raster_font::loader::factory
- gfx::render_system::factory
  