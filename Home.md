# AnvilRuntime
<img src="https://raw.githubusercontent.com/xNoerPlaysCodes/anvilruntime/refs/heads/master/anvilge.nobg.png"></img><br>
Library for Making Games in C++ <b>Easy Fast & Free</b>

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
rgb_color     =       vec3<uint8_t>

vec2i_t       =       vec2<int32_t>
vec2f_t       =       vec2<float>
vec2d_t       =       vec2<double>

vec3i_t       =       vec3<int32_t>
vec3f_t       =       vec3<float>
vec3d_t       =       vec3<double>

ldouble_t     =       long double

ibounding_box =       int_bounding_box
bounding_box  =       float_bounding_box
```
<i>Contained in </i>`anvil::io::*`<i> namespace only</i>
```
key_listener_t        = std::function<void(const key_event &)>
mouse_listener_t      = std::function<void(const mouse_event &)>
mouse_move_listener_t = std::function<void(const mouse_move_event &)>
```

## Classes / Structs

- `anvil::*`
    - `struct vec2<T>`
        - `member: T x`
        - `member: T y`
    - `struct vec3<T>`
        - `member: T x`
        - `member: T y`
        - `member: T z`
    - `struct vec4<T>`
        - `member: T x`
        - `member: T y`
        - `member: T z`
        - `member: T a`
    - `struct int_bounding_box`
        - `bool intersects(int_bounding_box &other)`
    - `struct float_bounding_box`
        - `bool intersects (float_bounding_box &other)`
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
    - `class shader`
        - `shader(std::string glsl_code, anvil::shader_type type_of_shader)`
    - `class sprite`
        - `sprite(std::string filename)`
        - `void save_to_file(std::string file) const`
        - `void resize(anvil::vec2i_t new_size)`
        - `void crop(anvil::vec2i_t origin_pos_from_top_left, anvil::vec2i_t extend)`
        - `void fliph()`
        - `void flipv()`
        - `std::shared_ptr<anvil::texture> convert_to_texture()`
    - `class font`
        - `font(std::string filepath, int font_size)`
    - `class texture`
        - `none`
    - `class audio_context`
        - `audio_context() (nop)`
    - `class audio`
        - `audio(std::string path)`
        - `void play()`
        - `~audio() / void cleanup()`
    - `class asset_manager`
        - `asset_manager()`
        - `asset_manager(std::chrono::seconds timeout)`
        - `std::shared_ptr<audio> get_audio(int id)`
        - `std::shared_ptr<texture> get_texture(int id)`
        - `std::shared_ptr<font> get_font(int id)`
        - `std::shared_ptr<shader> get_shader(int id)`
        - `int add_audio(std::shared_ptr<audio>)`
        - `int add_texture(std::shared_ptr<texture>)`
        - `int add_font(std::shared_ptr<font>)`
        - `int add_shader(std::shared_ptr<shader>)`
        - `void init_audio_context()`
        - `~asset_manager() / void cleanup()`
- `anvil::io::*`
    - `enum keyboard_key`
        - `...`
    - `enum mouse_button`
        - `...`
    - `enum modifier`
        - `shift`
        - `control`
        - `alt`
        - `super`
        - `caps_lock`
        - `num_lock`
    - `enum action`
        - `press`
        - `repeat`
        - `release`
    - `struct key_event`
        - `member: keyboard_key key`
        - `member: io::action action`
        - `member: std::vector<modifier> modifiers`
        - `member: int scancode`
    - `struct mouse_event`
        - `member: mouse_button button`
        - `member: io::action action`
        - `member: std::vector<modifier> modifiers`
    - `struct mouse_move_event`
        - `anvil::vec2d_t position`
- `anvil::ecs::*`
    - `struct position2d<T>`
        - `virtual anvil::vec2<T> get_position() const`
        - `virtual void set_position(anvil::vec2<T>)`
        - `virtual ~position2d() = default`
    - `struct position3d<T>`
        - `virtual anvil::vec3<T> get_position() const`
        - `virtual void set_position(anvil::vec3<T>)`
        - `virtual ~position3d() = default`
    - `struct health<T>`
        - `virtual T get_health() const`
        - `virtual set_health(T)`
        - `virtual ~health() = default`
    - `struct durability<T>`
        - `virtual T get_durability() const`
        - `virtual void set_durability(T)`
        - `virtual ~durability() = default`

## Functions
- `anvil::*`
    - `none`
- `anvil::io::*`
    - `void add_listener(std::function<void(const key_event &)>)`
    - `void add_listener(std::function<void(const mouse_event &)>)`
    - `void add_listener(std::function<void(const mouse_move_event &)>)`
    - `bool is_down(keyboard_key key)`
- `anvil::ecs::*`
    - `none`