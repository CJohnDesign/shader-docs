# 08 — 3D Signed Distance Functions

## 3D SDF Primitives (IQ Reference)

```glsl
// Sphere
float sdSphere(vec3 p, float r) {
    return length(p) - r;
}

// Box
float sdBox(vec3 p, vec3 b) {
    vec3 q = abs(p) - b;
    return length(max(q,0.0)) + min(max(q.x,max(q.y,q.z)),0.0);
}

// Round Box
float sdRoundBox(vec3 p, vec3 b, float r) {
    vec3 q = abs(p) - b + r;
    return length(max(q,0.0)) + min(max(q.x,max(q.y,q.z)),0.0) - r;
}

// Torus
float sdTorus(vec3 p, vec2 t) {
    vec2 q = vec2(length(p.xz) - t.x, p.y);
    return length(q) - t.y;
}

// Cylinder (capped)
float sdCylinder(vec3 p, float r, float h) {
    vec2 d = abs(vec2(length(p.xz), p.y)) - vec2(r, h);
    return min(max(d.x,d.y),0.0) + length(max(d,0.0));
}

// Cone
float sdCone(vec3 p, vec2 c, float h) {
    vec2 q = h*vec2(c.x/c.y, -1.0);
    vec2 w = vec2(length(p.xz), p.y);
    vec2 a = w - q*clamp(dot(w,q)/dot(q,q), 0.0, 1.0);
    vec2 b = w - q*vec2(clamp(w.x/q.x,0.0,1.0), 1.0);
    float k = sign(q.y), d = min(dot(a,a),dot(b,b));
    float s = max(k*(w.x*q.y-w.y*q.x), k*(w.y-q.y));
    return sqrt(d)*sign(s);
}

// Capsule
float sdCapsule(vec3 p, vec3 a, vec3 b, float r) {
    vec3 pa = p-a, ba = b-a;
    float h = clamp(dot(pa,ba)/dot(ba,ba), 0.0, 1.0);
    return length(pa - ba*h) - r;
}

// Plane (normal n, offset h)
float sdPlane(vec3 p, vec3 n, float h) {
    return dot(p, n) + h;
}

// Octahedron
float sdOctahedron(vec3 p, float s) {
    p = abs(p);
    float m = p.x+p.y+p.z-s;
    vec3 q;
    if (3.0*p.x < m) q = p.xyz;
    else if (3.0*p.y < m) q = p.yzx;
    else if (3.0*p.z < m) q = p.zxy;
    else return m*0.57735027;
    float k = clamp(0.5*(q.z-q.y+s), 0.0, s);
    return length(vec3(q.x, q.y-s+k, q.z-k));
}
```

## 3D Boolean Operations

Same as 2D:
```glsl
float opUnion(float a, float b)     { return min(a, b); }
float opIntersect(float a, float b) { return max(a, b); }
float opSubtract(float a, float b)  { return max(a, -b); }

float opSmoothUnion(float a, float b, float k) {
    float h = clamp(0.5 + 0.5*(b-a)/k, 0.0, 1.0);
    return mix(b, a, h) - k*h*(1.0-h);
}
```

## Domain Repetition

```glsl
// Infinite repetition
float opRepeat(vec3 p, vec3 c) {
    return mod(p + 0.5*c, c) - 0.5*c;
}
float d = sdSphere(opRepeat(p, vec3(2.0)), 0.4);

// Finite repetition (limit within count)
vec3 opRepeatLim(vec3 p, float s, vec3 lim) {
    return p - s*clamp(round(p/s), -lim, lim);
}
```

## 3D Transformations

```glsl
// Rotate Y
vec3 rotY(vec3 p, float a) {
    float c = cos(a), s = sin(a);
    return vec3(c*p.x + s*p.z, p.y, -s*p.x + c*p.z);
}

// Twist
vec3 twist(vec3 p, float k) {
    float c = cos(k*p.y), s = sin(k*p.y);
    return vec3(c*p.x - s*p.z, p.y, s*p.x + c*p.z);
}

// Bend
vec3 bend(vec3 p, float k) {
    float c = cos(k*p.x), s = sin(k*p.x);
    return vec3(p.x, c*p.y - s*p.z, s*p.y + c*p.z);
}

// Displacement (adds surface detail)
float displace(vec3 p) {
    return sin(20.0*p.x)*sin(20.0*p.y)*sin(20.0*p.z);
}
float d = sdSphere(p, 1.0) + 0.1*displace(p);
```

## Surface Normal (for lighting)

The gradient of the SDF = the surface normal. Compute by finite differences.

```glsl
vec3 calcNormal(vec3 p) {
    const float eps = 0.001;
    const vec2 h = vec2(eps, 0.0);
    return normalize(vec3(
        scene(p+h.xyy) - scene(p-h.xyy),
        scene(p+h.yxy) - scene(p-h.yxy),
        scene(p+h.yyx) - scene(p-h.yyx)
    ));
}
```

## Full Reference

- 3D SDF list: https://iquilezles.org/articles/distfunctions/
- Shadertoy playlist: https://www.shadertoy.com/playlist/43cXRl
