<script setup lang="ts">
import { useElementSize } from '@vueuse/core'
import { computed, ref } from 'vue'

const props = withDefaults(defineProps<{
  /**
   * Show ruler on X axis
   * - true: show on both left and right
   * - 'left': show on left only
   * - 'right': show on right only
   *
   * @default true
   */
  x?: boolean | 'left' | 'right'
  /**
   * Show ruler on Y axis
   * - true: show on both top and bottom
   * - 'top': show on top only
   * - 'bottom': show on bottom only
   *
   * @default true
   */
  y?: boolean | 'top' | 'bottom'

  /**
   * Ruler color
   *
   * @default 'currentColor'
   */
  color?: string

  /**
   * Distance between ticks in pixels
   *
   * @default 10px
   */
  distance?: string

  /**
   * Line width of the ruler ticks
   *
   * @default '6px'
   */
  line?: string
}>(), {
  x: true,
  y: true,
  color: 'currentColor',
  distance: '10px',
  line: '6px',
})

const wrapperRef = ref<HTMLElement | null>(null)
const { width, height } = useElementSize(wrapperRef)

const rulerStyle = computed(() => {
  const targetGap = 10

  // Ensure width is a multiple of (targetGap * 5) for perfect alignment
  const countX = Math.round(width.value / (targetGap * 5)) * 5 || 5
  const gapX = width.value / countX

  const countY = Math.round(height.value / (targetGap * 5)) * 5 || 5
  const gapY = height.value / countY

  const style: Record<string, string> = {
    '--tick-gap-x': `${gapX}px`,
    '--tick-gap-y': `${gapY}px`,
  }

  if (props.color)
    style['--ruler-color'] = props.color

  if (props.distance)
    style['--tick-distance'] = props.distance

  if (props.line)
    style['--line'] = props.line

  return style
})

const showLeft = computed(() => {
  const x = props.x ?? true
  return x === true || x === 'left'
})
const showRight = computed(() => {
  const x = props.x ?? true
  return x === true || x === 'right'
})
const showTop = computed(() => {
  const y = props.y ?? true
  return y === true || y === 'top'
})
const showBottom = computed(() => {
  const y = props.y ?? true
  return y === true || y === 'bottom'
})
</script>

<template>
  <div ref="wrapperRef" class="ruler-wrapper">
    <div class="lines" :style="rulerStyle">
      <div v-if="showTop" class="ruler top" />
      <div v-if="showBottom" class="ruler bottom" />
      <div v-if="showLeft" class="ruler left" />
      <div v-if="showRight" class="ruler right" />
    </div>
    <slot />
  </div>
</template>

<style scoped>
  .ruler-wrapper {
    position: relative;

    > .lines {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;

      --tick-len: var(--line);
      --tick-len-long: calc(var(--line) * 2);
      --line-height: var(--tick-len-long);
      --tick-stops:
        transparent 20%, var(--ruler-color) 20%, var(--ruler-color) calc(20% + 1px), transparent calc(20% + 1px),
        transparent 40%, var(--ruler-color) 40%, var(--ruler-color) calc(40% + 1px), transparent calc(40% + 1px),
        transparent 60%, var(--ruler-color) 60%, var(--ruler-color) calc(60% + 1px), transparent calc(60% + 1px),
        transparent 80%, var(--ruler-color) 80%, var(--ruler-color) calc(80% + 1px), transparent calc(80% + 1px);

      > .ruler {
        position: absolute;
      }
    }

    .ruler.top {
      top: calc(calc(var(--tick-len-long) * -1) - var(--tick-distance));
      left: -1px;
      right: -1px;
      height: var(--line-height);
      background:
        linear-gradient(to right, var(--ruler-color) 1px, transparent 1px) repeat-x,
        linear-gradient(to right, var(--tick-stops)) repeat-x;
      background-size:
        calc(var(--tick-gap-x) * 5) var(--tick-len-long),
        calc(var(--tick-gap-x) * 5) var(--tick-len);
      background-position: bottom left;
    }

    .ruler.bottom {
      bottom: calc(calc(var(--tick-len-long) * -1) - var(--tick-distance));
      left: -1px;
      right: -1px;
      height: var(--line-height);
      background:
        linear-gradient(to right, var(--ruler-color) 1px, transparent 1px) repeat-x,
        linear-gradient(to right, var(--tick-stops)) repeat-x;
      background-size:
        calc(var(--tick-gap-x) * 5) var(--tick-len-long),
        calc(var(--tick-gap-x) * 5) var(--tick-len);
      background-position: top left;
    }

    .ruler.left {
      top: -1px;
      bottom: -1px;
      left: calc(calc(var(--tick-len-long) * -1) - var(--tick-distance));
      width: var(--line-height);
      background:
        linear-gradient(to bottom, var(--ruler-color) 1px, transparent 1px) repeat-y,
        linear-gradient(to bottom, var(--tick-stops)) repeat-y;
      background-size:
        var(--tick-len-long) calc(var(--tick-gap-y) * 5),
        var(--tick-len) calc(var(--tick-gap-y) * 5);
      background-position: top right;
    }

    .ruler.right {
      top: -1px;
      bottom: -1px;
      right: calc(calc(var(--tick-len-long) * -1) - var(--tick-distance));
      width: var(--line-height);
      background:
        linear-gradient(to bottom, var(--ruler-color) 1px, transparent 1px) repeat-y,
        linear-gradient(to bottom, var(--tick-stops)) repeat-y;
      background-size:
        var(--tick-len-long) calc(var(--tick-gap-y) * 5),
        var(--tick-len) calc(var(--tick-gap-y) * 5);
      background-position: top left;
    }
  }
</style>
