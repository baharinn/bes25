# 🔧 Fixing "No Active Keys" Error

## The Issue
Your site is missing the **ChestManager Object ID** configuration. This needs to be set up before the site can work properly.

## How to Fix

### Option 1: Find Existing ChestManager (If Already Created)

If you've already created a ChestManager, you need to find its Object ID. Run this command in your browser console when connected to your wallet:

```javascript
// This will show all your transactions
// Look for a transaction where you called "create_manager"
// The output will show the created ChestManager object ID
```

Or use the Sui Explorer:
1. Go to https://suivision.xyz/ or https://suiscan.xyz/testnet
2. Search for your package ID: `0x50c1fef52ce9a6bf81522871aa0798d2ca67431b209759c50e1c072c0b505cdc`
3. Look for shared objects of type `ChestManager`
4. Copy the Object ID

### Option 2: Create New ChestManager

If you haven't created a ChestManager yet, run this command:

```bash
cd c:\Users\AsusPC\Desktop\sui\contracts

sui client call \
  --package 0x50c1fef52ce9a6bf81522871aa0798d2ca67431b209759c50e1c072c0b505cdc \
  --module ticket_chest_game \
  --function create_manager \
  --type-args 0x2::sui::SUI \
  --args 2000000000 \
  --gas-budget 100000000
```

The output will show something like:
```
Created Objects:
  - ID: 0xABCDEF1234567890... (ChestManager<0x2::sui::SUI>)
```

Copy that ID!

### Step 3: Update constants.ts

Once you have the ChestManager Object ID, open:
`c:\Users\AsusPC\Desktop\sui\frontend\src\constants.ts`

And replace this line:
```typescript
export const MANAGER_ID = "YOUR_MANAGER_ID_HERE";
```

With your actual Manager ID:
```typescript
export const MANAGER_ID = "0xYOUR_ACTUAL_MANAGER_ID_HERE";
```

Save the file and the site should work!

## Why "No Active Keys" is Normal

The "No active keys" message is **normal behavior** when:
- You haven't bought any tickets yet
- Your wallet has no ClaimKey NFTs

Once you buy a ticket (after configuring MANAGER_ID), you'll get a ClaimKey NFT and it will appear in this section.
