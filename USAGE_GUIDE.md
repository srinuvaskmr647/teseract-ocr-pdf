# SMC Structures & Order Blocks - Practical Usage Guide

This guide provides practical examples and trading scenarios for using the SMC Structures & Order Blocks indicator effectively.

## Quick Start Setup

### Recommended Initial Settings

```
Display Control:
├── Show Indicator: ✓ (enabled)
├── Show SMC Structures: ✓ (enabled)
└── Show Order Blocks: ✓ (enabled)

SMC Structures:
├── Break with candle's body: ✓ (recommended)
├── Display current structure: ✓ (enabled)
└── Number of breaks to show: 5-10

Order Blocks:
├── HTF Timeframe: 15m (for 1m-5m charts)
├── Mitigation Type: Close (recommended)
├── Show simple version: ✓ (cleaner display)
└── Maximum HTF/LTF blocks: 5-8 each
```

## Trading Scenarios

### Scenario 1: Trend Continuation with BOS

**Setup:**
- Market is in an uptrend
- Price creates a new high, then retraces
- BOS occurs when price breaks above the previous high

**Trading Steps:**
1. Wait for BOS confirmation (silver line appears)
2. Look for bullish order block formation during retracement
3. Enter long when price reacts from order block
4. Stop loss below the order block
5. Target next structure level or Fibonacci extension

**Example Settings:**
```
BOS Colors: Silver (default)
Bullish OB Colors: Cyan/Blue tones
Fibonacci Levels: 0.618, 0.786 enabled
```

### Scenario 2: Trend Reversal with CHoCH

**Setup:**
- Market is in a downtrend
- Price breaks above previous swing high
- CHoCH occurs, indicating potential trend change

**Trading Steps:**
1. Wait for CHoCH confirmation (yellow line appears)
2. Look for retracement to create new bullish order block
3. Enter long when price bounces from order block
4. Stop loss below the order block
5. Target previous resistance levels

**Example Settings:**
```
CHoCH Colors: Yellow (default)
Show covered OBs: ✓ (for additional levels)
Delete mitigated OBs: ✗ (keep for reference)
```

### Scenario 3: HTF and LTF Confluence

**Setup:**
- HTF order block aligns with LTF order block
- Multiple timeframe confirmation
- Higher probability setup

**Trading Steps:**
1. Identify HTF order block (15m+ timeframe)
2. Wait for LTF order block formation within HTF zone
3. Enter when both blocks show reaction
4. Smaller stop loss using LTF block
5. Target based on HTF structure

**Example Settings:**
```
HTF Timeframe: 1H (for 5m chart)
HTF Colors: Purple/Magenta tones
LTF Colors: Blue/Cyan tones
Show timeframe labels: ✓
```

### Scenario 4: Fibonacci Confluence Trading

**Setup:**
- Current structure with clear high/low
- Fibonacci levels align with order blocks
- Enhanced probability zones

**Trading Steps:**
1. Identify current market structure
2. Enable Fibonacci levels (0.618, 0.786, 0.5)
3. Look for order blocks near Fibonacci levels
4. Enter when price reacts from confluence zone
5. Target extension levels or next structure

**Example Settings:**
```
Fibonacci Levels:
├── 0.786: Enabled, Blue
├── 0.618: Enabled, Green  
├── 0.5: Enabled, Orange
└── Others: As needed

Current Structure: Blue lines
```

## Chart Timeframe Recommendations

### Scalping (1m-5m charts)
```
HTF Timeframe: 15m or 30m
Structure History: 5 breaks
Max Order Blocks: 3-5 each type
Simple Version: ✓ (cleaner view)
```

### Day Trading (5m-15m charts)
```
HTF Timeframe: 1H or 4H
Structure History: 8-10 breaks
Max Order Blocks: 5-8 each type
Fibonacci Levels: 3-4 levels active
```

### Swing Trading (1H-4H charts)
```
HTF Timeframe: 1D
Structure History: 10-15 breaks
Max Order Blocks: 8-12 each type
All Fibonacci levels: Enabled
```

## Alert Configuration

### Conservative Setup (Fewer Alerts)
```
Alerts Enabled:
├── BOS: ✓
├── CHoCH: ✓
├── HTF Bullish OB: ✓
├── HTF Bearish OB: ✓
├── LTF Bullish OB: ✗
└── LTF Bearish OB: ✗
```

### Active Trading Setup (More Alerts)
```
All Alerts Enabled:
├── BOS: ✓
├── CHoCH: ✓
├── HTF Bullish OB: ✓
├── HTF Bearish OB: ✓
├── LTF Bullish OB: ✓
└── LTF Bearish OB: ✓
```

## Risk Management Guidelines

### Position Sizing
- **Conservative**: Risk 1% per trade
- **Moderate**: Risk 1-2% per trade
- **Aggressive**: Risk 2-3% per trade (experienced traders only)

### Stop Loss Placement
1. **Below/Above Order Block**: Safest option
2. **Beyond Structure Level**: Wider but safer
3. **Outside Fibonacci Level**: For confluence trades

### Take Profit Strategies
1. **1:2 Risk/Reward**: Minimum target
2. **Next Structure Level**: Logical target
3. **Fibonacci Extensions**: 1.272, 1.618 levels
4. **Partial Profits**: Take 50% at 1:2, let rest run

## Common Mistakes to Avoid

### 1. Over-Trading Order Blocks
❌ **Wrong**: Taking every order block signal
✅ **Right**: Wait for high-probability confluences

### 2. Ignoring Market Context
❌ **Wrong**: Trading against major trend
✅ **Right**: Trade with overall market direction

### 3. Poor Risk Management
❌ **Wrong**: Risking too much per trade
✅ **Right**: Consistent position sizing

### 4. Cluttered Charts
❌ **Wrong**: Showing too many historical levels
✅ **Right**: Clean setup with relevant levels only

## Optimization Tips

### For Better Performance
1. Reduce `max_lookback` on slower devices
2. Limit number of historical structures shown
3. Use simple version for cleaner display
4. Disable unnecessary Fibonacci levels

### For Better Accuracy
1. Use higher timeframe for HTF blocks
2. Enable all confluence factors
3. Use body break detection for structures
4. Keep mitigated blocks for reference

## Market-Specific Settings

### Forex Markets
```
HTF Timeframe: 4H (for H1 trading)
Mitigation Type: Close
Body Break: ✓
Fast-moving pairs: Reduce max blocks
```

### Cryptocurrency
```
HTF Timeframe: 1H (for 15m trading)
Mitigation Type: Wick (high volatility)
Body Break: ✗ (wicks important)
High volatility: Increase max lookback
```

### Stock Markets
```
HTF Timeframe: 1D (for 1H trading)
Mitigation Type: Close
Body Break: ✓
Pre/Post market: Adjust accordingly
```

## Troubleshooting

### Common Issues

#### No Order Blocks Showing
- Check if timeframe compatibility
- Ensure HTF timeframe > current timeframe
- Verify order block detection settings

#### Too Many Lines/Boxes
- Reduce maximum order blocks count
- Enable "delete mitigated" option
- Use simple version display

#### Alerts Not Working
- Check alertcondition settings
- Verify TradingView alert setup
- Ensure proper timeframe selection

#### Performance Issues
- Reduce max_lookback value
- Limit number of Fibonacci levels
- Decrease structure history count

## Advanced Techniques

### Multi-Timeframe Analysis
1. Use Daily HTF for 4H trading
2. Use 4H HTF for 1H trading
3. Use 1H HTF for 15m trading
4. Always maintain 4:1 or higher ratio

### Confluence Stacking
Combine multiple factors:
- HTF Order Block + LTF Order Block
- Order Block + Fibonacci Level
- Order Block + Support/Resistance
- Structure Break + Order Block

### Dynamic Risk Management
- Wider stops during high volatility
- Tighter stops during ranging markets
- Adjust position size based on order block strength
- Use ATR for stop loss calculation

This guide provides a foundation for effectively using the SMC Structures & Order Blocks indicator. Remember that consistent practice and proper risk management are key to successful trading.