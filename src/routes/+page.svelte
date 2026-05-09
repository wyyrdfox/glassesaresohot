<script>
    import "$lib/moon.css"
    
    let { showModal = $bindable()} = $props();

	let dialog = $state(); // HTMLDialogElement

	$effect(() => {
		if (showModal) dialog.showModal();
	});
</script>

<head>
    
    <title>for you, the moon</title>
</head>

<div class="moon"></div>

<div class="main">
    <h1 style="text-align: center; color: white; font-family: 'Courier New', Courier, monospace;">
        Click the button to open up the letter :3
    </h1>

    <div style="text-align: center;">
        <button  type="button" onclick={() => (showModal = true)}>Click me!!</button>
    </div>
</div>

<dialog
	bind:this={dialog}
	onclose={() => (showModal = false)}
	onclick={(e) => { if (e.target === dialog) dialog.close(); }}
>
	<div>
        <p>
            happy birthday
        </p>


		<!-- svelte-ignore a11y_autofocus -->
		<button autofocus onclick={() => dialog.close()}>close</button>
	</div>
</dialog>

<style>
	
    .main{
        z-index: 0;
        
    }


	dialog {
		border-radius: 10px;
		width: 500px;
		height: 500px;
		border: none;
		background-color: #E0D3AF;
		font-family: 'Courier New', Courier, monospace;
	}

	dialog::backdrop {
		opacity: 0;
	}
</style>
