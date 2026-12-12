# props4kalyeah

Stylized 3D props, wearables, and weapons for **KALYEAH!** (Bright Clean Toon art direction, `1 BU = 1.0 m`, LOD0/LOD1/LOD2 game-ready pipeline).

## Target Triangle & Texture Budgets

| Category | Tier | LOD0 Target Tris | Default Texture Res |
| :--- | :--- | :---: | :---: |
| **Wearables** *(hats, masks, goggles, bags, wrist/waist gear)* | Small | 800 – 1,500 | 1024×1024 |
| | Medium | 1,500 – 3,500 | 1024×1024 |
| | Large Hero | 3,500 – 6,000 | 2048×2048 |
| **Weapons** *(primary, melee, throwables)* | Throwable / Simple | 1,000 – 2,500 | 1024×1024 |
| | Standard Handheld | 2,500 – 5,000 | 1024×1024 / 2048×2048 |
| | Hero Articulated | 5,000 – 10,000 | 2048×2048 |
| **General / Skill / Deployable Props** | Small / Clutter | 300 – 1,000 | 1024×1024 |
| | Standard | 1,500 – 4,000 | 1024×1024 |
| | Hero Deployable | 4,000 – 8,000 | 2048×2048 |

- **LOD Chain:** `LOD0` (100%) / `LOD1` (~50%) / `LOD2` (~25%)
- **Per-Prop Package:** `.blend` scene, `.glb` (embedded PBR textures), `.fbx`, `textures/` (PBR maps), and `1280×1280` hero render.

## Prop Catalog

| Prop | Category / Tier | LOD0 Tris | LOD1 / LOD2 | Textures | Preview |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [`stylized_slingshot`](stylized_slingshot/) | Weapon · Standard Handheld (*Tirador*) | 3,496 | 1,748 / 874 | 2048×2048 PBR | ![Stylized Slingshot](stylized_slingshot/08_hero_final_1280.png) |
| [`stylized_ammo_pouch`](stylized_ammo_pouch/) | Wearable · Medium (Waist Bullet Pouch) | 3,434 | 1,716 / 858 | 1024×1024 PBR | ![Stylized Ammo Pouch](stylized_ammo_pouch/08_hero_final_1280.png) |
| [`magical_berry_bush`](magical_berry_bush/) | Hero Environment Prop (Okir Berry Bush) | 7,940 | 3,970 / 1,985 | 2048×2048 PBR + Emissive | ![Magical Berry Bush](magical_berry_bush/08_hero_final_1280.png) |
| [`homemade_branch_slingshot`](homemade_branch_slingshot/) | Weapon · Standard Handheld (Rigged + `Pull_Back` Shape Key) | 4,984 | 2,492 / 1,246 | 2048×2048 PBR | ![Homemade Branch Slingshot](homemade_branch_slingshot/08_hero_final_1280.png) |
| [`inflatable_playhorse`](inflatable_playhorse/) | Hero Deployable Prop (Bouncy Hopper · Rigged + `Bounce_Squash` / `Hop_Stretch` / `Seat_Squish` Shape Keys) | 6,008 | 3,004 / 1,502 | 2048×2048 Glossy PVC PBR + SSS Mask | ![Inflatable Playhorse](inflatable_playhorse/08_hero_final_1280.png) |
