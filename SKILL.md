---
name: remotion
description: >
  Use this skill whenever the user wants to build, scaffold, animate, render, or deploy
  video projects using Remotion (the React video framework). Trigger on any mention of
  "Remotion", "programmatic video", "React video", video compositions, rendering MP4 from
  React, Remotion Lambda, or requests to build animations/motion graphics with code.
  Also trigger when the user wants to create title cards, intros, data-driven videos,
  animated charts, or any video content using JavaScript/TypeScript. Always use this skill
  for Remotion-related tasks — even if the user only asks a simple question, the skill
  provides essential API and workflow context that prevents common mistakes.
---

# Remotion Dev Skill

Remotion lets you write videos as React components. Every frame is a React render.
The player scrubs through time via `useCurrentFrame()`, and compositions define
width × height × fps × duration.

---

## 1. Project Scaffolding
```bash
npx create-video@latest
npx create-video@latest --template blank
npx create-video@latest --template hello-world
```

After scaffolding:
```bash
cd my-video
npm install
npm start
```

### Key files
| File | Purpose |
|------|---------|
| `src/Root.tsx` | Registers all `<Composition>` components |
| `src/remotion.config.ts` | Config (webpack overrides, concurrency, etc.) |
| `src/MyComposition.tsx` | Your video component |

---

## 2. Core Concepts

### useCurrentFrame & useVideoConfig
```tsx
import { useCurrentFrame, useVideoConfig } from "remotion";

export const MyScene = () => {
  const frame = useCurrentFrame();
  const { fps, durationInFrames, width, height } = useVideoConfig();
  return <div>Frame {frame} of {durationInFrames}</div>;
};
```

### Registering a Composition
```tsx
import { Composition } from "remotion";
import { MyScene } from "./MyScene";

export const RemotionRoot = () => (
  <>
    <Composition
      id="MyScene"
      component={MyScene}
      durationInFrames={150}
      fps={30}
      width={1920}
      height={1080}
      defaultProps={{ title: "Hello" }}
    />
  </>
);
```

### Sequences
```tsx
import { Sequence } from "remotion";

export const Timeline = () => (
  <>
    <Sequence from={0} durationInFrames={60}><Intro /></Sequence>
    <Sequence from={60} durationInFrames={90}><MainContent /></Sequence>
  </>
);
```

---

## 3. Animation Patterns

See `references/animation.md` for full patterns.
```tsx
import { interpolate, spring, Easing } from "remotion";

// interpolate
const opacity = interpolate(frame, [0, 30], [0, 1], { extrapolateRight: "clamp" });

// spring
const scale = spring({ frame, fps, config: { damping: 10, stiffness: 100 }, from: 0, to: 1 });

// fade + slide in
const translateY = interpolate(frame, [0, 20], [40, 0], { extrapolateRight: "clamp" });
```

---

## 4. Assets
```tsx
import { Img, Audio, Video, staticFile } from "remotion";

<Img src={staticFile("logo.png")} />
<Audio src={staticFile("music.mp3")} startFrom={0} endAt={90} volume={0.8} />
<Video src={staticFile("clip.mp4")} startFrom={30} />
```

Static files go in `public/` directory.

---

## 5. Rendering
```bash
npx remotion render MyScene out/video.mp4
npx remotion still MyScene --frame=30 out/frame.png
npx remotion render MyScene out/video.mp4 --props='{"title":"Custom"}'
npx remotion render MyScene out/video.mp4 --concurrency=4 --codec=h264
```

---

## 6. AWS Lambda

See `references/lambda.md` for full setup.
```bash
npx remotion lambda functions deploy
npx remotion lambda sites create --site-name=my-site
npx remotion lambda render <site-url> MyScene
```

---

## 7. Common Patterns
```tsx
// Loop
const loopFrame = frame % 60;

// Conditional render
const showBadge = frame > 45;

// Word-by-word reveal
const words = "Hello World".split(" ");
words.map((word, i) => {
  const opacity = interpolate(frame, [i * 10, i * 10 + 10], [0, 1], { extrapolateRight: "clamp" });
  return <span style={{ opacity }}>{word} </span>;
});
```

---

## Reference Files
- `references/animation.md` — animation cookbook
- `references/lambda.md` — AWS Lambda setup guide
