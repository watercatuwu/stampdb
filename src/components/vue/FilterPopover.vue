<template>
    <div id="demo-popover" class="popover">
        <button type="button" class="btn-lg-icon-outline" data-tooltip="篩選" data-side="bottom" data-align="end"
            aria-expanded="false" aria-controls="demo-popover-popover">
            <span class="iconify-inline" data-icon="material-symbols:filter-list"></span>
        </button>
        <div id="demo-popover-popover" data-popover aria-hidden="true" class="w-80" data-side="bottom" data-align="end">
            <div class="grid gap-4">
                <header class="grid gap-1.5">
                    <h4 class="leading-none font-medium">Dimensions</h4>
                    <p class="text-muted-foreground text-sm">Set the dimensions for the layer.</p>
                </header>
                <form class="form grid gap-2">
                    <div class="grid grid-cols-3 items-center gap-4">
                        <label for="demo-popover-width">Width</label>
                        <input type="text" id="demo-popover-width" value="100%" class="col-span-2 h-8" autofocus />
                    </div>
                    <div class="grid grid-cols-3 items-center gap-4">
                        <label for="demo-popover-max-width">Max. width</label>
                        <input type="text" id="demo-popover-max-width" value="300px" class="col-span-2 h-8" />
                    </div>
                    <div class="grid grid-cols-3 items-center gap-4">
                        <label for="demo-popover-height">Height</label>
                        <input type="text" id="demo-popover-height" value="25px" class="col-span-2 h-8" />
                    </div>
                    <div class="grid grid-cols-3 items-center gap-4">
                        <label for="demo-popover-max-height">Max. height</label>
                        <input type="text" id="demo-popover-max-height" value="none" class="col-span-2 h-8" />
                    </div>
                </form>
            </div>
        </div>
    </div>
</template>