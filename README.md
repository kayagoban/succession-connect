# succession-connect

The connect-and-deploy dapp page for the SuccessionWallet browser plugin.

MetaMask/Rabby cannot inject `window.ethereum` into `chrome-extension://`
pages, so the deployment's SIGN ACT happens here — on a plain web page,
where the injected provider exists in the normal way.

The Succession extension prepares a deployment package (the public
`createWallet` inputs — registry, chainId, registryKey, firstSigner,
stipend, transactionRoot, hdPathIndex, blockOrigin, scheduleOrigin,
validity window, schedule width/root, max height ahead) and opens this
page with the package on the URL. Nothing secret rides; the mnemonic never
leaves the extension, and the registry inscribes the root and signer
on-chain moments later anyway.

Flow: EIP-6963 discovery → connect (MetaMask or Rabby) → Sepolia
asserted → the same variable rows the extension showed → sign →
inclusion watch. The extension tab watches `walletOf(firstSigner)` on
the registry and reunites with the user when the wallet exists.

Dependency-free by design. Testnet only.
