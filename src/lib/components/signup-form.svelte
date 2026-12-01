<script lang="ts">
	import * as Card from "#lib/components/ui/card/index.js";
	import * as Field from "#lib/components/ui/field/index.js";
	import { Button } from "#lib/components/ui/button/index.js";
	import { Input } from "#lib/components/ui/input/index.js";
	import type { ComponentProps } from "svelte";
	import * as Dialog from "#lib/components/ui/dialog/index.js";
  
	import { authClient } from "#lib/auth.client.ts";

	import { goto } from "$app/navigation";
	import { resolve } from "$app/paths";
	import { toast } from "svelte-sonner";

	const session = authClient.useSession();

	if ($session.data) {
		// not for logged in people!
		goto(resolve("/"))
  	}

	let name = $state("")
	let email = $state("")
    let pass1 = $state("")
    let pass2 = $state("")

	async function signup() {
		if (pass1 == pass2) {
			const {data, error} = await authClient.signUp.email({name, email, password:pass1})
			if (data) {
				goto(resolve("/"))
			} else {
				toast.error(error.message ?? "Account Creation Failed", { position: "top-center" })
			}
		} else {
			toast.error("passwords do not match", { position: "top-center" })
		}
	}
</script>

<Dialog.Root open={!$session.isPending} onOpenChange={()=>{goto(resolve("/"))}} >
	<Dialog.Content class="sm:max-w-sm">
	<Dialog.Header>
		<Dialog.Title>Create an account</Dialog.Title>
		<Dialog.Description>Enter your information below to create your account</Dialog.Description>
	</Dialog.Header>
		<form class="max-h-[50vh] overflow-y-auto scrollbar-thin">
			<Field.Group>
				<Field.Field>
					<Field.Label for="name">Full Name</Field.Label>
					<Input bind:value={name} id="name" type="text" placeholder="John Doe" required />
				</Field.Field>
				<Field.Field>
					<Field.Label for="email">Email</Field.Label>
					<Input bind:value={email} id="email" type="email" placeholder="m@example.com" required />
					<Field.Description>
						We'll use this to contact you. We will not share your email with anyone else.
					</Field.Description>
				</Field.Field>
				<Field.Field>
					<Field.Label for="password">Password</Field.Label>
					<Input bind:value={pass1} id="password" type="password" required />
					<Field.Description>Must be at least 8 characters long.</Field.Description>
				</Field.Field>
				<Field.Field>
					<Field.Label for="confirm-password">Confirm Password</Field.Label>
					<Input bind:value={pass2} id="confirm-password" type="password" required />
					<Field.Description>Please confirm your password.</Field.Description>
				</Field.Field>
				<Field.Group>
					<Field.Field>
						<Button type="submit" onclick={signup}>Create Account</Button>
						<Field.Description class="px-6 text-center">
							Already have an account? <a href="/login">Sign in</a>
						</Field.Description>
					</Field.Field>
				</Field.Group>
			</Field.Group>
		</form>
	</Dialog.Content>
</Dialog.Root>
