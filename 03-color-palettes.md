# 03 — Color Palettes

## The Cosine Palette (Inigo Quilez)

The single most useful color tool in shader work. One formula, infinite moods.

```glsl
vec3 palette(float t, vec3 a, vec3 b, vec3 c, vec3 d) {
    return a + b * cos(6.283185 * (c * t + d));
}
```

`t` is your index (0..1). `a/b/c/d` are vec3 parameters that control:
- `a` — brightness offset (base color center)
- `b` — amplitude (color swing range)
- `c` — frequency (how many color cycles per t=0..1)
- `d` — phase (hue shift — where the cycle starts)

### Preset Palettes

```glsl
// Rainbow
palette(t, vec3(0.5,0.5,0.5), vec3(0.5,0.5,0.5), vec3(1.0,1.0,1.0), vec3(0.0,0.33,0.67))

// Warm sunset
palette(t, vec3(0.5,0.5,0.5), vec3(0.5,0.5,0.5), vec3(1.0,1.0,1.0), vec3(0.0,0.10,0.20))

// Neon cyan/magenta
palette(t, vec3(0.5,0.5,0.5), vec3(0.5,0.5,0.5), vec3(1.0,1.0,0.5), vec3(0.80,0.90,0.30))

// Blue/green ocean
palette(t, vec3(0.5,0.5,0.5), vec3(0.5,0.5,0.5), vec3(1.0,0.7,0.4), vec3(0.0,0.15,0.20))

// Fire
palette(t, vec3(0.8,0.5,0.4), vec3(0.2,0.4,0.2), vec3(2.0,1.0,1.0), vec3(0.0,0.25,0.25))
```

### Using It

```glsl
// Colorize a distance field
float d = length(uv);
vec3 col = palette(d * 3.0 + iTime * 0.5,
    vec3(0.5), vec3(0.5), vec3(1.0), vec3(0.0, 0.33, 0.67));

// Colorize fractal iterations
vec3 col = palette(float(i) / 20.0,
    vec3(0.5,0.5,0.5), vec3(0.5,0.5,0.5),
    vec3(2.0,1.0,1.0), vec3(0.5,0.2,0.25));
```

## HSV / HSL

```glsl
// HSV to RGB (from IQ)
vec3 hsv2rgb(vec3 c) {
    vec3 rgb = clamp(abs(mod(c.x*6.0+vec3(0.0,4.0,2.0),6.0)-3.0)-1.0, 0.0, 1.0);
    return c.z * mix(vec3(1.0), rgb, c.y);
}

// Usage: hue 0..1, saturation 0..1, value 0..1
vec3 col = hsv2rgb(vec3(iTime * 0.1, 0.8, 1.0)); // cycling hue
vec3 col = hsv2rgb(vec3(uv.x, 1.0, uv.y));        // hue gradient
```

## Color Mixing Strategies

### Additive (light/glow)
```glsl
vec3 col = vec3(0.0);
col += redThing  * vec3(1.0, 0.0, 0.0);
col += blueThing * vec3(0.0, 0.0, 1.0);
// Overlap becomes magenta — physically correct for light
```

### Multiply (shadows/masking)
```glsl
vec3 col = baseColor * mask; // mask=0 is black, mask=1 is full color
```

### Screen blend (layering glows)
```glsl
vec3 screen(vec3 a, vec3 b) {
    return 1.0 - (1.0 - a) * (1.0 - b);
}
```

### Overlay
```glsl
vec3 overlay(vec3 base, vec3 blend) {
    return mix(
        2.0 * base * blend,
        1.0 - 2.0 * (1.0 - base) * (1.0 - blend),
        step(0.5, base)
    );
}
```

## Gamma Correction

Monitors display in gamma ~2.2. Work in linear space, convert at output.

```glsl
// Gamma correct output (linear -> display)
fragColor = vec4(pow(col, vec3(1.0/2.2)), 1.0);

// Or approximate
fragColor = vec4(sqrt(col), 1.0);

// Undo gamma on input texture
vec3 linearColor = pow(texture(iChannel0, uv).rgb, vec3(2.2));
```

## Tone Mapping (for HDR values > 1)

```glsl
// Reinhard
vec3 tonemap(vec3 col) {
    return col / (col + vec3(1.0));
}

// ACES (film-like)
vec3 aces(vec3 x) {
    float a = 2.51, b = 0.03, c = 2.43, d = 0.59, e = 0.14;
    return clamp((x*(a*x+b))/(x*(c*x+d)+e), 0.0, 1.0);
}
```

## Useful Color Constants

```glsl
// Luminance weights (perceptual)
const vec3 LUMA = vec3(0.299, 0.587, 0.114);
float luminance = dot(col, LUMA);

// Desaturate
vec3 gray = vec3(luminance);
vec3 desaturated = mix(gray, col, 0.5); // 50% saturated
```

## Full Example — Palette + Distance Field

```glsl
vec3 palette(float t, vec3 a, vec3 b, vec3 c, vec3 d) {
    return a + b * cos(6.283185 * (c * t + d));
}

void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 uv = (fragCoord - 0.5 * iResolution.xy) / iResolution.y;

    float d = length(uv);

    // Rings from distance
    d = fract(d * 5.0 - iTime * 0.3);

    // Colorize
    vec3 col = palette(d,
        vec3(0.5,0.5,0.5), vec3(0.5,0.5,0.5),
        vec3(1.0,1.0,1.0), vec3(0.0,0.33,0.67));

    fragColor = vec4(col, 1.0);
}
```
