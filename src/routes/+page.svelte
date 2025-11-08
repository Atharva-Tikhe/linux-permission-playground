<script lang="ts">
    let user = $state(0);
    let group = $state(0);
    let all = $state(0);
    let permission = $state(0);
    let rule = $derived(permission.toString().length == 3? 1 : 0)
    let set_permission = $derived(`user: ${permission.toString().split('')[0] || 0} `);


    let groupPerm = $derived(() => {
        if (group == 7) {
            return 'rwx'
        } else if (group == 1) {
            return '--x'
        } else if (group == 2) {
            return '-w-'
        } else if (group == 3) {
            return '-wx'
        } else {
            return 'rwx'
        }

        
    })
</script>

<main class="container playground">
    <pre class="jetbrains-mono-text">
        
    <!-- -{user == 7? 'rwx': 'r--' || user == 0? '--x' : '---'}{groupPerm()}{all}@   1 atharvatikhe  staff   687B  8 Nov 21:59 tsconfig.json -->
    -rw-<span>{groupPerm()}</span>r--@   1 user  staff   144B  8 Nov 21:59 file
    </pre>

    <div class="montserrat-text permissions">
        {#if rule === 1}
            Set permissions : {set_permission} 
        {:else} 
            <strong>Note: </strong> We need exactly 3 numbers to set permissions.
        {/if}
        
    </div>

    <!-- <input type="text" bind:value={group} placeholder="000"/> -->
    <input type="text" bind:value={permission} placeholder="000"/>
</main>