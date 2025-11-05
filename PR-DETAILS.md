## Overview

This pull request introduces the auction-manager smart contract, a comprehensive blockchain-based seafood marketplace that connects fishing vessels directly with buyers through real-time auctions, quality verification, secure payment processing, and integrated logistics coordination.

## Changes

### New Smart Contract: `auction-manager.clar`

A 560-line Clarity smart contract implementing a complete commercial fishing auction platform with the following capabilities:

#### Core Features

**Catch Registration & Management**
- Register daily catch with species, quantity, unit, and location information
- Track catch availability and ownership
- Automatic timestamping with block height
- Seller identity verification

**Quality Certification System**
- Four-tier grading: Premium, Grade A, Grade B, Standard
- Independent inspector certification
- Certification notes and documentation
- Quality requirements enforcement for auction eligibility
- Immutable quality records on blockchain

**Auction Mechanics**
- Create auctions with customizable reserve prices
- Time-bound auctions using block height
- Real-time competitive bidding
- Automatic highest bidder tracking
- Bid history and audit trail
- Auction cancellation (before bids placed)

**Bidding System**
- Place bids on active auctions
- Minimum bid validation (reserve price + current bid)
- Automatic bid ordering and numbering
- Bidder identity tracking
- Timestamp all bids for transparency

**Winner Selection & Sales**
- Automatic winner determination at auction close
- Create sale records linking auction to transaction
- Track buyer and seller information
- Final price recording

**Escrow & Payment Processing**
- Secure STX payment holding in contract escrow
- Buyer payment verification
- Funds released only upon delivery confirmation
- Automatic payment transfer to seller
- Dispute handling and refund processing

**Logistics Coordination**
- Schedule delivery with location and time
- Track shipment status
- Provide tracking information
- Delivery confirmation by buyer
- Multi-stage status tracking (pending → paid → shipped → delivered)

**Dispute Resolution**
- Quality dispute mechanism for buyers
- Refund processing system
- Return catch to market upon refund
- Complete transaction reversal capability

#### Data Structures

**Maps & Storage**
- `catches`: Catch listings with full details and quality information
- `auctions`: Auction parameters, timing, bidding status, and results
- `catch-auctions`: Index linking catches to their auctions
- `bids`: Complete bid history with amounts and timestamps
- `auction-bids`: Bid ordering by auction
- `sales`: Transaction records from winning bid through delivery
- `auction-sales`: Link auctions to resulting sales
- `escrow`: Secure payment holding during transaction

#### Public Functions (13)

1. **register-catch** - List new catch with species, quantity, location
2. **certify-quality** - Inspector grades catch using standardized criteria
3. **start-auction** - Initiate auction with reserve price and duration
4. **place-bid** - Submit competitive bid on active auction
5. **close-auction** - Finalize auction and determine winner
6. **process-payment** - Buyer deposits payment into escrow
7. **schedule-delivery** - Seller sets delivery details and tracking
8. **confirm-delivery** - Buyer verifies receipt and releases payment
9. **dispute-quality** - Buyer challenges quality and initiates dispute
10. **process-refund** - Handle refund for disputed transactions
11. **cancel-auction** - Seller cancels auction (if no bids placed)
12. **get-catch** - Retrieve catch details (read-only)
13. **get-auction** - Retrieve auction information (read-only)

Plus additional read-only helper functions for querying system state.

#### Security & Validation

- **Authorization Checks**: Verify seller, buyer, and inspector identities
- **Status Validation**: Enforce proper state transitions throughout auction lifecycle
- **Payment Security**: Escrow system protects both buyers and sellers
- **Quality Requirements**: Mandate certification before auction start
- **Time-based Controls**: Block height validation for auction timing
- **Input Validation**: Length and value checks for all inputs
- **Duplicate Prevention**: Prevent multiple auctions per catch
- **Atomic Operations**: All state changes occur together or not at all

#### Error Codes

- `u100`: Owner-only operations
- `u101`: Entity not found
- `u102`: Already exists / duplicate
- `u103`: Invalid status transition
- `u104`: Unauthorized access
- `u105`: Auction not started
- `u106`: Auction ended
- `u107`: Auction still active
- `u108`: Bid too low
- `u109`: Invalid quality grade
- `u110`: Payment failed
- `u111`: Invalid input parameters
- `u112`: Not auction winner
- `u113`: Already delivered
- `u114`: Insufficient funds

## Technical Details

**Contract Statistics**
- 560 lines of Clarity code
- 8 data maps for comprehensive state management
- 4 counter variables for ID generation
- 15 error constants for validation
- 9 status/grade constants

**Transaction Flow**
1. Fishing vessel registers catch (register-catch)
2. Quality inspector certifies grade (certify-quality)
3. Seller starts auction with reserve price (start-auction)
4. Buyers compete with bids (place-bid)
5. Auction closes automatically at end block (close-auction)
6. Winner deposits payment to escrow (process-payment)
7. Seller schedules delivery (schedule-delivery)
8. Buyer confirms delivery (confirm-delivery)
9. Payment automatically released to seller

**Quality Grades**
- **Premium (u1)**: Highest quality, premium pricing
- **Grade A (u2)**: Excellent quality, standard pricing
- **Grade B (u3)**: Good quality, value pricing
- **Standard (u4)**: Acceptable quality, economy pricing

**Auction Status Lifecycle**
- Pending (u1) → Active (u2) → Closed (u3) or Cancelled (u4)

**Sale Status Lifecycle**
- Pending (u1) → Paid (u2) → Shipped (u3) → Delivered (u4) or Disputed (u5)

**Design Principles**
- No cross-contract dependencies
- Self-contained auction logic
- Efficient map-based lookups
- STX-native payment processing
- Atomic state transitions
- Complete audit trail

## Testing

The contract has been validated with `clarinet check` and includes:
- Type safety verification
- Syntax validation
- Function signature checks
- State machine validation

Test file included: `tests/auction-manager.test.ts`

## Deployment

Ready for deployment to Stacks blockchain. Compatible with:
- Stacks Mainnet
- Testnet
- Devnet (local development)

## Use Cases

### For Fishing Vessels
- Register catches immediately upon return to port
- Set reserve prices to ensure profitability
- Access competitive market pricing
- Receive guaranteed payment through escrow
- Build reputation through quality ratings

### For Seafood Buyers
- Access fresh catch in real-time
- Participate in transparent auctions
- Verify quality before bidding
- Secure purchases through escrow protection
- Streamline procurement process

### For Quality Inspectors
- Provide independent quality certification
- Build on-chain reputation
- Support food safety compliance
- Maintain professional credentials

### For Supply Chain
- Track catch from boat to buyer
- Monitor cold chain compliance
- Coordinate delivery logistics
- Access complete transaction history

## Market Benefits

**Price Discovery**
- Competitive bidding determines fair market value
- Reserve prices protect seller interests
- Transparent pricing history
- Real-time market data

**Efficiency**
- Eliminate intermediaries
- Reduce time from catch to sale
- Automate payment processing
- Streamline logistics coordination

**Transparency**
- Immutable transaction records
- Public auction history
- Quality certification verification
- Complete audit trail

**Security**
- Escrow protection for both parties
- Quality dispute resolution
- Blockchain-secured records
- Smart contract automation

## Compliance

Designed to support:
- FDA Seafood HACCP regulations
- Catch documentation requirements
- Food safety traceability standards
- Weight and measure regulations
- E-commerce best practices

## Economic Model

**Transaction Parties**
- **Sellers**: Fishing vessels/captains
- **Buyers**: Restaurants, distributors, processors
- **Inspectors**: Certified quality assessors
- **Platform**: Smart contract (no fees in base implementation)

**Payment Flow**
1. Winning bidder deposits STX to escrow
2. Funds held in contract during shipment
3. Buyer confirms delivery
4. STX automatically released to seller

## Future Enhancements

Potential improvements for future iterations:
- Batch auction support for multiple catches
- Dutch auction implementation (descending price)
- Automated quality grading with IoT sensors
- Multi-token support (stablecoins)
- Reputation scoring system
- Insurance integration
- Cold chain IoT integration
- Mobile app interface

## Impact

This contract creates a transparent, efficient marketplace for commercial fishing, enabling:
- Direct boat-to-buyer transactions
- Fair market pricing through competition
- Quality assurance through certification
- Secure payment processing
- Complete supply chain traceability
- Reduced waste through faster sales
- Better income for fishing vessels
- Lower costs for buyers

## Integration Points

**Potential Integrations**
- IoT temperature sensors for cold chain
- GPS tracking for delivery logistics
- Weather data for catch forecasting
- Market analytics platforms
- Mobile bidding applications
- Inventory management systems
- Accounting software
- Regulatory reporting tools
