<script lang="js">
  export let steps;
  import CodeBlock from './CodeBlock.svelte';
  $: console.log('useChartState steps', steps)
  let codeBlockComponent;
  
  const code = `
useEffect(() => {
  const newChartType = (selectedTowns.length === 0 || selectedTowns[0] === 'All Towns') 
    ? 'town' 
    : 'street';
  
  if (newChartType !== chartType) {
    setChartType(newChartType);
  }
}, [selectedTowns, chartType]);
  `;

  $: if (codeBlockComponent && steps) {
    codeBlockComponent.scrollToLine(
      steps.lines[0],
      steps.stepPosition,
      steps.highlightId
    );
  }
</script>

<div class="container-code">
  <CodeBlock 
    bind:this={codeBlockComponent}
    {code} 
    highlightedLines={steps} 
    blockName="useChartState.jsx"
    height="200px"
  />
</div>

<style>
	.container-code {
		display: flex;
		width: 100%;
	}
</style>


