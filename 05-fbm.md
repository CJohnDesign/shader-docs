# 05 — Fractal Brownian Motion (fBM)

## The Concept

Stack noise at multiple scales. Each layer (octave) adds finer detail at higher frequency and lower amplitude. The result looks natural because real-world textures (clouds, terrain, fire) have exactly this self-similar structure.

```
final = noise(p)           * 1.0    (scale 1, loud)
      + noise(p * 2.0)     * 0.5    (scale 2, quieter)
      + noise(p * 4.0)     * 0.25   (scale 4, quieter still)
      + noise(p * 8.0)     * 0.125
      ...
```

## Core fBM Implementation

```glsl
float hash(vec2 p) {
    return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453);
}

float noise(vec2 p) {
    vec2 i = floor(p);
    vec2 f = fract(p);
    vec2 u = f * f * (3.0 - 2.0 * f);
    return mix(
        mix(hash(i+vec2(0,0)), hash(i+vec2(1,0)), u.x),
        mix(hash(i+vec2(0,1)), hash(i+vec2(1,1)), u.x),
        u.y
    );
}

#define OCTAVES 6

float fbm(vec2 p) {
    float value = 0.0;
    float amplitude = 0.5;
    float frequency = 1.0;

    for (int i = 0; i < OCTAVES; i++) {
        value     += amplitude * noise(p * frequency);
        frequency *= 2.0;   // lacunarity: frequency multiplier
        amplitude *= 0.5;   // gain: amplitude falloff
    }
    return value;
}
```

## Parameters and Their Effect

| Parameter | Default | Effect |
|-----------|---------|--------|
| `OCTAVES` | 6 | More = more detail. Above 8 has diminishing returns |
| `lacunarity` | 2.0 | How fast frequency grows. 2.0 = classic. Higher = more jagged |
| `gain` | 0.5 | How fast amplitude shrinks. Lower = smoother, Higher = more detail |

```glsl
// Turbulent (gain > 0.5 = rougher)
float fbm(vec2 p) {
    float v = 0.0, a = 0.5;
    for (int i = 0; i < 6; i++) {
        v += a * noise(p);
        p *= 2.1;    // lacunarity slightly above 2
        a *= 0.6;    // gain higher = rougher
    }
    return v;
}
```

## Variants

### Turbulence (abs — sharp creases)
```glsl
float turbulence(vec2 p) {
    float v = 0.0, a = 0.5;
    for (int i = 0; i < 6; i++) {
        v += a * abs(noise(p) * 2.0 - 1.0); // signed noise with abs
        p *= 2.0; a *= 0.5;
    }
    return v;
}
// Creates sharp valleys — fire, lightning, jagged terrain
```

### Ridge Noise (inverted turbulence)
```glsl
float ridged(vec2 p) {
    float v = 0.0, a = 0.5;
    for (int i = 0; i < 6; i++) {
        float n = noise(p) * 2.0 - 1.0;
        n = abs(n);       // creases
        n = 1.0 - n;      // invert: creases become ridges
        n = n * n;        // sharpen
        v += a * n;
        p *= 2.0; a *= 0.5;
    }
    return v;
}
// Creates sharp mountain ridges
```

### Animated fBM
```glsl
float fbm(vec2 p) {
    float v = 0.0, a = 0.5;
    for (int i = 0; i < 6; i++) {
        v += a * noise(p + vec2(iTime * 0.1, 0.0)); // drift in X
        p *= 2.0; a *= 0.5;
    }
    return v;
}
```

## fBM as Texture

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 uv = fragCoord / iResolution.xy;
    float f = fbm(uv * 4.0);

    // Marble
    vec3 col = mix(vec3(0.9,0.9,0.85), vec3(0.1,0.1,0.2),
                   smoothstep(0.3, 0.7, f));

    // Fire gradient
    vec3 col = mix(vec3(0,0,0), vec3(1,0.3,0),
                   smoothstep(0.0, 0.5, f));
    col = mix(col, vec3(1,1,0),
                   smoothstep(0.5, 0.8, f));

    fragColor = vec4(col, 1.0);
}
```

## fBM as Displacement

```glsl
// Distort a shape with fBM
float d = length(uv) - 0.3;           // base circle
d += fbm(uv * 3.0 + iTime) * 0.1;    // add fBM displacement
float c = smoothstep(0.005, 0.0, d);
```

## Performance Tips

- Each octave doubles the cost. 6 octaves is standard. 8 is max for real-time.
- Use `#define OCTAVES 6` so the loop unrolls on GPU (GLSL requirement for const loops).
- Lower octave count at distance (LOD) if rendering terrain.
