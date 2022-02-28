**In testing stage right now**

Since the [callback](https://abyz.me.uk/rpi/pigpio/pdif2.html#callback) and [callback_ex](https://abyz.me.uk/rpi/pigpio/pdif2.html#callback_ex) functions require functions to call when the specified event occurs, the user must convert the desired function to a C function (`f::Ptr{Nothing}`) before passing to `callback`/`callback_ex`

## `callback`

In C the `callback` function is defined as
```c
int callback(int pi, unsigned user_gpio, unsigned edge, CBFunc_t f);
```
and `CBFunc_t` is defined as
```c
typedef void (*CBFunc_t)(int pi, unsigned user_gpio, unsigned level, uint32_t tick);
```
Therefore, the function `f` must be defined in Julia as
```julia
function f(p::Int32, user_gpio::Int32, level::UInt32, tick::UInt32)
    # Whatever you want your function to do
    return nothing # Must have this line! Must return type Cvoid
end
```
Then the function must be converted to a c function
```julia
f_c = @cfunction(f, Cvoid, (Int32, UInt32, UInt32))
```
and in turn `f_c` is last argument passed to the `callback` function.

#### Example

An example of using `callback` would be to toggle the led when pressing a button.
```julia
p = pigpio_start()
led = 4
btn = 17
set_mode(p, led, PI_OUTPUT)
set_mode(p, btn, PI_INPUT)
set_pull_up_down(p, btn, PI_PUD_UP)

function toggle(p::Int32, gpio::UInt32, level::UInt32, tick::UInt32)
    if gpio_read(p, led) == HIGH
        gpio_write(p, led, LOW)
    else
        gpio_write(p, led, HIGH)
    end
    return nothing # Must return nothing, because return type is Cvoid
end

toggle_c = @cfunction(toggle, Cvoid, (Int32, UInt32, UInt32, UInt32))

cb = callback(p, btn, FALLING_EDGE, toggle_c)
```

## `callback_ex`


In C the `callback_ex` function is defined as
```c
int callback_ex(int pi, unsigned user_gpio, unsigned edge, CBFuncEx_t f, void *userdata);
```
and `CBFuncEx_t` is defined as
```c
typedef void (*CBFuncEx_t)(int pi, unsigned user_gpio, unsigned level, uint32_t tick, void * userdata);
```
It is common to define the `userdata` as a `struct` in C, and can function in the same way in Julia
```julia
mutable struct Params # Must be mutable, since the callback_ex function may modify it
    # Your params here
end
```
Therefore, the function `f` must be defined in Julia as
```julia
function f(p::Int32, user_gpio::UInt32, level::UInt32, tick::UInt32, user_data::Params)
    # Whatever you want your function to do
    return nothing # Must have this line! Must return type Cvoid
end
```
Then the function must be converted to a c function
```julia
f_c = @cfunction(f, Cvoid, (Int32, UInt32, UInt32, UInt32, Ref{Params}))
```
and in turn `f_c` is last argument passed to the `callback` function. `Ref{Params}` is used here to serve as a pointer to the struct, and hence the data inside will be modifiable. If `Params` is used here, then the struct will not be modified.

#### Example
A great example of when the `callback_ex` function would be used would be a tally of how many times a button was pressed.
```julia
p = pigpio_start()
led = 4
btn = 17
set_mode(p, led, PI_OUTPUT)
set_mode(p, btn, PI_INPUT)
set_pull_up_down(p, btn, PI_PUD_UP)

mutable struct Tally
    count::Int32
end

function increment!(p::Int32, gpio::UInt32, level::UInt32, tick::UInt32, tally::Tally)
    tally.count += 1
    return nothing
end

increment!_c = @cfunction(increment!, Cvoid, (Int32, UInt32, UInt32, UInt32, Ref{Tally})

tally = Tally(0)

cb = callback_ex(p, btn, FALLING_EDGE, increment!_c, tally)
```
