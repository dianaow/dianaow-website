<script lang="js">
  import { createEventDispatcher } from 'svelte';
  import CodeBlock from './CodeBlock.svelte';
  
  const dispatch = createEventDispatcher();
  let codeBlockComponent;
  let highlightedLines = {};
  let isClickable = true;

  const code = `
const brush = d3.brushX()
  .extent([[margin.left, margin.top], [rect.width - margin.right, rect.height - margin.bottom]])
  .on("brush end", (event) => {
    if (!event.sourceEvent) return; // Only transition after input
    if (!event.selection) return; // Ignore empty selections
    
    const s = event.selection;
    const newRange = s.map(xScale.invert);
    const years = newRange.map(d => d.getFullYear());
    
    // Ensure we have valid years before updating
    if (years[0] && years[1] && years[0] !== years[1]) {
      setYearRange(years);
      if (event.type === 'end') {
        setBrushSelection(s); // Only store selection on end
      }
    }
  });
  `;
  
  const steps = [
    { app: { lines: [178], highlightId: 1, stepPosition: 178 } },
    { 
      app: { lines: [29, 34], highlightId: 2, stepPosition: 29 },
      useChartState: { lines: [7, 9], highlightId: 2, stepPosition: 7 }, 
      useMapState: {lines: [14, 21, 22, 23, 24], highlightId: 2, stepPosition: 14} 
    },
    { useData: { lines: [8, 29, 43, 61, 62, 63, 66], highlightId: 3, stepPosition: 50 } },
    { app: { lines: [180], highlightId: 4, stepPosition: 180 } },
    { useMapState: { lines: [121, 173, 179, 180], highlightId: 5, stepPosition: 121 } },
  ];

  function handleClick() {
    if (!isClickable) return;
    isClickable = false;

    dispatch('stepStart', { steps });

    isClickable = true;
  }
</script>

<div class="container-code">
  <div class="clickable-area" on:click={handleClick}>
    <CodeBlock 
      bind:this={codeBlockComponent}
      {code} 
      {highlightedLines} 
      height="100px"
    />
  </div>
</div>

<style>
	.container-code {
		display: flex;
		width: 100%;
    height: 100%;
	}

  .clickable-area {
    position: relative;
    cursor: pointer;
    width: 100%;
  }

  .clickable-area:hover {
    outline: 2px solid #4a9eff;
    outline-offset: 2px;
  }
</style>

