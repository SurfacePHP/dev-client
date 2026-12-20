# Surface Dev Client v0.1.0

First source release for project-specific Android and iOS development builds.

- Pair by scanning a QR code or entering a local server address and token.
- Review the address before connecting. Returning Home clears the token.
- Inspect the native plugins included in the build and open Wi-Fi or Android USB setup instructions.

Install through [Composer using the GitHub repository](https://github.com/SurfacePHP/dev-client/blob/v0.1.0/README.md#use-this-launcher).
Use a [compatible SurfacePHP SDK](https://github.com/SurfacePHP/surface/commit/6f2c314e5e13ea2a14bc5827a6873e774ccc3be2).
The optional `surfacephp/qr-scanner` plugin supplies the native camera interface.

This release contains source code only. Build the client locally with your own
development configuration. Android launcher checked on a Redmi Note 15 Pro 5G.
The iOS launcher has not been verified on a simulator or physical device for this release.
