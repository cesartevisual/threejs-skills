# Fiber 9 and 10 Renderer Setup

## Start with the installed stack

Read the manifest and lockfile for the resolved versions of `@react-three/fiber`, `react`, `react-dom`, `three`, `@react-three/drei`, `@react-three/postprocessing`, and `@react-three/rapier`. Check peer ranges and the installed exports, including the `Canvas` or `createRoot` import used in each view. Keep the installed versions and renderer entries unless the user requests a change.

## Fiber 9

Fiber 9 creates a `WebGLRenderer` by default and configures it through `Canvas`'s `gl` prop. For a Fiber 9 app intentionally using WebGPU, supply an async `gl` factory, import `WebGPURenderer` and node materials from `three/webgpu`, and register the node materials you use with `extend`.

```jsx
import { Canvas, extend } from '@react-three/fiber'
import { MeshBasicNodeMaterial, WebGPURenderer } from 'three/webgpu'

extend({ MeshBasicNodeMaterial })

export default function Scene() {
  return (
    <Canvas
      gl={async (props) => {
        const renderer = new WebGPURenderer(props)
        await renderer.init()
        return renderer
      }}
    >
      <mesh position={[0, 0, -3]}>
        <boxGeometry />
        <meshBasicNodeMaterial />
      </mesh>
    </Canvas>
  )
}
```

See the [Fiber 9 migration guide](https://github.com/pmndrs/react-three-fiber/blob/master/docs/tutorials/v9-migration-guide.mdx) for TypeScript JSX registration and the factory's constructor types.

## Fiber 10 beta.1

| Check | What to inspect |
| --- | --- |
| Canvas entry | `Canvas` and `createRoot` from `@react-three/fiber` use `WebGPURenderer`, with a WebGL2 backend when WebGPU is unavailable. `@react-three/fiber/legacy` uses `WebGLRenderer`. |
| Renderer-specific dependencies | Audit both directions before switching entries. Check GLSL `ShaderMaterial`, `RawShaderMaterial`, `onBeforeCompile`, `postprocessing` and its Fiber bindings, and shader-based Drei components. They require `/legacy` unless ported or replaced. On the default entry, incompatible GLSL materials render blank with a development warning and `onBeforeCompile` is ignored. The WebGL2 fallback has the same material restrictions. Node materials require the default entry and throw on `/legacy`. |
| Canvas settings | The default entry throws for `gl={...}` and the top-level `shadows` prop. Pass settings via `renderer={{ … }}` on the default entry and `gl` on `/legacy`. The `linear`, `flat`, `colorSpace`, and `toneMapping` Canvas props are removed. Configure the equivalent renderer settings as needed. |
| Hooks and types | Hooks from `@react-three/fiber` work under either entry. `state.gl` aliases `state.renderer`; prefer `state.renderer` in new code. Shared libraries type against `@react-three/fiber/extension` for the renderer union. |
| Frame callbacks | `useFrame` no longer exposes `state.clock`. Use its `delta`, `elapsed`, or `state.time` as appropriate. The `physics` phase steps at 1/60 s. Negative numeric priorities run in reverse order relative to Fiber 9. Use phases or `before` and `after` for explicit ordering. |
| Updates and postprocessing | Replace the reconciler's `onUpdate` prop with an effect, ref callback, or `useFrame`. Import `useRenderPipeline` from `@react-three/tsl`; pass `{ persist: true }` as the third argument when the pipeline should outlive the component. |
| Removed entry | Beta.1 removes `@react-three/fiber/webgpu`. The ESLint rule `no-removed-imports` rewrites obsolete imports when run with `--fix`. |

See the [Fiber 10 migration guide](https://github.com/pmndrs/react-three-fiber/blob/v10/docs/migration/v10.mdx) and the [Fiber 10 beta.1 release notes](https://github.com/pmndrs/react-three-fiber/releases/tag/v10.0.0-beta.1).

## Companion packages

Check the installed exports and peer ranges before relying on WebGPU support in Drei v11 or Rapier. Track Drei v11 WebGPU support for [`Text`](https://github.com/pmndrs/drei/issues/2588), [`MeshDiscardMaterial`](https://github.com/pmndrs/drei/issues/2660), and [`BlurPass`](https://github.com/pmndrs/drei/issues/2811). Follow [Rapier 3.0 compatibility tracking](https://github.com/pmndrs/react-three-rapier/issues/789) for Fiber 10 and test against the exact installed version.
