# Web App Low-Level Design

## Responsibility

The Angular application provides the interactive DSNA workspace. Production
assets are built with Node.js and served by nginx on container port `80`.

## Current Structure

The application currently contains route-level pages for:

- Home
- Login
- Profile and profile creation
- Array CRUD visualization
- About and contact

Angular services provide authentication and array visualization API access.

## API Routing

The browser uses same-origin relative URLs:

- Authentication endpoints: `/login`, `/register`, and `/logout`.
- Core API endpoints: `/api/*`.
- Visualization endpoints: `/vis-api/*`.

nginx proxies these paths to the appropriate Docker service. This keeps
container hostnames out of browser code and avoids cross-origin configuration
for the local deployment.

## Planned Workspace Components

- `VisualizerCanvasComponent` renders arrays, nodes, graphs, and active
  comparisons.
- `PlaybackControlsComponent` emits play, pause, step, and reset commands.
- `CodeEditorComponent` optionally supports user-provided algorithms.
- `VisualizationEngineService` manages streaming connections and frame state.
- `WorkspaceApiService` saves and restores workspace configurations.

## Planned State Model

Signals or NgRx may manage:

```text
isPlaying: boolean
currentFrame: number
frames: VisualizationFrame[]
animationSpeed: number
```

The selected state library should be introduced only when playback behavior
requires shared, replayable state across components.

## Rendering Contract

The UI should treat frames as immutable snapshots. Playback controls move a
cursor through the frame list, while the renderer maps the selected frame to
DOM, Canvas, or D3 updates. Streaming and playback should remain separate so a
paused user can continue buffering frames.
