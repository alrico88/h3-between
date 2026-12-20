# h3-between

Find the H3 cells along the grid path between two coordinates or two H3
cells.

## Installation

```bash
npm install h3-between
```

or

```bash
bun add h3-between
```

## Usage

Coordinates use GeoJSON order: `[longitude, latitude]`.

```ts
import { getH3CellsBetweenCoordinates } from 'h3-between';

const cells = getH3CellsBetweenCoordinates([-3.7038, 40.4168], [-4.0273, 39.8628], 8);
```

To start with existing H3 cells:

```ts
import { getH3CellsBetweenCells } from 'h3-between';

const cells = getH3CellsBetweenCells(startCell, endCell);
```

The result includes both endpoint cells. H3 resolutions from `0` to `15` are
supported. The path follows H3 grid space and throws a contextual error
(preserving the original error on `error.cause`) for paths that H3 cannot
resolve, such as cells that are too far apart or paths across a pentagon
distortion boundary.

## Development

```bash
bun install
bun run check
bun run coverage
bun run build
```
