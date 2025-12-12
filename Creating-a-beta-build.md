Best practice for beta, it's best to get everything merged into beta, and have the manifest tag updated in code.

Once merged a release should be cut from the beta branch and set as `pre-release`
  - Once that's merged to dev/main, same process but with `set as latest release`
Note: ensure github release tag should match the tag in the manifest

Example code:
- https://github.com/blocklessnetwork/b7s-browser-extension/blob/dev/extension/public/manifest.json#L4
- https://github.com/blocklessnetwork/b7s-browser-extension/blob/dev/extension/public/manifest.beta.json#L4
- accompanying pre-release: https://github.com/blocklessnetwork/b7s-browser-extension/releases/tag/v0.3.0.patch.4

<img width="1563" height="452" alt="image (1)" src="https://github.com/user-attachments/assets/2856c740-e771-4ce8-8273-9b9871211573" />
<img width="1201" height="645" alt="image (2)" src="https://github.com/user-attachments/assets/1923043c-2842-48be-819d-3f74dbac65a8" />
<img width="954" height="851" alt="image (3)" src="https://github.com/user-attachments/assets/2c8920da-3688-4296-9edb-fb5b92fd98a8" />
