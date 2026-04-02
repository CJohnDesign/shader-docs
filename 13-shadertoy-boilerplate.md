# 13 — Shadertoy Boilerplate Templates

Copy-paste starting points. Each includes the full utility stack.

---

## Template A — 2D Abstract (noise + palette)

```glsl
// Utility
float hash(vec2 p) { return fract(sin(dot(p,vec2(127.1,311.7)))*43758.5453); }
float noise(vec2 p) {
    vec2 i=floor(p), f=fract(p), u=f*f*(3.0-2.0*f);
    return mix(mix(hash(i),hash(i+vec2(1,0)),u.x),
               mix(hash(i+vec2(0,1)),hash(i+vec2(1,1)),u.x),u.y);
}
float fbm(vec2 p) {
    float v=0.,a=.5; for(int i=0;i<6;i++){v+=a*noise(p);p*=2.;a*=.5;} return v;
}
vec3 palette(float t,vec3 a,vec3 b,vec3 c,vec3 d){
    return a+b*cos(6.283185*(c*t+d));
}

void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 uv = (fragCoord - .5*iResolution.xy) / iResolution.y;
    vec2 p = uv * 3.;

    // Domain warp
    vec2 q = vec2(fbm(p + vec2(0.,0.)), fbm(p + vec2(5.2,1.3)));
    vec2 r = vec2(fbm(p + 4.*q + vec2(1.7,9.2)), fbm(p + 4.*q + vec2(8.3,2.8)));
    float f = fbm(p + 4.*r);

    // Color
    vec3 col = palette(f + .5*length(q) + iTime*.05,
        vec3(.5), vec3(.5), vec3(1.), vec3(0.,.33,.67));

    // Vignette
    vec2 v = (fragCoord/iResolution.xy)*(1.-fragCoord/iResolution.xy);
    col *= pow(v.x*v.y*16., .3);

    fragColor = vec4(col, 1.);
}
```

---

## Template B — 2D SDF Scene (shapes + glow)

```glsl
float sdCircle(vec2 p, float r) { return length(p)-r; }
float sdBox(vec2 p, vec2 b) {
    vec2 d=abs(p)-b; return length(max(d,0.))+min(max(d.x,d.y),0.);
}
float opSmoothUnion(float a, float b, float k) {
    float h=clamp(.5+.5*(b-a)/k,0.,1.); return mix(b,a,h)-k*h*(1.-h);
}
vec3 palette(float t,vec3 a,vec3 b,vec3 c,vec3 d){
    return a+b*cos(6.283185*(c*t+d));
}

void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 uv = (fragCoord - .5*iResolution.xy) / iResolution.y;

    // Scene
    float d1 = sdCircle(uv - vec2(.2*cos(iTime), .1*sin(iTime*1.3)), .15);
    float d2 = sdBox(uv + vec2(.15*sin(iTime*.7), 0.), vec2(.1,.12));
    float d = opSmoothUnion(d1, d2, .08);

    // Base color from palette
    vec3 col = palette(length(uv)*.5+iTime*.1,
        vec3(.5),vec3(.5),vec3(1.),vec3(0.,.1,.2));

    // Glow
    col += palette(d*5.+iTime*.2, vec3(.5),vec3(.5),vec3(1.),vec3(.3,.2,.2))
           * .008 / (abs(d)+.001);

    // Fill
    col = mix(col * .15, col, smoothstep(.005,-.005,d));

    // Outline
    col += vec3(.9,.95,1.) * smoothstep(.004,.0,abs(d)-.002);

    fragColor = vec4(col, 1.);
}
```

---

## Template C — 3D Ray Marcher

```glsl
// SDFs
float sdSphere(vec3 p, float r) { return length(p)-r; }
float sdBox(vec3 p, vec3 b) {
    vec3 q=abs(p)-b; return length(max(q,0.))+min(max(q.x,max(q.y,q.z)),0.);
}
float opSmoothUnion(float a, float b, float k) {
    float h=clamp(.5+.5*(b-a)/k,0.,1.); return mix(b,a,h)-k*h*(1.-h);
}

// Scene
float scene(vec3 p) {
    float s = sdSphere(p - vec3(0,.3*sin(iTime),0), .5);
    float b = sdBox(p - vec3(0,-.8,0), vec3(2.,.1,2.));
    return opSmoothUnion(s, b, .2);
}

// Normal
vec3 normal(vec3 p) {
    vec2 e=vec2(.001,0.);
    return normalize(vec3(scene(p+e.xyy)-scene(p-e.xyy),
                          scene(p+e.yxy)-scene(p-e.yxy),
                          scene(p+e.yyx)-scene(p-e.yyx)));
}

// Soft shadow
float shadow(vec3 ro, vec3 rd, float tmax) {
    float res=1., t=.02;
    for(int i=0;i<16;i++){
        float h=scene(ro+rd*t);
        if(h<.001) return 0.;
        res=min(res,8.*h/t); t+=h;
        if(t>tmax) break;
    }
    return res;
}

// Camera
mat3 cam(vec3 ro, vec3 ta) {
    vec3 cw=normalize(ta-ro), cu=normalize(cross(cw,vec3(0,1,0)));
    return mat3(cu, cross(cu,cw), cw);
}

void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 uv = (fragCoord-.5*iResolution.xy)/iResolution.y;

    vec3 ro = vec3(2.5*cos(iTime*.3), 1.5, 2.5*sin(iTime*.3));
    vec3 rd = cam(ro,vec3(0)) * normalize(vec3(uv,1.5));

    // March
    float t=0.; vec3 col=vec3(.5,.6,.7);
    for(int i=0;i<100;i++){
        float d=scene(ro+rd*t);
        if(d<.001){
            vec3 p=ro+rd*t, n=normal(p);
            vec3 lig=normalize(vec3(1,2,1));

            float dif = clamp(dot(n,lig),0.,1.) * shadow(p,lig,10.);
            float amb = .5+.5*dot(n,vec3(0,1,0));

            col = vec3(.8,.7,.5)*dif + vec3(.2,.3,.5)*amb*.3;
            col = col/(col+1.); // tonemap
            col = pow(col,vec3(1./2.2)); // gamma
            break;
        }
        if(t>50.) break;
        t+=d;
    }

    // Vignette
    vec2 v=(fragCoord/iResolution.xy)*(1.-fragCoord/iResolution.xy);
    col *= pow(v.x*v.y*16.,.3);

    fragColor = vec4(col,1.);
}
```

---

## Template D — Tiling Pattern with Per-Cell Randomness

```glsl
float hash(vec2 p) { return fract(sin(dot(p,vec2(127.1,311.7)))*43758.5453); }
vec2 hash2(vec2 p) {
    p=vec2(dot(p,vec2(127.1,311.7)),dot(p,vec2(269.5,183.3)));
    return fract(sin(p)*43758.5453);
}
vec3 palette(float t,vec3 a,vec3 b,vec3 c,vec3 d){
    return a+b*cos(6.283185*(c*t+d));
}

void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 uv = fragCoord/iResolution.xy;
    float aspect = iResolution.x/iResolution.y;
    uv.x *= aspect;

    float N = 8.;
    vec2 id = floor(uv * N);
    vec2 st = fract(uv * N) - .5;

    // Per-cell random
    float r = hash(id + floor(iTime));
    float angle = r * 6.2831;
    float size = .3 + hash(id+1.3)*.2;

    // Rotate local space per cell
    float c=cos(angle), s=sin(angle);
    vec2 rot = vec2(c*st.x-s*st.y, s*st.x+c*st.y);

    // Shape
    vec2 d2 = abs(rot) - size;
    float d = length(max(d2,0.)) + min(max(d2.x,d2.y),0.);

    // Color
    vec3 bg = vec3(.05);
    vec3 fg = palette(hash(id), vec3(.5),vec3(.5),vec3(1.),vec3(.0,.33,.67));

    vec3 col = mix(bg, fg, smoothstep(.005,-.005,d));
    col += fg * .003/(abs(d)+.001); // glow

    fragColor = vec4(col,1.);
}
```
