This guide explains how to tune aircraft flight characteristics using Spring RTS engine's flight model. Aircraft flight parameters in Spring are highly sensitive and non-intuitive. This document helps demystify the key tags and provides recommended settings for common aircraft roles.

## 🔧 Key Flight Tags Explained

| Tag | Purpose |
|-----|---------|
| `acceleration` | How quickly the aircraft reaches top speed. |
| `maxAcc` | Responsiveness to heading corrections / path adjustments. |
| `maxVelocity` | The aircraft's top speed. |
| `turnRadius` | Defines how tight the aircraft can turn. Lower = tighter. |
| `wingDrag` | Air resistance. Higher values reduce gliding. |
| `wingAngle` | Lift coefficient. Higher values increase responsiveness and instability. |
| `crashDrag` | Drag applied when crashing. Usually left alone. |
| `maxBank` | Max roll (tilt) angle in turns. Higher = sharper turns. |
| `maxPitch` | Max pitch angle (nose up/down). |
| `verticalSpeed` | Max climb/dive rate. |
| `maxAileron` | Roll speed (affects banking). |
| `maxElevator` | Pitch speed (affects climbing/diving). |
| `maxRudder` | Yaw rate (side-to-side turning). |
 
**Tip:** Small changes in these values can drastically affect aircraft behavior. Tune gradually.

---

## ✈️ Fighter (Fast and Nimble) — `maxVelocity = 14`

```lua
acceleration       = 0.4,
maxAcc             = 1.0,
turnRadius         = 80,
wingDrag           = 0.06,
wingAngle          = 0.08,
crashDrag          = 0.005,
maxBank            = 0.7,
maxPitch           = 0.55,
verticalSpeed      = 3.5,
maxAileron         = 0.012,
maxElevator        = 0.012,
maxRudder          = 0.002,
```

---

## ✈️ Interceptor (Faster Variant) — `maxVelocity = 16`

```lua
acceleration       = 0.42,
maxAcc             = 1.2,
turnRadius         = 90,
wingDrag           = 0.06,
wingAngle          = 0.08,
crashDrag          = 0.005,
maxBank            = 0.72,
maxPitch           = 0.6,
verticalSpeed      = 4.0,
maxAileron         = 0.013,
maxElevator        = 0.013,
maxRudder          = 0.0022,
```

---

## 🛩️ Multirole Strike Fighter — `maxVelocity = 12`

```lua
acceleration       = 0.35,
maxAcc             = 0.9,
turnRadius         = 110,
wingDrag           = 0.065,
wingAngle          = 0.075,
crashDrag          = 0.005,
maxBank            = 0.65,
maxPitch           = 0.5,
verticalSpeed      = 3.2,
maxAileron         = 0.010,
maxElevator        = 0.010,
maxRudder          = 0.0018,
```

---

## 🛫 Bomber — `maxVelocity = 12`

```lua
acceleration       = 0.25,
maxAcc             = 0.7,
turnRadius         = 160,
wingDrag           = 0.07,
wingAngle          = 0.07,
crashDrag          = 0.005,
maxBank            = 0.45,
maxPitch           = 0.4,
verticalSpeed      = 2.5,
maxAileron         = 0.008,
maxElevator        = 0.008,
maxRudder          = 0.0015,
```

---

## 💣 Nuclear Strike Bomber — `maxVelocity = 20`

```lua
acceleration       = 0.5,
maxAcc             = 0.8,
turnRadius         = 220,
wingDrag           = 0.05,
wingAngle          = 0.06,
crashDrag          = 0.005,
maxBank            = 0.5,
maxPitch           = 0.4,
verticalSpeed      = 2.5,
maxAileron         = 0.007,
maxElevator        = 0.007,
maxRudder          = 0.0012,
```

---

## 🔄 Design Philosophy by Role

| Role                | Agility | Turn Radius | Pitch/Bank | Use Case |
|---------------------|---------|-------------|------------|----------|
| Light Fighter       | High    | Tight       | Fast       | Dogfighting, air patrol |
| Interceptor         | Very High | Moderate  | Fast       | Chase and engage faster units |
| Strike Fighter      | Medium  | Medium-Wide | Moderate   | Hit-and-run, mixed AA/AG |
| Bomber              | Low     | Wide        | Slow       | Slow bombing runs, formation flying |
| Nuke Bomber         | Very Low | Very Wide  | Very Slow  | Single-run, precision-speed strike |

---

## 💡 Tuning Tips

- If your aircraft **spins or flips**, reduce `wingAngle` and `maxBank`.
- If it **can't climb**, raise `maxPitch` and `verticalSpeed`.
- If it **overshoots targets**, increase `turnRadius` and lower `maxRudder`.
- If it **feels sluggish**, raise `maxAcc` or `maxAileron`.

---

## 📌 Notes

- These values are empirically tuned — the Spring flight system is not based on real-world physics.
- Always test in-game; behavior can differ with unit mass, size, and weapon aiming.
- AI control can behave badly with extreme values (especially too low `rudder` or too tight `turnRadius` at high speeds).