# cth_grand_cannon_overwrite

覆盖原版震旦巨炮：

- 目标单位：`wh3_main_cth_art_grand_cannon_0`
- 炮弹弹道：以原版震旦巨炮的 `low` 弹道为基础，弹速 400，最大仰角 45 度；按 45 度理论最远 600m 反推 `gravity=266.6667`。未设置最低仰角，低角解随距离趋近 0 度，表内使用 `minimum_range=0`、`effective_range=600`、`expiry_range=1200`。
- 巨炮门数：`land_units_tables.num_engines` 4 -> 8；炮组人数 `main_units_tables.num_men` 44 -> 88。
- 生命值翻倍：炮组实体与火炮实体都使用专用 key 并把 `hit_points` 翻倍；`bonus_hit_points` 同步 48 -> 96。
- 护甲使用当前原版最高护甲 key：`wh2_main_heavy_metal_160`。
- 移动速度翻倍：炮组和火炮实体的 `walk_speed`、`run_speed`、`charge_speed` 翻倍；`acceleration` 保持原值。
- 近战攻防按原版巨炮 +50，冲锋加成 25。
- 新近战武器 `cthgco_cth_grand_cannon_melee_ap60`：破甲杀伤 +60。
- 新远程武器 `cthgco_cth_grand_cannon_high_1000_750`：保留原版巨炮弹药表现，远程伤害 x2，炮弹飞行速度固定为 400，装填时间固定为 6，弹药 x5；弹道为原版类型的 `low` 分支，`max_elevation=45`、`minimum_range=0`、`effective_range=600`、`expiry_range=1200`。
- 主武器常驻双弹药：`default_projectile` 为普通炮弹，`missile_weapons_to_projectiles_tables` 为同一主武器追加雷神爆炸弹；直伤按亚雷鸣炮爆破弹比例降为普通弹 50%（`88/352`），并添加半径 7 的范围爆炸（`detonation_damage=50.0000`、`detonation_damage_ap=76.0000`）。不再使用 `unit_missile_weapon_junctions`、enable effect、effect bundle 或战役 Lua，因此战役与遭遇战均可直接显示弹药切换。
- 巨炮炮组与炮身专用实体 `fire_arc_close` 改为 180 度。
- 添加抵御冲锋、先锋部署、永不战败、再生，`damage_mod_all=50`，`healing_power=4.0000`。
- 近战/远程自动分为 1000/2000，招募回合 1。
- 追加役农长柄矛手的全部招募建筑许可给原版巨炮。

同时覆盖原版炎霖火箭炮 `wh3_main_cth_art_fire_rain_rocket_battery_0`：

- 派生主武器 `cthgco_cth_fire_rain_rocket_dual`，默认 projectile 使用原版炎霖火箭的专用副本 `cthgco_cth_fire_rain_rocket_standard`，并直接追加末日火箭副弹 `cthgco_cth_fire_rain_warpstorm_doomrocket`；两种弹药共用原版 84 发弹药池，战役与遭遇战均无需脚本或科技解锁。
- 原版炎霖 projectile 与斯卡文末日火箭都使用 `shot_type=artillery_explosive`，但本地 RPFM schema 要求常驻主副弹使用不同 shot type。主弹使用已有 `artillery_canister`；副弹借用无需效果解锁的已有 UI 槽 `artillery_poison`，使火箭炮的两个 shot type 与巨炮的 `artillery_default` / `artillery_explosive` 完全不重叠，规避连续换选两种火炮时切弹按钮沿用上一单位名称的 UI 缓存问题。不再新建 shot type enum，避免战斗切换提示退回 `[PH]Projectile Name` / `[PH]Description` 占位模板。
- 主弹显示为“炎霖火箭”，保留原版弹体、每门每轮 7 枚、伤害与爆炸；副弹显示为“次元风暴末日火箭”，使用斯卡文 `wh2_dlc12_army_abilities_warpstorm_doomrocket` 的弹体、直伤和爆炸。两者各自复制原版死啸者主副弹的有效 display 行，再替换为独立图标、中文名称和描述；基础远程数据由战斗 UI 从实际 projectile 动态生成，description 只追加弹药特性说明。
- `artillery_poison` 在这里仅作为原版已注册的切弹 UI 枚举槽；末日火箭的 `contact_stat_effect` 仍为空，伤害、爆炸、魔法属性和视觉效果均未改为毒素。
- 末日火箭副弹沿用炎霖原版发射弹道与装填：`low`、射程 400、最近射程 40、最大仰角 65、弹速 72、默认重力 `-1`、装填 20 秒、`expiry_range=800`。
- 炎霖炮架改用同一 `grandcannon01` 骨架的单发巨炮动画 `wm_grand_cannon_01_cannon`；主弹以 `projectile_number=7`、`shots_per_volley=1` 一次生成 7 枚，副弹固定为 `projectile_number=1`、`burst_size=1`、`shots_per_volley=1`，因此每门炮每轮只发 1 枚末日火箭。单位保留原版 4 门炮，整队完整齐射仍为 4 枚。
- 末日火箭使用专用 audio projectile：保留原版飞行事件，但设置 `inflight_only_trigger_once_per_volley=true`，并把自定义音频限制的近/远内外并发上限都设为 1，避免同轮多门炮叠加飞行音效造成延迟卡顿。

生成源文件：

- `db/land_units_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/main_units_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/melee_weapons_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/missile_weapons_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/projectiles_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/projectile_shot_type_displays_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/audio_projectiles_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/audio_projectile_limitations_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/projectiles_explosions_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/missile_weapons_to_projectiles_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/mounts_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/battle_entities_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/battlefield_engines_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/land_unit_articulated_vehicles_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/articulation_nodes_in_land_articulated_vehicles_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/first_person_engines_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/unit_attributes_to_groups_junctions_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/land_units_to_unit_abilites_junctions_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/building_units_allowed_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `db/ui_unit_bullet_point_unit_overrides_tables/!!cthgco_grand_cannon_overwrite.tsv`
- `text/db/cthgco_grand_cannon_overwrite_CN.loc.tsv`

输出 pack：

- `mod_output/cth_grand_cannon_overwrite.pack`

说明：普通 DB 追加不会删除原版已有的巨炮招募许可；本 MOD 让它额外获得役农长柄矛手同款建筑许可，因此在常规震旦建筑链中与役农长柄矛手一致，同时原版已有许可若仍被游戏读取也会保留。
