<script>
  export let steps = [];
  export let currentStep = 0;
  export let isVisible = false;

  function handleNext() {
    if (currentStep < steps.length - 1) {
      currentStep++;
      const step = steps[currentStep];
      if (step.update) {
        highlightedLine.update(state => ({ ...state, ...step.update }));
      }
      if (step.action) step.action();
    }
  }

  function handlePrevious() {
    if (currentStep > 0) {
      currentStep--;
      const step = steps[currentStep];
      if (step.update) {
        highlightedLine.update(state => ({ ...state, ...step.update }));
      }
      if (step.action) step.action();
    }
  }
</script>

{#if isVisible}
  <div class="step-navigation">
    <div class="step-navigation-title"></div>
    <div class="step-navigation-description"></div>
    <div class="navigation-controls">
      <button 
        class="nav-button" 
        on:click={handlePrevious} 
        disabled={currentStep === 0}
      >
        Previous
      </button>
      
      <div class="step-progress">
        {#each steps as _, i}
          <div 
            class="step-indicator" 
            class:active={i === currentStep}
            class:completed={i < currentStep}
          ></div>
        {/each}
      </div>

      <button 
        class="nav-button" 
        on:click={handleNext} 
        disabled={currentStep === steps.length - 1}
      >
        Next
      </button>
    </div>
  </div>
{/if}

<style>
  .step-navigation {
    width: 100%;
    padding: 1rem;
    background-color: #232136;
    border-radius: 8px;
    margin-bottom: 1rem;
  }

  .navigation-controls {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
  }

  .nav-button {
    padding: 0.5rem 1rem;
    background-color: pink;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 0.875rem;
  }

  .nav-button:disabled {
    background-color: #666;
    cursor: not-allowed;
  }

  .step-progress {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
  }

  .step-indicator {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background-color: #444;
    transition: all 0.3s ease;
  }

  .step-indicator.active {
    background-color: #4a9eff;
    transform: scale(1.2);
  }

  .step-indicator.completed {
    background-color: #2d6ca9;
  }
</style> 