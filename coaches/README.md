# Rive Coach Character Contract (`.riv`)

Drop compiled Rive animation binaries into `public/coaches/` with these exact filenames and register each exported ID in `public/coaches/manifest.json` (so missing `.riv` files never trigger 404 probe requests):

- `public/coaches/napoleon.riv`
- `public/coaches/saladin.riv`
- `public/coaches/hannibal.riv`

Example `public/coaches/manifest.json` once Napoleon and Saladin `.riv` files are exported:

```json
{
  "available": ["napoleon", "saladin"]
}
```

## Required State Machine & Inputs

- **State Machine name:** `CoachStateMachine`
- **Base layer:** Subtle continuous blinking & breathing loop
- **Trigger inputs:**
  - `idle` (relaxed confident posture, subtle breathing/blinking)
  - `greeting` (welcoming smile with open-palm wave on load/switch)
  - `thinking` (focused tactical gaze with hand on chin/beard during evaluation)
  - `good_move` (enthusiastic grin, thumbs-up or approving nod on Best/Great/Brilliant)
  - `blunder` (concerned/surprised brow + caution/forehead hand gesture on Blunder or `> 2.0` eval drop)
- **Optional Numeric input:**
  - `state` (`0 = idle`, `1 = greeting`, `2 = thinking`, `3 = good_move`, `4 = blunder`)

When a coach ID is not listed in `manifest.json`, `RiveCoachCanvas` skips WASM/network `.riv` loading cleanly with zero 404 errors and renders the transparent flat-2D WebP sprite sheet with code-driven spring-bounce transitions.
