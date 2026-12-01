<template>
  <!-- Activator -->
  <UiButton variant="outline" color="primary">
    <div class="flex flex-row items-center gap-2">
      <PhArrowsDownUp size="16" />
    </div>
  </UiButton>

  <!-- Select items -->
  <UiButton
    :variant="sortBy === 'date' ? 'solid' : 'text'"
    color="primary"
    size="sm"
    @click="toggle('date')"
  >
    <div class="flex flex-row items-center gap-2">
      <PhCalendarBlank size="16" />
      <span>Date</span>
      <component :is="dirIcon(sortDir)" v-if="sortBy === 'date'" size="14" />
    </div>
  </UiButton>

  <UiButton
    :variant="sortBy === 'priority' ? 'solid' : 'text'"
    color="primary"
    size="sm"
    @click="toggle('priority')"
  >
    <div class="flex flex-row items-center gap-2">
      <PhFlag size="16" />
      <span>Priority</span>
      <component :is="dirIcon(sortDir)" v-if="sortBy === 'priority'" size="14" />
    </div>
  </UiButton>
</template>

<script setup lang="ts">
import type { SortBy, SortDir } from '@/types/sort'
import { PhArrowsDownUp, PhCalendarBlank, PhFlag, PhSortAscending, PhSortDescending } from '@phosphor-icons/vue'
import { storeToRefs } from 'pinia'
import UiButton from '@/components/ui/UiButton.vue'
import { useTasks } from '@/stores/useTasks'

const store = useTasks()
const { sortBy, sortDir } = storeToRefs(store)
const { setSortBy, toggleSortDir } = store

function toggle(by: SortBy) {
  if (sortBy.value === by) {
    toggleSortDir()
  }
  else {
    setSortBy(by)
  }
}

function dirIcon(d: SortDir) {
  return d === 'asc'
    ? PhSortAscending
    : PhSortDescending
}
</script>
