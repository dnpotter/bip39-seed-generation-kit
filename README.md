# Manual BIP-39 Seed Generation Kit

Generate a 24-word BIP-39 seed phrase using manually generated entropy (for example coin flips or dice rolls), without relying on a computer or hardware random number generator to create your secret.

The kit walks you through generating all 256 bits of entropy manually. The only step that cannot realistically be performed by hand is calculating the final (24th) BIP-39 checksum word<sup>*</sup>, which can be done using a trusted hardware wallet or the included offline tool.

## Who Is This For?

This kit is intended for users who wish to generate a BIP-39 recovery phrase using their own source of physical randomness rather than relying on the random number generator built into a hardware wallet or computer.

## Requirements

1. A source of randomness, such as a fair coin, a casino-quality six-sided die, or another fair N-sided die.

2. A hardware wallet or other trusted device capable of calculating the 24th (checksum) word<sup>*</sup>, such as a Coldcard, Blockstream Jade, Foundation Passport, SeedSigner, or an air-gapped computer running appropriate software.
   
   Not all hardware wallets support calculating the final checksum word so if you do not have such a device, the repository includes a self-contained `bip39-final-word.html` page that performs only the checksum calculation. See the security notes below before using it.

## Usage

Full instructions are given in **BIP39 Seed Generation Kit.pdf**.

## Using `bip39-final-word.html` (Optional)

The safest way to calculate the final word is to use one of the hardware devices mentioned in the pdf.

If that is not possible, you may use the included `bip39-final-word.html`, provided you understand the security considerations.

> `bip39-final-word.html` is a completely self-contained HTML page.
>
> - It contains no external libraries.
> - It performs no network requests.
> - It uses no local storage.
> - It does not transmit or save your seed phrase.
>
> Assuming the file has not been modified and your device is free from malware, it should be safe to use offline.
>
> **DON'T TRUST. VERIFY.** Review the source code yourself before using it.

#### Recommended procedure

1. Download `bip39-final-word.html`.

2. Verify its integrity using the SHA-256 checksum and/or OpenSig signature.

   ```
   v1.0.0
   
   SHA-256:
     82fa196f4814c85c4da1f687fa462a8b6c3825815768e1bcd438f590ce1478ea

   OpenSig Signature
     Fingerprint - 25c91ad8e0f9c31946f35c3e5a84857659f0378d86a3e8117caae4a864823ef6
     Signing Address - 0x79994C8114f46f5eD4904a4Ab6B7dC22D7987A91
   ```

3. Prepare a device that you trust.
   - Ideally use a freshly installed offline operating system.
   - Alternatively, factory-reset an old phone, remove the SIM card, and enable Airplane Mode.

4. Disconnect the device from all networks.

5. Copy `bip39-final-word.html` to the device.

6. Open the file locally in a browser.
   - Disable browser extensions.
   - Use a private/incognito window if available.

7. Enter your 23 manually generated words together with the final 3 entropy bits, then calculate the 24th word.

8. Record the complete 24-word seed phrase securely.

9. Once finished, securely erase the HTML file if desired and ensure the seed phrase has never been stored on an internet-connected device.

---
\* *The 24th word contains your final 3 bits of entropy together with an 8-bit checksum. The checksum is derived from the first 8 bits of the SHA-256 hash of the complete 256-bit entropy, allowing the integrity of the BIP-39 mnemonic to be verified.*

