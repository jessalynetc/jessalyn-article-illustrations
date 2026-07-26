# 生图提示词模板

每张图单独生成，并同时提供角色与画风参考资产。

```text
Generate one standalone 16:9 horizontal editorial illustration for an article.

Core idea:
{一句话核心意思}

Visual metaphor and action:
{第一眼看到的场景；角色正在做什么；第二眼发现的关系}

Recurring character:
Use the supplied personal-character reference. Draw the same adult East Asian woman with a jaw-length short bob and airy bangs, pearl-drop earrings, dot eyes, and a tiny neutral deadpan-cute mouth. Keep elongated 7–7.5-head fashion proportions. She wears a softly structured blazer, simple dark top, long A-line skirt, and two-tone flats. She performs the core conceptual action.

Style:
Pure white background. Clean black wax-crayon line drawing with subtle granular tooth, natural pressure variation, and clear edges. Preserve spontaneous human touch without scan dirt. Use orange #F26A21 as the only bright color. No other colors.

Composition:
{主物件、辅助物件和空间关系}
Keep the subject group around 50%–55% of the canvas and preserve at least 45% meaningful white space, including one continuous quiet area and safe margins on every side. Prefer a single scene with a visual twist. When useful, use one continuous, hand-drawn orange line to connect cause, change, and outcome.

Objects:
Draw every object in the same simplified freehand language as the character. Use minimal interior detail. Any nominally straight edge must bow, kink, or wander slightly. Avoid exact parallel lines, perfect circles, perfect rectangles, right angles, even spacing, technical drafting, and rigid geometry.

Text:
No text by default. If essential, use only 1–3 very short labels in clear restrained hand-lettering similar to Figma Hand, never messy.

Negative constraints:
No shadows, grayscale, gradients, paper texture, scan artifacts, graphite smudges, haze, vintage noise, complex background, dense machinery, realistic UI, formal diagram, PPT infographic, commercial vector style, children's illustration, or decorative filler. Do not copy the old example compositions.
```

## 常用局部修正

物件太机械：

```text
Preserve the character, meaning, composition, white-space ratio, and orange accents. Redraw every non-character object with the same loose clean wax-crayon hand as the person. Make straight edges subtly bowed or kinked, circles imperfect, parallel lines slightly divergent, and corners softly irregular. Simplify interior details. Do not add texture to the white background.
```

留白不足：

```text
Preserve the concept and character. Scale the complete subject group down so it occupies about 50%–55% of the canvas. Keep at least 45% meaningful white space, one continuous quiet region, and generous safe margins. Do not add new objects or labels.
```
