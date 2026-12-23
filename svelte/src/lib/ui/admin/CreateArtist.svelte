<script lang="ts">
  import { preventDefault } from 'svelte/legacy';

  import { afetch, apiUrl } from '#lib/http.ts';
  import type { Artist } from 'global.js';
  import LabeledInput from '#lib/ui/LabeledInput.svelte';
  import { artists, refreshArtists } from '#lib/data.ts';
  interface Props {
    children?: import('svelte').Snippet;
  }

  let { children }: Props = $props();

  const emailRegex =
    /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/;
  const phoneRegex = /^\(?([0-9]{3})\)?[-.\s]?([0-9]{3})[-.\s]?([0-9]{4})$/;

  let artist: Artist = $state({
    id: '',
    firstName: '',
    lastName: '',
    email: '',
    phone: ''
  });

  let success = $state('');
  let error = $state('');

  async function handleSubmit() {
    error = '';
    success = '';

    // Validate that first + last name are filled in, then use regex to validate email and phone
    if (!artist.firstName || !artist.lastName) {
      error = 'First and last name are required';
      return;
    }

    if (!emailRegex.test(artist.email)) {
      error = 'Invalid email';
      return;
    }

    if (!phoneRegex.test(artist.phone)) {
      error = 'Invalid phone number';
      return;
    }

    afetch(`${apiUrl}/api/artist`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(artist)
    })
      .then((res) => {
        if (res.ok) {
          console.log('Artist created');
          success = `Artist ${artist.firstName} ${artist.lastName} created`;
          artist = {
            id: '',
            firstName: '',
            lastName: '',
            email: '',
            phone: ''
          };

          refreshArtists();
        } else {
          res.text().then((text) => {
            console.error('Failed to create artist', text);
            error = text;
          });
        }
      })
      .catch((err) => {
        console.error('Failed to create artist', err);
        error = 'Failed to create artist';
      });
  }
</script>

{@render children?.()}
<form class="form" onsubmit={preventDefault(handleSubmit)}>
  <div class="flex">
    <LabeledInput bind:value={artist.firstName}>First Name</LabeledInput>

    <LabeledInput bind:value={artist.lastName}>Last Name</LabeledInput>
  </div>

  <div class="flex">
    <LabeledInput bind:value={artist.email} type="email">Email</LabeledInput>

    <LabeledInput bind:value={artist.phone}>Phone</LabeledInput>
  </div>

  {#if success}
    <div class="success">
      {success}
    </div>
  {/if}

  {#if error}
    <div class="error">
      {error}
    </div>
  {/if}

  <div
    class="button"
    role="button"
    tabindex="0"
    onclick={handleSubmit}
    onkeypress={(e) => {
      if (e.key === 'Enter') handleSubmit();
    }}
  >
    Create
  </div>
</form>

<style>
  .flex {
    width: 100%;
    display: flex;
    gap: 1rem;
    align-content: stretch;
  }

  .success {
    color: green;
    margin-top: 1rem;
  }

  .error {
    color: red;
    margin-top: 1rem;
  }

  .button {
    margin: 1rem 0;
  }
</style>
