<script lang="ts">
	let editMode = $state(false)
    let {value= $bindable(), ...rest} = $props()
</script>

{#if editMode}
	<input {...rest} bind:value={value} ><button onclick={()=>{editMode = false}}>save</button>
{:else}
	<span {... rest} onclick={()=>{editMode=true}}>{value}</span>
{/if}

<!-- markup (zero or more items) goes here -->

<style>
	/* styles go here */
</style>