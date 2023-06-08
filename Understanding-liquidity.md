Mutiny has automatic lightning liquidity thanks to its LSP integration with Voltage's Flow 2.0 service. You can [read more about Flow 2.0 on Voltage's blog](https://voltage.cloud/blog/voltage-announcements/introducing-flow-v2/).

From a user's point of view, it's pretty simple:

1. Ask for money on lightning by creating an invoice.
2. When the sender pays that invoice, a lightning channels is automatically opened to you and the payment is pushed through that new channel, minus a fee that goes to pay for the channel creation.
3. Now you can send and receive on lightning. Send because you have funds on your side of the new lightning channel, and receive because the channel was opened with an extra margin beyond the amount you initially received.

If you exhaust the channel (as in, the original amount you received AND the extra margin is all on "your side" of the channel), then the next time you receive on lightning an additional channel will be opened. Now you will have the combined liquidity of both channels.