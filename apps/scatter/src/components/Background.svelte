
<script lang="ts">
    import { Rectangle, Sprite } from 'pixi-svelte';
    import { FadeContainer } from 'components-pixi';
    import { SECOND } from 'constants-shared/time';

    import { getContext } from '../game/context';

    const context = getContext();

    const canvas = $derived(
        context.stateLayoutDerived.canvasSizes()
    );

    const showBaseBackground = $derived(
        context.stateGame.gameType === 'basegame'
    );

    const showFeatureBackground = $derived(
        context.stateGame.gameType === 'freeSpins'
    );
</script>

<Rectangle
    {...canvas}
    backgroundColor={0x000000}
    zIndex={-3}
/>

<FadeContainer
    show={showBaseBackground}
    duration={SECOND}
    zIndex={-2}
>
    <Sprite
        key="dominionBackground"
        width={canvas.width}
        height={canvas.height}
    />
</FadeContainer>

<FadeContainer
    show={showFeatureBackground}
    duration={SECOND}
    zIndex={-1}
>
    <Sprite
        key="dominionBonusBackground"
        width={canvas.width}
        height={canvas.height}
    />
</FadeContainer>
