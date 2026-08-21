<script lang="ts">
	import { states, connection, selectedLanguage, lang, editMode } from '$lib/Stores';
	import { scaleTime, scaleLinear } from 'd3-scale';
	import { line, area, curveBasis } from 'd3-shape';
	import { extent, bisector } from 'd3-array';
	import { getName } from '$lib/Utils';
	import { openModal } from '$lib/Modals';

	let {
		sel,
		preview = false
	}: {
		sel: any;
		preview?: boolean;
	} = $props();

	// 从 sel 对象中提取属性
	let entity_id = $derived(sel?.entity_id);
	let name = $derived(sel?.name);
	let period = $derived(sel?.period || 'day');
	let stroke = $derived(sel?.stroke ?? 2);
	let color = $derived(sel?.color);

	let width = $state<number>();
	let height = $state<number>();
	let chartData = $state<any[]>([]);
	let resizeTimeout: ReturnType<typeof setTimeout>;
	let isResizing = $state<boolean>(false);
	let start_time = new Date(Date.now() - 2629800 * 1000).toISOString();
	let end_time = new Date().toISOString();
	let m = { x: 0, y: 0 };
	let point = $state<{ [x: string]: any }>();
	let xAccessor = (d: any) => d.x;
	let yAccessor = (d: any) => d.y;
	let interpolation = curveBasis;
	let hovering = $state(false);
	let hover_state = $state<string>();
	let hover_date_min = $state<string>();
	let hover_date_max = $state<string>();

	// 颜色计算：优先使用 color prop，否则使用主题变量或默认白色
	let gradientId = $derived(`area-gradient-${entity_id || 'default'}-${preview ? 'preview' : 'main'}`);
	let gradientStart = $derived(color ? `${color}80` : undefined);
	let gradientEnd = $derived(color ? `${color}00` : undefined);

	let entity = $derived(entity_id && $states?.[entity_id]);

	let xScale = $derived(
		scaleTime()
			.domain(extent(chartData, xAccessor) as any)
			.range([1, (width ?? 0) - 1])
	);
	let yScale = $derived(
		scaleLinear()
			.domain(extent(chartData, yAccessor) as any)
			.range([(height ?? 0) - 1, 1])
			.nice()
	);

	let xAccessorScaled = $derived((d: any) => xScale(xAccessor(d)));
	let yAccessorScaled = $derived((d: any) => yScale(yAccessor(d)));
	let y0AccessorScaled = $derived(yScale(yScale.domain()[0]));

	let lineGenerator = $derived(line().x(xAccessorScaled).y(yAccessorScaled).curve(interpolation));
	let _line = $derived(lineGenerator(chartData));

	let areaGenerator = $derived(
		area().x(xAccessorScaled).y0(y0AccessorScaled).y1(yAccessorScaled).curve(interpolation)
	);
	let _area = $derived(areaGenerator(chartData));

	// if width or height changes don't transition
	$effect(() => {
		if (width || height) {
			isResizing = true;
			clearTimeout(resizeTimeout);
			resizeTimeout = setTimeout(() => {
				isResizing = false;
			}, 200);
		}
	});

	$effect(() => {
		if (entity_id || period) {
			fetchData();
		}
	});

	$effect(() => {
		if (hovering && point?.['y'])
			hover_state = Intl.NumberFormat($selectedLanguage, { maximumFractionDigits: 1 }).format(
				point['y']
			);
	});

	$effect(() => {
		if (hovering && point?.['x'])
			hover_date_min = new Intl.DateTimeFormat($selectedLanguage, { weekday: 'short' }).format(
				new Date(point?.['x'])
			);
	});

	$effect(() => {
		if (hovering && point?.['x'])
			hover_date_max =
				' ' +
				new Intl.DateTimeFormat($selectedLanguage, { timeStyle: 'short' }).format(
					new Date(point?.['x'])
				);
	});

	let unit_of_measurement = $state<string>('');
	let friendlyName = $state<string | undefined>();
	let entityState = $state<string>();
	let not_hover_state = $state<string>();

	$effect(() => {
		if (entity) {
			unit_of_measurement = entity?.attributes?.unit_of_measurement || '';

			friendlyName = getName({ name }, entity);

			entityState = entity?.state;

			not_hover_state = Intl.NumberFormat($selectedLanguage, {
				maximumFractionDigits: 1
			}).format(Number(entity?.state));
		}
	});

	function fetchData() {
		if (!entity_id) return;

		connection.subscribe((conn) =>
			conn
				?.sendMessagePromise({
					type: 'recorder/statistics_during_period',
					start_time: start_time,
					end_time: end_time,
					statistic_ids: [entity_id],
					period: period || 'day'
				})
				.then((res: any) => {
					if (!entity_id) return;

					if (res[entity_id] && Array.isArray(res[entity_id])) {
						chartData = res[entity_id].map(
							(item: { start: string; mean?: number; state?: number }) => ({
								x: new Date(item.start),
								y: item.mean !== undefined ? item.mean : item.state
							})
						);
					} else {
						chartData = [];
					}
				})
		);
	}

	function handlePointerMove(event: any) {
		hovering = true;
		m.x = event.offsetX;
		m.y = event.offsetY;

		if (!xScale) return;

		const xValue = xScale.invert(m.x);
		const bisect = bisector((d: any) => d.x).right;
		const i = chartData ? bisect(chartData, xValue) : 0;
		if (i < chartData.length) {
			point = chartData[i];
		}
	}

	function handlePointerLeave() {
		hovering = false;
	}

	function handleClick() {
		if ($editMode && sel) {
			openModal(() => import('$lib/Modal/GraphConfig.svelte'), { sel });
		}
	}
</script>

<div
	class="container"
	class:preview
	style:--graph-color={color}
	style:cursor={$editMode ? 'pointer' : 'default'}
	onclick={handleClick}
	onkeydown={(event) => {
		if ($editMode && (event.key === 'Enter' || event.key === ' ')) {
			event.preventDefault();
			handleClick();
		}
	}}
	role="button"
	tabindex="-1"
>
	<p>
		{#if friendlyName}
			{friendlyName}
		{:else}
			{$lang('graph')}
			<br /><br />
		{/if}
	</p>
	<p style:margin-bottom="0.25rem">
		{#if entityState}
			{#if hovering && point?.['y']}
				{hover_state}
				{unit_of_measurement}
				{#if point?.['x']}
					{hover_date_min}
					{hover_date_max}
				{/if}
			{:else}
				{not_hover_state}
				{unit_of_measurement}
			{/if}
		{/if}
	</p>

	<div
		class="timeline"
		bind:clientWidth={width}
		bind:clientHeight={height}
		onpointermove={(event) => handlePointerMove(event)}
		onpointerleave={handlePointerLeave}
	>
		<svg width="100%" height="100%">
			<defs>
				<linearGradient id={gradientId} gradientTransform="rotate(90)">
					{#if color}
						<stop offset="0%" stop-color={gradientStart} />
						<stop offset="100%" stop-color={gradientEnd} />
					{:else}
						<stop offset="0%" stop-color="var(--theme-graph-area-start, rgba(255, 255, 255, 0.5))" />
						<stop offset="100%" stop-color="var(--theme-graph-area-end, rgba(255, 255, 255, 0))" />
					{/if}
				</linearGradient>
			</defs>
			{#if !_line?.includes('NaN')}
				<path
					d={_line}
					class="line"
					style:stroke-width={stroke}
					style={`transition: d ${isResizing ? '0ms' : '190ms'} ease`}
				/>
				<path
					d={_area}
					style={`fill: url(#${gradientId}); transition: d ${isResizing ? '0ms' : '190ms'} ease`}
				/>
			{/if}
		</svg>
	</div>
</div>

<style>
	p {
		text-overflow: ellipsis;
		overflow: hidden;
		margin-block-start: 0;
		margin-block-end: 0;
	}

	.container {
		padding: 0.8rem;
		white-space: nowrap;
		text-overflow: ellipsis;
		overflow: hidden;
		text-shadow: 0px 0px 5px rgba(0, 0, 0, 0.1);
		background-color: var(--theme-button-background-color-off);
		border-radius: 0.65rem;
		background-size: cover;
		background-repeat: no-repeat;
		background-position: center;
	}

	.container.preview {
		overflow: hidden;
		max-height: 100%;
	}

	.timeline {
		font-family: inherit;
		height: 8rem;
	}

	.preview .timeline {
		height: 4rem;
	}

	.line {
		fill: none;
		stroke: var(--graph-color, var(--theme-graph-line-color, #ffffff));
		stroke-linecap: butt;
	}
</style>
