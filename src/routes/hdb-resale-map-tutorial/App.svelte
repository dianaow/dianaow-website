<script lang="js">
  export let steps;
  import CodeBlock from './CodeBlock.svelte';
  $: console.log('App steps', steps)
  let codeBlockComponent;
  
  const code = `
function App() {
  const chartRef = useRef(null);  // Add ref for ResalePricesChart

  const {
    selectedTowns,
    setSelectedTowns,
    selectedFlatType,
    setSelectedFlatType,
    chartType,
    yearRange,
    setYearRange,
    setChartType
  } = useChartState();

  const {
    properties,
    geojson,
    aggTownPrices,
    aggStreetPrices,
    streetPrices,
    isLoading,
    isDynamicDataLoading,
    setIsDynamicDataLoading,
    error,
    isValidNumber,
    getPriceColor
  } = useData(selectedTowns);

  const filteredProperties = useMemo(() => {
    if (!properties?.length) return [];
    if(selectedTowns.length === 0 || selectedTowns[0] === 'All Towns') {
      return properties;
    } else {
      return properties.filter(d => selectedTowns.includes(d.town));
    }
  }, [properties, selectedTowns]);

  const updatedProperties = useMemo(() => {
    if (!properties?.length) return [];

    // If we don't have street prices yet, return properties with default values
    if (!streetPrices?.length) {
      return properties.map(d => ({
        ...d,
        price: "NA",
        priceColor: 'gray'
      }));
    }

    // Create a lookup map for faster property retrieval
    const streetPriceMap = new Map();
    
    // Only filter once outside the loop
    const filteredStreetPrices = streetPrices.filter(el => el.flat_type === selectedFlatType);
    
    // Build lookup map
    filteredStreetPrices.forEach(price => {
      streetPriceMap.set(price['block_street'], price);
    });

    // Process all properties at once
    return properties.map(d => {
      const blockStreet = d['block'] && d['street'] ? (d['block'] + ' ' + d['street']) : '';
      
      if (!blockStreet) {
        return {
          ...d,
          price: "NA",
          priceColor: 'gray'
        };
      }
      
      const point = streetPriceMap.get(blockStreet);
      
      if (point && isValidNumber(point.price)) {
        return {
          ...d,
          price: point.price,
          priceColor: getPriceColor(point.price)
        };
      } else {
        return {
          ...d,
          price: "NA",
          priceColor: 'gray'
        };
      }
    });
  }, [properties, streetPrices, selectedFlatType, isValidNumber, getPriceColor]);
  
  const {
    mapRef,
    mapLoaded,
    selectedLegendStatus,
    setSelectedLegendStatus,
    setMapInstance,
    updateMapColors,
    updateMapBounds,
    updateMarkerLayer,
    handleAreaClick
  } = useMapState(
    updatedProperties, 
    geojson, 
    selectedTowns, 
    yearRange
  );

  // Memoize filtered data with precise dependencies
  const filteredData = useMemo(() => {
    // Skip calculation if loading initial data or dynamic data
    if (isLoading || isDynamicDataLoading) {
      //console.log('Still loading data, skipping filteredData calculation');
      return [];
    }
    
    if (chartType === 'town') {
      if (!aggTownPrices?.length) {
        console.log('No town prices data available');
        return [];
      }
      
      const filtered = aggTownPrices.filter(item => {
        const matchesTown = selectedTowns.length === 0 || 
                          selectedTowns[0] === 'All Towns' || 
                          selectedTowns.includes(item.town);
        
        const matchesFlatType = !selectedFlatType || 
                              item.flat_type === selectedFlatType;

        return matchesTown && matchesFlatType;
      });
      return filtered;
    } else {
      // For street view
      // Only filter by flat type if we have street prices and dynamic data is not loading
      if (!aggStreetPrices?.length) {       
        return [];
      }
            
      const filtered = aggStreetPrices.filter(item => {
        const matchesFlatType = !selectedFlatType || 
                              item.flat_type === selectedFlatType;

        return matchesFlatType;
      });
      return filtered;
    }
  }, [
      isLoading,
      isDynamicDataLoading,
      chartType,
      aggTownPrices,
      aggStreetPrices,
      selectedTowns,
      selectedFlatType
  ]);

  const chartOptions = useMemo(() => {
    return {
      groupBy: chartType
    };
  }, [chartType]);

  const handleMapLoaded = useCallback((mapInstance) => {
    setMapInstance(mapInstance);
  }, [setMapInstance]);

  const handleTownSelection = useCallback((town) => {
    if (town === 'All Towns') {
      setSelectedTowns([]);
      handleAreaClick(null, 'town');
    } else {
      // Toggle the selected town
      const newSelectedTowns = selectedTowns.includes(town)
        ? selectedTowns.filter(t => t !== town)
        : [...selectedTowns, town];
      
      setSelectedTowns(newSelectedTowns);

      handleAreaClick(town, 'town');
    }
  }, [selectedTowns, setSelectedTowns, handleAreaClick]);

  const handleDotClick = useCallback((clickedName, type) => {
    handleAreaClick(clickedName, type);

    if(type === 'town') {
      setSelectedTowns([clickedName]);
    }
  }, [handleAreaClick, setSelectedTowns, setChartType]);

  const handleMapMarkerClick = useCallback((street, town) => {
    // Update highlight state on chart
    if (chartRef?.current) {
      chartRef.current.highlightDots(street);
    }
  
    // Use state updater functions to access latest state values
    setSelectedTowns(currentSelectedTowns => {
      // Check if we need to add this town to selectedTowns
      const needToAddTown = !currentSelectedTowns.includes(town);
      
      if (needToAddTown) {
        setIsDynamicDataLoading(true);  
        handleAreaClick(town, 'town');
        
        // Return updated towns array
        return [...currentSelectedTowns, town];
      }
      
      return currentSelectedTowns;
    });
  
    // Always add/toggle street highlight (black layer) after town processing
    setTimeout(() => {
      handleAreaClick(street, 'street');
    }, 10);
  }, [chartRef, selectedTowns, handleAreaClick, setIsDynamicDataLoading, setSelectedTowns, setChartType]);

  const handleLegendPillClick = useCallback((status, selectedPills) => {
    if (mapLoaded) {
      updateMarkerLayer(status, selectedPills);
    }
  }, [mapLoaded, updateMarkerLayer]);

  const handleColorChange = useCallback((newColorStatus) => {
    // Reset any active filters when color option changes
    if (mapLoaded) {
      updateMarkerLayer(newColorStatus);
    }
  }, [mapLoaded, updateMarkerLayer]);

  useEffect(() => {
    if (mapLoaded) {
      updateMapColors();
    }
  }, [selectedLegendStatus, mapLoaded, updateMapColors]);

  useEffect(() => {
    if (mapLoaded) {
      updateMapBounds();
    }
  }, [selectedTowns, mapLoaded, updateMapBounds]);

  useEffect(() => {
    if (mapLoaded) {
      updateMarkerLayer();
    }
  }, [yearRange, mapLoaded, updateMarkerLayer]);

  return (
    <div className="container">
      {isLoading && (
        <div className="loading-container overlay">Loading initial data...</div>
      )}
      {error && (
        <div className="error-container overlay">Error: {error.message || 'Unknown error occurred'}</div>
      )}
      <div id="main">
        <TownsDropdown
          selectedTowns={selectedTowns}
          properties={updatedProperties}
          geojson={geojson}
          yearRange={yearRange}
          disabled={isDynamicDataLoading}
          onTownSelect={handleTownSelection}
        />
        <TimelineChart
          properties={filteredProperties}
          yearRange={yearRange}
          setYearRange={setYearRange}
        />
        <FlatTypeDropdown
          selectedFlatType={selectedFlatType}
          setSelectedFlatType={setSelectedFlatType}
          data={aggTownPrices}
          chartType={chartType}
          disabled={isDynamicDataLoading}
        />
        <ResalePricesChart
          ref={chartRef}
          data={filteredData}
          onDotClick={handleDotClick}
          userOptions={chartOptions}
          key={\`prices-chart-\${isLoading ? 'ready' : 'loading'}\`}
        />
      </div>

      <div id="map-container">
        <MapComponent
          ref={mapRef}
          properties={updatedProperties}
          onMapLoaded={handleMapLoaded}
          onMarkerClick={handleMapMarkerClick}
        />
        <div id="map-panel">
          <ColorDropdown
            selectedLegendStatus={selectedLegendStatus}
            setSelectedLegendStatus={setSelectedLegendStatus}
            onColorChange={handleColorChange}
          />
          <Legend 
            selectedLegendStatus={selectedLegendStatus}
            onLegendPillClick={handleLegendPillClick}
          />
          <MapControls 
            mapRef={mapRef} 
            selectedTowns={selectedTowns}
            selectedLegendStatus={selectedLegendStatus}
            mapLoaded={mapLoaded}
          />
        </div>
      </div>
    </div>
  );
}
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
    height="1300px"
  />
</div>

<style>
	.container-code {
		display: flex;
    width: 100%;
	}
</style>