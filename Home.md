This wiki documents supplementary information necessary for using the `sample-command-tailscaled` example workflow.

<p align="center">
<img src="https://github.com/user-attachments/assets/a6b1f44f-d8c2-4183-939c-9b7cc4071804" alt="Example of the sample command being run as-is" width="60%" />
</p>

# Obtain Tailscale auth key

To connect to a Tailscale network with this Command workflow, you will need to obtain an auth key for non-interactive logins with your Tailscale account. Please see the Tailscale documentation for [more information on auth keys](https://tailscale.com/kb/1085/auth-keys), and in particular, the [Best Practices](https://tailscale.com/kb/1085/auth-keys#best-practices) for using auth keys.

From the [Keys](https://login.tailscale.com/admin/settings/keys) page of the Tailscale admin dashboard:

1. Click on *Generate auth key...*
2. Configure the key to be *Reusable*
3. Set the key as *Ephemeral* to ensure the container for your Command workflow is removed from your Tailscale network after it finishes running.

![Screenshot of the Tailscale admin dashboard showing the proper settings to configure for your auth key](https://github.com/user-attachments/assets/0c85bf1c-882b-4276-82dd-c8900787f314)

