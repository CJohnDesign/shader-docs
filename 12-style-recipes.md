# 12 — Style Recipes

Copy-paste effects for building a repeatable visual signature.

---

## Glow / Bloom

```glsl
// Glow proportional to distance (brighter = closer)
float glow(float d, float intensity) {
    return intensity / (abs(d) + 0.001);
}

// Multi-color glow layers
vec3 col = vec3(0.0);
col += vec3(1.0, 0.4, 0.1) * glow(d, 0.002);  // warm core
col += vec3(0.3, 0.1, 0.8) * glow(d, 0.008);  // cool halo
col += vec3(0.1, 0.0, 0.3) * glow(d, 0.02);   // outer fog

// Layered smooth falloff
float g1 = exp(-abs(d) * 30.0);   // tight core
float g2 = exp(-abs(d) * 8.0);    // mid glow
float g3 = exp(-abs(d) * 2.0);    // outer haze
vec3 col = vec3(1.0,0.9,0.5)*g1 + vec3(0.8,0.2,0.1)*g2 + vec3(0.1,0.0,0.2)*g3;
```

## Neon Lines

```glsl
// Neon outline from SDF distance
float neon(float d, vec3 color, float width) {
    float core  = smoothstep(width*0.5, 0.0, abs(d));
    float glow1 = exp(-abs(d) / (width * 2.0));
    float glow2 = exp(-abs(d) / (width * 6.0));
    return dot(color * core + color * glow1 * 0.5 + color * glow2 * 0.2, vec3(1));
}

// Usage on a circle SDF
float d = abs(length(uv) - 0.3);
vec3 col = vec3(0.0);
col += vec3(0.0, 1.0, 0.8) * (0.002 / (d + 0.001));
col += vec3(0.0, 0.3, 0.5) * (0.008 / (d + 0.001));
```

## Film Grain

```glsl
float grain(vec2 uv, float time, float strength) {
    float noise = fract(sin(dot(uv*1000.0 + time, vec2(127.1,311.7))) * 43758.5453);
    return (noise - 0.5) * strength;
}

// Apply at end of pipeline
col += grain(uv, iTime, 0.05);
col = clamp(col, 0.0, 1.0);
```

## Vignette

```glsl
float vignette(vec2 uv, float strength, float smoothness) {
    uv = uv * (1.0 - uv.yx);
    float v = uv.x * uv.y * 16.0;
    return pow(v, strength);
}

// Apply
col *= vignette(fragCoord/iResolution.xy, 0.5, 0.5);
```

## Chromatic Aberration

```glsl
// Split R, G, B channels slightly
vec3 chromAberration(sampler2D tex, vec2 uv, float strength) {
    vec2 offset = (uv - 0.5) * strength;
    float r = texture(tex, uv - offset).r;
    float g = texture(tex, uv).g;
    float b = texture(tex, uv + offset).b;
    return vec3(r, g, b);
}

// Or simulate without a texture
vec3 col = vec3(
    sampleScene(uv + vec2(0.002, 0.0)),
    sampleScene(uv),
    sampleScene(uv - vec2(0.002, 0.0))
);
```

## Scanlines (CRT look)

```glsl
float scanline(vec2 uv, float density, float strength) {
    float line = sin(uv.y * iResolution.y * density) * 0.5 + 0.5;
    return 1.0 - line * strength;
}

col *= scanline(uv, 1.0, 0.15);
```

## Cel Shading / Quantized Color

```glsl
// Posterize: snap colors to N steps
vec3 posterize(vec3 col, float steps) {
    return floor(col * steps) / steps;
}

// Quantize luminance (toon shading)
float lum = dot(col, vec3(0.299,0.587,0.114));
float toon = floor(lum * 4.0) / 4.0;   // 4 tones
col = col * (toon / max(lum, 0.001));
```

## Dithering (ordered)

```glsl
// Bayer 4x4 matrix dither
float bayer4(vec2 pos) {
    const float bayer[16] = float[](
         0.0/16.0,  8.0/16.0,  2.0/16.0, 10.0/16.0,
        12.0/16.0,  4.0/16.0, 14.0/16.0,  6.0/16.0,
         3.0/16.0, 11.0/16.0,  1.0/16.0,  9.0/16.0,
        15.0/16.0,  7.0/16.0, 13.0/16.0,  5.0/16.0
    );
    int x = int(mod(pos.x, 4.0));
    int y = int(mod(pos.y, 4.0));
    return bayer[y*4+x];
}

// Apply to reduce bit depth
float threshold = bayer4(fragCoord.xy);
col = floor(col * 8.0 + threshold) / 8.0; // 8 levels per channel
```

## Old Film / Analog Texture

```glsl
vec3 oldFilm(vec3 col, vec2 uv) {
    // Desaturate slightly
    float lum = dot(col, vec3(0.299,0.587,0.114));
    col = mix(col, vec3(lum), 0.3);

    // Warm tint
    col *= vec3(1.1, 1.0, 0.85);

    // Grain
    col += (fract(sin(dot(uv*800.0 + iTime, vec2(127.1,311.7))) * 43758.5) - 0.5) * 0.06;

    // Vignette
    vec2 v = uv * (1.0 - uv.yx);
    col *= pow(v.x*v.y*16.0, 0.4);

    return clamp(col, 0.0, 1.0);
}
```

## Fog / Depth

```glsl
// Exponential fog
vec3 applyFog(vec3 col, float dist, vec3 fogColor, float density) {
    float fogAmount = 1.0 - exp(-dist * density);
    return mix(col, fogColor, fogAmount);
}

// Usage in ray marcher
col = applyFog(col, t, vec3(0.5,0.6,0.7), 0.05);
```

## Haze / Heat Distortion

```glsl
vec2 heatWarp(vec2 uv, float strength) {
    float noise = sin(uv.y * 20.0 + iTime * 3.0) * 0.5 + 0.5;
    noise *= sin(uv.x * 15.0 + iTime * 2.0) * 0.5 + 0.5;
    return uv + vec2(noise - 0.5, 0.0) * strength;
}
```

## Bloom (multi-pass emulation in single pass)

```glsl
// Fake bloom: sample scene at multiple offsets and average
float bloom(vec2 uv) {
    float sum = 0.0;
    float radius = 0.02;
    for (int i = 0; i < 8; i++) {
        float a = float(i) * 0.785398;
        sum += sampleBrightness(uv + vec2(cos(a), sin(a)) * radius);
    }
    return sum / 8.0;
}
```

## Post-Processing Stack (Full Pipeline)

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 uv = fragCoord / iResolution.xy;

    // 1. Base scene
    vec3 col = renderScene(uv);

    // 2. Tone map if HDR
    col = col / (col + 1.0); // Reinhard

    // 3. Color grade
    col = pow(col, vec3(0.95, 1.0, 1.05)); // slight cool shadows

    // 4. Film grain
    col += (fract(sin(dot(uv*iResolution.xy + iTime, vec2(127.1,311.7)))*43758.5) - 0.5) * 0.04;

    // 5. Vignette
    vec2 v = uv*(1.0-uv.yx); col *= pow(v.x*v.y*16.0, 0.4);

    // 6. Gamma
    col = pow(col, vec3(1.0/2.2));

    fragColor = vec4(col, 1.0);
}
```
