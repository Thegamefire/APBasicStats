<script lang="ts">
    import '../layout.css';
    import {onMount} from "svelte";
    import {source} from "sveltekit-sse";
    import type {GeneralSlotData} from "$lib/server/tracker";
    import {Progressbar} from "flowbite-svelte";

    let slotData: { [slot: string]: GeneralSlotData } = $state({});
    onMount(() => {
        const trackerSource = source("/api/tracker").select("message");

        const unsubscribe = trackerSource.subscribe((message: string | null) => {
            if (!message) return;
            let msg = undefined;
            try {
                msg = JSON.parse(message);
            } finally {
                if (!msg) {
                    console.error("Failed to parse message", message);
                }
            }
            console.log("Recevied message", message)

            switch (msg.cmd) {
                case "GeneralState":
                    slotData = msg.data.slotData;
                    break;

                case "LocationUpdate": {
                    const slot = slotData[msg.data.slot];

                    if (slot) {
                        slot.collectedChecksCount = msg.data.collectedChecksCount;
                    }

                    break;
                }
            }
        });

        return () => {
            unsubscribe?.();
        };
    });


    let totalCount = $derived((() => {
        let total = 0;
        for (let slot in slotData) {
            total += slotData[slot].totalChecksCount;
        }
        return total;
    })());
    let collectedCount = $derived((() => {
        let collected = 0;
        for (let slot in slotData) {
            collected += slotData[slot].collectedChecksCount;
        }
        return collected;
    })());

    let percentage = $derived(collectedCount * 100 / totalCount);
</script>

<div class="w-full flex flex-col items-center font-bold text-5xl dark:text-white">
    <div class="flex justify-between w-full mb-2">
        <span>{percentage.toFixed(2)}%</span>
        <span>{collectedCount} / {totalCount}</span>
    </div>
    <span class="w-full p-2 border-10 border-black dark:border-white rounded-full">
        <Progressbar class="dark:bg-zinc-700" size="h-8"
                     progress={percentage}/>
    </span>
</div>