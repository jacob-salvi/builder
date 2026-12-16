<template>
	<div
		class="toolbar flex h-12 items-center justify-end border-b-[1px] border-outline-gray-1 bg-surface-base p-2 px-3 py-1">
		<img v-if="builderStore.isSmallScreen" :src="builderLogo" alt="Builder" class="mr-auto size-7" />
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
import builderLogo from "/builder_logo.png";

const builderStore = useBuilderStore();
const { showTemplatesDialog } = useDashboardState();
</script>
