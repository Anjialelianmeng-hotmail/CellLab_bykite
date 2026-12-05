# 数据结构草案

目标：一次定死，后续阶段只增字段不改结构（新增一律给默认值 + 提升 `schemaVersion`）。

## 1. 核心类型

```kotlin
// ---------- 枚举 ----------
enum class CellType { PROTIST, ANIMAL, PLANT, FUNGUS, VIRUS }
enum class VirusShape { ICOSAHEDRAL, HELICAL, TAILED, ENVELOPED }
enum class VirusHost { ANIMAL, PLANT, MICROBE }

enum class StructureCategory { BASIC, ENERGY, MOTILITY, OSMO, ENDOMEMBRANE, MICRO, SPECIAL }
enum class StructureType(val category: StructureCategory, val slots: Float, val maintenance: Float) {
    MEMBRANE(BASIC, 2f, 0.5f), CELL_WALL(BASIC, 6f, 0.8f), CYTOSOL(BASIC, 3f, 0.2f),
    NUCLEUS(BASIC, 6f, 1.0f), NUCLEOLUS(BASIC, 2f, 0.4f), CHROMATIN(BASIC, 3f, 0.3f),
    PLASMID(BASIC, 1f, 0.1f), CAPSULE(BASIC, 4f, 0.6f), PILI(BASIC, 2f, 0.3f),
    FLAGELLUM(BASIC, 3f, 0.7f), CYTOSKELETON(BASIC, 4f, 0.4f),

    MITOCHONDRION(ENERGY, 6f, 1.5f), CHLOROPLAST(ENERGY, 8f, 1.6f), THYLAKOID(ENERGY, 4f, 0.9f),
    HYDROGENOSOME(ENERGY, 4f, 1.2f), CHROMATOPHORE(ENERGY, 5f, 1.0f), ATP_SYNTHASE(ENERGY, 3f, 0.8f),

    PSEUDOPOD(MOTILITY, 3f, 0.6f), CILIA(MOTILITY, 2f, 0.5f), MOTOR_PROTEIN(MOTILITY, 3f, 0.9f),
    PHAGOCYTIC_CUP(MOTILITY, 5f, 1.0f), FOOD_VACUOLE(MOTILITY, 3f, 0.4f),
    TRICHOCYST(MOTILITY, 2f, 0.5f), TOXIN_CYST(MOTILITY, 3f, 0.8f),

    CONTRACTILE_VACUOLE(OSMO, 5f, 0.9f), VACUOLE(OSMO, 7f, 0.6f), ION_PUMP(OSMO, 3f, 1.1f),
    AQUAPORIN(OSMO, 2f, 0.3f), EXCRETORY_PORE(OSMO, 2f, 0.4f), OSMO_SENSOR(OSMO, 2f, 0.3f),

    ENDOPLASMIC_RETICULUM(ENDOMEMBRANE, 5f, 0.8f), GOLGI(ENDOMEMBRANE, 4f, 0.7f),
    LYSOSOME(ENDOMEMBRANE, 3f, 0.5f), PEROXISOME(ENDOMEMBRANE, 3f, 0.5f),
    VESICLE(ENDOMEMBRANE, 2f, 0.3f), SECRETORY_VESICLE(ENDOMEMBRANE, 3f, 0.6f),

    RIBOSOME(MICRO, 2f, 0.3f), PROTEASOME(MICRO, 2f, 0.4f), REPAIR_COMPLEX(MICRO, 3f, 0.8f),
    MOTOR_COMPLEX(MICRO, 2f, 0.6f), STRESS_GRANULE(MICRO, 2f, 0.2f), STABILITY_ORGANELLE(MICRO, 3f, 0.7f),

    WALL_THICKENING(SPECIAL, 5f, 0.7f), HYPHA(SPECIAL, 6f, 1.0f), SPORANGIUM(SPECIAL, 7f, 1.2f),
    GERM_TUBE(SPECIAL, 4f, 0.7f), PLASMODESMATA(SPECIAL, 3f, 0.5f), CUTICLE(SPECIAL, 4f, 0.6f),
    CHITIN_LAYER(SPECIAL, 5f, 0.7f), NODULE(SPECIAL, 6f, 1.1f)
}

enum class Dominance { DOMINANT, RECESSIVE, CODOMINANT }
enum class MutationType { NONE, POINT, DELETION, DUPLICATION, INSERTION, TRANSLOCATION }
enum class DivisionMode { BINARY, BUDDING, MULTIPLE, MITOSIS, MEIOSIS_SPORE, VIRAL, ENDOSPORE, ASYMMETRIC }
enum class ProductSource { MOTHER, TEMPLATE_CELL, NEW_TEMPLATE, MIXED }
enum class DifferentiationType { NONE, NEURAL, MUSCLE, SECRETORY, IMMUNE, GERM }
enum class DeathCause { ENERGY, OSMOTIC, TEMPERATURE, PH, DAMAGE, LYSIS, LASER, ANTIBIOTIC, GENETIC, DIVISION_FAILURE, AGING }
enum class Layer { STRUCTURE, EXPRESSION, ENVIRONMENT, INFECTION }
enum class ToolType { ANTIBIOTIC, RADIATION, LASER, ATP_SUPPLY, GENE_INJECTION, NUTRIENT, INHIBITOR, STAIN, GRADIENT, SAMPLE }
```

## 2. 细胞设计（存档单位）

```kotlin
@Serializable
data class CellDesign(
    val id: String,
    val schemaVersion: Int = 1,
    val name: String,
    val type: CellType,
    val virus: VirusSpec? = null,              // 仅 VIRUS
    val tags: List<String> = emptyList(),
    val favorite: Boolean = false,
    val parentId: String? = null,              // 变体来源
    val createdAt: Long, val updatedAt: Long,
    val params: CellParams,
    val structures: List<StructureInstance> = emptyList(),
    val genome: Genome? = null,
    val differentiation: Differentiation = Differentiation(),
    val division: DivisionConfig = DivisionConfig(),
    val colors: ColorScheme = ColorScheme(),
    val editStability: Float = 100f,           // 保存时结算
    val thumbnailPath: String? = null
)

@Serializable
data class VirusSpec(
    val shape: VirusShape = VirusShape.ICOSAHEDRAL,
    val host: VirusHost = VirusHost.ANIMAL,
    val tailFiberCount: Int = 0
)

@Serializable
data class CellParams(
    val physical: Physical = Physical(),
    val tolerance: Tolerance = Tolerance(),
    val metabolism: Metabolism = Metabolism(),
    val survival: Survival = Survival(),
    val motility: Motility = Motility(),
    val infectivity: Infectivity = Infectivity()
)

@Serializable data class Physical(
    val radius: Float = 0.5f, val membraneThickness: Float = 0.5f,
    val wallStrength: Float = 0f, val volumeCapacity: Float = 100f,
    val internalOsmolality: Float = 0.5f
)
@Serializable data class Tolerance(
    val tempOptimal: Float = 37f, val tempTolerance: Float = 5f,
    val phOptimal: Float = 7f, val phTolerance: Float = 1f,
    val salinityOptimal: Float = 0.5f, val salinityTolerance: Float = 0.2f
)
@Serializable data class Metabolism(
    val basalMetabolism: Float = 1f, val atpCapacity: Float = 100f, val atpStart: Float = 100f,
    val nutrientUptake: Float = 0.5f, val photoRate: Float = 0f,
    val respirationEfficiency: Float = 1f, val wasteRate: Float = 0.1f
)
@Serializable data class Survival(
    val lifespanSec: Float = 600f, val repairRate: Float = 0.05f,
    val damageThreshold: Float = 1f, val editStability: Float = 100f
)
@Serializable data class Motility(
    val speed: Float = 0.5f, val turnRate: Float = 0.5f,
    val chemotaxis: Float = 0.5f, val phagocytosis: Float = 0f, val feedingRadius: Float = 0.6f
)
@Serializable data class Infectivity(
    val receptorAffinity: Float = 0.5f, val entryEfficiency: Float = 0.5f,
    val replicationRate: Float = 0.5f, val lysisBias: Float = 50f, val latencyChance: Float = 0.3f
)

@Serializable
data class StructureInstance(
    val uid: String,
    val type: StructureType,
    val count: Int = 1,
    val size: Float = 1f,           // 0.2..3.0
    val pos: Vec2 = Vec2(0f, 0f),   // 归一化 -1..1（相对半径）
    val efficiencyLevel: Int = 3,   // 1..5
    val damage: Float = 0f,         // 0..1
    val mutation: MutationMark? = null,
    val colorOverride: Int? = null
)
@Serializable data class Vec2(val x: Float, val y: Float)
@Serializable data class MutationMark(val type: MutationType, val note: String = "")
```

## 3. 基因组

```kotlin
@Serializable
data class Genome(
    val loci: List<Locus> = emptyList(),
    val name: String = "未命名基因组",
    val tags: List<String> = emptyList()
)

@Serializable
data class Locus(
    val id: String,
    val name: String,
    val target: GeneTarget,                 // 参数或结构
    val alleles: List<Allele>,
    val activeAllele: Int = 0,
    val promoterStrength: Float = 0.5f,      // 0..1
    val condition: ExpressionCondition? = null,
    val silenced: Boolean = false,
    val editCost: Float = 0f,                // 编辑稳定性消耗
    val locked: Boolean = false
)

@Serializable
data class Allele(
    val symbol: String,                     // 如 "Mb+"
    val dominance: Dominance,
    val effect: Float,                      // -1..+1 相对效应
    val mutation: MutationType = MutationType.NONE,
    val note: String = ""
)

@Serializable
data class ExpressionCondition(
    val kind: ConditionKind,                // TEMPERATURE, PH, LIGHT, NUTRIENT, DAMAGE, INFECTED, HOST, DIFFERENTIATION
    val op: CompareOp,                      // GT, LT, EQ
    val value: Float = 0f,
    val label: String = ""
)
enum class ConditionKind { TEMPERATURE, PH, LIGHT, NUTRIENT, DAMAGE, INFECTED, HOST, DIFFERENTIATION }
enum class CompareOp { GT, LT, EQ }

@Serializable
data class GeneTarget(val kind: TargetKind, val key: String) // PARAM 如 "metabolism.nutrientUptake" / STRUCTURE 如 "CHLOROPLAST"
enum class TargetKind { PARAM, STRUCTURE }
```

显性合并规则（`GeneResolver`）：
```
同一位点：masked = 按显性排序，隐性只有在无显性/共显性等位基因时生效
effect   = 显性: 取显性等位基因 effect
           共显性: 全部共显性 effect 均值
expressionFactor = promoterStrength × conditionFactor × (silenced ? 0 : 1)
param'   = param × (1 + effect × expressionFactor)
```

## 4. 分裂 / 分化 / 配色

```kotlin
@Serializable
data class DivisionConfig(
    val mode: DivisionMode = DivisionMode.BINARY,
    val thresholdAtp: Float = 80f,
    val cooldownSec: Float = 30f,
    val childCount: Int = 2,
    val childSizeRatio: Float = 0.45f,
    val structureInheritRate: Float = 0.9f,
    val geneRecombineRate: Float = 0f,
    val mutationRateModifier: Float = 1f,
    val motherCost: Float = 0.2f,
    val productSource: ProductSource = ProductSource.MOTHER,
    val products: List<ProductSpec> = emptyList(),
    val viralLysis: Boolean = true
)
@Serializable data class ProductSpec(
    val source: ProductSource, val cellId: String? = null,
    val weight: Float = 1f, val count: Int = 1, val sizeRatio: Float = 0.4f
)

@Serializable
data class Differentiation(
    val type: DifferentiationType = DifferentiationType.NONE,
    val irreversible: Boolean = true,
    val revertCostAtp: Float = 0.4f,
    val maintenanceMultiplier: Float = 1f,
    val unlockedSlots: Int = 0
)

@Serializable
data class ColorScheme(
    val body: Int = 0xFF8FD3C7.toInt(),
    val membrane: Int = 0xFF4ECDC4.toInt(),
    val wall: Int = 0xFF9AA76F.toInt(),
    val structures: Map<String, Int> = emptyMap(),   // StructureType.name -> ARGB
    val expressed: Int = 0xFF7BE495.toInt(),
    val silenced: Int = 0xFF6E6E6E.toInt(),
    val mutation: Int = 0xFFFF6B6B.toInt(),
    val stateAlive: Int = 0xFF7BE495.toInt(),
    val stateStarving: Int = 0xFFFFC857.toInt(),
    val stateDying: Int = 0xFFFF8C42.toInt(),
    val stateDead: Int = 0xFF555555.toInt(),
    val stateInfected: Int = 0xFFB388FF.toInt(),
    val stateDividing: Int = 0xFF4FC3F7.toInt(),
    val differentiation: Int = 0xFFFFD166.toInt(),
    val virusCapsule: Int = 0xFFE0E0E0.toInt(),
    val virusEnvelope: Int = 0xFFFFB4A2.toInt(),
    val virusTail: Int = 0xFF90CAF9.toInt(),
    val virusTarget: Int = 0xFFFF7043.toInt(),
    val alpha: Float = 1f,
    val stroke: Boolean = true,
    val glow: Boolean = false,
    val colorBlindSafe: Boolean = false,
    val layerColors: Map<String, Int> = emptyMap()
)
```

## 5. 培养皿（运行时 + 存档）

```kotlin
@Serializable
data class DishSave(
    val id: String, val schemaVersion: Int = 1,
    val name: String, val seed: Long,
    val createdAt: Long, val updatedAt: Long,
    val env: EnvironmentState,
    val designs: List<CellDesign>,       // 快照：投放时用到的设计
    val cells: List<CellSnapshot>,       // 精确位置/状态，用于「继续实验」
    val elapsedSec: Float,
    val records: RecordBundle,
    val thumbnailPath: String? = null
)

@Serializable
data class EnvironmentState(
    val temperature: Float = 37f, val light: Float = 300f, val ph: Float = 7f,
    val salinity: Float = 0.5f, val nutrients: Map<String, Float> = mapOf("glucose" to 1f),
    val o2: Float = 0.8f, val co2: Float = 0.2f, val volume: Float = 100f,
    val nutrientRegen: Float = 0.02f,
    val gradient: GradientSpec? = null,
    val keyframes: List<EnvKeyframe> = emptyList()
)
@Serializable data class GradientSpec(val axis: String = "X", val field: String = "temperature", val from: Float, val to: Float)
@Serializable data class EnvKeyframe(val tSec: Float, val field: String, val value: Float, val loop: Boolean = true)

@Serializable
data class CellSnapshot(
    val id: String, val designId: String, val type: CellType,
    val x: Float, val y: Float, val vx: Float, val vy: Float,
    val radius: Float, val atp: Float, val age: Float, val damage: Float,
    val osmoLoad: Float, val state: String, val deathCause: DeathCause? = null,
    val infection: InfectionState? = null,
    val divisionCooldown: Float = 0f,
    val structures: List<StructureInstance> = emptyList(),
    val genome: Genome? = null,
    val colors: ColorScheme = ColorScheme(),
    val generation: Int = 0
)

@Serializable
data class InfectionState(
    val virusName: String, val phase: String,   // ATTACHED, ENTERED, LATENT, REPLICATING
    val progress: Float, val load: Float
)

@Serializable
data class RecordBundle(
    val countCurve: List<CountSample> = emptyList(),
    val events: List<SimEvent> = emptyList(),
    val toolUses: List<ToolUse> = emptyList()
)
@Serializable data class CountSample(val t: Float, val alive: Int, val dead: Int, val infected: Int, val spores: Int)
@Serializable data class SimEvent(
    val t: Float, val kind: String, val cellId: String?, val x: Float, val y: Float,
    val detail: String = "", val cause: DeathCause? = null
)
@Serializable data class ToolUse(val t: Float, val tool: ToolType, val x: Float, val y: Float, val amount: Float, val result: String = "")
```

## 6. 存档目录布局

```
filesDir/
  cells/{id}.json            细胞设计
  cells/{id}.png             缩略图 256×256
  genes/{id}.json            基因库条目（Locus / List<Locus> / Genome）
  genes/{id}.png             可选缩略图
  dishes/{id}.json           培养皿存档（含 cells 快照与记录）
  dishes/{id}.png            缩略图
  settings.json              画质/配色/色盲模式
  index/cells.json           轻量索引（避免全量反序列化，列表页只读它）
  index/genes.json
  index/dishes.json
```

索引与实体分离：列表页只读索引（名称/类型/标签/时间/缩略图路径），进入详情才读全量 JSON。

## 7. 文本码（导入/导出）

```
CL1.<base64url(deflate(json))>.<crc32 hex 8 位>
```
- `CL1` = 格式版本；`CL1C` 用于单细胞，`CL1G` 用于基因，`CL1D` 用于培养皿。
- 导入流程：校验前缀 → Base64 解码 → Deflate 解压 → CRC 校验 → 反序列化（`ignoreUnknownKeys=true`）→ schema 迁移 → 展示预览 → 确认后入库。
- 长度保护：> 64KB 的文本码拒绝导入并提示。

## 8. 版本迁移

`schemaVersion` 单调递增；`Migrations.migrate(json, from, to)` 负责补默认值。MVP 阶段只在 0→1 时定型，后续阶段新增字段一律给默认值即可，不需要写迁移函数。
