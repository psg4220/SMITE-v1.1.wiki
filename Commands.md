# SMITE Commands Documentation

SMITE (Society for Micronational Interbank Transactions and Exchanges) is a Discord bot for managing currencies and financial transactions between micro-nations. This document provides comprehensive documentation for all available commands.

## Table of Contents
- [General Commands](#general-commands)
- [Currency Commands](#currency-commands)
- [Balance & Account Commands](#balance--account-commands)
- [Transaction Commands](#transaction-commands)
- [Swap/Trading Commands](#swaptrading-commands)
- [Wire Commands](#wire-commands)
- [Tax Management Commands](#tax-management-commands)
- [Price & Chart Commands](#price--chart-commands)
- [Currency Information Commands](#currency-information-commands)

---

## General Commands

### $ping
**Aliases:** None

**Description:** Check bot latency and connection metrics.

**Usage:**
```
$ping
```

**Output:** Displays:
- Discord API latency
- Bot response time
- Connection status

**Permissions:** None (available to everyone)

**Example:**
```
$ping
```

---

## Currency Commands

### $create_currency
**Aliases:** `$cc`

> Please use this in your discord server and make sure you are also an admin of your server.

**Description:** Create a new currency for your guild. Each guild can have exactly one currency.

**Usage:**
```
$create_currency <NAME> <TICKER>
$cc <NAME> <TICKER>
```

**Parameters:**
- `<NAME>` - Full name of the currency (e.g., "Bitcoin")
- `<TICKER>` - 3-4 character ticker symbol (e.g., "BTC")

**Permissions:** Requires **Admin** role in the guild

**Example:**
```
$create_currency BitCoin BTC
```

**Notes:**
- Only one currency per guild
- Ticker symbols are case-insensitive
- Currency must be created before other operations (minting, transfers, etc.)

---

### $mint
**Aliases:** `$print`, `$issue`

**Description:** Create new currency units and add them to a user's account.

**Usage:**
```
$mint <amount> <TICKER> [@user]
```

**Parameters:**
- `<amount>` - Amount to mint (decimal allowed, e.g., 100.5)
- `<TICKER>` - Currency ticker symbol
- `[@user]` - Optional: target user. If omitted, mints to yourself

**Permissions:** Requires **Minter** or **Admin** role in the currency's guild

**Example:**
```
$mint 1000 BTC
$mint 500.5 USD @Alice
```

**Notes:**
- Can be used to issue new currency units
- If minting a currency from another guild, you must have Minter/Admin role in that guild
- User accounts are created automatically if they don't exist

---

## Balance & Account Commands

### $balance
**Aliases:** `$bal`

**Description:** Check account balance(s) for a currency or across all currencies.

**Usage:**
```
$balance [TICKER]
$bal [TICKER]
```

**Parameters:**
- `[TICKER]` - Optional: specific currency ticker. If omitted, shows all balances

**Permissions:** None (can check own balance)

**Example:**
```
$balance
$balance BTC
$bal USD
```

**Output Format:**
- **Single currency:** Shows exact balance in that currency
- **All currencies:** Lists all currencies the user has accounts in with balances

**Notes:**
- Only shows currencies where you have a non-zero account
- If a currency is not displayed, you don't have an account for it yet

---

## Transaction Commands

### $send / $transfer
**Aliases:** `$transfer`

**Description:** Transfer funds to one or more users. Automatically applies tax if configured.

**Usage:**
```
$send @user1 <amount> <TICKER>
$send 98765432109865 <amount> <TICKER> <- Discord id
$send (@user1 @user2 ...) <amount> <TICKER>
$send (98765432109865 123123123123123 ...) <amount> <TICKER>
```

**Parameters:**
- `(@user1 @user2 ...)` - One or more recipients (Discord mentions)
- `<amount>` - Amount to transfer to EACH recipient
- `<TICKER>` - Currency ticker

**Permissions:** None (guild membership required)

**Example:**
```
$send @Alice 100 BTC
$send (@Alice @Bob @Charlie) 50 USD
$transfer @Alice 25.5 EUR
```

**Output Format:**
```
💸 Transfer Successful
From: @PSG420
To: @Alice
Transfer Breakdown
Amount Sent: 100.00 BTC
Tax Deducted: 5.00 BTC
Total Charged: 105.00000000 BTC
```

**Notes:**
- Same amount is sent to each recipient
- Tax is automatically deducted if configured for the currency
- Error shows breakdown: "Amount: X, Tax: Y, Total: Z, Available: W"
- Sender's balance must cover amount + tax
- Balances are transferred immediately
- Transactions are logged in the database

---

### $transaction / $tr
**Aliases:** `$tr`

**Description:** View your transaction history with pagination support.

**Usage:**
```
$transaction list [page_number]
$transaction <uuid>
$tr list [page_number]
$tr <uuid>
```

**Parameters:**
- `list` - View all transactions for the current user
- `<uuid>` - View details of a specific transaction
- `[page_number]` - Optional: page number to display (default is page 1)

**Permissions:** None (can view own transactions)

**Example:**
```
$transaction list
$transaction list 2
$tr a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

**Output Format:**

**Transaction List:**
```
📋 Transaction History
1. Sent 100.00 BTC to @Alice - 2025-11-01 15:30:00
2. Received 50.00 USD from @Bob - 2025-11-01 14:20:00
3. Sent 25.50 EUR to @Charlie - 2025-11-01 13:10:00
...

Page 1/3 (28 total transactions)
```

**Transaction Details:**
```
📜 Transaction Receipt
From: @Alice
To: @Bob
Amount: 100.00 BTC
Date: 2025-11-01 15:30:00
ID: a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

**Features:**
- **10 transactions per page** - Each page displays up to 10 transactions
- **Pagination support** - Navigate through transaction history
- **Detailed receipts** - View specific transaction information by UUID
- **Date/time tracking** - See when each transaction occurred

**Notes:**
- Shows transactions across all currencies
- Transaction UUIDs are shown in transfer receipts
- Can view transaction history in guilds or DMs

---

## Swap/Trading Commands

### $swap
**Aliases:** `$trade`

**Description:** Create currency swaps/trades between users or as open offers.

**Usage:**

#### Create a targeted swap (specify both parties):
```
$swap set <maker_amount> <MAKER_TICKER> @taker <taker_amount> <TAKER_TICKER>
```

#### Create an open swap offer:
```
$swap set <amount> <TICKER>
```

#### List pending swaps:
```
$swap list [status]
```

#### Accept a swap:
```
$swap accept <swap_id>
```

#### Deny a swap:
```
$swap deny <swap_id>
```

#### View swap details:
```
$swap status <swap_id>
```

**Parameters:**
- `<maker_amount>` - Amount you're offering
- `<MAKER_TICKER>` - Currency you're offering
- `@taker` - Optional: specific recipient for targeted swap
- `<taker_amount>` - Amount you want in return
- `<TAKER_TICKER>` - Currency you want
- `<swap_id>` - ID of the swap to accept/deny/check
- `[status]` - Optional: filter by status (pending, accepted, completed, cancelled, expired)

**Permissions:** None (guild membership required)

**Example:**
```
$swap set 1 BTC @Alice 50000 USD
$swap set 100 EUR
$swap accept 123
$swap list pending
$swap status 456
```

**Swap Lifecycle:**
1. **Pending** - Waiting for taker to accept/deny
2. **Accepted** - Exchange completes, funds are credited to both parties
3. **Completed** - Transaction finished successfully
4. **Cancelled** - Denied or expired, balances returned

**Tax on Swaps:**
- Only the **maker's currency is taxed** (if tax is configured)
- Tax is deducted when swap is created (along with the swap amount)
- Taker receives full amount without tax

**Notes:**
- Taker receives DM notification if in same guild
- Balances locked until swap is accepted/denied
- Swaps expire after a set period
- Both maker and taker amounts are immediately deducted from balances

---

## Wire Commands

### $wire

**Aliases:** None

**Description:** Bridge between SMITE economy and UnbelievaBoat economy. Transfer funds between the two systems with automatic compensation if API calls fail.

**Subcommands:**

#### $wire in
Transfer funds from UnbelievaBoat to SMITE account. Subtracts from UnbelievaBoat bank, adds to SMITE account.

**Usage:**
```
$wire in <amount> <currency>
```

**Parameters:**
- `<amount>` - Number of tokens to transfer (must be positive)
- `<currency>` - Currency ticker (auto-detects which UnbelievaBoat guild based on currency's guild)

**Permissions:** 
- User must have an account in the target SMITE currency
- User must have funds in the UnbelievaBoat guild associated with the currency

**Behavior:**
1. ✅ Checks UnbelievaBoat balance
2. ✅ Creates SMITE account if needed
3. ✅ Debits from SMITE account (within transaction)
4. ✅ Commits database transaction
5. ✅ Calls UnbelievaBoat API to debit balance
6. 🔄 If API fails: Automatically restores SMITE balance (compensation)

**Examples:**
```
$wire in 100 ABC          # Transfer 100 ABC from UnbelievaBoat to SMITE
$wire in 50.5 USD         # Transfer 50.5 USD from UnbelievaBoat to SMITE
```

**Error Handling:**
- `Insufficient UnbelievaBoat balance` - Not enough funds in UnbelievaBoat
- `Currency ABC not found in SMITE` - Currency doesn't exist
- `UnbelievaBoat API token not configured` - Admin hasn't set token
- `UnbelievaBoat API failed. Your balance has been restored.` - API error (balance rolled back)

**Notes:**
- Works in DMs or guild channels
- Currency must be created in SMITE first
- Currency's guild determines which UnbelievaBoat guild is used
- Amount must be greater than 0
- If API fails after SMITE debit, balance is **automatically restored**

---

#### $wire out
Transfer funds from SMITE to UnbelievaBoat. Subtracts from SMITE account, adds to UnbelievaBoat bank.

**Usage:**
```
$wire out <amount> <currency>
```

**Parameters:**
- `<amount>` - Number of tokens to transfer (must be positive)
- `<currency>` - Currency ticker (auto-detects which UnbelievaBoat guild based on currency's guild)

**Permissions:**
- User must have an account in the target SMITE currency
- User must have sufficient balance in SMITE

**Behavior:**
1. ✅ Reads current SMITE balance (within transaction)
2. ✅ Checks if user has sufficient balance
3. ✅ Debits SMITE account (within transaction)
4. ✅ Commits database transaction
5. ✅ Calls UnbelievaBoat API to credit balance
6. 🔄 If ANY API call fails: Automatically restores SMITE balance (compensation)

**Examples:**
```
$wire out 100 ABC         # Transfer 100 ABC from SMITE to UnbelievaBoat
$wire out 25 USD          # Transfer 25 USD from SMITE to UnbelievaBoat
```

**Error Handling:**
- `Insufficient SMITE balance. You have X but need Y` - Not enough in SMITE
- `You don't have an account in ABC` - No SMITE account for that currency
- `Currency ABC does not belong to this guild` - Currency mismatch
- `Currency ABC not found in SMITE` - Currency doesn't exist
- `UnbelievaBoat API token not configured` - Admin hasn't set token
- `UnbelievaBoat API failed. Your balance has been restored.` - API error (balance rolled back)

**Notes:**
- Works in DMs or guild channels (currency's guild is verified)
- Amount must be greater than 0
- If API fails at any point (fetch balance or set balance), SMITE balance is **automatically restored**
- **Connection errors trigger compensation** (e.g., "Connection reset by peer")
- Rate limited to 20 requests/second globally for UnbelievaBoat API

---

#### $wire set token
Set UnbelievaBoat API token for a currency. **DM-ONLY for security.**

**Usage:**
```
$wire set token <guild_id> <token>
```

**Parameters:**
- `<guild_id>` - Discord guild ID (numeric)
- `<token>` - UnbelievaBoat API token

**Permissions:**
- **MUST be run in DM** (not in any guild channel)
- User must have admin permissions in the target guild
- User will be verified against the guild even when using DM

**Behavior:**
1. ✅ Verifies command is in DM
2. ✅ Parses guild_id from argument
3. ✅ Checks user has admin role in target guild (remote verification)
4. ✅ Auto-detects currency for that guild_id
5. ✅ Encrypts token with `AES-256-GCM`
6. ✅ Stores encrypted token in database

**Examples:**
```
$wire set token 905861000593539153 eyJhbGciOiJI...
```

**Error Handling:**
- `Token setting is only allowed in DMs for security reasons` - Not in DM
- `Invalid guild ID. Please provide a valid numeric guild ID.` - guild_id not numeric
- `Token is missing. Provide the UnbelievaBoat API token.` - No token provided
- `No currency found for this guild` - Guild doesn't have a SMITE currency
- `Guild ID is required. Use: $wire set token <guild_id> <token>` - No guild_id provided
- `TOKEN_ENCRYPTION_KEY not set in environment` - Server misconfiguration

**Security Notes:**
- ⚠️ **DM-ONLY**: Token is never sent through guild channels
- 🔐 **Encrypted**: Token is encrypted with AES-256-GCM before storing
- 🔑 **Secure Generation**: Uses cryptographically secure random nonces
- ✅ **Admin Verified**: Bot verifies admin status in target guild even from DM
- 📝 **User Suggestion**: Regenerate UnbelievaBoat token after sharing

**Storing the Token:**
1. Get your UnbelievaBoat API token from their dashboard
2. Open a DM with the SMITE bot
3. Run: `$wire set token <guild_id> <your_token>`
4. Receive confirmation
5. Bot automatically encrypts and stores the token

---

## Tax Management Commands

### $tax
**Aliases:** None

**Description:** Manage currency taxes - set rates, collect accumulated taxes, and view tax information.

**Usage:**

#### Set tax percentage:
```
$tax set <TICKER> <percentage>
```

#### Collect taxes:
```
$tax collect <TICKER> [amount|all]
```

#### View tax information:
```
$tax info <TICKER>
```

#### Get command help:
```
$tax
```

**Parameters:**
- `<TICKER>` - Currency ticker
- `<percentage>` - Tax rate (0-100)
- `[amount|all]` - Optional: amount to collect. Use "all" to collect all accumulated taxes. If omitted, collects 1 unit.

**Permissions:**
- **Set**: Requires **Admin** or **Tax Collector** role in the currency's guild
- **Collect**: Requires **Admin** or **Tax Collector** role in the currency's guild
- **Info**: Available to everyone

**Example:**
```
$tax set XCEN 5
$tax collect XCEN 100
$tax collect XCEN all
$tax info XCEN
```

**Output Format:**

**Set Tax:**
```
💰 Tax Set
✅ Tax set to 5% for XCEN
```

**Collect Tax:**
```
💰 Tax Collected
✅ Collected 100.00 XCEN tax
```

**Tax Info:**
```
💰 Tax Information
XCEN: 5% tax rate, 1000.00 XCEN accumulated
```

**How Tax Works:**
1. Tax percentage is set per currency
2. When transfers or swaps occur, tax is calculated: `tax = (amount × tax_percentage) / 100`
3. Sender/maker pays amount + tax
4. Receiver/taker only receives the base amount (without tax)
5. Tax accumulates in a shared tax account for the currency
6. Tax collectors can withdraw accumulated taxes

**Notes:**
- Tax must be 0-100%
- Tax is applied to **sends/transfers** (deducted from sender)
- Tax is applied to **swaps** (only deducted from maker)
- Guild-specific: user must have the role in the CURRENCY'S guild, not the current guild
- Tax collector role can manage taxes for currencies

---

## Price & Chart Commands

### $price
**Aliases:** None

**Description:** Check current price of a currency pair, generate price charts with historical data, or view a paginated list of all available prices.

**Usage:**

#### Get current price:
```
$price <BASE>/<QUOTE> [timeframe]
```

#### Generate price chart:
```
$price chart <BASE>/<QUOTE> [timeframe]
```

#### View price list:
```
$price list [base_filter] [quote_filter] [page_number]
```

**Parameters:**
- `<BASE>` - Base currency ticker
- `<QUOTE>` - Quote currency ticker
- `[timeframe]` - Optional: time range for price/chart (see timeframe options below)
- `[base_filter]` - Optional: filter by base currency (format: `BASE/`)
- `[quote_filter]` - Optional: filter by quote currency (format: `/QUOTE`)
- `[page_number]` - Optional: page to display for price list

**Timeframe Options:**
- **Minutes:** `1m`, `2m`, `4m`, `5m`, `10m`, `20m`, `30m`
- **Hours:** `1h`, `4h`, `8h`, `12h`, `16h`, `24h`
- **Days:** `1d`, `2d`, `4d`, `7d`, `14d`
- **Months:** `1mnt`, `3mnt`, `12mnt`
- **Years:** `1y`

**Permissions:** None (available to everyone)

**Example:**
```
$price BTC/USD
$price BTC/USD 24h
$price chart BTC/USD
$price chart EUR/USD 7d
$price list
$price list BTC/
$price list /USD
$price list BTC/ 2
```

**Output Format:**

**Current Price:**
```
💹 Trading Price
Pair: BTC/USD
Timeframe: 24h
VWAP (24h): 42,500.50 USD
Last Price: 42,750.00 USD

1 BTC = 42750.00 USD (Timeframe: 24h)
```

**Chart:**
- PNG image showing price movement over the specified timeframe
- Candlestick or line graph with price history
- Axes labeled with values and time range

**Price List:**
```
💹 Price List
**BTC/USD** 42,750.00 USD
**BTC/EUR** 39,500.50 EUR
**ETH/USD** 2,500.25 USD
**ETH/BTC** 0.0587 BTC
**USD/EUR** 0.9250 EUR
**BTC/GBP** 34,200.75 GBP
**ETH/EUR** 2,312.50 EUR
**EUR/USD** 1.0810 USD
**GBP/USD** 1.2650 USD
**CAD/USD** 0.7350 USD

Page 1/2
```

**Features:**
- **Automatic pair inversion** - Price is automatically calculated if pair not found directly
- **10 items per page** - Price list displays up to 10 pairs per page
- **Pagination support** - Navigate through all available prices
- **Filtering options** - Filter by base currency, quote currency, or both
- **VWAP calculation** - Volume-weighted average price for the timeframe
- **Timestamps in UTC** - All dates/times are in UTC timezone
- **Requires minimum data** - Charts and prices need at least 2 data points

**Error Messages:**
- `❌ Invalid pair format. Use: $price BASE/QUOTE` - Malformed price pair
- `❌ No price data found` - No prices available with current filters
- `❌ Not enough price data` - Less than 2 data points for chart generation
- `❌ Base currency '...' not found` - Currency ticker doesn't exist
- `❌ Quote currency '...' not found` - Currency ticker doesn't exist

**Notes:**
- Prices are tracked from swap transactions
- More swaps = better price history
- Charts updated as new swaps occur
- Price list can be filtered by base ticker (e.g., `$price list BTC/` for all BTC pairs)
- Price list can be filtered by quote ticker (e.g., `$price list /USD` for all pairs quoted in USD)
- Combined filters work together (e.g., `$price list BTC/USD` shows only BTC/USD)

---

## Currency Information Commands

### $info
**Aliases:** None

**Description:** Display detailed information about a currency including its name, ticker, total circulation, and creation date.

**Usage:**
```
$info <TICKER>
```

**Parameters:**
- `<TICKER>` - Currency ticker symbol (case-insensitive)

**Permissions:** None (available to everyone)

**Example:**
```
$info BTC
$info USD
$info XCEN
```

**Output:** Displays:
- **Currency Name** - Full name of the currency
- **Ticker Symbol** - The ticker abbreviation
- **Total in Circulation** - Combined amount across all sources (shown with 8 decimal places)
- **Circulation Breakdown:**
  - 🏦 **User Accounts:** Total balance held by all users
  - 💰 **Tax Reserves:** Accumulated tax revenue
  - 💱 **Pending Swaps:** Total amount in pending swap offers
- **Created** - Date the currency was created

**Error Messages:**
- `❌ Currency '<TICKER>' not found` - The ticker doesn't exist

**Notes:**
- Currency must exist before using this command
- Circulation includes:
  - All user account balances
  - Accumulated tax reserves
  - Amounts locked in pending swaps
- Useful for checking currency health and circulation metrics

---

### $board / $list / $ls
**Aliases:** `$list`, `$ls`

**Description:** Display a paginated list of all currencies across all guilds, sorted by creation date.

**Usage:**
```
$board [sort_order] [page_number]
$list [sort_order] [page_number]
$ls [sort_order] [page_number]
```

**Parameters:**
- `[sort_order]` - Optional: sorting method
  - `oldest` - Sort by creation date (oldest first) - **DEFAULT**
  - `recent` - Sort by creation date (newest first)
- `[page_number]` - Optional: page to display (default is page 1)

**Permissions:** None (available to everyone)

**Example:**
```
$board
$list recent
$ls p2
$board recent p2
$list 2
```

**Output Format:**
```
💱 Currency Board
1. Bitcoin (BTC)
2. Ethereum (ETH)
3. US Dollar (USD)
4. Euro (EUR)
5. Canadian Dollar (CAD)
6. Japanese Yen (JPY)
7. British Pound (GBP)
8. Swiss Franc (CHF)
9. Chinese Yuan (CNY)
10. Indian Rupee (INR)

Page 1/2 • Sorted by: Oldest
```

**Features:**
- **10 items per page** - Each page displays up to 10 currencies
- **Pagination support** - Use page numbers to navigate through all currencies
- **Sorting options** - View newest or oldest currencies first
- **Global view** - Shows all currencies created across all guilds
- **Format display** - Shows currency name and ticker symbol

**Error Messages:**
- `❌ No currencies found. Create one with $create_currency` - No currencies exist yet
- `❌ Invalid page number. This command has X page(s)` - Requested page doesn't exist

**Notes:**
- Lists all currencies in the entire system (all guilds)
- Great for discovering all available currencies
- Combines all sorting and pagination for easy browsing
- Works in any guild or DM

---

## Command Prefix & Aliases

All commands start with `$` prefix:

| Command | Aliases |
|---------|---------|
| `$ping` | - |
| `$send` | `$transfer` |
| `$balance` | `$bal` |
| `$swap` | `$trade` |
| `$mint` | `$print`, `$issue` |
| `$create_currency` | `$cc` |
| `$transaction` | `$tr` |
| `$price` | - |
| `$tax` | - |
| `$info` | - |
| `$board` | `$list`, `$ls` |
---

## Rate Limiting

SMITE implements rate limiting to prevent abuse:

- **Per-User Cooldown:** 5 seconds between commands per user
- **Global Rate Limit:** 50 requests per second across all users
- **Penalties:** First violation shows warning, subsequent attempts silently fail

---

## Error Messages

Common error messages and their meanings:

| Error | Meaning |
|-------|---------|
| `❌ Insufficient balance` | Sender doesn't have enough funds |
| `❌ Currency not found` | Ticker doesn't exist |
| `❌ You do not have permission` | Missing required role |
| `❌ This command can only be used in a guild` | Command used in DM |
| `❌ Swap not found` | Swap ID doesn't exist |
| `Command Cooldown` | Too many commands too quickly |
| `Global Rate Limit` | Server is overloaded |

---

## Guild Requirements

- Commands must be used in a Discord guild (server)
- Each guild gets one currency
- Users must be members of the guild to use commands
- Roles (Admin, Minter, Tax Collector) are guild-specific

---

## Currency Operations Summary

```
Create Currency
    ↓
Mint/Issue Units
    ↓
Check Balance
    ↓
Transfer/Send Funds
    ↓
Swap/Trade Currencies
    ↓
Manage Taxes (optional)
    ↓
View Prices & Charts
```

---

## Tips & Best Practices

1. **Before first transfer:** Create a currency and mint some units
2. **Tax management:** Set appropriate tax rates for your economy
3. **Swaps:** Use targeted swaps for specific trades, open swaps for offers
4. **Charts:** Generate charts after several swaps for meaningful price history
5. **Permissions:** Assign roles appropriately to control who can do what

---

## Support & Troubleshooting

- **Command not working?** Check that you have proper permissions and are in a guild
- **Balance not showing?** Create an account first with a $mint or $send command
- **Swap stuck?** It may have expired (check status)
- **Rate limited?** Wait a few seconds and try again

---

---

*Last Updated: November 6, 2025*
*SMITE v1.1.2*

````