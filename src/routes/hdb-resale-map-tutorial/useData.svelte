<script lang="js">
  export let steps;
  import CodeBlock from './CodeBlock.svelte';

  let codeBlockComponent;
  
  const code = `
// Fetch dynamic data when selectedTowns changes
useEffect(() => {
  // Cancel active requests
  const controller = new AbortController();
  const signal = controller.signal;
  let isMounted = true;
  
  async function fetchDynamicData() {
    try {
      // Check if selectedTowns has actually changed (deep comparison)
      const currentTowns = JSON.stringify(selectedTowns || []);
      const prevTowns = JSON.stringify(prevSelectedTownsRef.current || []);
      
      // Update reference for next comparison
      prevSelectedTownsRef.current = selectedTowns ? [...selectedTowns] : [];
      
      if (currentTowns === prevTowns) {
        //console.log("Town selection unchanged, skipping fetch");
        return; // Skip fetch if selection hasn't changed
      }
      
      if (!selectedTowns || selectedTowns.length === 0) {
        //console.log("No towns selected, clearing street prices");
        setAggStreetPrices([]);
        return;
      }
      
      // Set loading state before fetch
      setIsDynamicDataLoading(true);

      // Prepare date parameters
      const currentDate = new Date();
      const currentYearMonth = currentDate.getFullYear() + '-' + String(currentDate.getMonth() + 1).padStart(2, '0');
      const threeYearsAgo = new Date();
      threeYearsAgo.setFullYear(currentDate.getFullYear() - 3);
      const threeYearsAgoYearMonth = threeYearsAgo.getFullYear() + '-' + String(threeYearsAgo.getMonth() + 1).padStart(2, '0');

      // Build endpoint URL
      let endpoint;
      if (selectedTowns[0] === 'All Towns') {
        endpoint = \`\${API_ENDPOINT}/api/prices?start_date=\${threeYearsAgoYearMonth}&end_date=\${currentYearMonth}\`;
      } else {
        endpoint = \`\${API_ENDPOINT}/api/prices?towns=\${encodeURIComponent(selectedTowns.join(','))}&start_date=\${threeYearsAgoYearMonth}&end_date=\${currentYearMonth}\`;
      }

      // Fetch data
      const response = await fetch(endpoint, { signal });
      
      if (!response.ok) {
        throw new Error(\`HTTP error \${response.status} for \${endpoint}\`);
      }
      
      const result = await response.json();

      // Check if component is still mounted
      if (!isMounted) return;

      //console.log("Dynamic data fetched, processing...");
      
      // Process price data
      const prices = JSON.parse(result.prices)
        .map(processPrice)
        .filter(d => d.date !== null);

      // Update state with new data
      setAggStreetPrices(prices);
    } catch (err) {
      // Only set error if it's not an abort error
      if (isMounted && err.name !== 'AbortError') {
        //console.error("Error fetching dynamic data:", err);
        setError(err.message || 'Error loading dynamic data');
        setAggStreetPrices([]);
      }
    } finally {
      // Reset loading state
      if (isMounted) {
        setIsDynamicDataLoading(false);
        console.log("Dynamic data loading complete");
      }
    }
  }

  // Execute fetch with a small delay to allow UI to update first
  // This helps prevent the UI from feeling sluggish
  const timer = setTimeout(fetchDynamicData, 200);
  
  return () => {
    // Clean up
    clearTimeout(timer);
    controller.abort();
    isMounted = false;
  };
}, [selectedTowns, processPrice]);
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
    blockName="useData.jsx"
    height="500px"
  />
</div>

<style>
	.container-code {
		display: flex;
		width: 100%;
	}
</style>


