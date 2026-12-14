### Objective
Create a lightweight ExeFS code mod for *The Legend of Zelda: Skyward Sword HD* (Nintendo Switch) that forces Link to wear the Skyloft costume instead of the Green Hero Tunic. The mod must not use external RomFS assets and must not alter save data or story progression flags.

### Target Environment
1. **Game:** The Legend of Zelda: Skyward Sword HD (Title ID: `01002DA013484000`)
2. **Game Version:** [1.0.1] But the mod should be working without issues on other versions too since there isn't much difference in the code and there is only one international version
3. **NSO Build ID:** [5441af3c89f97e1d25a8ccf14c742bf82336d8a8000000000000000000000000] v. 1.01, [d824d4b1bbd45d03668380d6d041ba4ca00a64ff000000000000000000000000] v. 1.00
4. **Target Output Format:** Human-readable `.pchtxt` (compatible with Atmosphère / IPSwitch / Ryujinx)

### Constraints & Requirements
1. **Preserve Story Flags:** Only patch the visual/model loading decision. Do not modify or zero out the underlying story progression flag in RAM/save data, as that can break NPC dialogue or cutscene triggers.
2. **Exact ARM64 Patching:** Identify the minimal ARM64 instruction(s) to overwrite (e.g., `NOP`, inverted `CBZ`/`CBNZ`, or `MOV W0, #0`) and provide the exact little-endian hex bytes.
3. **NSO Offset Calculation:** Account for the `0x100` NSO header offset when converting Ghidra/IDA `.text` addresses into `.pchtxt` patch offsets (`Patch Offset = Ghidra_Address - ImageBase + 0x100`).
4. **Verification:** Explain how to verify that the patched function does not have unintended side effects on other callers.

### Decompiled Code & Disassembly
[Paste the decompiled C/pseudocode from Ghidra/IDA here]

[Paste the corresponding ARM64 disassembly with exact virtual addresses here]

### Required Deliverables
1. **Logic Analysis:** A concise breakdown of how the function reads the outfit/story flag and chooses which model to load.
2. **Patch Explanation:** The exact original instruction(s), the replacement ARM64 instruction(s), and why this change is safe.
3. **Human-Readable `.pchtxt` File:** A complete, ready-to-compile `.pchtxt` file containing the `@nsobid-` header, `@flag offset_shift 0x100` (if applicable), and inline comments explaining every patched offset.
