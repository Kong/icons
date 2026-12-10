<template>
  <PageHeader
    v-model:search="searchQuery"
    @toggle-draw="toggleDrawing"
  />
  <div class="sandbox-layout">
    <div
      class="sandbox-container"
      :class="{ 'drawing-open': drawingOpen }"
    >
      <aside
        aria-label="Sketch search"
        class="sidebar-slot"
      >
        <Transition name="drawer">
          <SketchSearch
            v-if="drawingOpen"
            ref="sketchSearch"
            :icon-names="allComponents.map(icon => icon.name)"
            @close="toggleDrawing"
            @matches="onSketchMatches"
          />
        </Transition>
      </aside>
      <main class="results-panel">
        <template v-if="hasResults">
          <div
            v-for="(icons, type) in groupedComponents"
            :key="type"
            class="icon-container"
          >
            <h2>
              {{ drawingOpen && sketchHasDrawing ? 'Similar' : formatType(type) + ' Icons' }}
              <span class="counts">
                ({{ icons.length }})
              </span>
            </h2>

            <div class="icon-grid">
              <SandboxIcon
                v-for="icon in icons"
                :key="icon.name"
                :icon="icon.component"
                :title="icon.title"
              />
            </div>
          </div>
        </template>

        <KEmptyState
          v-else
          :message="drawingOpen && sketchHasDrawing ? 'Try another sketch.' : 'No icons match your query. Try searching again.'"
          title="No Results Found."
        >
          <template #icon>
            <solidIcons.FileEmptyIcon decorative />
          </template>

          <template #action>
            <KButton @click="drawingOpen && sketchHasDrawing ? sketchSearch?.clearDrawing() : searchQuery = ''">
              {{ drawingOpen && sketchHasDrawing ? 'Clear Drawing' : 'Clear Search' }}
            </KButton>
          </template>
        </KEmptyState>
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import PageHeader from '../components/PageHeader.vue'
import SandboxIcon from '../components/SandboxIcon.vue'
import SketchSearch from '../components/SketchSearch.vue'
import * as solidIcons from '../../src/components/solid'
import * as multiColorIcons from '../../src/components/multi-color'
import * as flagIcons from '../../src/components/flags'
import { COUNTRY_CODES } from '../constants/countries'
import type { Country } from '../types'

const searchQuery = ref('')
const drawingOpen = ref(false)
const sketchSearch = ref<InstanceType<typeof SketchSearch> | null>(null)
const sketchHasDrawing = ref(false)
const sketchMatches = ref<string[]>([])

function onSketchMatches(names: string[], hasDrawing: boolean) {
  sketchMatches.value = names
  sketchHasDrawing.value = hasDrawing
}

function toggleDrawing() {
  drawingOpen.value = !drawingOpen.value
  sketchHasDrawing.value = false
  sketchMatches.value = []
  if (drawingOpen.value) searchQuery.value = ''
}

// precompute country map once
const countryMap = new Map(COUNTRY_CODES.map((c: Country) => [c.code.toUpperCase(), c.name]))

const allComponents = computed(() => {
  const componentList = []

  const addIcons = (icons: Record<string, any>, type: string) => {
    for (const [name, component] of Object.entries(icons)) {
      componentList.push({ type, name, component, keywords: [], title: '' })
    }
  }

  addIcons(solidIcons, 'solid')
  addIcons(multiColorIcons, 'multi-color')

  for (const [key, component] of Object.entries(flagIcons)) {
    const match = /Flag(.*?)Icon/.exec(key)
    const code = match?.[1]?.toUpperCase()
    const countryName = code && countryMap.get(code)

    componentList.push({
      type: 'flags',
      name: key,
      component,
      keywords: countryName ? [countryName.toLowerCase()] : [],
      title: countryName || '',
    })
  }

  return componentList
})

const filteredComponents = computed(() => {
  if (drawingOpen.value && sketchHasDrawing.value) {
    const byName = new Map(allComponents.value.map(icon => [icon.name, icon]))
    return sketchMatches.value.flatMap(name => {
      const icon = byName.get(name)
      return icon ? [icon] : []
    })
  }
  const term = searchQuery.value.trim().toLowerCase().replace(/icon/gi, '')
  if (!term) return allComponents.value

  return allComponents.value.filter(icon =>
    icon.name.toLowerCase().includes(term) ||
    icon.keywords.some(k => k.includes(term)),
  )
})

const hasResults = computed(() => filteredComponents.value.length > 0)

// Group icons by type for easy rendering
const groupedComponents = computed(() => {
  if (drawingOpen.value && sketchHasDrawing.value) return { matches: filteredComponents.value }
  const groups: Record<string, any[]> = {}
  for (const icon of filteredComponents.value) {
    if (!groups[icon.type]) groups[icon.type] = []
    groups[icon.type].push(icon)
  }
  return groups
})

// Helper for title formatting
const formatType = (type: string) => type.replace('-', ' ').replace(/\b\w/g, c => c.toUpperCase())
</script>

<style lang="scss" scoped>
$header-height: 80px;
$content-max-width: 1800px;

.sandbox-layout {
  display: flex;
  margin-top: $header-height;
  padding: $kui-space-70;
}

.sandbox-container {
  column-gap: 0;
  display: grid;
  grid-template-columns: 0 minmax(0, 1fr);
  min-height: 50vh;
  transition: grid-template-columns 0.25s ease, column-gap 0.25s ease;
  width: 100%;

  &.drawing-open {
    column-gap: $kui-space-70;
    grid-template-columns: 280px minmax(0, 1fr);
  }

  @media (min-width: $kui-breakpoint-laptop) {
    padding: $kui-space-70;
  }

  @media (max-width: $kui-breakpoint-tablet) {
    display: block;
  }
}

.sidebar-slot {
  align-self: start;
  min-width: 0;
  overflow: hidden;
  position: sticky;
  top: calc($header-height + $kui-space-40);

  @media (max-width: $kui-breakpoint-tablet) {
    display: none;

    .drawing-open & {
      background: $kui-color-background;
      border-right: $kui-border-width-10 solid $kui-color-border-neutral-weaker;
      bottom: 0;
      box-shadow: $kui-shadow;
      display: block;
      left: 0;
      overflow: auto;
      padding: $kui-space-40;
      position: fixed;
      top: $header-height;
      width: min(320px, 100vw);
      z-index: 2;
    }
  }
}

.results-panel {
  min-width: 0;
}

.drawing-open .icon-grid {
  grid-template-columns: repeat(auto-fill, minmax(170px, 1fr));
}

.drawer-enter-active,
.drawer-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.drawer-enter-from,
.drawer-leave-to {
  opacity: 0;
  transform: translateX(-12px);
}

.icon-container {
  border-bottom: $kui-border-width-10 solid $kui-color-border;
  margin-bottom: $kui-space-70;

  &:first-of-type {
    padding-top: $kui-space-0;
  }

  &:last-of-type {
    border-bottom: none;
    margin-bottom: $kui-space-0;
  }
}

.icon-grid {
  display: grid;
  gap: $kui-space-50;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  margin: $kui-space-0 auto $kui-space-50;
  max-width: $content-max-width;
  padding-bottom: $kui-space-70;
  width: 100%;

  @media (min-width: $kui-breakpoint-mobile) {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  @media (min-width: $kui-breakpoint-tablet) {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }

  @media (min-width: $kui-breakpoint-laptop) {
    grid-template-columns: repeat(5, minmax(0, 1fr));
  }

  @media (min-width: $kui-breakpoint-desktop) {
    grid-template-columns: repeat(6, minmax(0, 1fr));
  }
}

h2 {
  color: $kui-color-text;
  margin-top: $kui-space-0;

  .counts {
    font-size: $kui-font-size-40;
    font-weight: $kui-font-weight-regular;
  }
}
</style>
