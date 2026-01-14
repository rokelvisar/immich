<script lang="ts">
  import SettingSwitch from '$lib/components/shared-components/settings/setting-switch.svelte';
  import WebhookEditModal, { type Webhook } from '$lib/modals/WebhookEditModal.svelte';
  import { handleError } from '$lib/utils/handle-error';
  import { type UserResponseDto } from '@immich/sdk';
  import { Button, Icon, IconButton, modalManager } from '@immich/ui';
  import * as mdiIcons from '@mdi/js';
  import { mdiPencilOutline, mdiPlus, mdiTrashCanOutline } from '@mdi/js';
  import { t } from 'svelte-i18n';

  import { browser } from '$app/environment';
  import { onMount } from 'svelte';

  interface Props {
    user: UserResponseDto;
  }

  let { user: _ }: Props = $props();

  let webhooks = $state<Webhook[]>([]);

  onMount(() => {
    if (browser) {
      const stored = localStorage.getItem('webhooks');
      if (stored) {
        try {
          webhooks = JSON.parse(stored);
        } catch (error) {
          console.error('Failed to parse webhooks from local storage', error);
        }
      }
    }
  });

  const saveWebhooks = (newWebhooks: Webhook[]) => {
    try {
      webhooks = newWebhooks;
      if (browser) {
        localStorage.setItem('webhooks', JSON.stringify(newWebhooks));
      }
    } catch (error) {
      handleError(error, 'Failed to save webhooks');
    }
  };

  const handleAdd = async () => {
    const result = await modalManager.show(WebhookEditModal, {});
    if (result) {
      saveWebhooks([...webhooks, result]);
    }
  };

  const handleEdit = async (webhook: Webhook) => {
    const result = await modalManager.show(WebhookEditModal, { webhook });
    if (result) {
      const index = webhooks.findIndex((w) => w.id === webhook.id);
      if (index !== -1) {
        const newWebhooks = [...webhooks];
        newWebhooks[index] = result;
        saveWebhooks(newWebhooks);
      }
    }
  };

  const handleDelete = async (webhook: Webhook) => {
    const confirmed = await modalManager.showDialog({
      title: $t('delete'),
      prompt: $t('webhook_delete_confirmation'),
      confirmText: $t('delete'),
      cancelText: $t('cancel'),
    });

    if (confirmed) {
      const newWebhooks = webhooks.filter((w) => w.id !== webhook.id);
      saveWebhooks(newWebhooks);
    }
  };

  const handleToggle = (webhook: Webhook, checked: boolean) => {
    const index = webhooks.findIndex((w) => w.id === webhook.id);
    if (index !== -1) {
      const newWebhooks = [...webhooks];
      newWebhooks[index] = { ...webhook, enabled: checked };
      saveWebhooks(newWebhooks);
    }
  };
</script>

<section class="my-4">
  {#if webhooks.length > 0}
    {#each webhooks as webhook (webhook.id)}
      <div class="rounded-2xl border border-gray-200 dark:border-gray-800 mt-6 bg-slate-50 dark:bg-gray-900 p-5">
        <div class="flex gap-4 rounded-lg pb-4 transition-all justify-between place-items-center">
          <div class="flex gap-4 place-items-center">
            <div
              class="flex h-12 w-12 place-content-center place-items-center rounded-full bg-gray-200 dark:bg-gray-700 text-immich-fg dark:text-immich-dark-fg"
            >
              <Icon icon={(mdiIcons as Record<string, string>)[webhook.icon] || mdiIcons.mdiWebhook} size="24" />
            </div>

            <div class="text-start">
              <p class="text-immich-fg dark:text-immich-dark-fg font-medium">
                {webhook.name}
              </p>
              <p class="text-sm text-immich-fg/75 dark:text-immich-dark-fg/75">
                {webhook.url}
              </p>
            </div>
          </div>

          <div class="flex gap-2">
            <IconButton
              shape="round"
              color="secondary"
              variant="ghost"
              onclick={() => handleEdit(webhook)}
              icon={mdiPencilOutline}
              size="small"
              aria-label={$t('edit')}
            />
            <IconButton
              shape="round"
              color="secondary"
              variant="ghost"
              onclick={() => handleDelete(webhook)}
              icon={mdiTrashCanOutline}
              size="small"
              aria-label={$t('delete')}
            />
          </div>
        </div>

        <div class="dark:text-gray-200 text-immich-dark-gray">
          {#if webhook.description}
            <p class="text-sm my-2">{webhook.description}</p>
          {/if}
          <hr class="my-4 border border-gray-200 dark:border-gray-700" />
          <SettingSwitch
            title={$t('enabled')}
            subtitle=""
            checked={webhook.enabled}
            onToggle={(isChecked) => handleToggle(webhook, isChecked)}
          />
        </div>
      </div>
    {/each}
  {/if}

  <div class="flex justify-end mt-5">
    <Button shape="round" size="small" onclick={handleAdd} startIcon={mdiPlus}>{$t('add')}</Button>
  </div>
</section>
