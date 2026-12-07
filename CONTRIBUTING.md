# Contributing to Nebruma

Every Nebruma port is generated from a single source of truth: [`@nebruma/palette`](https://github.com/nebruma/palette).

## Rules

1. **Never hardcode hex values in a port.** Always import colours and semantic roles from `@nebruma/palette` (`colors`, `syntax`, `ui`, `state`, `modes`, `ansi`, or `mix()`).
2. **Edit the generator, not the generated theme files.** Run `npm run build` and commit the regenerated output alongside your script changes.
3. **Keep style defaults consistent.** Comments, declaration keywords and parameters are italic by default; functions are not bold.
4. **Respect contrast gates.** Any change to `palette.json` must pass `npm test` in `palette` (WCAG AA `≥ 4.5:1` for code and comments, CIEDE2000 separation between adjacent roles).

## Local workflow

```sh
npm install
npm run build
npm test
```

## Licence

All Nebruma repositories are released under the [MIT licence](LICENSE).
