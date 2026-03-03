# UE5 Day 02 — Weapons Data + Switching + Ammo Save (Blueprint)

## What I built
- **Weapon stats from DataTable** (Damage, FireRate, MagSize, ReloadTime, Spread, Pellets, PelletSpread)
- **Weapon switching**: keys **1 / 2 / 3** + **Mouse Wheel Up/Down**
- **Per-weapon ammo saved** (each weapon keeps its own ammo when switching)
- **Fire rate cooldown** (prevents spam)
- **Reload** with reload time from stats
- **HUD**: Weapon name + ammo text

## Controls
- Move: **WASD**
- Look: **Mouse**
- Fire: **Left Mouse Button**
- Reload: **R**
- Switch weapon: **1 / 2 / 3**
- Switch weapon: **Mouse Wheel Up/Down**

## Tech details (Blueprint-only)
- Core BP: `BP_WeaponBase` + `BP_ThirdPersonCharacter`
- Data-driven stats: `DT_Weapons` + `S_WeaponStats`
- Ammo persistence: `AmmoByWeapon` map keyed by `WeaponID`

## How to run
1. Open `DAY2_WeaponsData.uproject` in Unreal Engine 5
2. Press **Play**
3. Switch weapons and verify ammo stays per weapon
