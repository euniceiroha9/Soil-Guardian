# Carbon Sequestration Verification System

A decentralized smart contract platform built on Stacks blockchain for measuring, verifying, and incentivizing carbon sequestration in agricultural and natural lands.

## Overview

This smart contract enables landowners to register their properties, record carbon measurements, have them verified by authorized experts, and receive STX token rewards based on verified carbon sequestration performance with ecosystem-specific bonuses.

## Features

- **Property Registration**: Register land properties for carbon tracking eligibility
- **Carbon Measurement Recording**: Submit carbon density measurements with methodology tracking
- **Verification System**: Authorized validators verify submitted measurements
- **Reward Calculation**: Automated reward computation based on sequestration performance
- **Ecosystem Bonuses**: Different multipliers for various ecosystem types
- **Temporal Analysis**: Historical carbon data tracking and trend analysis

## System Constants

- **Minimum Sequestration Threshold**: 5 tons CO2/hectare/year required for rewards
- **Reward Rate**: 1000 STX micro-tokens per ton CO2 sequestered annually
- **Verification Compensation**: 50 STX micro-tokens for authorized validators

## Ecosystem Types

The system supports the following ecosystem classifications:
- `agricultural`: Agricultural lands (105% base multiplier)
- `forest`: Forest ecosystems (150% base multiplier)
- `grassland`: Grassland areas (110% base multiplier)
- `wetland`: Wetland systems (125% base multiplier)
- `mixed`: Mixed ecosystem types (100% base multiplier)

## Measurement Methodologies

Accepted measurement techniques:
- `soil-sampling`: Direct soil carbon sampling
- `remote-sensing`: Satellite or aerial remote sensing
- `laboratory-analysis`: Laboratory-based carbon analysis
- `field-measurement`: Direct field measurements
- `drone-survey`: Drone-based surveys

## Public Functions

### Property Management

#### `register-carbon-tracking-property`
```clarity
(register-carbon-tracking-property (property-latitude int) (property-longitude int) (land-area-hectares uint) (ecosystem-type (string-ascii 50)))
```
Register a new property for carbon tracking.

**Parameters:**
- `property-latitude`: Latitude in micro-degrees (-90000000 to 90000000)
- `property-longitude`: Longitude in micro-degrees (-180000000 to 180000000)
- `land-area-hectares`: Property area in hectares (1 to 1,000,000)
- `ecosystem-type`: Ecosystem classification

**Returns:** Property ID on success

#### `deactivate-property-tracking`
```clarity
(deactivate-property-tracking (target-property-id uint))
```
Deactivate carbon tracking for a property (property owner only).

### Carbon Measurement

#### `submit-carbon-measurement`
```clarity
(submit-carbon-measurement (target-property-id uint) (measured-carbon-content uint) (measurement-technique (string-ascii 100)))
```
Submit carbon measurement data for a registered property.

**Parameters:**
- `target-property-id`: ID of the registered property
- `measured-carbon-content`: Carbon density in tons CO2 per hectare (1 to 10,000)
- `measurement-technique`: Methodology used for measurement

**Returns:** Measurement record ID on success

### Verification System

#### `authorize-measurement-validator`
```clarity
(authorize-measurement-validator (validator-wallet-address principal))
```
Grant verification authority to qualified validators (contract administrator only).

#### `verify-carbon-measurement`
```clarity
(verify-carbon-measurement (target-measurement-id uint))
```
Verify a submitted carbon measurement (authorized validators only).

#### `revoke-validator-authorization`
```clarity
(revoke-validator-authorization (target-validator-address principal))
```
Revoke validator authorization (contract administrator only).

### Reward System

#### `compute-carbon-sequestration-rewards`
```clarity
(compute-carbon-sequestration-rewards (target-property-id uint))
```
Calculate and allocate rewards based on carbon sequestration performance.

**Returns:** Detailed reward calculation breakdown

#### `claim-accumulated-rewards`
```clarity
(claim-accumulated-rewards)
```
Claim accumulated STX rewards (property owners only).

#### `contribute-to-reward-pool`
```clarity
(contribute-to-reward-pool (contribution-amount uint))
```
Add funds to the contract's reward pool.

## Read-Only Functions

### Data Retrieval

#### `get-property-details`
```clarity
(get-property-details (property-identifier uint))
```
Retrieve complete property information.

#### `get-carbon-measurement-details`
```clarity
(get-carbon-measurement-details (measurement-identifier uint))
```
Get detailed carbon measurement record.

#### `get-validator-credentials`
```clarity
(get-validator-credentials (validator-address principal))
```
View validator authorization status and statistics.

#### `get-landowner-reward-summary`
```clarity
(get-landowner-reward-summary (owner-address principal))
```
Get reward accumulation summary for a landowner.

#### `get-system-performance-metrics`
```clarity
(get-system-performance-metrics)
```
Retrieve overall system performance statistics.

### Analysis Functions

#### `get-property-carbon-performance-analysis`
```clarity
(get-property-carbon-performance-analysis (target-property-id uint))
```
Comprehensive carbon performance analysis for a property.

#### `estimate-potential-rewards`
```clarity
(estimate-potential-rewards (target-property-id uint))
```
Estimate potential rewards without state modification.

## Reward Calculation

Rewards are calculated based on:

1. **Base Calculation**: Annual sequestration rate × property area × reward rate
2. **Quality Multiplier**: Based on tracking duration and measurement consistency
3. **Ecosystem Bonus**: Ecosystem-specific multipliers (forest: 150%, wetland: 125%, etc.)
4. **Performance Bonus**: Additional 20% for high-performing properties (≥10 tons CO2/hectare/year)
5. **Temporal Adjustment**: Time-based factor for measurement periods

## Error Codes

- `u100`: Unauthorized access
- `u101`: Property not found
- `u102`: Property already registered
- `u103`: Invalid measurement data
- `u104`: Carbon record not found
- `u105`: Validator not authorized
- `u106`: Already verified measurement
- `u107`: Insufficient contract funds
- `u108`: Invalid time period
- `u109`: Reward computation error
- `u110`: Invalid geographic coordinates

## Usage Workflow

1. **Property Registration**: Landowners register their properties with geographic coordinates and ecosystem type
2. **Initial Measurement**: Submit baseline carbon measurements using approved methodologies
3. **Validator Verification**: Authorized validators verify the submitted measurements
4. **Ongoing Monitoring**: Continue submitting periodic carbon measurements
5. **Reward Calculation**: System calculates rewards based on verified sequestration improvements
6. **Reward Claiming**: Landowners claim accumulated STX token rewards

## Security Features

- Input validation for all parameters
- Geographic coordinate boundary checking
- Principal address validation
- Monetary amount validation with reasonable limits
- Authorization checks for all sensitive operations
- Protection against double verification

## Emergency Functions

The contract administrator has access to emergency functions:
- `emergency-fund-withdrawal`: Withdraw funds in emergency situations
- `revoke-validator-authorization`: Remove validator permissions for quality control

## Data Storage

The contract maintains several data maps:
- **registered-properties**: Property registration and ownership data
- **carbon-measurement-records**: Carbon measurement data with verification status
- **certified-measurement-validators**: Validator authorization and statistics
- **property-carbon-timeline**: Historical carbon data for temporal analysis
- **landowner-compensation-records**: Reward accumulation and distribution tracking

## Contract Administrator

The contract administrator (deployer) has special privileges:
- Authorize and revoke measurement validators
- Perform emergency fund withdrawals
- System-level administrative functions