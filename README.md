# Stellar Testnet Pay

A beginner-friendly decentralized application (DApp) to send and receive XLM (Stellar's native asset) on the Stellar Testnet.

**⚠️ TESTNET ONLY** - This app only works with Stellar Testnet. No real XLM is used or at risk.

## What is Stellar?

Stellar is a decentralized platform for money transfers. It allows anyone to send money across the globe quickly and cheaply.

## What is Testnet?

Testnet is a testing environment for Stellar. Everything works exactly like Mainnet, but the XLM has no real value. It's perfect for learning and development.

## What is Freighter?

Freighter is a browser wallet for Stellar. It:
- Securely stores your Stellar address (public key)
- Never exposes your secret key to websites
- Signs transactions on your behalf
- Works with any Stellar DApp

## Features

✅ **Connect Freighter Wallet** - Securely connect your Freighter wallet
✅ **Check Balance** - View your testnet XLM balance
✅ **Send XLM** - Send XLM to any Stellar address
✅ **Transaction History** - View confirmed transactions on Stellar Expert
✅ **Error Handling** - Clear, beginner-friendly error messages
✅ **Testnet Safe** - Testnet-only. No real money is used.

## Security

- ✓ Your private key **never** leaves Freighter
- ✓ This app **never** asks for your secret key
- ✓ All transaction signing happens in your wallet
- ✓ We don't store any private data

## Prerequisites

- **Node.js** 22.x or newer ([Download](https://nodejs.org/))
- **npm** or **pnpm** (comes with Node.js)
- **Freighter Wallet** ([Install from Chrome Web Store](https://chromewebstore.google.com/detail/freighter/bcchcccohpeagolaojkbambkhecpflgh))
- A modern web browser (Chrome, Firefox, Edge, Safari)

## Installation

### Step 1: Install Node.js

1. Go to [nodejs.org](https://nodejs.org/)
2. Download the LTS version (22.x or newer)
3. Install it following the official instructions
4. Verify installation:

```bash
node --version
npm --version
```

### Step 2: Install Dependencies

Navigate to the project directory and install dependencies:

```bash
npm install
```

This installs:
- React 19
- Vite (fast build tool)
- @stellar/stellar-sdk (Stellar JavaScript SDK)
- @stellar/freighter-api (Freighter wallet integration)

## Running the Application

### Development Mode

Start the development server with hot reload:

```bash
npm run dev
```

This opens the app at `http://localhost:5173`

The app will automatically reload when you make code changes.

### Production Build

Build for production:

```bash
npm run build
```

This creates an optimized build in the `dist/` folder.

Preview the build:

```bash
npm run preview
```

## Getting Testnet XLM

To test the app, you need testnet XLM. Here's how:

1. **Open Freighter**
   - Click the Freighter icon in your browser
   - Connect/create a wallet

2. **Copy Your Address**
   - In Freighter, you'll see your public key (starts with "G")
   - Copy it (click to copy)

3. **Go to Friendbot**
   - Visit [https://friendbot.stellar.org/](https://friendbot.stellar.org/)
   - Paste your address in the text field
   - Click "Get 10,000 XLM"

4. **Confirm Receipt**
   - Go back to this app and click "Refresh" in the Balance section
   - You should see 10,000 XLM

**Friendbot Limits**: You can get 10,000 testnet XLM every 24 hours per account.

## How to Use

### 1. Connect Your Wallet

1. Click **"Connect Freighter Wallet"**
2. Freighter will show a permission prompt
3. Click **"Allow"**
4. Your public address will appear

### 2. Check Your Balance

After connecting, you'll see your XLM balance in the purple card.

Click **"Refresh"** to get the latest balance.

### 3. Send XLM

1. Fill in the form:
   - **Recipient Stellar Address** - Enter the recipient's public key (starts with "G")
   - **Amount** - How much XLM to send (e.g., "10.5")

2. Click **"Send XLM"**

3. Freighter will show a signing prompt. Review the transaction details and click **"Sign"**

4. The transaction is submitted to Stellar Testnet

5. After a few seconds, you'll see the result:
   - Transaction hash
   - View the transaction on Stellar Expert by clicking the link

### 4. View Transactions

Every successful transaction shows a link to Stellar Expert Testnet, where you can:
- See the full transaction details
- Confirm the recipient received the XLM
- Check the transaction fee
- View the ledger date/time

## Example Transactions

### Send XLM to a Friend

```
Recipient: GBPV2JPSQB6YJTYCQFQHCLTVMB4YSYYX2P6Y2BGOZD76SPJXL4SHLKS
Amount: 50.00
```

### Receive XLM

Ask your friend to send to your address (visible after connecting Freighter):

```
Your Address: G...your address here...
```

## Troubleshooting

### "Freighter wallet not installed"

**Solution**: Install Freighter from the [Chrome Web Store](https://chromewebstore.google.com/detail/freighter/bcchcccohpeagolaojkbambkhecpflgh)

### "Please switch Freighter to Stellar Testnet"

**Solution**: 
1. Click the Freighter icon
2. Look for a network selector (usually at the top)
3. Switch to "Testnet" or "TESTNET_PASSPHRASE"

### "Wallet connection rejected"

**Solution**: In Freighter, you need to click "Allow" to grant this app permission to see your address. This is a security feature.

### "Invalid recipient address"

**Solution**: Make sure the recipient address:
- Starts with "G"
- Is exactly 56 characters long
- Has no spaces or special characters

### "Insufficient balance"

**Solution**: 
1. You don't have enough XLM to send
2. Use Friendbot to get more testnet XLM (10,000 every 24 hours)

### "Transaction failed"

**Solution**: This usually means:
- Network is temporarily unavailable (wait a moment and retry)
- The recipient address is invalid
- The recipient account needs a trustline (unlikely for XLM)

Try again in a moment or check the error message for details.

### "User rejected transaction signing"

**Solution**: You clicked "Reject" in the Freighter signing prompt. Click "Send XLM" again and click "Sign" in Freighter this time.

## Project Structure

```
stellar-testnet-pay/
├── src/
│   ├── components/
│   │   ├── WalletConnect.tsx      # Freighter connection
│   │   ├── WalletConnect.css
│   │   ├── Balance.tsx             # Balance display
│   │   ├── Balance.css
│   │   ├── SendXLM.tsx             # Send form
│   │   └── SendXLM.css
│   ├── hooks/
│   │   └── useFreighter.ts         # Freighter wallet hook
│   ├── lib/
│   │   └── stellar.ts              # SDK configuration
│   ├── services/
│   │   └── stellar.ts              # Stellar operations
│   ├── App.tsx                     # Main app component
│   ├── App.css
│   ├── main.tsx                    # Entry point
│   └── index.css
├── package.json
├── vite.config.ts
├── tsconfig.json
└── README.md
```

## API Reference

### Freighter Hook

```typescript
const { connected, address, network, sign, connect, disconnect } =
  useFreighter();
```

- `connected` - Boolean, wallet is connected
- `address` - String, public key (G...)
- `network` - String, current network (TESTNET_PASSPHRASE or PUBLIC)
- `connect()` - Async, request wallet access
- `disconnect()` - Clear connection state
- `sign(xdr, networkPassphrase)` - Async, sign transaction

### Stellar Service

```typescript
// Get XLM balance
const balance = await getBalance(address); // Returns "100.50"

// Build a payment transaction
const xdr = await buildPaymentTransaction(source, destination, "50.00");

// Submit a signed transaction
const { hash } = await submitTransaction(signedXdr);

// Get Stellar Expert URL
const url = getStellarExpertUrl(hash);
```

## Technology Stack

- **React 19** - UI framework
- **TypeScript** - Type-safe JavaScript
- **Vite** - Lightning-fast build tool
- **@stellar/stellar-sdk v16** - Stellar SDK
- **@stellar/freighter-api v4** - Freighter wallet integration
- **CSS3** - Styling with CSS variables

## Environment

This app uses:
- **Horizon API**: https://horizon-testnet.stellar.org
- **Soroban RPC**: https://soroban-testnet.stellar.org
- **Network Passphrase**: `Test SDF Network ; September 2015`

All configuration is in `src/lib/stellar.ts`

## Learning Resources

- [Stellar Developers](https://developers.stellar.org/)
- [JavaScript SDK Docs](https://stellar.github.io/js-stellar-sdk/)
- [Freighter Docs](https://freighter.app/docs/)
- [Testnet Status](https://status.stellar.org/)
- [Stellar Expert Testnet](https://stellar.expert/explorer/testnet/)

## Common Questions

### Q: Is my testnet XLM real?

**A**: No. Testnet XLM has no value. It's only for testing. If you want to test with real XLM, you'd need Mainnet funds.

### Q: Can I use this on Mainnet?

**A**: No, this app is hardcoded for Testnet only. That's intentional for safety.

### Q: What if I lose my secret key?

**A**: Your secret key is stored **only in Freighter**, not in this app. If you lose it:
1. Uninstall Freighter
2. Reinstall it
3. Create a new wallet with a new secret key
4. That's your new account

Old accounts are inaccessible without the secret key.

### Q: How long does a transaction take?

**A**: Typically 3-5 seconds on Testnet. Sometimes up to 10 seconds. Mainnet is slightly faster.

### Q: Can I transfer between accounts?

**A**: Yes! After connecting, you'll see your address. Ask someone else to send to it. Or create a second wallet with Freighter for testing.

### Q: What if the "Send XLM" button does nothing?

**A**: Make sure:
1. Your wallet is connected (you should see your address)
2. You have enough XLM (at least 1 for the transfer + fees)
3. The recipient address is valid
4. You're connected to Testnet (not Mainnet)

## Support & Issues

If something doesn't work:

1. Check the error message - it usually tells you what's wrong
2. Refresh the browser page
3. Check the [Stellar Status Page](https://status.stellar.org/) - testnet might be down
4. Check [Stellar Developers Docs](https://developers.stellar.org/)

## Development

### Install Dependencies

```bash
npm install
```

### Start Development Server

```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

### Build for Production

```bash
npm run build
```

### Type Check

```bash
npx tsc --noEmit
```

### Lint Code

```bash
npm run lint
```

## License

This project is open source and available under the MIT License.

## Acknowledgments

Built with:
- [Stellar](https://stellar.org/) - The platform
- [React](https://react.dev/) - The framework
- [Vite](https://vitejs.dev/) - The build tool
- [Freighter](https://freighter.app/) - The wallet

## Next Steps

After you've mastered Stellar Testnet Pay, explore:

1. **More Complex Transactions** - Set up trustlines for custom assets
2. **Smart Contracts** - Deploy and interact with Stellar smart contracts
3. **Multi-Signature** - Use multiple signatures for transaction approval
4. **Payment Channels** - Send multiple payments without writing to ledger
5. **SEP Standards** - Implement SEP-24 for fiat onramps/offramps

Happy testing! 🚀

