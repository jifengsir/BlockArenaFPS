shader优化
①把 URP/Lit 从强制包含列表里移出（改 ProjectSettings/GraphicsSettings.asset）。这样构建就会改为按材质实际引用、渲染设置和裁剪规则决定要编译哪些变体，不再无条件全编。
②删掉自动加回去的代码（ArenaUpgradeSetup.cs）。否则以后重跑一次场景配置，URP/Lit 又会被写回去，相当于没改。
③确认没删错。地图 LowPolyFPSLite_MAIN.mat 和枪械 Gun_MAT.mat 仍引用 URP/Lit，说明它确实被用到、会被保留；运行时用 Simple Lit 的两处（ArenaSkins.cs、ArenaUtilityEffects.cs）也照常工作。找到体现该优化逻辑的代码片段。
