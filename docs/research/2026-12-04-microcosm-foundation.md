# LBM-World / Microcosm — Research foundation & design record

Date: 2026-12-04
Status: concept / literature reconnaissance; no solver implementation or benchmark yet.
Language: Chinese with English technical terminology.

## 1. 项目愿景（来自讨论）

建立一个以 Lattice Boltzmann Method (LBM) 为核心的、持续演化的三维计算物理世界。它不是传统沙盒游戏，也不是特定工程问题的 CFD 前后处理器。用户可放置飞机、汽车、房屋、道路、水池、泥土等初始结构或物质，改变环境条件，观察数值方程自行产生的物理现象。低分辨率、半透明体场与材料质感本身可以形成独立的美术风格；不要求照片级渲染，也不要求第一版实时。

- 保留真正的数值物理模型，避免以 falling-sand / cellular automata 的经验局部规则冒充 LBM。
- 共享空间坐标、物理时钟、材料定义、守恒交换接口；优先研究格子方法，但不强制所有场采用同一个碰撞算子。
- 初始可关注空气、气体示踪剂、水、湿土、道路、房屋、固体构件、汽车及飞机模型；云雾和材料破坏是扩展方向。
- 固体不应永远只是不可变边界；长期目标是通过本构关系与应力/损伤决定变形和破碎，而非预制动画。
- 外部重力、周期性入射光及与外界热交换维持受驱动的开放物理系统。
- 不把地貌演化、人工生命、生态系统、文明、世界自动生成或完整游戏设为近期目标。
- AI 可用于可视化细节增强，不能把生成的细节当作物理计算结果或反馈到未经验证的求解器。

Working title: **LBM-World — Microcosm: a computational physical world**.

## 2. 物理一致性：需要保留的科学区分

标准 LBM 的 f_i 是离散速度分布函数，不是真实分子或逐粒子轨迹。Collision/streaming 可以恢复选定的宏观方程；并非自动恢复所有物理定律。固体与液体不仅是黏度不同：固体需要参考构形或变形梯度、弹性剪切刚度、塑性和破坏等本构描述。气液固态稳定性由热力学势及动力学势垒决定，而不是粒子分散造成熵增所以被束缚。恒温恒压下稳定相趋向较低 Gibbs 自由能 G=H-TS。

质量与动量守恒可以作为共享原则：
- ∂ρ/∂t + ∇·(ρu) = 0
- ρ Du/Dt = ∇·σ + ρb
- 物质/材料的应力张量 σ 由相应本构模型决定。

每种格子场可有独立的离散速度、碰撞、源项和时间步。统一是指共享物理状态与守恒的耦合，而不是把所有现象强行塞进 D3Q19 BGK。

### 开放热力学系统

内部不可逆过程产生熵，控制体的熵平衡为 dS/dt = Ṡ_in − Ṡ_out + Ṡ_gen，Ṡ_gen ≥ 0。外部提供可利用能量、物质或结构，并通过热/物质边界交换维持非平衡。系统本身熵不必单调增加；孤立系统总熵非减。机械结构复杂度不能直接等同于热力学熵。等温 LBM 或 entropic LBM 的离散 H 函数也不自动代表完整的物理热力学熵。

建议固定 g = 9.81 m/s² 向下。静止流体需要与重力相容的静水压力初始化；低马赫数温差驱动流可先使用 Boussinesq 近似，适用范围之外另选模型。边界需允许明确的热输入/输出及可选质量通量；地面或地下热边界也要定义。可先使用周期性光照 I(t)=I_max max(0,sin(2π(t−t_sunrise)/P))，参数可调；固定方向只改变强度是有意的简化。P=24 h 为物理参考，而非第一阶段的实时运行承诺。模拟世界需有外界温度或有效天空温度，以及相应散热机制，避免输入能量无端累积。

可预期的耦合链条：短波照射 → 材料吸收 → 升温/传导 → 浮力驱动流动 → 水蒸发与湿空气输运 → 满足饱和和成核/相变条件时发生凝结 → 影响热量与辐射。是否形成可见云、雾或降雨必须由尺度、湿度、冷却条件和微物理闭合决定，不应保证自然出现。20 m 高的域更适合近地雾、蒸汽羽流和局部热对流，不足以表示真实深厚大气云系统。昼夜驱动可能形成周期稳态，而非无限复杂化。

## 3. 技术路线候选

| 模块 | 候选方法 | 近期范围 / 主要风险 |
|---|---|---|
| 单相气流 | 3D D3Q19/D3Q27 LBM；BGK 作基线，MRT/TRT/中心矩或熵稳定方法待评估 | 低 Mach；大 Re 时需要 LES/亚格子闭合、壁面处理和验证 |
| 重力与浮力 | 一致的体力离散；静水初始化；Boussinesq 或热流体模型 | 避免虚假流动和力的离散误差 |
| 温度/热传导 | 多分布函数 thermal LBM 或保守的 FVM/FDM 耦合 | 固体/液体/气体材料界面的热通量匹配；能量闭合 |
| 烟雾/湿度/组分 | Advection–diffusion LBM 或守恒标量输运 | 正性、物种质量守恒；被动示踪剂不是水汽或真实相变 |
| 气液两相 | Free-surface LBM 或 phase-field Allen–Cahn/Cahn–Hilliard LBM | 自由表面近似一般不求解完整气相；真实水/空气密度比、界面厚度、表面张力、稳定性需专项验证 |
| 蒸发/凝结 | 水蒸气输运 + 饱和蒸气压 + 界面质量/潜热交换 | 粗网格下采用亚格子模型；避免能量/水质量凭空生成 |
| 固体 | 第一阶段 voxel 静态/规定运动边界；后续 LBRMT、固体 LBM、MPM/DEM/FEM 对照 | 固体不是高黏度液体；真实刚度和断裂会要求更细时间/空间分辨率 |
| 泥土/泥浆 | 非牛顿屈服应力流体；后续颗粒/多孔/湿润耦合 | 简化高黏性材料不等于验证过的泥浆流变 |
| 光/辐射 | 准稳态 RTE、离散方向、ray tracing、radiosity 或 Monte Carlo；评估辐射 LBM | 短波吸收/散射/透射、长波热辐射应区分；角度分辨率和能量守恒 |
| 全波电磁场 | Maxwell LBM 或 FDTD（独立研究模块） | 可见光波长远小于宏观网格，不应在操场全域解析波振荡；只有特定波段、区域或尺度才考虑 |
| 化学反应 | 保守组分输运 + 局部反应动力学 / stiff ODE | 暂不作为 MVP；反应物、产物、反应热一致 |
| 画面 | 体渲染、等值面、流线、材料着色；以后加入 AI super-resolution | 物理场权威；视觉增强不应改变物理状态或作为科学结果 |
| 调度 | multi-rate stepping；分块与局部嵌套细化 | 耦合同步、跨网格质量/动量/能量通量、移动物体重网格 |

光对于物理世界是独立的辐射能量输运，不只是屏幕渲染。物理吸收需要回写能量方程；例如热辐射边界可用 εσ_SB(T_s⁴−T_env⁴) 的简化净通量模型，需考虑适用几何和视角因子。清晰阴影/反射需要足够角度精度，不可假设 D3Q19 足够。

不要将渲染帧率、每秒格点更新数（LUPS）、数值时间步数和每秒模拟物理时间混为一谈。不同物理场应在统一物理时钟下按各自尺度推进，光在宏观热问题中可近似准稳态。加速昼夜周期会改变热惯性和相似准则；如提供 time-lapse，区分慢速播放/快进和修改物理驱动频率。

## 4. 操场级尺度和资源预算

用户提出比房屋更大、操场级物理世界。以下尺寸是**暂定的设计基准**，不是锁定要求：
- P0 验证域：10 × 10 × 5 m = 500 m³；可先做更小的标准数值测试。
- P1/P2 目标域：100 × 50 × 20 m = 100,000 m³，地面 5,000 m²。
- 更高的空气空间、更大的场地、局部高精度体块均为后续选项。

规则网格：N = ceil(Lx/dx) × ceil(Ly/dx) × ceil(Lz/dx)。
基础参考：FluidX3D 特定无扩展 D3Q19 FP32/FP16 优化实现约 55 bytes/cell，FP32/FP32 约 93 bytes/cell；不是任意 LBM 的通用内存开销。多物理场这里暂用 100–300 bytes/cell 作估算，实际多分布函数、辐射方向/波段、固体状态、缓冲、渲染、AMR、边界及检查点可能使总量明显上升。以下采用十进制 MB/GB。

| dx | 网格维度 | N | 基础55 B/cell | 假设100–300 B/cell |
|---|---|---:|---:|---:|
| 1 m | 100×50×20 | 100,000 | 5.5 MB | 10–30 MB |
| 0.5 m | 200×100×40 | 800,000 | 44 MB | 80–240 MB |
| 0.25 m | 400×200×80 | 6,400,000 | 352 MB | 0.64–1.92 GB |
| 0.10 m | 1000×500×200 | 100,000,000 | 5.5 GB | 10–30 GB |
| 0.05 m | 2000×1000×400 | 800,000,000 | 44 GB | 80–240 GB |

粗全域 0.25–0.5 m 可探索建筑与大范围空气场；汽车特征、机翼、薄墙、轮胎、浅水层、裂纹等未必得到有效分辨。局部细化不只是渲染放大，必须是实际求解网格、保守跨网格交换、时间同步和必要的壁面/界面建模。不能保证全域粗网格下得到准确升力/阻力。

**物理时间算例（不是性能测量）：** 对 U=10 m/s、u_lattice=0.05、dx=0.25 m，单位转换 dt=u_lattice·dx/U=0.00125 s。24 h 需约 69,120,000 步。6.4M cells × 69.12M steps = 4.42368×10^14 cell updates。如果假设完整求解器有效吞吐 1 GLUPS/s，则约需 122.88 h 计算，仅作数量级说明；真实多场吞吐、稳定时间步和硬件未知。采用 0.5 m 网格，在同一速度假设下，34.56M steps × 0.8M cells = 2.7648×10^13 updates，假设同样吞吐则约 7.68 h。实际 Re、Mach、Rayleigh、Prandtl、Weber、Froude、密度比、松弛参数等需逐场景确定。以空气 ν≈1.5×10⁻⁵ m²/s、U=10 m/s、L=100 m 为例 Re≈6.7×10⁷，不能期待粗网格 DNS。

建议采用分层求解：全域粗网格 + 近物体细化，先验证空间细化，再研究多时间步、快过程准稳态、慢过程降阶。追求可观察且稳定的模型，而不是未测试的 real-time 承诺。

## 5. 软件和论文证据（2026-12-04 核对）

以下来源为本轮核对到的公开论文摘要、机构页面和项目文档；没有声称逐篇复现算法或完成全文系统综述。

### 核心 LBM 与尺度
1. FluidX3D, ProjectPhysX. https://github.com/ProjectPhysX/FluidX3D — OpenCL, GPU/CPU, optimized D3Q19, moving geometry voxelization and benchmark data. Source-available, **non-commercial use**; not an unrestricted open-source license. Can study and benchmark per license; do not copy code into a product before checking terms.
2. Autodesk XLB. https://github.com/Autodesk/XLB and https://autodesk.github.io/XLB/ — differentiable 2D/3D LBM; JAX/Warp/Neon, nested multiresolution grids documented. Thermal capability is listed as work in progress in the reviewed README; do not assume production-ready thermal/multiphase/solid functionality.
3. Hu, Y., Han, M. (2026), Review of lattice Boltzmann method in urban wind simulation: Progress, challenges, and outlook. Building and Environment, 113915. https://doi.org/10.1016/j.buildenv.2025.113915 — urban-scale LBM, grid refinement, wall conditions, LES, GPU. Published issue Jan 15 2026.
4. OpenLB https://www.openlb.net/ and Palabos https://palabos.unige.ch/ — additional frameworks to evaluate; module-level support, licenses and performance still need audit.

### Solid / liquid / gas
5. Sun, Y., Rycroft, C. H. (2025), A fully-integrated lattice Boltzmann method for fluid–structure interaction. Journal of Computational Physics 526, 113774. https://doi.org/10.1016/j.jcp.2025.113774 ; accessible record https://escholarship.org/uc/item/85p1c2x2 — LBRMT couples LB fluid to finite-strain solids with a reference map on a single Eulerian grid; validated for deformable solids and many-body contact. Demonstration regime is low to intermediate Reynolds number and small Mach number. Not a complete fracture/phase-change or urban-scale solver.
6. Müller, H., Faust, E., Schlüter, A., Müller, R. (2025), Extending the Lattice Boltzmann Method to non-linear elastodynamics. Computer Methods in Applied Mechanics and Engineering 443, 118076. https://doi.org/10.1016/j.cma.2025.118076 — moment-chain/constitutive forcing, large-deformation tests. Not proof of a combined universal solver.
7. Wang, H., Yuan, X., Liang, H., Chai, Z., Shi, B. (2019), A brief review of the phase-field-based lattice Boltzmann method for multiphase flows. Capillarity 2(3), 33–52. https://doi.org/10.26804/capi.2019.03.01 — phase-field/NS coupling, Allen-Cahn and Cahn-Hilliard formulations.
8. Liang, H., et al. (2019), Axisymmetric lattice Boltzmann model for multiphase flows with large density ratio. International Journal of Heat and Mass Transfer. https://doi.org/10.1016/j.ijheatmasstransfer.2018.09.050 — large density contrasts in axisymmetric cases; do not extrapolate directly to general 3D water-air coupling.

### Heat and light
9. Mendoza, M., Muñoz, J. D. (2010), Three-dimensional lattice Boltzmann model for electrodynamics. Physical Review E 82, 056708. https://doi.org/10.1103/PhysRevE.82.056708 — a dedicated lattice formulation recovers Maxwell equations in materials. Visible light cannot be resolved over the macroscopic domain at 0.25 m grid spacing.
10. Wei, Y., Liu, X., Zhu, K., Huang, Y. (2023), A unified lattice Boltzmann framework for combined radiation-conduction heat transfer. International Journal of Heat and Mass Transfer 200, 123513. https://doi.org/10.1016/j.ijheatmasstransfer.2022.123513 — RTE/energy equation coupled in LB framework, tested 1D–3D, includes scattering. Useful starting point for radiative/thermal coupling. DOI registered 2022, issue Jan 2023.
11. Nee, A., Kim, B., Chamkha, A. J. (2023), Three-dimensional simulation of full conduction-convection-radiation coupling with high Rayleigh numbers. International Journal of Thermal Sciences, 107958. https://doi.org/10.1016/j.ijthermalsci.2022.107958 — GPU hybrid LBM and macroscopic thermal solver, evidence that hybrid models are viable.

### Visualization
12. Xie, Y., Franz, E., Chu, M., Thuerey, N. (2018), tempoGAN: A Temporally Coherent, Volumetric GAN for Super-resolution Fluid Flow. https://arxiv.org/abs/1801.09710 — temporal consistency and synthesized fluid detail from low-resolution input; no guarantee of exact physical fidelity. Optional presentation layer only.

Earlier discussions also mentioned NVIDIA FleX, MPM, Noita, The Powder Toy, artificial life, bioreactive flow, terrain erosion and differentiable inverse design. These are comparison/extension ideas, **not** evidence that they implement this LBM-World project; they are not priority features. Claims about particular game engines, dates, peak throughput or prior papers not reverified here should not be treated as validated project evidence.

## 6. Proposed development milestones (not approved implementation commitments)

M0: Decide hardware, language/backend, license policy, physical fidelity target, world format and unit conversion. Compare independent solver, XLB, OpenLB and FluidX3D (research reference). Record benchmark hardware/versions/configurations.

M1: Baseline D3Q19 single-phase solver, static voxel obstacles, gravity/forcing, open boundaries, a scalar tracer and coarse volumetric display. Initially use small standardized domains rather than a whole stadium. Support pause, deterministic stepping, save/load, and loading simple geometry. Measure mass budget, velocity, density, Mach and throughput. Benchmark Poiseuille, lid-driven cavity, hydrostatic column and cylinder wake.

M2: Thermal coupling and an explicitly budgeted shortwave/longwave radiation model. Static building + water reservoir as first scene (water may initially be a simplified thermal boundary, not a fully simulated liquid). Compare conduction slab, natural convection cavity/Rayleigh-Bénard, and analytical radiation/absorption cases. Test periodic heating with energy ledger. Validate coarse scale at 100 × 50 × 20 m before adding physics indiscriminately.

M3: Water/free surface, then full two-phase coupling if needed; humidity/evaporation/condensation and latent heat budgets. Validate hydrostatics, capillary pressure, dam-break, interface mass and energy conservation. Add road/puddle and visualized mist.

M4: Prescribed moving car/plane and rigid-body feedback; refine near bodies, compare forces and moving-boundary conservation. Explore LBRMT or other solid models with deformation tests. Fracture, soil mechanics and mud/tyre interaction remain separate research projects, not presumed available.

M5: Multiresolution/multirate performance and persistent world; richer material library and optional AI rendering. Advance based on quantitative gates rather than number of features.

Each milestone: document equations, physical units, nondimensional groups, initial/boundary conditions, discretization, convergence/validation, conservation residuals and performance. Include regression cases and distinguish qualitative demonstration vs quantitative prediction. No claim of scientific accuracy until benchmarks converge.

## 7. Suggested world representation (design hypothesis)

World clock and domain: SI units, origin, dimensions, gravity, boundary types and external reservoirs. Grid block manager: base resolution plus optional refined blocks, masks, halos, interpolation/restriction rules. Cell data: fluid populations and macros; phase fractions/species; enthalpy/temperature; solid reference/deformation state where needed; material IDs and constitutive parameters; radiative absorption/emission sources. Fields can be sparse or allocated only where required. Object library defines initial material distributions and geometry, not scripted motion/fragmentation. A scheduler advances modules and applies conservative source/sink transfers. Diagnostics track mass by species, energy including latent heat and mechanical work, momentum/boundary fluxes, and numerical residuals. Record external energy/material injection whenever user changes the world. Renderer reads snapshots; never silently writes back generated details.

## 8. Open questions for the next discussion

- What hardware (GPU model, VRAM, OS) is available? What simulation throughput is acceptable? Is slow playback / offline time-lapse acceptable?
- Do we prioritize uniform LBM methodology or allow hybrid modules where substantially more efficient?
- Which initial demonstrator best captures the concept: outdoor airflow + building + periodic radiation, or coupled air/water/thermal?
- What fidelity is required of car/aircraft forces, mud/soil, water surface and fog? Do not conflate visual quality with quantitative accuracy.
- Which license will govern new source code? Check third-party licenses before integrating anything.
- Does the user want full physical 24 h cycles, a scaled experiment with specified similarity, or both?
- Which materials and boundary exchange mechanisms are essential in the first version?

## 9. Decision record and limitations

Confirmed in conversation: LBM-centered unified physical world, low visual resolution acceptable, fixed gravity, periodically changing external illumination, heat exchange, objects and materials as initial conditions; target larger than a house, potentially a sports-field-size space. User did not demand complete ecology, terrain evolution, or a game. 

Proposed, not confirmed: 100×50×20 m baseline, 0.25–0.5 m coarse grids, roadmap, memory estimates, module split and source selections. No hardware profiling, code implementation, full literature review or empirical feasibility proof yet. The evidence supports individual modules and selected couplings, not an already demonstrated full real-time solid-liquid-gas-radiation engine. This is a research baseline for subsequent discussion and implementation.
