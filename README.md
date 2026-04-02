# Antigravity Trading Bot Agent Instructions
1. This is a Python trading bot using CCXT and Alpaca Paper Trading.
2. The `strategy.py` uses SMA 5/20 crossover logic.
3. Your Task: Refactor this into a modular structure:
   - `broker.py` for Alpaca connection.
   - `logic.py` for SMA and AI calculations.
   - `main.py` for the execution loop.
4. Next Goal: perform "Sentiment Analysis" on BTC news before confirming a BUY signal.


The core "plumbing" (Alpaca connectivity, SMA calculation, and basic orders) is 40% complete. To reach 100%, the following modules must be implemented:

1. Persistent State Management (The Memory)
Goal: Implement a state.json or database.sqlite layer.

Requirement: The bot must store position_held (bool) and entry_price (float).

Logic: On startup, the bot must read this file to "resume" its state so it doesn't double-buy or lose track of a trade after a restart.

2. Risk Management Module (The Shield)
Static Safety: Add hardcoded Stop-Loss (2%) and Take-Profit (5%) checks inside the main loop.

Dynamic Sizing: Replace the hardcoded 0.01 BTC with a calculation that risk only 1% of total equity per trade.

3. AI Intelligence Layer (The "Efficiency" Edge)
Gemini 3 Flash Integration: Before a BUY signal is executed, send the last 24 hours of price action and current news headlines to the AI.

Requirement: The AI must return a CONFIRM or CANCEL signal based on market regime (e.g., "Don't buy in a sideways/choppy market").

4. Async Command Terminal (Manual Override)
Infrastructure: Refactor the while True loop to use asyncio.

Feature: Implement a non-blocking CLI (Command Line Interface) that allows the user to type commands like buy SOL 10 or status without stopping the automated SMA scanner.

5. Professional Logging & Error Handling
Audit Trail: Create a trades.csv to log every entry, exit, price, and the "AI Reason" for the trade.

Resilience: Implement "exponential backoff" for API errors. If Alpaca is down, the bot should wait and retry rather than crashing.

6. Refactoring to Modular Architecture
The final project should be split into:

main.py: The entry point and event loop.

broker.py: All ccxt / Alpaca interaction logic.

engine.py: Mathematical indicators (SMA, RSI) and AI logic.

utils.py: State saving/loading and logging.