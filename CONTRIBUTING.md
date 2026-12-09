# Contributing

Thanks for helping improve Atmos.

## Development

1. Use Node.js 24.
2. Install dependencies with `npm ci`.
3. Run `npm run typecheck`.
4. Run `npm run build`.
5. Test the build on a BUSY Bar or BUSY Bar emulator before opening a pull request.

## Pull requests

- Keep the existing app ID unchanged unless the change is intentionally breaking.
- Describe the problem, implementation, and hardware/emulator testing performed.
- Include screenshots or device output for visible display changes.
- Do not include generated `dist/` files unless the project adopts a release-artifact workflow.

## Reporting bugs

Please include the Atmos version, BUSY Bar firmware/API version, reproduction steps, and relevant console output.
