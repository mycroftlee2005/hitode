<script lang="ts">
  import Icon from "./Icon.svelte";
  import { t } from "../lib/i18n.svelte";
  import { nav } from "../lib/nav.svelte";
  import { call } from "../lib/bridge";
  import { device } from "../lib/device.svelte";
  import { startWithLocalFolders } from "../lib/storage";
  import { chooseInstallDisc, chooseInstallError } from "../lib/import-flow.svelte";

  let { compact = false }: { compact?: boolean } = $props();
  let open = $state(false);
  // The Files folder picker cannot hand a folder back on every install, but the
  // app's own Documents needs no scope, so iOS offers that list here (IOS-APP-1).
  const ios = $derived(device.platform === "ios");
  let wrapper: HTMLDivElement;
  let trigger: HTMLButtonElement;
  let first = $state<HTMLButtonElement>();
  $effect(() => { if (open) first?.focus(); });

  function close() {
    open = false;
    trigger.focus();
  }

  $effect(() => {
    if (open) return nav.onBack(() => { close(); return true; });
  });

  function pick(name: "import" | "scan") {
    open = false;
    nav.go({ name });
  }

  /** Scan a folder already in Hitode's own Documents, without the Files picker. */
  function pickLocal() {
    open = false;
    startWithLocalFolders();
    nav.go({ name: "scan" });
  }

  /** A disc image's setup installs the game (WINE-SES-12). */
  async function install() {
    open = false;
    try {
      const path = await call<string | null>("pick_game_file", { kind: "disc" }, null);
      if (!path) return;
      chooseInstallDisc(path);
      nav.go({ name: "install" });
    } catch (error) {
      chooseInstallError(String(error));
      nav.go({ name: "install" });
    }
  }
</script>

<svelte:window onpointerdown={(e) => { if (open && e.target instanceof Node && !wrapper.contains(e.target)) open = false; }} onkeydown={(e) => { if (open && e.key === "Escape") { e.preventDefault(); close(); } }} />

<div class="add-game" bind:this={wrapper}>
  <button class={compact ? "icon-btn" : "primary"} aria-label={t("添加游戏")} aria-expanded={open} bind:this={trigger} onclick={() => open = !open}>
    <Icon name="plus" size={compact ? 20 : 16} stroke={1.5} />
    {#if !compact}<span>{t("添加游戏")}</span>{/if}
  </button>
  {#if open}
    <div class="options" role="group" aria-label={t("添加游戏")}>
      <button class="quiet" bind:this={first} onclick={() => pick("import")}>{t("导入单个游戏")}</button>
      <button class="quiet" onclick={() => pick("scan")}>{t("批量导入")}</button>
      {#if ios}
        <button class="quiet" onclick={pickLocal}>{t("从 Hitode 目录选择")}</button>
      {/if}
      <button class="quiet" onclick={() => void install()}>{t("从光盘安装…")}</button>
    </div>
  {/if}
</div>

<style>
  .add-game { position: relative; }
  .options { position: absolute; top: calc(100% + 6px); right: 0; z-index: 8; min-width: 170px; display: grid; padding: 5px; text-align: left; background: var(--pop); border: 1px solid var(--line); border-radius: 12px; box-shadow: 0 8px 28px #0002; }
  .options button { padding: 9px 10px; }
  :global(:root[data-device="phone"]) .options button { min-height: 26px; }
</style>
