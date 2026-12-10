<template>
  <section
    aria-label="Draw to search icons"
    class="drawing-panel"
    tabindex="0"
    @keydown="handleKeydown"
  >
    <header class="drawing-header">
      <div class="drawing-heading">
        <EditIcon decorative />
        <h2>Draw to search</h2>
      </div>

      <button
        aria-label="Close drawing panel"
        class="close-button"
        type="button"
        @click="emit('close')"
      >
        <svg
          aria-hidden="true"
          viewBox="0 0 24 24"
        >
          <path
            d="m6 6 12 12M18 6 6 18"
            fill="none"
            stroke="currentColor"
            stroke-linecap="round"
            stroke-width="2"
          />
        </svg>
      </button>
    </header>

    <p class="drawing-description">
      Sketch an icon to find similar icons.
    </p>

    <div class="drawing-container">
      <div
        class="drawing-pad"
        :class="{ erasing: tool === 'erase' }"
      >
        <div
          v-if="!hasDrawing"
          aria-hidden="true"
          class="drawing-placeholder"
        >
          <div class="placeholder-icon">
            <EditIcon decorative />
          </div>

          <span class="placeholder-title">
            Draw an icon here
          </span>

          <span class="placeholder-description">
            Use your mouse or touch
          </span>
        </div>

        <canvas
          ref="drawingCanvas"
          aria-label="Icon sketch canvas"
          :height="CANVAS_SIZE"
          :width="CANVAS_SIZE"
          @lostpointercapture="endStroke"
          @pointercancel="endStroke"
          @pointerdown="startStroke"
          @pointermove="moveStroke"
          @pointerup="endStroke"
        />
      </div>

      <div
        aria-label="Drawing tools"
        class="drawing-toolbar"
        role="group"
      >
        <div class="toolbar-group">
          <button
            aria-label="Draw"
            :aria-pressed="tool === 'draw'"
            class="tool-button"
            :class="{ active: tool === 'draw' }"
            title="Draw (B)"
            type="button"
            @click="tool = 'draw'"
          >
            <EditIcon decorative />
          </button>

          <button
            aria-label="Erase strokes"
            :aria-pressed="tool === 'erase'"
            class="tool-button"
            :class="{ active: tool === 'erase' }"
            title="Erase (E)"
            type="button"
            @click="tool = 'erase'"
          >
            <svg
              aria-hidden="true"
              viewBox="0 0 24 24"
            >
              <path
                d="m4 15 9-9a2 2 0 0 1 3 0l4 4a2 2 0 0 1 0 3l-7 7H9l-5-5Z"
                fill="none"
                stroke="currentColor"
                stroke-linejoin="round"
                stroke-width="2"
              />
              <path
                d="m9 10 7 7"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              />
            </svg>
          </button>
        </div>

        <div
          aria-hidden="true"
          class="toolbar-divider"
        />

        <div class="toolbar-group">
          <button
            aria-label="Undo"
            class="tool-button"
            :disabled="!undoStack.length || isDrawing"
            title="Undo (Ctrl/⌘ Z)"
            type="button"
            @click="undoStroke"
          >
            <UndoIcon decorative />
          </button>

          <button
            aria-label="Redo"
            class="tool-button"
            :disabled="!redoStack.length || isDrawing"
            title="Redo (Ctrl/⌘ Shift Z)"
            type="button"
            @click="redoStroke"
          >
            <RedoIcon decorative />
          </button>
        </div>

        <div class="toolbar-spacer" />

        <button
          aria-label="Clear drawing"
          class="tool-button clear-button"
          :disabled="!hasDrawing || isDrawing"
          title="Clear drawing (Delete)"
          type="button"
          @click="clearDrawing"
        >
          <TrashIcon decorative />
          <span>Clear</span>
        </button>
      </div>
    </div>

    <footer
      aria-live="polite"
      class="drawing-footer"
    >
      <div class="drawing-status">
        <span
          class="status-indicator"
          :class="{
            loading: indexing || matching,
            error: searchError,
          }"
        />

        <span>{{ statusText }}</span>
      </div>

      <span
        v-if="matchDuration !== null && !matching && !searchError && !indexing"
        class="search-duration"
        :title="`${indexedCount} icons indexed`"
      >
        {{ matchDuration.toFixed(1) }} ms
      </span>
    </footer>

    <div
      v-if="searchError"
      class="drawing-error"
      role="alert"
    >
      <span>{{ searchError }}</span>

      <button
        class="retry-button"
        type="button"
        @click="retrySearch"
      >
        Retry
      </button>
    </div>
  </section>
</template>

<script lang="ts">
import type { SketchIndex } from 'sketch-svg-match'

// Shared between component instances.
const indexCache = new Map<string, SketchIndex>()

const MAX_CACHED_INDEXES = 4
</script>

<script setup lang="ts">
import {
  computed,
  onBeforeUnmount,
  onMounted,
  ref,
  shallowRef,
  triggerRef,
  useTemplateRef,
  watch,
} from 'vue'
import { createIndex, match } from 'sketch-svg-match'
import { KUI_COLOR_TEXT_PRIMARY } from '@kong/design-tokens'
import {
  EditIcon,
  UndoIcon,
  RedoIcon,
  TrashIcon,
} from '../../src/components/solid'

type Point = [number, number]
type Stroke = Point[]
type StrokeSet = Stroke[]
type DrawingTool = 'draw' | 'erase'

const CANVAS_SIZE = 240
const STROKE_WIDTH = 4
const ERASER_RADIUS = 12
const HISTORY_LIMIT = 50
const SEARCH_DELAY = 100
const MATCH_LIMIT = 60

const props = defineProps<{
  iconNames: string[]
}>()

const emit = defineEmits<{
  matches: [names: string[], hasDrawing: boolean]
  close: []
}>()

const drawingCanvas = useTemplateRef<HTMLCanvasElement>('drawingCanvas')

const strokes = shallowRef<StrokeSet>([])
const undoStack = shallowRef<StrokeSet[]>([])
const redoStack = shallowRef<StrokeSet[]>([])

const tool = ref<DrawingTool>('draw')
const isDrawing = ref(false)
const indexing = ref(false)
const matching = ref(false)
const indexedCount = ref(0)
const matchDuration = ref<number | null>(null)
const searchError = ref<string | null>(null)

const hasDrawing = computed(() => strokes.value.length > 0)

const statusText = computed(() => {
  if (searchError.value) return 'Search unavailable'
  if (indexing.value) return 'Preparing icons…'
  if (isDrawing.value) return 'Drawing…'
  if (matching.value) return 'Finding similar icons…'

  return 'Results update as you draw'
})

let activePointerId: number | null = null
let activeStroke: Stroke | null = null
let activeTool: DrawingTool | null = null
let erasedThisGesture = false

let sketchIndex: SketchIndex | null = null
let searchTimer: ReturnType<typeof setTimeout> | undefined
let animationFrame: number | undefined
let resizeObserver: ResizeObserver | undefined
let indexVersion = 0
let disposed = false

const svgFiles = import.meta.glob('../../svg/**/*.svg', {
  query: '?raw',
  import: 'default',
  eager: true,
}) as Record<string, string>

const normalize = (value: string): string =>
  value.toLowerCase().replace(/[^a-z0-9]/g, '')

const svgByName = new Map<string, string>()

for (const [path, svg] of Object.entries(svgFiles)) {
  const basename = path.split('/').pop()?.replace(/\.svg$/, '')

  if (!basename) continue

  const prefix = path.includes('/flags/') ? 'Flag' : ''
  const name = `${prefix}${basename.replace(/icon$/i, '')}Icon`

  svgByName.set(normalize(name), svg)
}

/**
 * Canvas rendering
 */

function resizeCanvas(): void {
  const canvas = drawingCanvas.value

  if (!canvas) return

  const rect = canvas.getBoundingClientRect()

  if (!rect.width || !rect.height) return

  const pixelRatio = window.devicePixelRatio || 1
  const width = Math.round(rect.width * pixelRatio)
  const height = Math.round(rect.height * pixelRatio)

  if (canvas.width !== width || canvas.height !== height) {
    canvas.width = width
    canvas.height = height
  }

  requestDraw()
}

function drawCanvas(): void {
  const canvas = drawingCanvas.value
  const context = canvas?.getContext('2d')

  if (!canvas || !context) return

  // Keep drawing coordinates independent of the display size.
  context.setTransform(
    canvas.width / CANVAS_SIZE,
    0,
    0,
    canvas.height / CANVAS_SIZE,
    0,
    0,
  )

  context.clearRect(0, 0, CANVAS_SIZE, CANVAS_SIZE)

  const strokeColor = getComputedStyle(canvas)
    .getPropertyValue('--drawing-stroke-color')
    .trim() || KUI_COLOR_TEXT_PRIMARY

  context.strokeStyle = strokeColor
  context.fillStyle = strokeColor
  context.lineWidth = STROKE_WIDTH
  context.lineCap = 'round'
  context.lineJoin = 'round'

  for (const stroke of strokes.value) {
    if (!stroke.length) continue

    context.beginPath()

    if (stroke.length === 1) {
      context.arc(
        stroke[0][0],
        stroke[0][1],
        STROKE_WIDTH / 2,
        0,
        Math.PI * 2,
      )

      context.fill()
      continue
    }

    context.moveTo(...stroke[0])

    for (let i = 1; i < stroke.length; i++) {
      context.lineTo(...stroke[i])
    }

    context.stroke()
  }
}

function requestDraw(): void {
  if (animationFrame !== undefined) return

  animationFrame = requestAnimationFrame(() => {
    animationFrame = undefined
    drawCanvas()
  })
}

function pointFromEvent(event: PointerEvent): Point {
  const rect = drawingCanvas.value?.getBoundingClientRect()

  if (!rect?.width || !rect.height) return [0, 0]

  const x = (event.clientX - rect.left) * CANVAS_SIZE / rect.width
  const y = (event.clientY - rect.top) * CANVAS_SIZE / rect.height

  return [
    Math.max(0, Math.min(CANVAS_SIZE, x)),
    Math.max(0, Math.min(CANVAS_SIZE, y)),
  ]
}

/**
 * Drawing history
 */

function cloneStrokes(): StrokeSet {
  return strokes.value.map(stroke =>
    stroke.map(([x, y]): Point => [x, y]),
  )
}

function pushHistory(
  stack: typeof undoStack,
  snapshot: StrokeSet,
): void {
  stack.value = [
    ...stack.value.slice(-(HISTORY_LIMIT - 1)),
    snapshot,
  ]
}

function rememberChange(): void {
  pushHistory(undoStack, cloneStrokes())
  redoStack.value = []
}

function undoStroke(): void {
  if (isDrawing.value || !undoStack.value.length) return

  const previous = undoStack.value[undoStack.value.length - 1]

  pushHistory(redoStack, cloneStrokes())

  undoStack.value = undoStack.value.slice(0, -1)
  strokes.value = previous

  requestDraw()
  scheduleMatch()
}

function redoStroke(): void {
  if (isDrawing.value || !redoStack.value.length) return

  const next = redoStack.value[redoStack.value.length - 1]

  pushHistory(undoStack, cloneStrokes())

  redoStack.value = redoStack.value.slice(0, -1)
  strokes.value = next

  requestDraw()
  scheduleMatch()
}

function clearDrawing(): void {
  if (isDrawing.value) {
    const pointerId = activePointerId

    activePointerId = null
    activeStroke = null
    activeTool = null
    erasedThisGesture = false
    isDrawing.value = false

    const canvas = drawingCanvas.value

    if (pointerId !== null && canvas?.hasPointerCapture(pointerId)) {
      canvas.releasePointerCapture(pointerId)
    }
  }

  if (hasDrawing.value) {
    rememberChange()
  }

  strokes.value = []

  cancelMatch()

  matchDuration.value = null

  requestDraw()

  emit('matches', [], false)
}

/**
 * Erasing
 */

function distanceToSegment(
  point: Point,
  start: Point,
  end: Point,
): number {
  const dx = end[0] - start[0]
  const dy = end[1] - start[1]

  const lengthSquared = dx * dx + dy * dy

  if (!lengthSquared) {
    return Math.hypot(
      point[0] - start[0],
      point[1] - start[1],
    )
  }

  const ratio = Math.max(
    0,
    Math.min(
      1,
      (
        (point[0] - start[0]) * dx +
        (point[1] - start[1]) * dy
      ) / lengthSquared,
    ),
  )

  return Math.hypot(
    point[0] - start[0] - ratio * dx,
    point[1] - start[1] - ratio * dy,
  )
}

function eraseAt(point: Point): void {
  const remaining = strokes.value.filter(stroke =>
    !stroke.some((start, index) =>
      distanceToSegment(
        point,
        start,
        stroke[index + 1] ?? start,
      ) < ERASER_RADIUS,
    ),
  )

  if (remaining.length === strokes.value.length) return

  if (!erasedThisGesture) {
    rememberChange()
  }

  erasedThisGesture = true
  strokes.value = remaining

  requestDraw()
}

/**
 * Pointer events
 */

function startStroke(event: PointerEvent): void {
  if (
    activePointerId !== null ||
    event.button !== 0 ||
    !event.isPrimary
  ) {
    return
  }

  event.preventDefault()

  const canvas = drawingCanvas.value

  if (!canvas) return

  cancelMatch()

  activePointerId = event.pointerId
  activeTool = tool.value
  isDrawing.value = true

  canvas.setPointerCapture(event.pointerId)

  if (activeTool === 'erase') {
    erasedThisGesture = false
    eraseAt(pointFromEvent(event))
    return
  }

  rememberChange()

  activeStroke = [pointFromEvent(event)]

  strokes.value = [
    ...strokes.value,
    activeStroke,
  ]

  requestDraw()
}

function moveStroke(event: PointerEvent): void {
  if (event.pointerId !== activePointerId) return

  const coalescedEvents = event.getCoalescedEvents?.()
  const events = coalescedEvents?.length
    ? coalescedEvents
    : [event]

  if (activeTool === 'erase') {
    for (const pointerEvent of events) {
      eraseAt(pointFromEvent(pointerEvent))
    }

    return
  }

  if (!activeStroke) return

  for (const pointerEvent of events) {
    const point = pointFromEvent(pointerEvent)
    const previous = activeStroke[activeStroke.length - 1]

    // Avoid storing nearly identical points.
    if (
      previous &&
      Math.hypot(
        point[0] - previous[0],
        point[1] - previous[1],
      ) < 0.5
    ) {
      continue
    }

    activeStroke.push(point)
  }

  triggerRef(strokes)

  requestDraw()
}

function endStroke(event: PointerEvent): void {
  if (event.pointerId !== activePointerId) return

  if (event.type === 'pointerup') {
    moveStroke(event)
  }

  activePointerId = null
  activeStroke = null
  activeTool = null
  erasedThisGesture = false
  isDrawing.value = false

  const canvas = drawingCanvas.value

  if (canvas?.hasPointerCapture(event.pointerId)) {
    canvas.releasePointerCapture(event.pointerId)
  }

  scheduleMatch()
}

/**
 * Icon matching
 */

function cancelMatch(): void {
  clearTimeout(searchTimer)

  searchTimer = undefined
  matching.value = false
}

function scheduleMatch(): void {
  cancelMatch()

  if (!hasDrawing.value) {
    matchDuration.value = null

    emit('matches', [], false)

    return
  }

  if (!sketchIndex || indexing.value || isDrawing.value) return

  matching.value = true
  searchError.value = null

  searchTimer = setTimeout(() => {
    searchTimer = undefined

    if (disposed || !sketchIndex || isDrawing.value) {
      matching.value = false
      return
    }

    try {
      const started = performance.now()

      const results = match(sketchIndex, strokes.value, {
        limit: MATCH_LIMIT,
      })

      matchDuration.value = performance.now() - started

      emit(
        'matches',
        results.map(({ id }) => id),
        true,
      )
    } catch (error) {
      console.error('Failed to match icon sketch:', error)

      matchDuration.value = null
      searchError.value = 'Unable to find matching icons.'
    } finally {
      matching.value = false
    }
  }, SEARCH_DELAY)
}

async function buildIndex(): Promise<void> {
  const version = ++indexVersion
  const names = [...new Set(props.iconNames)]
  const cacheKey = JSON.stringify(names)

  cancelMatch()

  sketchIndex = null
  indexing.value = true
  indexedCount.value = 0
  matchDuration.value = null
  searchError.value = null

  try {
    const cached = indexCache.get(cacheKey)

    if (cached) {
      sketchIndex = cached
      indexedCount.value = cached.ids.length

      return
    }

    // Give Vue an opportunity to render the indexing state.
    await new Promise<void>(resolve => setTimeout(resolve, 0))

    if (disposed || version !== indexVersion) return

    const source: Record<string, string> = {}

    for (const name of names) {
      const svg = svgByName.get(normalize(name))

      if (svg) {
        source[name] = svg
      }
    }

    const index = createIndex(source)

    if (disposed || version !== indexVersion) return

    if (indexCache.size >= MAX_CACHED_INDEXES) {
      const oldestKey = indexCache.keys().next().value

      if (oldestKey !== undefined) {
        indexCache.delete(oldestKey)
      }
    }

    indexCache.set(cacheKey, index)

    sketchIndex = index
    indexedCount.value = index.ids.length
  } catch (error) {
    if (disposed || version !== indexVersion) return

    console.error('Failed to build icon index:', error)

    searchError.value = 'Unable to prepare icons for search.'
  } finally {
    if (!disposed && version === indexVersion) {
      indexing.value = false

      if (sketchIndex && hasDrawing.value) {
        scheduleMatch()
      }
    }
  }
}

function retrySearch(): void {
  if (!sketchIndex) {
    void buildIndex()
    return
  }

  scheduleMatch()
}

/**
 * Keyboard shortcuts
 */

function handleKeydown(event: KeyboardEvent): void {
  const target = event.target

  if (
    target instanceof HTMLElement &&
    (
      target.isContentEditable ||
      ['INPUT', 'TEXTAREA', 'SELECT'].includes(target.tagName)
    )
  ) {
    return
  }

  if (isDrawing.value || event.altKey) return

  const key = event.key.toLowerCase()
  const modifier = event.metaKey || event.ctrlKey

  if (modifier && key === 'z') {
    event.preventDefault()

    if (event.shiftKey) {
      redoStroke()
    } else {
      undoStroke()
    }

    return
  }

  if (modifier && key === 'y') {
    event.preventDefault()
    redoStroke()
    return
  }

  if (modifier) return

  switch (key) {
    case 'b':
      event.preventDefault()
      tool.value = 'draw'
      break

    case 'e':
      event.preventDefault()
      tool.value = 'erase'
      break

    case 'delete':
    case 'backspace':
      event.preventDefault()
      clearDrawing()
      break

    case 'escape':
      event.preventDefault()
      emit('close')
      break
  }
}

/**
 * Lifecycle
 */

watch(
  () => [...props.iconNames],
  () => {
    void buildIndex()
  },
)

onMounted(() => {
  resizeCanvas()

  if (drawingCanvas.value) {
    resizeObserver = new ResizeObserver(resizeCanvas)
    resizeObserver.observe(drawingCanvas.value)
  }

  void buildIndex()
})

onBeforeUnmount(() => {
  disposed = true
  indexVersion++

  cancelMatch()

  resizeObserver?.disconnect()

  if (animationFrame !== undefined) {
    cancelAnimationFrame(animationFrame)
  }
})

defineExpose({
  clearDrawing,
})
</script>

<style lang="scss" scoped>
.drawing-panel {
  --drawing-stroke-color: #{$kui-color-text-primary};

  background: $kui-color-background;
  border: $kui-border-width-10 solid $kui-color-border-neutral-weaker;
  border-radius: $kui-border-radius-20;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  min-width: 0;
  padding: $kui-space-50;
  width: 100%;

  &:focus {
    outline: none;
  }

  &:focus-visible {
    outline: 2px solid $kui-color-text-primary;
    outline-offset: 2px;
  }
}

.drawing-header {
  align-items: center;
  display: flex;
  gap: $kui-space-30;
  justify-content: space-between;
}

.drawing-heading {
  align-items: center;
  color: $kui-color-text;
  display: flex;
  gap: $kui-space-30;

  h2 {
    font-size: $kui-font-size-50;
    font-weight: 600;
    line-height: 1.4;
    margin: $kui-space-0;
  }

  svg {
    color: $kui-color-text-primary;
    flex-shrink: 0;
    height: 20px;
    width: 20px;
  }
}

.close-button {
  align-items: center;
  background: transparent;
  border: $kui-border-width-0;
  border-radius: $kui-border-radius-20;
  color: $kui-color-text-neutral-weak;
  cursor: pointer;
  display: flex;
  flex-shrink: 0;
  height: 28px;
  justify-content: center;
  padding: $kui-space-0;
  width: 28px;

  svg {
    height: 16px;
    width: 16px;
  }

  &:hover {
    background: $kui-color-background-neutral-weakest;
    color: $kui-color-text;
  }

  &:focus-visible {
    outline: 2px solid $kui-color-text-primary;
  }
}

.drawing-description {
  color: $kui-color-text-neutral-weak;
  font-size: $kui-font-size-30;
  line-height: 1.5;
  margin: $kui-space-20 $kui-space-0 $kui-space-50;
}

.drawing-container {
  border: $kui-border-width-10 solid $kui-color-border-neutral-weaker;
  border-radius: $kui-border-radius-20;
  overflow: hidden;
}

.drawing-pad {
  aspect-ratio: 1;
  background-color: $kui-color-background-neutral-weakest;
  background-image: radial-gradient(
    $kui-color-border-neutral-weak 0.75px,
    transparent 0.75px
  );
  background-position: center;
  background-size: 16px 16px;
  isolation: isolate;
  overflow: hidden;
  position: relative;
  width: 100%;

  canvas {
    cursor: crosshair;
    display: block;
    height: 100%;
    inset: 0;
    position: absolute;
    touch-action: none;
    width: 100%;
    z-index: 1;
  }

  &.erasing canvas {
    cursor: cell;
  }
}

.drawing-placeholder {
  align-items: center;
  display: flex;
  flex-direction: column;
  gap: $kui-space-20;
  inset: 0;
  justify-content: center;
  padding: $kui-space-40;
  pointer-events: none;
  position: absolute;
  text-align: center;
  user-select: none;
}

.placeholder-icon {
  align-items: center;
  background: $kui-color-background;
  border: $kui-border-width-10 solid $kui-color-border-neutral-weaker;
  border-radius: 12px;
  color: $kui-color-text-neutral-weak;
  display: flex;
  height: 48px;
  justify-content: center;
  margin-bottom: $kui-space-20;
  width: 48px;

  svg {
    height: 24px;
    width: 24px;
  }
}

.placeholder-title {
  color: $kui-color-text;
  font-size: $kui-font-size-30;
  font-weight: 500;
}

.placeholder-description {
  color: $kui-color-text-neutral-weak;
  font-size: $kui-font-size-30;
}

.drawing-toolbar {
  align-items: center;
  background: $kui-color-background;
  border-top: $kui-border-width-10 solid $kui-color-border-neutral-weaker;
  display: flex;
  flex-wrap: wrap;
  gap: $kui-space-20;
  min-height: 48px;
  padding: $kui-space-20;
}

.toolbar-group {
  align-items: center;
  display: flex;
  flex-shrink: 0;
  gap: $kui-space-10;
}

.toolbar-divider {
  background: $kui-color-border-neutral-weaker;
  flex-shrink: 0;
  height: 20px;
  width: 1px;
}

.toolbar-spacer {
  flex: 1;
}

.tool-button {
  align-items: center;
  background: transparent;
  border: $kui-border-width-10 solid transparent;
  border-radius: $kui-border-radius-20;
  box-sizing: border-box;
  color: $kui-color-text-neutral-weak;
  cursor: pointer;
  display: flex;
  flex-shrink: 0;
  height: 32px;
  justify-content: center;
  padding: $kui-space-0;
  transition:
    background-color 120ms ease,
    border-color 120ms ease,
    color 120ms ease;
  width: 32px;

  svg {
    flex-shrink: 0;
    height: 18px;
    width: 18px;
  }

  &:hover:not(:disabled) {
    background: $kui-color-background-neutral-weakest;
    color: $kui-color-text;
  }

  &:focus-visible {
    outline: 2px solid $kui-color-text-primary;
    outline-offset: 1px;
  }

  &:disabled {
    cursor: default;
    opacity: 0.35;
  }

  &.active {
    background: $kui-color-background-neutral-weakest;
    border-color: $kui-color-text-primary;
    color: $kui-color-text-primary;
  }
}

.clear-button {
  font-size: $kui-font-size-30;
  gap: $kui-space-20;
  padding: $kui-space-0 $kui-space-20;
  width: auto;

  svg {
    height: 16px;
    width: 16px;
  }
}

.drawing-footer {
  align-items: center;
  color: $kui-color-text-neutral-weak;
  display: flex;
  flex-wrap: wrap;
  font-size: $kui-font-size-30;
  gap: $kui-space-30;
  justify-content: space-between;
  min-height: 20px;
  padding-top: $kui-space-40;
}

.drawing-status {
  align-items: center;
  display: flex;
  gap: $kui-space-20;
}

.status-indicator {
  background: $kui-color-text-neutral-weak;
  border-radius: 50%;
  flex-shrink: 0;
  height: 6px;
  width: 6px;

  &.loading {
    animation: status-pulse 1.2s ease-in-out infinite;
    background: $kui-color-text-primary;
  }

  &.error {
    background: currentColor;
  }
}

.search-duration {
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.drawing-error {
  align-items: center;
  background: $kui-color-background-neutral-weakest;
  border: $kui-border-width-10 solid $kui-color-border-neutral-weaker;
  border-radius: $kui-border-radius-20;
  color: $kui-color-text;
  display: flex;
  font-size: $kui-font-size-30;
  gap: $kui-space-30;
  justify-content: space-between;
  margin-top: $kui-space-30;
  padding: $kui-space-30;
}

.retry-button {
  background: transparent;
  border: $kui-border-width-0;
  color: $kui-color-text-primary;
  cursor: pointer;
  flex-shrink: 0;
  font: inherit;
  font-weight: 500;
  padding: $kui-space-10;

  &:hover {
    text-decoration: underline;
  }

  &:focus-visible {
    outline: 2px solid $kui-color-text-primary;
  }
}

@keyframes status-pulse {
  0%,
  100% {
    opacity: 1;
  }

  50% {
    opacity: 0.3;
  }
}

@media (prefers-reduced-motion: reduce) {
  .status-indicator {
    animation: none;
  }

  .tool-button {
    transition: none;
  }
}
</style>