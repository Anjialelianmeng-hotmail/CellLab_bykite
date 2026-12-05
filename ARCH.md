# 渲染与架构分工

## 1. 一句话

Compose 负责「可点、可滚、可输入」的一切；SurfaceView/Canvas 负责「每帧都在变」的一切。两者共享同一个 `WorldTransform` 与同一个 `CellRenderer`，保证预览、缩略图、培养皿、存档图四者视觉一致。

## 2. 分工表

| 能力 | Compose | SurfaceView + Canvas |
|---|---|---|
| 页面布局、导航、滚动列表 | ✅ | — |
| 参数面板、滑块、下拉、开关 | ✅ | — |
| 结构槽位列表、基因位点表格 | ✅ | — |
| 数据预览表格/折线图 | ✅（Compose Canvas 画曲线） | — |
| 细胞图形预览（缩放/拖拽/点选/拖动结构） | 外层容器 + 手势互斥 | ✅ `CellPreviewView` |
| 培养皿模拟（细胞运动/结构/环境梯度/感染） | HUD 叠加层 | ✅ `DishSurfaceView` |
| 缩略图生成 | 触发与展示 | ✅ 复用 `CellRenderer` 离屏绘制 |
| 事件时间线拖动 | ✅ | 指示相机跳转 |

**手势归属**：SurfaceView 区域内的所有触摸由 SurfaceView 自己消费（缩放/平移/点选/拖动结构），Compose 只在外层用 `AndroidView` 占位，不做嵌套滚动。面板用手势区外的区域，避免抢事件。

## 3. 线程与数据流

```
        ┌──────────── Compose (UI 线程) ────────────┐
        │ ViewModel: StateFlow<UiState>             │
        │  - 编辑态 CellDesign（草稿）                │
        │  - 选择态 selection                        │
        └───────────▲──────────────┬───────────────┘
            快照/事件 │              │ 命令（增删结构、改颜色、切图层、投工具）
        ┌───────────┴──────────────▼───────────────┐
        │ SimRenderThread（独立线程，优先级 -10）      │
        │  loop: step(dt×speed) → snapshot → draw   │
        │  持有可变 SimWorld，绝不外泄                  │
        └──────────────────────────────────────────┘
```

- `CellPreviewView`：无持续模拟，仅「状态变化 → invalidate」重绘；缩放/平移状态在 view 内部。
- `DishSurfaceView`：`SurfaceHolder.lockCanvas()` 循环，目标帧率 60/45/30/15（按设置与性能自动降级）。
- 快照发布：每 100ms 生成一次不可变 `WorldSnapshot`（仅 UI 需要的字段 + 选中细胞完整信息），`AtomicReference` 交换；UI 用 `collectAsState` 消费。**不在 UI 线程读 SimWorld。**
- 命令通道：`Channel<SimCommand>`（无锁 MPSC），模拟线程在每个 tick 开头批量消费。
- 暂停：`speed=PAUSED` 时仍绘制（不 step），保证可以点选与查看。

## 4. 坐标系统（唯一实现）

```kotlin
// 世界单位：细胞基准半径 = 1.0。世界坐标原点 = 预览中心 / 培养皿中心。
data class ViewTransform(val scale: Float, val panX: Float, val panY: Float) {
    fun worldToScreen(wx: Float, wy: Float) = Offset(wx * scale + panX, wy * scale + panY)
    fun screenToWorld(sx: Float, sy: Float) = Vec2((sx - panX) / scale, (sy - panY) / scale)
}
```

- `scale` 单位：px / 世界单位；初始让半径 1.0 的细胞占屏宽 ~45%。
- **点选判定**在 view 内部完成（屏幕坐标 → 世界坐标 → 距离/角度判定），只把命中的 `uid` 通过回调抛给 Compose。
- 结构拖拽：拖动时结构位置限制在 `r ≤ 1.0` 的圆内（clamp），抬手时回调 `onStructureMoved(uid, Vec2)`。
- Compose 若需要在预览上叠 HUD（如选中结构的标签），用 view 暴露的 `transformSnapshot`（`StateFlow`）换算，不重复推导。

## 5. 绘制管线

`CellRenderer.draw(canvas, design, transform, lod, layer, highlight)`

1. 底色填充（body 色，alpha 可调）
2. 膜/壁（视 `wallStrength` 决定是否画双层；`stroke` 开关）
3. 结构：按 `pos` 与 `size` 画程序化形状（圆/椭圆/圆角矩形/聚合椭圆/棒状/波浪），每类一个有 `ShapeFactory`
4. 状态叠加：损伤裂纹、感染紫晕、分裂中双轮廓、突变标记点
5. 高亮层：选中结构描边 + 外发光（`glow` 开启时用 `BlurMaskFilter`，关闭时用两层描边替代）
6. 剖面视图：在细胞内画一条斜切缝（模式：`FULL` / `TRANSPARENT` / `CROSS_SECTION`）
7. 基因表达层：按 `GeneResolver` 结果给结构叠 `expressed/silenced/mutation` 色
8. LOD：
   - `r_px ≥ 14`：全部结构 + 细节
   - `6 ≤ r_px < 14`：膜/壁 + 主要结构（数量限 6 个）
   - `r_px < 6`：单色圆点 + 状态环

培养皿额外层：
- 环境梯度层：低分辨率离屏 Bitmap（128×128）缓存，参数变化才重绘
- 感染层：只画感染标记与连线
- 结构层：正常细胞渲染

## 6. 缩略图

```kotlin
fun renderThumbnail(design: CellDesign, size: Int = 256): Bitmap  // 白/暗底 + 居中 + alpha
```
- 与预览共用 `CellRenderer`，`lod = FULL`，不画选中高亮。
- 保存细胞/培养皿时同步生成，PNG 落盘；列表页只读 PNG。
- 截面：建议在后台 `Dispatchers.Default` 生成，避免首帧卡顿。

## 7. 工程结构

```
app/src/main/java/com/kite/cellab/
  MainActivity.kt
  nav/Routes.kt, AppNavHost.kt
  model/        // 纯 Kotlin，无 Android 依赖，可 JVM 单测
    CellDesign.kt, Enums.kt, Genome.kt, Division.kt, Colors.kt, Dish.kt
  rules/        // 纯 Kotlin 规则引擎
    CompatRules.kt, Occupancy.kt, GeneResolver.kt, Stability.kt, Mutation.kt
  sim/          // 纯 Kotlin 模拟
    SimWorld.kt, SimCell.kt, Environment.kt, VirusSystem.kt, EventLogger.kt, ObjectPool.kt
  render/
    CellRenderer.kt, ShapeFactory.kt, ViewTransform.kt, RenderLod.kt, Thumbnailer.kt
  view/
    CellPreviewView.kt, DishSurfaceView.kt, SimRenderThread.kt, GestureHandler.kt
  data/
    CellRepository.kt, GeneRepository.kt, DishRepository.kt, SettingsStore.kt
    Codec.kt (文本码), Migrations.kt
  ui/
    start/, creator/, dish/, library/, settings/, common/
  ui/theme/
app/src/test/java/com/kite/cellab/   // JVM 单测：rules + sim
```

依赖新增（阶段 1 一次性加）：
```kotlin
implementation("androidx.navigation:navigation-compose:2.7.7")
implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.6.3")
implementation("androidx.datastore:datastore-preferences:1.1.1")
implementation("androidx.compose.material:material-icons-extended")
kotlin("plugin.serialization") version "1.9.24"   // root build.gradle.kts
```

## 8. 性能预算与降级

| 指标 | 目标 | 降级手段 |
|---|---|---|
| 培养皿细胞数 | 500 @30fps（中端）/ 200 @60fps | LOD、降帧、只画点 |
| 单帧绘制耗时 | < 12ms（200 细胞，60fps） | 结构数上限、分层跳过、路径复用 |
| 内存 | < 180MB PSS | 对象池、缩略图仅 256px、快照复用 |
| 分配 | 绘制循环内 0 分配 | 预分配 Path/Paint/RectF，`SimCell` 池化 |
| 存档 | 单细胞 JSON < 30KB | 索引分离、缩略图 PNG 质量 85 |

自动降级：连续 30 帧超时 → 关结构细节；仍超时 → 降到 30fps；仍超时 → 只画点。设置里可关闭自动降级（固定档位）。

## 9. 风险与对策

| 风险 | 对策 |
|---|---|
| 结构绘制样式过多导致开发量大 | 一形状一工厂 + 参数化，先支持 5 种基础形状组合，阶段 8 补细节 |
| 基因→结构联动规则爆炸 | `GeneTarget` 只允许指向「参数键」或「结构类型」，规则集中在一张表 |
| 模拟线程与 UI 状态不一致 | 单向下行快照 + 上行命令队列，禁止共享可变对象 |
| 存档膨胀 | 索引/实体分离；培养皿只存快照不存历史帧 |
| 无真机测试 | 纯 Kotlin 逻辑跑 JVM 单测；UI 用编译 + 截图式人工验收清单 |
