<script lang="ts">
    let user = $state(0);
    let group = $state(0);
    let all = $state(0);

	let userPerm = $derived(getPerm(user));
	let groupPerm = $derived(getPerm(group));
	let allPerm = $derived(getPerm(all));

	function getPerm(val: number) {
		const map : { [key: number]: string } = {
			0: "---",
			1: "--x",
			2: "-w-",
			3: "-wx",
			4: "r--",
			5: "r-x",
			6: "rw-",
			7: "rwx"
		};
		return map[val] || "---";
	}

    let userFlash = $state(false);
	let groupFlash = $state(false);
	let allFlash = $state(false);

    $effect(() => {
		userPerm; // reactive dependency
		userFlash = true;
		setTimeout(() => (userFlash = false), 300);
	});

	$effect(() => {
		groupPerm;
		groupFlash = true;
		setTimeout(() => (groupFlash = false), 300);
	});

	$effect(() => {
		allPerm;
		allFlash = true;
		setTimeout(() => (allFlash = false), 300);
	});

    let permission = $state('');

    let rule = $derived(permission.toString().length == 3? 1 : 0)


    // function numToPerm(num: number) {
    //     return [
    //         num & 4 ? 'r' : '-',
    //         num & 2 ? 'w' : '-',
    //         num & 1 ? 'x' : '-'
    //     ].join('');
    // }

    // let userPerm = $derived(() => numToPerm(user));
    // let groupPerm = $derived(() => numToPerm(group));
    // let allPerm = $derived(() => numToPerm(all));

</script>

<div class="description container montserrat-text">
    <h3>Practice Linux File Permissions — A Must-Have Skill</h3>
    <p>
        Mastering Linux file permissions is key to keeping your system secure and your data safe. Knowing who can read, write, or execute files isn't just nerdy trivia, basically, it's essential for every dev, sysadmin, or power user.
    </p>
    <p>
        This app lets you practice changing permissions hands-on, making the whole thing less scary and more intuitive. Plus, building it helped me level up with Svelte, crafting a clean, reactive UI that actually feels good to use.
    </p>
</div>


<main class="container playground">

    <pre class="jetbrains-mono-text">
        $ ls -l

        -{#if userFlash}<span class="flash">{userPerm}</span>{:else}{userPerm}{/if}<span class={groupFlash ? "flash" : ""}>{groupPerm}</span><span class={allFlash ? "flash" : ""}>{allPerm}</span>@ 1 user staff 144B 1 Jan 00:00 file
    </pre>

    <div class="divider"></div>
    <!-- <pre class="jetbrains-mono-text"> -->
        
    <!-- -{userPerm()}<span>{groupPerm()}</span>{allPerm()}@   1 user  staff   144B  1 Jan 00:00 file -->
    <!-- </pre> -->

    <div class="command jetbrains-mono-text">

        <span> $ chmod 
            <input class="permission-input" type="text" bind:value={permission}
             placeholder="000"
             oninput={() => {
                const digits = permission.toString().split('')
                user = Number(digits[0] || 0);
                group = Number(digits[1] || 0);
                all = Number(digits[2] || 0);
             }}
             /> file</span>
    </div>

    <div class="montserrat-text permissions">
        <!-- {#if rule === 1} -->
            user : {user} group : {group} all : {all} 
        <!-- {:else}  -->
            <!-- <span><strong>Note: </strong> We need exactly 3 numbers to set permissions.</span> -->
        <!-- {/if} -->
        
    </div>
    </main>

