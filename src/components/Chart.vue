<template>
    <component :is="loadingPlaceholderComponent" v-if="!showChart" />
    <div v-if="showChart || hasMounted" v-show="showChart" ref="chartContainer"></div>
</template>

<script setup lang="ts">
import { onMounted, onBeforeUnmount, ref, watch, toRaw, computed, nextTick } from 'vue';
import {
    ChartService,
    ChartConfig,
    PlotlyAdapter,
    ChartLayout,
    ChartSeries,
    AxisConfig,
    ChartEventHandler,
    ChartEventTypes,
    InteractionModes,
    SelectModes,
    InteractionMode,
    SelectMode,
    ChartShape,
    ChartAnnotation
} from '@open-dcp/charts';
import { ChartTypes, ChartModes } from '@/enums/Chart';
import ChartPlaceholder from '@/components/ChartPlaceholder.vue';
import { debounce, isEqual } from 'lodash-es';

// Utility function to generate a random unique ID
function generateRandomId(): string {
    return `chart-${Math.random().toString(36).slice(2, 11)}`;
}

const showChart = computed(() => {
    const width = props.layout?.width;
    const height = props.layout?.height;
    return Number.isFinite(width) && width > 0 && Number.isFinite(height) && height > 0;
});

type ChartOptions = {
    modeBarButtonsToRemove?: string[];
    modeBarButtonsToAdd?: any[];
    scrollZoom?: boolean;
    [key: string]: any;
};

const props = withDefaults(defineProps<{
    data: ChartSeries[];
    layout: ChartLayout;
    shapes?: ChartShape[];
    annotations?: ChartAnnotation[];
    axes?: AxisConfig[];
    chartId?: string;
    loadingPlaceholder?: any;
    showLegend?: boolean;
    showModeBar?: boolean | string;
    modeBarOptions?: ChartOptions;
    options?: ChartOptions;
    interactionMode?: InteractionModes;
    selectMode?: SelectModes;
    events?: Partial<Record<ChartEventTypes, ChartEventHandler>>;
}>(), {
    modeBarOptions: () => ({}),
    options: () => ({})
});

// Use provided placeholder or fallback to default
const loadingPlaceholderComponent = computed(() => props.loadingPlaceholder || ChartPlaceholder);

// Use the provided chartId or generate a random one
const chartId = props.chartId || generateRandomId();

const chartContainer = ref<HTMLElement | null>(null);
const adapter = new PlotlyAdapter();
const chartService = new ChartService(chartId, adapter);
const hasMounted = ref(false);
let disposed = false;

function normalizeOptions(options?: ChartOptions): Record<string, any> {
    return options ? { ...options } : {};
}

function buildChartOptions(
    showModeBar: boolean | string | undefined,
    modeBarOptions?: ChartOptions,
    options?: ChartOptions
) {
    return {
        displayModeBar: showModeBar ?? 'hover',
        ...normalizeOptions(modeBarOptions),
        ...normalizeOptions(options)
    };
}

function buildLayoutStyle(
    layout: ChartLayout,
    showLegend: boolean | undefined
) {
    if (showLegend === undefined) {
        return layout?.style;
    }

    return {
        ...layout?.style,
        showLegend,
    };
}

// Vue proxies are unwrapped before the config is handed to the chart service: Plotly iterates every
// point, and reading through reactive proxies is several times slower. Series objects and their direct
// fields (x, y, z, text, ...) are unwrapped; this also covers plain series built from reactive store data.
function unwrapSeries(series: ChartSeries): ChartSeries {
    const raw = toRaw(series) as unknown as Record<string, unknown>;
    const unwrapped: Record<string, unknown> = {};
    for (const key of Object.keys(raw)) {
        unwrapped[key] = toRaw(raw[key]);
    }
    return unwrapped as unknown as ChartSeries;
}

// Normalize series data by applying default type and mode
function normalizeSeries(series: ChartSeries[]): ChartSeries[] {
    return toRaw(series).map(item => {
        const s = unwrapSeries(item);
        return {
            ...s,
            type: s.type || ChartTypes.Scatter,
            mode: s.mode || ChartModes.LinesAndMarkers,
        };
    });
}

function rawList<T>(list: T[] | undefined): T[] {
    return list ? toRaw(list).map(item => toRaw(item)) : [];
}

// Plain (non-reactive) configuration: it is only handed to the chart service, never rendered by Vue.
const chartConfig: ChartConfig & { layout: NonNullable<ChartConfig['layout']> } = {
    data: props.data ? normalizeSeries(props.data) : [],
    shapes: rawList(props.shapes),
    annotations: rawList(props.annotations),
    layout: {
        width: props.layout?.width,
        height: props.layout?.height,
        margin: props.layout?.margin,
        style: buildLayoutStyle(props.layout, props.showLegend),
        interactionMode: props.interactionMode ?? props.layout?.interactionMode ?? InteractionMode.None,
        selectMode: props.selectMode ?? props.layout?.selectMode ?? SelectMode.Box,
    },
    axes: rawList(props.axes),
    options: buildChartOptions(props.showModeBar, props.modeBarOptions, props.options),
    events: toRaw(props.events) ?? {}
};

const syncLayout = () => {
    chartConfig.layout.height = props.layout.height;
    chartConfig.layout.width = props.layout.width;
    chartConfig.layout.margin = toRaw(props.layout.margin);
    chartConfig.layout.style = buildLayoutStyle(toRaw(props.layout), props.showLegend);
    chartConfig.layout.interactionMode = props.interactionMode ?? props.layout.interactionMode ?? InteractionMode.None;
    chartConfig.layout.selectMode = props.selectMode ?? props.layout.selectMode ?? SelectMode.Box;
};

// True while a debounced layout update (resize) has not been applied yet.
let layoutUpdatePending = false;

const canRender = () => !disposed && hasMounted.value && showChart.value;

const renderNow = () => {
    if (!canRender()) {
        return;
    }

    // A resize that is still debounced is folded into this render instead of causing a second one.
    if (layoutUpdatePending) {
        updateLayout.cancel();
        layoutUpdatePending = false;
        syncLayout();
    }

    chartService.setConfig(chartConfig);
};

// All prop changes of one tick (e.g. data + axes + shapes) result in a single render.
let renderQueued = false;
const scheduleRender = () => {
    if (renderQueued) {
        return;
    }

    renderQueued = true;
    queueMicrotask(() => {
        renderQueued = false;
        renderNow();
    });
};

const updateLayout = debounce(() => {
    layoutUpdatePending = false;
    if (disposed) {
        return;
    }

    syncLayout();
    renderNow();
}, 300);

const scheduleLayoutUpdate = () => {
    layoutUpdatePending = true;
    updateLayout();
};

/** Replaces a config entry and schedules a render only if the value really changed. */
function applyIfChanged<K extends 'shapes' | 'annotations' | 'axes' | 'options' | 'events'>(key: K, next: ChartConfig[K]) {
    if (isEqual(chartConfig[key], next)) {
        return;
    }

    chartConfig[key] = next;
    scheduleRender();
}

const mountChart = () => {
    if (disposed || !showChart.value || !chartContainer.value) {
        return;
    }

    // Read current dimensions before the first render rather than waiting for the debounce.
    updateLayout.cancel();
    layoutUpdatePending = false;
    syncLayout();
    chartService.setConfig(chartConfig);
    if (!hasMounted.value) {
        chartService.mount(chartContainer.value);
        hasMounted.value = true;
    }
};

const deselect = () => {
    if (disposed || !hasMounted.value || !showChart.value || !chartContainer.value) {
        return;
    }

    chartService.deselect();
};

/**
 * Re-reads all props and renders immediately. Only needed when series arrays are mutated in place
 * (e.g. `data[0].y.push(...)`): `data` is watched by reference, so in-place changes are not detected.
 */
const refresh = () => {
    chartConfig.data = normalizeSeries(props.data ?? []);
    chartConfig.shapes = rawList(props.shapes);
    chartConfig.annotations = rawList(props.annotations);
    chartConfig.axes = rawList(props.axes);
    chartConfig.options = buildChartOptions(props.showModeBar, props.modeBarOptions, props.options);
    chartConfig.events = toRaw(props.events) ?? {};
    updateLayout.cancel();
    layoutUpdatePending = false;
    syncLayout();
    renderNow();
};

defineExpose({
    deselect,
    refresh
});

onMounted(() => {
    if (showChart.value) {
        mountChart();
    }
});

onBeforeUnmount(() => {
    disposed = true;
    updateLayout.cancel();
    layoutUpdatePending = false;
    chartService.destroy();
});

watch(showChart, async (val) => {
    if (val) {
        await nextTick();
        mountChart();
    }
});

// Data is watched by reference only: deep-watching large series costs seconds per change.
// Pass a new array to update the chart, or call `refresh()` after mutating in place.
watch(() => props.data, (newData) => {
    if (!newData) {
        return;
    }

    chartConfig.data = normalizeSeries(newData);
    scheduleRender();
});

// The remaining props are small, so deep watching is cheap; renders happen only on real value changes
// (e.g. an inline `:options="{ ... }"` literal recreated on every parent render does not re-render).
watch(() => props.axes, (newAxes) => applyIfChanged('axes', rawList(newAxes)), { deep: true });

watch(() => props.annotations, (newAnnotations) => applyIfChanged('annotations', rawList(newAnnotations)), { deep: true });

watch(() => props.shapes, (newShapes) => applyIfChanged('shapes', rawList(newShapes)), { deep: true });

watch(() => props.events, (newEvents) => applyIfChanged('events', toRaw(newEvents) ?? {}), { deep: true });

watch(
    [() => props.showModeBar, () => props.modeBarOptions, () => props.options],
    ([showModeBar, modeBarOptions, options]) => applyIfChanged('options', buildChartOptions(showModeBar, toRaw(modeBarOptions), toRaw(options))),
    { deep: true }
);

watch(() => props.layout, scheduleLayoutUpdate, { deep: true });

watch(() => props.showLegend, (newVal) => {
    const style = buildLayoutStyle(toRaw(props.layout), newVal);
    if (isEqual(chartConfig.layout.style, style)) {
        return;
    }

    chartConfig.layout.style = style;
    scheduleRender();
});

watch(() => props.interactionMode, (newMode) => {
    if (newMode !== undefined) {
        chartConfig.layout.interactionMode = newMode;
        if (canRender()) {
            chartService.setInteractionMode(newMode);
        }
    }
});

watch(() => props.selectMode, (newMode) => {
    if (newMode !== undefined) {
        chartConfig.layout.selectMode = newMode;
        if (canRender()) {
            chartService.setSelectMode(newMode);
        }
    }
});
</script>