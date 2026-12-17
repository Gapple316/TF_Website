<script setup lang="ts">
defineProps<{
	title: string;
	description: string;
	client?: string;
	meta?: string;
	thumbnailUrl?: string;
	badge?: string;
	detailHref: string;
}>();
</script>

<template>
	<!--
	  Handy und Tablet: Hochformat (4:5). Play-Button und Titel stehen dort in einer
	  gemeinsamen Spalte – der Button wird im Platz über dem Titel zentriert und
	  kann ihn deshalb auch bei langen Überschriften nicht überdecken.
	  Ab lg: Querformat, Button mittig im Bild.
	-->
	<a
		:href="detailHref"
		class="group relative flex aspect-[4/5] flex-col overflow-hidden bg-surface lg:aspect-video"
	>
		<img
			v-if="thumbnailUrl"
			:src="thumbnailUrl"
			:alt="title"
			class="absolute inset-0 h-full w-full object-cover transition duration-500 group-hover:scale-105"
		/>
		<span class="absolute inset-0 bg-black/20 transition group-hover:bg-black/10" />
		<span
			v-if="badge"
			class="absolute left-4 top-4 bg-accent px-2.5 py-1 font-mono text-[10px] font-bold tracking-widest text-white"
		>
			{{ badge }}
		</span>
		<span
			class="relative flex min-h-0 flex-1 items-center justify-center pt-10 lg:absolute lg:inset-0 lg:pt-0"
		>
			<span
				data-card-play
				class="flex h-16 w-16 shrink-0 items-center justify-center rounded-full bg-accent/90 text-white transition group-hover:bg-accent"
			>
				<svg viewBox="0 0 24 24" class="ml-1 h-6 w-6 fill-current">
					<path d="M8 5v14l11-7z" />
				</svg>
			</span>
		</span>

		<div
			class="pointer-events-none relative bg-gradient-to-t from-black/85 via-black/55 to-transparent p-5 pt-12 lg:absolute lg:inset-x-0 lg:bottom-0 lg:from-black/70 lg:via-black/35 lg:pt-5"
		>
			<p
				data-card-title
				class="text-balance break-words font-display text-2xl uppercase leading-tight tracking-wide text-white lg:text-lg lg:leading-normal"
			>
				{{ title }}
			</p>
			<p
				v-if="client || meta"
				class="mt-2 font-mono text-[10px] tracking-widest text-white/70 lg:mt-0"
			>
				{{ [client, meta].filter(Boolean).join(" · ") }}
			</p>
		</div>
	</a>
</template>
