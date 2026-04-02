# 01 — Fundamentals

## How Shadertoy Works

Every pixel runs the same `mainImage` function in parallel. You don't control vertices or geometry — you answer one question per pixel: **what color should this be?**

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    // fragCoord: pixel position in screen pixels (0,0 is bottom-left)
    // iResolution: screen dimensions (vec3, z=1)
    // iTime: seconds since start (float)

    vec2 uv = fragCoord / iResolution.xy; // normalize to 0..1
    fragColor = vec4(uv, 0.0, 1.0);       // red=x, green=y
}
```

## Coordinate Systems

### Raw pixels (fragCoord)
- Bottom-left is (0,0)
- Top-right is (iResolution.x, iResolution.y)
- Rarely used directly

### Normalized 0..1 (uv)
```glsl
vec2 uv = fragCoord / iResolution.xy;
```
- Good for textures and simple gradients
- Not square — stretches with aspect ratio

### Centered + aspect-corrected (st) — USE THIS MOST
```glsl
vec2 uv = (fragCoord - 0.5 * iResolution.xy) / iResolution.y;
// Now: center is (0,0), range is approx -0.5..0.5
// x and y are equal scale (aspect corrected via .y)
```

### Pixel-center variant
```glsl
vec2 uv = (2.0 * fragCoord - iResolution.xy) / iResolution.y;
// Range: -1..1 vertically, wider horizontally
```

## Built-in Uniforms (Shadertoy)

| Uniform | Type | Description |
|---------|------|-------------|
| `iTime` | float | Elapsed seconds |
| `iResolution` | vec3 | Viewport size (x, y, 1) |
| `iMouse` | vec4 | Mouse: xy=pos, zw=click pos |
| `iFrame` | int | Frame count |
| `iChannel0..3` | sampler2D | Input textures/buffers |
| `iDate` | vec4 | year, month, day, seconds |

## Color Output

Always output a `vec4(r, g, b, a)` where each channel is 0..1.

```glsl
fragColor = vec4(1.0, 0.0, 0.0, 1.0); // solid red
fragColor = vec4(vec3(0.5), 1.0);       // 50% gray
fragColor = vec4(col, 1.0);             // vec3 col + alpha=1
```

## GLSL Types Quick Reference

```glsl
float x = 1.0;       // always use .0 for float literals
vec2  p = vec2(x, y);
vec3  c = vec3(r, g, b);
vec4  q = vec4(r, g, b, a);

// Swizzle — access components freely
vec3 col = c.rgb;
vec2 xy  = p.xy;
float r  = c.r; // same as c.x

// Construct from smaller
vec4 v = vec4(col, 1.0);
vec3 u = vec3(p, 0.0);
```

## Math You'll Use Constantly

```glsl
abs(x)          // |x|
sign(x)         // -1, 0, or 1
floor(x)        // round down
ceil(x)         // round up
fract(x)        // fractional part: x - floor(x)
mod(x, y)       // x modulo y
clamp(x, a, b)  // clamp x between a and b
mix(a, b, t)    // linear interpolation: a*(1-t) + b*t
step(edge, x)   // 0 if x<edge, 1 otherwise
smoothstep(a, b, x) // smooth 0..1 between a and b
length(v)       // vector magnitude
normalize(v)    // unit vector
dot(a, b)       // dot product
cross(a, b)     // cross product (vec3 only)
min(a, b)       // component-wise or scalar min
max(a, b)       // component-wise or scalar max
pow(x, e)       // x^e
sqrt(x)         // square root
sin(x), cos(x), tan(x)  // trig (radians)
atan(y, x)      // angle from origin to (x,y)
```

## First Shader — Color Gradient

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 uv = fragCoord / iResolution.xy;
    vec3 col = vec3(uv.x, uv.y, sin(iTime) * 0.5 + 0.5);
    fragColor = vec4(col, 1.0);
}
```

## First Shader — Centered Circle

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 uv = (fragCoord - 0.5 * iResolution.xy) / iResolution.y;

    float d = length(uv) - 0.3;          // distance to circle edge
    float c = smoothstep(0.005, -0.005, d); // anti-aliased fill

    fragColor = vec4(vec3(c), 1.0);
}
```
