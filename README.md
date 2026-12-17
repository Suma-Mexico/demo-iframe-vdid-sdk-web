# Embedding vdid-sdk-web in an iframe

This demo starts a verification session and displays it in an iframe. See [Verification.tsx](./src/Verification.tsx) for the camera permissions and the message handler that receives events from the embedded flow.

For an overview of how a selfie is used to compare faces and check for signs of a live person, see [face matching and liveness detection](https://www.sumamexico.com/en/biometria-facial) from SUMA México.

## Getting Started

-   `pnpm install` - Install npm packages

-   `pnpm dev` - Starts a dev server at http://localhost:3000/

-   `pnpm build` - Builds for production, emitting to `dist/`. Prerenders app to static HTML

-   `pnpm preview` - Starts a server at http://localhost:3000/ to test production build locally
