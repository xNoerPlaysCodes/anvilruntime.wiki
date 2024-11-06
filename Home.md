# AnvilRuntime
<center><img src="https://raw.githubusercontent.com/xNoerPlaysCodes/anvilruntime/refs/heads/master/anvilge.nobg.png"></img></center>
<center>Library for Making Games in C++ <b>Easy Fast & Free</b></center>

Welcome to the wiki! Feel free to edit and contribute!

# Index
- <a href="https://github.com/xNoerPlaysCodes/anvilruntime/wiki#code-documentation">Code Documentation</a>

# Code Documentation
## Namespaces
```
anvil::*
contains most things

anvil::io::*
contains io-related structs and functions

anvil::ecs::*
an implementation of anvil's custom ecs system
```

## Type Aliases
<i>Contained in </i>`anvil::*`<i> namespace only</i>
```
rgba_color    =       vec4<uint8_t>
rgb_color     =       vec3<uint8_t>;

vec2i_t       =       vec2<int32_t>;
vec2f_t       =       vec2<float>;
vec2d_t       =       vec2<double>;

vec3i_t       =       vec3<int32_t>;
vec3f_t       =       vec3<float>;
vec3d_t       =       vec3<double>;

ldouble_t     =       long double;

ibounding_box =       int_bounding_box;
bounding_box  =       float_bounding_box;
```

## Classes / Structs

- `anvil::*`
    - `struct vec2<T>`
    - `struct vec3<T>`
    - `struct vec4<T>`
    - `struct int_bounding_box`
    - `struct float_bounding_box`
    - `class game`
        - `game()`
        - `game(std::string window_title, anvil::vec2i_t window_size)`
        - `void poll_events()`
        - `void create(bool window_should_be_fullscreen, bool window_should_be_resizable, int samples_for_msaa)`
        - `bool is_running()`
        - `std::string get_window_title()`
        - `anvil::vec2i_t get_window_size()`
        - `void register_on_close(std::function<void>()> the_listener_to_be_called_when_the_window_gets_closed)`
        - `~game() / void close()`
    - `class renderer_2d`
        - `renderer_2d(anvil::game *reference_to_game, int fps)`
        - `renderer_2d(anvil::game *reference_to_game)`
        - `void begin_frame()`
        - `void clear(anvil::rgba_color color_to_clear_background_with)`
        - `void draw_rect(anvil::vec2f_t position, anvil::vec2f_t size, anvil::rgba_color color, float rotation)`
        - `void draw_text(std::string text, anvil::font font, anvil::vec2f_t position, anvil::rgba_color color, float rotation)`
        - `void draw_circle(anvil::vec2f_t pos, float radius, anvil::rgba_color, int segments)`
        - `void draw_circle(anvil::vec2f_t pos, float radius, anvil::rgba_color) (only if anvilruntime-agl is used)`
        - `void wireframe(bool new_wireframe_state)`
        - `void end_frame()`
        - `void vsync(bool new_vsync_state)`
        - `void fps(int new_fps)`
        - `void run_shader(anvil::shader shader)`
        - `void draw_pixel(anvil::vec2f_t position, anvil::rgba_color color_of_the_pixel)`
        - `void draw_texture(anvil::texture texture, anvil::vec2f_t pos, anvil::vec2i_t size)`
        - `uint64_t get_frame_counter()`
        - `bool vsync()`
        - `int fps()`
        - `double deltatime()`
        - `int tri_count()`
        - `~renderer_2d() / void cleanup()`
    - `enum shader_type`
        - `::fragment`
        - `::vertex`
        - `::tesselation_control`
        - `::tesselation_evaluation`
        - `::geometry`
        - `::compute (only if anvilruntime-agl is used)`
    - `alright i will add some more later`