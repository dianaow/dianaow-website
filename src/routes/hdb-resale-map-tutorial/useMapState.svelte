<script lang="js">
  export let steps;
  import CodeBlock from './CodeBlock.svelte';

  let codeBlockComponent;
  
  const code = `
const updateMapColors = useCallback(() => {
  const map = mapRef.current;
  if (!map || !mapLoaded) return;

  if(selectedLegendStatus === 'age') {
    map.setPaintProperty('circle', 'circle-color', ['get', 'ageColor']);
  } else if(selectedLegendStatus === 'tag') {
    map.setPaintProperty('circle', 'circle-color', ['get', 'color']);
  } else if(selectedLegendStatus === 'price') {
    map.setPaintProperty('circle', 'circle-color', ['get', 'priceColor']);
  }
}, [selectedLegendStatus, mapLoaded]);

const updateMapBounds = useCallback(() => {
  const map = mapRef.current;
  if (!map || !mapLoaded) return;
  
  if (selectedTowns.length > 0 && selectedTowns[0] !== 'All Towns') {
    const bounds = calculateBounds(selectedTowns);
    if (bounds) {
      map.fitBounds(bounds, {
        padding: 20,
        zoom: selectedTowns.length > 1 ? 12.5 : 14
      });
    }
  } else {
    map.flyTo({
      center: [103.9, 1.35],
      zoom: 12.2
    });
  }
}, [selectedTowns, mapLoaded, calculateBounds]);

const updateMarkerLayer = useCallback((status, selectedPills = []) => {
  const map = mapRef.current;
  if (!map) return;

  // Create filter conditions
  const filterConditions = [];

  // Add year range filter if yearRange is set
  if (yearRange && yearRange.length === 2) {
    const startYear = yearRange[0];
    const endYear = yearRange[1];
    
    // Add filter for unclustered points
    filterConditions.push([
      'all',
      ['>=', ['to-number', ['get', 'year']], startYear],
      ['<=', ['to-number', ['get', 'year']], endYear]
    ]);

    // If there are no pills selected, show all points
    if (selectedPills && selectedPills.length > 0) {
      if(status === 'age') {
        // Create a filter condition for each selected age range
        const ageFilters = selectedPills.map(pill => {
          const ageIndex = AGE_THRESHOLDS.indexOf(pill);
          const minAge = pill;
          const maxAge = ageIndex < (AGE_THRESHOLDS.length-1) ? AGE_THRESHOLDS[ageIndex+1] - 1 : AGE_THRESHOLDS[AGE_THRESHOLDS.length-1] * 2;
          console.log('age', minAge, maxAge);
          return ['all',
            ['>=', ['to-number', ['get', 'age']], minAge],
            ['<=', ['to-number', ['get', 'age']], maxAge]
          ];
        });
        
        if (ageFilters.length > 0) {
          filterConditions.push(['any', ...ageFilters]);
        }
      } else if(status === 'price') {
        // Create a filter condition for each selected price range
        const priceFilters = selectedPills.map(pill => {
          const priceIndex = PRICE_THRESHOLDS.indexOf(pill);
          const minPrice = pill;
          const maxPrice = priceIndex < (PRICE_THRESHOLDS.length-1) ? PRICE_THRESHOLDS[priceIndex+1]-1 : PRICE_THRESHOLDS[PRICE_THRESHOLDS.length-1] * 2;
          console.log('price', minPrice, maxPrice);
          return ['all',
            // First check if price is a valid number (not "NA" string)
            ['has', 'price'],
            ['!=', ['get', 'price'], 'NA'],
            ['>=', ['to-number', ['get', 'price']], minPrice],
            ['<=', ['to-number', ['get', 'price']], maxPrice]
          ];
        });
        
        if (priceFilters.length > 0) {
          filterConditions.push(['any', ...priceFilters]);
        }
      } else if(status === 'tag') {
        // Create a filter condition for each selected tag
        const tagFilters = selectedPills.map(type => {
          return ['==', ['get', 'tag'], type];
        });
        
        if (tagFilters.length > 0) {
          filterConditions.push(['any', ...tagFilters]);
        }
      }
    } 
    
    // Apply filter to circle layer
    map.setFilter('circle', ['all', ...filterConditions]);
    
    // Apply same filter to clusters
    if (map.getLayer('clusters')) {
      map.setFilter('clusters', ['all', ['has', 'point_count'], ...filterConditions]);
      map.setFilter('cluster-count', ['all', ['has', 'point_count'], ...filterConditions]);
    }
  } else {
    // Reset filters if no year range
    map.setFilter('circle', ['!', ['has', 'point_count']]);
    if (map.getLayer('clusters')) {
      map.setFilter('clusters', ['has', 'point_count']);
      map.setFilter('cluster-count', ['has', 'point_count']);
    }
  }
  
}, [yearRange]);

const handleAreaClick = useCallback((area, chartType) => {
  const map = mapRef.current;
  // Use lastValidPropertiesRef.current instead of properties directly
  const currentProperties = lastValidPropertiesRef.current;

  if (!map || !currentProperties?.length) {
    console.log('Early return: no map or no properties');
    return;
  }

  if (area === null) {
    // Remove all highlights when selecting 'All Towns'
    highlightedAreasRef.current.forEach(highlightedArea => {
      removeHighlightLayer(highlightedArea);
    });
    highlightedAreasRef.current = new Set();
    return;
  } 

  // Normalize area name for case-insensitive comparison
  const normalizedArea = typeof area === 'string' ? area.toLowerCase() : '';

  if (highlightedAreasRef.current.has(area)) {
    console.log('Removing highlight for', area);
    // Remove highlight if clicking the same area
    removeHighlightLayer(area);
    highlightedAreasRef.current.delete(area);

    if(chartType === 'town') {
      // Find all streets in this town that are currently highlighted
      const streetsInTown = currentProperties
      .filter(p => p.town && p.town.toLowerCase() === normalizedArea)
      .map(p => p.street)
      .filter(Boolean);
    
      // Get unique streets
      const uniqueStreets = [...new Set(streetsInTown)];
      
      // Check which streets are currently highlighted and remove them
      uniqueStreets.forEach(street => {
        if (highlightedAreasRef.current.has(street)) {
          // Remove street highlight
          removeHighlightLayer(street);
          highlightedAreasRef.current.delete(street);
        }
      });
    }
  } else {
    // Add new highlight layer
    let points = [];
    
    if (chartType === 'town') {
      points = currentProperties.filter(p => p.town && p.town.toLowerCase() === normalizedArea);
    } else if (chartType === 'street') {
      points = currentProperties.filter(p => p.street && p.street.toLowerCase() === normalizedArea);
    }

    if (points.length > 0) {
      addHighlightLayer(points, area, chartType);
      highlightedAreasRef.current.add(area);
    } 
  }
}, [addHighlightLayer, removeHighlightLayer]);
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
    blockName="useMapState.jsx"
    height="500px"
  />
</div>

<style>
	.container-code {
		display: flex;
		width: 100%;
	}
</style>


