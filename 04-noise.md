# 04 — Noise

## Why Noise?

`sin()` is periodic and predictable. Noise is pseudo-random but smooth. It's the foundation for organic textures, clouds, terrain, fire, and anything that shouldn't look machine-made.

## Hash Functions (Pseudo-Random)

A hash takes a value, scrambles it, returns something that looks random. It's deterministic — same input always gives same output.

```glsl
// 1D hash -> float
float hash(float n) {
    return fract(sin(n) * 43758.5453123);
}

// 2D hash -> float
float hash(vec2 p) {
    return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453);
}

// 2D hash -> vec2
vec2 hash2(vec2 p) {
    p = vec2(dot(p, vec2(127.1, 311.7)),
             dot(p, vec2(269.5, 183.3)));
    return fract(sin(p) * 43758.5453);
}
```

## Value Noise (1D)

Interpolate random values at integer positions.

```glsl
float vnoise1D(float x) {
    float i = floor(x);
    float f = fract(x);
    float u = f * f * (3.0 - 2.0 * f); // smooth cubic
    return mix(hash(i), hash(i + 1.0), u);
}
```

## Value Noise (2D)

Interpolate random values at the four corners of each grid cell.

```glsl
float vnoise(vec2 p) {
    vec2 i = floor(p);
    vec2 f = fract(p);

    // Cubic smoothing
    vec2 u = f * f * (3.0 - 2.0 * f);

    float a = hash(i + vec2(0,0));
    float b = hash(i + vec2(1,0));
    float c = hash(i + vec2(0,1));
    float d = hash(i + vec2(1,1));

    return mix(mix(a, b, u.x),
               mix(c, d, u.x), u.y);
}
```

## Gradient Noise (Perlin-style)

Smoother than value noise. Interpolates random gradients instead of values.

```glsl
// 2D gradient noise
float gnoise(vec2 p) {
    vec2 i = floor(p);
    vec2 f = fract(p);
    vec2 u = f * f * (3.0 - 2.0 * f);

    float a = dot(hash2(i + vec2(0,0)) * 2.0 - 1.0, f - vec2(0,0));
    float b = dot(hash2(i + vec2(1,0)) * 2.0 - 1.0, f - vec2(1,0));
    float c = dot(hash2(i + vec2(0,1)) * 2.0 - 1.0, f - vec2(0,1));
    float d = dot(hash2(i + vec2(1,1)) * 2.0 - 1.0, f - vec2(1,1));

    return mix(mix(a, b, u.x), mix(c, d, u.x), u.y) * 0.5 + 0.5;
}
```

## Voronoi / Cellular Noise

Divide space into cells, return distance to nearest cell point. Creates organic cell-like patterns.

```glsl
float voronoi(vec2 p) {
    vec2 i = floor(p);
    vec2 f = fract(p);
    float minDist = 1.0;

    for (int y = -1; y <= 1; y++) {
        for (int x = -1; x <= 1; x++) {
            vec2 neighbor = vec2(float(x), float(y));
            vec2 point = hash2(i + neighbor); // random point in cell
            point = 0.5 + 0.5 * sin(iTime + 6.2831 * point); // animate
            vec2 diff = neighbor + point - f;
            minDist = min(minDist, length(diff));
        }
    }
    return minDist;
}
```

## Curl Noise (Divergence-Free)

Derives a 2D vector field from noise that has no divergence. Particles follow it without clumping.

```glsl
vec2 curlNoise(vec2 p) {
    const float e = 0.01;
    float n1 = vnoise(vec2(p.x, p.y + e));
    float n2 = vnoise(vec2(p.x, p.y - e));
    float n3 = vnoise(vec2(p.x + e, p.y));
    float n4 = vnoise(vec2(p.x - e, p.y));
    float dNdy = (n1 - n2) / (2.0 * e);
    float dNdx = (n3 - n4) / (2.0 * e);
    return vec2(dNdy, -dNdx); // perpendicular to gradient
}
```

## Using Noise

```glsl
// Textured surface
float n = vnoise(uv * 8.0);
vec3 col = mix(vec3(0.2,0.1,0.05), vec3(0.9,0.8,0.6), n); // wood-like

// Distort UV
vec2 distorted = uv + vnoise(uv * 3.0) * 0.1;

// Animate
float n = vnoise(uv * 4.0 + vec2(iTime * 0.3, 0.0));

// Threshold for texture/mask
float mask = step(0.6, vnoise(uv * 10.0));

// Soft threshold
float mask = smoothstep(0.4, 0.6, vnoise(uv * 10.0));
```

## Noise Cheat Sheet

| Type | Look | Use |
|------|------|-----|
| Value noise | Blocky smooth blobs | Quick texture, good base |
| Gradient noise | Smoother, rounder | Better organic feel |
| FBM (see 05) | Fractal detail, clouds | Terrain, clouds, fire |
| Voronoi | Cell pattern | Skin, scales, cracked earth |
| Curl | Flowing streams | Smoke, fluid, particles |
| Domain warped (see 06) | Complex turbulence | Most expressive |
