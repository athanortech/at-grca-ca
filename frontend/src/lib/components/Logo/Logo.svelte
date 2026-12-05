<script lang="ts">
	// AT-GRCA: el login conserva el logo anterior. El portal autenticado usa el logo nuevo.
	import logo from '#lib/assets/athanor-logo.png';
	import logoOscuro from '#lib/assets/athanor-logo-oscuro.png';
	import logoShell from '#lib/assets/athanor-logo-shell.png';
	import logoShellOscuro from '#lib/assets/athanor-logo-shell-oscuro.png';
	import logoMark from '#lib/assets/athanor-logo-shell-mark.png';

	interface Props {
		height?: number;
		width?: number;
		/** login: página de acceso. shell: barra del portal autenticado. */
		variant?: 'login' | 'shell';
		/** Solo el matraz, para la barra superior angosta. */
		compact?: boolean;
	}

	let { height = 200, width = 200, variant = 'login', compact = false }: Props = $props();
</script>

{#if variant === 'shell'}
	<img
		class="c dark:hidden {compact
			? 'h-4 w-auto'
			: 'mx-auto h-auto max-h-[104px] w-auto max-w-full object-contain'}"
		src={compact ? logoMark : logoShell}
		alt="AT-GRCA"
		data-testid="logo-image"
	/>
	<img
		class="c hidden dark:block {compact
			? 'h-4 w-auto'
			: 'mx-auto h-auto max-h-[104px] w-auto max-w-full object-contain'}"
		src={compact ? logoMark : logoShellOscuro}
		alt="AT-GRCA"
	/>
{:else}
	<img
		class="c dark:hidden"
		{height}
		{width}
		src={logo}
		alt="AT-GRCA · Athanor Tech"
		data-testid="logo-image"
	/>
	<img class="c hidden dark:block" {height} {width} src={logoOscuro} alt="AT-GRCA · Athanor Tech" />
{/if}
