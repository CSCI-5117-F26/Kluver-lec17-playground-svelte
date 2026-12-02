
<script>
	import { onDestroy } from 'svelte';
    // Note to reader -- I've gone _overboard_ with using svelte solutions to manage the data.
    
	
	// loaded polyfill in hooks.client.ts so it's loaded client-sde only.
	import { toast } from 'svelte-sonner';

    let video = $state();
    let stream = $state();
	
	// when stream is running and it to the video
	$effect(()=>{
		if (stream && video) {
			// save the associated stream so I can tear it down properly
			let stream_used = $state.snapshot(stream)
			video.srcObject = stream_used;
			video.play();
		}
	})

	// tracking aspect ratio
	let width = $state(320);
	// compute height from data (set to undefined if we don't know)
	let height = $derived.by(()=>{
		if (video && video.videoHeight && video.videoWidth) {
			return video.videoHeight / (video.videoWidth/width);
		} else {
			return undefined
		}
	});
	



    async function start_camera() {
		try {
			stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: false })
		} catch (err) {
			toast.error(`An error occurred: ${err}`)
		}
	}

	function stop_camera() {
		if (stream) {
			for (let track of stream.getTracks()) {
				track.stop()
			}
			stream = null;
		}
	}
	onDestroy(stop_camera)

	// derived with nullish fallback
	let videoDevice = $derived(stream?.getVideoTracks()[0])
	// ternary -- not my favorite...
	let captureDevice = $derived(videoDevice ? new ImageCapture(videoDevice) : null)

	// a list of photos is kind of madness, but it's _fine_.

	// @ts-ignore
	let photos = $state([])
	async function take_photo() {
		if (captureDevice) {
			const blob = await captureDevice.takePhoto()
			const url = URL.createObjectURL(blob)
			photos.push({blob, url})
		}
	}
</script>

<main>
	<div class="camera">
		{#if stream}
			<video bind:this={video} width={width} height={height}>Video stream not available.</video>
			<button onclick={stop_camera}>Stop Capture</button>
			<button onclick={take_photo}>Take photo</button>
		{:else}
			<button onclick={start_camera}>Start Capture</button>
		{/if}
		{#each photos as photo}
			<img src={photo.url}>
		{/each}
		
	</div>
</main>

<style>
</style>
