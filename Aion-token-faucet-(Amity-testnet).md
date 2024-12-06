# Aion token faucet (Amity testnet)

**What it is:**

The [Amity Faucet](https://gitter.im/aionnetwork/amity-faucet_little-dripper#) was created to provide developers with Aion tokens on the Amity test network for use in testing and developing applications on the Open Application Network. The faucet is an automated tool that is set up to distribute a specific amount of tokens on daily (24hr) intervals. 

**How to use it:**

Login to the [Amity Faucet](https://gitter.im/aionnetwork/amity-faucet_little-dripper#) and paste your Aion address in the chat. The "faucet-bot" will then confirm that your request has been processed and will share a link to the explorer with that specific transaction hash for you to verify the transfer. This can be done once every 24hrs. Ensure that whatever wallet or tool that you are using is configured to operate on the Amity test network.

![ ](https://aion.theoan.com/aion-readme/f2ba654-Screen_Shot_2021-04-29_at_2.34.30_PM.png)

**FAQ:**

**1. I entered my address and did not receive tokens.**

The [Faucet](https://gitter.im/aionnetwork/amity-faucet_little-dripper#) is set to a 24hr schedule; check the faucet chat for a message from the "faucet-bot," who will inform you if you've requested too recently within that timeframe. If you have, please reattempt after 24hrs.

**2. Do I have to make an account to use this tool?**

The [Faucet](https://gitter.im/aionnetwork/amity-faucet_little-dripper#) is a gitter project; you can use your Github, Gitlab, or twitter account to sign in. You can review Gitlabs policies [here](https://gitlab.com/gitterHQ/webapp/-/blob/develop/docs/oauth-scopes.md) for more information.

**3. I've entered my address and received confirmation that the request was processed, but I don't see any Aion in my account.**

The Aion Faucet only distributes Aion to accounts on the Amity test network. Ensure that whatever wallet or tool that you are using to access your account is set to Amity rather then mainnet.

**4. Where can I view the transaction hash of the the faucet providing my address with tokens?**

The "faucet-bot" will post a response to your message stating *"processed request"* followed by a URL; this URL includes your transaction hash, and clicking it will bring you to the explorer where you can review the transaction details.

**5. Is there a node that I can use for testing?**

Glad you asked! Check out [http://amity-node.theoan.com/](http://amity-node.theoan.com/) this node supports Java and RPC.