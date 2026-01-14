<script lang="ts">
  import type { Webhook } from '$lib/types';
  import type { AssetResponseDto } from '@immich/sdk';
  import { IconButton, toastManager } from '@immich/ui';
  import * as mdiIcons from '@mdi/js';

  import { getAssetOriginalUrl } from '$lib/utils';

  interface Props {
    asset: AssetResponseDto;
    webhook: Webhook;
    onAction?: () => void;
  }

  let { asset, webhook, onAction }: Props = $props();
  let isSuccess = $state(false);

  const handleWebhook = async () => {
    try {
      let currentWebhook = webhook;
      try {
        const stored = localStorage.getItem('webhooks');
        if (stored) {
          const webhooks = JSON.parse(stored) as Webhook[];
          const found = webhooks.find((w) => w.id === webhook.id);
          if (found) {
            currentWebhook = found;
          }
        }
      } catch (error) {
        console.warn('Failed to refresh webhook settings from storage', error);
      }

      // Replace [assetId] placeholder if present, otherwise append it
      let targetUrl = currentWebhook.url;
      if (targetUrl.includes('[assetId]')) {
        targetUrl = targetUrl.replace('[assetId]', asset.id);
      } else {
        targetUrl = targetUrl.endsWith('/') ? `${targetUrl}${asset.id}` : `${targetUrl}/${asset.id}`;
      }

      let photoData = undefined;
      if (currentWebhook.includePhotoData) {
        try {
          const url = getAssetOriginalUrl({ id: asset.id });
          const response = await fetch(url);
          if (response.ok) {
            const blob = await response.blob();
            photoData = await new Promise<string>((resolve, reject) => {
              const reader = new FileReader();
              reader.addEventListener('loadend', () => resolve(reader.result as string));
              reader.addEventListener('error', reject);
              reader.readAsDataURL(blob);
            });
          }
        } catch (error) {
          console.error('Failed to fetch photo data', error);
          toastManager.danger(`Failed to fetch photo data for ${currentWebhook.name}`);
          return;
        }
      }

      const body = {
        ownerId: asset.ownerId,
        assetData: currentWebhook.includeAssetData ? asset : { id: asset.id },
        photoData,
      };

      await fetch(targetUrl, {
        mode: 'no-cors',
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(body),
      });

      toastManager.success(`Triggered ${currentWebhook.name}`);
      isSuccess = true;
      setTimeout(() => (isSuccess = false), 4000);
    } catch (error) {
      console.error(error);
      toastManager.danger(`Error triggering ${webhook.name}`);
    }

    if (onAction) {
      onAction();
    }
  };
</script>

<IconButton
  color="secondary"
  shape="round"
  variant="ghost"
  icon={isSuccess ? mdiIcons.mdiCheckCircle : (mdiIcons as Record<string, string>)[webhook.icon] || mdiIcons.mdiWebhook}
  class={isSuccess ? '!text-green-600 dark:!text-green-500' : ''}
  aria-label={webhook.name}
  title={webhook.description || webhook.name}
  onclick={handleWebhook}
/>
