<template>
	<MobileNav>
		<MobileNavItem :label="__('Pages')" :route="{ name: 'home' }" :active="route.name === 'home'">
			<template #default="{ active }">
				<FilesIcon class="size-6" :class="active ? 'text-ink-gray-8' : 'text-ink-gray-5'" />
			</template>
		</MobileNavItem>
		<!-- one tab for plugins: a single view gets it, more views share a list -->
		<MobileNavItem
			v-if="items.length === 1"
			:label="items[0].label"
			:icon="items[0].icon"
			:route="{ name: 'dashboard-item', params: { item: items[0].name } }"
			:active="Boolean(route.params.item)" />
		<MobileNavItem
			v-else-if="items.length"
			:label="__('Plugins')"
			icon="lucide-plug"
			:route="{ name: 'dashboard-items' }"
			:active="route.name === 'dashboard-items' || Boolean(route.params.item)" />
		<MobileNavItem
			:label="__('Settings')"
			:route="{ name: 'settings' }"
			:active="Boolean(route.meta.settings)">
			<template #default="{ active }">
				<SettingsIcon class="size-6" :class="active ? 'text-ink-gray-8' : 'text-ink-gray-5'" />
			</template>
		</MobileNavItem>
	</MobileNav>
</template>
<script setup lang="ts">
import { dashboardItems } from "@/components/DashboardItems";
import FilesIcon from "@/components/Icons/Files.vue";
import SettingsIcon from "@/components/Icons/SettingsGear.vue";
import { __ } from "@/translation";
import { MobileNav, MobileNavItem } from "frappe-ui";
import { useRoute } from "vue-router";

const route = useRoute();
const items = dashboardItems.visible;
</script>
