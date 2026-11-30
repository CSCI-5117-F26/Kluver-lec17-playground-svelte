<script lang="ts">
	import * as Card from "#lib/components/ui/card/index.js";
	import { Button, buttonVariants } from "#lib/components/ui/button/index.js";
	import { FieldGroup, Field, FieldLabel, FieldDescription } from "#lib/components/ui/field/index.js";
	import { Input } from "#lib/components/ui/input/index.js";

    import { authClient } from "#lib/auth.client.ts";

	import * as Dialog from "#lib/components/ui/dialog/index.js";
	import { goto } from "$app/navigation";
	import { resolve } from "$app/paths";
	import { toast } from "svelte-sonner";

	const session = authClient.useSession();

	if ($session.data) {
		// not for logged in people!
		goto(resolve("/"))
  	}

	let email = $state("")
    let pass = $state("")
	let remember_me = $state(false)


	const id = $props.id();
	async function sign_in() {
		const res = await authClient.signIn.email({email, password:pass, rememberMe: remember_me} )
		console.log(res)
		if (res.data) {
			goto(resolve("/"))
		} else {
			toast.error(res.error.message ?? "Login Failed", { position: "top-center" })
		}
	}
</script>

<Dialog.Root open={!$session.isPending} onOpenChange={()=>{goto(resolve("/"))}} >
	<Dialog.Content class="sm:max-w-sm">
		<Dialog.Header>

			<Dialog.Title class="text-2xl">Login</Dialog.Title>
			<Dialog.Description>Enter your email below to login to your account</Dialog.Description>
		</Dialog.Header>
		<form>
				<FieldGroup>
					<Field>
						<FieldLabel for="email-{id}">Email</FieldLabel>
						<Input bind:value={email} id="email-{id}" type="email" placeholder="m@example.com" required />
					</Field>
					<Field>
						<div class="flex items-center">
							<FieldLabel for="password-{id}">Password</FieldLabel>
							<!-- <a href="##" class="ms-auto inline-block text-sm underline"> Forgot your password? </a> -->
						</div>
						<Input bind:value={pass} id="password-{id}" type="password" required />
					</Field>
					<Field>
						<Button onclick={sign_in} type="submit" class="w-full">Login</Button>
						<FieldDescription class="text-center">
							Don't have an account? <a href="/signup">Sign up</a>
						</FieldDescription>
					</Field>
				</FieldGroup>
			</form>

		<Field.Group>
			<Field.Field>
				<Label for="name-1">Name</Label>
				<Input id="name-1" name="name" defaultValue="Pedro Duarte" />
			</Field.Field>
			<Field.Field>
				<Label for="username-1">Username</Label>
				<Input id="username-1" name="username" defaultValue="@peduarte" />
			</Field.Field>
		</Field.Group>

	</Dialog.Content>
</Dialog.Root>

