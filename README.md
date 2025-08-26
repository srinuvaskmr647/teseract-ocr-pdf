# SMC Structures & Order Blocks Indicator

A comprehensive Pine Script indicator for TradingView that combines Smart Money Concepts (SMC) structures with Order Block detection. This indicator helps traders identify key market structure levels, order blocks, and potential reversal zones.

## Features

### 🏗️ SMC Structures
- **Break of Structure (BOS)** detection and visualization
- **Change of Character (CHoCH)** identification  
- **Market Structure** tracking with current high/low levels
- **Fibonacci Retracement** levels on market structures
- **Customizable styling** for all structure elements

### 📦 Order Blocks
- **Higher Time Frame (HTF)** order block detection
- **Lower Time Frame (LTF)** order block detection
- **Order Block Mitigation** tracking and visualization
- **Midline levels** for precise entry points
- **Customizable colors** and styling options

### 🎨 Visual Features
- **Candle coloring** for order block formations
- **Real-time alerts** for structure breaks and order blocks
- **Flexible display options** with show/hide toggles
- **Professional styling** with multiple line styles and colors

## Installation

1. Copy the Pine Script code from `smc_structures_order_blocks.pine`
2. Open TradingView and go to Pine Editor
3. Paste the code and click "Add to Chart"
4. Configure the settings according to your preferences

## Configuration Groups

### Display Control
- `Show Indicator`: Master toggle for the entire indicator
- `Show SMC Structures`: Toggle for market structure display
- `Show Order Blocks`: Toggle for order block display

### SMC Structures Settings
- **Detection Settings**:
  - Break with candle's body vs wick
  - Display current structure lines
  - Number of historical breaks to show (1-50)

- **BOS (Break of Structure) Styling**:
  - Bullish/Bearish colors
  - Line style options (solid, dotted, dashed)
  - Line width (1-5)

- **CHoCH (Change of Character) Styling**:
  - Bullish/Bearish colors  
  - Line style options
  - Line width

- **Current Structure Styling**:
  - Color customization
  - Line style and width options

### Fibonacci Retracement Levels
Configure up to 5 Fibonacci levels with individual:
- Enable/disable toggles
- Custom values (default: 0.786, 0.705, 0.618, 0.5, 0.382)
- Color customization
- Line style and width options

### Order Blocks Configuration

#### General Settings
- **Mitigation Type**: Close vs Wick detection
- **Simple Version**: Non-extended vs extended lines
- **Show OB 50% Line**: Midline display toggle
- **Show OB Fill**: Box fill visualization
- **Maximum Lookback**: Limit for line extension (100-5000 bars)

#### HTF Order Blocks
- **HTF Timeframe**: Configurable higher timeframe (default: 15min)
- **Show HTF Order Blocks**: Enable/disable HTF detection
- **Delete Fully Mitigated**: Auto-remove fully mitigated blocks
- **Show HTF Covered OBs**: Include covered order blocks
- **Maximum HTF Order Blocks**: Limit active blocks (1-50)

#### LTF Order Blocks  
- **Show LTF Order Blocks**: Enable/disable LTF detection
- **Delete Fully Mitigated**: Auto-remove fully mitigated blocks
- **Maximum LTF Order Blocks**: Limit active blocks (1-50)

### Styling Options

#### HTF Styling
- Bullish/Bearish line colors
- Fill colors for active and mitigated blocks
- Line style (solid, dotted, dashed)
- Line width (1-5)

#### LTF Styling
- Bullish/Bearish line colors
- Fill colors for active and mitigated blocks  
- Line style options
- Line width (1-3)

#### Midline Styling
- Color customization
- Line style options
- Line width (1-3)

### Candle Coloring
- **HTF OB Candles**: Color candles that form HTF order blocks
- **LTF OB Candles**: Color candles that form LTF order blocks
- Customizable colors for bullish/bearish formations

### Labels
- **Label Offset**: Position labels relative to order blocks
- **Show Timeframe Labels**: Display timeframe information
- **Label Text Color**: Customize label appearance
- **Label Size**: Tiny, Small, Normal, Large options

## Understanding the Indicator

### Market Structure Concepts

#### Break of Structure (BOS)
- Occurs when price breaks through a previous high/low in the same direction as the current trend
- Indicates trend continuation
- Colored lines mark the broken structure level

#### Change of Character (CHoCH)  
- Occurs when price breaks through a previous high/low in the opposite direction of the current trend
- Indicates potential trend reversal
- Different colored lines distinguish from BOS

#### Current Structure
- Real-time tracking of current market highs and lows
- Blue lines (default) show active structure levels
- Fibonacci levels calculated from current structure range

### Order Block Concepts

#### What are Order Blocks?
Order blocks are areas where large institutional orders (banks, hedge funds) were placed, creating:
- **Bullish Order Blocks**: Areas of strong buying interest (support zones)
- **Bearish Order Blocks**: Areas of strong selling interest (resistance zones)

#### HTF vs LTF Order Blocks
- **HTF (Higher Time Frame)**: Stronger, more significant levels from higher timeframes
- **LTF (Lower Time Frame)**: More frequent, shorter-term levels from current timeframe

#### Order Block States
- **Active**: Newly formed, untested order blocks
- **Mitigated**: Partially touched by price action
- **Fully Mitigated**: Completely filled by price action (can be auto-deleted)

## Trading Applications

### Entry Strategies
1. **Structure Break Entries**: Enter on BOS confirmations in trend direction
2. **Order Block Reversals**: Look for reversals at untested order blocks
3. **Fibonacci Confluence**: Combine structure retracements with order blocks
4. **Mitigation Plays**: Enter at partial order block mitigation levels

### Risk Management
- Use structure levels for stop loss placement
- Order block boundaries define risk/reward ratios
- Multiple timeframe confirmation reduces false signals

### Alert System
The indicator provides alerts for:
- Break of Structure (BOS)
- Change of Character (CHoCH)  
- HTF Bullish/Bearish Order Block formation
- LTF Bullish/Bearish Order Block formation

## Technical Notes

### Dependencies
- Requires `LudoGH68/Drawings_public/1` library for drawing functions
- Pine Script v5 compatible
- Uses `request.security()` for multi-timeframe analysis

### Performance Considerations
- Maximum lookback limited to prevent Pine Script errors
- Automatic cleanup of old order blocks
- Optimized drawing object management

### Limitations
- Maximum 500 labels, lines, and boxes (Pine Script limits)
- HTF data subject to TradingView's security request limitations
- Performance may vary with very active markets

## Customization Tips

1. **Color Scheme**: Match colors to your chart theme
2. **Timeframes**: Adjust HTF timeframe based on your trading style
3. **History**: Reduce structure history for cleaner charts
4. **Sensitivity**: Adjust maximum order block counts based on market volatility
5. **Alerts**: Enable only relevant alerts to avoid notification overload

## Support

For issues, suggestions, or contributions:
- Check TradingView Pine Script documentation
- Review indicator settings for proper configuration
- Ensure chart timeframe compatibility with HTF settings

## License

This source code is subject to the terms of the Mozilla Public License 2.0 at https://mozilla.org/MPL/2.0/

© LudoGH68 & Gowtham Kannakaje L - Merged SMC Structures & Order Blocks
