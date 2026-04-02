# 10 — Patterns & Tiling

## Basic Tiling with fract

```glsl
// Tile UV into NxN grid
float N = 5.0;
vec2 tiled = fract(uv * N);

// Tile ID and local coord
vec2 id = floor(uv * N);
vec2 st = fract(uv * N) - 0.5; // centered in each cell
```

## Checkerboard

```glsl
float checker(vec2 uv, float scale) {
    vec2 p = floor(uv * scale);
    return mod(p.x + p.y, 2.0);
}

// Smooth anti-aliased checker
float checkerSmooth(vec2 uv) {
    vec2 p = floor(uv);
    vec2 f = fract(uv);
    // smooth at edges using ddx/ddy (hardware derivative)
    vec2 e = vec2(dFdx(uv.x), dFdy(uv.y));
    vec2 w = smoothstep(0.5-e, 0.5+e, f);
    return mix(mod(p.x+p.y, 2.0), 1.0-mod(p.x+p.y, 2.0), w.x*w.y + (1.0-w.x)*(1.0-w.y));
}
```

## Grid Lines

```glsl
float grid(vec2 uv, float scale, float lineWidth) {
    vec2 p = fract(uv * scale);
    vec2 d = min(p, 1.0-p); // distance to nearest edge
    return 1.0 - smoothstep(0.0, lineWidth, min(d.x, d.y));
}
```

## Hexagonal Tiling

```glsl
vec4 hexCoords(vec2 uv) {
    const vec2 s = vec2(1.0, 1.7320508); // 1, sqrt(3)
    vec4 hC = floor(vec4(uv, uv - vec2(0.5, 1.0)) / s.xyxy) + 0.5;
    vec4 h = vec4(uv - hC.xy*s, uv - (hC.zw+0.5)*s);
    return dot(h.xy,h.xy) < dot(h.zw,h.zw)
        ? vec4(h.xy, hC.xy)
        : vec4(h.zw, hC.zw+0.5);
}
// .xy = local position within hex
// .zw = hex grid ID
```

## Truchet Tiles

Random rotated tiles that form connected paths.

```glsl
float truchet(vec2 uv) {
    vec2 id = floor(uv);
    vec2 st = fract(uv) - 0.5;

    // Random rotation per tile
    float r = hash(id); // 0 or 1
    if (r > 0.5) st = vec2(st.y, -st.x); // rotate 90

    // Draw arc (quarter circle connection)
    vec2 a = vec2(-0.5, -0.5);
    vec2 b = vec2( 0.5,  0.5);
    float d1 = abs(length(st - a) - 0.5);
    float d2 = abs(length(st - b) - 0.5);
    return smoothstep(0.05, 0.0, min(d1, d2));
}
```

## Symmetry Operations

```glsl
// Mirror X
vec2 sym_x(vec2 p) { return vec2(abs(p.x), p.y); }

// Mirror XY
vec2 sym_xy(vec2 p) { return abs(p); }

// 4-fold rotational symmetry
vec2 sym_rot4(vec2 p) {
    p = abs(p);
    if (p.x < p.y) p = p.yx;
    return p;
}

// 6-fold (kaleidoscope)
vec2 sym_rot6(vec2 p) {
    const float a = 3.14159/3.0;
    float r = length(p);
    float angle = atan(p.y, p.x);
    angle = mod(angle, a*2.0);
    if (angle > a) angle = a*2.0 - angle;
    return vec2(cos(angle), sin(angle)) * r;
}
```

## Kaleidoscope Effect

```glsl
vec2 kaleidoscope(vec2 uv, float segments) {
    float a = atan(uv.y, uv.x);
    float r = length(uv);
    float seg = 6.2831853 / segments;
    a = mod(a, seg);
    a = abs(a - seg*0.5);
    return vec2(cos(a), sin(a)) * r;
}
```

## Wang Tiles / Hash-Based Per-Cell Randomness

```glsl
// Give each grid cell a unique random property
vec2 cellID = floor(uv * 10.0);
float randomInCell = hash(cellID);

// Random color per cell
vec3 col = vec3(hash(cellID), hash(cellID+1.3), hash(cellID+7.1));

// Random circle per cell
vec2 st = fract(uv * 10.0) - 0.5;
vec2 center = hash2(cellID) - 0.5; // random center in cell
float d = length(st - center * 0.4) - 0.1;
```

## UV Distortion Patterns

```glsl
// Ripple
vec2 ripple(vec2 uv) {
    float d = length(uv - 0.5);
    return uv + sin(d * 20.0 - iTime * 3.0) * 0.01 * normalize(uv - 0.5);
}

// Pinch/bulge
vec2 bulge(vec2 uv, float strength) {
    vec2 c = uv - 0.5;
    float d = length(c);
    return 0.5 + c * (1.0 + strength * d * d);
}

// Rotate UV
vec2 rotateUV(vec2 uv, float angle) {
    vec2 c = uv - 0.5;
    float co = cos(angle), si = sin(angle);
    return 0.5 + vec2(co*c.x - si*c.y, si*c.x + co*c.y);
}
```
