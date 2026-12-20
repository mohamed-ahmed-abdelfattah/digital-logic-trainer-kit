# Digital System & Computing Trainer Kit - browser simulator

A single-file simulator of the digital systems trainer kit used in the lab: a logic gate bank, sockets you wire together, input switches, LEDs, a 7-segment display and a clock generator. Signals really propagate through the wires and the flip-flops are edge-triggered, so the circuits behave like the board.

## Run it

Live: https://mohamed-ahmed-abdelfattah.github.io/digital-logic-trainer-kit/

Or download `index.html` and open it in any browser.

## What's in it

- Gates: AND, OR, NAND, NOR, XOR, XNOR, plus four NOT gates (IC 7404)
- Wire any socket to any other socket; click a wire to remove it, undo, clear
- Two edge-triggered JK flip-flops with PRE and CLR
- Four input switches, four LED indicators, 7-segment display (BCD/hex 0-F)
- Clock generator, 0.5-5 Hz, with pause and a single pulse button
- Truth tables for every gate
- Presets: basic AND, half adder, JK toggle

## License

MIT - see [LICENSE](LICENSE). If you use it, credit Mohamed Ahmed Abdelfattah.
