<script lang="js">
  import UseData from './useData.svelte';
  import UseChartState from './useChartState.svelte';
  import UseMapState from './useMapState.svelte';
  import HandleTownClick from './handleTownClick.svelte';
  import HandleFlatTypeClick from './handleFlatTypeClick.svelte';
  import HandleYearRange from './handleYearRange.svelte';
  import HandleDotClick from './handleDotClick.svelte';
  import HandleMapMarkerClick from './handleMapMarkerClick.svelte';
  import HandleColorChange from './handleColorChange.svelte';
	import App from './App.svelte';
  import StepNavigation from './StepNavigation.svelte';
  import Seo from '$lib/Seo.svelte';

  let currentStep = 0;
  let isNavigationVisible = false;
  let activeSteps = [];
  let stepsAll = [];

  function handleStepStart(event) {
    const { steps } = event.detail;
    currentStep = 0;
    isNavigationVisible = true;
    stepsAll = steps;
    activeSteps = steps[currentStep];
  }

  $: activeSteps = stepsAll.length > 0 ? stepsAll[currentStep] : {};
</script>

<Seo
  title="HDB Resale Map Tutorial | Diana Ow"
  description="Interactive tutorial walking through building an HDB resale price map with React hooks, charts, and map interactions."
  path="/hdb-resale-map-tutorial"
/>

<article>
  <h1 class="sr-only">HDB Resale Map Tutorial</h1>

  <StepNavigation 
    steps={stepsAll}
    bind:currentStep
    isVisible={isNavigationVisible}
  />

  <div class="container2">
    <section class="column" aria-label="Data and state hooks">
      <div class="box"><UseData steps={activeSteps.useData}/></div>
      <div class="box"><UseChartState steps={activeSteps.useChartState}/></div>
      <div class="box"><UseMapState steps={activeSteps.useMapState}/></div>
    </section>
    <section class="column" aria-label="App composition">
      <div class="box"><App steps={activeSteps.app}/></div>
    </section>
    <section class="column" aria-label="Event handlers">
      <div class="box">
        <HandleTownClick on:stepStart={handleStepStart}/>
      </div>
      <div class="box"><HandleYearRange/></div>
      <div class="box"><HandleFlatTypeClick/></div>
      <div class="box"><HandleDotClick/></div>
      <div class="box"><HandleMapMarkerClick/></div>
      <div class="box"><HandleColorChange/></div>
    </section>
  </div>
</article>

<style>
.container2 {
  display: grid;
  grid-template-columns: 35% 40% 25%;
  min-height: 100vh;
}

.column {
  display: flex;
  flex-direction: column;
  gap: 0;
}

.box {
  background-color: transparent;
  border-radius: 8px;
  min-height: 100px;
  display: flex;
  font-family: system-ui, -apple-system, sans-serif;
  margin: 0;
  padding: 0.5rem;
}
</style>
