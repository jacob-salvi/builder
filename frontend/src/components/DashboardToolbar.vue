<template>
	<div
		class="toolbar flex h-12 items-center justify-end gap-2 border-b-[1px] border-outline-gray-1 bg-surface-base p-2 px-3 py-1">
		<template v-if="builderStore.isSmallScreen">
			<BuilderInput
				v-if="searching"
				ref="searchInput"
				hideClearButton
				class="flex-1"
				type="text"
				:placeholder="__('Filter by title or route')"
				v-model="searchFilter"
				@input="(value: string) => (searchFilter = value)">
				<template #prefix>
					<span class="lucide-search size-4 text-ink-gray-5" aria-hidden="true" />
				</template>
			</BuilderInput>
			<img v-else :src="builderLogo" alt="Builder" class="mr-auto size-7" />
			<Button
				variant="ghost"
				size="md"
				:icon="searching ? 'lucide-x' : 'lucide-search'"
				:tooltip="searching ? __('Close') : __('Search')"
				@click="toggleSearch" />
		</template>
		<div class="flex gap-2">
			<Button
				variant="solid"
				iconLeft="lucide-plus"
				class="bg-surface-gray-10 !text-ink-base hover:bg-surface-gray-9"
				@click="showTemplatesDialog = true">
				{{ __("New") }}
			</Button>
		</div>
	</div>
</template>

<script setup lang="ts">
import { __ } from "@/translation";
import { useDashboardState } from "@/composables/useDashboardState";
import useBuilderStore from "@/stores/builderStore";
import { nextTick, ref } from "vue";
import builderLogo from "/builder_logo.png";

const builderStore = useBuilderStore();
const { showTemplatesDialog, searchFilter } = useDashboardState();
const searching = ref(Boolean(searchFilter.value));
const searchInput = ref<{ $el: HTMLElement } | null>(null);

const toggleSearch = () => {
	searching.value = !searching.value;
	if (searching.value) nextTick(() => searchInput.value?.$el.querySelector("input")?.focus());
	else searchFilter.value = "";
};
</script>
