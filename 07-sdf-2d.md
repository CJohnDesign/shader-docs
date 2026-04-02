# 07 — 2D Signed Distance Functions

## What is an SDF?

A function that returns, for any point in space, the **signed distance to the nearest surface**:
- Negative = inside the shape
- Zero = on the surface
- Positive = outside

The distance IS the shape. You never triangulate or rasterize — you query math.

## The Power

```glsl
float d = sdf(point);                         // get distance
float fill   = step(d, 0.0);                  // hard fill
float soft   = smoothstep(0.01, -0.01, d);    // anti-aliased fill
float outline = smoothstep(0.02, 0.0, abs(d)); // outline
float glow   = 0.005 / abs(d);               // glow proportional to distance
```

## Core 2D Primitives (IQ Reference)

All centered at origin. Transform the point before calling.

```glsl
// Circle
float sdCircle(vec2 p, float r) {
    return length(p) - r;
}

// Box (half-extents b)
float sdBox(vec2 p, vec2 b) {
    vec2 d = abs(p) - b;
    return length(max(d, 0.0)) + min(max(d.x, d.y), 0.0);
}

// Rounded Box
float sdRoundedBox(vec2 p, vec2 b, vec4 r) {
    r.xy = (p.x > 0.0) ? r.xy : r.zw;
    r.x  = (p.y > 0.0) ? r.x  : r.y;
    vec2 q = abs(p) - b + r.x;
    return min(max(q.x, q.y), 0.0) + length(max(q, 0.0)) - r.x;
}

// Line segment
float sdSegment(vec2 p, vec2 a, vec2 b) {
    vec2 pa = p-a, ba = b-a;
    float h = clamp(dot(pa,ba)/dot(ba,ba), 0.0, 1.0);
    return length(pa - ba*h);
}

// Equilateral triangle
float sdEquilateralTriangle(vec2 p, float r) {
    const float k = sqrt(3.0);
    p.x = abs(p.x) - r;
    p.y = p.y + r/k;
    if (p.x + k*p.y > 0.0) p = vec2(p.x-k*p.y, -k*p.x-p.y)/2.0;
    p.x -= clamp(p.x, -2.0*r, 0.0);
    return -length(p)*sign(p.y);
}

// Regular hexagon
float sdHexagon(vec2 p, float r) {
    const vec3 k = vec3(-0.866025404, 0.5, 0.577350269);
    p = abs(p);
    p -= 2.0*min(dot(k.xy,p),0.0)*k.xy;
    p -= vec2(clamp(p.x, -k.z*r, k.z*r), r);
    return length(p)*sign(p.y);
}

// Ring / torus cross-section
float sdRing(vec2 p, float r, float thickness) {
    return abs(length(p) - r) - thickness;
}

// Pie / arc sector
float sdPie(vec2 p, vec2 c, float r) {
    p.x = abs(p.x);
    float l = length(p) - r;
    float m = length(p - c*clamp(dot(p,c),0.0,r));
    return max(l, m*sign(c.y*p.x - c.x*p.y));
}
```

## Combining SDFs (Boolean Operations)

```glsl
float opUnion(float a, float b)        { return min(a, b); }
float opIntersect(float a, float b)    { return max(a, b); }
float opSubtract(float a, float b)     { return max(a, -b); } // subtract b from a

// Smooth union (blend at boundary)
float opSmoothUnion(float a, float b, float k) {
    float h = clamp(0.5 + 0.5*(b-a)/k, 0.0, 1.0);
    return mix(b, a, h) - k*h*(1.0-h);
}

// Smooth intersection
float opSmoothIntersect(float a, float b, float k) {
    float h = clamp(0.5 - 0.5*(b-a)/k, 0.0, 1.0);
    return mix(b, a, h) + k*h*(1.0-h);
}

// Smooth subtraction
float opSmoothSubtract(float a, float b, float k) {
    float h = clamp(0.5 - 0.5*(a+b)/k, 0.0, 1.0);
    return mix(a, -b, h) + k*h*(1.0-h);
}
```

## Transforming SDFs

```glsl
// Translate: move point before calling SDF
float d = sdCircle(p - center, r);

// Rotate
vec2 rotate(vec2 p, float angle) {
    float c = cos(angle), s = sin(angle);
    return vec2(c*p.x - s*p.y, s*p.x + c*p.y);
}
float d = sdBox(rotate(p, 0.785), vec2(0.2));

// Scale (SDFs must re-scale output too)
float d = sdCircle(p / 2.0, r) * 2.0;

// Repeat / tile
vec2 pMod(vec2 p, vec2 size) {
    return mod(p + size*0.5, size) - size*0.5;
}
float d = sdCircle(pMod(p, vec2(0.3)), 0.1); // infinite circles
```

## Styling SDFs

```glsl
float d = sdBox(uv, vec2(0.2, 0.1));

// Filled
vec3 col = mix(bgColor, fgColor, smoothstep(0.005, -0.005, d));

// Outline only
vec3 col = vec3(smoothstep(0.005, 0.0, abs(d) - 0.005));

// Glow
vec3 col = vec3(0.005 / max(abs(d), 0.001));

// Colored distance field (concentric rings)
vec3 col = palette(fract(d * 10.0), ...);

// Drop shadow
float shadow = smoothstep(0.05, 0.0, sdBox(uv - vec2(0.01,-0.01), vec2(0.2,0.1)));
```

## Full Example — Multi-Shape Scene

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 uv = (fragCoord - 0.5*iResolution.xy) / iResolution.y;

    // Circle
    float d1 = sdCircle(uv - vec2(-0.2, 0.0), 0.15);

    // Box, rotated
    vec2 p2 = rotate(uv - vec2(0.2, 0.0), iTime);
    float d2 = sdBox(p2, vec2(0.1, 0.12));

    // Smooth union
    float d = opSmoothUnion(d1, d2, 0.05);

    vec3 col = vec3(0.1);
    col = mix(col, vec3(0.9,0.5,0.1), smoothstep(0.005,-0.005,d));
    col += vec3(0.3,0.6,1.0) * smoothstep(0.02, 0.0, abs(d)-0.003);

    fragColor = vec4(col, 1.0);
}
```

## Full Reference

https://iquilezles.org/articles/distfunctions2d/
Playlist of all shapes live on Shadertoy: https://www.shadertoy.com/playlist/MXdSRf
