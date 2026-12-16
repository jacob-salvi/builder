<template>
	<DashboardMobileHeader :title="__('Plugins')" />
	<div role="list" class="flex flex-col p-2">
		<ItemListRow
			v-for="item in dashboardItems.visible.value"
			:key="item.name"
			size="lg"
			class="cursor-pointer"
			role="listitem"
			tabindex="0"
			@click="openItem(item.name)"
			@keydown.enter="openItem(item.name)">
			<template #prefix>
				<Icon :icon="item.icon" class="size-4 text-ink-gray-6" />
			</template>
			{{ item.label }}
			<template #suffix>
				<span class="lucide-chevron-right size-4 text-ink-gray-5" aria-hidden="true" />
			</template>
		</ItemListRow>
	</div>
</template>
<script setup lang="ts">
import { dashboardItems } from "@/components/DashboardItems";
import DashboardMobileHeader from "@/components/DashboardMobile/DashboardMobileHeader.vue";
import { __ } from "@/translation";
import { Icon, ItemListRow } from "frappe-ui";
import { useRouter } from "vue-router";

const router = useRouter();
const openItem = (name: string) => router.push({ name: "dashboard-item", params: { item: name } });
</script>
