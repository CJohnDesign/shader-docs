# 09 — Ray Marching

## The Concept

You cast a ray from the camera for each pixel. At each step, ask the SDF: "how far am I from the nearest surface?" March forward by that distance. Repeat until you hit something (distance < epsilon) or miss (too many steps / too far).

This is how all 3D on Shadertoy works without a mesh.

```
camera → ray → [step] → [step] → [step] → HIT
                  ^SDF tells you how big each step can be
```

## Minimal Ray Marcher

```glsl
// --- Scene definition ---
float scene(vec3 p) {
    float sphere = sdSphere(p - vec3(0,0,0), 1.0);
    float plane  = sdPlane(p, vec3(0,1,0), 1.0);
    return min(sphere, plane);
}

// --- Ray march ---
float rayMarch(vec3 ro, vec3 rd) {
    float t = 0.0;
    for (int i = 0; i < 100; i++) {
        vec3 p = ro + rd * t;
        float d = scene(p);
        if (d < 0.001) return t;  // hit
        if (t > 100.0) break;     // miss
        t += d;
    }
    return -1.0; // no hit
}

// --- Normal ---
vec3 calcNormal(vec3 p) {
    const float e = 0.001;
    return normalize(vec3(
        scene(p+vec3(e,0,0)) - scene(p-vec3(e,0,0)),
        scene(p+vec3(0,e,0)) - scene(p-vec3(0,e,0)),
        scene(p+vec3(0,0,e)) - scene(p-vec3(0,0,e))
    ));
}

// --- Camera ---
mat3 setCamera(vec3 ro, vec3 ta, float roll) {
    vec3 cw = normalize(ta - ro);
    vec3 cp = vec3(sin(roll), cos(roll), 0.0);
    vec3 cu = normalize(cross(cw, cp));
    vec3 cv = cross(cu, cw);
    return mat3(cu, cv, cw);
}

// --- Main ---
void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 uv = (fragCoord - 0.5*iResolution.xy) / iResolution.y;

    // Camera
    vec3 ro = vec3(3.0*sin(iTime), 1.5, 3.0*cos(iTime)); // orbit
    vec3 ta = vec3(0.0);
    mat3 cam = setCamera(ro, ta, 0.0);
    vec3 rd = cam * normalize(vec3(uv, 1.5)); // 1.5 = FOV

    // March
    float t = rayMarch(ro, rd);

    vec3 col = vec3(0.1, 0.1, 0.15); // background

    if (t > 0.0) {
        vec3 p = ro + rd * t;
        vec3 n = calcNormal(p);

        // Basic diffuse lighting
        vec3 light = normalize(vec3(1.0, 2.0, 1.0));
        float diff = clamp(dot(n, light), 0.0, 1.0);
        col = vec3(0.8, 0.6, 0.4) * diff + vec3(0.05);
    }

    fragColor = vec4(col, 1.0);
}
```

## Lighting Models

### Diffuse (Lambert)
```glsl
float diff = clamp(dot(normal, lightDir), 0.0, 1.0);
vec3 col = albedo * diff;
```

### Specular (Blinn-Phong)
```glsl
vec3 h = normalize(lightDir - rayDir);
float spec = pow(clamp(dot(normal, h), 0.0, 1.0), 64.0);
col += vec3(1.0) * spec * 0.5;
```

### Ambient Occlusion (cheap)
```glsl
float calcAO(vec3 pos, vec3 nor) {
    float occ = 0.0;
    float sca = 1.0;
    for (int i = 0; i < 5; i++) {
        float hr = 0.01 + 0.12*float(i)/4.0;
        float dd = scene(pos + hr*nor);
        occ += (hr - dd) * sca;
        sca *= 0.95;
    }
    return clamp(1.0 - 3.0*occ, 0.0, 1.0);
}
```

### Soft Shadows
```glsl
float softShadow(vec3 ro, vec3 rd, float mint, float tmax, float k) {
    float res = 1.0;
    float t = mint;
    for (int i = 0; i < 16; i++) {
        float h = scene(ro + rd*t);
        if (h < 0.001) return 0.0;
        res = min(res, k*h/t);
        t += h;
        if (t > tmax) break;
    }
    return clamp(res, 0.0, 1.0);
}
// Usage: float shadow = softShadow(pos, lightDir, 0.02, 10.0, 8.0);
// k = sharpness (4=soft, 32=hard)
```

### IQ's 3-Light Rig
```glsl
vec3 lighting(vec3 pos, vec3 nor, vec3 rd) {
    vec3 col = vec3(0.0);

    // Key light
    vec3 lig = normalize(vec3(1.0, 2.0, 0.8));
    float dif = clamp(dot(nor,lig), 0.0, 1.0);
    float sha = softShadow(pos, lig, 0.02, 10.0, 8.0);
    col += dif * sha * vec3(1.0, 0.9, 0.7);

    // Fill light (sky)
    dif = 0.5 + 0.5*dot(nor, vec3(0,1,0));
    col += dif * vec3(0.1, 0.2, 0.4) * 0.5;

    // Bounce light
    dif = clamp(dot(nor, vec3(-lig.x,0,-lig.z)), 0.0, 1.0);
    col += dif * vec3(0.3, 0.2, 0.1) * 0.3;

    return col;
}
```

## FOV and Camera

```glsl
// Focal length controls FOV
// 1.0 = ~90 degrees (wide)
// 1.5 = ~67 degrees (normal)
// 2.5 = ~40 degrees (telephoto)
vec3 rd = cam * normalize(vec3(uv, 1.5));
```

## Performance

- 100 march steps is usually enough. More for complex scenes.
- Hit epsilon 0.001 is standard. Smaller = sharper but slower.
- Max distance 100.0 is safe. Reduce for bounded scenes.
- Use `break` not `return` in loops for GLSL compatibility.

## Full IQ article + examples

- https://iquilezles.org/articles/raymarchingdf/
- Happy Jumping: https://www.shadertoy.com/view/3lsSzf
- Selfie Girl: https://www.shadertoy.com/view/WsSBzh
