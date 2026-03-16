# Animation Cookbook

## spring() Config Reference

| Config | Effect |
|--------|--------|
| `damping: 200` | No bounce, fast stop |
| `damping: 10, stiffness: 100` | Bouncy, energetic |
| `damping: 50, stiffness: 200` | Snappy, no bounce |
| `mass: 2` | Heavier, slower to start |
```tsx
// Snappy scale-in
const scale = spring({ frame, fps, config: { damping: 50, stiffness: 300 }, from: 0, to: 1 });

// Bouncy slide
const x = spring({ frame, fps, config: { damping: 8, stiffness: 80 }, from: -200, to: 0 });

// Delay via frame offset
const delayedScale = spring({ frame: Math.max(0, frame - 20), fps, from: 0, to: 1 });
```

## Easing with interpolate
```tsx
import { interpolate, Easing } from "remotion";

// Ease in-out cubic
const y = interpolate(frame, [0, 30], [100, 0], {
  easing: Easing.inOut(Easing.cubic),
  extrapolateRight: "clamp",
});

// Bounce
const bounce = interpolate(frame, [0, 30], [0, 1], {
  easing: Easing.bounce,
  extrapolateRight: "clamp",
});
```

## Staggered children
```tsx
const items = ["A", "B", "C", "D"];
const STAGGER = 8;

{items.map((item, i) => {
  const delay = i * STAGGER;
  const opacity = interpolate(frame, [delay, delay + 20], [0, 1], {
    extrapolateRight: "clamp",
  });
  return <div key={i} style={{ opacity }}>{item}</div>;
})}
```

## Progress bar
```tsx
const { durationInFrames } = useVideoConfig();
const progress = frame / durationInFrames;

<div style={{ width: `${progress * 100}%`, height: 8, background: "white" }} />
```

## Color interpolation
```tsx
import chroma from "chroma-js";

const t = interpolate(frame, [0, 60], [0, 1], { extrapolateRight: "clamp" });
const color = chroma.mix("#ff0000", "#0000ff", t).hex();
```

## AbsoluteFill
```tsx
import { AbsoluteFill } from "remotion";

<AbsoluteFill style={{ background: "black" }}>
  <MyBackground />
  <MyText />
</AbsoluteFill>
```

## Rotate animation
```tsx
const rotation = interpolate(frame, [0, 60], [0, 360]);
<div style={{ transform: `rotate(${rotation}deg)` }} />
```

## Camera shake
```tsx
const shakeX = Math.sin(frame * 1.5) * 5;
const shakeY = Math.cos(frame * 2.1) * 3;

<AbsoluteFill style={{ transform: `translate(${shakeX}px, ${shakeY}px)` }}>
  ...
</AbsoluteFill>
```
