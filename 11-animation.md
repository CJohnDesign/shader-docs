# 11 — Animation

## Time Basics

```glsl
iTime   // seconds elapsed (float)
iFrame  // frame number (int)

// Convert to 0..1 cycle
float t = mod(iTime, duration) / duration;

// Looping angle
float angle = iTime * speed; // in radians
```

## Easing Functions

Raw linear time feels mechanical. Easing makes things feel physical.

```glsl
// Smooth in-out (cubic)
float easeInOut(float t) {
    return t * t * (3.0 - 2.0 * t);
}

// Ease in (quad)
float easeIn(float t) { return t * t; }

// Ease out (quad)
float easeOut(float t) { return t * (2.0 - t); }

// Bounce (overshoot)
float bounce(float t) {
    return sin(t * 3.14159) * sin(t * 3.14159 * 3.5);
}

// Elastic
float elastic(float t) {
    return pow(2.0, -10.0*t) * sin((t-0.075)*6.2831/0.3) + 1.0;
}
```

## Looping Animations

```glsl
// Ping-pong (back and forth)
float pingpong(float t, float period) {
    t = mod(t, period * 2.0);
    return t < period ? t/period : 2.0 - t/period;
}

// Smooth loop (no pop at boundaries)
float loop = sin(iTime * 3.14159 / period); // -1..1, smooth loop

// Offset loops for multiple elements
for (int i = 0; i < 5; i++) {
    float phase = float(i) / 5.0;
    float t = sin(iTime + phase * 6.283);
    // each element slightly offset in time
}
```

## Oscillation Patterns

```glsl
// Basic: -1 to 1
float s = sin(iTime * freq);

// 0 to 1
float s = sin(iTime * freq) * 0.5 + 0.5;

// Custom amplitude and offset
float s = sin(iTime * freq) * amplitude + center;

// Wobble (fast oscillation with drift)
float wobble = sin(iTime * 8.0) * 0.02 + sin(iTime * 3.0) * 0.05;

// Pulse burst
float pulse = exp(-mod(iTime, 2.0) * 3.0) * sin(mod(iTime, 2.0) * 20.0);
```

## Moving Objects

```glsl
// Circular orbit
vec2 pos = vec2(cos(iTime), sin(iTime)) * radius;

// Figure-8 (Lissajous)
vec2 pos = vec2(sin(iTime), sin(iTime * 2.0)) * 0.3;

// Smooth path via sin combinations
vec2 pos = vec2(
    sin(iTime * 1.0) * 0.4 + sin(iTime * 2.3) * 0.1,
    cos(iTime * 1.3) * 0.4 + cos(iTime * 3.1) * 0.1
);

// Move shape along its SDF
float d = sdCircle(uv - pos, 0.1);
```

## State Machines

```glsl
// Timed phases
float phase = mod(iTime, 3.0); // 0..3 cycles

float val;
if (phase < 1.0) val = phase;              // fade in
else if (phase < 2.0) val = 1.0;           // hold
else val = 1.0 - (phase - 2.0);           // fade out

// Smooth version with smoothstep
float fadeIn  = smoothstep(0.0, 0.5, phase);
float fadeOut = 1.0 - smoothstep(2.5, 3.0, phase);
float val = fadeIn * fadeOut;
```

## Animating SDFs

```glsl
// Morph between two shapes
float t = sin(iTime) * 0.5 + 0.5;
float d1 = sdCircle(uv, 0.2);
float d2 = sdBox(uv, vec2(0.15));
float d = mix(d1, d2, t); // morphing SDF

// Rotate a shape
float a = iTime;
vec2 rotP = vec2(cos(a)*uv.x - sin(a)*uv.y, sin(a)*uv.x + cos(a)*uv.y);
float d = sdBox(rotP, vec2(0.2, 0.1));

// Pulsing glow
float scale = 1.0 + 0.1*sin(iTime * 4.0);
float d = sdCircle(uv, 0.2 * scale);
float glow = 0.005 / abs(d);
```

## Procedural Motion

```glsl
// Noise-driven jitter
vec2 jitter = vec2(
    hash(floor(iTime * 10.0)) - 0.5,
    hash(floor(iTime * 10.0) + 1.3) - 0.5
) * 0.01;

// FBM-driven drift (smooth wandering)
vec2 drift = vec2(
    fbm(vec2(iTime * 0.1, 0.0)),
    fbm(vec2(0.0, iTime * 0.1))
) * 2.0 - 1.0;
```

## Camera Animation

```glsl
// Orbit
vec3 ro = vec3(3.0*cos(iTime*0.5), 1.5, 3.0*sin(iTime*0.5));

// Dolly in
vec3 ro = vec3(0.0, 1.5, 5.0 - iTime * 0.5);

// Shake
vec3 ro = vec3(0,0,5) + vec3(
    sin(iTime*7.3)*0.005,
    sin(iTime*6.1)*0.005,
    0.0
);
```
