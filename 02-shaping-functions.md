# 02 — Shaping Functions

The entire art of shaders is bending values. Everything visual — edges, gradients, glows, pulses — is a shaped number between 0 and 1.

## The Core Idea

You have a value (UV coordinate, distance, time). You run it through a math function. The output drives color, opacity, or position. That's it.

## smoothstep — the workhorse

```glsl
float s = smoothstep(edge0, edge1, x);
// Returns 0 when x <= edge0
// Returns 1 when x >= edge1
// Smooth cubic interpolation between

// Anti-aliased edge (line at y=0.5)
float edge = smoothstep(0.49, 0.51, uv.y);

// Inverted: fill below the line
float fill = 1.0 - smoothstep(0.49, 0.51, uv.y);

// Thin band (line drawn at value 0.5)
float line = smoothstep(0.52, 0.50, uv.y) - smoothstep(0.50, 0.48, uv.y);
```

## step — hard edges

```glsl
float s = step(0.5, uv.x); // 0 left of center, 1 right of center
// Use smoothstep instead for anti-aliasing
```

## sin / cos — oscillation

```glsl
// Basic oscillation: moves between -1 and 1
float wave = sin(uv.x * 10.0 + iTime * 2.0);

// Remap to 0..1
float wave01 = sin(uv.x * 10.0) * 0.5 + 0.5;

// Pulse: sharp on-off from sin
float pulse = step(0.0, sin(uv.x * 20.0 + iTime));

// Bounce: abs creates bouncing feel
float bounce = abs(sin(iTime * 3.0));

// Smooth pulse with pow
float glow = pow(sin(iTime) * 0.5 + 0.5, 3.0);
```

## pow — contrast and curvature

```glsl
// Higher exponent = sharper falloff
float sharp = pow(uv.x, 5.0);   // dark, sharp rise at right
float gentle = pow(uv.x, 0.3);  // bright, fast rise at left

// Classic vignette
vec2 uv = fragCoord / iResolution.xy;
float vignette = uv.x * uv.y * (1.0 - uv.x) * (1.0 - uv.y);
vignette = pow(vignette * 16.0, 0.5);
```

## fract — tiling and repetition

```glsl
// Tile UV space 5x
vec2 tiled = fract(uv * 5.0);

// Oscillating sawtooth wave
float saw = fract(uv.x * 10.0);

// Square wave from fract
float square = step(0.5, fract(uv.x * 10.0));

// Tile and center each tile
vec2 id = floor(uv * 5.0);          // tile ID
vec2 st = fract(uv * 5.0) - 0.5;   // local coords, centered
```

## abs — symmetry and folds

```glsl
// Mirror around center
float sym = abs(uv.x - 0.5) * 2.0;

// Creates V-shape from linear ramp
float v = abs(sin(uv.x * 10.0));

// Fold space for fractal-like repetition
vec2 p = abs(uv) - 0.5; // reflect into first quadrant
```

## mix — blending

```glsl
// Linear blend between two colors
vec3 col = mix(vec3(1,0,0), vec3(0,0,1), uv.x); // red to blue

// Non-linear blend using shaped t
float t = pow(uv.x, 2.0);
vec3 col = mix(colorA, colorB, t);

// Blend two effects
vec3 result = mix(effect1, effect2, mask);
```

## clamp — safe ranges

```glsl
float safe = clamp(x, 0.0, 1.0);  // never goes out of 0..1
```

## Building Shaping Formulas

```glsl
// Smooth bump centered at 0.5
float bump = smoothstep(0.3, 0.5, uv.x) - smoothstep(0.5, 0.7, uv.x);

// Sharp peak
float peak = 1.0 - abs(uv.x - 0.5) * 2.0;
peak = max(peak, 0.0);

// Exponential falloff (glow-like)
float glow = exp(-length(uv) * 5.0);

// Soft circle
float d = length(uv - 0.5);
float circle = 1.0 - smoothstep(0.2, 0.22, d);

// Animated pulse ring
float ring = abs(length(uv - 0.5) - fract(iTime * 0.5) * 0.5);
ring = smoothstep(0.02, 0.0, ring);
```

## Combining: Signed Distance + Shaping

The power move: compute a distance, then shape it.

```glsl
float d = length(uv - 0.5);    // distance from center

// Filled circle
float fill   = step(d, 0.3);

// Soft circle (AA)
float soft   = smoothstep(0.31, 0.29, d);

// Glowing circle
float glow   = 0.01 / d;

// Ring
float ring   = smoothstep(0.01, 0.0, abs(d - 0.3));

// Pulsing ring
float pulse  = smoothstep(0.01, 0.0, abs(d - fract(iTime) * 0.5));
```

## Reference: Golan Levin Shaping Functions

Parabola, exponential, power curves, gain, bias:
- https://www.flong.com/archive/texts/code/shapers_poly/
- https://www.flong.com/archive/texts/code/shapers_exp/
