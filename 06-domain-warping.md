# 06 — Domain Warping

## The Big Idea

Instead of sampling noise at position `p`, sample it at `p + noise(p)`.
You're warping the input coordinate before sampling. The result looks organic, turbulent, alive.

**This is the most powerful technique in procedural shader work.**

## Level 1 — Single Warp

```glsl
float pattern(vec2 p) {
    vec2 q = vec2(
        fbm(p + vec2(0.0, 0.0)),
        fbm(p + vec2(5.2, 1.3))
    );
    return fbm(p + 4.0 * q);
}
```

The magic: `5.2, 1.3` are arbitrary offsets so the two fbm calls aren't correlated. Change these numbers and you get a completely different look.

## Level 2 — Double Warp (Inigo Quilez's Classic)

```glsl
float pattern(vec2 p, out vec2 q, out vec2 r) {
    q.x = fbm(p + vec2(0.0, 0.0));
    q.y = fbm(p + vec2(5.2, 1.3));

    r.x = fbm(p + 4.0 * q + vec2(1.7, 9.2));
    r.y = fbm(p + 4.0 * q + vec2(8.3, 2.8));

    return fbm(p + 4.0 * r);
}
```

Then use `q` and `r` for coloring:
```glsl
vec2 q, r;
float f = pattern(uv * 3.0, q, r);

vec3 col = palette(f,
    vec3(0.5), vec3(0.5), vec3(1.0), vec3(0.0, 0.33, 0.67));

// Mix in q/r for richer coloring
col = mix(col, palette(length(q), ...), 0.5);
col = mix(col, vec3(1.0), r.x * 0.3);
```

Reference Shadertoy: https://www.shadertoy.com/view/lsl3RH

## Warp Strength

The `4.0` multiplier controls warp intensity. Dial it up or down.

```glsl
return fbm(p + 1.0 * q);   // subtle
return fbm(p + 4.0 * q);   // standard
return fbm(p + 8.0 * q);   // extreme, alien
```

## Warp with Time

```glsl
float pattern(vec2 p) {
    vec2 q = vec2(
        fbm(p + 0.1 * iTime + vec2(0.0, 0.0)),
        fbm(p + 0.1 * iTime + vec2(5.2, 1.3))
    );
    return fbm(p + 4.0 * q);
}
```

## Warp Other Things (not just noise)

You can warp any function — not just fBM.

```glsl
// Warp a circle
float d = length(uv + vec2(fbm(uv*3.0), fbm(uv*3.0 + 1.7)) * 0.3) - 0.3;

// Warp UV for texture distortion
vec2 warped = uv + vec2(
    fbm(uv * 2.0),
    fbm(uv * 2.0 + vec2(5.2, 1.3))
) * 0.2;
vec4 tex = texture(iChannel0, warped);

// Warp a grid pattern
vec2 wuv = uv + vec2(fbm(uv*4.0), fbm(uv*4.0+3.1)) * 0.15;
vec2 grid = fract(wuv * 8.0);
float lines = min(grid.x, grid.y);
```

## Identity Values — Your Signature

The offset values (`0.0, 0.0`, `5.2, 1.3`, `1.7, 9.2`, `8.3, 2.8`) have no mathematical meaning — they just ensure the fbm calls are decorrelated. But they define the exact character of the output.

**Change them and the whole image changes.** These are your style fingerprint.

```glsl
// Style A
q.x = fbm(p + vec2(0.0, 0.0));
q.y = fbm(p + vec2(5.2, 1.3));

// Style B — same code, different offsets, completely different look
q.x = fbm(p + vec2(3.14, 2.71));
q.y = fbm(p + vec2(11.1, 4.4));
```

## Full Example — Warped Color Field

```glsl
// --- Noise / fBM setup (from 04-noise.md and 05-fbm.md) ---
float hash(vec2 p) { return fract(sin(dot(p,vec2(127.1,311.7)))*43758.5453); }
float noise(vec2 p) {
    vec2 i=floor(p), f=fract(p), u=f*f*(3.0-2.0*f);
    return mix(mix(hash(i+vec2(0,0)),hash(i+vec2(1,0)),u.x),
               mix(hash(i+vec2(0,1)),hash(i+vec2(1,1)),u.x),u.y);
}
float fbm(vec2 p) {
    float v=0.0,a=0.5;
    for(int i=0;i<6;i++){v+=a*noise(p);p*=2.0;a*=0.5;}
    return v;
}

vec3 palette(float t, vec3 a, vec3 b, vec3 c, vec3 d) {
    return a + b*cos(6.283185*(c*t+d));
}

void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 uv = (fragCoord - 0.5 * iResolution.xy) / iResolution.y;
    vec2 p = uv * 3.0;

    // Double warp
    vec2 q = vec2(fbm(p + vec2(0.0,0.0)),
                  fbm(p + vec2(5.2,1.3)));
    vec2 r = vec2(fbm(p + 4.0*q + vec2(1.7,9.2)),
                  fbm(p + 4.0*q + vec2(8.3,2.8)));
    float f = fbm(p + 4.0*r);

    // Color
    vec3 col = palette(f + 0.5*length(q),
        vec3(0.5,0.5,0.5), vec3(0.5,0.5,0.5),
        vec3(1.0,1.0,1.0), vec3(0.3,0.2,0.2));

    fragColor = vec4(col, 1.0);
}
```
