<script lang="ts">
  import SettingInputField from '$lib/components/shared-components/settings/setting-input-field.svelte';
  import SettingSwitch from '$lib/components/shared-components/settings/setting-switch.svelte';
  import SettingTextarea from '$lib/components/shared-components/settings/setting-textarea.svelte';
  import { SettingInputFieldType } from '$lib/constants';
  import type { Webhook } from '$lib/types';
  import { Button, Icon, Modal, ModalBody, ModalFooter } from '@immich/ui';
  import * as mdiIcons from '@mdi/js';
  import {
    mdiBell,
    mdiCamera,
    mdiCheck,
    mdiCloudUpload,
    mdiCog,
    mdiDotsHorizontal,
    mdiEmail,
    mdiFolder,
    mdiLightningBolt,
    mdiRocketLaunch,
    mdiWebhook,
  } from '@mdi/js';
  import { untrack } from 'svelte';
  import { t } from 'svelte-i18n';

  interface Props {
    webhook?: Webhook;
    onClose: (webhook?: Webhook) => void;
  }

  let { webhook = undefined, onClose }: Props = $props();

  let name = $state(untrack(() => webhook?.name ?? ''));
  let url = $state(untrack(() => webhook?.url ?? ''));
  let icon = $state(untrack(() => webhook?.icon ?? 'mdiWebhook'));
  let description = $state(untrack(() => webhook?.description ?? ''));
  let enabled = $state(untrack(() => webhook?.enabled ?? true));
  let includePhotoData = $state(untrack(() => webhook?.includePhotoData ?? false));
  let includeAssetData = $state(untrack(() => webhook?.includeAssetData ?? false));

  const ICON_OPTIONS = [
    { value: 'mdiWebhook', label: 'Webhook', path: mdiWebhook },
    { value: 'mdiCloudUpload', label: 'Upload', path: mdiCloudUpload },
    { value: 'mdiRocketLaunch', label: 'Trigger', path: mdiRocketLaunch },
    { value: 'mdiLightningBolt', label: 'Instant', path: mdiLightningBolt },
    { value: 'mdiCog', label: 'Processing', path: mdiCog },
    { value: 'mdiBell', label: 'Notification', path: mdiBell },
    { value: 'mdiEmail', label: 'Email', path: mdiEmail },
    { value: 'mdiCamera', label: 'Camera', path: mdiCamera },
    { value: 'mdiFolder', label: 'Organize', path: mdiFolder },
  ];

  let isCustomIcon = $derived(!ICON_OPTIONS.some((o) => o.value === icon));
  const allIconNames = Object.keys(mdiIcons).filter((k) => k.startsWith('mdi'));

  const handleSave = () => {
    if (!name || !url) {
      return;
    }

    onClose({
      id: webhook?.id ?? crypto.randomUUID(),
      name,
      url,
      icon,
      description,
      enabled,
      includePhotoData,
      includeAssetData,
    });
  };
</script>

<Modal title={webhook ? $t('edit_webhook') : $t('create_webhook')} {onClose}>
  <ModalBody>
    <div class="flex flex-col gap-4">
      <SettingInputField inputType={SettingInputFieldType.TEXT} label={$t('name')} bind:value={name} required />
      <SettingInputField inputType={SettingInputFieldType.TEXT} label={$t('url')} bind:value={url} required />

      <div class="flex flex-col gap-1">
        <span class="text-sm font-medium text-immich-fg dark:text-immich-dark-fg uppercase">{$t('icon')}</span>
        <div class="flex flex-col gap-2">
          <div class="flex flex-wrap gap-4">
            {#each ICON_OPTIONS as option (option.value)}
              <button
                class="relative rounded-full p-2 transition-colors hover:bg-gray-100 dark:hover:bg-gray-800 {icon ===
                option.value
                  ? 'bg-immich-primary/10 text-immich-primary'
                  : 'text-gray-500 dark:text-gray-400'}"
                onclick={() => (icon = option.value)}
                title={option.label}
                type="button"
              >
                <Icon icon={option.path} size="24" />
                {#if icon === option.value}
                  <div class="absolute -right-1 -top-1 rounded-full bg-immich-primary p-0.5 text-white">
                    <Icon icon={mdiCheck} size="12" />
                  </div>
                {/if}
              </button>
            {/each}

            <button
              class="relative rounded-full p-2 transition-colors hover:bg-gray-100 dark:hover:bg-gray-800 {isCustomIcon
                ? 'bg-immich-primary/10 text-immich-primary'
                : 'text-gray-500 dark:text-gray-400'}"
              onclick={() => (icon = 'mdiPencil')}
              title="Custom"
              type="button"
            >
              <Icon icon={mdiDotsHorizontal} size="24" />
              {#if isCustomIcon}
                <div class="absolute -right-1 -top-1 rounded-full bg-immich-primary p-0.5 text-white">
                  <Icon icon={mdiCheck} size="12" />
                </div>
              {/if}
            </button>
          </div>

          {#if isCustomIcon}
            <div class="flex gap-4 items-end">
              <div class="flex-1">
                <SettingInputField
                  inputType={SettingInputFieldType.TEXT}
                  label="CUSTOM ICON"
                  bind:value={icon}
                  list="icon-suggestions"
                />
                <datalist id="icon-suggestions">
                  {#each allIconNames as name (name)}
                    <option value={name}></option>
                  {/each}
                </datalist>
              </div>
              <div
                class="flex h-12 w-12 place-content-center place-items-center rounded-full bg-gray-200 dark:bg-gray-700 text-immich-fg dark:text-immich-dark-fg mb-4"
              >
                <Icon
                  icon={(mdiIcons as Record<string, string>)[icon] || (mdiIcons as Record<string, string>)['mdiHelp']}
                  size="24"
                />
              </div>
            </div>
          {/if}
        </div>
      </div>

      <SettingTextarea label={$t('description')} bind:value={description} />

      <div class="flex flex-col gap-2">
        <SettingSwitch title={$t('enabled')} bind:checked={enabled} />
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <SettingSwitch title={$t('send_photo_data')} bind:checked={includePhotoData} />
          <SettingSwitch title={$t('send_asset_data')} bind:checked={includeAssetData} />
        </div>
      </div>
    </div>
  </ModalBody>
  <ModalFooter>
    <div class="flex justify-end gap-2">
      <Button color="secondary" onclick={() => onClose()}>{$t('cancel')}</Button>
      <Button onclick={handleSave} disabled={!name || !url}>{$t('save')}</Button>
    </div>
  </ModalFooter>
</Modal>
