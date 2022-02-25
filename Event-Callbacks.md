## `event_callback`

This function is defined in C as follows
```c
int event_callback(int pi, unsigned int event, evtCBFunc_t f);
```
Where `evtCBFunc_t` is defined as
```c
typedef void (*evtCBFunc_t)(int pi, unsigned event, uint32_t tick);
```

So the function `f` must defined as follows in Julia
```julia
function f(p::Int32, event::UInt32, tick::UInt32)
    # Whatever you want your function to do
    return nothing # Must have this line!
end

f_c = @cfunction(f, Cvoid, (Int32, UInt32, UInt32))
```