# Flash Loans

> **A flash loan is a smart-contract loan that provides temporary access to assets without requiring the borrower to post collateral, on the condition that the loan is settled within the same transaction.** In the common repayment model, the borrower must return the principal plus a fee before the transaction finishes. If settlement fails, the lending protocol reverts the transaction.

Flash loans are one of the most distinctive building blocks in DeFi. They let a contract temporarily use a large amount of liquidity and combine several operations into one atomic transaction. They do **not** create free money: the borrower still needs a profitable strategy, must pay transaction costs, and must satisfy the lender's repayment rules.

![Flash loan lifecycle: request, transfer, callback, strategy execution, and repayment check](./flash-loan-lifecycle.svg)

## 1. Prerequisites

Before going deeper, make sure these ideas are familiar:

- **Smart contract:** code deployed on a blockchain that executes when called.
- **Transaction:** a signed operation submitted to the network. A transaction can call several contracts before execution finishes.
- **Liquidity pool:** tokens held by a protocol and made available for supported operations.
- **Callback:** a function that one contract calls on another contract during execution.
- **Atomicity:** the all-or-nothing property of a transaction. Either the required operation completes, or the state changes made by the reverting call are rolled back.
- **ERC-20 allowance:** permission that lets a spender contract transfer a token from another address.

You should also understand the difference between a wallet (an EOA) and a smart contract. A flash-loan receiver is normally a **contract**, because it must execute the strategy and answer the lender's callback in the same transaction.

## 2. The core idea

Imagine a trading strategy sees that an asset can be bought cheaply on one exchange and sold for more on another. The opportunity may be large enough to be profitable, but the strategy does not own enough capital to perform both trades.

A flash loan can temporarily provide the required principal:

1. A borrower contract requests assets from a lender.
2. The lender transfers the assets to the borrower contract.
3. The lender calls a function on the borrower contract (the callback).
4. The borrower performs its planned operations while the borrowed assets are available.
5. The borrower makes the principal and fee available for repayment.
6. The lender verifies or collects the amount owed before the transaction completes.

The borrowed assets are temporary working capital inside one transaction. They are not a balance that the borrower can keep and repay tomorrow.

### Why does the lender trust a borrower without collateral?

The lender does not rely on a promise to repay later. It relies on transaction atomicity and its own settlement checks.

In a typical repayment-based flash loan, the lender transfers the assets, gives the receiver a chance to execute its callback, and then checks that the amount owed can be collected. If repayment or the callback check fails, the lending call reverts. The borrower cannot keep the loan proceeds from a reverted transaction.

This protection is only as good as the lender's implementation. It does not automatically make every contract called by the borrower safe.

## 3. Atomicity: the most important property

A flash loan is not:

- a normal loan with a very short repayment deadline;
- a loan that can be held across multiple blocks;
- a way to bypass transaction fees;
- a guarantee that a trading opportunity will be profitable.

The key constraint is **same-transaction settlement**. The borrowing, callback, strategy operations, and repayment check are part of one transaction.

If the strategy cannot repay the principal plus the required fee, the lender's transaction fails. State changes made by that reverted execution are rolled back, although the sender can still pay gas for the failed transaction.

This is why a flash loan can be composed with several DeFi calls while keeping the result atomic.

## 4. The contracts and their responsibilities

A typical flash-loan design has two main participants:

| Component | Responsibility |
|---|---|
| **Lender / liquidity pool** | Supplies the requested asset, calls the receiver, calculates or provides the fee, and enforces settlement. |
| **Borrower / receiver contract** | Receives the asset, validates the callback, executes the strategy, and makes the amount owed available for repayment. |

Other contracts may take part in the strategy:

- A DEX router or pool to swap tokens.
- A lending market to repay or refinance debt.
- A liquidation module to repay an unhealthy borrower's debt and receive discounted collateral.
- An oracle or price source, where the strategy genuinely needs external price information.

The lender does not decide whether the strategy is economically smart. It enforces its own loan conditions. The receiver contract is responsible for making sure the operations it performs are safe and profitable.

## 5. Execution lifecycle, step by step

The exact interface differs between protocols, but a common repayment-based flow looks like this:

### Step 1 — Request the loan

The borrower calls the lender's flash-loan function with information such as the receiver address, token, amount, and optional data for the strategy.

The lender checks that the asset is supported and that sufficient liquidity is available.

### Step 2 — Transfer the assets

The lender transfers the requested tokens to the receiver contract. The receiver now has temporary control of those tokens during the current transaction.

### Step 3 — Execute the callback

The lender calls a predefined callback function on the receiver. This is the point where the receiver's strategy runs.

For example, an Aave V3 simple receiver implements `executeOperation(...)`. An ERC-3156 receiver implements `onFlashLoan(...)`.

### Step 4 — Run the strategy

Inside the callback, the borrower may call other contracts. A trading strategy might:

- swap token A for token B on one DEX;
- swap token B back to token A on another DEX;
- calculate whether the result covers the principal and fee;
- retain or transfer only the surplus after making repayment possible.

A liquidation strategy may repay a borrower's debt and receive collateral, then sell enough collateral to settle the flash loan.

### Step 5 — Authorize or transfer repayment

The repayment method is protocol-specific. Some lenders pull the owed amount from the receiver using an ERC-20 allowance. Other designs require the receiver to transfer the amount back directly.

For Aave V3 `flashLoanSimple()`, the receiver is expected to approve the Pool to pull the principal plus premium after its callback logic has run.

### Step 6 — Enforce settlement

The lender checks that the amount due has been paid or can be collected. If the check succeeds, the transaction finishes. If it fails, the flash-loan call reverts.

**Important:** callback functions are external entry points. A receiver must verify that the callback came from the expected lender or pool; it must not trust an arbitrary caller that invokes the same function.

## 6. Aave V3: a concrete example

Aave is a widely used lending protocol that exposes flash loans through its Pool contract. Aave V3 documents two relevant entry points:

### `flashLoanSimple()`

- Borrows one asset in a simpler flow.
- Requires repayment of principal plus premium in the same transaction.
- Does not open a debt position through this function.
- Has lower gas overhead than the multi-asset `flashLoan()` path, according to Aave's documentation.
- Its fee is not waived through the `flashBorrowers` fee-waiver mechanism.

### `flashLoan()`

- Can handle multiple assets in one call.
- Supports protocol-specific interest-rate modes.
- For an asset configured for immediate repayment, the receiver must make the principal plus premium available.
- In the documented variable-debt mode, the transaction can instead open a debt position for the designated `onBehalfOf` address, provided the required collateral or credit delegation conditions are met.
- Aave documents a fee waiver for approved `flashBorrowers` on this path.

That debt-opening option is an Aave-specific feature; it should not be confused with the basic ERC-3156 repayment model, which requires the lender to take back the principal plus fee after the callback.

### Simplified Aave V3 flow

1. The caller invokes Aave's Pool and identifies a receiver contract.
2. The Pool transfers the asset to the receiver.
3. The Pool calls the receiver's `executeOperation()` function, passing the asset, amount, premium, initiator, and parameters.
4. The receiver executes its strategy.
5. The receiver approves the Pool for `amount + premium`.
6. The Pool pulls the owed tokens. If settlement cannot complete, the transaction reverts.

Do not hardcode a flash-loan fee based on an old example. Aave's documentation describes the premium as a protocol parameter that can be changed through governance. Read the relevant deployed Pool's current premium setting and verify supported assets and liquidity on the target network before building a strategy.

## 7. ERC-3156: a standard interface

Different protocols historically exposed different callback names and repayment conventions. [ERC-3156](https://eips.ethereum.org/EIPS/eip-3156) defines a common interface for single-asset flash loans.

It specifies two roles:

- **Lender:** implements `IERC3156FlashLender`.
- **Borrower:** implements `IERC3156FlashBorrower`.

The main functions are:

| Function | Purpose |
|---|---|
| `maxFlashLoan(token)` | Reports the maximum amount the lender can lend for a token. |
| `flashFee(token, amount)` | Reports the fee for the requested amount. |
| `flashLoan(receiver, token, amount, data)` | Starts the loan and calls the receiver. |
| `onFlashLoan(...)` | Receiver callback invoked by the lender. |

The ERC-3156 sequence is:

1. The lender transfers the requested token to the receiver.
2. The lender calls `onFlashLoan()`, passing the initiator, token, amount, fee, and data.
3. The receiver executes its logic and approves repayment.
4. The receiver returns the required callback success value.
5. The lender takes `amount + fee` from the receiver. If this fails, the loan fails.

The receiver must return the expected hash:

```solidity
keccak256("ERC3156FlashBorrower.onFlashLoan")
```

This callback return value is part of the standard's compatibility and safety checks. ERC-3156 is an interface standard, not a promise that every DeFi protocol supports it.

## 8. Flash loans and Uniswap flash swaps

Uniswap V3 has a related mechanism called a **flash swap**, exposed through a pool's `flash()` function. The pool sends the requested token amounts, invokes `uniswapV3FlashCallback()`, and checks that the required amounts plus fees have been returned by the end of the operation.

This is conceptually related to flash lending, but it is not the same interface as ERC-3156 or Aave's receiver interface. Do not assume that callback names, fee logic, or repayment rules are interchangeable across protocols.

See the [Uniswap V3 flash swap guide](https://developers.uniswap.org/docs/protocols/v3/guides/flash-swaps/getting-started).

## 9. What are flash loans used for?

### 9.1 DEX arbitrage

A contract borrows token A, trades through one or more exchanges, and aims to finish with more token A than it borrowed plus the fee.

The opportunity exists because prices or liquidity conditions can differ between markets. The flash loan provides the temporary principal; it does not create the price difference.

### 9.2 Liquidations

In an overcollateralized lending protocol, a borrower can become eligible for liquidation when their position no longer satisfies the protocol's health requirements.

A liquidator may use a flash loan to obtain the debt asset, repay some or all of the unhealthy position, receive discounted collateral, sell enough collateral to repay the loan, and keep any remaining surplus.

Whether this is profitable depends on the liquidation bonus, collateral liquidity, slippage, protocol rules, loan fee, and gas.

### 9.3 Collateral swaps

A user may want to replace one collateral asset with another without first supplying the full amount needed to repay the existing debt. A flash loan can temporarily provide the debt asset, allowing the position to be adjusted in one composed transaction.

### 9.4 Debt refinancing

A flash loan can help repay a debt on one market and establish a replacement position elsewhere, potentially changing the interest rate or collateral arrangement. The new position must satisfy the target protocol's requirements before the transaction completes.

### 9.5 Liquidity or position migration

Protocols and users can sometimes use flash liquidity to move between positions or markets without leaving an intermediate, partially completed state.

These are patterns, not guaranteed profit strategies. Each protocol and asset has its own liquidity, fees, limits, and execution conditions.

## 10. A simple arbitrage calculation

Assume a strategy requests **1,000,000 USDC**. For illustration only, suppose the applicable flash-loan fee is **0.05%**.

- Principal borrowed: 1,000,000 USDC
- Illustrative fee: 500 USDC
- Amount owed: 1,000,500 USDC
- Final trading proceeds after DEX fees and slippage: 1,004,200 USDC
- Surplus before network gas and any other uncounted costs: **3,700 USDC**

The calculation is:

```text
Surplus before gas = Final proceeds - Principal - Flash-loan fee
                   = 1,004,200 - 1,000,000 - 500
                   = 3,700 USDC
```

The example fee is not a universal or guaranteed current rate. Actual fees depend on the lender and deployed configuration. The strategy is only profitable if the final proceeds cover the principal, flash-loan fee, DEX costs, gas, and any other execution costs.

A more complete model is:

```text
Net profit =
    final proceeds
  - principal
  - flash-loan fee
  - DEX / trading costs
  - network gas costs
  - other execution costs
```

A reverted transaction does not produce the intended trade result, but gas is still spent. This is one reason why off-chain opportunity detection and careful on-chain execution checks matter.

## 11. Why flash loans do not guarantee profit

A flash loan removes the need to own the full trading principal. It does not remove the other constraints:

- **Liquidity:** the lender must have enough of the requested asset available.
- **Fees:** the borrower must cover the lender's premium.
- **Gas:** complex multi-contract execution can be expensive.
- **Slippage:** a trade may execute at a worse price than expected.
- **Competition:** other searchers may target the same opportunity.
- **MEV:** transaction ordering, frontrunning, and backrunning can change execution outcomes.
- **Protocol limits:** supported assets, caps, pause conditions, and loan modes differ.
- **Execution risk:** a callback, token transfer, approval, or downstream contract call can fail.

A bot that detects a price difference is not automatically profitable. The opportunity must still be executable atomically at the expected prices, after all costs and competition.

## 12. Security considerations for receiver contracts

Flash loans are powerful because they let a contract compose many operations in one transaction. That also means a mistake in one contract can have consequences across the whole composed operation.

Important defensive practices include:

1. **Authenticate callbacks.** Check that `msg.sender` is the expected Pool, lender, or specific DEX pool. Validate the initiator when the design requires it.
2. **Validate parameters.** Check token addresses, amounts, route data, and user-supplied parameters. Do not blindly trust arbitrary callback data.
3. **Protect state-changing logic.** Review reentrancy risks and the order in which the receiver updates its state, calls external contracts, and handles tokens.
4. **Use safe token handling.** Account for ERC-20 tokens with unusual transfer behavior. Apply carefully scoped allowances and avoid leaving unnecessary approvals.
5. **Enforce profitability bounds.** Check minimum output, maximum slippage, deadlines, and minimum acceptable profit before finishing the callback.
6. **Keep repayment priority.** Make sure the required repayment is available before distributing profits or performing optional actions.
7. **Avoid stranded balances.** Do not leave valuable tokens in a receiver contract without a clear reason and access-control model.
8. **Test failure paths.** Test insufficient liquidity, bad routes, manipulated prices, failed approvals, callback spoofing, and transactions that cannot repay.

A flash loan's atomicity does not protect a protocol from flawed business logic. It only enforces the lender's settlement condition.

## 13. Case study: Euler Finance (March 2023)

The Euler Finance incident is a useful example of the difference between a **flash loan** and a **flash-loan attack**.

On March 13, 2023, Euler Finance's lending protocol was exploited. The attacker used temporary liquidity from Aave as part of the exploit, but the root cause described by Euler was a missing health check in the `donateToReserves` logic. That flaw allowed an account to make itself unhealthy through a donation and then exploit the protocol's liquidation mechanics.

The lesson is not that flash loans are inherently malicious. The flash loan provided temporary capital and made it possible to compose a complex sequence in one transaction. The underlying vulnerability was a business-logic failure in Euler's accounting and health validation.

**Security takeaway:** when auditing a lending protocol, examine how every operation affects collateral, debt, exchange rates, health checks, and liquidation eligibility. A function that appears to be a harmless accounting operation can become dangerous when composed with borrowing and liquidation flows.

Read Euler's own retrospective: [War & Peace: Behind the Scenes of Euler's $240M Exploit Recovery](https://www.euler.finance/blog/war-peace-behind-the-scenes-of-eulers-240m-exploit-recovery).

## 14. Key takeaways

- A flash loan provides temporary access to liquidity without requiring conventional collateral in the basic repayment model.
- The principal plus fee must be settled within the same transaction.
- Atomicity is the core property that makes this mechanism possible.
- A callback lets the borrower run a strategy while the assets are temporarily available.
- Aave V3, ERC-3156, and Uniswap V3 expose related mechanisms with different interfaces and rules.
- Flash loans enable arbitrage, liquidations, refinancing, and position migration, but they do not guarantee profit.
- The mechanism itself is not a vulnerability; unsafe protocol logic can become exploitable when combined with flash liquidity.

## 15. Knowledge check

Try answering these without looking back:

1. Why can a flash-loan lender lend without asking for collateral in the basic repayment model?
2. What happens when the receiver cannot repay the principal plus fee?
3. Why does the receiver need a callback function?
4. What is the difference between Aave V3 `flashLoanSimple()` and `flashLoan()`?
5. Does a flash loan itself create an arbitrage opportunity?
6. In the Euler incident, what was the underlying protocol flaw?

## References and further reading

1. [Aave V3 — Flash Loans](https://aave.com/docs/aave-v3/guides/flash-loans) — execution flow, receiver setup, repayment, fees, and use cases.
2. [EIP-3156 — Flash Loans](https://eips.ethereum.org/EIPS/eip-3156) — standardized lender and borrower interfaces.
3. [Uniswap V3 — Get Started with Flash Swaps](https://developers.uniswap.org/docs/protocols/v3/guides/flash-swaps/getting-started) — flash callback and pool settlement.
4. [Uniswap V3 — The Flash Callback](https://developers.uniswap.org/docs/protocols/v3/guides/flash-swaps/flash-callback) — callback validation and repayment.
5. [Euler — War & Peace](https://www.euler.finance/blog/war-peace-behind-the-scenes-of-eulers-240m-exploit-recovery) — Euler's retrospective on the March 2023 exploit and recovery.

---

[Back to Lending & Borrowing](../README.md) · [Back to On-chain Concepts](../../README.md) · [Back to DeFi-Concepts](../../../README.md)
