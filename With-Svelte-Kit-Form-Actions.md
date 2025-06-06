### Example Svelte Kit Form Actions

```ts
// +page.server.ts

import type { Actions } from "./$types.d.ts";

export const actions = {
  default: async ({ request }) => {
    const data = await request.formData();
    const { email, password, age } = Object.fromEntries(data);

    if (email === "susanettaindigo@puabook.com") {
      return {
        form_option: {
          reset: false,
          errors: [
            {
              path: "email",
              error: "user not exists with this email",
            },
          ],
        },
      };
    }
    return {
      data: {
        email,
        password,
        age,
      },
      form_option: {
        reset: true,
      },
    };
  },
} satisfies Actions;


```

```svelte
<script lang="ts">
	import type { PageProps } from './$types.d.ts';
	import { useForm } from '$lib/index.ts';
	import { z } from 'zod';

	const schema = z.object({
		email: z.string().email(),
		password: z.string().min(8),
		user: z.object({
			age: z.number()
		})
	});

	let { data, form }: PageProps = $props();
	$effect(() => console.log('🚀 data, form :- ', form));

	const { form: formPut } = useForm({
		initialValues: {
			email: 'susanettaindigo@puabook.com',
			password: '',
			user: {
				age: ''
			}
		},
		validation: { zod: schema }
	});
</script>

<form use:formPut.actionHandler method="POST">
	<div>
		<label for="age">User Age</label>
		<div>
			<input name="age" type="number" placeholder="age" bind:value={formPut.data.user.age} />
		</div>
		{#if formPut.errors['user.age']?.length}
			<p>{formPut.errors['user.age'].join(', ')}</p>
		{/if}
	</div>

	<!-- user name input -->
	<div>
		<label for="email">Email</label>
		<div>
			<input name="email" type="email" placeholder="email" bind:value={formPut.data.email} />
		</div>
		{#if formPut.errors['email']?.length}
			<p>{formPut.errors['email'].join(', ')}</p>
		{/if}
	</div>

	<!-- user email input -->
	<div>
		<label for="password">Password</label>
		<div>
			<input
				name="password"
				type="password"
				placeholder="password"
				bind:value={formPut.data.password}
			/>
		</div>
		{#if formPut.errors['password']?.length}
			<p>{formPut.errors['password'].join(', ')}</p>
		{/if}
	</div>

	<div>
		<button type="submit" disabled={formPut.isSubmitting}>
			{formPut.isSubmitting ? 'Submitting...' : 'Submit'}
		</button>

		<button type="button" onclick={() => formPut.reset()}> Reset </button>
	</div>
</form>
```


