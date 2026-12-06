# V3.3 可选组件：点击与拖动反馈

**什么时候用**：观众实际需要识别「谁点哪儿」或「谁在拖」。已经能看清的实录保持原样；图解或重建界面仍然标明「流程示意」。不因有组件就拖长镜头，不用点击环冒充实机操作。

## 接入

把 `Cursor.tsx`、`path.ts` 和 `LICENSE` 一起复制进既有 Remotion 工程，例如 `src/optional/scenes-cursor/`。不需要安装 Scenes 整套依赖。React 和 Remotion 由已有工程提供。

经验证的 REA 用法：光标层的父锚点跟同一个旋钮坐标，`path` 只描述相对旋钮的偏移；按下点、反馈和脱离使用同一镜头帧表。帧数是这个试验的示例，不是每条视频的固定配方。

```tsx
import { Cursor } from "./optional/scenes-cursor/Cursor";

export function SliderPointer({
  shotFrame,
  knobPercent,
  accent,
}: {
  shotFrame: number;
  knobPercent: number;
  accent: string;
}) {
  return (
    <div
      aria-hidden
      style={{
        position: "absolute",
        left: knobPercent + "%",
        top: "50%",
        width: 0,
        height: 0,
        zIndex: 4,
        pointerEvents: "none",
      }}
    >
      <Cursor
        frame={shotFrame}
        clicks={[17, 64]}
        size={53}
        ringColor={accent}
        path={[
          { at: 0, x: 92, y: 56 },
          { at: 7, x: 65, y: 29 },
          { at: 17, x: 0, y: 0 },
          { at: 84, x: 0, y: 0 },
          { at: 93, x: 0, y: 0 },
          { at: 104, x: 63, y: 59 },
          { at: 114, x: 79, y: 71 },
        ]}
      />
    </div>
  );
}
```

将其放进 `position: relative` 的轨道容器，传入与旋钮一致的 `knobPercent`。镜头开始前不要挂载光标；焦点结束后应淡出、离开或切走。普通点击只要一个目标与一个反馈，毋须套拖动轨迹。实际反馈来得较晚时对齐真实状态，不提前亮结果。

## 验收

- 等效手机尺寸先静音看一遍：能否辨认按下目标？结果是否紧跟操作？是否盖住数字？
- 至少抽「按下前」「拖动中」「结果」三帧。若指针与旋钮不同步，先修锚点或帧数，而不是放大点击环。
- REA 同镜头 A/B 样片已在 Remotion 渲染通过。这里只纳入光标反馈，不纳入排行榜剪法、音频改动、近手数值标签，也不声称有公开完播数据。

## 来源

Armonia Scenes，提交 `5911c2f4d8a65ad1dfbe855885e68bf83544ae21`：[Cursor.tsx](https://github.com/armonia/scenes/blob/5911c2f4d8a65ad1dfbe855885e68bf83544ae21/video/src/primitives/Cursor.tsx)、[path.ts](https://github.com/armonia/scenes/blob/5911c2f4d8a65ad1dfbe855885e68bf83544ae21/video/src/primitives/path.ts)。两个上游源文件未修改。随附 MIT 许可。
